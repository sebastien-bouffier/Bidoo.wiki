# LoURdE

![LoURdE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/LoURdE.png)

**Logic · Effect** · 5 HP

LoURdE is a weighted comparator, built like a single artificial neuron. It multiplies three inputs by three weights, adds them up, and outputs a gate while the sum reaches a threshold. Use it to make gates from several CVs at once, or to build rhythms that depend on more than one source.

## Quick start

1. Patch a CV or an LFO into IN1.
2. Turn the first knob (weight 1) to 1.00; the black display beside it shows the value.
3. Set the bottom knob (threshold) to 2.00.
4. OUT is 10 V while 1 x IN1 is at least about 2 V, and 0 V otherwise.

## How to use it

- **Two LFOs, one rhythm**: patch two Fundamental LFOs at different rates into IN1 and IN2, set both weights to 1 and the threshold to about 5. OUT gates only when the two LFOs peak together, giving an irregular pattern that repeats slowly.
- **Majority vote**: patch three gate streams (0/10 V) into IN1-IN3, set every weight to 1 and the threshold to 15. OUT is high when at least two of the three gates are high.
- **Veto input**: with the setup above, set weight 3 to -5. A gate on IN3 then blocks the output whatever the other two do.
- **Evolving threshold**: patch a slow LFO into the small jack next to the threshold knob so the same inputs give denser or sparser gates over time.

## Controls

| Control | Range | Description |
|---|---|---|
| Knob next to IN1, IN2, IN3 (weight 1-3) | -5..+5 | Multiplier for that input. Negative weights subtract. The display on the left shows the weight, CV included. |
| Bottom knob (threshold) | -10..+10 V | Level the weighted sum must reach. Its display shows the value, CV included. |

## Inputs

| Input | Description |
|---|---|
| IN1, IN2, IN3 | Signals to compare. Polyphonic. |
| Small jacks next to the weight knobs (weight CV 1-3) | Added to the weight, 1 V = 1 unit. The total is clamped to -5..+5. Polyphonic. |
| Small jack next to the threshold knob (threshold CV) | Added to the threshold, 1 V = 1 V. The total is clamped to -10..+10 V. Polyphonic. |

## Outputs

| Output | Description |
|---|---|
| OUT | 10 V while weight1 x IN1 + weight2 x IN2 + weight3 x IN3 reaches the threshold, 0 V otherwise. |

## Display and mouse

- The four black displays show, for channel 1, the three weights and the threshold with the CV added.

## Notes

- There is 0.1 of hysteresis: the output turns on when the sum reaches threshold + 0.1 and turns off when it falls below threshold - 0.1. This avoids chatter when the sum sits on the threshold.
- With every weight at 0 (the default), the sum is 0, so OUT is 10 V for any threshold at or below -0.1 V and 0 V above.
- Polyphony: the channel count follows the widest input, weight and threshold CVs included (a polyphonic CV with mono inputs gives one voice per CV channel). A mono cable is shared by every channel.
- Nothing extra is saved with the patch.
