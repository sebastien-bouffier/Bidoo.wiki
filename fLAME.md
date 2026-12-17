# fLAME

![fLAME](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/fLAME.png)

**Visual · Controller** · 10 HP

fLAME is a stereo scrolling spectrum display (a waterfall of FFT frames). Draw a box on it with the mouse: the box picks a frequency band and a slice of time. AMP L and AMP R give the amplitude of each side inside the box, and BAND L and BAND R give the audio itself, filtered to the box's band. It works as a band-limited envelope follower and a band-pass filter that you set by drawing.

## Quick start
1. Patch an audio signal into IN L (and IN R for stereo). The spectrum scrolls up from the bottom of the display.
2. Click in the display and drag to draw a box over the bottom rows, across the frequencies you want to follow (for example the kick on the left).
3. Patch AMP L to a CV input: it follows the level of that band. Patch BAND L to a mixer to hear only that band.

## How to use it
- **Kick follower for ducking**: draw a narrow box at the left edge, on the bottom rows. Patch AMP L through an inverting attenuator (for example [VCV 8vert](https://library.vcvrack.com/Fundamental/8vert)) to the CV input of a [VCV VCA](https://library.vcvrack.com/Fundamental/VCA) on a pad, so the pad dips on each kick.
- **Delayed envelope**: draw the box higher up in the display. It then reads older rows, so AMP follows the band as it was some time ago (the top of the display is about 2.1 s old at 48 kHz with size 1024). Use it to make a second sound answer the first.
- **Spectral modulation source**: draw a tall box over the high frequencies of a drum loop. AMP rises with the hi-hats; patch it to a filter cutoff or a wavefolder amount of another voice.
- **Band splitter**: draw a box over the low end and patch BAND L and BAND R to an effect, to treat only the bass of a stereo mix. The box's height does not matter for BAND, only its left and right edges.
- **Stereo follower**: with a different sound on each side, AMP L and AMP R follow each side on its own, for example to pan or duck one side from the other.
- **Just a nice analyser**: pick FFT size 2048 for finer frequency detail and slower scrolling, and a colour you like.

## Controls
| Control | Range | Description |
|---|---|---|
| FFT SIZE 512 / 1024 / 2048 | 512 / 1024 / 2048 points (round buttons) | FFT frame size. Larger sizes resolve frequencies better and scroll slower. Changing it clears the history. The size in use is lit orange. |
| COLOR NaCl / CuCl₂ / CuSO₄ | Yellow / Blue / Green (round buttons) | Colour of the spectrum. The colour in use is lit: NaCl in orange, CuCl₂ in its flame's blue, CuSO₄ in its flame's green. |

## Inputs
| Input | Description |
|---|---|
| IN L | Left audio. A polyphonic cable is summed. Older patches keep their cable here. |
| IN R | Right audio. A polyphonic cable is summed. When it is not connected, the right side is a copy of the left. |

## Outputs
| Output | Description |
|---|---|
| BAND L, BAND R | The audio of each side, filtered to the frequencies the box covers: a steep high-pass at its left edge and a steep low-pass at its right edge (48 dB per octave, no latency). Full level inside the band, up to 8 V; above that a soft limit keeps the output under 10 V (since 2.7.17), so a loud polyphonic cable summed at the input cannot send tens of volts. A box from the left edge of the display has no high-pass, one up to the right edge has no low-pass. Silent when there is no box. The edges glide when you move the box, so dragging it doesn't click. |
| AMP L, AMP R | Amplitude of each side inside the box, in volts: a 5 V sine inside the box gives 5 V, kept within 0 to 10 V. 0 V when there is no box. With nothing in IN R, AMP R equals AMP L. Older patches keep their AMP L cable (it was OUT). |

## Display and mouse
- The display shows both sides at once: for each frequency, the RMS of left and right. A mono signal looks the same as one side alone.
- The bright curve at the bottom is the live spectrum. It is redrawn on every screen frame, rises fast and falls back smoothly, and gets a new FFT at least every 512 samples (about 94 times a second at 48 kHz, at every size). The thin line above it is a peak hold: it stays for about half a second, then falls slowly.
- Behind it, the history scrolls up as a waterfall. Each row is one FFT frame; a new row appears every half frame (256, 512 or 1024 samples). The newest row is at the bottom; the display holds 200 rows. Older rows fade out, so the present stands out and the past gives context.
- Heights are in dB, from -90 dBFS (flat) to 0 dBFS, where 0 dBFS is a 10 V sine. Quiet partials and the noise floor are visible, not only the loud peaks.
- Low frequencies are on the left and get most of the width; Nyquist is at the right edge. At 48 kHz the middle of the display is around 1.6 kHz.
- Three scales help to read it: the age of the history on the left (in seconds, the present at the bottom), the frequency along the bottom, and the live curve's level in dB on the right.
- The dark shape along the right edge shows, row by row, the amplitude of the band chosen by the box.
- Click to set one corner of the box, drag to size it. A click without a drag removes the box (AMP goes to 0 V, BAND goes silent).
- AMP is the RMS of the band amplitude over the rows covered by the box. It updates once per row and is smoothed over 5 ms, so it glides from one value to the next instead of moving in steps.

## Notes
- Saved with the patch: the box, the FFT size and the colour.
- Rack's bypass (Ctrl+E) passes IN L and IN R straight to BAND L and BAND R.
