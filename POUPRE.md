# póUPrè

![póUPrè](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/POUPRE.png)

**Sampler** · 5 HP

póUPrè plays one sample as up to 16 polyphonic voices. Each voice (channel) has its own slice of the sample: start, length, tuning, loop and trigger/gate mode. It is a quick way to chop a break or a vocal into 8 or 16 pieces and play them from a polyphonic sequencer. [[MAGMA]] is the same module with a filter and choke groups per channel; [[OAI]] loads one sample per channel.

## Quick start
1. Right-click the panel and choose **Load sample**, or drop a WAV or AIFF file on the panel. The small light turns from red to green.
2. Press the **16** preset button: channels 1-16 get 16 equal slices of the sample.
3. Patch a 16-channel polyphonic trigger or gate source into **TRIG** (each channel of TRIG plays the channel with the same number).
4. Patch **OUT** to a mixer. Each trigger plays its slice.
5. Turn the big knob to choose a channel, then shape that channel's slice with STRT, LEN and the TUNE knob (beside V/O).

## How to use it
- **Chop a drum break**: load a one-bar break, press **16**, then patch a 16-channel gate pattern (for example 16 rows of a sequencer merged with VCV Merge) into TRIG. Each row now fires one sixteenth of the bar, so you can rearrange the break.
- **Play slices from one sequencer**: if your sequencer has only one gate output, split it into channels with a gate router, or use a polyphonic sequencer. With a mono TRIG cable only channel 1 plays.
- **Pitch slices from a keyboard**: patch the polyphonic V/OCT of VCV MIDI-CV into V/O and its gates into TRIG. Each held note plays its channel's slice, transposed in 1V/oct.
- **Sustained textures**: set a channel to gate mode with the loop switch ON, shorten LEN to a few percent, and hold a long gate. The short slice loops as a buzzy grain; sweep STRT with a slow VCV LFO to scan the sample.
- **Random slice glitches**: send a slow random CV (VCV Random) into STRT so every hit starts at a new place.

## Controls
| Control | Range | Description |
|---|---|---|
| Big knob (edited channel) | 1-16 | Chooses which channel the panel shows and edits. All the controls below belong to that channel. |
| 8 / 16 / 32 / 64 (presets) | button | Slices the sample in 8, 16, 32 or 64 equal parts and gives one to each channel (see Notes). The light flashes blue when pressed. |
| TRIG / GATE switch (mode) | Gate / Trigger | Trigger: each rising edge on TRIG plays the slice from its start to its end. Gate: the slice plays while TRIG is high and stops when it goes low. Default Trigger. |
| ON / OFF switch (loop) | Off / On | Loops the slice. Only works in gate mode: the slice restarts from its start until the gate goes low. |
| STRT knob (start) | 0-100 % | Start of the slice, as a fraction of the whole sample. |
| LEN knob (length) | 0-100 % | Length of the slice, as a fraction of the whole sample. The end never goes past the end of the sample. |
| TUNE knob (beside V/O) | -48..+48 semitones (±4 octaves) | Transposes the channel's slice, in semitones (pitch and speed change together, like a tape). Default 0: the sample's own pitch. Playback is always forward. |

## Inputs
| Input | Description |
|---|---|
| GATE | Mode for each channel. When patched it replaces the switch: 1 V or more = trigger mode, below 1 V = gate mode. Polyphonic. |
| LOOP | Loop on/off for each channel: above 0.1 V = on. Only works when the loop switch is on. Polyphonic. |
| STRT | Added to the start: 10 V = 100 %. Polyphonic. |
| LEN | Added to the length: 10 V = 100 %. Polyphonic. |
| V/O | 1 V per octave, added to TUNE (total clamped to ±4 octaves). 0 V plays the sample at its own pitch. Polyphonic. |
| TRIG | Triggers or gates (threshold about 1 V). Its channel count sets the number of voices. |

## Outputs
| Output | Description |
|---|---|
| OUT | Polyphonic audio, one channel per TRIG channel. A full-scale sample gives ±5 V; peaks above 8 V are softly limited under 10 V. |

## Context menu
- **Load sample**: opens a file dialog (WAV or AIFF). The dialog opens in the last folder a sample was loaded from, in any Bidoo sampler, kept between Rack sessions.

## Notes
- Polyphony: the number of voices is the channel count of TRIG. Channel *n* of TRIG plays with the settings of channel *n*. A mono TRIG cable only plays channel 1. The CV inputs are polyphonic too: channel *n* of a CV modulates voice *n*, a mono CV modulates every voice.
- Presets: **8** sets channels 1-8 to the 8 slices of the whole sample. **16** sets channels 1-16 to 16 slices. **32** and **64** give channels 1-16 the first 16 slices only, so they cover the first half or the first quarter of the sample. A preset also sets TUNE to 0, loop off and trigger mode on the channels it touches.
- Stereo files are summed to mono. The file is resampled to the engine rate, with its timing and length kept exactly, and loaded again if you change the engine sample rate.
- A sample loads even while the module is bypassed.
- No clicks: starts, retriggers, gate releases, chokes and loop jumps crossfade over 2 ms, and a slice played to its end fades out over its last 2 ms. Pitched up, the sample is read from band-limited copies, so it does not alias (files longer than about 5.8 min at 48 kHz play without these copies). Pitch stays exact far into long files.
- Saved with the patch: the path of the sample (not the audio itself) and the settings of all 16 channels. Keep the file where it is, or the module comes back empty. A patch or preset saved with no sample empties the module when it loads (it no longer keeps the sample loaded before).
- Randomize changes the settings of all 16 channels (start, length, tuning, loop, mode), not only the one shown.
- Reset sets all 16 channels back to default (start 0 %, length 100 %, x1, trigger mode, loop off) and selects channel 1.
