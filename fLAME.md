# fLAME

![fLAME](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/fLAME.png)

**Visual · Controller** · 10 HP

fLAME is a scrolling spectrum display (a waterfall of FFT frames). Draw a box on it with the mouse: the box picks a frequency band and a slice of time, and OUT gives the amplitude of the signal inside the box. It works as a band-limited envelope follower that you set by drawing, with an optional delay.

## Quick start
1. Patch an audio signal into IN. The spectrum scrolls up from the bottom of the display.
2. Click in the display and drag to draw a box over the bottom rows, across the frequencies you want to follow (for example the kick on the left).
3. Patch OUT to a CV input: it follows the level of that band.

## How to use it
- **Kick follower for ducking**: draw a narrow box at the left edge, on the bottom rows. Patch OUT through an inverting attenuator (for example [VCV 8vert](https://library.vcvrack.com/Fundamental/8vert)) to the CV input of a [VCV VCA](https://library.vcvrack.com/Fundamental/VCA) on a pad, so the pad dips on each kick.
- **Delayed envelope**: draw the box higher up in the display. It then reads older rows, so OUT follows the band as it was some time ago (the top of the display is about 2.7 s old at 48 kHz with size 1024). Use it to make a second sound answer the first.
- **Spectral modulation source**: draw a tall box over the high frequencies of a drum loop. OUT rises with the hi-hats; patch it to a filter cutoff or a wavefolder amount of another voice.
- **Just a nice analyser**: pick FFT size 2048 for finer frequency detail and slower scrolling, and a colour you like.

## Controls
| Control | Range | Description |
|---|---|---|
| FFT SIZE 512 / 1024 / 2048 | 512 / 1024 / 2048 points | FFT frame size. Larger sizes resolve frequencies better and scroll slower. Changing it clears the history. |
| COLOR NaCl / CuCl₂ / CuSO₄ | Yellow / Blue / Green | Colour of the spectrum. |

## Inputs
| Input | Description |
|---|---|
| IN | Audio. A polyphonic cable is summed. |

## Outputs
| Output | Description |
|---|---|
| OUT | Amplitude inside the box, in volts: a 5 V sine inside the box gives 5 V. 0 V when there is no box. |

## Display and mouse
- Each row is one FFT frame; a new row appears every half frame (256, 512 or 1024 samples). The newest row is at the bottom; the display holds 256 rows.
- Low frequencies are on the left and get most of the width; Nyquist is at the right edge. At 48 kHz the middle of the display is around 1.6 kHz.
- The dark shape along the right edge shows, row by row, the amplitude of the band chosen by the box.
- Click to set one corner of the box, drag to size it. A click without a drag removes the box (OUT goes to 0 V).
- OUT is the RMS of the band amplitude over the rows covered by the box. It updates once per row and is smoothed over 5 ms, so it glides from one value to the next instead of moving in steps.

## Notes
- Saved with the patch: the box, the FFT size and the colour.
