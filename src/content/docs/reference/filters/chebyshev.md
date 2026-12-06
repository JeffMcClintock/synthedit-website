---
title: Chebyshev Filters
description: Steep Chebyshev type I and type II filters, 1 to 12 poles, in low-pass, high-pass, band-pass, band-reject and shelf versions.
---

The Chebyshev filters are classic "fixed-design" filters for EQ and tone shaping. They cut more steeply than a Butterworth filter with the same number of poles. In exchange, they are not perfectly flat:

- **Chebyshev I** has a small ripple (a gentle wobble in level) in the **passband**, the frequencies it lets through. Its stopband is smooth.
- **Chebyshev II** (also called inverse Chebyshev) has a perfectly flat passband. Its ripple is in the **stopband**, the frequencies it removes.

Pick type II when the sound that gets through must stay untouched. Pick type I when you want the sharpest possible cutoff.

Both types come in seven versions, found in the **Filters** category:

| Module | What it does |
|--------|--------------|
| Chebyshev I / II Low-pass | Passes frequencies below **Pitch Hz** |
| Chebyshev I / II High-pass | Passes frequencies above **Pitch Hz** |
| Chebyshev I / II Band-pass | Passes a band **Width Hz** wide, centred on **Pitch Hz** |
| Chebyshev I / II Band-reject | Removes a band **Width Hz** wide, centred on **Pitch Hz** |
| Chebyshev I / II Low-shelf | Boosts or cuts everything below **Pitch Hz** by **Gain Db** |
| Chebyshev I / II High-shelf | Boosts or cuts everything above **Pitch Hz** by **Gain Db** |
| Chebyshev I / II Band-shelf | Boosts or cuts a band **Width Hz** wide, centred on **Pitch Hz** |

:::note
These are not synth-style filters. The cutoff is a plain number in Hz, not a 1 V/octave audio signal. When you change a setting, the module designs a new filter and crossfades to it over about 100 ms, so it can't follow an envelope or LFO. For sweeps and modulation, use the [SV Filter](../sv-filter/) or [Moog Filter](../moog-filter/).
:::

## Inputs

Each version has only the pins it needs. All of them have **Signal**, **Pitch Hz** and **Poles**.

| Pin | Range (default) | Description |
|-----|-----------------|-------------|
| Signal | Audio | Audio input |
| Pitch Hz | 1 to 20000 Hz (400) | Cutoff frequency, or band centre for the band versions. Values above half the sample rate are held just below it. |
| Width Hz | 1 to 20000 Hz (100; 1000 for Band-shelf) | Width of the band, in Hz. Band versions only. |
| Gain Db | -100 to +100 dB (0) | How much to boost (positive) or cut (negative). Shelf versions only. |
| Ripple Db | 0.01 to 12 dB (1) | **Type I only.** How much the level may wobble in the passband. Smaller is flatter and closer to a Butterworth filter, but less steep. |
| Stopband Db | 1 to 120 dB (48) | **Type II only.** How far down the stopband sits. Larger removes more, but the slope from pass to stop gets more gradual. |
| Poles | 1 to 12 (4) | The filter's order. More poles give a steeper cutoff and use more CPU. |

## Outputs

| Pin | Type | Description |
|-----|------|-------------|
| Output | Audio | Filtered output |

## Tips

- Start with 4 poles and 1 dB of ripple (type I), or 48 dB of stopband (type II), then adjust by ear.
- Type I ripple reduces the shelf gain a little: a +6 dB shelf with 1 dB of ripple comes out near +5 dB.
- Type II at 1 pole has a very gradual slope. Use 2 or more poles.
- The type II Band-shelf boosts or cuts about 1 dB more than **Gain Db** asks for at its centre.
- The module uses no CPU while its input is silent.

## See also

- [RBJ Filters](../rbj/) — simple 2-pole EQ filters with Q, bandwidth and slope controls
