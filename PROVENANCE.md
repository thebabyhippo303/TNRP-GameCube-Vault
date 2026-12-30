# Provenance

## Game input (not in this repository)

- Dragon Ball Z: Sagas, GameCube `GZEE70`, SHA-256 of `main.dol`: `eaa4457d9c67647ce6901aecf3bc53681b12bc44b7c09532145d4f1b064efdf1`
- Dragon Ball Z: Budokai, GameCube `GD7E70`, SHA-256 of `main.dol`: `0a18b011bfa636664932fbdeb1677fa5c6af660d298f2f0c6eeb9294252962cd`
- Dragon Ball Z: Budokai 2, GameCube `GZ3E70`, SHA-256 of `main.dol`: `e8940f32d9e91a34a0b4d7c3e67c1467bfd52f49ad8d9f476a516adbf3cebe17`
- Army Men: RTS, GameCube `GARE5H`, SHA-256 of `main.dol`: `e6d2cdf337b09ae067c679df788c8850eba8b1a934bc57d3f0c91db1c0ece7db`
- Battalion Wars, GameCube `G8WE01`, SHA-256 of `main.dol`: `aa98adcb0eb7528eda38bde668a649cf1a652aa608fafe8e847c6a055387ce56`
- Beyblade VForce, GameCube `GBTE70`, SHA-256 of `main.dol`: `a064c55d3f1f043c2fbe4fbcb5661243bcc357cdbfa2134926469790d79794f0`
- BIONICLE, GameCube `GVOE69`, SHA-256 of `main.dol`: `98a1ac10e1f2be00b1ab489ee2afd936fc92aaa9982b7ee2d981e6b264a72a9c`
- BIONICLE Heroes, GameCube `GVHE4F`, SHA-256 of `main.dol`: `cbb7c8fbce3175d8130d3a575302fec9e28d2c5917c0f35ccddf62bb82d828ea`
- Disney-Pixar Cars, GameCube `GKJE78`, SHA-256 of `main.dol`: `dc9180d89051973dc1bf4560e8c8d1b4d6b468d95b957cfbf765333e39021dea`
- Darkened Skye, GameCube `GDQE7L`, SHA-256 of `main.dol`: `c310505f63cd4f145b42da5f1b2505c6cdba2e460809b7b62f3a190bbbbdc15e`
- Finding Nemo, GameCube `GNEE78`, SHA-256 of `main.dol`: `5042824c6036ce6b5c7f9f1d536e20c6e8e53a7af57887bfcf87f1bc0a5d2be9`
- Godzilla: Destroy All Monsters Melee, GameCube `GZDE70`, SHA-256 of `main.dol`: `3ff793ebc2c082bfa27ffd6e0d70903708f747a9a5392a887acd9ba7e6dd886d`
- Harvest Moon: A Wonderful Life, GameCube `GYWEE9`, SHA-256 of `main.dol`: `4f2fea4d578bd4001b4f6646bde55c6fb41956a422cfd72dd556a8c8bcc9b919`
- Hello Kitty Roller Rescue, GameCube `GH6EAF`, SHA-256 of `main.dol`: `ff15a273cecdd8d008f34df46d99282d0861e67143cadf5b5666b7fb63968b5a`
- Power Rangers: Dino Thunder, GameCube `GRUE78`, SHA-256 of `main.dol`: `06f94eea5f8341049ac4d3b3aeb8f74206653458f42c3974b6415ba44d543fe9`
- Samurai Jack, GameCube `GJCE8P`, SHA-256 of `main.dol`: `744bbf81c8e07f54acfb04bf26d01b1ff2a6ad64083712c5e29de94df2155242`
- TMNT (2003), GameCube `GTFEA4`, SHA-256 of `main.dol`: `4ee8c5edd8b542e2f5b58730f90f1eb5d9dd07ada43a7201db1db80d59850207`
- TMNT 2: Battle Nexus, GameCube `GNIEA4`, SHA-256 of `main.dol`: `4c5402560add016ddbf1d0aa73ffd69ca995c5dbac8546a7c8dfc4640722b859`
- TMNT 3: Mutant Nightmare, GameCube `G3QEA4`, SHA-256 of `main.dol`: `9c78cee8e5a13636738e79abf660579620092901ac26392e00fb4e42ae60360f`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.2.0

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `tnrp-gamecube-vault-linux-x86_64.run` | `afd0c4daa5a267f8be3c029fa43b77e567f73f5207b0e7f343b1ddb5e0612fa7` |
| Windows x64 | `tnrp-gamecube-vault-windows-x86_64.exe` | `ba4785f1d178b8f77d750ed9bea8f92578060dfe82b26ef01436569b42a4c703` |
| Android arm64 | `tnrp-gamecube-vault-android-arm64.apk` | `6916975fa8c717cd45c3aa4f29575524ecc77afea10501412c63518f7ccd2afc` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.24` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
