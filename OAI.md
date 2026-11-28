# oAï

![oAï](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/OAI.png)

**Sampler** · 8 HP

oAï is a 16-channel polyphonic sample player with one sample per channel. Each channel has its own sample, slice, tuning, mode, filter and choke setting, the same set as [[MAGMA]]. It works as a compact drum machine voice: load a kick on channel 1, a snare on channel 2, and so on, and play them from one polyphonic cable.

## Quick start
1. Turn the big knob at the top to channel 1.
2. Right-click the panel and choose **Load sample**, or drop a WAV or AIFF file on the panel. The file goes to the selected channel and the small light turns green.
3. Repeat for the other channels you need (select the channel first, then load).
4. Patch a polyphonic trigger source into **TRIG** with as many channels as you use (channel *n* of TRIG plays channel *n*).
5. Patch **OUT** to a mixer, or split it with VCV Split to process each drum on its own.

## How to use it
- **Drum kit from one cable**: load kick, snare, closed hat and open hat on channels 1-4. Merge four gate rows of a sequencer with VCV Merge into TRIG. Split OUT with VCV Split if you want separate levels.
- **Hi-hat choke**: closed hat on channel 3, open hat on channel 4. Select channel 3 and set KILL to 4: the closed hat cuts the open one. Set channel 4's KILL to 3 as well and each hat cuts the other: the one played last wins.
- **Tuned one-shots**: patch the polyphonic V/OCT and GATE of VCV MIDI-CV into V/O and TRIG. Each held note plays its own channel's sample, transposed in 1V/oct.
- **Per-drum filter**: give the snare channel a band-pass with FLT.TYP. and FREQ, or patch an envelope into FREQ for filter-swept hits.
- **Loops in gate mode**: set a channel to gate mode with LOOP on, load a loop, and hold a gate to keep it running. It restarts from START when it reaches the end of the slice.

## Controls
| Control | Range | Description |
|---|---|---|
| Big knob (edited channel) | 1-16 | Chooses which channel the panel shows and edits, and which channel **Load sample** loads into. |
| START | 0-100 % | Start of the slice, as a fraction of the channel's sample. |
| LEN | 0-100 % | Length of the slice. The end never goes past the end of the sample. |
| TUNE | -48..+48 semitones (±4 octaves) | Transposes the channel's sample, in semitones (pitch and speed change together, like a tape). Default 0: the sample's own pitch. Playback is always forward. |
| FLT.TYP. (filter type) | Off / LP / BP / HP | Filter for this channel. Default Off. |
| FREQ (cutoff) | 22 Hz - 16 kHz | Filter cutoff, exponential. Default 16 kHz. |
| RES (resonance) | 1-10 | Filter resonance (Q). Default 1. |
| LOOP switch | Off / On | Loops the slice. Only works in gate mode. |
| TRIG / GATE switch (mode) | Gate / Trigger | Trigger: each rising edge plays the slice from start to end. Gate: plays while TRIG is high, stops when it goes low. Default Trigger. |
| KILL (chokes channel) | Off, 1-16 | While this channel plays, the chosen channel is silenced. Off (0) = no choke. |

## Inputs
| Input | Description |
|---|---|
| STRT | Added to START: 10 V = 100 %. Polyphonic. |
| LEN | Added to LEN: 10 V = 100 %. Polyphonic. |
| V/O | 1 V per octave, added to TUNE (total clamped to ±4 octaves). 0 V plays the sample at its own pitch. Polyphonic. |
| LOOP | Loop on/off: above 0.1 V = on. Only works when the LOOP switch is on. Polyphonic. |
| FLTTP | Filter type, replaces the knob when patched: 0 V Off, 3.3 V LP, 6.7 V BP, 10 V HP. Polyphonic. |
| FREQ | Cutoff in 1V/oct, added to the knob. Polyphonic. |
| RES | Added to resonance: 10 V = +90 % of the range. Polyphonic. |
| GATE | Mode, replaces the switch when patched: 1 V or more = trigger, below 1 V = gate. Polyphonic. |
| TRIG | Triggers or gates (threshold about 1 V). Its channel count sets the number of voices. |
| KILL | Chokes channel, replaces the knob when patched: 0 V = none, then about 0.625 V per channel up to 10 V = channel 16. Channel *n* of this cable sets what voice *n* chokes. |

## Outputs
| Output | Description |
|---|---|
| OUT | Polyphonic audio, one channel per TRIG channel. A full-scale sample gives ±5 V; peaks above 8 V are softly limited under 10 V. |

## Context menu
- **Load sample**: loads a WAV or AIFF file into the selected channel. The dialog opens in the last folder a sample was loaded from, in any Bidoo sampler, kept between Rack sessions.

## Notes
- The light at the top shows the selected channel: red = no sample, green = sample loaded.
- Polyphony: the number of voices is the channel count of TRIG. A mono TRIG cable only plays channel 1. CV inputs are polyphonic: channel *n* modulates voice *n*, a mono CV modulates every voice.
- A choked voice is stopped, not muted: it only plays again on its next trigger.
- When two channels choke each other, the one triggered last plays and cuts the other. If both are triggered on the same sample, the lower channel plays and the higher one is cut.
- Stereo files are summed to mono. Files are resampled to the engine rate, with their timing and length kept exactly, and loaded again if you change the engine sample rate.
- Samples load even while the module is bypassed.
- No clicks: starts, retriggers, gate releases, chokes and loop jumps crossfade over 2 ms, and a slice played to its end fades out over its last 2 ms. Pitched up, the sample is read from band-limited copies, so it does not alias (files longer than about 5.8 min at 48 kHz play without these copies). Pitch stays exact far into long files.
- Saved with the patch: the 16 sample paths (not the audio) and the settings of all 16 channels. Keep the files where they are. A channel saved with no sample loads empty: opening such a patch or preset clears the sample that channel had.
- Randomize changes the settings of all 16 channels. Reset sets all 16 channels back to default and selects channel 1; the samples stay loaded.
