# sOUNAiRe

![sOUNAiRe](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/SOUNAIRE.png)

**Sampler · Polyphonic** · 26 HP

sOUNAiRe is a 16-voice sampler. It plays one sample over a key range, with start and end points, loops with crossfades, reverse, legato, a multimode filter per voice and an attack/release envelope. It can find the root note of the sample for you, and its time modes can change the playback speed without changing the pitch (Signalsmith Stretch). The sample is stored inside the patch as FLAC, so the patch works on another computer without the original file.

## Quick start
1. Drag a WAV, AIFF or FLAC file from your file browser onto the module (or use **Load sample...** in the context menu).
2. Patch the V/OCT and GATE outputs of VCV MIDI-CV into V/OCT and GATE. Set MIDI-CV to 8 or 16 polyphony channels if you want chords.
3. Patch L and R (OUT) to your Audio module.
4. Play a note. The root note was found when the sample loaded (shown at the top right of the display); if it is wrong, set ROOT by hand.
5. Drag the white markers in the display to choose the part of the sample that plays.

## How to use it
- **Sustained instrument**: load a held note (pad, string, organ), set LOOP to Forward, then turn on a loop region in the steady part of the sound with LOOP IN and LOOP OUT (or drag the orange markers). Raise X-FADE until the loop seam is smooth, and set RELEASE to taste. The loop keeps running during the release.
- **Drum or one-shot over the keyboard**: load a hit, leave LOOP Off and set LOW and HIGH to a single key or a small range, so other notes from your sequencer are ignored. Use several sOUNAiRe modules fed by the same V/oct and gate to split one keyboard into zones.
- **Slice by voltage**: patch a VCV SEQ-3 CV row (or VCV Random) into START (0-10 V goes through the start-end region). Each new note starts from a different point of the sample, which turns a drum loop or a phrase into a playable slice set.
- **Change tempo, keep pitch**: set TIME to one of the Stretch modes and turn SPEED: the sample plays slower or faster but stays at the same pitch; V/OCT still transposes. Use "Stretch, keep formants" on voices to avoid the chipmunk effect when you transpose far.
- **Velocity and filter**: patch the VEL output of MIDI-CV into VEL, set FILTER to Low-pass with CUTOFF around the middle, and patch a VCV ADSR (polyphonic) into the CUTOFF input for a plucked, per-voice filter sweep.

## Controls
The tooltips show note names for ROOT, LOW, HIGH and CUTOFF.

| Control | Range | Description |
|---|---|---|
| START | 0-100 % | Start point of the playback, as a share of the sample length. Same as the left white marker. |
| END | 0-100 % | End point of the playback. Same as the right white marker. START and END can be crossed: the lower one is the start. |
| LOOP IN (loop start) | 0-100 % | Start of the loop region (orange marker). |
| LOOP OUT (loop end) | 0-100 % | End of the loop region (orange marker). |
| X-FADE (loop crossfade) | 0-500 ms | Crossfade at the loop seam, default 10 ms. At least 1 ms, at most half the loop. In Forward mode it also cannot be longer than the sample before LOOP IN, so a loop that starts at 0 % gets no crossfade. No crossfade in Ping-pong mode. |
| LOOP | Off / Forward / Ping-pong / Reverse | Loop mode. The voice plays from START; once the playhead enters the loop region it stays there until the note ends. Reverse plays the loop backward. A loop shorter than 16 sample frames is ignored. |
| REVERSE | Off / On | Plays the whole sample backward: playback starts from END and goes towards START. Loop modes still apply, mirrored. The button is lit blue when on. |
| LEGATO (one voice) | Off / On | One voice only. A new note while another is held changes the pitch without restarting the sample. The button is lit blue when on. |
| ROOT (root note) | C-1..G9 | The note at which the sample plays at its own pitch. Set automatically when a sample loads (see Context menu). |
| LOW (lowest note) | C-1..G9 | Notes below this are ignored. If LOW is above HIGH, the two are swapped, so the range played is the one the keyboard strip shows. |
| HIGH (highest note) | C-1..G9 | Notes above this are ignored. |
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

## Inputs
| Input | Description |
|---|---|
| V/OCT | Pitch, 1 V/oct, polyphonic. 0 V = C4 (MIDI note 60). Also selects which notes are inside LOW-HIGH. |
| GATE | Gate, polyphonic. A rising edge above 1 V starts a voice on that channel; the voice releases when the gate drops. A new note on a busy channel fades the old one out over 3 ms. |
| VEL | Velocity, 0-10 V, polyphonic, scales the voice level linearly. Unpatched = full level. |
| BEND | Pitch bend, -5..+5 V = minus/plus the bend range set in the context menu (2 semitones by default). Polyphonic. |
| START | Start offset, 0-10 V, polyphonic. Moves the start of each new note through the START-END region (0 V = START, 10 V = END). Read only when a note starts. |
| SPEED | Speed CV, 1 V doubles the speed (added to the SPEED knob in octaves). Range clamped to 1/16x..8x. Polyphonic: channel *n* drives voice *n*, a mono CV drives every voice. Followed while the note plays. |
| CUTOFF | Cutoff CV, 1 V/oct, polyphonic, added to the CUTOFF knob. |
| RES | Resonance CV, 0-10 V adds 0-100 %. Polyphonic, like SPEED. Followed while the note plays. |

The number of voices is the larger of the channel counts on V/OCT and GATE.

## Outputs
| Output | Description |
|---|---|
| L | Left audio. |
| R | Right audio. A mono sample plays the same signal on L and R. |

By default the outputs are polyphonic, one channel per voice (see Context menu). A normalized sample at LEVEL 100 % peaks around 4.5 V per voice; above 8 V the outputs are softly limited to stay under 10 V.

## Display and mouse
The display shows the waveform of the sample, normalized as it plays. The part between START and END is bright blue, the rest is dimmed. The loop region is shaded blue with orange markers when LOOP is not Off. A thin light line shows where each playing voice is, brighter while its envelope is high.

The header line shows the file name, sample rate and length, or "LOADING...", a load error, or "DROP A WAV, AIFF OR FLAC HERE" when empty. On the right it shows the root note, with the detected offset in cents when there is one (for example "ROOT A3 +12c").

Under the display, a keyboard strip shows all 128 MIDI notes: the LOW-HIGH range in blue, the root note in orange.

- **Click and drag near a marker** (within a few pixels): moves that marker. The loop markers can only be grabbed when LOOP is not Off.
- **Click away from the markers**: moves the nearest of START and END to the click, then follows the drag.
- **Shift + click/drag**: snaps the marker to the nearest zero crossing, which avoids clicks at the start, end and loop points.
- **Ctrl+Shift + drag**: selects a region (shaded orange). When you release, the root note is detected again from that region only. Use it on a clean, steady part of the sound.
- **Alt + click**: previews the sample from the clicked point while you hold the mouse button. The preview plays at the sample's own pitch, without loop, reverse or filter, and uses the ATTACK/RELEASE envelope and LEVEL.
- **Drop a file** on the module: loads it (WAV, AIFF or FLAC).

## Context menu
- **Load sample...**: opens a file dialog for a WAV, AIFF or FLAC file. Loading a new file resets the markers to the whole sample. Notes that are already playing keep the previous sample until they end.
- **Find the root note again (whole sample)**: runs the root detection on the whole sample and sets ROOT.
- **Normalize the sample**: on by default. Plays the sample so that its peak sits at about -1 dBFS, whatever its recorded level. The display follows this setting.
- **Find the root note when loading**: on by default. Detects the pitch of the sample when it loads (YIN algorithm, median pitch of the voiced parts between 40 Hz and 2 kHz) and sets ROOT to the nearest note, keeping the remaining offset in cents for tuning. If nothing pitched is found, ROOT is not changed and the cents offset is cleared.
- **Polyphonic outputs (one channel per voice)**: on by default. When off, all voices are mixed into one channel on L and R. Legato always gives one channel.
- **Pitch bend range**: 1, 2, 7, 12 or 24 semitones for -5..+5 V on BEND. Default 2.
- Three reminder lines about the display gestures (marker drag with Shift, Ctrl+Shift+drag, Alt+click).

## Notes
- **Polyphony**: up to 16 voices, one per input channel. All the CV inputs are polyphonic (V/OCT, GATE, VEL, BEND, START, SPEED, CUTOFF, RES); a mono cable on SPEED, CUTOFF or RES applies to every voice.
- **Saved with the patch**: the sample itself, written as `sample.flac` in the patch storage (16 or 24 bit, as the source; mono or stereo, only the first two channels of a multichannel file are kept). Markers and ROOT are kept when the patch reloads. The options of the context menu, the cents offset of the detected root and the sample name are also saved.
- **Stretch voices**: at most 6 voices are stretched at once; extra voices fall back to Repitch. The stretchers are prepared in the background the first time you pick a Stretch mode (or change sample rate), so the very first notes may play in Repitch. Switching between "default" and "cheaper" stops the stretched voices that are playing.
- **Ends and retriggers are declicked**: a 2 ms fade before the end of a sample that does not loop, a 3 ms fade on a retriggered note, at least 1 ms of attack.
- **Legato**: only one voice plays and the output is mono. When you release the latest note while others are held, the pitch goes to another held note without restarting.
- **LOW and HIGH**: a note is checked against the range only when it starts.
- **Detected cents offset**: the cents shown next to the root apply until you turn ROOT by hand, which clears them. Loading another sample replaces them with its own detected offset, or clears them when no root is detected (or **Find the root note when loading** is off).
