# Mujica Studio

**A pure Pion + Invar GPU Piano Studio — live concert visualizer, 88-key interactive keyboard, piano-roll editor, and cross-platform synth engine.**

Mujica Studio runs from one single Pion codebase across **native desktop (OpenGL / Vulkan)** and **browser (WebGL2 / WASM + Web Audio)**, built on a clean, modular multi-repository architecture with zero local path dependencies.

---

## Architecture

```mermaid
graph TD
    mujica["mujica-studio/mujica<br/>Flagship App (Liquid Glass UI · Desktop & WebGL2/WASM)"]
    stage["mujica-studio/stage<br/>GPU Piano Stage, 88-Key Geometry & Piano Roll"]
    synth["mujica-studio/synth<br/>Audio Protocol & Web Audio ES Module"]
    midi["mujica-studio/midi<br/>Pure Pion SMF Type 0/1 MIDI, Model, Editor & Playback"]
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
| [**`mujica-studio/mujica`**](https://github.com/mujica-studio/mujica) | `v0.1.0` | Flagship **Mujica Studio** app: Apple Two-Layer Liquid Glass shell, desktop (`mujica_app`), WebGL2/WASM (`mujica_web`), and 2× Retina headless GPU screenshot regression (`mujica_shots`). | `midi`, `stage`, `synth`, `invar` |
| [**`mujica-studio/midi`**](https://github.com/mujica-studio/midi) | `v0.1.0` | Pure Pion music kernel: SMF Type 0/1 MIDI codec, project/note/pedal data model, Undo/Redo editing ops, real-time playback scheduler, and built-in repertoire. | **Zero external dependencies** |
| [**`mujica-studio/stage`**](https://github.com/mujica-studio/stage) | `v0.1.0` | Invar GPU canvas widgets: 88-key piano layout & hit testing, SeeMusic-inspired falling-note waterfall / aurora / sparks stage, and Piano Roll + Sustain Pedal editor. | `midi`, `invar` (`dmath`, `paint`) |
| [**`mujica-studio/synth`**](https://github.com/mujica-studio/synth) | `v0.1.0` | Cross-platform audio & hardware MIDI bridge: Pion worker protocol (`__MUJICA_AUDIO__`) plus standalone zero-dep Web Audio ES module (`mujica_synth.mjs`). | `midi`, `invar` (`hostapi`) |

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
