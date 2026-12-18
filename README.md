# SYNTH-80 (JS-80 Web Synthesizer)

A single-file, browser-based polyphonic analog synthesizer simulation built with HTML, CSS, and vanilla JavaScript on top of the Web Audio API.

- **Live Demo:** [sharag.com/projects/music.html](https://sharag.com/projects/music.html)
- **Entry File:** `music.html`

## Features

- **25-Key Interactive Keyboard (C3–C5):** Dynamically rendered white and black keys with mouse, touch, and QWERTY keyboard support, plus a live polyphony counter.
- **Oscillator & Octave Shift:** Switch between `sine`, `square`, `sawtooth`, and `triangle` waveforms and shift octaves from `-2` to `+2`.
- **ADSR Envelope:** Real-time Attack, Decay, Sustain, and Release shaping per voice.
- **Biquad Filter:** Toggle between Low-Pass (`LP`) and High-Pass (`HP`) modes with Cutoff Frequency (`20–12000 Hz`) and Resonance (`Q`).
- **Effects & Visualizer:** Built-in Delay Time control, Reverb slider, Master Volume, and a real-time `<canvas>` time-domain oscilloscope.
- **Presets:** One-click sound presets (*Classic Lead*, *Warm Pad*, *Pluck / Marimba*, *Punchy Bass*, *8-Bit Square*).

## Getting Started

1. Open `https://sharag.com/projects/music.html` directly in a modern browser, or open `music.html` locally.
2. Click/tap a key (or click **Audio Engine Active**) to initialize the Web Audio context if your browser suspends autoplay.

## Controls

### Keyboard Bindings

| Keys | Notes (Base C3–F4) |
| `A` `S` `D` `F` `G` `H` `J` `K` `L` `;` `'` | White keys (C3, D3, E3, F3, G3, A3, B3, C4, D4, E4, F4) |
| `W` `E` `T` `Y` `U` `O` `P` | Sharp/black keys (C#3, D#3, F#3, G#3, A#3, C#4, D#4) |

### Pointer & Controls
- **Mouse / Touch:** Click, drag across keys (`mouseenter` while left-button held), or tap keys to play.
- **Top Bar:** Select a preset, adjust Master Volume, or resume the audio engine.
- **Panels:** Tune Oscillator waveform/octave, ADSR sliders, LP/HP Filter, Reverb/Delay sliders, and watch the scope.

## Tech Stack & Dependencies

- **Core:** HTML5, CSS3, Vanilla JavaScript (Web Audio API: `AudioContext`, `OscillatorNode`, `BiquadFilterNode`, `GainNode`, `DelayNode`, `ConvolverNode`, `AnalyserNode`).
- **CDN Assets (loaded in `music.html`):** Tailwind CSS (`cdn.tailwindcss.com`) and Font Awesome (`6.4.0`).

## Notes & Known Quirks in Current Code

- **Reverb & Delay sliders:** `reverb` and `delay` update `synthState` and UI labels, while `convolverNode` uses a static 1.5s impulse response and `delayNode` uses a fixed `0.3` feedback gain rather than live slider modulation.
- **Window resize:** Resizing the browser re-renders the keyboard via `renderKeyboard()`, which can clear active key styling mid-note.
- **Audio unlock:** Clicking the header button calls `initAudioEngine()` / `resume()`, though its label stays `"Audio Engine Active"`.
