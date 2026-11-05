# DilEMO

![DilEMO](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/DilEMO.png)

**Logic** · 5 HP

DilEMO is a set of logic gates: AND, OR and XOR with two inputs each, their inverted versions, and a NOT. One THRESHOLD knob sets the voltage above which an input counts as high. Use it to combine rhythms, build conditional triggers, or turn any CV into gates.

## Quick start

1. Set THRESHOLD to about 1 V for ordinary 0/10 V gates.
2. Patch two gate streams into the two IN jacks of the top block.
3. Use && for "both high" and !&& for its inverse.
4. Do the same with the || block (either high) or the ^ block (only one high).

## How to use it

- **Combine two rhythms**: patch two clock divisions (for example /4 and /12 of [[tOCAnTe]]) into the && block to keep only the hits they share, or into the ^ block to keep only the hits that do not coincide.
- **Gate a rhythm on and off**: patch a trigger stream into the first AND input and a slow square LFO (Fundamental LFO) into the second. The triggers pass only while the LFO is high.
- **CV to gate**: patch an LFO or random CV into the NOT input, set THRESHOLD, and use ! as a gate that is high whenever the CV is below the threshold.
- **Note on/off flip**: patch a sequencer gate into the bottom IN and use ! to open a drone VCA (Fundamental VCA) only while the sequence is silent.

## Controls

| Control | Range | Description |
|---|---|---|
| THRESHOLD | 0-10 V | Level that separates low from high, for every input. There is 0.1 V of hysteresis on each side. |

## Inputs

| Input | Description |
|---|---|
| IN, IN (first block) | The two inputs of the AND gate. Polyphonic. |
| IN, IN (second block) | The two inputs of the OR gate. Polyphonic. |
| IN, IN (third block) | The two inputs of the XOR gate. Polyphonic. |
| IN (bottom) | Input of the NOT gate. Polyphonic. |

## Outputs

| Output | Description |
|---|---|
| && | AND: 10 V when both inputs are high. |
| !&& | NAND: the inverse of &&. |
| \|\| | OR: 10 V when at least one input is high. |
| !\|\| | NOR: the inverse of \|\|. |
| ^ | XOR: 10 V when exactly one input is high. |
| !^ | XNOR: the inverse of ^. |
| ! | NOT: 10 V when the input is low. |

## Notes

- An input turns high above THRESHOLD + 0.1 V and turns low again at or below THRESHOLD - 0.1 V. With THRESHOLD at its default of 0 V, an input must go below -0.1 V to count as low, so a 0/10 V gate that returns to 0 V stays high. Set THRESHOLD to 1 V or more for unipolar gates.
- An unpatched input is 0 V, so with the default threshold it is low; with the NOT block unpatched, ! sits at 10 V.
- Polyphony: each block has as many channels as its widest input. A mono input is shared by every channel.
- Inverted outputs (!&&, !||, !^, !) are 10 V when their block has nothing patched.
- Nothing extra is saved with the patch.
