# 🏎️ glOSports-OpenMRac-v1.0.0

![status](https://img.shields.io/badge/status-not_yet_built-orange) ![arch](https://img.shields.io/badge/target-ARMv7-blue) ![os](https://img.shields.io/badge/OS-goodluckOS-green)

> ⚠️ **Work in progress.** This port has not been built or tested on the console yet.

## 📖 About
OpenMRac is a split-screen racing game, a tweaked source release of MultiRacer. This project adapts the ARM64 PortMaster port to the 32-bit ARMv7 GA36-MB running goodluckOS.

| Layer | What it is | By |
|---|---|---|
| Original game | OpenMRac (from MultiRacer) | Franticware / Vojtěch Salajka |
| Original port | PortMaster package (aarch64, x86_64) | Cebion |
| This adaptation | ARMv7 rebuild and goodluckOS packaging | nataninacio460-ui |

## ✨ Features
Prepared, not yet verified:
- ARMv7 build through GitHub Actions
- goodluckOS launcher, menu entry and icon
- Log written to `~/logs/openmrac.log`

## 🔧 Compatibility
| Item | Value |
|---|---|
| Console | GA36-MB |
| SoC / GPU | Allwinner A23 (Cortex-A7), to be confirmed / Mali-400 |
| RAM | 512 MB (game requirement not measured) |
| OS | goodluckOS (built from scratch) |
| ABI | ARMv7 hard-float (`arm-linux-gnueabihf`) |
| Build base | Debian bullseye |
| Needed from the system | glibc, libstdc++, SDL2, OpenGL ES 2.0, ALSA |
| Bundled | OpenAL Soft, sndio, libbsd, libmd, libjpeg-turbo, libpng |

| Level | Status |
|---|---|
| Expected to work (theory) | Yes |
| Confirmed by compilation | No |
| Confirmed on GA36-MB | No |

## 📦 Installation
No public download exists yet. Once a Release is published:
1. Download `OpenMRac-glOS-ARMv7-v1_0_0.zip` from **Releases**.
2. Extract it into `/home/player/ports/openmrac/`.
3. Copy `app.puppy` to `/home/player/.local/share/applications/openmrac.puppy`.
4. Make `run.sh` and `openmrac` executable.
5. Start **OpenMRac** from the **Ports** category.

Game data (`openmrac.dat`) is included. App Installer instructions will be added after its package format is confirmed.

## 🎮 Controls
Gamepad controls for this adaptation are **not confirmed**. The table shows the mapping of the original PortMaster port, which relies on `gptokeyb` and is not included here.

| Console Button | In-game Action (original port) |
|---|---|
| D-pad | Steer |
| A | Accelerate |
| B | Brake |
| Start | Enter |
| Select | Esc |
| Start + Select | Force quit |

## 🙏 Credits
| Name | Author | Use | Link | License |
|---|---|---|---|---|
| OpenMRac | Vojtěch Salajka (Franticware) | Game source code | https://github.com/Franticware/OpenMRac | BSD-2-Clause |
| Big-endian porting work | Szilárd Biró | Part of the upstream code | https://github.com/Franticware/OpenMRac | BSD-2-Clause |
| OpenMRac-data | Franticware | Game data, graphics and sound | https://github.com/Franticware/OpenMRac-data | CC0-1.0 |
| PortMaster port | Cebion | Base package and configuration | https://github.com/Cebion/OpenMRac | Game license |
| PortMaster | PortMaster contributors | Original distribution platform | https://portmaster.games | See project |
| SDL2 | SDL contributors | Video and input (system) | https://libsdl.org | Zlib |
| OpenAL Soft | OpenAL Soft contributors | Audio (bundled) | https://openal-soft.org | LGPL-2.0-or-later |
| sndio | OpenBSD developers | OpenAL dependency (bundled) | https://sndio.org | ISC |
| libbsd | libbsd contributors | sndio dependency (bundled) | https://libbsd.freedesktop.org | BSD and others |
| libmd | libmd contributors | libbsd dependency (bundled) | https://www.hadrons.org/software/libmd/ | BSD and others |
| libjpeg-turbo | libjpeg-turbo Project, IJG | JPEG loading (bundled) | https://libjpeg-turbo.org | IJG, BSD-3-Clause, Zlib |
| libpng | PNG Development Group | PNG loading (bundled) | http://www.libpng.org/pub/png/libpng.html | libpng license |
| GCC and GNU Make | GNU Project | Compilation | https://gcc.gnu.org | GPL |
| Debian | Debian Project | Build environment and library packages | https://www.debian.org | Per package |
| Docker, QEMU | Docker Inc., QEMU team | ARMv7 emulated build | https://www.qemu.org | Apache-2.0, GPL-2.0 |
| GitHub Actions | GitHub | CI | https://github.com/features/actions | Service |
| Python, Pillow | PSF, Pillow contributors | Icon drawing script | https://python-pillow.org | PSF, MIT-CMU |
| DejaVu Sans | DejaVu project | Icon lettering | https://dejavu-fonts.github.io | DejaVu Fonts License |
| Claude | Anthropic | AI assistance: scripts, docs, icon | https://claude.ai | Service |

## 🐞 Known Issues
- Not yet built or tested.
- Gamepad input is unverified.
- `--skip-settings` may be unsupported by the upstream source.
- goodluckOS may be missing a required system library.

## ⚖️ Disclaimer
This is an unofficial technical adaptation. It is not endorsed by Franticware, Cebion or PortMaster. Rights remain with their respective owners. "MultiRacer" is a name claimed by Franticware and is not used as this project's title.

## 📜 License
- Game code: BSD-2-Clause (see `LICENSE`).
- Game data: CC0-1.0.
- Bundled libraries: their own licenses, copied to `lib/licenses/` by the build. OpenAL Soft is LGPL: its source is available from Debian (https://packages.debian.org/source/bullseye/openal-soft).
- License for the new packaging scripts: to be decided by the maintainer.

## 💬 Support
Open an **Issue** with your goodluckOS version, console model, steps to reproduce and `~/logs/openmrac.log`. Pull requests are welcome.
