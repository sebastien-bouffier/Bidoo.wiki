# dFUZE

![dFUZE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/dFUZE.png)

**Reverb · Effect** · 7 HP

dFUZE is a stereo reverb built on GVerb: one reverb per side, with room size, reverb time, damping, input bandwidth, early reflections and tail level, each with a CV input. Large sizes and long times give huge, slowly building spaces. Moving the size while sound plays bends the tail.

## Quick start
1. Patch a signal into IN L (and IN R for stereo).
2. Patch OUT L and R to a mixer, next to the dry signal.
3. Start with SIZE around 30 m and TIME around 2 s.
4. Set EARLY and TAIL to taste: EARLY for the first reflections, TAIL for the long decay.
5. Turn DAMP up for a darker tail.

## How to use it
- **Send reverb**: dFUZE outputs only the reverb (plus the diffused input through EARLY), not a dry/wet mix. Put it on a send of VCV Mixer, or mix OUT with the dry signal yourself.
- **Huge pads**: set SIZE to 200 m or more and TIME to 20 s or more, TAIL up and EARLY down. Feed short plucks for a long cloud.
- **Bending tails**: patch a slow LFO (VCV LFO, unipolar) into the SIZE CV. The size glides, so the tail pitches up and down instead of clicking.
- **Dark ambience**: lower BANDPASS to cut the highs going into the reverb, and raise DAMP to dull the tail.

## Controls
| Control | Range | Description |
|---|---|---|
| SIZE | 1-300 m | Room size. Glides over 50 ms when it moves. |
| TIME (reverb time) | 0-50 s | Decay time. |
| DAMP (damping) | 0-100 % | High-frequency damping in the tail. |
| BANDPASS (input bandwidth) | 0-100 % | Low-pass on the signal going into the reverb. Lower is darker. |
| EARLY (early reflections level) | 0-100 % | Level of the early reflections, which also carry the diffused input. |
| TAIL (tail level) | 0-100 % | Level of the reverb tail. |

## Inputs
| Input | Description |
|---|---|
| SIZE CV | Added to the knob: 0-10 V = +0-300 m. |
| TIME CV | Added to the knob: 0-10 V = +0-50 s. |
| DAMP CV | Added to the knob: 0-10 V = full range. |
| BANDPASS CV | Added to the knob: 0-10 V = full range. |
| EARLY CV | Added to the knob: 0-10 V = full range. |
| TAIL CV | Added to the knob: 0-10 V = full range. |
| IN L | Left audio. A polyphonic cable is summed. |
| IN R | Right audio. Follows L when unpatched. A polyphonic cable is summed. |

## Outputs
| Output | Description |
|---|---|
| OUT L | Reverb of the left input. |
| OUT R | Reverb of the right input. |

## Notes
- Each side has its own reverb: OUT L only hears IN L and OUT R only hears IN R. With a mono source and IN R unpatched, both outputs are the same.
- CV inputs are mono. Negative CV subtracts from the knob; the result is clamped to the knob range.
- The output is soft-limited above 8 V.
- Nothing beyond the knobs is saved with the patch.
