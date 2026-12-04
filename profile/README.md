# Mujica Studio

**A pure Pion + Invar GPU Piano Studio — live concert visualizer, 5-view MIDI DAW, multi-track console mixer, SoundFont2/WebMIDI synth engine, and Apple Two-Layer Liquid Glass UI.**

Mujica Studio runs from one single Pion codebase across **native desktop (OpenGL / Vulkan)** and **browser (WebGL2 / WASM + 16-Channel GM / SoundFont2 / WebMIDI)**, built on a clean, modular multi-repository architecture with zero local path dependencies.

---

## Architecture

```mermaid
graph TD
    mujica["mujica-studio/mujica<br/>Flagship App (5-View Liquid Glass DAW · Desktop & WebGL2/WASM)"]
    stage["mujica-studio/stage<br/>GPU Perform Stage, Tracks Timeline, Piano Roll & 88-Key Geometry"]
    synth["mujica-studio/synth<br/>16-Ch GM Audio Worker, SoundFont2 (.sf2) & WebMIDI ES Module"]
    midi["mujica-studio/midi<br/>Pure Pion Multi-Track SMF/JSON, Tempo Map, GM 128, Loop/Rec & WAV"]
    invar["AFK-surf/invar<br/>Pion GPU UI & Liquid Glass Toolkit"]

    mujica --> stage
    mujica --> synth
    mujica --> midi
    mujica --> invar
    stage --> midi
    stage --> invar
    synth --> midi
    synth --> invar
```

---

## Repositories

| Repository | Release | Role | Dependencies |
| --- | --- | --- | --- |
| [**`mujica-studio/mujica`**](https://github.com/mujica-studio/mujica) | `v0.2.0` | Flagship **Mujica Studio** app: Apple Two-Layer Liquid Glass 5-view DAW (`Perform`, `Tracks`, `Roll`, `Mixer`, `Events` + `Library` & `Studio FX`), desktop (`mujica_app`), WebGL2/WASM (`mujica_web`), and 2× Retina GPU screenshot suite (`mujica_shots`). | `midi`, `stage`, `synth`, `invar` |
| [**`mujica-studio/midi`**](https://github.com/mujica-studio/midi) | `v0.2.0` | Pure Pion music kernel: multi-track SMF Type 0/1 & `.mujica` JSON codec, regions & tempo map, 128 GM voices, CC 64 sustain, loop/metronome/live recording, Undo/Redo ops, and stereo 16-bit WAV renderer. | **Zero external dependencies** |
| [**`mujica-studio/stage`**](https://github.com/mujica-studio/stage) | `v0.2.0` | Invar GPU visual suite: 88-key interactive keyboard, SeeMusic-style Perform Stage (16:9/9:16/WYSIWYG framing, live key trails, bloom, sparks, sustain wash), Tracks Arrangement timeline + tempo curve, and Piano Roll + velocity & sustain lanes. | `midi`, `invar` (`dmath`, `paint`) |
| [**`mujica-studio/synth`**](https://github.com/mujica-studio/synth) | `v0.2.0` | Cross-platform audio & hardware MIDI bridge: 16-channel GM worker protocol (`__MUJICA_AUDIO__`, SMF/WAV export, settings persistence) plus zero-dep browser SoundFont2 (`.sf2`) & WebMIDI engine (`mujica_synth.mjs`). | `midi`, `invar` (`hostapi`) |

---

## Quick Start

```bash
git clone https://github.com/mujica-studio/mujica.git
cd mujica

# Run static Liquid Glass audit & UI integration tests
bash scripts/test.sh

# Build WebGL2 + Web Audio bundle (web/mujica_web.wasm)
bash scripts/build-web.sh

# Build native desktop binary (out/mujica_app)
bash scripts/build-app.sh
```

---

## License

All repositories under `mujica-studio` are licensed under the **MIT License**.
