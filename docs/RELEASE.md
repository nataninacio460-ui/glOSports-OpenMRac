
# Release draft (do not publish before a successful test)

- **Tag:** `v1.0.0`
- **Title:** `OpenMRac v1.0.0 - ARMv7 / goodluckOS`
- **Mark as:** pre-release until confirmed on the console

## Assets
| File | Purpose | Contents |
|---|---|---|
| `OpenMRac-glOS-ARMv7-v1_0_0.zip` | Installable package, produced by the workflow | see below |

```
app.puppy  run.sh  openmrac  openmrac.dat  icon.png  goodluck-version
README.md  SOURCE_COMMIT  LICENSE.openmrac.txt  LICENSE.libjpeg.txt
conf/Franticware/openmrac/settings-sdl2.dat
lib/*.so*  lib/licenses/
```

## Description
OpenMRac, the split-screen racing game by Franticware, rebuilt for the ARMv7 GA36-MB running goodluckOS. Adapted from Cebion's PortMaster port (aarch64/x86_64).

**Changes from the ARM64 port:** ARMv7 rebuild, new launcher without PortMaster or gptokeyb, goodluckOS menu entry, new icon, bundled ARMv7 libraries.

**Requirements:** SDL2, OpenGL ES 2.0, ALSA, glibc and libstdc++ on the system. Game data is included.

**Installation, controls, compatibility and full credits:** see the README.

**Status:** not yet confirmed on hardware. Gamepad controls are unverified.

## Release notes
See `CHANGELOG.md`.
