This project is still in preparation.<br>
Please wait a little longer until it is released.<br>

-----

[![Release](https://img.shields.io/github/v/release/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release?logo=github)](https://github.com/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release/releases/latest)
![Release date](https://img.shields.io/github/release-date/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release)
[![Downloads](https://img.shields.io/github/downloads/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release/total?logo=github&label=downloads)](https://github.com/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release/releases)
[![Issues](https://img.shields.io/github/issues/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release?logo=github)](https://github.com/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release/issues)
![Last commit](https://img.shields.io/github/last-commit/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release)
[![Stars](https://img.shields.io/github/stars/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release?style=flat&logo=github)](https://github.com/ProjectHiNAtyu/IW8Plus_FastFile_Editor_Release/stargazers)

-----

# This repository was created for academic research and educational purposes.
# I do not distribute any software such as Injector that can be used directly in the game.
# If you wish to use these works, you must create your own software and use it at your own risk.

Please contact me via DM on Discord or Twitter to ask for the password.

-----

[ Contact ]
 
- HiNAtyu
- YouTube : https://www.youtube.com/@HiNAtyuRoom
- Twitter : @hinatyu ( https://x.com/hinatyu )
- Discord : hinatapoko ( https://discordapp.com/users/239453096026046464 )

-----

# IW8Plus_FastFile_Editor_Release
Offline viewer, editor and map converter for Call of Duty PC fastfiles.<br>
It opens a retail or custom `.ff` (with its `.fp` / `.fd` patch),<br>
shows every asset with its fields and a preview, saves reduced fastfiles, and converts whole maps between games.<br>

1. **Dumpzone** reads the opened map and writes a map folder for the target game.
2. **Buildzone** turns that folder into a fastfile with its companion fastfiles and streaming packages.

Everything runs offline; no game has to be started.<br>
The interface is available in English, Japanese, Chinese, Russian, German and French.<br>

-----

## Map conversion

| Source | Target | State |
|---|---|---|
| Call of Duty 4 (`iw3`) | IW8 `iw8_120_dev`, `iw8_163` | Main route: terrain, materials, models, lights, collision, navigation, dynamic props, sounds, map scripts |
| | IW8 `iw8_138`, `iw8_157` | Same code path, built and offered, hardly tested |
| World at War (`t4`), multiplayer and Zombies | the same IW8 builds | As above, with Zombies map scripts, weapons and perks |
| Black Ops III (`t7`) | IW8 `iw8_120_dev` | Experimental: some asset and material types are incomplete |
| IW8 `iw8_120_dev` | `jup_s6h` (Modern Warfare III, Season 6) | Multiplayer maps |
| IW8 `iw8_120_dev` | `sat_s6l` (Black Ops 7, Season 6) | Multiplayer maps; Zombies maps in development |
| Black Ops 6 (`t10`, Season 6) | `sat_s6l` | Multiplayer maps; Zombies maps in development |

Maps from `iw3`, `t4` and `t7` reach `jup_s6h` and `sat_s6l` through an `iw8_120_dev` build:<br>
convert to IW8, build it, open the result and convert again.<br>
A successful build still has to be checked in the game:<br>
what converts depends on the map and on the reference files of the target game.<br>

-----

## Supported fastfiles

| Id | Game | Open and inspect | Save As |
|---|---|---|---|
| `iw8_120_dev`, `iw8_138`, `iw8_157` | IW8 PC 1.20 (dev), 1.38, 1.57 | yes | yes |
| `iw8_163` | IW8 PC 1.63 and 1.69 | yes | yes |
| `jups6h` | Modern Warfare III, Season 6 | yes | - |
| `sat` / `t10` / `rex` | Black Ops 7 / Black Ops 6 / REX beta | yes (`rex`: asset list) | - |
| `t9` | Black Ops Cold War (with `.fd` patch) | yes | - |
| `t7` | Black Ops III | yes | - |
| `iw3`, `t4` | Call of Duty 4, World at War | yes | - |

-----

## Other features:

- Previews of models, materials, images, animations, effects, sounds, maps and navigation meshes. Full support is for `iw8_120_dev` and `iw8_163`; `sat` has a smaller set.
- Save As: keep or remove assets with their dependencies, import assets of other fastfiles, rename the zone.
- `iw8_157` fastfiles can be converted to `iw8_138` and `iw8_163` directly (`ffe_cli convert`).
- Export of scripts (GSC / CSC / LUA), technique sets, shaders and material constants, and of models for IW8+ Radiant.

-----

## Requirements

- Windows 10 or 11, 64 bit, and a GPU with Direct3D 11.
- The Oodle DLL of a game you own (`oo2core_7_win64.dll` or `oo2core_8_win64.dll`). It is not redistributed: select it in Tools > Settings or pass `--oodle` to the CLI. Some usual paths are tried automatically.
- For a conversion: the source map with its companion files and the game files of the target. `Help > How to use`
  in the program lists them for every route.

-----

## Credits and rights

the full list is in Help > Credit.<br>
This is a fan-made project for research.<br>
It is not affiliated with or endorsed by Activision or its studios;<br>
all game content belongs to its owners.<br>
