---
title: RBJ Filters
description: The classic 2-pole EQ filters from Robert Bristow-Johnson's Audio EQ Cookbook — low/high-pass, band-pass/reject, notch, all-pass, shelves and bell.
---

The RBJ filters are the classic 2-pole ("biquad") filters from Robert Bristow-Johnson's *Audio EQ Cookbook*. They are the building blocks of most digital EQs: cheap on CPU, well behaved and easy to set up. They come in nine versions, found in the **Filters** category:

| Module | What it does | Controls |
|--------|--------------|----------|
| RBJ Low-pass | Passes frequencies below **Pitch Hz**, 12 dB/octave | Q |
| RBJ High-pass | Passes frequencies above **Pitch Hz**, 12 dB/octave | Q |
| RBJ All-pass | Passes all frequencies at the same level, but shifts their phase around **Pitch Hz** | Q |
| RBJ Band-pass | Passes a band centred on **Pitch Hz**. The peak is always 0 dB. | Bandwidth Oct |
| RBJ Band-reject | Removes a band centred on **Pitch Hz** | Bandwidth Oct |
| RBJ Notch | Removes one narrow frequency, deeper than Band-reject. Made for hum removal. | Q |
| RBJ Low-shelf | Boosts or cuts everything below **Pitch Hz** | Gain Db, Slope |
| RBJ High-shelf | Boosts or cuts everything above **Pitch Hz** | Gain Db, Slope |
| RBJ Bell | Boosts or cuts a band centred on **Pitch Hz** (a peaking EQ) | Bandwidth Oct, Gain Db |

:::note
These are not synth-style filters. The cutoff is a plain number in Hz, not a 1 V/octave audio signal. When you change a setting, the module designs a new filter and crossfades to it over about 100 ms, so it can't follow an envelope or LFO. For sweeps and modulation, use the [SV Filter](../sv-filter/) or [Moog Filter](../moog-filter/).
:::

## Inputs

Each version has only the pins it needs. All of them have **Signal** and **Pitch Hz**.

| Pin | Range (default) | Description |
|-----|-----------------|-------------|
| Signal | Audio | Audio input |
| Pitch Hz | 1 to 20000 Hz (400; 50 for Notch) | Cutoff frequency, or centre frequency. Values above half the sample rate are held just below it. |
| Q | 0.1 to 40 (0.707); Notch 1 to 100 (10) | Resonance. At 0.707 the response is as flat as it can be with no peak. Higher values add a resonant peak at the cutoff. For Notch and All-pass, higher Q makes the effect narrower. |
| Bandwidth Oct | 0.05 to 8 octaves (1) | Width of the band, in octaves. |
| Gain Db | -100 to +100 dB (0) | How much to boost (positive) or cut (negative). |
| Slope | 0.1 to 1 (1) | Steepness of the shelf. 1 is as steep as it can go without overshoot; smaller values give a gentler transition. |

## Outputs

| Pin | Type | Description |
|-----|------|-------------|
| Output | Audio | Filtered output |

## Tips

- For mains hum, use **RBJ Notch** at 50 Hz (Europe, Asia, Australia, NZ) or 60 Hz (North America) with a Q of 10 to 20. Add more notches at 2× and 3× the frequency for the harmonics.
- A Bell with 0 dB of gain does nothing, so three Bells and two shelves in a row make a simple parametric EQ.
- All-pass filters change the sound only when mixed with the dry signal. Mix one 50/50 with its input to get a notch at **Pitch Hz**.
- For a steeper slope than 12 dB/octave, use the [Chebyshev Filters](../chebyshev/), which go up to 12 poles.
- The module uses no CPU while its input is silent.

## See also

- [Chebyshev Filters](../chebyshev/) — steeper filters with 1 to 12 poles
- [All Pass](../all-pass/)
