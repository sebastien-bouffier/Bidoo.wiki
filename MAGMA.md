# maGma

![maGma](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/MAGMA.png)

**Sampler** · 8 HP

maGma plays one sample as up to 16 polyphonic voices, each with its own slice, tuning, mode, filter and choke setting. It is [[POUPRE]] with a state-variable filter on every channel and choke groups, so one slice can cut another (like an open and a closed hi-hat). [[OAI]] has the same panel but one sample per channel.

## Quick start
1. Right-click the panel and choose **Load sample**, or drop a WAV or AIFF file on the panel. The small light turns from red to green.
2. Press the **16** preset button: channels 1-16 get 16 equal slices of the sample.
3. Patch a 16-channel polyphonic trigger source into **TRIG** (channel *n* of TRIG plays channel *n*).
4. Patch **OUT** to a mixer.
5. Turn the big knob at the top to choose a channel, then shape its slice and filter.

## How to use it
- **Chop and rearrange a break**: load a break, press **16**, and drive TRIG from a polyphonic gate sequencer (or 16 gate rows merged with VCV Merge). Each channel plays one sixteenth of the bar.
- **Hi-hat choke**: put an open hat slice on channel 2 and a closed hat on channel 1. Select channel 1 and set KILL to 2. When channel 1 plays, channel 2 stops. Set channel 2's KILL to 1 as well and each hat cuts the other: the one played last wins.
- **Tighter slice chains**: when slices play in order (1, 2, 3...), set each channel's KILL to the channel before it (channel 2 kills 1, channel 3 kills 2...). Each new slice cuts the previous one, so long slices do not overlap. Each channel can choke only one other channel.
- **Filter sweeps per slice**: select a channel, set FLT.TYP. to LP, and patch a VCV ADSR or LFO into FREQ (1V/oct). With a polyphonic CV, each voice gets its own sweep.

## Controls
| Control | Range | Description |
|---|---|---|
| Big knob (edited channel) | 1-16 | Chooses which channel the panel shows and edits. All the controls below belong to that channel. |
| 8 / 16 / 32 / 64 (presets) | button | Slices the sample in 8, 16, 32 or 64 equal parts and gives one to each channel (see Notes). The light flashes blue when pressed. |
| START | 0-100 % | Start of the slice, as a fraction of the whole sample. |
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
- **Load sample**: opens a file dialog (WAV or AIFF). The dialog opens in the last folder a sample was loaded from, in any Bidoo sampler, kept between Rack sessions.

## Notes
- Polyphony: the number of voices is the channel count of TRIG. Channel *n* of TRIG plays with the settings of channel *n*; a mono TRIG cable only plays channel 1. CV inputs are polyphonic: channel *n* modulates voice *n*, a mono CV modulates every voice.
- Presets: **8** sets channels 1-8 to the 8 slices of the whole sample, **16** sets channels 1-16 to 16 slices. **32** and **64** give channels 1-16 the first 16 slices only (first half or first quarter of the sample). A preset also sets TUNE to 0, loop off and trigger mode; filter and kill settings are kept.
- A choked voice is stopped, not muted: it only plays again on its next trigger.
- When two channels choke each other, the one triggered last plays and cuts the other. If both are triggered on the same sample, the lower channel plays and the higher one is cut.
- Stereo files are summed to mono. The file is resampled to the engine rate, with its timing and length kept exactly, and loaded again if you change the engine sample rate.
- A sample loads even while the module is bypassed.
- No clicks: starts, retriggers, gate releases, chokes and loop jumps crossfade over 2 ms, and a slice played to its end fades out over its last 2 ms. Pitched up, the sample is read from band-limited copies, so it does not alias (files longer than about 5.8 min at 48 kHz play without these copies). Pitch stays exact far into long files.
- Saved with the patch: the sample path (not the audio) and the settings of all 16 channels. A patch or preset saved with no sample empties maGma when it loads.
- Randomize changes the settings of all 16 channels (start, length, tuning, loop, mode, filter, kill). Reset sets all 16 channels back to default and selects channel 1.
