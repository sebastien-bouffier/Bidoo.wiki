# fREIN

![fREIN](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/FREIN.png)

**Effect** · 3 HP

fREIN is a tape stop. A STOP trigger slows the signal down to a halt, like a turntable or tape machine losing power, then stays silent. A START trigger spins it back up to speed and returns to the live input. It is polyphonic.

## Quick start
1. Patch a signal into IN and OUT to your mixer. The LED is green: the signal passes.
2. Press STOP: the sound slows down and stops. The LED is blue while the tape moves, red once stopped.
3. Press START: the sound spins back up and the LED turns green again.
4. Turn TIME to set how long the stop and the spin-up take (0.5 to 3 s).

## How to use it
- **Break at the end of a bar**: patch a trigger from a clock divider or a sequencer step (for example VCV SEQ-3 or [[tOCAnTe]]) into STOP, and another one a beat or two later into START.
- **Long dive**: turn TIME to 3 s and stop a whole mix bus for a slow wind-down.
- **Random brakes**: patch VCV Bernoulli Gate (or any random trigger source) into STOP, and the clock into START, so only some bars get the brake.

## Controls
| Control | Range | Description |
|---|---|---|
| STOP | Button | Starts a tape stop. |
| START | Button | Spins the tape back up. Only works while stopping or stopped. |
| TIME (stop/start time) | 0.5-3 s | Time to slow down to a halt, and to spin back up. Higher is slower. |

## Inputs
| Input | Description |
|---|---|
| STOP | Trigger: same as the STOP button. |
| START | Trigger: same as the START button. |
| TIME CV | Added to the knob: 0-10 V = +0-2.5 s. The total stays within 0.5-3 s. |
| IN | Audio, polyphonic. |

## Outputs
| Output | Description |
|---|---|
| OUT | Audio, same channel count as IN. |

## Notes
- The LED at the top: green when the input passes, blue while the tape slows down or spins up, red when stopped.
- The time is read when the trigger arrives; moving TIME during a stop does not change it.
- After STOP the output stays silent until START.
- START plays from the moment it is pressed, slowed down at first. Once up to speed, the output crossfades to the live input over 10 ms (equal-power).
- The sound fades in and out over the slowest tenth of the speed, so there is no click at the stop. Every STOP and START, even in the middle of a stop or spin-up, crossfades from the last output over 5 ms, so there is no click there either.
- A new STOP during a stop or spin-up starts a new stop from full speed.
- Rack's bypass passes IN to OUT. The state (playing or stopped) is not saved with the patch.
