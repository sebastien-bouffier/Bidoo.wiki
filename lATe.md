# lATe

![lATe](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/lATe.png)

**Logic · Sequencer · Clock modulator** · 3 HP

lATe adds swing to a clock or a gate stream. Every second clock is delayed by a share of the time since the clock before it. Gates keep their length, so you can swing a gate sequence as well as a plain clock.

## Quick start

1. Patch a clock (for example the /16 output of [[tOCAnTe]]) into IN.
2. Patch OUT into your sequencer's clock input.
3. Turn OFFSET up: at the left the clock is straight (50 %), at the right it is at 95 % swing.
4. Patch the clock's reset or bar pulse into RST so the swing stays in phase with the bar.

## How to use it

- **Swing a sixteenth clock**: patch [[tOCAnTe]] /16 into IN and M into RST, set OFFSET to about 60-66 %, and use OUT as the clock of [[bordL]] or another sequencer.
- **Swing a gate sequence**: patch the gate output of a sequencer (not its clock) into IN. The off-beat gates are delayed but keep their length, so long notes stay long.
- **Moving groove**: patch a slow LFO (Fundamental LFO) into the CV input under the small knob and set the small knob to taste, so the swing drifts during the song.
- **Swing each voice on its own**: patch a polyphonic gate cable into IN. Each channel swings separately, and a polyphonic RST resets each channel separately.

## Controls

| Control | Range | Description |
|---|---|---|
| OFFSET (swing) | 50-95 % | Swing amount. 50 % is straight. The even clocks are delayed by 0-90 % of the interval before them. |
| Small knob (swing CV amount) | -100..+100 % | Attenuverter for the swing CV. At 100 %, 1 V moves the swing by 5 %. |

## Inputs

| Input | Description |
|---|---|
| CV (jack under the small knob) | Swing CV, scaled by the small knob and added to OFFSET. The result is clamped to 50-95 %. Polyphonic. |
| RST | Reset: the next clock is treated as an odd one and goes straight through. Nothing is sent. Polyphonic. |
| IN | Clock or gates to swing. Polyphonic. |

## Outputs

| Output | Description |
|---|---|
| OUT | Swung clock or gates, 0/10 V, same channel count as IN. |

## Notes

- **Bypass**: Rack's bypass passes the clock through unswung.
- Odd clocks pass immediately; even clocks are delayed. The delay is measured on the real interval between the two last clocks, so it follows tempo changes.
- If the next clock arrives before a delayed one has left, the delayed one is sent at once and the new one follows two samples later, so both are heard as separate edges.
- A delayed gate that is still high at the input stays high at the output until its length is known.
- Everything is counted in samples, so the result is identical in real time and when rendering.
- Polyphony: the channel count follows IN. The CV and RST inputs can be mono (shared by every channel) or polyphonic.
- Nothing extra is saved with the patch.

## Presets
Four factory presets (right-click > Preset):
- **Light swing 55**: 55 %, a loose human feel.
- **Triplet shuffle 66**: exactly 66.7 %, the even clock on the last third of the pair (MPC swing 66).
- **Hard swing 75**: 75 %, a dotted 16th-32nd skip.
- **Drifting swing**: 60 % with the swing CV at 40 %, so a slow +-5 V LFO on CV moves the swing between 50 and 70 %.
