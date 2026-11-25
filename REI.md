# REI

![REI](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/REI.png)

**Reverb · Effect** · 7 HP

REI is a stereo reverb with a shimmer (pitched feedback) and a freeze. It runs the Prism reverb from Bidoo's shared DSP library, with eight algorithms chosen in the context menu: Hall, Room, Chamber, Plate, Spring, Non-lin, Reverse and Cloud. Hall, Room, Chamber, Plate and Cloud run on a 16-line network with diffused early reflections, for smooth tails without metallic ringing. It has its own dry and wet levels, so you can use it inline or on a send.

## Quick start
1. Patch a signal into IN L (and IN R for stereo).
2. Patch OUT L and R to your mixer or Audio module.
3. Set DECAY around the middle and WET to taste. DRY is at 100 % by default.
4. Right-click to pick another algorithm (Hall by default).
5. Turn SHIMMER up for a shimmer, and choose its interval with PITCH.

## How to use it
- **Inline reverb**: keep DRY at 100 % and set WET between 20 and 50 %. Use WIDTH to narrow (below 50 %) or widen (above 50 %) the reverb only.
- **Send reverb**: turn DRY to 0 and WET to 100 %, and put REI on a send of VCV Mixer.
- **Shimmer pad**: choose Hall or Cloud, DECAY high, SHIMMER around 30-60 % and PITCH on +OCT. Play slow chords: the tail climbs an octave each time round.
- **Freeze a drone**: press FREEZE (or send a trigger, for example from a VCV SEQ-3 gate) to hold the tail; new input is shut out while frozen. Press again to release.
- **Frozen spring loop**: choose Spring, play a short phrase, and press FREEZE. The last second of the spring tail repeats as a seamless loop. Play over it on the dry path, then release to let the reverb take new input again.
- **Gated drums**: choose Non-lin, keep DECAY low for a short gate, and run a drum bus through it with DRY at 100 %.
- **Factory presets**: right-click > Preset > Factory presets: Small room, Hall send, Shimmer pad, Wobbly spring or Gated drums (they set the algorithm, pre-delay and modulation too).

## Controls
| Control | Range | Description |
|---|---|---|
| DECAY | 0-100 % | Decay time. The range depends on the algorithm (see Notes). On Non-lin and Reverse it sets the gate length. At the very top it freezes the Hall, Room, Chamber, Plate and Cloud algorithms. |
| DAMP (damping) | 0-100 % | 0 is bright, 100 % is dark. |
| WIDTH | 0-100 % | Stereo width of the reverb only: 0 mono, 50 % as the algorithm makes it, 100 % twice the side signal. |
| FREEZE | Off / On | Toggles the freeze, on every algorithm. The button lights while frozen. |
| SHIMMER | 0-100 % | Amount of pitched feedback in the tail. |
| PITCH (shimmer interval) | -OCT, -5TH, +4TH, +5TH, +OCT, +OCT+5, +2OCT, +OCT/+5TH, +OCT/-OCT, +OCT/+2OCT | Interval of the shimmer. The last three stack two intervals. Default +OCT. |
| DRY | 0-100 % | Level of the input in the output. |
| WET | 0-100 % | Level of the reverb in the output. |
| CLIPPING | Soft / Hard | Soft: soft limit above 8 V, never far above 10 V. Hard: clip at ±10 V. |

## Inputs
| Input | Description |
|---|---|
| DECAY CV | Added to the knob: 0-10 V = full range. |
| DAMP CV | Added to the knob: 0-10 V = full range. |
| WIDTH CV | Added to the knob: 0-10 V = full range. |
| FREEZE | Trigger: toggles the freeze. |
| SHIMMER CV | Added to the knob: 0-10 V = full range. |
| PITCH CV | Added to the knob: 1 V per interval step. |
| DRY CV | Added to the knob: 0-10 V = full range. |
| WET CV | Added to the knob: 0-10 V = full range. |
| IN L | Left audio. A polyphonic cable is summed. |
| IN R | Right audio. Follows L when unpatched. A polyphonic cable is summed. |

## Outputs
| Output | Description |
|---|---|
| OUT L | Left: dry plus reverb. |
| OUT R | Right: dry plus reverb. |

## Context menu
- **Algorithm**: HALL, ROOM, CHAMBER, PLATE, SPRING, NON-LIN, REVERSE, CLOUD. Default HALL. On a change the wet output fades out over 10 ms, the new algorithm starts empty and fades in over 10 ms.
- **Pre-delay**: 0, 10, 20, 40, 80 or 150 ms before the reverb starts. Default 10 ms. A change crossfades over 10 ms, without a click.
- **Modulation**: 0, 15, 30, 50, 75 or 100 %. Line modulation: chorus in the tail, wobble on the spring. Default 30 %.

## Notes
- DECAY ranges per algorithm: Hall 0.8-14 s, Room 0.2-3 s, Chamber 0.4-6 s, Plate 0.4-9 s, Cloud 2-40 s, Spring 0.5-6 s. Non-lin gates from 0.08 to 0.6 s, Reverse from 0.1 to 0.8 s.
- On Hall, Room, Chamber, Plate and Cloud, freeze (button, trigger or DECAY at the top) holds the reverb itself: the shimmer is off and new input does not enter the tail.
- On Spring, Non-lin and Reverse, FREEZE loops the last second of the wet output, with a 50 ms crossfade at the loop point, and shuts the input out. The loop fades in and out over 50 ms. DECAY at the top does not freeze these three.
- The decay glides over about 100 ms when DECAY moves, so modulating it bends the tail instead of clicking.
- Patches made with the old REI (Bidoo 2.1.1 and older, before the Prism reverb) open converted: the old ROOM SIZE becomes a DECAY of 90 % at most, below the freeze at the top, and the old PITCH SHIFT becomes the nearest shimmer interval.
- The reverb is processed in blocks of 32 samples: the wet signal is 32 samples late (0.7 ms at 48 kHz). The dry signal is not delayed.
- Since version 2.7.0 Hall, Room, Chamber, Plate and Cloud run 16 lines instead of 8, with deeper modulation and diffused early reflections: patches made before sound smoother, at about the same level and decay.
- CV inputs are mono.
- The shimmer sounds the same at 44.1, 48, 96 and 192 kHz.
- Saved with the patch: algorithm, pre-delay and modulation. The freeze is not saved: a patch always opens with freeze off. Initialize resets them to Hall, 10 ms, 30 %, freeze off.
