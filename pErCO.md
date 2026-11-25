# pErCO

![pErCO](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/pErCO.png)

**VCF · Effect** · 8 HP

pErCO is a simple 12 dB/oct state-variable filter with low-pass, band-pass and high-pass outputs available at the same time. It is polyphonic. Use it to shape a sound, to split a signal into bands, or as a resonant band-pass for percussive tones.

## Quick start
1. Patch a sound into IN.
2. Patch LP to your mixer or Audio module.
3. Turn FREQ down to darken the sound.
4. Raise RES for a resonant peak.
5. Try the BP and HP outputs: same cutoff, other responses.

## How to use it
- **Filter sweep with an envelope**: VCV ADSR into the FREQ input, F.MOD to about +60 %, FREQ low. Use LP for a classic sweep or BP for a thinner, vocal sound.
- **Pinged percussion**: send short triggers (or a VCV ADSR with a very short decay) into IN, set RES to 100 % and listen to BP: each trigger rings at the cutoff. Patch a sequencer V/oct into the FREQ input with F.MOD at 100 % to play notes.
- **Two-band split**: patch a drum loop into IN, send LP and HP to two channels of a mixer (or of [[ACnE]]) and process each one on its own, for example drive only the lows.
- **Wah**: a slow VCV LFO into the FREQ input, F.MOD around 50 %, RES high, listen to BP on a guitar or a chord.

## Controls
| Control | Range | Description |
|---|---|---|
| FREQ (cutoff) | about 8 Hz-21.6 kHz | Cutoff frequency, default fully open. Up to 80 % it moves one octave per 10 % (8 Hz to 2.1 kHz); the last 20 % go from 2.1 to 21.6 kHz. |
| RES (resonance) | 10-100 % | Resonance (Q from 1 to 10). The minimum, 10 %, gives almost no peak. |
| F.MOD (cutoff CV amount) | -100..+100 % | Attenuverter for the FREQ input, with a quadratic curve: 100 % = 1 V/oct, 50 % = 0.25 V/oct. Default 0 %: the FREQ input does nothing until you turn it. |

## Inputs
| Input | Description |
|---|---|
| IN | Audio, polyphonic. |
| FREQ | Cutoff CV, scaled by F.MOD, polyphonic. |
| RES | Resonance CV, added to the knob: 5 V = +100 %. Polyphonic. |

## Outputs
| Output | Description |
|---|---|
| LP | Low-pass output. |
| BP | Band-pass output. |
| HP | High-pass output. |

Outputs are softly limited above 8 V so they stay under 10 V.

## Notes
- **Bypass**: Rack's bypass passes IN to the LP, BP and HP outputs.
- **Polyphony**: up to 16 channels, as many as on the busiest of IN, FREQ and RES. The CV inputs are read per channel; a mono IN feeds every channel, so a polyphonic FREQ CV makes several filtered copies.
- The cutoff, with CV, stays between 1 Hz and 0.45 x the sample rate (21.6 kHz at 48 kHz).
- At high resonance the band-pass peak gets louder: lower the level after the filter if needed.
