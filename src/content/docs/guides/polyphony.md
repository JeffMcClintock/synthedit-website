---
title: Polyphony
description: How polyphonic voice management works in SynthEdit.
---

SynthEdit supports polyphonic synthesis, allowing you to play multiple notes simultaneously — just like a real keyboard.

## How Polyphony Works

By default, SynthEdit provides **6 voices** of polyphony (configurable up to 128). When a container includes a **MIDI-CV 2** module, SynthEdit automatically clones all the necessary modules to create multiple independent voices.

There's also an older module simply named **MIDI to CV**, kept under the **Old** category so older projects still load. It works differently (see the [FAQ](../faq/#what-is-the-difference-between-midi-cv-and-midi-cv2)) and isn't the one to reach for here — search for "MIDI" and pick **MIDI-CV 2** from the current **MIDI** category, not the Old-category match of a similar name.

SynthEdit analyzes the signal flow within a container and only clones the modules that actually need to be polyphonic. Effects that belong to the instrument as a whole rather than to one note — reverb, chorus, delay — go **outside** the voice container, where they run once on the combined output instead of once per voice.

## Setting Up Polyphony

1. Place a **MIDI-CV 2** module inside the container that holds your synth voice
2. Connect its outputs (Gate, Pitch, Velocity) to your synthesis modules
3. Set the voice count with a **Polyphony Control** module (see [Voice Count](#voice-count)), or leave it at the default of 6

The MIDI-CV 2 module acts as the "voice allocator" — it receives MIDI notes and distributes them across the available voices.

<img src="../../images/guides/polyphony/01-polyphonic-voice.png" alt="A polyphonic voice: MIDI-CV 2's Pitch drives an Oscillator HD and its Gate drives an ADSR2 envelope; the oscillator runs into a VCA whose Volume is controlled by the envelope, and the VCA's output reaches Sound Out" />

Every module in this chain — oscillator, filter, envelope, VCA — is cloned per voice, because each one has to do something different for each note being held. The voices are mixed back down to a single signal on their way to Sound Out, so anything you place outside the voice container works on that one mix, once. That's the per-voice / global split.

## Voice Count

The container itself has no voice-count setting in its Properties panel. The count comes from a **Polyphony Control** module (in the **MIDI** category), and you choose it with a control on the panel:

1. Place a **Polyphony Control** inside the same container as your MIDI-CV 2. Pick the one under **MIDI**; the module of the same name under **Old** is the older version.
2. Place a **List Entry4** (under **Sub-Controls**) in the same container
3. Wire Polyphony Control's **Polyphony** output to List Entry4's **Choice** input, and the **Item List** directly below it to List Entry4's **Item List**
4. List Entry4 now shows the voice count on the panel (6 to start with). Choose a different number from it.

Polyphony Control's other outputs work the same way: wire each output, plus the Item List beside it, to its own list control. Reserve voices, voice stealing, mono mode, glide and bender range are all set like this.

- **Default:** 6 voices
- **Maximum:** 128 voices
- Higher voice counts use more CPU proportionally

## Sleep Mode

SynthEdit automatically suspends voices that are not currently active. When a note finishes its release phase and the signal drops to silence, that voice enters "sleep mode" and uses almost no CPU. This means setting a high polyphony count has minimal impact when fewer voices are actually sounding.

## Reserve Voices

You can reserve a number of voices to prevent voice-stealing clicks (Polyphony Control's **Polyphony Reserve** output). When all voices are in use and a new note arrives, SynthEdit steals the oldest voice. Reserved voices provide a buffer so that releasing notes can complete their release phase naturally.

## Mono Mode

For lead synths and bass sounds, set Polyphony Control's **Mono Mode** (or set the voice count to **1**) for monophonic operation. This provides:
- Single-voice behavior
- **Portamento** (pitch glide between notes), set with Polyphony Control's **Glide** outputs

## Common Pitfalls

- **Place MIDI-CV 2 in the correct container.** It must be inside the container whose modules you want cloned polyphonically.
- **Keep effects outside the voice container.** Reverb, delay, and chorus should sit outside it, so they aren't cloned — and paid for — once per voice.
- **Don't put MIDI-CV 2 alone in its own container.** It needs to be alongside the modules it controls.
