# MUSICALVERSE

A single-file, zero-build web music suite built with HTML, CSS, and vanilla JavaScript on top of the Web Audio API[cite: 2]. It combines a multi-octave piano studio, a 4-lane rhythm arcade, a synth sound lab, and a local performance analyst[cite: 2].

## Modes & Features

- **Free Play:** 61-key interactive piano range (`C2`–`C7`, MIDI `36`–`96`) with pointer glide/sustain, octave shifting (`1`–`5`), scale lock (*Major*, *Minor*, *Pentatonic*, *Blues*), pitch bend, and a record/loop recorder[cite: 2].
- **Rhythm Arcade:** 4-lane gameplay across 5 built-in tracks (*Neon Drift*, *Ultraviolet*, *Chrome Hearts*, *Midnight Circuit*, *Quantum Rain*), 4 difficulties (*Beginner*–*Expert*), modifiers (*Mirror*, *Blind*, *Hyper*, *Slow*), tap/hold/slide notes, synthesized kick & bass backing, grades (`S`–`D`), and post-run timing diagnostics[cite: 2].
- **Sound Lab:** Multi-oscillator instrument presets (*Grand Piano*, *Electric Piano*, *Synthwave Lead*, *Ambient Pad*, *Organ*, *Celesta*, *Bass Synth*, *Strings*), waveform overrides (`instrument`, `sine`, `triangle`, `sawtooth`, `square`), live ADSR envelope canvas, spectrum bars, and custom presets saved to `localStorage`[cite: 2].
- **Stats:** Persistent tracking in `localStorage` (`nv_st`) covering play time, note range, intervals, max polyphony, estimated tonal centre, pitch-class distribution, accuracy trend, and recent arcade runs[cite: 2].
- **Settings & Visuals:** Master volume, particle/key-label toggles, audio engine reset, 3D octahedron home visual, perspective grid, frequency bars, and `prefers-reduced-motion` support[cite: 2].

## Getting Started

1. Open `musicalverse.html` directly in a modern browser (or serve it from any static HTTP server)[cite: 2].
2. Click, tap, or press a key to unlock and initialize the Web Audio context[cite: 2].

## Controls

### Global Shortcuts
- `1` / `2` / `3` / `4` — Jump to **Play**, **Arcade**, **Lab**, or **Stats** from Home[cite: 2].
- `Esc` — Quit an active arcade run or return to Home[cite: 2].

### Free Play & Sound Lab
- **Lower row (`Z S X D C V G B H N J M , L . ; /`):** Base octave notes[cite: 2].
- **Upper row (`Q 2 W 3 E R 5 T 6 Y 7 U I 9 O 0 P`):** Upper octave notes[cite: 2].
- `↑` / `↓` — Shift octave[cite: 2].
- `Space` — Hold sustain pedal[cite: 2].
- **Mouse / Touch:** Click, drag across keys to glide, or use the Pitch bend slider[cite: 2].

### Rhythm Arcade
- `1` `2` `3` `4` (or tap/drag across the 4 lanes) — Hit taps, hold bars, and slide notes[cite: 2].
- `Enter` — Start the selected song from the arcade menu[cite: 2].

## Tech Stack & Storage

- **Frontend & Audio:** HTML5, CSS3, Vanilla JS, Web Audio API (`AudioContext`, `BiquadFilterNode`, `WaveShaperNode`, `DelayNode`, `ConvolverNode`, `DynamicsCompressorNode`, `AnalyserNode`), Google Fonts (*Space Grotesk*, *Unbounded*)[cite: 2].
- **Persistence:** `localStorage` keys `nv_st` (stats), `nv_presets` (custom lab presets), and `nv4_<song>_<diff>` (arcade best scores)[cite: 2].
