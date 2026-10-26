---
title: Creating VST Plugins
description: How to export your SynthEdit project as a VST plugin.
---

One of SynthEdit's most powerful features is the ability to export your projects as standalone VST3 plugins. These plugins work in any DAW that supports the VST3 format.

<img src="../../images/guides/creating-vst-plugins/01-complete-synth.png" alt="Inside a plugin-ready container: an IO Mod carrying MIDI In feeds MIDI-CV 2, whose Pitch drives an Oscillator HD and whose Gate drives an ADSR2; a List Entry picks the waveform and a slider sets the cutoff; the oscillator runs through a StateVar Filter into a VCA whose Volume comes from the envelope, and the VCA's output leaves through a second IO Mod" />

This is the inside of a plugin-ready container: MIDI arrives on the left, audio leaves on the right, and a **MIDI-CV 2** in between turns notes into the pitch and gate that drive the voice. That's the whole shape of a VST instrument — [Your First Synth](../first-synth/) builds exactly this patch step by step.

:::note[You don't need a Patch Automator]
Your panel controls become the host's automatable parameters on their own, just by being inside the exported container — a **Patch Automator** plays no part in that, and a patch without one exports and automates exactly the same.

It does a different job: mapping *hardware* MIDI controllers onto your controls, and transmitting a MIDI message back out whenever one moves. Add one only if you want that — and wire it across the plugin rather than through it, taking its MIDI as a branch off your MIDI source and sending its **MIDI Out** on to the plugin's MIDI output, never into a MIDI-CV 2 or any other module. See [MIDI Automation](../midi-automation/).
:::

## Designing the GUI

Before exporting, you'll want to create a user interface for your plugin:

1. Switch to the **Panel** view
2. Add controls — knobs, sliders, switches, labels
3. Connect controls to module parameters
4. Customize the appearance with colors, images, and layout

The panel's size becomes the plugin window's size. If you want the user to be able to scale that window up or down inside the DAW, see [Resizable Plugin Windows](../resizable-plugin-windows/).

## What the export needs

Export works on a **container**, not on a loose patch, and it is strict about finding exactly one to export. Before you reach for the menu:

- Your synth must sit inside a container, with **Don't Export** unticked
- That must be the **only** exportable container at the top level. A Slider2 or Knob2 dropped onto the master canvas instead of inside your synth is itself a container, and is the usual way to end up with a second one.
- Leave **Sound Out** *outside* the container. It's the patch's connection to your speakers, not part of the plugin — the container's own audio output plug is what becomes the plugin's output.
- Leave any **Keyboard (MIDI)** module outside too. It's there to play the synth in the editor; keeping it outside is what leaves the container with a **MIDI In** plug, which is where the host delivers its notes once the plugin is loaded in a DAW.

A container wired that way has one MIDI input and one audio output on its exterior — the same two connections a DAW makes to an instrument plugin.

## Exporting as VST3

1. Go to **File > Export Plugins...**
2. Set the plugin name, manufacturer, and unique ID
3. Click **Export**

There's no save location to pick: SynthEdit writes each format to a fixed folder, and the **Exported OK** message at the end lists the exact path of every file it wrote.

### Where the exported plugins go

One export produces the plugin for **both** Windows and macOS. The version for the computer you're exporting on is installed straight into that system's plugin folder, ready for your DAW to find. The version for the other platform is saved in your Documents folder for you to copy across.

| Exporting on | Plugin | Saved to |
|---|---|---|
| **Windows** | Windows VST3 | `C:\Program Files\Common Files\VST3\MySynth.vst3` |
| | macOS VST3 | `Documents\SynthEdit Projects\Mac Export\MySynth.vst3` |
| | Audio Unit | `Documents\SynthEdit Projects\Mac Export\MySynth.component` |
| **macOS** | macOS VST3 | `~/Library/Audio/Plug-Ins/VST3/MySynth.vst3` |
| | Audio Unit | `~/Library/Audio/Plug-Ins/Components/MySynth.component` |
| | Windows VST3 | `~/SynthEdit Projects/Windows Export/MySynth.vst3` |

:::tip[Can't find your Mac plugin?]
- **Exported on Windows?** It's not on your Mac yet. Look in **Documents\SynthEdit Projects\Mac Export** on the PC, then copy the `.vst3` to `~/Library/Audio/Plug-Ins/VST3` and the `.component` to `~/Library/Audio/Plug-Ins/Components` on the Mac.
- **Exported on a Mac?** It's in the Library folder inside your **home** folder (`~/Library`), not the top-level `/Library` on the system drive. The folder is `Plug-Ins/VST3`, not just `VST3`. Finder hides `~/Library`: press **Cmd+Shift+G** in Finder and paste `~/Library/Audio/Plug-Ins/VST3`.
:::

### If the export fails on Windows

The Windows VST3 folder, `C:\Program Files\Common Files\VST3`, sits under Program Files, and by default Windows doesn't let ordinary programs write there. If SynthEdit can't write to it, the export stops with a message such as:

- *Unable to write to VST Plugin Folder. Ensure folder exists, and folder's Write and Modify permissions are enabled.*
- *Unable to clear VST3 output folder. Try running as Administrator.*
- *Can't create VST Plugin file.*

Each message ends with the folder or file involved and the reason Windows gave. Work through these in order:

1. **Close your DAW.** While a DAW has your plugin loaded, Windows locks its files and SynthEdit can't replace them. This is the usual cause when exporting worked before and now doesn't. Close the DAW, or remove the plugin from every track, then export again.
2. **Make sure the folder exists.** In File Explorer, go to `C:\Program Files\Common Files`. If there's no `VST3` folder, create one. Windows asks for permission to do this.
3. **Allow writing to the folder.** This is a one-off fix:
   1. Right-click the `VST3` folder and choose **Properties**.
   2. Open the **Security** tab and click **Edit**. Accept the Windows security prompt if one appears.
   3. In the list of names, select **Users**.
   4. Under **Allow**, tick **Modify** and **Write**.
   5. Click **OK** to close both windows.

Running SynthEdit as administrator also gets past the error: right-click SynthEdit in the Start menu and choose **Run as administrator**. You'd need to do that every time you export, so changing the folder's permissions once is the better fix.

macOS and Linux don't have this problem, because SynthEdit exports into folders inside your own home folder.

## Exporting on Linux

The Linux build is an experimental preview, but export works from the editor's menu as it does on the other platforms:

1. Go to **File > Export Plugins...**
2. Check the details. The Product Name and File Name start as your container's name, and **Instrument** is ticked already if the container has a MIDI In plug. Fill in Manufacturer, Version, Website and Copyright if you want them in the plugin.
3. Leave **Format** on **VST3**. The other choice, **GMPI**, produces SynthEdit's own module format, and a DAW can't load that.
4. Click **Export**. If the project has unsaved changes, SynthEdit offers to save first.

There's no folder to choose. The plugin goes to **`~/.vst3/<File Name>.vst3`**, the per-user folder every Linux VST3 host scans, so there's nothing to copy afterwards. Rescan in your DAW and it's there.

The exported binary carries both a Wayland and an X11 path and picks whichever the host offers, so the same file works in an X11 host like Ardour and in a Wayland one.

### Exporting from the command line

To export without opening the editor (in a build script, say), use `SynthEditCL`, the command-line tool that ships next to the editor. It isn't on your `PATH`, so give its full path: `./SynthEditCL` in the folder you extracted, or this if you ran `install.sh`:

```bash
~/.local/opt/SynthEdit/SynthEditCL MySynth.synthedit --autosavevst3
```

It writes to `~/.vst3` like the menu does. With no dialog to fill in, a never-exported project takes its plugin name from the container. Once a project has been exported, it keeps the names it was given then.

### Name the plugin before the first export

Whether you type the names into the export dialog or let them come from the container, get them right on the first export. The identifiers a host uses to recognise your plugin are minted then and kept from that point on.

:::caution[Exactly one container at the top level]
This is where [what the export needs](#what-the-export-needs) bites hardest. If a stray exportable container is sitting beside your synth, the export either refuses with *"Many Containers in main window"*, or picks the wrong one and names your plugin after it.

It matters more than it looks, because the identifiers a host uses to recognise your plugin are minted on the **first** export and then kept, so that a DAW project which already loaded your plugin still finds it next time. Exporting the right container first saves untangling it later.
:::

### Checking the result

The plugin is a normal VST3 bundle, so the usual tools apply. Steinberg's `validator` from the VST3 SDK is the quickest confidence check — it exercises the whole plugin API and reports what a strict host would object to. Then load it in a DAW and play it: a validator pass proves the plugin is well-formed, not that it makes the sound you meant.

If an export doesn't produce the file you expect, the editor shows the reason when it finishes (`SynthEditCL` prints it and exits non-zero). `export_log.txt` lists every module the plugin needs and whether it was copied in. Despite the folder's name, on Linux and Windows the log is written to `SynthEdit Projects/Mac Export/` in your Documents folder (on Linux that's `~/SynthEdit Projects/Mac Export/`). On macOS it goes in your home folder.

## Including Audio, MIDI and SoundFont Files

If your project uses external files — a sample loaded by a Wave Player, a MIDI file driving a MIDI Player2, a SoundFont — those files need to ship inside the exported plugin too. SynthEdit looks for them in a folder next to your project named **`<project-name>.resources`**.

For example, if your project is `MySynth.synthedit`, create a folder called `MySynth.resources` alongside it and drop your `.wav`, `.mid`, `.sf2`, etc. files in there. When you pick one of those files in a module's File Name pin, SynthEdit will find it in `.resources/` first, then fall back to your global Audio / MIDI / SoundFont folders set in Preferences.

On export, the entire `.resources` folder is copied verbatim into the exported VST3 / AU bundle's Resources folder. The plugin finds the files at runtime by the same short filename, so the patch just works in any DAW on any machine.

### Why a dedicated folder?

Skin images and font assets get exported automatically — SynthEdit displays your GUI during export, which forces every panel control to register the images it needs. Audio, MIDI and SoundFont files can't be discovered the same way (the audio engine doesn't necessarily run during export), so putting them in `.resources` is the reliable way to make sure they travel with the plugin.

## Testing Your Plugin

1. On the machine you exported on, the plugin is already installed (see [where the exported plugins go](#where-the-exported-plugins-go)). To test on the other platform, copy the `.vst3` file to its VST3 folder: `C:\Program Files\Common Files\VST3` on Windows, `~/Library/Audio/Plug-Ins/VST3` on macOS
2. Rescan plugins in your DAW
3. Load the plugin on a track
4. Test all controls and audio processing

## Code-signing and notarization on macOS

**Before you share a macOS plugin with anyone else, it has to be code-signed and notarized.** This applies to both the Audio Unit (`.component`) and the macOS VST3 — it isn't optional, and it isn't something SynthEdit can do for you.

SynthEdit signs exported plugins so they run **on your own machine** while you're developing. That signature is not enough for distribution. Once a file has been downloaded — from your website, a mailing list, anywhere — macOS attaches a quarantine flag, and Gatekeeper refuses to load anything that isn't signed with a **Developer ID Application** certificate *and* notarized by Apple. For an Audio Unit the failure is especially unhelpful: sandboxed hosts like **Logic Pro** and **GarageBand** simply won't list your plugin, with no error explaining why. `auval` may pass on your machine and still fail on your customer's.

What's involved:

1. **Join the [Apple Developer Program](https://developer.apple.com/programs/)** (currently US$99/year) and create a *Developer ID Application* certificate. There's no free path to a distributable macOS plugin.
2. **Sign** each bundle with that certificate, using the hardened runtime (`--options runtime`) and a secure timestamp (`--timestamp`). Sign **everything inside the bundle too** — see below.
3. **Notarize** — upload the signed plugin (usually wrapped in a `.pkg` installer or `.dmg`) to Apple with `notarytool`. Apple scans it and returns a ticket.
4. **Staple** the ticket to the installer with `stapler`, so it validates even offline.

### Sign the embedded modules too, from the inside out

An exported plugin isn't a single binary. Any third-party modules your patch uses are copied **into** the exported `.vst3` / `.component`, and on macOS each one is its own bundle with its own executable. Every one of those is code, and macOS validates all of it.

Signing only the outer bundle is the most common way to get a plugin that works perfectly on your machine and is rejected on everyone else's — the outer signature is valid, notarization fails or Gatekeeper rejects the load because a nested binary is unsigned or signed with the wrong identity.

Sign **inside out**: every nested bundle, framework and `dylib` first, then the outer plugin bundle last. Each nested item needs the same certificate, hardened runtime and timestamp as the outer one. Signing the outer bundle first and the nested code afterwards invalidates the outer signature, so the order matters.

A note on `codesign --deep`: it looks like the shortcut for exactly this, and Apple [recommends against using it to sign](https://developer.apple.com/library/archive/technotes/tn2206/_index.html) — it applies one set of options to everything it signs (nested code often needs different entitlements), and it only finds nested code where the system expects code, so anything tucked into a data location is skipped silently. Apple engineer Quinn's [**"`--deep` Considered Harmful"**](https://developer.apple.com/forums/thread/129980) is the short version. Use `--deep` only to **verify**:

```bash
codesign --verify --deep --strict --verbose=2 "MySynth.vst3"
```

That's the check worth running before you notarize — it walks the whole bundle and names any nested item that isn't properly signed. `spctl -a -vvv -t install` on the finished installer confirms Gatekeeper's verdict.

Two references worth reading before you start:

- [**How to code sign and notarize macOS audio plugins in CI**](https://melatonin.dev/blog/how-to-code-sign-and-notarize-macos-audio-plugins-in-ci/) — Sudara's walkthrough, written specifically for audio plugin developers. It covers the certificate types, the exact `codesign` / `notarytool` / `stapler` invocations, and the mistakes that produce silently-missing AUs.
- [Apple: Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) — the official reference.

The whole sequence automates well. If you're already publishing releases from CI, see [Distributing plugins with GitHub Actions](../distributing-with-github-actions/) for where the signing and notarization steps slot in.

Windows has a parallel-but-milder problem: nothing blocks an unsigned plugin outright, but SmartScreen and antivirus scanners will flag it. See [the FAQ on virus warnings](../faq/#why-do-my-users-get-virus-warnings-about-my-plugin).

## Distribution

You own full rights to the plugins you create with the licensed version of SynthEdit. You can:

- Distribute plugins for **free**
- **Sell** them commercially
- Include them in **commercial products**

No royalties or additional licensing fees apply.

> **Automate your releases** — rather than exporting and packaging by hand each time, you can have GitHub Actions export the plugin and build Windows + macOS installers automatically whenever you push a version tag. See [Distributing plugins with GitHub Actions](../distributing-with-github-actions/).

## Tips for Professional Plugins

- Test in multiple DAWs (Cubase, Ableton, FL Studio, Reaper)
- Provide sensible default preset values
- Include a user manual or preset library
- Test with different sample rates (44.1kHz, 48kHz, 96kHz)
