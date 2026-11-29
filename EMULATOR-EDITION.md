# Sims3DS Emulator Edition v0.3

Experimental branch for Manic on iOS without JIT. Based on 1bb47534a1f27667d5517b2c06c783988bd5ee67. Original code remains MPL-2.0. No game data is included or changed.

- NineSlice and bottom-map sampling precompute horizontal coordinates, preserving the original sampling.
- D-pad selection uses a defined 64-bit score instead of an invalid 32-bit shift.
- Optional empty files in sdmc:/3ds/sims/: `mute-engine` (skip sound initialization), `static-map` (skip animated neighbourhood overlays), and `debug` (enable log.txt including frame, front-end, audio and present markers). Restart after changing a flag.
- Keep the optimised Walls folder and back up saves. Start with both diagnostic flags and debug; try a small household, then re-enable each feature independently.
- v0.2 uses the upstream 96 MB legacy CIA mode instead of 64/124, with a separate title ID to avoid stale installed metadata. It also logs the APT model-query result, releases neighbourhood art before lot loading, and stops repeated frames after an uncaught allocation failure. All game content remains intact. Keep the old build and back up saves; both editions use the same external data directory. This is an experimental emulator build.

- v0.3 preserves the 96 MB CIA mode and title ID. Targeted IFF reads now walk chunk headers when a resource map is unavailable, rather than loading entire object files for the catalogue. Catalogue details request only CTSS/BMP_ and the 3DS thumbnail cache is bounded to 24 entries and cleared when leaving Buy Mode. Scan progress is logged separately. Experimental; no game data or saves included.
