[![Rocko DAW](https://raw.githubusercontent.com/aivrar/rocko-daw/main/docs/assets/hero.png)](https://agentrocko.com/)

# Rocko DAW Wiki

**Rocko DAW** is an AI-native, multi-track Digital Audio Workstation built as a self-contained **Rocko App** (`agent-rocko-app`) for [Agent Rocko](https://github.com/aivrar/AgentRocko).

---

## What's New in `v0.3.0` (Game SFX Lab & Track FX Rack)
- **Deterministic Game SFX Synthesizer (`sfx_generate`):** Generate seeded 44.1 kHz PCM WAV arcade/game sound effects (`laser`, `explosion`, `jump`, `coin`, `hit`, `powerup`, `blip`, `select`) with SHA-256 receipts ready for **Rocko Game Studio**.
- **Per-Track Web Audio FX Rack (`fx_chain_set`):** Editable per-track DSP chains (`reverb`, `delay`, `chorus`, `bitcrusher`, `lowpass`, `compressor`) with optimistic revision locking (`409` on conflict) and dedicated Canvas UI (`ui/fx_rack.js`, `ui/labs.js`).
- **Pure-Stdlib Isolated Base (`isolate_from_shared: true`, `requirements: []`):** `13` tools, `26/26` Linux Python 3.14 tests (`0` `ResourceWarning`s), [`docs/SKILL.md`](https://github.com/aivrar/rocko-daw/blob/main/docs/SKILL.md).

---

## Install in Agent Rocko
1. Open **Apps** in Agent Rocko (or **Rocko App Manager**).
2. Search GitHub for `rocko-daw` (topic `agent-rocko-app`) or paste `https://github.com/aivrar/rocko-daw`.
3. Review the preflight permissions (`data.read`, `data.write`) and click **Install**.
4. Open **Rocko DAW** on Canvas — it runs immediately with zero external downloads.

---

## Quick Start
1. Click **Starter Groove** in the top transport bar to load a 3-track Drums + Analog Bass + Synth Chords pattern.
2. Press **Play** to audition via the built-in zero-CDN Web Audio polyphonic synth engine.
3. Select any track on the left to edit notes in the clickable 16th-note **Piano Roll**, change instrument voices (`synth`, `piano`, `bass`, `drums`), or adjust Mute / Solo / Volume.
4. Click **Export MIDI** to download a Standard MIDI File (`.mid`), or **AI Track Brief** to generate a structured prompt for Rocko's native **Stable Audio Lab**, **ACE-Step 1.5**, **Chatterbox TTS**, **`python-audio-separator`**, or agent-driven MIDI composition (`project_edit`).

---

## Native Agent Rocko Audio Bridges
Core Rocko DAW stays lean and MIT-licensed by bridging to Agent Rocko's built-in optional engines rather than duplicating them:
- **21 native CAS DSP effects** (`media.audio`: EQ, reverb, echo, compressor, de-reverb, de-ess, noise gate, tempo/pitch, LUFS/peak normalize)
- **Stem separation** (`media.audio` `stem_*` powered by optional `python-audio-separator` — Demucs & RoFormer)
- **AI music & SFX** (`ACE-Step 1.5` with LoRA/Base tasks, `Stable Audio Lab` with Control audio, `MiniMax Music`, `Chatterbox TTS + Voice Conversion`)

---

## Optional Companion Sub-Packs & Updates
Click **Optional Packs** inside Rocko DAW to inspect, toggle, or view safe side-by-side update plans for heavy or GPLv3 companions (each lives in its own isolated app/venv so core Rocko DAW and core Agent Rocko stay MIT-clean):
- **`analysis`** (`basic-pitch`, `all-in-one`, `librosa`) — Audio-to-MIDI & song structure analysis
- **`essentia`** — Extended MIR audio descriptors
- **`fx`** (`spotify/pedalboard`, GPL-3.0) — Studio FX chains & VST3/LV2 plugin host
- **`synths`** (`Surge XT`, `Vital`, `LSP`, `Calf`, `Cardinal`, `SuperCollider`, GPL-3.0) — Open-source instruments & modular synthesis
- **`heart`** (`HeartMuLa/heartlib`, isolated Python 3.12) — Additional open music generation
- **`deformer`** (`facebookresearch/DeFormer`) — 12-stem instrument separation

### Side-by-Side Upgrades
Project data lives exclusively in `rocko-daw`'s isolated SQLite database. Companion packs hold zero project data, so you can install a new version side-by-side, verify it, switch preference, and roll back cleanly at any time.

---

## Tool Reference
`project_list`, `project_create`, `project_read`, `project_edit`, `midi_import`, `midi_export`, `midi_render` (optional FluidSynth CLI + `.sf2`), `pack_list`, `pack_set`, `pack_update_plan`, `ace_flash_plan`, `sfx_generate`, `fx_chain_set`.

---

## Agent Rocko Ecosystem

- **Core Workspace:** [Agent Rocko](https://github.com/aivrar/AgentRocko) · [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [Windows `.exe` Releases](https://github.com/aivrar/AgentRocko/releases/latest)
- **All 11 Official MIT Rocko Apps:** [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio) · [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko LoRA Studio](https://github.com/aivrar/rocko-lora-studio) · [Rocko Talking Studio](https://github.com/aivrar/rocko-talking-studio) · [Rocko Torrent](https://github.com/aivrar/rocko-torrent) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio)
- **5 Official Curated MIT Skill Packs ([`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill)):** [Rocko GameDev Skills](https://github.com/aivrar/rocko-gamedev-skills) · [Rocko 3D Blender Skills](https://github.com/aivrar/rocko-3d-blender-skills) · [Rocko Motion Video Skills](https://github.com/aivrar/rocko-motion-video-skills) · [Rocko UI Craft Skills](https://github.com/aivrar/rocko-ui-craft-skills) · [Rocko Gemini Dev Skills](https://github.com/aivrar/rocko-gemini-dev-skills)
