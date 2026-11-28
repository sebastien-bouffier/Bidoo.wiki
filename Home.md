Welcome to the wiki of **bId°°**, a free and open-source plugin for [VCV Rack 2](https://vcvrack.com/) (GPL-3.0). It has 57 modules: sequencers, samplers, oscillators, effects and controllers.

Install it from the [VCV Library](https://library.vcvrack.com/Bidoo), download the newest version from the [latest release](https://github.com/sebastien-bouffier/Bidoo/releases/latest) (put the .vcvplugin for your system in the plugins folder of your Rack user folder, then restart Rack), or build it from [the source](https://github.com/sebastien-bouffier/Bidoo). Report bugs and ideas in the [issues](https://github.com/sebastien-bouffier/Bidoo/issues).

Each module has its own page, with a panel picture, a quick start, patch ideas and a description of every control, input, output and menu item. Use the sidebar or the tables below.

## Clocks and logic

| Module | HP | What it does |
|---|---|---|
| [tOCAnTe](tOCAnTe) | 7 | A master clock with a time signature |
| [lATe](lATe) | 3 | Adds swing to a clock or a gate stream |
| [ChUTE](ChUTE) | 9 | Simulates a ball dropped from a height and bouncing until it rests |
| [ratEaU](RATEAU) | 15 | A trigger generator modelled on the Tiptop Audio Trigger Riot |
| [DilEMO](DilEMO) | 5 | A set of logic gates |
| [lambda](lambda) | 3 | A six-stage analog shift register |
| [LoURdE](LoURdE) | 5 | A weighted comparator, built like a single artificial neuron |

## Sequencers

| Module | HP | What it does |
|---|---|---|
| [dTrOY](dTrOY) | 34 | A single-voice pitch and gate sequencer in the spirit of the Intellijel Metropolis and RYK M185 |
| [bordL](bordL) | 36 | [dTrOY](dTrOY) with more per-stage controls |
| [zOù MAï](ZOUMAI) | 31 | An 8-track trig sequencer in the style of the Elektron machines, on one clock a step (Step) or 32 (Fast) |
| [zOù MAï Expander](ZOUMAI-Expander) | 17 | Adds performance controls to each of the 8 tracks of [zOù MAï](ZOUMAI) |
| [enCORE](ENCORE) | 31 | [zOù MAï](ZOUMAI) on a fast clock, with a finer timing grid |
| [enCORE Expander](ENCORE-Expander) | 17 | Adds performance controls to each of the 8 tracks of [enCORE](ENCORE) |
| [rEgIStRE](REGISTRE) | 52 | An indexed four-track sequencer: steps point into voltage tables, with patterns, parts, groups, MATH and recording, edited with the mouse and the keyboard |

## Pitch

| Module | HP | What it does |
|---|---|---|
| [dIKT@T](DIKTAT) | 10 | Quantizes a 1V/oct pitch to a scale and builds a chord on top of it |

## Oscillators

| Module | HP | What it does |
|---|---|---|
| [antN](antN) | 9 | Plays an internet radio stream or an online MP3 file inside Rack |
| [TiARE](TiARE) | 12 | A phase distortion oscillator |
| [liMonADe](liMonADe) | 30 | A wavetable oscillator with a built-in wavetable editor |
| [ForK](ForK) | 6 | A formant oscillator |
| [aCiDe](ACIDE) | 10 | An acid bass voice (polyphonic): saw or square, diode ladder filter, envelopes, accent and slide |
| [PRiSME](PRiSME) | 20 | An additive voice (polyphonic): 64 harmonics per note drawn as two spectra to morph, an envelope per harmonic, tilt, odd/even, stretch and a formant |
| [BanCoù](BanCau) | 15 | A dual slope generator modelled on the Serge Dual Universal Slope Generator |

## Samplers

| Module | HP | What it does |
|---|---|---|
| [sOUNAiRe](SOUNAIRE) | 32 | A 16-voice sampler with two modes |
| [cOPIA](COPIA) | 34 | A live resampler: captures bars of the mix on the clock and remixes them with eight glitch slots |
| [pARtiCuLeS](PARTICULES) | 32 | A granular player: grains from a live or loaded buffer, free running, on a clock or on triggers, shaped, pitched by V/O, through a shimmer reverb |
| [OUAIve](OUAIve) | 9 | A stereo sample player with three trigger modes |
| [eDsaroS](eDsaroS) | 9 | A polyphonic, pitched sample player in the style of a classic hardware sampler |
| [póUPrè](POUPRE) | 5 | Plays one sample as up to 16 polyphonic voices |
| [maGma](MAGMA) | 8 | Plays one sample as up to 16 polyphonic voices, each with its own slice, speed, mode, filter and choke setting |
| [oAï](OAI) | 8 | A 16-channel polyphonic sample player with one sample per channel |
| [cANARd](cANARd) | 13 | A stereo live sampler |
| [EMILE](EMILE) | 9 | Turns a PNG image into sound |

## Mixing and utilities

| Module | HP | What it does |
|---|---|---|
| [ACnE](ACnE) | 34 | A matrix mixer |
| [MS](MS) | 3 | Converts stereo between left/right and mid/side |
| [Σ multiprise :)](SIGMA) | 5 | Six small mixers in one panel |
| [dOSE](dOSE) | 6 | A polyphonic VCA whose envelope curve goes from short (exponential) to long (logarithmic) |
| [vOId](VOID) | 12 | A 12 HP blank panel with a drawing of three headless chainsaw-wielding figures |

## Filters

| Module | HP | What it does |
|---|---|---|
| [lIMbO](lIMbO) | 8 | A stereo 4-pole (24 dB/oct) low-pass ladder filter, polyphonic |
| [pErCO](pErCO) | 8 | A simple 12 dB/oct state-variable filter with low-pass, band-pass and high-pass outputs available at the same time |
| [FiLTRe](FILTRE) | 28 | All 71 filter types of the Potion synth, with a screen showing the spectrum of the signal and the curve of the filter |
| [bAFIs](BAFIS) | 10 | A 4-band distortion |
| [ziNC](ziNC) | 13 | A 16-band vocoder |

## Dynamics

| Module | HP | What it does |
|---|---|---|
| [baR](baR) | 9 | A stereo peak compressor with soft knee, make-up gain, dry/wet mix, lookahead and a stereo sidechain |
| [mINIBar](mINIBar) | 5 | The compact, polyphonic version of [baR](baR) |

## Reverbs and effects

| Module | HP | What it does |
|---|---|---|
| [REI](REI) | 22 | A stereo reverb with eight styles, a shimmer, ducking, an auto gate and a freeze, every control on CV |
| [rICOcHEt](RICOCHET) | 14 | A stereo delay with six characters: digital, tape, BBD, lo-fi, diffuse, reverse |
| [HCTIP](HCTIP) | 3 | An FFT pitch shifter |
| [SPORE](SPORE) | 3 | A granular pitch shifter and time smearer |
| [fREIN](FREIN) | 3 | A tape stop |
| [rabBIT](rabBIT) | 7 | A stereo bit crusher you play bit by bit |
| [BISTROT](BISTROT) | 8 | An 8-bit converter you can patch into |

## Controllers

| Module | HP | What it does |
|---|---|---|
| [MOiRE](MOiRE) | 15 | Stores 16 scenes of 16 CV values and morphs between two of them with one big knob |
| [πlOT](PILOT) | 30 | A 16-control snapshot controller with morphing, the big brother of [MOiRE](MOiRE) |
| [HUITre](HUITre) | 10 | A pattern launcher with 8 slots |
| [sAiSOn](SAISON) | 20 | A pattern launcher with 16 slots |
| [dUKe](dUKe) | 12 | A 4-slider CV controller |
| [fLAME](fLAME) | 10 | A scrolling spectrum display (a waterfall of FFT frames) |

## Common to every module

- **Theme**: right-click any bId°° module and pick a panel colour under **Theme**: Follow Rack (Dark when Rack's View > Use dark panels if available is on, Light otherwise, switching live), Light, Dark or Black. Your choice also becomes the default for the next Bidoo modules you add; until you pick one, new modules follow Rack.
- Panel pictures on these pages are taken with no module running, so displays and screens are blank.
- Polyphony, what is saved with the patch and the expanders are described in the **Notes** section of each page.
- **Removed modules**: [µ](MU) and [dFUZE](dFUZE) were removed in version 2.7.5. Patches that use them open without them. [enCORE](ENCORE) and its [expander](ENCORE-Expander), removed in version 2.7.8, are back since version 2.7.10.
