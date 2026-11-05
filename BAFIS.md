# bAFIs

![bAFIs](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/BAFIS.png)

**Effect · VCF · Distortion** · 10 HP

bAFIs is a 4-band distortion. Three crossovers split the signal into four bands; each band has its own resonance, drive, distortion type (tanh, sine or digital clip), pre/post choice and volume, all under CV. Use it to distort the mids of a sound while keeping the bass clean, to fold only the highs, or as a resonant 4-band filter bank.

## Quick start
1. Patch a sound into IN and OUT to your mixer or Audio module.
2. Turn the four VOL knobs to 100 % (they start at 50 %, which lowers the overall level).
3. Raise GAIN on one band (for example band 2, the low mids) to distort only that band.
4. Change TYPE on that band to hear tanh, sine and digital clipping.
5. Move the three top knobs to set where the bands split.

## How to use it
- **Clean bass, dirty top**: leave band 1 (lowest) at GAIN minimum, raise GAIN on bands 3 and 4 with TYPE tanh. The low end stays tight while the highs get crunchy.
- **Wavefolder on one band**: set TYPE to sin and PRE/POST to post on a band, then sweep GAIN (or patch a VCV LFO into its GAIN jack): the band folds over itself more and more.
- **Filter-bank sculpting**: keep all GAINs at minimum and use bAFIs as a 4-band EQ: VOL sets each band level and Q adds a resonant bump at the band edges. Modulate the crossover jacks with a slow LFO for moving resonances.
- **Rhythmic band switching**: patch gates from a sequencer (for example the gate rows of VCV SEQ-3) into the VOL jacks of different bands, with the VOL knobs at 0 %: each gate opens one band.
- **Pre vs post**: in pre mode (default) the band is distorted then filtered, so the new harmonics outside the band are removed. Switch to post to distort after the filter and keep all the harmonics: brighter and harsher.

## Controls
| Control | Range | Description |
|---|---|---|
| Top knobs 1-3 (crossover 1-3) | 22.6 Hz-16.4 kHz | The three split frequencies, defaults 200 Hz, 1 kHz, 5 kHz. Each crossover is kept at or above the one before it. |
| Q (band 1-4 resonance) | 10-100 % | Resonance of the band's filters (Q from 1 to 10). Default 10 %. |
| GAIN (band 1-4 drive) | 0-90 % (drive x1 to x10) | Drive into the band's distortion. The tooltip shows 0-90 %; the actual drive factor is x1 to x10. |
| TYPE (band 1-4 distortion) | tanh / sin / digital | Distortion curve: tanh soft clipping, sine wavefolding, or digital hard clipping. |
| PRE/POST (band 1-4) | Before the filter / After the filter | Down (default): distort, then filter the band. Up: filter the band, then distort. |
| VOL (band 1-4 volume) | 0-100 % | Level of the band in the output mix, default 50 %. |

## Inputs
| Input | Description |
|---|---|
| IN | Audio, polyphonic. |
| Jacks under the top knobs (crossover 1-3 CV) | 1 V/oct, added to the knob. |
| Jack under each Q | Resonance CV: 10 V = +100 %. |
| Jack under each GAIN | Drive CV: +1 V adds 1 to the drive factor (9 V covers the full range). |
| Jack under each TYPE | Distortion type CV, replaces the knob when patched: 0-3.3 V tanh, 3.3-6.7 V sin, above 6.7 V digital. |
| Jack under each PRE/POST | Pre/post gate, replaces the switch when patched: 1 V and above = after the filter. |
| Jack under each VOL | Volume CV: 10 V = +100 %. |

## Outputs
| Output | Description |
|---|---|
| OUT | Sum of the four bands. Softly limited above 8 V so it stays under 10 V. |

## Notes
- **Polyphony**: up to 16 channels, as many as on IN. Every CV input is read per channel.
- **Bands**: band 1 is a low-pass at crossover 1; bands 2 and 3 are a high-pass at the previous crossover followed by a low-pass at the next; band 4 is a high-pass at crossover 3. Each band's Q applies to both of its filters.
- The input is scaled so that 5 V reaches full scale in the distortion: louder inputs distort more at the same GAIN.
