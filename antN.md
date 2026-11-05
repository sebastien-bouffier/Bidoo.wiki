# antN

![antN](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/antN.png)

**Oscillator** · 9 HP

antN plays an internet radio stream or an online MP3 file inside Rack. Type a URL, press LISTEN, and the stereo audio comes out of OUT L and R. It reads MP3 streams (http or https) and .pls / .m3u playlists. It is not an oscillator: it is a sound source for sampling, resampling and processing live radio.

## Quick start
1. Click the large text field and type or paste the URL of an MP3 stream or of a .pls / .m3u playlist.
2. Patch **OUT L** and **OUT R** to VCV Audio (through a mixer if you like).
3. Press **LISTEN**. The light turns green while antN connects and fills its buffer (about 1 second of audio), then blue when it plays.
4. Set the level with **GAIN**. Press LISTEN again to stop.

## How to use it
- **Live radio as a texture**: send OUT L/R through a filter (VCV VCF) and a long reverb, and slowly open the filter. Talk and music turn into an ambient bed.
- **Gate the radio rhythmically**: patch OUT into a VCA (VCV VCA) driven by an envelope triggered by a clock. You get choppy, rhythmic slices of whatever is on air.
- **Resample it**: record OUT with VCV Recorder, then load the bits you caught into a sampler such as [[SOUNAIRE]].
- **Use it as a modulation source**: send OUT through an envelope follower and use the result to modulate a filter cutoff in another voice.

## Controls
| Control | Range | Description |
|---|---|---|
| URL field (top display) | text | The stream address. Spaces and line breaks are removed. |
| GAIN | 0-3 (x1 default) | Output level. At 1, a full-scale stream gives ±5 V. |
| LISTEN | button | Starts the stream; pressed again, stops it. |

## Outputs
| Output | Description |
|---|---|
| OUT L | Left audio, ±5 V at GAIN 1. |
| OUT R | Right audio. A mono stream gives the same signal on both. |

## Display and mouse
- The text field is the URL entry. A changed URL is used the next time you press LISTEN. Emptying the field clears the URL and stops playback.
- **DATA BUFFER** bar: compressed data received but not yet decoded.
- **AUDIO BUFFER** bar: decoded audio waiting to be played (full at about 5 s at 48 kHz).
- The light in the LISTEN button: red = stopped; blinking red = the last stream failed (bad URL, network error, not MP3); green = connecting or buffering; blue = playing; blue with green = playing but the buffer runs low.

## Notes
- Formats: MP3 only. For a .pls or .m3u URL, antN uses the first http(s) address in the playlist (playlists inside playlists up to 3 levels). Redirects are followed. A stream that sends 512 KB without any MP3 data is rejected.
- antN waits for about 1 second of audio before it starts playing. If the connection slows down and the buffer empties, it pauses, refills, then goes on. A connection that sends nothing for 15 s is dropped.
- A finite MP3 file plays to its end, then antN stops.
- The audio is resampled to Rack's sample rate. Changing the sample rate clears the buffer.
- Saved with the patch: the URL. Playback does not start by itself when the patch loads: press LISTEN.
- Initialize (right-click > Initialize) stops playback and clears the URL.
- Not polyphonic. Needs an internet connection.
