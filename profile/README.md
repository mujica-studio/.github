# Mujica Studio

**A high-density Pion + Invar Slate Dark Digital Audio Workstation (DAW) powered by an out-of-process Rust audio, SoundFont2, hardware MIDI, and VST3/VST2 plugin engine.**

Mujica Studio pairs a crisp, Logic Pro–inspired GPU DAW interface written in **Pion + Invar** with a real-time **Rust** audio & VST plugin daemon (`mujica-engine` + `mujica-vst-host`), while also compiling to **WebGL2 / WASM** with a zero-dependency Signal `A320U.sf2` SoundFont2 / Web Audio / WebMIDI preview engine.

---

## Architecture

```mermaid
graph TD
    mujica["mujica-studio/mujica<br/>Flagship Slate Dark DAW Shell (Desktop std/proc Bridge & WebGL2/WASM)"]
    engine["mujica-studio/engine<br/>Rust Audio / SF2 / Hardware MIDI / Out-of-Process VST3·VST2 Daemon"]
    stage["mujica-studio/stage<br/>GPU Tracks, Piano Roll, Step Sequencer, Grand Staff Score & Perform Stage"]
    synth["mujica-studio/synth<br/>mujica-engine JSON IPC Codec + Browser SF2 / GM / WebMIDI Fallback"]
    midi["mujica-studio/midi<br/>Pure Pion Multi-Track SMF/JSON, Tempo Map, GM 128, Loop/Rec & WAV"]
    invar["AFK-surf/invar<br/>Pion GPU UI Toolkit"]

    mujica --> stage
    mujica --> synth
    mujica --> midi
    mujica --> invar
    mujica -. "JSON stdio IPC" .-> engine
    stage --> midi
    stage --> invar
    synth --> midi
    synth --> invar
```

---

## Repositories

| Repository | Release | Role | Dependencies |
| --- | --- | --- | --- |
| [**`mujica-studio/mujica`**](https://github.com/mujica-studio/mujica) | `v0.4.0` | Flagship **Mujica Studio** DAW: Logic Pro–style Slate Dark Control Bar + LCD, Library (VST3/SF2/GM), Inspector + Dual Channel Strips, Tracks ⇄ Perform + Docked Piano Roll / Mixer / Event List / Step Sequencer / Grand Staff Score (+ MusicXML 4.0), native `std/proc` engine bridge (`mujica_app`), WebGL2/WASM with auto-loaded Signal `A320U.sf2` (`mujica_web`), and 6-view 2× Retina GPU screenshot suite (`mujica_shots`). | `midi`, `stage`, `synth`, `invar` (+ runtime `engine`) |
| [**`mujica-studio/engine`**](https://github.com/mujica-studio/engine) | `v0.4.0` | Headless Rust real-time audio/MIDI/VST engine daemon (`mujica-engine` + `mujica-vst-host`): WASAPI/CoreAudio/ALSA with device recovery, `rustysynth` SoundFont2 (`A320U.sf2`), WinMM/CoreMIDI/ALSA MIDI I/O, out-of-process VST3/VST2 hosting (Kontakt 8 / Pianoteq 8), and 24-bit WAV stem bounce. | Rust (`cpal`, `rustysynth`, `midir`, `mujica-vst-host`) |
| [**`mujica-studio/midi`**](https://github.com/mujica-studio/midi) | `v0.2.0` | Pure Pion music kernel: multi-track SMF Type 0/1 & `.mujica` JSON codec, regions & tempo map, 128 GM voices, CC 64 sustain, loop/metronome/live recording, Undo/Redo ops, and stereo WAV renderer. | **Zero external dependencies** |
| [**`mujica-studio/stage`**](https://github.com/mujica-studio/stage) | `v0.4.0` | Invar Slate Dark GPU visual suite: Tracks Arrangement timeline with miniature note silhouettes, Piano Roll with 88-key mini ruler & velocity lollipops, 8×16 Step Sequencer with velocity sub-lane, Grand Staff Score + MusicXML 4.0 exporter, vertical channel-strip faders & stereo meters, and 88-key Perform Stage. | `midi`, `invar` (`dmath`, `paint`) |
| [**`mujica-studio/synth`**](https://github.com/mujica-studio/synth) | `v0.3.0` | Cross-platform engine & browser synth bridge: strongly-typed `mujica-engine` JSON IPC codec (`Cmd`/`Ev` for audio devices, 20Hz meters, VST3/VST2/SF2, editors, WAV bounce) plus zero-dep browser SoundFont2 & WebMIDI fallback (`mujica_synth.mjs`). | `midi`, `invar` (`hostapi`) |

---

## Quick Start

```bash
# 1. Build the native Rust audio / SoundFont2 / VST3·VST2 engine daemon
git clone https://github.com/mujica-studio/engine.git
cd engine && cargo build --release --workspace

# 2. Build & run the Pion + Invar DAW shell
git clone https://github.com/mujica-studio/mujica.git
cd mujica
bash scripts/test.sh
bash scripts/build-app.sh
MUJICA_ENGINE_BIN=../engine/target/release/mujica-engine ./out/mujica_app

# Or build the browser WebGL2 + Web Audio/SF2/WebMIDI preview
bash scripts/build-web.sh
```

---

## License

All repositories under `mujica-studio` are licensed under the **MIT License**.
