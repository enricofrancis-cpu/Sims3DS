# Sims3DS Emulator Edition v0.1

Experimental branch for Manic on iOS without JIT. Based on 1bb47534a1f27667d5517b2c06c783988bd5ee67. Original code remains MPL-2.0. No game data is included or changed.

- NineSlice and bottom-map sampling precompute horizontal coordinates, preserving the original sampling.
- D-pad selection uses a defined 64-bit score instead of an invalid 32-bit shift.
- Optional empty files in sdmc:/3ds/sims/: `mute-engine` (skip sound initialization), `static-map` (skip animated neighbourhood overlays), and `debug` (enable log.txt including frame, front-end, audio and present markers). Restart after changing a flag.
- Keep the optimised Walls folder and back up saves. Start with both diagnostic flags and debug; try a small household, then re-enable each feature independently.
- First build uses upstream 124 MB CIA mode and flat banner; the application heap remains capped at 96 MB. This is experimental, not hardware-tested.
