# EMILE

![EMILE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/EMILE.png)

**Oscillator and sampler** · 9 HP

EMILE turns an image into sound. It plays one row of pixels at a time, the row under the position. Load a PNG, or draw the image straight in EMILE's screen. The row can be read two ways:

- **Harmonics** (a new EMILE): the row is one cycle of a waveform. Left to right, the row is cut into bands, and each band is the level of one harmonic of the note set by V/O and TUNE. V/O plays notes, the picture is the timbre, and moving the position morphs the timbre.
- **Spectrum** (EMILE before 2.7.11, and patches made with it): the row is a spectrum. The left edge is the lowest frequency, the right edge the highest, and each pixel's brightness is the level of that frequency. It plays the picture like a spectrogram turned on its side: good for drones, pads and noisy textures. V/O shifts every frequency, so it changes the colour of the sound rather than playing a note.

Switch between them with right-click > **Image read as**.

## Quick start
1. Patch **OUT** to a mixer and a V/OCT into **V/O** (VCV MIDI-CV, a sequencer).
2. Right-click the panel and choose **Load image (png)**, or click the pencil under the screen and draw.
3. You hear the row under the blue line, at the note on V/O (C4 at 0 V). Turn **POS** to move through the image, or patch an LFO into the POS input.
4. **CURVE** sets how many harmonics the row is cut into, **GAIN** the level and the drive, **TUNE** the octave.

## How to use it
- **A drawn oscillator**: click the pencil, pick a colour and draw on the black canvas. In harmonics mode, x is the harmonic number and the brightness its level: a bright patch on the left gives the low harmonics (round tones), on the right the high ones (bright, buzzy).
- **A timbre that moves**: draw different shapes from top to bottom (or use the gradient tool vertically), then sweep POS with a slow LFO. The timbre morphs from one row to the next, and the note stays where V/O puts it.
- **Classic waveforms by hand**: a gradient from right to left (bright at the left) gives a falling series of harmonics, close to a saw; a few bright columns give an organ-like tone.
- **Play it from a keyboard**: EMILE has no envelope. Put a VCA with an ADSR after OUT.
- **The spectrogram way**: right-click > Image read as > Spectrum, load a photo and scan it with a slow ramp into POS. A thin vertical line gives a steady partial, a slanted line a glide, noise gives noise.

## Controls
| Control | Range | Description |
|---|---|---|
| RED / GREEN / BLUE / ALPHA buttons | On / Off | Which channels of the image are heard. A pixel's level is the average of the channels that are on. Lit orange when on; all on for a new module, and Initialize turns them on again. EMILE is silent with all four off. |
| TUNE | -4..+6 octaves | The octave, added to V/O. In harmonics mode it moves the note; in spectrum mode it shifts every frequency. |
| POS (position) | 0-100 % | The row being played: 0 % = top row, 100 % = bottom row. |
| CURVE | 0.01-0.1 | Harmonics mode: how many harmonics the row is cut into, from 16 (left) to 256 (right); about 55 at the default. Spectrum mode: how the width maps to frequency (low values squeeze the picture toward the bass). The knob's tooltip follows the mode. |
| GAIN | x0.1 - x10 | Output level before a soft saturation. High values add drive. |

## Inputs
| Input | Description |
|---|---|
| Colour toggle inputs (under each button) | A trigger (rising edge above about 1 V) toggles that channel, like pressing its button. |
| V/O | 1V/oct, added to TUNE. In harmonics mode the fundamental is C4 at 0 V, and each volt is an octave. |
| POS | Bipolar, added to the POS knob: 1 V moves a tenth of the image, so a ±5 V LFO with the knob in the middle sweeps the whole image. |
| CRV | Added to CURVE: 10 V = +0.09 (0 to 10 V). |

## Outputs
| Output | Description |
|---|---|
| OUT | Mono audio, softly limited to about ±5 V. A black row is silent; in harmonics mode a row's brightest harmonic sets the level. |

## Drawing in the screen
The strip under the screen is always there. From left to right:

| Cell | What it does |
|---|---|
| Pencil | Drawing on or off (yellow when on). When on, the mouse draws in the screen. |
| Seven colours | White, red, green, blue, yellow, cyan, magenta. A colour writes the channels it is made of (yellow = red + green, cyan = green + blue, magenta = red + blue), so with the RED / GREEN / BLUE buttons you can hear the colours apart. |
| Eraser | Paints black. |
| Gradient | Drag from where the gradient starts at nothing to where it reaches the colour. It covers the whole canvas and adds to the drawing (each pixel keeps the brighter value). Horizontal: a timbre whose harmonics rise or fall evenly. Vertical: a timbre that changes as POS moves. |
| Cross | Clears the canvas. |

Picking a colour, the eraser or the gradient turns drawing on. With drawing on:
- left-drag paints with the tool, right-drag erases, **Shift**+drag draws a straight line;
- the mouse wheel over the screen sets the brush size (1, 2, 4, 8, 16, 32 px); a circle under the mouse shows it;
- you hear the drawing as you draw;
- **Ctrl+Z** undoes a stroke, a gradient or a clear, and **Ctrl+Shift+Z** redoes it, through Rack's own history (Edit menu too).

The first stroke starts from the image shown: a loaded picture becomes a canvas of at most 512 px on its long side (a bigger image is replaced by that smaller copy once you draw on it). With no image, the canvas is 256 × 256, black.

## Presets
Right-click > Preset. Each one loads an image shipped with the plugin (harmonics mode); draw on it to start your own.
- **Saw**: 32 harmonics at 1/k, the classic bright saw.
- **Square bass**: odd harmonics only, an octave down.
- **Drawbar organ**: 16', 8' and 5 1/3' full, a little 4' and 2'.
- **Filter sweep on POS**: a saw at the top closing to a sine at the bottom; an envelope or LFO on POS sweeps it like a low-pass.
- **PWM on POS**: a pulse from 50 % (top) to 5 % (bottom); an LFO on POS is pulse width modulation.
- **Vowels on POS**: a, e, i, o, u from top to bottom, for notes around C3; sweep POS slowly.
- **Glass**: odd high partials over a quiet fundamental, an octave up.
- **Harmonic stairs**: the harmonics come in one by one down the image; a ramp on POS builds the tone up.

## Context menu
- **Load image (png)**: opens a file dialog in the folder of the last image. PNG files up to 25 megapixels. Loading a file replaces the drawing.
- **Save drawing as PNG...**: writes the canvas to a file.
- **Image read as**: Spectrum (each column a fixed frequency) or Harmonics of the V/O note (a waveform).
- **Draw on the screen**: the same switch as the pencil.
- **Tool**: Brush, Eraser, Line, Gradient. **Brush size**: 1 to 32 px. **Colour**: the seven colours. **Intensity**: 25, 50, 75 or 100 %: how bright the brush paints.
- **New canvas**: 64 × 64 to 512 × 512, black. **Clear canvas**.

## Notes
- Not polyphonic: all inputs and the output are mono.
- Harmonics mode rebuilds the waveform every 256 samples (about 5 ms at 48 kHz) and crossfades from the previous one, so moving POS or drawing changes the timbre smoothly. Harmonics above half the sample rate are left out, so high notes don't alias.
- Spectrum mode builds a new spectrum every 1024 samples (about 21 ms) with an inverse FFT of 4096 points and 4 overlapping frames; each frequency keeps its phase from frame to frame, so steady columns give steady tones.
- An empty or erased part of the canvas is transparent as well as black, so it stays silent with the ALPHA button on.
- Saved with the patch: the image's path, the four buttons, the mode and, for a drawing, the drawing itself (drawing.png in the patch's folder). Patches saved before 2.7.11 open in spectrum mode, as they sounded. The tool and its settings are not saved.
