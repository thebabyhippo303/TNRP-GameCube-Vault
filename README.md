<div align="center">

<img src="launcher/icon.png" alt="TNRP GameCube Vault emblem" width="128">

# TNRP GameCube Vault

**16 native GameCube static recompilations in one standalone multi-game launcher for Linux x86-64, Windows x64, and Android arm64**

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Release: v0.1.0](https://img.shields.io/badge/Release-v0.1.0%20(Linux%20%2B%20Windows%20%2B%20Android)-brightgreen)](https://github.com/thebabyhippo303/TNRP-GameCube-Vault/releases/tag/v0.1.0)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86--64%20%7C%20Windows%20x64%20%7C%20Android%20arm64-2f81f7.svg)](#quick-start)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%205edcd97-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%203afce85-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.21-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)
[![Visit nimbusrecomp.org](https://img.shields.io/badge/web-nimbusrecomp.org-ff69b4.svg)](https://nimbusrecomp.org)

</div>

---

**TNRP GameCube Vault** brings all **16 standalone GameCube static-recompilation ports** from **[nimbusrecomp.org](https://nimbusrecomp.org)** together into a single self-contained launcher for **Linux x86-64 (`.run`)**, **Windows x64 (`.exe`)**, and **Android arm64 (`.apk`)**.

Every game's PowerPC code is translated ahead of time to C (**[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**) and runs natively on the clean GPL-3.0 **[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)** host and **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)** Vulkan renderer — with **zero emulation, zero interpreter, and zero fallback path**. Every game in the Vault ships with its verified initial Aurora shader pipeline table (`initial_pipeline_cache.db`) precompiled at startup so shaders warm up before gameplay begins, while any unseen shaders still compile seamlessly on demand.

> **No game code, ROMs, or assets are in this repository or in any release.** You must supply your own legally dumped USA GameCube disc image for each game you want to play. The launcher checks each game's disc ID and `main.dol` SHA-256 before launching (see [`PROVENANCE.md`](PROVENANCE.md)).

[Quick Start](#quick-start) · [All 16 Included Games](#all-16-included-games) · [What's in v0.1.0](#whats-in-v010) · [Controls & Hotkeys](#controls--hotkeys) · [Building from Source](#building-from-source) · [License & Provenance](#license--provenance)

---

## Quick Start

### Prebuilt Launchers ([`v0.1.0` on Releases](https://github.com/thebabyhippo303/TNRP-GameCube-Vault/releases/tag/v0.1.0))

Download the Vault for your system, launch it, pick any of the 16 games from the carousel, point it to your legally dumped USA disc image, and press **Play** — no coding or build toolchain required.

| Platform | Download (`v0.1.0`) | Size | How to run |
| :--- | :--- | ---: | :--- |
| **Linux x86-64** | [`tnrp-gamecube-vault-linux-x86_64.run`](https://github.com/thebabyhippo303/TNRP-GameCube-Vault/releases/download/v0.1.0/tnrp-gamecube-vault-linux-x86_64.run) | 1.17 GiB (1,202.6 MiB) | `chmod +x tnrp-gamecube-vault-linux-x86_64.run && ./tnrp-gamecube-vault-linux-x86_64.run` |
| **Windows x64** | [`tnrp-gamecube-vault-windows-x86_64.exe`](https://github.com/thebabyhippo303/TNRP-GameCube-Vault/releases/download/v0.1.0/tnrp-gamecube-vault-windows-x86_64.exe) | 863.8 MiB | Double-click to launch |
| **Android arm64** | [`tnrp-gamecube-vault-android-arm64.apk`](https://github.com/thebabyhippo303/TNRP-GameCube-Vault/releases/download/v0.1.0/tnrp-gamecube-vault-android-arm64.apk) | 1.20 GiB (1,230.2 MiB) | Install APK, pick a game & disc, and tap **Play** |
| **Checksums** | [`SHA256SUMS`](https://github.com/thebabyhippo303/TNRP-GameCube-Vault/releases/download/v0.1.0/SHA256SUMS) | — | Verify download integrity |

**Supported disc formats:** `.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`, `.zip`, `.7z`, and `.rar` (including multi-part `.rar` archives on desktop).

---

## All 16 Included Games

Prefer a lightweight single-game download instead of the full 16-game Vault? Every title below is also available as its own standalone repository and release:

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
| 10 | **Darkened Skye** | `GDQE7L` | 64 | [Darkened-Sky-Recomp-Bring-Up](https://github.com/thebabyhippo303/Darkened-Sky-Recomp-Bring-Up) |
| 11 | **Finding Nemo** | `GNEE78` | 58 | [Finding-Nemo-Recomp-Bringup](https://github.com/thebabyhippo303/Finding-Nemo-Recomp-Bringup) |
| 12 | **Hello Kitty Roller Rescue** | `GH6EAF` | 45 | [Hello-Kitty-Roller-Rescue-GC-Recomp](https://github.com/thebabyhippo303/Hello-Kitty-Roller-Rescue-GC-Recomp) |
| 13 | **Power Rangers: Dino Thunder** | `GRUE78` | 80 | [Power-Rangers-Dino-Thunder-Recomp](https://github.com/thebabyhippo303/Power-Rangers-Dino-Thunder-Recomp) |
| 14 | **Samurai Jack: The Shadow of Aku** | `GJCE8P` | 126 | [Samurai-Jack-The-Shadow-of-Aku-GC-Recomp](https://github.com/thebabyhippo303/Samurai-Jack-The-Shadow-of-Aku-GC-Recomp) |
| 15 | **Teenage Mutant Ninja Turtles (2003)** | `GTFEA4` | 55 | [TMNT-GC-RECOMP](https://github.com/thebabyhippo303/TMNT-GC-RECOMP) |
| 16 | **TMNT 3: Mutant Nightmare** | `G3QEA4` | 59 | [TMNT3-GC-RECOMP](https://github.com/thebabyhippo303/TMNT3-GC-RECOMP) |

---

## What's in `v0.1.0`

- **All 16 GameCube ports in one launcher:** switch between any title from the built-in multi-game carousel on **Linux x86-64**, **Windows x64**, and **Android arm64** (`org.nimbusrecomp.tnrpgamecubevault`).
- **Pre-built Aurora shader warmup for all 16 games:** every title includes its verified `initial_pipeline_cache.db` shader table precompiled at startup, with seamless on-demand compilation for any unseen shaders.
- **Vulkan rendering (1×–6×):** powered by [Eye of Providence `v0.1.21`](https://github.com/thebabyhippo303/eye-of-providence) with configurable internal resolution scaling, VSync, fullscreen, performance overlay (`F3`), customizable touch controls on Android, and in-game menu (`F1`).
- **Saves, save states & HD texture packs:** per-game memory card saves (with realistic EXI transfer timing in `Kami-No-Shinden 5edcd97`), full-state save/load (`F5` / `F7` and `F1` menu), and per-game HD texture pack loading.
- **Broad hardware support:** desktop packages include baseline fallback builds for older pre-AVX2 x86-64 CPUs (pre-2013) on both Linux and Windows alongside modern AVX2 builds.

### Release Stack (`v0.1.0`)

| Component | Source | Revision |
| :--- | :--- | :--- |
| Host | [Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden) | `main @ 5edcd97` |
| Renderer | [Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence) | `v0.1.21` |
| Translator | [Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter) | `main @ 3afce85` |

---

## Controls & Hotkeys

GameCube controllers and standard gamepads work out of the box.

| Key | Action |
| :--- | :--- |
| `F1` | Renderer menu (picture, scaling, performance, controls, save states) |
| `F3` | Performance overlay |
| `F5` / `F7` | Save state / load newest state |
| `F11` | Toggle fullscreen |

---

## Building from Source

See [`docs/BUILDING.md`](docs/BUILDING.md) for full instructions to build the Vault from source using your own legally dumped discs.

| Path | What it is |
| :--- | :--- |
| `build.py` | Builds the multi-game launcher from source with your own discs |
| `game.json` | Manifest of all 16 GameCube titles and verified `main.dol` digests |
| `lift/<GAME_ID>/` | Translation recipes (`profile.json`, `gx.json`, optional `rel-images.txt` / clean-room optimizations) for all 16 titles |
| `docs/` | Build instructions (`BUILDING.md`) |
| `launcher/` | Desktop launcher source for Linux and Windows |
| `android/` | Android application source (`org.nimbusrecomp.tnrpgamecubevault`) |
| `packaging/`, `tools/` | Single-file packaging scripts |
| `versions.json` | Exact upstream revisions used for `v0.1.0` |

---

## License & Provenance

This repository is licensed under **GPL-3.0-only** ([`LICENSE`](LICENSE)). Third-party components and their licenses are listed in [`PROVENANCE.md`](PROVENANCE.md) with full license texts in [`LICENSES/`](LICENSES/).

No game code, assets, or copyrighted materials from any included title are in this repository or its releases. All game titles belong to their respective rights holders, who are not affiliated with this project.
