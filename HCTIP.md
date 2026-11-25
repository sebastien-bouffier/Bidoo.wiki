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
| CV (under the knob) | Pitch CV, 1V/oct, added to the knob. The total is limited to -12..+24 semitones. Polyphonic: one pitch per channel. |
| IN | Audio. Polyphonic: each channel is shifted on its own. |

## Outputs
| Output | Description |
|---|---|
| OUT | Shifted audio, 37 ms late, one channel per voice. |

## Notes
- Polyphonic: one shifter per channel, as many channels as IN or the CV has. A mono IN with a polyphonic CV is a harmoniser: one shifted copy per CV channel (patch a chord's V/O cable, for example from VCV MIDI-CV in polyphonic mode, minus the root note, through VCV Octave or a quantizer). Each channel costs as much CPU as one HCTIP.
- Polyphonic since version 2.7.2: before, a polyphonic cable on IN was summed to one channel, so older patches with one now get one output channel per input channel.
- The output level is corrected for each shift, so the level stays about the same as you move the pitch.
- The output is soft-limited above 8 V.
- The FFT works on 2048-sample frames at 44.1 and 48 kHz, 4096 at 88.2 and 96 kHz, 8192 at 176.4 and 192 kHz: the sound and the delay (about 37 ms) are the same at every sample rate.
- Rack's bypass passes IN to OUT.
