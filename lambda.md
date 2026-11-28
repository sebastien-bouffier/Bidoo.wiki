# lambda

![lambda](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/lambda.png)

**Logic · Sample and hold** · 3 HP

lambda (λ on the panel) is a six-stage analog shift register. On each clock it samples IN into the first output and moves every held value one output down. Use it for canons: one melody, played by several voices, each one step behind the previous.

## Quick start

1. Patch a clock into CLK.
2. Patch a CV (a random source or a sequencer's pitch) into IN.
3. Patch the first OUT into a VCO's V/oct and the second OUT into another VCO.
4. The second voice plays what the first one played one clock earlier.

## How to use it

- **Canon from one sequence**: patch a sequencer's pitch CV into IN and its clock into CLK. Send the first, third and fifth OUT to three VCOs: each voice repeats the melody two steps after the one before.
- **Random harmony**: patch Fundamental Random (or Noise) into IN through a Fundamental Quantizer, clock CLK with [[tOCAnTe]], and use the six outputs as six voices of a slowly shifting chord.
- **Delayed modulation**: patch an LFO into IN and a fast clock into CLK; the outputs give stepped copies of the LFO, each delayed by one more clock, to modulate several parameters in a chase.
- **Polyphonic shift register**: patch a polyphonic CV into IN and a polyphonic clock into CLK; each channel shifts on its own clock. A mono CV with a polyphonic clock gives one register per clock channel, all sampling the same CV.

## Inputs

| Input | Description |
|---|---|
| CLK | Clock. A rising edge (above 1 V, re-armed below 0 V) shifts the stages. Polyphonic: one clock per channel, or a mono clock for all channels. |
| IN | CV to sample. Polyphonic: one CV per channel, or a mono CV sampled by every channel. |

## Outputs

| Output | Description |
|---|---|
| OUT 1-6 (top to bottom) | Stage 1 holds the latest sample, stage 2 the one before, and so on down to stage 6. As many channels as the wider of IN and CLK. |

## Notes

- The held values of all six stages, for all 16 channels, are saved with the patch, so a patch reopens with the same notes. Values read back from a patch are kept within ±12 V, so a damaged patch cannot put huge voltages on the outputs.
- The values are passed through unchanged: no quantizing, no slew.
- There is no reset input; the stages only change on a clock. Initialize (right-click) clears them.
