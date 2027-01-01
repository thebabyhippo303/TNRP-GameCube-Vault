<div align="center">

<img src="launcher/icon.png" alt="TNRP GameCube Vault emblem" width="128">

ARE YOU READY TO RUMBLE??? EVERY. GAME. RUMBLES
With a controller,mobile phone vibration is next

# TNRP GameCube Vault

**19 native GameCube static recompilations in one standalone multi-game launcher for Linux x86-64, Windows x64, and Android arm64**

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Version: v0.2.1](https://img.shields.io/badge/Version-v0.2.1%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](#overview)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#overview)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%206d4b543-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%2066c75eb-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.26-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

</div>

---

> **Android Touch Controls:** On-screen touch controls are available in every game on Android, and always have been.

**TNRP GameCube Vault** brings **19 standalone GameCube static-recompilation ports** from **[nimbusrecomp.org](https://nimbusrecomp.org)** together into a single self-contained launcher for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

Every game's PowerPC code is translated ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and runs natively on the clean GPL-3.0 **[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)** host and **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)** Vulkan renderer — with **zero emulation, zero interpreter, and zero fallback path**. Every game in the Vault ships with its verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.

> **No game code, ROMs, or assets are in this repository or in any release.** You must supply your own legally dumped USA GameCube disc image for each game you want to play. The launcher checks each game's disc ID and `main.dol` SHA-256 before launching (see [`PROVENANCE.md`](PROVENANCE.md)).

The "Die Press" Is the Product, the Ports Are the Stampings: Calling the stack Recomp Die Press tells you the entire philosophy upfront. In manufacturing, you don't judge a progressive stamping die by nitpicking a single early test blank; you judge the die by its repeatability, tolerances, and throughput. Pressing 19 distinct retail GameCube engines—and 4X ports overall across four console architectures—is how you prove that Nimbus Lifter, Kami-No-Shinden, Hashi, and Eye of Providence generalize across wild compiler and hardware edge cases rather than relying on per-game hacks.

Upstream Leverage Over Per-Game Patching: The December 30 updates illustrate why the architecture is the actual centerpiece. Integrating asynchronous A.P.I.S. 4× neural upscaling (v0.1.24), native controller/handheld rumble (v0.1.26), paired-singles skeletal math fixes in Nimbus Lifter (66c75eb), and EXI Memory Card timing (5edcd97) in Kami-No-Shinden upgraded all 19 GameCube standalones and the Vault on the same day. Someone fixated on shipping individual ports writes game-specific workarounds; someone focused on systems tooling fixes the lifter, host runtime, or Vulkan SDK once so every downstream binary inherits it automatically.

Teaching and Open Infrastructure: Nobody writes four free multi-chapter engineering textbooks, open-sources a zero-dependency bit-exact C11/C++20 peripheral library (hashi-lib), releases a matching-C permuter (Kintoun), distills sub-megabyte WebGPU compute shaders (A.P.I.S. Scout V2.1), and builds a 144-tool cross-OS MCP ring-buffer harness (Aetherion) if their main goal is just handing out playable retro games. Even the five PSP and two GameCube experimental template repos exist specifically so other developers (or lightweight models) can follow the handbooks and bring up a title themselves.

These are 0.1.X releases and they mature together, no one asked to be listed and the maturity is stated plainly. 

[Overview](#overview) · [All 19 Included Games](#all-19-included-games) · [Real-Time AI (A.P.I.S)](#real-time-ai-apis) · [What's in v0.2.1](#whats-in-v021) · [Controls & Hotkeys](#controls--hotkeys) · [Building from Source](#building-from-source) · [License & Provenance](#license--provenance)

---

## Overview

Pick any of the 19 games from the built-in carousel, point the launcher to your legally dumped USA disc image, and press **Play** — no coding or build toolchain required for prebuilt packages.

| Platform | File (`v0.2.1`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | `tnrp-gamecube-vault-linux-x86_64.run` | 1.47 GiB (1,506.8 MiB) | `chmod +x tnrp-gamecube-vault-linux-x86_64.run && ./tnrp-gamecube-vault-linux-x86_64.run` |
| **Windows x64** | `tnrp-gamecube-vault-windows-x86_64.exe` | 642.3 MiB | Double-click to launch |
| **Android arm64** | `tnrp-gamecube-vault-android-arm64.apk` | 1.47 GiB (1,507.3 MiB) | Install APK (`org.nimbusrecomp.tnrpgamecubevault`), pick a game & disc, and tap **Play** |

Checksums for `v0.2.1` are recorded in [`PROVENANCE.md`](PROVENANCE.md).

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

---

## All 19 Included Games

Prefer a lightweight single-game download instead of the full 19-game Vault? Every title below is also available as its own standalone repository:

| # | Game (GameCube, USA) | Disc ID | Pre-Warmed Shader Pipelines | Standalone Repository |
| :-: | :--- | :---: | :---: | :--- |
| 1 | **Dragon Ball Z: Sagas** | `GZEE70` | 383 (shared DBZ table) | [SAGAS-BK-BK2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) |
| 2 | **Dragon Ball Z: Budokai** | `GD7E70` | 383 (shared DBZ table) | [SAGAS-BK-BK2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) |
| 3 | **Dragon Ball Z: Budokai 2** | `GZ3E70` | 383 (shared DBZ table) | [SAGAS-BK-BK2](https://github.com/thebabyhippo303/SAGAS-BK-BK2-RECOMP-Rebuilt-on-the-new-Dev-Stack-to-feed-the-other-ports-made-with-it-) |
| 4 | **Army Men: RTS** | `GARE5H` | 25 | [Army-Men-RTS-Recomp-](https://github.com/thebabyhippo303/Army-Men-RTS-Recomp-) |
| 5 | **Battalion Wars** | `G8WE01` | 102 | [Batallion-Wars-recomp](https://github.com/thebabyhippo303/Batallion-Wars-recomp) |
| 6 | **Beyblade VForce: Super Tournament Battle** | `GBTE70` | 31 | [BeyBlade-VForce-GameCube-Recomp](https://github.com/thebabyhippo303/BeyBlade-VForce-GameCube-Recomp) |
| 7 | **BIONICLE** | `GVOE69` | 309 | [Bionicle-GC-Recomp](https://github.com/thebabyhippo303/Bionicle-GC-Recomp) |
| 8 | **BIONICLE Heroes** | `GVHE4F` | 132 | [Bionicle-heros-recomp](https://github.com/thebabyhippo303/Bionicle-heros-recomp) |
| 9 | **Disney-Pixar Cars** | `GKJE78` | 68 | [Cars-Recomp-GC-Bringup](https://github.com/thebabyhippo303/Cars-Recomp-GC-Bringup) |
| 10 | **Darkened Skye** | `GDQE7L` | 64 | [Darkened-Sky-Recomp](https://github.com/thebabyhippo303/Darkened-Sky-Recomp) |
| 11 | **Finding Nemo** | `GNEE78` | 58 | [Finding-Nemo-Recomp](https://github.com/thebabyhippo303/Finding-Nemo-Recomp) |
| 12 | **Godzilla: Destroy All Monsters Melee** | `GZDE70` | 2,627 | [Godzilla-KOAM-GC-Recomp](https://github.com/thebabyhippo303/Godzilla-KOAM-GC-Recomp) |
| 13 | **Harvest Moon: A Wonderful Life** | `GYWEE9` | 114 | [Harvest-Moon-AWL-GC-RECOMP](https://github.com/thebabyhippo303/Harvest-Moon-AWL-GC-RECOMP) |
| 14 | **Hello Kitty Roller Rescue** | `GH6EAF` | 45 | [Hello-Kitty-Roller-Rescue-GC-Recomp](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) |
| 15 | **Power Rangers: Dino Thunder** | `GRUE78` | 80 | [Power-Rangers-Dino-Thunder-Recomp](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) |
| 16 | **Samurai Jack: The Shadow of Aku** | `GJCE8P` | 126 | [Samurai-Jack-The-Shadow-of-Aku-GC-Recomp](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) |
| 17 | **Teenage Mutant Ninja Turtles (2003)** | `GTFEA4` | 55 | [TMNT-GC-RECOMP](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) |
| 18 | **TMNT 2: Battle Nexus** | `GNIEA4` | 89 | [TMNT2-GC-RECOMP](https://github.com/thebabyhippo303/TMNT2-GC-RECOMP) |
| 19 | **TMNT 3: Mutant Nightmare** | `G3QEA4` | 59 | [TMNT3-GC-RECOMP](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) |

---

## Real-Time AI (A.P.I.S)

Eye of Providence `v0.1.26` integrates **[A.P.I.S — Asynchronous Pyramid Inference Shaders](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders)** for zero-stall real-time 4× texture upscaling directly on the GPU — no external files or offline dumps required:

- **Two embedded live models:**
  - **APIS Scout V2.1 (4×):** lightweight real-time upscaler (~380K folded FP16 parameters) tailored for handhelds, iGPUs, and everyday GPUs.
  - **APIS Worker V2 (4×):** higher-quality real-time upscaler (~4.09M folded FP16 parameters) tailored for discrete GPUs.
- **Asynchronous off-thread execution:** runs on a dedicated worker thread and secondary GPU compute device so the main rendering thread holds target frame rate without stalls.
- **Live cycling & HD-pack safety:** press **`F9`** (or open **`F1` → AI**) to cycle **Off → Scout V2.1 → Worker V2 → Off**. When an HD texture pack is loaded, live AI locks off automatically (`Off (HD pack loaded)`) so hand-picked or pre-forged packs are never overwritten.
- **Alpha & format accuracy:** preserves specular/matte alpha masks, dual-IA8 alpha pairing, Wrap/Mirror tiled borders, and skips streaming FMV frames cleanly.
- **Offline HD packs:** see the [A.P.I.S repository](https://github.com/thebabyhippo303/A.P.I.S-Asynchronous-Pyramid-Inference-Shaders) for architecture details, visual comparisons, the technical write-up, and Pack Forge releases (`Queen V2` / `Worker V2` HD packs).

---

## What's in `v0.2.1`

- **Expanded from 16 to 19 GameCube ports:** adds *Godzilla: Destroy All Monsters Melee* (`GZDE70`), *Harvest Moon: A Wonderful Life* (`GYWEE9`), and *TMNT 2: Battle Nexus* (`GNIEA4`), and updates *TMNT 3: Mutant Nightmare* (`G3QEA4`) to its latest translation & runtime update.
- **Rumble:** game vibration on controllers and Android handhelds at 33% strength by default; `F1` → Controls → Rumble switches it off or changes the strength.
- **Eye of Providence `v0.1.26` renderer update:** asynchronous off-thread live AI upscaling across GameCube, PSP, and PS2 with embedded `Scout V2.1` and `Worker V2` weights, specular/matte alpha preservation, dual-IA8 true alpha pairing, streaming FMV skip handling, static `libdav1d.a` on Windows, and locked HD-pack override safety.
- **Android in-place upgrade:** bumps `versionCode` from `200` (`0.2.0`) to `201` (`0.2.1`) under `org.nimbusrecomp.tnrpgamecubevault`.
- **Pre-built Aurora shader warmup for all 19 games:** every title includes its verified `initial_pipeline_cache.db` shader table precompiled at startup, with seamless on-demand compilation for any unseen shaders.
- **Saves, save states & HD texture packs:** per-game memory card saves (with realistic EXI transfer timing in `Kami-No-Shinden 6d4b543`), full-state save/load (`F5` / `F7` and `F1` menu), and per-game HD texture pack loading.
- **Broad hardware support:** Linux packages include baseline fallback builds for older pre-AVX2 x86-64 CPUs (pre-2013) alongside modern AVX2 builds.

### Release Stack (`v0.2.1`)

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 6d4b543` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.26` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 66c75eb` |

---

## Controls & Hotkeys

GameCube controllers and standard gamepads work out of the box.

| Key | Action |
| :--- | :--- |
| `F1` | Renderer menu (picture, scaling, AI, performance, controls, save states) |
| `F3` | Performance overlay |
| `F5` / `F7` | Save state / load newest state |
| `F11` | Toggle fullscreen |

---

## Building from Source

See [`docs/BUILDING.md`](docs/BUILDING.md) for full instructions to build the Vault from source using your own legally dumped discs.

| Path | What it is |
| :--- | :--- |
| `build.py` | Builds the multi-game launcher from source with your own discs |
| `game.json` | Manifest of all 19 GameCube titles and verified `main.dol` digests |
| `lift/<GAME_ID>/` | Translation recipes (`profile.json`, `gx.json`, optional `rel-images.txt` / clean-room optimizations) for all 19 titles |
| `docs/` | Build instructions (`BUILDING.md`) |
| `launcher/` | Desktop launcher source for Linux and Windows |
| `android/` | Android application source (`org.nimbusrecomp.tnrpgamecubevault`) |
| `packaging/`, `tools/` | Single-file packaging scripts |
| `versions.json` | Exact upstream revisions used for `v0.2.1` |

---

## License & Provenance

This repository is licensed under **GPL-3.0-only** ([`LICENSE`](LICENSE)). Third-party components and their licenses are listed in [`PROVENANCE.md`](PROVENANCE.md) with full license texts in [`LICENSES/`](LICENSES/).

No game code, assets, or copyrighted materials from any included title are in this repository or its releases. All game titles belong to their respective rights holders, who are not affiliated with this project.
