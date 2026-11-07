# enCORE

![enCORE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/ENCORE.png)

**Sequencer** · 31 HP

enCORE is [[ZOUMAI]] with a finer timing grid: each step is divided into 32 ticks and the clock input advances the tracks tick by tick. It is an 8-track trig sequencer in the style of the Elektron machines. Each track has up to 64 steps (4 pages of 16) and its own length, speed, play direction and scale. Each step ("trig") has a note, a gate length, ratchet pulses, a micro-timing trim, a slide, two CV values and a trig condition (probability, counter, fill, previous, neighbour). It stores 8 patterns and can record notes live. The [[ENCORE-Expander]] adds per-track fill, force, kill, probability offset, transposition and rotation inputs. Use enCORE when you want a fast clock to drive the timing (for example to follow a swung or modulated clock tick by tick); use zOù MAï when you have one clock per step.

## Quick start

1. Patch a fast clock into **CLK**. A step lasts 32 ticks and each clock advances a track by Speed ticks: at Speed x8, 4 clocks make one step (a 16th-note step needs a 16 PPQN clock); at x1, 32 clocks make one step.
2. Click **RUN** (or send a trigger to the RUN input). The sequencer starts from the top of every track.
3. Track 1 is selected (**SEL** light). Shift+click some of the 16 step buttons at the bottom to turn trigs on (green).
4. Click a step to select it, then click the keyboard and **OCT** buttons to set its note. The lower display shows its settings.
5. Patch **GATE 1** to an envelope and **V/O 1** to an oscillator's V/OCT input. Select another track with **SEL** and repeat.

## How to use it

- **Drum machine with variations**: use tracks 1-4 for kick, snare, hats and percussion (patch their GATE outputs to drum modules). Set some hat trigs to Prob. DICE with Val. 60, and a snare roll to FILL. Press FILL (or patch a gate into the FILL input) to bring the roll in.
- **Polymeters and tempo ratios**: give tracks different Steps (for example 16, 12, 7) and Speed values (x1-x8). A track at x8 runs twice as fast as one at x4, so Speed gives tempo ratios as well as polymeters. A new pattern only starts when the longest track has looped.
- **Ratchets and swing**: set Puls. to 3, Len. to 0.16 and Dist. to 0.31 for a fast ratchet inside one step. Use Trim (up to ±31/32 step) to push single trigs late or early for a hand-played feel.
- **Follow a modulated clock**: drive CLK from a clock whose rate you modulate (for example VCV LFO square into a clock multiplier, or a swung fast clock). Every tick follows the clock, so the whole sequence speeds up, slows down or swings with it.
- **Bassline with CV accents**: on a melodic track, set Root and Scale, use CV1 for filter cutoff (VCV VCF) and CV2 for VCA level. CV1 and CV2 only output while the gate is high, so they work as per-note accents.
- **Record a riff**: patch a MIDI-CV gate and V/OCT (VCV MIDI-CV) into GATE and V/O at the bottom right, select a track, turn on REC and play while the sequencer runs. Turn QNT off to keep your timing off the grid (it is stored as trim).

## Controls

Track section (applies to the selected track of the current pattern):

| Control | Range | Description |
|---|---|---|
| Steps | 1-64 | Track length. |
| Speed | x1-x8 | Ticks played per clock (a step is 32 ticks). At x3, x5, x6 and x7 a step does not end on a clock; the ticks played past the end of the track carry into the next loop, so tracks keep exact time against each other. |
| Read | ►, ◄, ►◄, ►*, ►? | Play direction: forward, backward, pendulum, random, brownian (50 % forward, 25 % back, 25 % repeat). |
| Root | C..B | Root note of the track's scale. |
| Scale | No, Ionian ... Chromatic | Quantizer scale for V/O. "No" = not quantized. |
| CV1 (switch) | Free / Qnt. | When on and a scale is set, CV1 is quantized to the scale (as CV1 minus 4 V). |

Trig section (applies to the selected trig):

| Control | Range | Description |
|---|---|---|
| Len. | 1/32-64 steps (1-2048 ticks) | Gate length of the trig, and of each pulse. A new trig has 15 ticks (0.47 step). |
| Puls. | 1-64 | Number of gates (ratchets) the trig plays. |
| Dist. | 0-1 step (0-32 ticks) | Distance between two pulses. A new trig has 1 tick. |
| Type | INT. / GATE1 / GATE2 | INT.: 10 V gate. GATE1 / GATE2: the gate output copies the GTE1 or GTE2 input while the trig's gate is open. |
| Trim | ±31/32 step (±31 ticks) | Moves the trig earlier or later than its step. |
| Slide | 0-1 | Glide from the previous note. 0 = no glide. Small values jump almost at once, 1 is a linear glide. |
| CV1, CV2 | -10..+10 V | Values sent to the CV1 / CV2 outputs while this trig's gate is high. |
| Prob. | DICE, COUNT, FILL, !FILL, PRE, !PRE, NEI, !NEI | Trig condition, see Notes. |
| Val. | 1-100 | DICE: chance in %. COUNT: number of passes that play. Shown only for DICE and COUNT. |
| Base | 1-100 | COUNT: length of the counting cycle. Shown only for COUNT. |
| Type (slide type switch) | 1 / FULL | Slide over one step, or over the whole trig (all its pulses). |

Note entry and navigation:

| Control | Range | Description |
|---|---|---|
| Keyboard (12 keys) | C..B | Click a key to give the selected trig that note and turn it on. Click the key it already has to turn the trig on or off. |
| OCT 1-7 | -3..+3 V | Octave of the selected trig (OCT 4 = 0 V, C4). |
| Step buttons (16) | | Click: select the trig for editing. Shift+click: turn the trig on/off and select it. |
| PAGE 1:4-4:4 | | Show steps 1-16, 17-32, 33-48 or 49-64 on the step buttons. The selected trig moves to the same position in the new page. |
| PTRN knob | 1-8 | Pattern. |
| ON/OFF 1-8 | | Click: mute / unmute the track. Shift+click: solo / unsolo the track and select it. |
| SEL 1-8 | | Select the track to edit. |
| FILL | button | Toggles fill mode (blue light). |
| RUN | button | Starts / stops. Starting plays every track from the top, including tracks whose own RST input is patched. |
| REC | on / off | Live recording on the selected track (red when on). |
| QNT | on / off (default on) | Quantize recorded notes to the nearest step. Off: notes keep their timing as trim. |

## Inputs

| Input | Description |
|---|---|
| CLK | Tick clock: each rising edge (high above 1 V, low below 0.1 V) moves the tracks by Speed ticks; 32 ticks make one step. Nothing moves between clocks. |
| RST | Reset (high above 1 V, low below 0.1 V): all tracks restart from the top, except tracks whose own RST input is patched. |
| GTE1, GTE2 | Signals passed to the gate outputs by trigs of Type GATE1 / GATE2. |
| PTRN | Pattern CV: 0-10 V adds 0-8 to the PTRN knob, result patterns 1-8. |
| RST 1-8 (track) | Restart that track from the top. |
| ON/OFF 1-8 (track) | A trigger toggles the track's mute. |
| FILL | When patched, sets fill mode: high (above 1 V) = fill on. The FILL button is then ignored. |
| RUN | A trigger toggles run, like the button. |
| GATE (REC section) | Gate to record: high above 0 V. |
| V/O (REC section) | Pitch to record, 1 V/oct, rounded to the nearest semitone. |

## Outputs

| Output | Description |
|---|---|
| GATE 1-8 | Track gates: 10 V (or GTE1 / GTE2 for those trig types). 0 V when the track is muted or stopped. |
| V/O 1-8 | Track pitch, 1 V/oct, -3..+3.92 V, plus the expander's transposition. Quantized when a scale is set. Held between notes. |
| CV1 1-8 | The playing trig's CV1 value while the gate is high, else 0 V. |
| CV2 1-8 | The playing trig's CV2 value while the gate is high, else 0 V. |

## Display and mouse

- Upper display: "Pattern n : track label", then Steps, Speed, Read, Root, Scale and the CV1 mode of the selected track.
- Lower display: "Trig n" and the selected trig's settings. Val. and Base appear only for the conditions that use them, and their knobs hide too.
- Step lights: red = playhead of the selected track, green = trig on, bright blue = selected trig (on), dim blue = selected trig (off), dim white = off.
- PAGE lights: blue = the page shown, red = the page the playhead is in.
- ON/OFF lights: green = track playing; in solo mode, blue = soloed track. SEL light: blue = selected track.
- Keyboard and OCT lights show the selected trig's note and octave (the note light is dimmer when the trig is off).

### Keyboard shortcuts

Hover the mouse over a control and press a key.

| Hover over | Keys |
|---|---|
| A step button | C copy trig, V paste trig, E erase trig, R random note, T random note+, Y random condition, U full random, F random CV1, G random CV2, W one semitone up, S one semitone down |
| SEL or ON/OFF of a track | C copy track, V paste track, E erase track, R random track settings, T random notes, Y random notes+, U random conditions, F random CV1, G random CV2, W all trigs up a semitone, S all trigs down, A rotate left one step, D rotate right one step |
| A PAGE button | C copy page, V paste page (same track), E erase page, T random notes, Y random notes+, U random conditions, F random CV1, G random CV2 |
| The PTRN knob | C copy pattern, V paste pattern into the current one, E erase pattern, R random pattern, T full random pattern |

What the random actions change:
- **Random note**: on/off, octave (OCT 3-4), semitone (C to A#) and pulse count (1-9).
- **Random note+**: the same, plus slide, slide type, length (0-30 ticks) and pulse distance (0-30 ticks).
- **Random condition**: condition (DICE to !NEI), Val. and Base (0-99).
- **Full random** (trig): note+, condition, CV1 and CV2. **Random CV1/CV2**: 0-10 V.
- **Random track**: length (1-63) and read mode (any of the five); trigs are not changed.
- **Random pattern**: random track settings on all 8 tracks. **Full random pattern**: also speed, and full random on every trig.

Copy and paste work across patterns and tracks: copy, change the pattern or track, then paste. Paste does nothing until something has been copied.

## Context menu

- **Add expander**: places an [[ENCORE-Expander]] to the right.
- **Trig**: erase, copy, paste, the random actions and up/down on the selected trig.
- **Track**: slide mode, erase, copy, paste, random actions, up/down/left/right on the selected track, and **Label** (a text field naming the track, shown in the display).
  - **Slide time / rate const.**: per track. "Time const.": a glide lasts the same time whatever the interval. "Rate const." (default): the glide time is multiplied by the number of whole octaves in the interval.
- **Pattern**: erase, copy, paste, random, full random on the current pattern.
- **Page**: erase, copy, paste and the random actions on the page shown.

The menu prints the same key next to each item.

## Notes

- **Trig conditions**: DICE plays with a Val. % chance (plus the expander's DICE offset); at 100 it always plays. COUNT keeps a counter for the trig that cycles from 1 to Base and plays while the counter is at or below Val., for example Val. 1, Base 4 plays one pass out of four. FILL plays only in fill mode, !FILL only outside it. PRE plays when the last trig with a condition on the same track played (PRE and !PRE trigs are not counted), !PRE when it did not. NEI and !NEI do the same with the track above (track 1 has no neighbour, so NEI never plays there).
- **Patterns**: 8 patterns of 8 tracks. Stopped, the PTRN knob and CV switch patterns at once. Running, the new pattern starts when the current one ends (when its longest track, in ticks, has looped) or on a reset, and all tracks start from the top.
- **Solo**: when any track is soloed, only soloed tracks play; ON/OFF clicks do nothing until solo is cleared.
- **Recording**: only while running, on the selected track. A gate starts a note at the playhead (with QNT off, the tick position is kept as trim); its length is measured until the gate falls. A pitch change of more than a quarter tone under a held gate starts a new note (legato).
- **Slides**: the glide starts from the V/O value of the previous trig that played.
- **Saved with the patch**: all 8 patterns (tracks and trigs), the current pattern, track, trig and page, and the track labels. The run and fill states are not saved: the sequencer loads stopped.
- **Initialize** erases all patterns. Rack's **Randomize** applies "random track" to all tracks of the current pattern.
- **Expander**: place an [[ENCORE-Expander]] directly to the right. The [[ZOUMAI-Expander]] does not work with enCORE. Without it, all its effects are off.
- Not polyphonic: 8 monophonic tracks on separate outputs.
