# MS

![MS](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/MS.png)

**Effect · Utility** · 3 HP

MS converts stereo between left/right and mid/side. The top half encodes L/R into M/S, the bottom half decodes M/S back into L/R. Process mid and side apart in between to change the stereo width or treat the centre and the sides differently.

## Quick start

1. Patch a stereo signal into the two LR inputs at the top.
2. Patch the two MS outputs into the two MS inputs below them.
3. Take the result from the two LR outputs at the bottom: it is identical to the input.
4. Now put something between the MS outputs and MS inputs (see below).

## How to use it

- **Stereo width**: put a Fundamental VCA (or any level control) on the side signal only, between the second MS output and the second MS input. Less side narrows the image, more side widens it.
- **Mono-safe bass**: patch the side signal through a high-pass filter (for example [[pErCO]]) so the low end stays in the centre.
- **Compress the centre only**: run the mid signal through [[mINIBar]] while the side goes straight through, then decode.
- **Mono check**: listen to the first MS output alone to hear the mono sum ((L+R)/2) of your mix.

## Inputs

| Input | Description |
|---|---|
| LR (top pair: left, right) | Stereo input to encode. Polyphonic. |
| MS (middle pair: mid, side) | Mid and side to decode. Polyphonic. |

## Outputs

| Output | Description |
|---|---|
| MS (upper red pair: mid, side) | Mid = (L+R)/2, side = (L-R)/2. |
| LR (bottom pair: left, right) | Left = M+S, right = M-S. |

## Notes

- Encoding then decoding gives back exactly the original signal, with no level change.
- The two halves are independent: you can use only the encoder or only the decoder.
- Polyphony: each half has as many channels as its widest input. A mono input is shared by every channel. A half with nothing patched outputs no channel.
- Nothing extra is saved with the patch.
