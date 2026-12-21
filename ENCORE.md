# enCORE

> **Removed in version 2.7.8, back in version 2.7.10**, in the module browser again and with its patches playing as before. [zOù MAï](ZOUMAI)'s **Fast** clock mode follows a fast clock the same way, with zOù MAï's knobs and finer grid (see [Clock modes](ZOUMAI#clock-modes)); [[tOCAnTe]]'s **/128** output is the clock for both (32 pulses per 16th-note step).

![enCORE](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/ENCORE.png)

**Sequencer** · 31 HP

enCORE is [[ZOUMAI]] with a finer timing grid: each step is divided into 96 ticks (32nds and triplets exact) and each clock advances the tracks by 3 ticks, so 32 clocks still make one step. It is an 8-track trig sequencer in the style of the Elektron machines. Each track has up to 64 steps (4 pages of 16) and its own length, speed, play direction and scale. Each step ("trig") has a note, a gate length, ratchet pulses, a micro-timing trim, a slide, two CV values and a trig condition (probability, counter, fill, previous, neighbour). It stores 16 patterns and can record notes live. The [[ENCORE-Expander]] adds per-track fill, force, kill, probability offset, transposition and rotation inputs. Use enCORE when you want a fast clock to drive the timing (for example to follow a swung or modulated clock tick by tick); use zOù MAï when you have one clock per step, or its Fast clock mode for the same fast clock with zOù MAï's grid.

## Quick start

1. Patch a fast clock into **CLK**, for example [[tOCAnTe]]'s **/128** output for 16th-note steps. A step lasts 32 clocks at Speed x1 (each clock advances a track by 3 of the step's 96 ticks, times Speed): at Speed x8, 4 clocks make one step (a 16th-note step needs a 16 PPQN clock). With a MIDI clock (24 PPQN) and 16th-note steps, use Speed x16/3: 6 clocks a step.
2. Click **RUN** (or send a trigger to the RUN input). The sequencer starts from the top of every track.
3. Track 1 is selected (its **SEL** button is lit orange). Shift+click some of the 16 step buttons at the bottom to turn trigs on (green).
4. Click a step to select it, then click the keyboard and **OCT** buttons to set its note. The lower display shows its settings.
5. Patch **GATE 1** to an envelope and **V/O 1** to an oscillator's V/OCT input. Select another track with **SEL** and repeat.

## How to use it

- **Drum machine with variations**: use tracks 1-4 for kick, snare, hats and percussion (patch their GATE outputs to drum modules). Set some hat trigs to Prob. DICE with Val. 60, and a snare roll to FILL. Press FILL (or patch a gate into the FILL input) to bring the roll in.
- **Polymeters and tempo ratios**: give tracks different Steps (for example 16, 12, 7) and Speed values (x1/8 to x8). A track at x8 runs twice as fast as one at x4, so Speed gives tempo ratios as well as polymeters. A new pattern only starts when the longest track has looped.
- **Ratchets and swing**: set Puls. to 3, Len. to 1 and Dist. to Fit for a triplet ratchet inside one step (or Dist. 1/3). Use Trim (up to ±95/96 step) to push single trigs late or early for a hand-played feel.
- **Follow a modulated clock**: drive CLK from a clock whose rate you modulate (for example VCV LFO square into a clock multiplier, or a swung fast clock). Every tick follows the clock, so the whole sequence speeds up, slows down or swings with it.
- **Bassline with CV accents**: on a melodic track, set Root and Scale, use CV1 for filter cutoff (VCV VCF) and CV2 for VCA level. CV1 and CV2 only output while the gate is high, so they work as per-note accents.
- **Record a riff**: patch a MIDI-CV gate and V/OCT (VCV MIDI-CV) into GATE and V/O at the bottom right, select a track, turn on REC and play while the sequencer runs. Turn QNT off to keep your timing off the grid (it is stored as trim).

## Controls

Track section (applies to the selected track of the current pattern):

| Control | Range | Description |
|---|---|---|
| Steps | 1-64 | Track length. |
| Speed | x1/8, x1/4, x1/2, x3/4, x1, x3/2, x2, x3, x4, x5, x16/3, x6, x7, x8 | Clocks per step: 32 at x1, 32 / Speed in general (a clock plays 3 x Speed of the step's 96 ticks); x16/3 (since version 2.7.7) makes a step of 6 clocks, for a 24 PPQN clock (MIDI clock) with 16th-note steps; at the fractions the part of a tick waits for the next clock, so the position stays exact over any run. Lengths, trims and pulse distances are in steps, so they stretch with the speed. At x3, x5, x6 and x7 a step does not end on a clock; what is played past the end of the track or past a pendulum turn carries over, so tracks keep exact time against each other. |
| Read | ►, ◄, ►◄, ►*, ►? | Play direction: forward, backward, pendulum, random, brownian (50 % forward, 25 % back, 25 % repeat). |
| Root | C..B | Root note of the track's scale. |
| Scale | No, Ionian ... Chromatic | Quantizer scale for V/O. "No" = not quantized. |
| CV1 (switch) | Free / Qnt. | When on and a scale is set, CV1 is quantized to the scale (as CV1 minus 4 V). |

Trig section (applies to the selected trig):

| Control | Range | Description |
|---|---|---|
| Len. | 1/32-64 steps (3-6144 ticks) | Gate length of the trig. With several pulses, each pulse's gate, at most half the gap to the next one; with Dist. on Fit, the span the pulses share. Steps through musical values (see Notes). A new trig has 45 ticks (0.47 step). |
| Puls. | 1-64 | Number of gates (ratchets) the trig plays. |
| Dist. | Fit, 1/32-1 step (3-96 ticks) | Distance between two pulses. Fit (the bottom of the knob): the pulses share the trig's length evenly. Steps through musical values (see Notes). A new trig has 1/32 step. |
| Type | INT. / GATE1 / GATE2 | INT.: 10 V gate. GATE1 / GATE2: the gate output copies the GTE1 or GTE2 input while the trig's gate is open. |
| Trim | ±95/96 step (±95 ticks) | Moves the trig earlier or later than its step. |
| Slide | 0-1 | Glide from the previous note. 0 = no glide. Small values jump almost at once, 1 is a linear glide. |
| CV1, CV2 | -10..+10 V | Values sent to the CV1 / CV2 outputs while this trig's gate is high. |
| Prob. | DICE, COUNT, FILL, !FILL, PRE, !PRE, NEI, !NEI, FIRST, LAST | Trig condition, see Notes. |
| Val. | 1-100 | DICE: chance in %. COUNT: number of passes that play. Shown only for DICE and COUNT. |
| Base | 1-100 | COUNT: length of the counting cycle. Shown only for COUNT. |
| Type (slide type switch) | 1 / FULL | Slide over one step, or over the whole trig (all its pulses). |

**P2** (top left corner of each screen, filled while its page is on): the one on the lower screen shows page 2 of the trig section, the one on the upper screen page 2 of the track section (a **Swing** knob, 50-75 %, see Notes; the other track knobs and the switch hide). The knobs and the screen change, back on page 1 everything returns. The buttons write nothing and the pages are not saved. A track label too long for the title is shortened on the screen.

| Control | Range | Description |
|---|---|---|
| CV1 End, CV2 End | -10..+10 V (default: the trig's CV1 / CV2) | Value of the last pulse; the output moves in equal steps from CV to CV End across the pulses. While CV End equals CV there is no ramp and the knob follows CV; once it differs it stays where you put it when CV moves. Double-click: back to no ramp. |
| Pitch | -12..+12 (default 0) | Semitones per pulse added to V/O. |
| Dist. | 25-400 % (default 100 %, the middle of the knob) | Each gap between pulses is this percentage of the previous one: below 100 % the ratchet accelerates, above it slows down. The first gap is Dist. on page 1. |

Note entry and navigation:

| Control | Range | Description |
|---|---|---|
| Keyboard (12 keys) | C..B | Click a key to give the selected trig that note and turn it on. Click the key it already has to turn the trig on or off. |
| OCT 1-7 | -3..+3 V | Octave of the selected trig (OCT 4 = 0 V, C4). The octave in use is lit orange. |
| Step buttons (16) | | Click: select the trig for editing. Shift+click: turn the trig on/off and select it. |
| PAGE 1:4-4:4 | | Show steps 1-16, 17-32, 33-48 or 49-64 on the step buttons. The selected trig moves to the same position in the new page. |
| PTRN knob | 1-16 | Pattern. |
| ON/OFF 1-8 | | Click: mute / unmute the track. Shift+click: solo / unsolo the track and select it. |
| SEL 1-8 | | Select the track to edit. The selected track's button is lit orange. |
| FILL | button | Toggles fill mode (lit orange while on). |
| RUN | button | Starts / stops (lit orange while running). Starting plays every track from the top, including tracks whose own RST input is patched. |
| REC | on / off | Live recording on the selected track (lit orange when on). |
| QNT | on / off (default on, lit orange) | Quantize recorded notes to the nearest step. Off: notes keep their timing as trim. |

## Inputs

| Input | Description |
|---|---|
| CLK | Tick clock: each rising edge (high above 1 V, low below 0.1 V) moves the tracks by 3 x Speed ticks; 32 clocks make one step at x1. Nothing moves between clocks, so a trig between two clocks plays on the next one, less than one clock late: at most 1/48 step at x1, 5/32 step at x16/3, 23/96 step at x8. |
| RST | Reset (high above 1 V, low below 0.1 V): all tracks restart from the top, except tracks whose own RST input is patched. |
| GTE1, GTE2 | Signals passed to the gate outputs by trigs of Type GATE1 / GATE2. |
| PTRN | Pattern CV, 0.625 V per pattern: 0-10 V adds 0-16 to the PTRN knob, result patterns 1-16. [[SAISON]] sets the right voltages by default; [[HUITre]] (8 slots) by default reaches patterns 1 to 8. |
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
| CV1 1-8 | The playing trig's CV1 value while the gate is high, else 0 V (or held: Track menu). |
| CV2 1-8 | The playing trig's CV2 value while the gate is high, else 0 V (or held: Track menu). |
| POLY (row under track 8: GATE, V/O, CV1, CV2) | The same four signals on one polyphonic cable each: 8 channels, channel n = track n. |

## Display and mouse

- Both displays are tables: one column per knob of the row below, each cell with its name over its value, centred on the knob. A value too long for its cell (a long scale name) is written smaller, then shortened.
- Upper display: "Pattern n : track label", then Steps, Speed, Read, Root, Scale and the CV1 mode of the selected track (page 2: Swing).
- Lower display: "Trig n", then two rows for the two knob rows: Len., Puls., Dist., Type, Trim, Slide, then CV1, CV2, Prob., Val., Base and the slide Type (page 2: one row, CV1 End, CV2 End, Pitch, Dist.). Val. and Base appear only for the conditions that use them, and their knobs hide too.
- Step lights: red = playhead of the selected track, green = trig on, bright blue = selected trig (on), dim blue = selected trig (off), dim white = off.
- PAGE lights: blue = the page shown, red = the page the playhead is in.
- ON/OFF lights: green = track playing; in solo mode, blue = soloed track. The SEL button of the selected track is lit orange.
- The keyboard lights show the selected trig's note (dimmer when the trig is off), and its OCT button is lit orange.

### Keyboard shortcuts

Hover the mouse over a control and press a key.

| Hover over | Keys |
|---|---|
| A step button | C copy trig, V paste trig, E erase trig, R random note, T random note+, Y random condition, U full random, F random CV1, G random CV2, W one semitone up, S one semitone down |
| SEL or ON/OFF of a track | C copy track, V paste track, E erase track, R random track settings, T random notes, Y random notes+, U random conditions, F random CV1, G random CV2, W all trigs up a semitone, S all trigs down, A rotate left one step, D rotate right one step, B euclidean fill |
| A PAGE button | C copy page, V paste page (same track), E erase page, T random notes, Y random notes+, U random conditions, F random CV1, G random CV2 |
| The PTRN knob | C copy pattern, V paste pattern into the current one, E erase pattern, R random pattern, T full random pattern |

What the random actions change:
- **Random note**: on/off, octave (OCT 3-4), semitone (any of the 12, or only the notes of the track's root and scale when it has a scale) and pulse count (1-9).
- **Random note+**: the same, plus slide, slide type, length (up to 1 step) and pulse distance (0-1 step).
- **Random condition**: condition (DICE to !NEI, not FIRST or LAST), Val. and Base (1-100).
- **Full random** (trig): note+, condition, CV1 and CV2. **Random CV1/CV2**: 0-10 V.
- **Random track**: length (1-64) and read mode (any of the five); trigs are not changed.
- **Random pattern**: random track settings on all 8 tracks. **Full random pattern**: also speed, and full random on every trig.

Copy and paste work across patterns and tracks: copy, change the pattern or track, then paste. Paste does nothing until something has been copied.

## Context menu

- **Free trig lengths and distances**: off by default. Off, the Len. and Dist. knobs step through musical values (see Notes); on, they move freely along a curve that is fine at the short end. Saved with the patch.
- **Add expander**: places an [[ENCORE-Expander]] to the right.
- **Trig**: erase, copy, paste, the random actions and up/down on the selected trig.
- **Track**: slide mode, erase, copy, paste, random actions, up/down/left/right on the selected track, **Swing** (see Notes), **Euclidean** (Hits and Rotation sliders, Fill), and **Label** (a text field naming the track, shown in the display).
  - **Slide time / rate const.**: per track. "Time const.": a glide lasts the same time whatever the interval. "Rate const." (default): the glide time is multiplied by the number of whole octaves in the interval.
  - **Hold CV1 and CV2 between notes**: per track and per pattern, off by default. On, CV1 and CV2 keep the last trig's value (a ramp's last pulse) while the gate is off, like V/O, instead of 0 V; 0 V until the first trig after a load, kept across a reset and a pattern change.
- **Pattern**: erase, copy, paste, random, full random on the current pattern.
- **Page**: erase, copy, paste and the random actions on the page shown.

The menu prints the same key next to each item.

## Notes
- **Musical lengths and distances** (since version 2.7.3): Len. and Dist. step through fractions of a step, straight, dotted and triplet: 1/32, 1/24, 1/16, 1/12, 3/32, 1/8, 1/6, 3/16, 1/4, 1/3, 3/8, 1/2, 2/3, 3/4, 7/8, 1, 4/3, 3/2, 2, 3, 4, 6, 8, 12, 16, 24, 32, 48, 64 (as far as each knob goes). The display and the knob's tooltip show these names. Type a value in the knob's field as a fraction (3/16), a number of steps (0.75) or, for Dist., "fit". A value from an older patch that is not in the list stays as it is until you move the knob. The context menu's **Free trig lengths and distances** gives the old free knobs back (on a curve).
- **Ratchets**: with two pulses or more each pulse's gate lasts Len., but never more than half the gap to the next pulse, so every hit stays a separate gate. With Dist. on **Fit** (the bottom of the knob) the pulses share the trig's length evenly: Len. 1 and Puls. 3 is a triplet inside one step, Len. 1/2 and Puls. 4 a 32nd-note roll; each pulse lasts half its gap. A trig with one pulse keeps its whole length. (Before 2.7.3 a pulse lasted its full length, so pulses closer than Len. merged into one long gate, and Dist. 0 played a single pulse.)
- **96 ticks a step** (since version 2.7.3; 32 before): patches saved before open with their lengths, distances and trims multiplied by 3, the same times exactly.

- **Trig conditions**: DICE plays with a Val. % chance (plus the expander's DICE offset); at 100 it always plays. COUNT keeps a counter for the trig that cycles from 1 to Base and plays while the counter is at or below Val., for example Val. 1, Base 4 plays one pass out of four. FILL plays only in fill mode, !FILL only outside it. PRE plays when the last trig with a condition on the same track played (PRE and !PRE trigs are not counted), !PRE when it did not. NEI and !NEI do the same with the track above (track 1 has no neighbour, so NEI never plays there).
- **FIRST and LAST**: FIRST plays only on the first pass of the track since the pattern started or since a reset (the RESET input, the track's RST input or RUN). For read modes without an end, a pass is as many steps as the track has; for the pendulum, one way there and back. LAST plays only when a change to another pattern is asked for, in the last turn of each step before that change: from the moment the time left in the pattern is at most one pass of the track. So on a track of 4 steps in a pattern of 16, the last 4 steps; on a track of 5, the last 5, whatever its passes are; on the longest track, its last pass. Without a request it never plays; a request made late only brings the steps still to come. Random condition does not draw them. Force and kill apply as on the other conditions; PRE and NEI count them like FILL.
- **Euclidean fill**: spreads Hits trigs as evenly as possible over the track's Steps, turned by Rotation. It only turns trigs on and off: notes and settings stay. Set Hits and Rotation in Track > Euclidean, then choose the Fill line or press B over SEL or ON/OFF.
- **Undo**: Edit > Undo (Ctrl+Z) reverses the edits made with the buttons, keys and menus (erase, paste, random, up/down/left/right, notes, octaves, step and track on/off, solo, slide mode, CV hold, euclidean fill, labels), named in the menu, at trig, page, track and pattern level. A knob on a trig or a track goes back on that trig or track, even with another one selected. Not undone: recording, and what the inputs do (expander rotations, track on/off inputs).
- **Swing**: per track and per pattern, with the Swing knob on the upper screen's page 2 or in the Track menu (50 % is straight, 75 % the most), shown in the display's title. Even-numbered steps start later by (swing - 50) x 2 % of a step: 75 % = half a step, 62.5 % = a quarter. It adds to the trig's trim, gate lengths do not change, pulses move with their trig, and it follows the track's speed. It always belongs to the same step numbers: on an odd length steps n and 1 are both on time. Backward (and on the way back in pendulum) it mirrors like a trim: a trig plays from its end, so the even steps move the same distance along the track, which sounds as coming early instead of late. A swung trig stays inside its own step: trim and swing together stop one clock's ticks (3 x the track speed, rounded up) before its end.
- **Ratchet ramps**: with 1 pulse they do nothing. Pitch: on a track with a scale each pulse is quantized on its own, so a ramp of 1 can hold a note between two scale degrees; a slide keeps going underneath, towards the trig's note, with the ramp added. Pulses are placed from the first one with exact integers, each gap rounded to the nearest 1/32 of a step from the previous one, never under 2/32 of a step or over 1 step. With a Distance other than 100 % a pulse lasts Len. but at most half the gap after it, so its gate always falls before the next one rises (the last pulse keeps Len.). At 100 % everything is as without a ramp, including a Len. longer than Dist., where the gate stays high. As with any ratchet, pulses running past the next trig that plays are cut by it, and those past the end of the track by the loop. Backward, a ratchet plays from its last pulse to its first. V/O stops at +-10 V. Random actions leave ramps and swing as they are (default on a new trig), erase resets them, copy and paste and undo cover them, and undo of a page 2 knob goes back to the trig it was moved on.
- **Timing**: positions, trims, lengths and distances are on a grid of 96 ticks a step (32nds and triplets exact). The head moves only on a clock, by 3 x Speed ticks, so it follows the clock exactly, early, late, swung or modulated, and a trig plays on the first clock that reaches it (at most one clock late, see CLK). For timing finer than the clock with a steady clock, [zOù MAï](ZOUMAI) places trigs between clocks.
- **Patterns**: 16 patterns of 8 tracks. Stopped, the PTRN knob and CV switch patterns at once. Running, the new pattern starts when the current one ends (when its longest track, in ticks, has looped) or on a reset, and all tracks start from the top.
- **Solo**: when any track is soloed, only soloed tracks play; ON/OFF clicks do nothing until solo is cleared.
- **Recording**: only while running, on the selected track. A gate starts a note at the playhead (with QNT off, the tick position is kept as trim); its length is measured until the gate falls. A pitch change of more than a quarter tone under a held gate starts a new note (legato).
- **Slides**: the glide starts from the V/O value of the previous trig that played.
- **Saved with the patch**: all 16 patterns (tracks and trigs; a pattern at its default takes no room), the current pattern, track, trig and page, and the track labels. The run and fill states are not saved: the sequencer loads stopped.
- **Initialize** erases all patterns. Rack's **Randomize** applies "random track" to all tracks of the current pattern.
- **Expander**: place an [[ENCORE-Expander]] directly to the right. The [[ZOUMAI-Expander]] does not work with enCORE. Without it, all its effects are off.
- Not polyphonic: 8 monophonic tracks on separate outputs.
- **Pattern changes on the clock** (since 2.7.14): while PATTERN is patched, the module hears its clock, reset, run, track reset, G1 and G2 inputs 4 samples late (0.09 ms at 44.1 kHz), so a change sent on that same clock is taken on that clock, not one step later. Unpatched, nothing changes.

## Presets
Six factory presets (right-click > Preset), drum patterns that use the 96-tick grid, each a whole pattern (pattern 1) with named tracks. Patch a fast clock (32 pulses per step, [[tOCAnTe]]'s /128 for 16th-note steps) and press RUN: the run state is not saved. CV1 carries velocity on every track.
- **Techno micro timing**: 4x4 kick, a clap 4 ticks late, hats pushed 3 ticks early on DICE, a random ride, a triplet tom ratchet every other bar.
- **Garage shuffle**: a 2-step kick, snare on 2 and 4, hats and rim swung 66.67 % (an exact triplet shuffle), DICE ghosts.
- **Triplet trap**: half-time kick and snare, exact triplet hat ratchets, a 32nd-triplet roll that slows down and fades, a gliding 808 line in F minor.
- **Speed ratios**: five euclidean tracks at x1, x3/2, x1/2, x2 and x3/4, so they run at different tempos.
- **Fills and conditions**: a crash on the first pass only (FIRST), snare rolls that rise in pitch in fill (FILL / !FILL), an open hat every 4th bar (COUNT), hats on DICE followed by PRE hats.
- **Jungle break**: a two-bar break for 160-175 BPM with dragged ghost snares on DICE, a snare triplet ratchet and swung rides.
