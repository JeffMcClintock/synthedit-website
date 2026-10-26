---
title: SynthEdit on Linux
description: Requirements, installation and current limitations of the experimental Linux build of SynthEdit.
---

:::caution[Experimental]
The Linux build is an early, **experimental** port and is **not feature-complete**.
The **editor** runs only on **Wayland** — there is no X11 build of it. Plugins you
**export** carry no such restriction and load in X11 and Wayland hosts alike.
Expect rough edges — see the limitations below.
:::

The Linux version is **free**.

<a href="https://synthedit.com/release_1_6/SynthEdit-linux-x64.tar.gz" class="se-btn se-btn-primary" style="display:inline-block; margin: 0.5rem 0 1rem;">Download for Linux (.tar.gz)</a>

## Requirements

- 64-bit x86 Linux with **glibc 2.39 or newer** — e.g. **Ubuntu 24.04+**, Fedora 40+, or equivalent
- A **Wayland** desktop session — **required to run the editor**. SynthEdit is a
  native Wayland client with no toolkit and no X11 path, so it will not start
  under a legacy X11-only session (and there is no XWayland fallback). Any
  current GNOME, KDE Plasma or Sway session is fine. This applies to the editor
  only — see [Exported plugins](#exported-plugins) for what your plugins need.
- Standard desktop libraries (libdecor, xkbcommon, harfbuzz, freetype, fontconfig,
  **PipeWire** for audio, ALSA for MIDI) — preinstalled on any normal desktop distro

## Install and run

```bash
tar -xzf SynthEdit-linux-x64.tar.gz
cd SynthEdit
./SynthEditWayland
```

To add SynthEdit to your application menu, with its icon and `.synthedit` files
associated with it, run the installer from the extracted folder instead. It
installs for your user only and needs no root:

```bash
./install.sh
```

It copies SynthEdit to `~/.local/opt/SynthEdit`, and you can remove it again with
`~/.local/opt/SynthEdit/uninstall.sh` (your projects and modules are kept). You
may need to log out and back in once before the menu entry appears.

The `PlugIns/` folder next to the executable holds the factory modules; third-party
modules are scanned from `~/.local/share/SynthEdit/modules`.

## Audio and MIDI

Audio output goes through **PipeWire**, to the system default device — there is
no JACK or plain-ALSA audio backend. The engine starts automatically; stop and
restart it with **Audio > Stop Audio** and **Audio > Start Audio**. MIDI input
uses the ALSA sequencer, and every connected MIDI device is opened by default,
so a plugged-in keyboard just works.

**View > Preferences...** sets the sample rate, buffer size and MIDI
input/output. Changes take effect immediately — a running engine is restarted
for you. The audio device list currently offers only PipeWire's default sink;
to send SynthEdit somewhere else, route it in your desktop's own sound settings.

### If you hear dropouts

PipeWire decides the audio period itself, so **Buffer size** is a request rather
than a guarantee.

- Match SynthEdit's **Sample Rate** to the one PipeWire is using
  (`pw-metadata -n settings | grep rate`) so nothing has to be resampled.
- Give audio threads realtime priority — adding yourself to the `pipewire`
  group is usually enough (`sudo usermod -aG pipewire $USER`, then log out and
  back in).
- Audio inside a virtual machine is emulated and glitches regardless of these
  settings; a larger buffer in your VM's audio settings helps.

## Editing

Insert modules by double-clicking them in the browser (or single-click one,
then click the canvas where it should go). Tabs above the canvas track each
open container view (middle-click closes a tab), the canvas pans via
scrollbars / mouse wheel and zooms with Ctrl+wheel, and the usual keyboard
shortcuts work (Ctrl+Z/Y, Ctrl+X/C/V, Delete, Ctrl+N/O/S, F5 toggles audio).

## Exported plugins

Linux export ships, but like the rest of the Linux port it is **very new** — treat
it as experimental and test your plugin in the hosts you care about. See
[Exporting on Linux](../creating-vst-plugins/#exporting-on-linux) for how to run an export.

The Wayland requirement applies to the **editor**, not to what you build with it.
A plugin exported on Linux carries no dependency on the editor's Wayland backend.
It ships with **both** display-server paths in the one binary and picks between
them when the host opens its window:

- **Wayland** where the host supports it — the `kPlatformTypeWaylandSurfaceID`
  embedding added in VST3 3.8.0.
- **X11** everywhere else — the long-standing `kPlatformTypeX11EmbedWindowID`. This is
  the path an X11 DAW such as **Ardour** takes, and also what a Wayland desktop
  gets when the host embeds its plugins through XWayland.

The choice is made by asking the host what it supports, not by looking at your
desktop session — only the host knows which one it actually uses. So there's one
build to ship, and your users don't need a Wayland session to run your plugin.

## Not working yet

- Picking a specific audio output device (only PipeWire's default sink is offered)
- Multiple windows (tear-out)

You can open, edit, and save projects, and the full structure view renders natively.
Feedback to [jef@synthedit.com](mailto:jef@synthedit.com) is very welcome.

## Command-line tool

The headless `SynthEditCL` tool for Linux is a separate download. It needs no
Wayland session and no GPU, so it works over ssh and in CI. See the
[AI Assistant guide](../ai-mcp-connector/) for the download and setup.
