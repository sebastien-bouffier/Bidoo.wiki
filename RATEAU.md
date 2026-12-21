# ratEaU

![ratEaU](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/RATEAU.png)

**Clock modulator · Logic · Sequencer** · 15 HP

ratEaU is a trigger generator modelled on the Tiptop Audio Trigger Riot. Each of its 16 knobs is a clock division with its own steps, probability, speed, shifts and pulse width. In matrix mode every knob feeds the output of its row and the output of its column, so 16 divisions mix down to 8 rhythmic outputs. It is good for polyrhythms, shifting drum patterns and odd clock divisions, with 16 patterns to switch between.

## Quick start

1. Patch the right-hand outputs into four drum voices. With CLK unpatched, ratEaU runs on its own clock at 120 BPM (the small round RUN button in the CLK box is lit orange).
2. Make sure the DIV page is selected (yellow) and MATRIX is lit.
3. Turn knob 1 up a little (hold Ctrl while dragging for fine steps): the display shows `# 1 => n`. With n = 4, the first right-hand output fires every four sixteenth notes.
4. Turn other knobs to other values (3, 5, 7...) for polyrhythms. Each knob also feeds the bottom output of its column.
5. Patch a sixteenth-note clock into CLK to sync with the rest of the patch.

## How to use it

- **Polyrhythmic drums**: patch [[tOCAnTe]] /16 into CLK and M into RST. On the DIV page set knobs 1, 6, 11 and 16 to 4, 3, 5 and 7. The right-hand outputs then play in 4, 3, 5 and 7 against each other, and restart together on each bar.
- **Shifted backbeat**: set knob 5 to DIV 8, then on the CKS page set it to 4. Its row output now fires on counts 12, 20, 28..., halfway between the hits of a DIV 8 knob, like a snare answering a kick.
- **Fills and probability**: on the PRB page lower the probability of a few knobs to about 50 %, so their hits come and go; use the STP page to add one single hit at a chosen count of the cycle.
- **Fixed-length loops**: in the context menu set **Cycle end** to 16 so the counter wraps every bar of 16 sixteenths, and every division starts again from **Cycle start**.
- **Start with the rest of the patch**: when ratEaU runs on its internal clock, patch the start/stop trigger of another module into the small RUN jack in the CLK box. Each trigger starts or stops ratEaU's clock.
- **Song sections**: store variations in several patterns, then switch with the PTRN knob or a CV from a sequencer into the PTRN jack (0.625 V per pattern). Turn on **Pattern changes wait for the cycle start** so the change lands at the loop point.

## Controls

| Control | Range | Description |
|---|---|---|
| RUN (small round button in the CLK box) | button | Starts or stops the internal clock. Lit orange while it runs. No effect on an external clock. |
| INDEP A / B (independent mode) | button | Independent mode: the right-hand outputs read one set of settings (A) and the bottom outputs another (B). A edits the right-hand set, B the bottom set. The button of the set in use is lit orange. |
| MATRIX | button | Matrix mode: one set of settings per knob, feeding both its row and its column output. Lit orange in matrix mode. |
| PTRN (pattern) | 1-16 | Pattern in use. A change resets the cycle (or waits for the cycle start, see the context menu). |
| DIV, STP, PRB, SPD, CKS, TMS, PW (pages) | radio | Choose what the 16 knobs edit (see the table below). |
| Knobs 1-16 | page value | Each knob edits the selected page's value for its own division, in the current mode. |
| Small round buttons left of each row and above each column (mutes) | Off / On | Mute the matching output. The light on the button: green = playing, red = muted. |

What the knobs set on each page:

| Page | Range | Description |
|---|---|---|
| DIV (divide) | 0-255 clocks | Fires every n clocks (on counts that are multiples of n). 0 = off. |
| STP (steps) | 0-255 | One single trigger on that count of the cycle. 0 = off. |
| PRB (probability) | 0-100 % | Chance that each trigger is played. |
| SPD (speed) | 2-96 ticks per clock | Length of one clock for this knob, in 1/96 of a quarter note. 24 = sixteenths (default); the display names common values: 4 DIN, 6 64th, 8 32t, 12 32nd, 16 16t, 18 32d, 24 16th, 32 8t, 36 16d, 48 8th, 64 4t, 72 8d, 96 4th. |
| CKS (clock shift) | 0 to DIV-1 clocks | Delays the division by whole clocks. Values above DIV-1 are treated as DIV-1. |
| TMS (time shift) | 0-360 deg | Delays the division further by a share of what remains of it after the clock shift. |
| PW (pulse width) | 0-100 % | Gate length as a share of the division (never longer than the division). 0 % gives the shortest pulse. Default 25 %. |

## Inputs

| Input | Description |
|---|---|
| CLK | External clock: one pulse per sixteenth note, or 24 PPQ (see the context menu). When unpatched, the internal clock runs. |
| RUN (small jack in the CLK box) | Each trigger starts or stops the internal clock, like the RUN button. |
| RST | Back to the cycle start. With an external clock, the counter waits and the next clock edge plays the start count; a reset up to 1 ms after a clock belongs to that clock and plays the start count at once. |
| Small jack under MATRIX (mode) | Each trigger toggles between matrix mode and the last independent mode. |
| PTRN | Pattern CV, added to the knob: 0.625 V per pattern (10 V = 16 patterns). |

## Outputs

| Output | Description |
|---|---|
| Right-hand column, top to bottom (strip marked A; outputs A1-A4) | Gates of rows 1-4: knobs 1-4, 5-8, 9-12, 13-16. In independent mode they use set A. |
| Bottom row, left to right (strip marked B; outputs B1-B4) | Gates of columns 1-4: knobs 1/5/9/13, 2/6/10/14, 3/7/11/15, 4/8/12/16. In independent mode they use set B. |

All outputs are 0/10 V gates; when several knobs of a row or column fire together they merge.

## Display and mouse

- Click a knob to select it: it gets a pulsing yellow ring, and the display shows `# n => value` for the selected page, plus `PTRN n` on the right.
- The CKS value shown is the one in effect (limited to DIV-1).

## Context menu

- **Internal clock** (slider, 20-300 BPM): tempo of the internal clock, stored per pattern.
- **Cycle start** (slider, 1-255): count the cycle starts and resets to, per pattern.
- **Cycle end (0 = endless)** (slider, 0-255): last count of the cycle, per pattern. At 0 the counter never wraps.
- **Clear this mode of the pattern**: resets the 16 knobs of the current mode (matrix, A or B) of the current pattern to their defaults, and resets its cycle start and end.
- **Internal clock running**: starts or stops the internal clock, like the RUN button.
- **Clock input at 24 PPQ (DIN sync)**: CLK reads 24 pulses per quarter instead of one per sixteenth.
- **Pattern changes wait for the cycle start**: a new pattern is applied only when the cycle restarts (at the cycle end or on a reset).

## Notes

- Counting: the counter counts clocks from the cycle start (1 by default). Internally it runs at 96 ticks per quarter, and between external clock edges it moves at the measured rate but never past the next edge, so it stops when the clock stops.
- Timing is exact: a trigger lands on the first sample where the counter has reached its event, and falls on the first sample where it has reached the event plus the pulse width. Tempo counts to 1/1000 BPM, time shift to 1/10000 of a degree, pulse width to a millionth.
- A knob that only has STP set fires once per cycle; with an endless cycle it fires once after each reset.
- With **Pattern changes wait for the cycle start** on and an endless cycle, a new pattern only arrives on the next reset.
- Each of the 16 patterns stores three full sets of settings (matrix, A, B), its internal tempo and its cycle start and end. All patterns, the current pattern, mode, page, mutes and the menu options are saved with the patch.
- The knobs show the values of the current page, mode and pattern; switching any of these moves them.
- Initialize clears every pattern and goes back to matrix mode, the DIV page and pattern 1.
- Mono module, no polyphony.
- **Pattern changes on the clock** (since 2.7.14): while PATTERN is patched, the module hears its clock, reset and start/stop inputs 4 samples late (0.09 ms at 44.1 kHz), so a change sent on that same clock is taken on that clock, not one step later. Unpatched, nothing changes.

## Presets
Seven factory presets (right-click > Preset). Each writes pattern 1 with a one-bar loop starting on the downbeat (the first clock after loading or a reset); patch a 16th-note clock into CLK or let the internal clock run at 120 BPM:
- **Four on the floor**: independent mode. A1 kick on the beats, A2 clap on 2 and 4, A3 closed hat on the 8ths, A4 open hat on the off-beats; B1 crash on each bar, B2 a three-16th fill at the bar end, B3 dotted 8ths, B4 a 16th shaker at 70 %.
- **Breakbeat**: an Amen-style kick (A1) and snare (A2) with ghost notes that come and go, hats on the 8ths (A3), open hat (A4); B1 a ride on the beats, B2 a bar pulse.
- **Polyrhythm 4-3-5-7**: matrix mode, endless cycle. Knobs 1, 6, 11 and 16 divide by 4, 3, 5 and 7, plus three knobs that mix in, so the 8 outputs are 8 blends of the same lines.
- **Triplets and ratchets**: the SPD page. Kick on the beats, 8th-note triplets against the 16ths, 32nd hats at 55 % for ratchets, quarter-note triplets, 16th-note triplet flams, snare on 2 and 4.
- **Shuffle**: the TMS page. A3 hats with their off-beat 16ths a third of a 16th late (time shift 120 deg); kick, snare, ghost snare and a cowbell around it; B2 the same 16ths straight to compare.
- **Generative percussion**: a steady kick, snare and hat on A, and four probability lines on B (16ths at 30 %, off-beats at 50 %, dotted 8ths at 60 %, fives at 70 %), over a two-bar loop.
- **Clock divider**: square clocks (50 %) from a 16th clock: A1-A4 /2, /4, /8, /16; B1-B4 /3, /6, /32, /64, all starting together.
