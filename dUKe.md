# dUKe

![dUKe](https://raw.githubusercontent.com/wiki/sebastien-bouffier/Bidoo/images/dUKe.png)

**Controller** · 12 HP

dUKe is a 4-slider CV controller. Each slider sweeps its output between a MIN and a MAX voltage, in a 0 to 10 V or -5 to 5 V range. A CV input adds to each slider, and two buttons throw all four sliders to the top or to the bottom at once.

## Quick start
1. Patch an OUT to a parameter, for example a VCF cutoff CV input.
2. Set MAX and MIN for that column to the useful span of the parameter.
3. Move the slider: the output goes from MIN (slider down) to MAX (slider up).
4. Press the ▲ button to send all four sliders to the top, the ▼ button to send them to the bottom.

## How to use it
- **Performance macro**: patch the four OUTs to cutoff, resonance, drive and reverb mix. Set MIN and MAX so the bottom is your calm sound and the top your loud one; ▲ and ▼ jump between both states.
- **Reversed sweep**: set MIN higher than MAX. Pushing the slider up then lowers the voltage, useful to close one filter while another opens.
- **Scaled modulation**: leave the slider at the bottom and patch an [VCV LFO](https://library.vcvrack.com/Fundamental/LFO) (OFFSET on, 0 to 10 V) into the jack under it. The LFO now moves between MIN and MAX; raise the slider to shift where it starts.
- **Polyphonic scaling**: patch a polyphonic CV (for example velocity from [VCV MIDI-CV](https://library.vcvrack.com/Core/MIDIToCVInterface)) into a slider input. The OUT has the same number of channels, each one mapped into MIN..MAX.

## Controls
| Control | Range | Description |
|---|---|---|
| MAX 1-4 | 0-10 V | Output when the slider is at the top. |
| MIN 1-4 | 0-10 V | Output when the slider is at the bottom. |
| Range switch 1-4 (-5V/+5V · 0V/+10V) | 0 to 10 V / -5 to 5 V | The bipolar setting subtracts 5 V from MIN and MAX. |
| Slider 1-4 | 0-100% | Position between MIN and MAX. |
| ▲ button | round button | All four sliders to the top. |
| ▼ button | round button | All four sliders to the bottom. |

## Inputs
| Input | Description |
|---|---|
| Slider CV 1-4 (jacks under the sliders) | Added to the slider: 10 V = full travel. The sum is clamped to the slider range. Polyphonic. |

## Outputs
| Output | Description |
|---|---|
| OUT 1-4 | MIN + (slider + CV) × (MAX − MIN) / 10. One channel per channel of the slider CV input (1 when unpatched). |

## Notes
- Nothing is saved besides the knobs, switches and sliders.
