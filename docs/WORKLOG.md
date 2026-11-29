# PhotocullGeRE Engineering Worklog

Summary of engineering milestones, verification results, and current status for the Apple Silicon `Photo-cull-GeRE` (`PhotocullGeRE`) architecture.

---

## Current Status (`2026-11-29` · Release Pre-A G2)

| Area | Status | Verified Metrics / Evidence |
| --- | --- | --- |
| **Main App (`PhotocullGeRE.app`)** | Built & Verified | `--selftest 21/21`, `tests/run.py 18/18`, `check_i18n.py` 5 languages × 1,114 keys |
| **Plugin Protocol v1 `.app` Discovery** | Implemented & Verified | Generic scan of sibling folder + `/Applications`, `test_plugins.py 4/4`, clean-`HOME` live handoff passed |
| **Companion Film Lab (`PhotoCullFilm.app`, GPLv3)** | Built & Verified | 4-stage zero-chroma-noise pipeline (`-68.2%` chroma noise on 50 MP `.ARW`), `--selftest 9/9`, Loupe Viewer `/api/view/sync` fixed |
| **Real-Hardware Culling Benchmark** | Verified (`photo-cull-bench`) | Sony α1 II 196×50 MP `.ARW`: `21.61 photos/s` (`2.68×`); Leica M11 272×60 MP: `8.34 s` (`2.67×`, `979 MB` peak RSS) |
| **Darkroom & Metal Export** | Verified | `~1.2 ms` WebGL2 `RGBA16F` frame time; `0.10 ms` LRU switch; MLX Metal `max Δ = 0.00027`, `PSNR 53.8–57.2 dB` |
| **Release G2 Packages** | Ready for Distribution | Option A Full Bundle (dual-app zero-setup) & Option B Lite Bundle (optional GPLv3 source) |

---

## Milestone Timeline

1. **2026-11-24 — Heterogeneous Runtime & Core Rewrite**:
   - Introduced `photo_cull/hw/` (`probe.py`, `qos.py`, `memory_broker.py`, `imageio_mac.py`), native `studio-review.js`, WebGL2 `RGBA16F` `gl-canvas.js`, MLX Metal striped exporter, and `DCIM` zero-write card protection.
2. **2026-11-25 — `PhotocullGeRE` Branding & First App Bundle**:
   - Established isolated `~/.photo-cull-gere/` namespace, 2K superellipse icon, offline SVG icon set, and PyInstaller MLX Metal bundling.
3. **2026-11-26 — 2× Culling Acceleration & LRU Instant Switch**:
   - Downsampled analysis decode to `2400px`, tuned YuNet backfill to `960px`, added `_open_lru` / `_tex_cache`, fixed cold-start `open_batch`, and raised pixel cap to 500 MP.
4. **2026-11-27 — Single-Pass Laplacian, E-Core XMP & 5,408-Frame Calibration**:
   - Vectorized `focus_blur` (`2.56×`), parallelized XMP writes on E-cores, cached Metal 3D LUT tensors, added 0-byte placeholder guard, calibrated `_effective_blur()` on 5,408 real photos, and verified M1 8 GB `S0` limits.
5. **2026-11-28 — Single-Port Gateway, DIT Video Archive, Gamut Warning & Full Benchmark**:
   - Consolidated into a single-port local gateway, added companion `VIDEO/` APFS archiving, `sRGB Gamut Warning (G)`, `BoundedSemaphore(4)` ANE gate, direct `sysctlbyname` `vm_pressure`, `libjpeg-turbo` DCT fast path, and GPU-side `uint16` quantization.
6. **2026-11-29 — Release G2 Dual-App Distribution & Zero-Chroma-Noise Film Lab**:
   - Implemented Protocol v1 `.app` bundle auto-discovery, built standalone `PhotoCullFilm.app` (`libintl.8.dylib` `@loader_path` fix + Loupe Viewer `/api/view/sync` fix), and prepared English Option A & Option B GitHub Releases.
