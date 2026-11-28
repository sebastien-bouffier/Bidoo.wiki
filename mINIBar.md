# mINIBar

![mINIBar](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/mINIBar.png)

**Dynamics · Effect · Compressor** · 5 HP

mINIBar is the compact, polyphonic version of [[baR]]. It runs one peak compressor per channel of the IN cable, all with the same settings, and has a sidechain input. Use it on a single voice, or on a polyphonic cable to tame each voice on its own.

## Quick start
1. Patch a signal (mono or polyphonic) into IN.
2. Patch OUT to your mixer.
3. Turn RATIO up to 4:1.
4. Turn TRSH down until the yellow bar in the display moves down.
5. Raise GAIN to recover the level.

## How to use it
- **Even out a polyphonic synth**: patch the polyphonic output of a voice (for example VCV VCA) into IN. Each channel gets its own compressor, so loud notes are pulled down without ducking the others.
- **Duck a polyphonic pad with a kick**: patch the pad into IN and a mono kick into SC. The mono sidechain drives every channel. Use a short ATTACK and a RELEASE of 100-300 ms.
- **Per-voice sidechain**: patch a polyphonic cable into SC with the same channel count as IN: channel 1 of SC drives channel 1 of IN, and so on. For example, use per-voice envelopes from VCV ADSR to shape each voice.
- **Parallel squash**: set a high ratio and a low threshold, add GAIN, then turn MIX down to blend in the dry signal.

## Controls
| Control | Range | Description |
|---|---|---|
| Bypass button (under the title) | Off / On | Bypass. Fades the compression in or out over 5 ms. The round button is lit orange while bypassed. |
| TRSH (threshold) | -93.6..0 dB | Level above which the gain goes down. 0 dBFS = 5 V. |
| RATIO | 1:1..20:1 | Compression ratio. |
| ATTACK | 1-100 ms | How fast the gain goes down. |
| RELEASE | 1-300 ms | How fast the gain comes back. |
| KNEE | 0-24 dB | Width of the soft knee. |
| GAIN (make-up) | 0-60 dB | Gain added after compression. Glides over about 10 ms when it moves. |
| MIX | 0-100 % | Dry/wet balance. Glides over about 10 ms when it moves. |
| AHEAD (lookahead) | 0-200 % of the attack | Delays the audio by this share of the attack time (up to 200 ms) so the compressor reacts before the sound arrives. |

## Inputs
| Input | Description |
|---|---|
| IN | Audio, polyphonic. One compressor per channel. |
| SC | Sidechain. When patched, it drives the compressors instead of the audio. A mono cable drives every channel; a polyphonic one drives channel by channel, wrapping around when it has fewer channels than IN. |

## Outputs
| Output | Description |
|---|---|
| OUT | Audio, same channel count as IN. |

## Display and mouse
- Hover a knob: the text at the bottom of the display shows its name and value. It reads "Ready" until you hover one.
- Meters: VU (dark blue) and RMS (light blue) with an orange peak block and a red falling peak. With a sidechain, the bars split in half to show the sidechain levels too.
- The white line is the threshold.
- The yellow bar shows the gain change in dB: down for gain reduction, up for make-up gain.
- With a polyphonic input, the meters follow the loudest channel and the yellow bar the deepest reduction.

## Notes
- The channels are not linked: each one has its own detector and gain.
- The detector follows peaks at once and falls back with the release time (at most 25 ms), so even a 1 ms release works.
- The output is soft-limited above 8 V.
- The bypass state is saved with the patch. Rack's bypass (Ctrl+E) passes IN to OUT.
- When the bypass button is on, the lookahead delay stays: the output keeps the same delay, so no audio is skipped or repeated when you switch the bypass.
