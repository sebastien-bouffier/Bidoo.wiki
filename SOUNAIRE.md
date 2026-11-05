# sOUNAiRe

![sOUNAiRe](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/SOUNAIRE.png)

**Sampler · Polyphonic** · 28 HP

sOUNAiRe is a 16-voice sampler with two modes. In KEYS mode it plays one sample over a key range, with start and end points, loops with crossfades, reverse and legato. In SLICES mode it cuts the sample at its transients and plays one slice per key, each slice with its own play type (one shot, gate, loop, ping-pong, reverse, reverse loop). Both modes have a multimode filter per voice, an attack/release envelope and time modes that can change the playback speed without changing the pitch (Signalsmith Stretch). The sample is stored inside the patch as FLAC, so the patch works on another computer without the original file.

## Quick start
1. Drag a WAV, AIFF or FLAC file from your file browser onto the module (or use **Load sample...** in the context menu).
2. Patch the V/OCT and GATE outputs of VCV MIDI-CV into V/OCT and GATE. Set MIDI-CV to 8 or 16 polyphony channels if you want chords.
3. Patch L and R (OUT) to your Audio module.
4. Play a note, or click a key on the keyboard strip under the display. The root note was found when the sample loaded (shown on the line under the waveform); if it is wrong, set ROOT by hand.
5. Drag the white markers in the display to choose the part of the sample that plays.

This is KEYS mode, the default. For SLICES mode, see below.

## How to use it
- **Sustained instrument**: load a held note (pad, string, organ), set LOOP to Forward, then turn on a loop region in the steady part of the sound with LOOP IN and LOOP OUT (or drag the orange markers). Raise X-FADE until the loop seam is smooth, and set RELEASE to taste. The loop keeps running during the release.
- **Drum or one-shot over the keyboard**: load a hit, leave LOOP Off and set LOW and HIGH to a single key or a small range, so other notes from your sequencer are ignored. Use several sOUNAiRe modules fed by the same V/oct and gate to split one keyboard into zones.
- **Slice by voltage**: patch a VCV SEQ-3 CV row (or VCV Random) into START (0-10 V goes through the start-end region). Each new note starts from a different point of the sample, which turns a drum loop or a phrase into a playable slice set.
- **Change tempo, keep pitch**: set TIME to one of the Stretch modes and turn SPEED: the sample plays slower or faster but stays at the same pitch; V/OCT still transposes. Use "Stretch, keep formants" on voices to avoid the chipmunk effect when you transpose far.
- **Velocity and filter**: patch the VEL output of MIDI-CV into VEL, set FILTER to Low-pass with CUTOFF around the middle, and patch a VCV ADSR (polyphonic) into the CUTOFF input for a plucked, per-voice filter sweep.
- **Transpose a whole part**: patch a sequencer or a quantizer into PITCH. Every note moves by that interval, on top of V/OCT, so you can shift a played part without changing the keys.

## SLICES mode
Press the SLICES button (lit blue when on). The sample is cut into slices: slice 1 plays on the BASE key (the ROOT knob), slice 2 on the next key up, and so on, one key per slice. The key only picks the slice: every slice plays at the sample's own pitch, moved by PITCH, TUNE, FINE and BEND. Each slice has a play type:

| Play type | What it does |
|---|---|
| One shot | Plays the slice to its end, whatever the gate does. |
| Gate | Plays the slice while the gate is high, then releases. Stops at the end of the slice. |
| Loop | Loops the slice forward while the gate is high. |
| Ping-pong | Loops the slice back and forth while the gate is high. |
| Reverse | Plays the slice backward to its start, whatever the gate does. |
| Reverse loop | Loops the slice backward while the gate is high. |

When a sample loads, its transients are found and every slice is set to One shot (see **Find the transients when loading** in the Context menu). Up to 128 slices.

### Quick start
1. Load a drum loop, then press SLICES. The display shows the cuts, each slice numbered.
2. Click the keys of the keyboard strip from the orange key upward: each key plays one slice. The blue keys are the slices.
3. Set ROOT (BASE key of slice 1) to the key where you want the slices to begin, for example C3 for a MIDI controller's drum pads.
4. Click a slice in the display to select it, then right-click the module and pick **Slice N plays** to give it its own play type.
5. If the cuts are wrong, use **Find the transients again** with fewer or more slices, **Divide equally**, or double-click in the display to add or remove a cut.

### How to use it
- **Drum loop on a keyboard**: load a drum break, press SLICES and set ROOT to C2. Patch MIDI-CV (polyphonic) into V/OCT and GATE: each key from C2 plays one hit, so you can replay the break in a new order. Set the cymbals' slices to Gate to choke them when you let go of the key.
- **Live play-type switching**: patch a VCV SEQ-3 CV row into PLAY, with steps at 0, 1, 2, 3... V. With the PLAY knob at "As set per slice", 1 V gives One shot, 3 V gives Loop, 5 V gives Reverse. Each note takes the type of its step, so a pattern of slices turns into stutters and reversed hits.
- **Pitched slices**: slice a vocal or a melodic phrase and patch a second V/oct line (a sequencer through a quantizer) into PITCH. V/OCT chooses the slice, PITCH plays it in tune with the song. Set TIME to "Stretch, keep formants" so transposed voices keep their timbre.
- **Shorter hits**: lower END to keep only the attack of every slice, or raise START to cut the attack off. START CV moves the start of each new note inside its slice.

## Controls
The tooltips show note names for ROOT, LOW, HIGH and CUTOFF. In SLICES mode the tooltips of ROOT, START and END change to say what they do there.

| Control | Range | Description |
|---|---|---|
| START | 0-100 % | Start point of the playback, as a share of the sample length. Same as the left white marker. In SLICES mode: start inside each slice, as a share of the slice. |
| END | 0-100 % | End point of the playback. Same as the right white marker. START and END can be crossed: the lower one is the start. In SLICES mode: end inside each slice. |
| LOOP IN (loop start) | 0-100 % | Start of the loop region (orange marker). Not used in SLICES mode. |
| LOOP OUT (loop end) | 0-100 % | End of the loop region (orange marker). Not used in SLICES mode. |
| X-FADE (loop crossfade) | 0-500 ms | Crossfade at the loop seam, default 10 ms. At least 1 ms, at most half the loop. In Forward mode it also cannot be longer than the sample before LOOP IN, so a loop that starts at 0 % gets no crossfade. No crossfade in Ping-pong mode. In SLICES mode it applies to the Loop and Reverse loop slices, with the same limits (slice 1 gets none). |
| LOOP | Off / Forward / Ping-pong / Reverse | Loop mode. The voice plays from START; once the playhead enters the loop region it stays there until the note ends. Reverse plays the loop backward. A loop shorter than 16 sample frames is ignored. Not used in SLICES mode. |
| REVERSE | Off / On | Plays the whole sample backward: playback starts from END and goes towards START. Loop modes still apply, mirrored. The button is lit blue when on. Not used in SLICES mode. |
| LEGATO (one voice) | Off / On | One voice only. A new note while another is held changes the pitch without restarting the sample. The button is lit blue when on. Off in SLICES mode. |
| ROOT (root note) | C-1..G9 | The note at which the sample plays at its own pitch. Set automatically when a sample loads (see Context menu). In SLICES mode: BASE key, the key of slice 1. |
| LOW (lowest note) | C-1..G9 | Notes below this are ignored. If LOW is above HIGH, the two are swapped, so the range played is the one the keyboard strip shows. Not used in SLICES mode. |
| HIGH (highest note) | C-1..G9 | Notes above this are ignored. Not used in SLICES mode. |
| TUNE | -24..+24 semitones | Transposition in semitones. |
| FINE (fine tune) | -100..+100 cents | Fine transposition. |
| SPEED | 0.25x..4x | Playback speed, default 1x. In Repitch mode it also changes the pitch (2x = one octave up). In the Stretch modes it changes only the duration. |
| TIME | Repitch / Stretch (Signalsmith default) / Stretch (Signalsmith cheaper) / Stretch, keep formants | Time mode. Repitch plays the sample faster or slower to change pitch, like a tape. The Stretch modes use Signalsmith Stretch: pitch and speed are independent. "Cheaper" uses less CPU at some cost in quality. "Keep formants" keeps the timbre of voices when transposed. |
| LEVEL | 0-100 % | Output level, default 80 %. |
| FILTER | Off / Low-pass / High-pass / Band-pass / Notch | Filter mode, one filter per voice. Default Off. |
| SLOPE (filter slope) | 12 / 24 / 36 / 48 dB/oct | Filter steepness (1 to 4 state-variable stages). Default 24 dB/oct. |
| CUTOFF | C-1..D#10 (about 8 Hz-20 kHz) | Cutoff frequency, shown as a note. Kept under 0.45 x the engine sample rate. |
| RES (resonance) | 0-100 % | Resonance, applied on the last filter stage. |
| ATTACK | 0-2 s | Envelope attack, exponential knob. Never faster than 1 ms, to avoid clicks. |
| RELEASE | 2 ms-5 s | Envelope release after the gate goes low, exponential knob. Default about 46 ms. |
| PLAY (slice play type) | As set per slice / One shot / Gate / Loop / Ping-pong / Reverse / Reverse loop | SLICES mode only. The first position lets each slice play with its own type; the others force one type on every note. Read when a note starts. |
| SLICES (mode) | Keys / Slices | Lit blue when on. Off: KEYS mode, one sample over a key range. On: SLICES mode, one slice per key. |

## Inputs
| Input | Description |
|---|---|
| V/OCT | Pitch, 1 V/oct, polyphonic. 0 V = C4 (MIDI note 60). Also selects which notes are inside LOW-HIGH. In SLICES mode it picks the slice (the key from BASE) and does not change the pitch. |
| GATE | Gate, polyphonic. A rising edge above 1 V starts a voice on that channel; the voice releases when the gate drops (One shot and Reverse slices play to their end). A new note on a busy channel fades the old one out over 3 ms. |
| VEL | Velocity, 0-10 V, polyphonic, scales the voice level linearly. Unpatched = full level. |
| BEND | Pitch bend, -5..+5 V = minus/plus the bend range set in the context menu (2 semitones by default). Polyphonic. |
| START | Start offset, 0-10 V, polyphonic. Moves the start of each new note through the START-END region (0 V = START, 10 V = END); in SLICES mode, through the START-END part of the slice. Read only when a note starts. |
| SPEED | Speed CV, 1 V doubles the speed (added to the SPEED knob in octaves). Range clamped to 1/16x..8x. Polyphonic: channel *n* drives voice *n*, a mono CV drives every voice. Followed while the note plays. |
| CUTOFF | Cutoff CV, 1 V/oct, polyphonic, added to the CUTOFF knob. |
| RES | Resonance CV, 0-10 V adds 0-100 %. Polyphonic, like SPEED. Followed while the note plays. |
| PITCH | Transposition, 1 V/oct, polyphonic, in both modes. Added to every note, on top of V/OCT, TUNE and FINE. Followed while the note plays. |
| PLAY | Slice play type CV, 1 V per step, added to the PLAY knob and rounded (0 V: knob position, 1 V: One shot ... 6 V: Reverse loop, with the knob at "As set per slice"). Polyphonic. Read when a note starts. SLICES mode only. |

The number of voices is the larger of the channel counts on V/OCT and GATE.

## Outputs
| Output | Description |
|---|---|
| L | Left audio. |
| R | Right audio. A mono sample plays the same signal on L and R. |

By default the outputs are polyphonic, one channel per voice (see Context menu). A normalized sample at LEVEL 100 % peaks around 4.5 V per voice; above 8 V the outputs are softly limited to stay under 10 V.

## Display and mouse
The display shows the waveform of the sample, normalized as it plays. In KEYS mode the part between START and END is bright blue, the rest is dimmed, and the loop region is shaded blue with orange markers when LOOP is not Off. In SLICES mode the whole waveform is bright, the cuts are drawn as lines with the slice numbers, and the selected slice is shaded orange. A thin light line shows where each playing voice is, brighter while its envelope is high.

The top line shows the file name, sample rate and length, or "LOADING...", a load error, or "DROP A WAV, AIFF OR FLAC HERE" when empty. A line under the waveform shows the playing information:
- KEYS mode: the root note, with the detected offset in cents when there is one (for example "ROOT A3 +12c").
- SLICES mode: the selected slice, the number of slices, its play type and its key (for example "SLICE 3/12 ONE SHOT  KEY D3"), then "PLAY: ..." when the PLAY knob forces a type.

Under the display, a keyboard strip shows all 128 MIDI notes. In KEYS mode the LOW-HIGH range is blue and the root note orange; in SLICES mode the keys of the slices are blue and the key of the selected slice orange. The keys being played are drawn light, with a dark mark at the bottom.

- **Click a key** on the keyboard strip: plays that note while you hold the mouse button (in SLICES mode, its slice). Drag across the strip to play the keys you pass over. The clicked key has its own voice, at full velocity, and uses the CVs of channel 1 (PITCH, BEND, PLAY, CUTOFF...). In KEYS mode only the keys inside LOW-HIGH play.
- **Click and drag near a marker** (KEYS mode, within a few pixels): moves that marker. The loop markers can only be grabbed when LOOP is not Off.
- **Click away from the markers** (KEYS mode): moves the nearest of START and END to the click, then follows the drag.
- **Click** (SLICES mode): selects the slice under the mouse.
- **Drag a cut** (SLICES mode, within 5 pixels): moves it between its neighbours. The first cut, at the start of the sample, does not move.
- **Double-click** (SLICES mode): on a cut, removes it (the slice joins the one before); elsewhere, adds a cut there. The new slice plays like the one it was cut from. A cut must be at least 64 frames from its neighbours.
- **Shift + click/drag**: snaps the marker, or the dragged or added cut, to the nearest zero crossing, which avoids clicks.
- **Ctrl+Shift + drag**: selects a region (shaded orange). When you release, the root note is detected again from that region only. Use it on a clean, steady part of the sound.
- **Alt + click**: previews the sample from the clicked point while you hold the mouse button. The preview plays at the sample's own pitch, without loop, reverse or filter, and uses the ATTACK/RELEASE envelope and LEVEL.
- **Drop a file** on the module: loads it (WAV, AIFF or FLAC).

## Context menu
- **Load sample...**: opens a file dialog for a WAV, AIFF or FLAC file. Loading a new file resets the markers to the whole sample and cuts it again (see **Find the transients when loading**). Notes that are already playing keep the previous sample until they end.
- **Find the root note again (whole sample)**: runs the root detection on the whole sample and sets ROOT.
- **Normalize the sample**: on by default. Plays the sample so that its peak sits at about -1 dBFS, whatever its recorded level. The display follows this setting.
- **Find the root note when loading**: on by default. Detects the pitch of the sample when it loads (YIN algorithm, median pitch of the voiced parts between 40 Hz and 2 kHz) and sets ROOT to the nearest note, keeping the remaining offset in cents for tuning. If nothing pitched is found, ROOT is not changed and the cents offset is cleared.
- **Polyphonic outputs (one channel per voice)**: on by default. When off, all voices are mixed into one channel on L and R. Legato always gives one channel.
- **Pitch bend range**: 1, 2, 7, 12 or 24 semitones for -5..+5 V on BEND. Default 2.
- **Slices** section:
  - **Find the transients again**: cuts the sample again at its transients, with "Fewer slices (low sensitivity)", "Medium" or "More slices (high sensitivity)". A transient is a rise of the attack energy of 12, 8 or 5 dB over the 20 ms before; transients are at least 60 ms apart, and each cut is placed at the zero crossing just before the attack. The chosen sensitivity is also the one used when loading. Every slice takes the play type of slice 1.
  - **Find the transients when loading**: on by default. A new sample is cut at its transients, every slice One shot. When off, a new sample is one slice.
  - **Divide equally**: 2, 4, 8, 16, 32 or 64 slices of the same length. Every slice takes the play type of slice 1.
  - **One slice (clear the cuts)**: removes every cut.
  - **Slice N plays**: the play type of the selected slice.
  - **Every slice plays**: sets one play type on every slice.
- Four reminder lines about the display gestures (marker drag with Shift, Ctrl+Shift+drag, Alt+click, slice click and double-click).

## Notes
- **Polyphony**: up to 16 voices, one per input channel. All the CV inputs are polyphonic (V/OCT, GATE, VEL, BEND, START, SPEED, CUTOFF, RES, PITCH, PLAY); a mono cable on SPEED, CUTOFF, RES or PITCH applies to every voice.
- **Saved with the patch**: the sample itself, written as `sample.flac` in the patch storage (16 or 24 bit, as the source; mono or stereo, only the first two channels of a multichannel file are kept). Markers and ROOT are kept when the patch reloads. The cuts, the play type of each slice, the selected slice and the transient sensitivity are saved too, as are the options of the context menu, the cents offset of the detected root and the sample name.
- **Stretch voices**: at most 6 voices are stretched at once; extra voices fall back to Repitch. The stretchers are prepared in the background the first time you pick a Stretch mode (or change sample rate), so the very first notes may play in Repitch. Switching between "default" and "cheaper" stops the stretched voices that are playing.
- **Ends and retriggers are declicked**: a 2 ms fade before the end of a sample or slice that does not loop, a 3 ms fade on a retriggered note, at least 1 ms of attack.
- **Legato**: only one voice plays and the output is mono. When you release the latest note while others are held, the pitch goes to another held note without restarting.
- **LOW and HIGH**: a note is checked against the range only when it starts.
- **SLICES mode keys**: a key below BASE or above the last slice plays nothing. The detected cents offset of the root does not apply in SLICES mode; tune the slices with TUNE and FINE.
- **Detected cents offset**: the cents shown next to the root apply until you turn ROOT by hand, which clears them. Loading another sample replaces them with its own detected offset, or clears them when no root is detected (or **Find the root note when loading** is off).
