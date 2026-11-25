# dFUZE

![dFUZE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/dFUZE.png)

**Reverb · Effect** · 7 HP

dFUZE is a stereo reverb with room size, reverb time, damping, input bandwidth, early reflections and tail level, each with a CV input, and a freeze. Its tail runs on the 16-line network of Bidoo's Grotte reverb: dense from the first milliseconds, with the set decay time at every frequency and a slowly turning mix of the lines, so long tails stay smooth instead of ringing metallic. A cluster of diffused early reflections spreads with the room size. Large sizes and long times give huge spaces. Moving the size while sound plays bends the tail.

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
- **Dark ambience**: lower BANDWIDTH to cut the highs going into the reverb, and raise DAMP to dull the tail.
- **Frozen pad**: play a chord, press FREEZE (or send a trigger from a sequencer gate) and the tail holds while the input is shut out. Play a new chord, then trigger FREEZE twice to capture it.
- **Factory presets**: right-click > Preset > Factory presets: Medium room, Small space, Huge pad or Dark ambience.

## Controls
| Control | Range | Description |
|---|---|---|
| SIZE | 1-300 m | Room size: the length of the network's lines and the spread of the early reflections (about 1.6 ms per metre, 4 to 220 ms). Glides when it moves. |
| TIME (reverb time) | 0-50 s | Decay time (RT60, 0.1 s at least). |
| DAMP (damping) | 0-100 % | How much faster the highs die than the mids: 0 bright, about 50 % a normal room, 100 % dark. |
| BANDWIDTH (input bandwidth) | 0-100 % | Low-pass on the signal going into the reverb. Lower is darker. |
| EARLY (early reflections level) | 0-100 % | Level of the early reflections: a diffused cluster that starts right after the input and spreads over the room size. |
| TAIL (tail level) | 0-100 % | Level of the reverb tail. |
| FREEZE | Off / On | Toggles the freeze: the tail holds without decaying and the input fades out over 10 ms. The button lights while frozen. |

## Inputs
| Input | Description |
|---|---|
| SIZE CV | Added to the knob: 0-10 V = +0-300 m. |
| TIME CV | Added to the knob: 0-10 V = +0-50 s. |
| DAMP CV | Added to the knob: 0-10 V = full range. |
| BANDWIDTH CV | Added to the knob: 0-10 V = full range. |
| EARLY CV | Added to the knob: 0-10 V = full range. |
| TAIL CV | Added to the knob: 0-10 V = full range. |
| FREEZE | Trigger: toggles the freeze. |
| IN L | Left audio. A polyphonic cable is summed. |
| IN R | Right audio. Follows L when unpatched. A polyphonic cable is summed. |

## Outputs
| Output | Description |
|---|---|
| OUT L | Left side of the reverb. |
| OUT R | Right side of the reverb. |

## Notes
- **Bypass**: Rack's bypass passes IN L to OUT L and IN R to OUT R.
- The reverb is true stereo: both inputs feed one network, and its two outputs are uncorrelated, so even a mono source (IN R unpatched) gives a wide tail. A source on the left still starts more on the left: the early reflections keep each side apart.
- CV inputs are mono. Negative CV subtracts from the knob; the result is clamped to the knob range.
- The output is soft-limited above 8 V.
- While frozen, TIME, DAMP and their CVs have no effect. SIZE, BANDWIDTH, EARLY and TAIL still act.
- The network rests when nothing comes in and the tail has died away, so an idle dFUZE costs almost nothing.
- Since version 2.7.1 dFUZE no longer uses GVerb: patches made before sound different (smoother and denser), with about the same levels.
- The freeze state is saved with the patch. Initialize turns it off.
