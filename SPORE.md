# SPORE

![SPORE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/SPORE.png)

**Effect** · 3 HP

SPORE (SpOre on the panel) is a granular pitch shifter and time smearer. It cuts the incoming audio into grains, then plays them back at another pitch and at another rate. With equal analysis and synthesis hops it is a pitch shifter; with different hops it stretches or compresses time and turns sound into clouds.

## Quick start
1. Patch a signal into IN and OUT to your mixer.
2. Turn PITCH: -12 to +12 semitones.
3. Set SIZE around 30-50 ms for a smoother sound, lower for a grittier one.
4. Keep ANALYSIS and SYNTHESIS equal (4 ms by default) for a plain pitch shift.

## How to use it
- **Pitch shifter**: keep ANALYSIS and SYNTHESIS equal and SIZE at 20-50 ms, then move PITCH or patch a 1V/oct sequence into its CV.
- **Stutter and smear**: set ANALYSIS short (a few ms) and SYNTHESIS long (50-200 ms). SPORE takes grains often but plays them slowly, and each grain repeats to fill its slot: buzzy, stuttering textures.
- **Sparse grains**: set SIZE short (5-10 ms), ANALYSIS and SYNTHESIS long (100 ms or more): isolated clicks and blips from the input, good on a long reverb such as [[REI]].
- **Moving cloud**: patch slow LFOs (VCV LFO, unipolar) into the SIZE and SYNTHESIS CV inputs and try the WINDOW shapes: Welch and Hann are smooth, Tukey with a high SHAPE is harder.

## Controls
| Control | Range | Description |
|---|---|---|
| PITCH | -12..+12 semitones | Playback pitch of the grains. Pitched up, grains are read from band-limited copies of the input, so they do not alias. |
| SIZE (grain size) | 1-100 ms | Length of each grain. |
| ANALYSIS (analysis hop) | 1-200 ms | A new grain is taken from the input every this many ms. |
| SYNTHESIS (synthesis hop) | 1-200 ms | A grain is played every this many ms, in the order they were taken. |
| WINDOW (left trimpot under WINDOW) | Welch, Tukey, Hann, Blackman, Blackman-Nuttall, Blackman-Harris | Envelope shape of each grain. |
| SHAPE (right trimpot under WINDOW) | 0-100 % | Shape of the Tukey and Blackman windows. No effect on the others. |

## Inputs
| Input | Description |
|---|---|
| PITCH CV | 1V/oct, added to the knob. The total is limited to ±2 octaves. |
| SIZE CV | Added to the knob: 0-10 V = +0-100 ms. |
| ANALYSIS CV | Added to the knob: 0-10 V = +0-200 ms. |
| SYNTHESIS CV | Added to the knob: 0-10 V = +0-200 ms. |
| IN | Audio. |

## Outputs
| Output | Description |
|---|---|
| OUT | Audio. |

## Presets
Five factory presets (right-click > Preset):

| Preset | What it is for |
|---|---|
| Octave down | Long, smooth Hann grains an octave down, for a sub voice. |
| Octave up shimmer | Grains an octave up; mix with a reverb for a shimmer. |
| Fifth up | A fifth up with clean Blackman edges: a harmoniser voice. |
| Detune chorus | 15 cents up with long soft grains; mixed with the dry signal it thickens like a chorus. |
| Glitch grains | 4 ms grains each repeated to fill a 30 ms hop: a buzzy, stuttering texture. |

## Notes
- **Bypass**: Rack's bypass passes IN to OUT.
- Mono: polyphonic cables are read on their first channel only.
- When the synthesis hop is longer than a grain, the grain repeats to fill the gap.
- SPORE keeps the last 4 seconds of input. When SYNTHESIS is much slower than ANALYSIS, grains pile up and the oldest ones are dropped when they fall out of those 4 s, so the output lags the input by up to 4 s.
- A grain becomes ready to play about 2 ms (at 48 kHz) after it is fully recorded (the time the band-limited copies need).
- The level is corrected for the grain windows actually playing, smoothed over about 20 ms; sparse grains are never boosted. The output is soft-limited above 8 V.
- With OUT unpatched, SPORE keeps recording but plays no grains, so it uses little CPU.
- Initialize sets the knobs back to their defaults and empties the grains and the 4 s of input.
- Nothing beyond the knobs is saved with the patch.
