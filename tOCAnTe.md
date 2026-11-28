# tOCAnTe

![tOCAnTe](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/tOCAnTe.png)

**Clock** · 7 HP

tOCAnTe is a master clock with a time signature. It sends the bar, the beat and seven note divisions (from quarters down to 128 ticks per quarter), all locked to the bar line. Use it to drive sequencers, drum modules and anything that needs a steady, bar-aware clock.

## Quick start

1. Set the tempo with BPM (and FINE for decimals).
2. Set BEATS and BAR for the time signature; the display shows it, e.g. `4/4`.
3. Click RUN. The RUN button lights orange.
4. Patch /16 to a sequencer clock input and M to its reset input.

## How to use it

- **Clock a sequencer with bar-aware reset**: patch /16 into the clock input of [[bordL]] or [[dTrOY]], and M into their reset. Every sequencer you patch this way restarts on the downbeat.
- **Odd meters**: set BEATS to 7 and BAR to 8 for 7/8. BPM then fires on each eighth, M once per bar, and every division restarts on the bar line.
- **Triplet hats over a straight kick**: patch /4 into a kick trigger and /12 into a hi-hat trigger for eighth-note triplets against quarters.
- **Start a whole patch**: patch RUN's gate output into the gate or run input of other modules, and RESET's output into their reset, so one click starts and rewinds everything.
- **Remote start and rewind**: patch triggers from another module (a MIDI-CV start message, a button module, or the end-of-sequence output of a sequencer) into the RUN and RESET input jacks. A RUN trigger toggles the clock like the button; a RESET trigger rewinds it to the top of the bar.
- **Tempo from another module**: patch a 1V/oct tempo CV (0 V = 120 BPM) into the BPM input.

## Controls

| Control | Range | Description |
|---|---|---|
| BPM | 1-350 | Tempo, in whole BPM. Counts beats of the BAR note value (see below). |
| FINE | 0.00-0.99 | Adds hundredths of a BPM. |
| BEATS (beats per measure) | 1-32 | Number of beats in a bar. |
| BAR (note value) | /2, /4, /8, /16 | The note value of one beat. Knob positions 1-4 give 2, 4, 8 and 16. Default /4. |
| RESET | round button | Rewinds to the start of the bar and sends a pulse at the output jack below it. While running, every output fires at once. The button flashes orange. |
| RUN | round button | Starts or stops the clock. Starting always begins at the start of the bar. Lit orange while running. |

## Inputs

| Input | Description |
|---|---|
| BPM (jack under BPM) | Tempo as 1V/oct: 0 V = 120 BPM, 1 V = 240 BPM, -1 V = 60 BPM. When patched it replaces the BPM knob (FINE still adds). Result clamped to 1-350 BPM. |
| FINE (jack under FINE) | 0-10 V adds 0-0.99 BPM to the FINE knob. |
| BEATS (jack under BEATS) | 0-10 V adds 0-32 beats to the knob. Total clamped to 1-32. |
| BAR (jack under BAR) | 0-10 V adds 0-3 steps of note value to the knob. Total clamped to /2../16. |
| RESET (left jack under RESET) | A trigger does the same as the RESET button. |
| RUN (left jack under RUN) | A trigger does the same as the RUN button: it starts or stops the clock. |

## Outputs

All clock outputs give 10 V pulses of 1 ms (shorter at very fast rates so they still drop low), and only while running.

| Output | Description |
|---|---|
| M (measure) | One pulse per bar. |
| BPM (beat) | One pulse per beat, in the BAR note value. |
| /4 | Quarter notes. |
| /8 | Eighth notes. |
| /12 | Eighth-note triplets (three per quarter). |
| /16 | Sixteenth notes. |
| /32 | Thirty-second notes. |
| /64 | Sixty-fourth notes. |
| /128 | 128 pulses per quarter note (32 per 16th-note step): the clock of [zOù MAï](ZOUMAI)'s **Fast** clock mode and of [[ENCORE]], which takes 32 clocks a step and moves its playhead on every clock, so the sequence follows tOCAnTe exactly, swing and tempo changes included (see [Clock modes](ZOUMAI#clock-modes)). Labelled enCORE before version 2.7.8 (the same clock). |
| RESET (right jack under RESET, red) | 1 ms, 10 V pulse when the clock is reset or started. |
| RUN (right jack under RUN, red) | 10 V gate while running, 0 V when stopped. |

## Display and mouse

- The left display shows the tempo with two decimals and the time signature as BEATS/BAR.
- The small number on the right counts down the beats left in the bar, from BEATS to 1.

## Notes

- BPM counts beats of the chosen note value. At 120 BPM with BAR on /8, an eighth lasts 0.25 s and a quarter 0.5 s; at 120 BPM with BAR on /4, a quarter lasts 0.5 s.
- Every division restarts on the bar line. If a division does not fit a whole number of times in the bar (for example /12 in a 5/8 bar), its last pulse in the bar is shortened.
- Tempo changes keep the position in the bar: the clock does not jump.
- The running state is saved with the patch. A patch saved while running starts again from the top of the bar when loaded.
- Mono module, no polyphony.
