# ChUTE

![ChUTE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/ChUTE.png)

**Sequencer** · 9 HP

ChUTE simulates a ball dropped from a height and bouncing until it rests. Each impact opens a gate, and two CV outputs follow the height of the ball. Use it for bouncing-ball rhythms that speed up and fade out, and for decaying modulation.

## Quick start

1. Patch FALL into an envelope or a drum module.
2. Click the round button next to TRIG: the ball drops and the gates accelerate as it bounces.
3. Change ALTITUDE for slower or faster bounces and RESTITUTION for how long it keeps bouncing.
4. Patch a clock or trigger into TRIG to drop the ball again on each trigger.

## How to use it

- **Bouncing-ball percussion**: patch FALL into a Fundamental ADSR (or straight into a drum module trigger) and a clock divider into TRIG. Each trigger starts a new burst of accelerating hits.
- **Decaying accents**: patch TOP into the VCA CV of the same voice, so each new bounce is quieter than the one before.
- **Falling pitch**: patch ALT through a Fundamental VCA or attenuator into a VCO's V/oct input for a pitch that follows the ball's flight.
- **Polyphonic balls**: patch a polyphonic trigger cable (for example from a Fundamental Merge) into TRIG; each channel drops its own ball, and you can give each one a different altitude with a polyphonic ALTITUDE CV.

## Controls

| Control | Range | Description |
|---|---|---|
| ALTITUDE | 0.01-3 m | Drop height. Higher means longer flights and more time between bounces. |
| GRAVITY | 1.62-11.15 m/s² | From the Moon (1.62) to Neptune (11.15). Default 9.80 (Earth). Lower gravity slows everything down. |
| RESTITUTION (coefficient of restitution) | 0-1 | Share of the speed kept at each impact. 0 stops at the first impact, values near 1 bounce for a long time. Default 0.69. |
| Button next to TRIG (drop) | button | Drops the ball, on every channel. |

## Inputs

| Input | Description |
|---|---|
| ALTITUDE (jack left of the knob) | Added to the knob, 1 V = 1 m. The total is clamped to 0.01-10 m. Read when the ball is dropped. Polyphonic. |
| GRAVITY (jack left of the knob) | Added to the knob, 1 V = 1 m/s². Clamped to 1.62-11.15. Polyphonic. |
| RESTITUTION (jack left of the knob) | Added to the knob, 1 V = 0.1. Clamped to 0-1. Polyphonic. |
| TRIG | A rising edge drops the ball again from the top. Polyphonic: one ball per channel. |

## Outputs

| Output | Description |
|---|---|
| FALL | 10 V gate from each impact to the top of the following bounce (at least 1 ms). |
| ALT | Current height of the ball, 0-10 V, where 10 V is the drop height. 0 V when the ball rests. |
| TOP | Height of the last bounce's peak, 0-10 V of the drop height. Steps down at the top of each bounce. 0 V when the ball rests. |

## Display and mouse

- The black screen down the right shows the ball of channel 1 (yellow) falling and bouncing.

## Notes

- The physics runs in real seconds: a 1 m drop on Earth takes about 0.45 s to reach the ground.
- The ball stops when a bounce peaks below 0.1 mm. With RESTITUTION at 1 it never stops on its own; trigger it again to restart.
- A new trigger always restarts the fall, even in the middle of a bounce.
- Polyphony: the channel count follows TRIG. The CV inputs can be mono (shared) or polyphonic.
- Nothing extra is saved with the patch.

## Presets
Four factory presets (right-click > Preset). Patch a trigger into TRIG or click the drop button:
- **Bouncing ball**: the default, 1 m on Earth with a rubber ball: about 20 accelerating hits over 2.5 s.
- **Ping-pong roll**: a 25 cm drop of a very elastic ball: hits 0.4 s apart that tighten into a buzz over 3.5 s, a roll or a speeding ratchet.
- **Moon drop**: 1.5 m in lunar gravity: the first hit 1.4 s after the drop, then a few slow, spaced hits; long, slow CVs on ALT and TOP.
- **Falling delay**: no bounce (restitution 0): one hit 375 ms after each trigger (a dotted 8th at 120 BPM), and a falling curve on ALT.
