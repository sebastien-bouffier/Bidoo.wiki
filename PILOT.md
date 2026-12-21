# πlOT

![πlOT](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/PILOT.png)

**Controller** · 30 HP

πlOT is a 16-control snapshot controller with morphing, the big brother of [[MOiRE]]. It holds 16 banks of 16 scenes. Each control can morph, jump, fire gates or output quantized notes. A built-in sequencer walks through the scenes by itself on each trigger, morphing from one to the next at a set speed, along a straight line or a Bezier curve. You can also record knob movements into the scenes.

## Quick start
1. Patch a few CV OUTPUTS to parameters of a voice.
2. Grab and turn some of the 16 big knobs, then press **S** in the top SCENE block: the values go into the top scene (01).
3. Press **►** in the bottom SCENE block to select scene 02, set the knobs differently and press the bottom **S**.
4. Click the red MORPH knob once to hand the knobs back to the morph, then turn it: everything glides from the bottom scene (0%) to the top scene (100%).
5. To let πlOT run on its own: press TYPE until the display shows **►**, set LENGTH to the number of scenes you use, and send a clock into the TRIG input.

## How to use it
- **Self-running scene sequence**: TYPE on ►, WAIT on blue, LENGTH on 04, a slow clock (for example from [[tOCAnTe]]) into TRIG. Each trigger morphs to the next scene in SPEED time; with WAIT blue, triggers that arrive before the morph has finished are ignored, so set SPEED shorter than the clock period.
- **Rhythms from scenes**: click the upper LED (TRIG TYPE) of a control until it is green. Each accepted trigger fires a gate on that output; the knob value sets the gate length (short at low values, up to 1 s at 100%). Patch it to a [VCV ADSR](https://library.vcvrack.com/Fundamental/ADSR) gate input, and store different lengths, or 0 for no gate, in each scene.
- **Melodies**: set a control to red or orange (TRIG TYPE LED), then right-click its knob and choose a **Root note** and a **Scale**. Patch its output to a [VCV VCO](https://library.vcvrack.com/Fundamental/VCO) V/OCT. Red jumps from note to note at the end of each morph; orange walks through the scale notes during the morph.
- **Chained banks**: drive the BANK input with a slow stepped CV (0.625 V per bank) to switch whole sets of 16 scenes, for example per song part. Copy a bank first (hover the BANK knob and press C, then V on another bank) and edit the copy.
- **Recording a gesture**: TYPE ►, WAIT blue, click the knob you want to record, press REC and keep triggering. After two passes over the scenes the REC light turns red: now the knob value at each scene arrival is written into that scene, for one full pass.

## Controls

### Morphing
| Control | Range | Description |
|---|---|---|
| CURVE (button and light) | Linear (yellow) / Bezier (blue) | Shape of the morph for blue and orange controls. The display shows the curve in the same colour. |
| SPEED (Move time) | 60 s .. 1 ms | Time the sequencer takes to morph from one end to the other. Turn right for faster; centre is about 0.25 s. |
| Curve points A X, A Y, B X, B Y (four trimpots under the display) | X: -1..2, Y: -5..5 | Control points of the Bezier curve. Only used when CURVE is blue. |
| MORPH (red knob) | 0-100% | 0% = bottom scene, 100% = top scene. Clicking it releases every overridden control. Holding it pauses the automatic morph. |
| ▲ button | button | Go to the top scene: sets MORPH to 100%. |
| ▼ button | button | Go to the bottom scene: sets MORPH to 0%. |

### Scenes (top block and bottom block, same layout)
| Control | Range | Description |
|---|---|---|
| Display | 01-16 | The top or bottom scene. |
| S | button | Saves the 16 knob values into this scene (current bank) and releases every overridden control. |
| First ? | button | Fills this scene with random values. |
| Second ? | button | Fills this scene with random values and gives each control a random type (any of the five). |
| Scene knob | 1-16 | Selects the scene directly. |
| ◄ / ► | buttons | Previous / next scene, wrapping within LENGTH. |
| * | button | Random scene within LENGTH. |

### Bank and sequencer
| Control | Range | Description |
|---|---|---|
| BANK | 1-16 | Selects one of 16 banks of 16 scenes. Shown in the display. |
| TYPE (move type) | ► / ◄ / ►◄ / ►* / ►? / Ф | How the sequencer picks the next scene. See Sequencer below. Default Ф. |
| LENGTH | 1-16 scenes | Number of scenes the sequencer and the ◄ ► * buttons use (scenes 01 to LENGTH). |
| WAIT (button and light) | Blue / Yellow / Red | When triggers are accepted and when jump and gate controls act. See Sequencer below. |
| TRIG | button | Moves the sequencer one step, same as the TRIG input. |
| REC (button and light) | button | Arms recording. See Recording below. |

### Controls grid
| Control | Range | Description |
|---|---|---|
| Control 1-16 (big knobs) | 0-100% | Show the current value of each control; grab one to override it. The knob colour follows the value and blinks while overridden. |
| TRIG TYPE 1-16 (upper LED) | Blue / Yellow / Green / Red / Orange | Control type, cycles on each click. See Control types. |
| VOLTAGE 1-16 (lower LED) | Blue: 0 to 10 V / Yellow: -5 to 5 V | Output range of blue, yellow and green controls. |

## Inputs
| Input | Description |
|---|---|
| SPEED CV | Added to SPEED: 0-10 V sweeps the full range (towards faster). |
| A X, A Y, B X, B Y CV | Added to the curve point trimpots, 1 V per unit. |
| Morph (between the ▲ ▼ buttons and the red knob) | Added to MORPH: 0-10 V = 0-100%. While patched, the automatic morph is off; triggers still change scenes. |
| ▲ trigger (upper small jack left of the buttons) | Same as the ▲ button. |
| ▼ trigger (lower small jack) | Same as the ▼ button. |
| Scene CV (first jack of each SCENE block) | When patched, it replaces the scene knob: 0.625 V per scene, clamped to LENGTH. The ◄ ► * buttons and inputs of that block are then ignored. |
| ◄, ►, * triggers (other jacks of each SCENE block) | Same as the buttons above them. |
| BANK CV | Added to the BANK knob: 0.625 V per bank. |
| TRIG | Trigger: moves the sequencer one step. |
| RESET | Only in TYPE ►: sets the bottom scene to 01, the top scene to 02, MORPH to 0%. The next TRIG morphs to scene 02. |

## Outputs
| Output | Description |
|---|---|
| CV OUTPUTS 1-16 | One output per control. Voltage depends on the control type and its VOLTAGE setting. |
| POLY | The 16 outputs on one 16-channel cable. |

## Control types
Click the upper LED of a control to cycle through the five types. Types are per control and shared by all scenes and banks.

- **Blue (morph)**: the value slides with MORPH between the bottom and top scene values, following CURVE. Output 0 to 10 V or -5 to 5 V.
- **Yellow (jump)**: the value stays put and jumps to the top scene value when MORPH reaches 100%, to the bottom value when it reaches 0% (with WAIT red, it jumps at the trigger, see below).
- **Green (gate)**: same jumps as yellow, but the output is a gate. A gate fires on every accepted TRIG (or, with WAIT yellow, once each time MORPH reaches an end). Its length is value^8 seconds: 100% gives 1 s, 50% about 4 ms, 0% gives no gate. High level is 10 V, or 5 V with VOLTAGE yellow.
- **Red (note, jump)**: the output is a pitch, value 0-100% = -4 to +6 V, quantized to the control's root note and scale. Jumps like yellow.
- **Orange (note, slide)**: same pitch range, but the value morphs like blue and the output is quantized all along, so it steps through the scale notes during the morph.

VOLTAGE has no effect on red and orange controls.

## Sequencer
Each accepted trigger (TRIG button or input) reverses the morph direction and replaces the scene at the far end: when the morph heads to the top, a new top scene is chosen from the bottom scene; when it heads to the bottom, a new bottom scene is chosen from the top scene. MORPH then travels to that end in SPEED time and stops. So the morph ping-pongs between the two ends while the scenes advance.

TYPE picks the new scene (always within 01 to LENGTH):
- **►**: next scene, wrapping to 01.
- **◄**: previous scene, wrapping to LENGTH.
- **►◄**: next scene, bouncing back at 01 and LENGTH.
- **►\***: random scene.
- **►?**: random walk: next scene (50%), previous (25%) or the same (25%).
- **Ф**: no scene change; each trigger only morphs back and forth between the two current scenes.

WAIT sets when triggers count and when jump and gate controls act:
- **Blue**: a trigger is ignored while the morph is still moving. Yellow and red controls jump when MORPH reaches an end; green controls fire on each accepted trigger.
- **Yellow**: every trigger counts, even mid-morph. Yellow and red controls jump only when MORPH reaches an end. Green controls fire once each time MORPH reaches an end.
- **Red**: every trigger counts. Yellow and red controls jump right away to the new scene's value at the trigger; green controls fire on each trigger.

## Recording
Recording works only with TYPE ► and WAIT blue.
1. Click the knob you want to record (the last clicked knob is the one recorded).
2. Press REC: the light flashes blue.
3. Keep triggering. Each time the sequence wraps back to scene 01, the state advances: flashing yellow, then red. While red, every time MORPH reaches an end, the knob's value is written into the scene at that end. Turn the knob as the morph runs.
4. At the next wrap the recording stops and the knob is released.

## Display and mouse
- The square display draws the morph curve (yellow line when linear, blue Bezier curve otherwise) with a red dot at the current MORPH position.
- When the last clicked control is red or orange, its current note name appears in the top-left corner of that display.
- The TYPE display shows the move type symbol, the LENGTH display the number of scenes, the BANK display the bank.
- Grabbing a control knob overrides it: its output follows the knob, not the morph. Overrides are released by clicking MORPH or pressing an S button. With **Const. override** off for that control, a scene change also releases it.
- The control knobs can be MIDI-mapped or automated: moving one that way overrides it (and makes it the recorded control), like grabbing it with the mouse.
- Hover a scene knob and press **C** to copy that scene, **V** to paste the copied scene into it (current bank).
- Hover the BANK knob and press **C** to copy the bank, **V** to paste it into the bank now selected.

## Context menu
Module menu:
- **Randomize top scene only**: random values in the top scene and random types (any of the five) for all controls.
- **Copy bank (over+C)** / **Paste bank (over+V)**: copy the current bank, paste into the current bank.
- **Show/Hide masking tape**: shows a strip of tape above each knob with its label.
- **Toggle override types**: flips **Const. override** for all 16 controls.
- **Label 1 to 16**: text fields for the tape labels of controls 1 to 16.

Right-click a control knob:
- **Ramp Up**: this control rises from 0 at scene 01 to 100% at scene LENGTH (current bank).
- **Ramp Down**: falls from 100% at scene 01 to 0 at scene LENGTH.
- **Sinus**: half a sine, 0 at scene 01, 100% in the middle, 0 at scene LENGTH. With LENGTH 1 the scene is set to 0.
- **Randomize**: random values for this control in all 16 scenes of the bank.
- **Init**: sets this control to 0 in scenes 01 to LENGTH.
- **Const. override**: when checked (default), an overridden knob stays overridden across scene changes.
- **Root note**: No, C to B, for red and orange controls.
- **Scale**: 46 scales, for red and orange controls.

Right-click a scene knob:
- **Copy scene (over+C)** / **Paste scene (over+V)**.

## Notes
- Note quantization needs a scale: with Scale on **No** (the default) red and orange outputs are not quantized. With Root note on **No** and any scale, they snap to the nearest semitone.
- Paste does nothing until a bank or a scene has been copied. A copied scene can be pasted into another bank.
- Saved with the patch: all 16 banks of 16 scenes, control types, VOLTAGE settings, root notes, scales, Const. override flags, labels, tape visibility, move type, WAIT mode and CURVE.
- Initialize clears every scene of every bank, sets all controls to blue with VOLTAGE blue (0 to 10 V), Root note to C and Scale to No, Const. override on and empty labels, and TYPE to Ф. Randomize fills all scenes of the current bank with random values and gives each control a random type (any of the five).
- After loading a patch or adding the module, the first trigger leaves the scene MORPH sits on: from the bottom scene (MORPH at 0%) it morphs to the top scene, from the top scene it goes back to the bottom one.
- POLY always carries 16 channels.
- **Pattern changes on the clock** (since 2.7.14): while a scene or bank input is patched, the module hears its MOVE, RESET and GO triggers 4 samples late (0.09 ms at 44.1 kHz), so a change sent on that same clock is taken on that clock, not one step later. Unpatched, nothing changes.
