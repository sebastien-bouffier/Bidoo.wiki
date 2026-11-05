# µ

![µ](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/MU.png)

**Logic · Sequencer** · 5 HP

µ is one step of a sequencer. When it starts, it plays its gates (with ratchets) and its CV for the length of the step, then sends an end-of-step pulse to start the next µ. Chain several µ to build a sequence of any length and shape, with branches, probabilities and per-step timing. When idle, a µ passes its gate and CV inputs straight through, so the whole chain ends on one gate and one CV output.

## Quick start

1. Add four µ side by side.
2. Chain them: the BPM output (clock icon, right) of each µ into the BPM input (clock icon, left) of the next one. The first µ sets the tempo.
3. Chain the steps: the end-of-step output (power icon, right) of each µ into the step-start input (power icon, left) of the next one, and the last one back into the first.
4. Chain the bridges: the gate output (bottom-but-one row, right) of each µ into the gate input of the next, same for the CV (bottom row). Patch the last µ's gate and CV outputs into an envelope and a VCO.
5. Set a different CV on each µ, then click the START button (top left) of the first µ.

## How to use it

- **Loop of steps with different lengths**: in the chain above, set SL to 100 % on most steps and 50 % or 150 % on others. 100 % is one beat; values with decimals (via the fine SL knob) give swing.
- **Branching sequence**: patch the alt end-of-step output (fork icon) of a µ to the start of a different µ than its normal successor, and raise ALT. With ALT at 30 %, the sequence takes the other path about one time in three.
- **Ratchets and rolls**: raise COUNT to 4 and DIST to 25 % for four even hits in the step; set TL above DIST to get one long gate.
- **Follow a clock**: on the first µ, choose **Clock to follow, 24 PPQN** in the context menu and patch a 24 PPQN clock into BPM. The tempo is measured and passed down the chain, and START waits for the next beat. With [[tOCAnTe]], use **Clock to follow, 4 PPQN** with its /16 output.
- **Transpose another sequence**: patch the gate and CV of another sequencer into the gate and CV bridge inputs of the first µ in the loop. Idle steps pass it through; a playing step replaces it, or, with CV stack on, adds its CV to it (a transposition) and, with gate stack on, lets its gates through next to its own.

## Controls

| Control | Range | Description |
|---|---|---|
| START (top-left button) | button | Starts the step. When following a clock, waits for the next beat (the light stays on while it waits). Ignored while the step is playing. |
| MUTE (top-right button) | Off / On | Silences this step's gates. The step still runs, outputs its CV and starts the next one. Red light when muted. |
| BPM (upper left) | 1-800 | Tempo in whole BPM. Used when the BPM input is unpatched (or while a followed clock is not measured yet). |
| BPM (lower left, fine) | 0.00-0.99 | Adds hundredths of a BPM. |
| SL (upper right, step length) | 0-1600 % | Step length in percent of a beat, in whole percent: 100 % = one beat, 50 % = half a beat, 400 % = four beats. |
| SL (lower right, fine) | -0.50..+0.50 | Adds hundredths of a percent to the step length (the tooltip shows this as -50..50 %). |
| TL (trigs length) | 0-100 % of the step | Length of each gate. At least 1 ms, so 0 % gives a trigger. |
| T0 (trigs offset) | 0-100 % of the step | Delay before the first gate. |
| CV | -5..+5 V | CV of the step. |
| PROB (step probability) | 0-100 % | Chance that the step plays its gates. Drawn when the step starts. |
| ALT (alt end-of-step probability) | 0-100 % | Chance that the step ends on the alt end-of-step output instead of the normal one. Drawn when the step starts. |
| COUNT (trigs count) | 1-64 | Number of gates (ratchets) in the step. |
| DIST (trigs distance) | 0-100 % of the step | Spacing between ratchets. At 0 % only one gate plays. |
| Button between the gate jacks (gate stack) | Off / On | While the step plays, also lets the incoming gates through, added to its own. Blue light when on. |
| Button between the CV jacks (CV stack) | Off / On | While the step plays, adds the incoming CV to its own. Blue light when on. |

## Inputs

All inputs are mono.

| Input | Description |
|---|---|
| BPM (clock icon, left) | Tempo as 1V/oct, 0 V = 120 BPM (from the previous µ). Replaces the BPM knobs. Or, in clock-follow mode (context menu), a clock to follow. |
| Step start (power icon) | A rising edge starts the step. Ignored while the step is playing. |
| Inhibit (skull icon) | A rising edge stops the step at once. No end-of-step pulse is sent, so the chain stops here. |
| Trigs length CV (ruler icon) | Added to TL, 10 V = 100 %. |
| Trigs offset CV (hourglass icon) | Added to T0, 10 V = 100 %. |
| CV mod (lightning icon, centre) | Added to the CV knob, in volts. The total is clamped to -10..+10 V. |
| Trigs count CV (+ icon) | Added to COUNT, 10 V = 64. |
| Trigs distance CV (right of the + jack) | Added to DIST, 10 V = 100 %. |
| Gate bridge in (bottom-but-one row) | Gates from the previous µ, passed through while this step is idle. |
| CV bridge in (bottom row) | CV from the previous µ, passed through while this step is idle. |

## Outputs

| Output | Description |
|---|---|
| BPM (clock icon, right) | The tempo in use, as 1V/oct (0 V = 120 BPM), for the next µ. |
| End of step (power icon) | 1 ms, 10 V pulse at the end of the step. The green light beside it flashes. |
| Alt end of step (fork icon) | Same pulse, sent instead of the normal one when the ALT draw wins. Its green light flashes. |
| Gate bridge out | While the step plays: its own gates (plus the incoming ones with gate stack on). While idle: the incoming gates, clamped to 0-10 V. |
| CV bridge out | While the step plays: its CV (plus the incoming CV with CV stack on), clamped to -10..+10 V. While idle: the incoming CV, or this step's own CV if nothing is patched to the CV bridge input. |

## Display and mouse

- Hover over a knob or a jack: the display shows its name and its current value (for jacks, the voltage). Before any hover it reads "Have fun !!!".
- The small light at the top centre shows the step: red while one of its gates is playing, blue while the step is running between gates.

## Context menu

- **BPM input / 1V/oct CV (0 V = 120 BPM)**: the BPM input reads a tempo CV (default).
- **BPM input / Clock to follow, 1, 2, 4, 8, 12, 24, 48 or 96 PPQN**: the BPM input reads a clock. Its tempo is averaged over the last few beats; the average restarts when the tempo jumps by more than 1 %. If the clock stops for four intervals, the next clock is treated as a beat. START then waits for the next beat.

## Notes

- Step timing is counted in samples, and rounding is carried to the next step, so a chain of µ keeps the tempo exactly over time.
- A step that loses its PROB draw still runs for its full length, outputs its CV and sends its end-of-step pulse. Only its gates are skipped.
- Ratchets past the end of the step are cut. The gate always drops one sample before the end of the step, so the next step's gate is a new edge.
- Tempo range: 1-1000 BPM from the BPM input; 1-800 from the knob.
- Saved with the patch: the gate stack, CV stack and mute states, and the BPM input mode with its PPQN.
- Bypassing a µ passes the gate and CV bridges straight through.
- Initialize stops the step and clears the stack and mute buttons.
