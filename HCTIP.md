# HCTIP

![HCTIP](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/HCTIP.png)

**Effect** · 3 HP

HCTIP is an FFT pitch shifter. It moves the pitch of the input by -12 to +24 semitones without changing its speed, with a 1V/oct CV input. It suits sustained and harmonic sounds best; it adds a short delay and smears sharp transients.

## Quick start
1. Patch a signal into IN.
2. Patch OUT to your mixer.
3. Turn the knob: -12 to +12 semitones.

## How to use it
- **Octave doubling**: send the same signal to the mixer dry and through HCTIP with the knob at +12 or -12 for an octave layer.
- **Harmonizer**: patch a sequencer's 1V/oct output (for example VCV SEQ-3 through a quantizer) into the CV input: the shift follows the notes. With the knob at 0, 0 V is no shift and +1 V is one octave up.
- **Pitch drops**: patch a falling envelope (VCV ADSR, inverted and scaled) into the CV for tape-like dives on a drum loop.

## Controls
| Control | Range | Description |
|---|---|---|
| Knob (pitch) | -12..+12 semitones | Pitch shift. |

## Inputs
| Input | Description |
|---|---|
| CV (under the knob) | Pitch CV, 1V/oct, added to the knob. The total is limited to -12..+24 semitones. |
| IN | Audio. |

## Outputs
| Output | Description |
|---|---|
| OUT | Shifted audio. |

## Notes
- Mono: polyphonic cables are read on their first channel only.
- The output level is corrected for each shift, so the level stays about the same as you move the pitch.
- The output is soft-limited above 8 V.
- The FFT works on 2048-sample frames: expect a delay of about 1800 samples (around 37 ms at 48 kHz).
- Rack's bypass passes IN to OUT.
