# ForK

![ForK](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/ForK.png)

**Oscillator** · 6 HP

ForK is a formant oscillator: it sings vowels. Four formants, each with a frequency (F) and a level (G), shape a pulse train at the played pitch. It is based on the formant synthesis method of Paul Sernine and Doc Rochebois. The Presets button cycles through 9 vowel settings. Vowels sound best at low and mid pitches.

## Quick start
1. Patch **OUT** to a mixer or VCV Audio.
2. Patch a 1V/oct pitch into **V/O** (VCV MIDI-CV or a sequencer), or tune with **PITCH**.
3. Press **Presets** a few times to hear the vowels.
4. Turn the F and G knobs to make your own vowel.
5. Put a VCA and envelope after OUT: ForK always sounds.

## How to use it
- **Talking bass or choir pad**: VCV MIDI-CV V/OCT (polyphonic) into V/O, OUT through VCV VCA with an ADSR. Every voice sings the same vowel.
- **Morph vowels with CV**: patch slow LFOs (VCV LFO) into the first two F inputs. Moving formant 1 and 2 is what changes one vowel into another (a, e, i, o, u). Small amounts go a long way: the F inputs are 1V/oct.
- **Vowel sequence**: patch two rows of a sequencer into the F inputs of formants 1 and 2 and clock them with the notes. Each step speaks a different vowel. The formants glide over 20 ms, so the changes stay smooth.
- **Accent a formant**: send an envelope into a G input to make one formant swell on each note.

## Controls
| Control | Range | Description |
|---|---|---|
| PITCH | about 11.6 Hz to 5.9 kHz (C4 = 261.6 Hz default) | Base pitch, ±54 semitones around C4. |
| F (formant 1, top) | 190-730 Hz | Frequency of formant 1. |
| G (formant 1) | 0-1 | Level of formant 1. |
| F (formant 2) | 800-2100 Hz | Frequency of formant 2. |
| G (formant 2) | 0-2 | Level of formant 2. |
| F (formant 3) | 1500-3100 Hz | Frequency of formant 3. |
| G (formant 3) | 0-0.7 | Level of formant 3. |
| F (formant 4, bottom) | 3000-4700 Hz | Frequency of formant 4. |
| G (formant 4) | 0-0.3 | Level of formant 4. |
| Presets | button | Loads the next of 9 vowel presets into the F and G knobs. |

## Inputs
| Input | Description |
|---|---|
| V/O | 1V/oct pitch, added to PITCH. Polyphonic: sets the number of voices. The total stays within ±54 semitones of C4. |
| F inputs (next to each F knob) | 1V/oct on that formant's frequency: +1 V doubles it. Limited to ±5 V and to 50 Hz - 12 kHz. Polyphonic. |
| G inputs (next to each G knob) | Added to that formant's level; 10 V sweeps the knob's full range. Polyphonic. |

## Outputs
| Output | Description |
|---|---|
| OUT | Audio, one channel per V/O channel. DC is removed (high-pass at about 10 Hz). |

## Notes
- Polyphony: up to 16 voices, set by V/O. A mono CV on an F or G input applies to all voices.
- Formant frequencies and levels glide over about 20 ms, so presets and CV jumps do not click.
- Each formant rides on clean cosine carriers, so it adds no ghost formant at three times its frequency.
- Saved with the patch: the preset position, so Presets goes on from the next vowel after a reload. The knob values are saved as usual.
- Initialize (right-click > Initialize) goes back to the first preset: the next press loads the second one.
- Very high pitches lose the vowel character, because the formants then fall between few harmonics.

## Presets
Eight factory presets (right-click > Preset). Those built on one of the module's 9 vowels also set the Presets button's position, so the next press goes on from that vowel.
- **Ah choir**: the open "ah" at C4, the choir pad vowel; play it polyphonic through a VCA and a slow envelope.
- **Oh tenor**: a round "oh" an octave down, a tenor voice for slow melodies.
- **Oo bass**: a dark "oo" two octaves down, the talking bass; sweep formants 1 and 2 to make it speak.
- **Ee lead**: a bright, thin "ee" at C4 that cuts through as a lead.
- **Ay voice**: the closed "ay" (French é) at C4, between "ee" and "ah": a soft, open lead.
- **Aw horn**: "aw" an octave down, formant 2 above formant 1: a hollow, horn-like voice.
- **Nasal reed**: a custom vowel with formants 3 and 4 at the top and full, an octave up: a nasal, reedy buzz like an oboe or a muted brass.
- **Throat drone**: a custom vowel, formant 1 low and formant 2 strong, three octaves down: a deep, buzzing growl for drones.
