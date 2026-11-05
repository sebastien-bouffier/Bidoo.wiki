# Σ multiprise :)

![Σ multiprise :)](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/SIGMA.png)

**Multiple** · 5 HP

Σ is six small mixers in one panel: each block of three inputs is summed into the output just below it. Use it to merge triggers, add CVs together, or mix a few audio signals without a full mixer.

## Quick start

1. Patch two or three signals into the three inputs of one black block.
2. Take their sum from the red output under that block.
3. Use the other five blocks the same way.

## How to use it

- **Merge trigger streams**: patch the kick, snare and hat triggers of three sequencers into one block and send the sum to a single drum voice or envelope. Coinciding triggers add up to 20 V or 30 V, which most trigger inputs treat as one trigger.
- **Add an offset or vibrato to a pitch**: patch a sequencer's V/oct, a Fundamental LFO through an attenuator, and a transpose CV into one block, then patch the sum into a VCO.
- **Quick audio mix**: patch three VCO outputs into one block for a raw sum. There is no level control, so lower the levels downstream (Fundamental VCA or Mixer).
- **Polyphonic sum**: patch a polyphonic pitch cable and a mono transpose CV into the same block; the mono CV is added to every channel.

## Inputs

| Input | Description |
|---|---|
| Three inputs of each block (6 blocks) | Summed into the output below the block. Polyphonic. |

## Outputs

| Output | Description |
|---|---|
| Output under each block (6 outputs) | Sum of the three inputs above it, in volts, with no clipping. |

## Notes

- Blocks are numbered top to bottom, left column (sums 1-3) then right column (sums 4-6), as shown in the port tooltips.
- Polyphony: each output has as many channels as its widest input. A mono input is added to every channel. An output with nothing patched above it carries no channel.
- No attenuation and no clipping: three 10 V signals give 30 V.
- Nothing extra is saved with the patch.
