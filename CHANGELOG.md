# Changelog

Single source of truth for version: `VERSION` in `photo_cull/version.py`. Dates are in Asia/Shanghai (`UTC+8`).

---

## 2026-11-29 · Release Pre-A G2: Protocol v1 Zero-Config Dual-App Auto-Discovery & Film Lab 4-Stage Zero-Chroma-Noise Release

- **Generic Protocol v1 `.app` Bundle Auto-Discovery (`photo_cull/server/plugins.py`, `tests/test_plugins.py`)**:
  - Added `_bundle_manifests()` to automatically scan sibling directories of `PhotocullGeRE.app` and `/Applications/*.app/Contents/Resources/plugin-manifest.json` for independent external plugins adhering to open Protocol v1.
  - Strict GPLv3 Mere Aggregation compliance: zero hardcoded plugin names, zero code imports, verified executable check, and `~` expansion on `runtime` paths.
  - Added `PHOTO_CULL_NO_BUNDLE_PLUGINS=1` test isolation guard in `tests/_util.py` so unit tests remain deterministic even when external plugins are installed in `/Applications`.
  - Verified clean-`HOME` end-to-end dual-app handoff (`PhotocullGeRE.app` + `PhotoCullFilm.app` in `/Applications` → automatic tab discovery, live health check, and single-photo launch with zero prior configuration).
- **Companion Film Lab (`photo-cull-film 1.0-beta-GeRE`, GPLv3, independent repo & app bundle)**:
  - Implemented 4-stage zero-chroma-noise photochemical pipeline: pre-film Metal GPU luma-guided edge-preserving RAW chroma NR (`0.278 s` on 50 MP `.ARW`), pure silver-halide CMY negative density residual grain (`0%` default grain chroma noise, optional `15–30%` 8 μm dye-cloud scatter), and chroma-preserving luminance scanner sharpening (**`-68.2%` chroma noise reduction** on 50 MP Sony α1 II `.ARW`).
  - Fixed `PhotoCullFilm.app` PyInstaller `libintl.8.dylib` `@rpath` symbol collision between `lensfunpy` and `exiv2` via `@loader_path` binding (`--selftest 9/9` passed).
  - Fixed Loupe Viewer (`view.html`) showing empty state inside `PhotocullGeRE.app` (`WKWebView` cross-origin `iframe` `localStorage` partitioning) by adding server-side `GET/POST /api/view/sync` state bus + 5-language explanatory guidance + dark/light theme synchronization.
- **Dual-Package Distribution (Option A Full Bundle + Option B Lite Bundle)**:
  - Packaged both **Option A** (`PhotocullGeRE.app` + `PhotoCullFilm.app`, zero CLI setup) and **Option B** (`PhotocullGeRE.app` + optional GPLv3 `photo-cull-film` source folder) with full GPLv3 Mere Aggregation disclosures.

---

## 2026-11-28 (Part 3) · Full-Pipeline Benchmark Suite (`RE` vs `GeRE`) & Three Lossless Bottleneck Fixes

- **Real-Hardware Comparative Benchmark (`photo-cull-bench`)**:
  - **Full-card real-world culling `2.17×–2.68×` faster**:
    - Sony α1 II 196 × 50.2 MP `.ARW`: **`24.29 s → 9.07 s` (`2.68×`, `21.61 photos/s`)**;
    - Leica M11 136 pairs (272 files) 60.1 MP `.DNG+.JPG`: **`22.30 s → 8.34 s` (`2.67×`)**;
    - Panasonic S9 202 mixed pairs: **`18.80 s → 8.15 s` (`2.31×`)**;
    - Per-worker RSS overhead reduced **`28.8%–39.5%`**; locked M1 8 GB `S0` baseline (`workers=3, 1.28 GB`) remains **`2.26×` faster** (`31.62 s → 13.98 s`).
  - **Darkroom & Metal Export**:
    - 50 MP `.ARW` round-trip photo switch: **`668.16 ms → 0.10 ms` (`6,682×`)**;
    - Interactive slider latency: **`35.2 ms → ~1.2 ms` (`~29×`)**;
    - 16 × 60 MP cold thumbnails: **`76.3 ms → 33.5 ms` (`2.28×`)**;
    - Full 60.1 MP `.DNG` color + 3D LUT render kernel: **`1,300.0 ms → 718.5 ms` (`1.81×`, `PSNR 53.8–57.2 dB`)**.
- **Three Benchmark-Driven Optimizations**:
  - `hw/memory_broker.py`: Replaced subprocess polling with direct `ctypes` `libc.sysctlbyname("kern.memorystatus_vm_pressure_level")`; differentiated `WARN (2)` (retain 80% budget & multi-core workers) from `CRITICAL (4)` (single-slot clamp + GC).
  - `imaging/preview.py` & `edit/library.py`: Routed `.heic/.heif` to Quartz hardware decode while restoring `libjpeg-turbo` 1/8 DCT + OpenCV SIMD `INTER_AREA` for `.jpg/.jpeg` (60 MP JPG thumbnail `119.6 ms → 2.01 ms`).
  - `edit/accel_metal.py` & `edit/export.py`: Added direct `uint16` GPU upload, GPU-side `uint8/uint16` quantization (cutting readback bandwidth `2–4×`), cached sRGB ICC profile, and single-pass full-frame GPU dispatch for `≤20 MP` non-clarity exports.

---

## 2026-11-28 (Part 2) · Single-Port Unified Gateway & Legacy Redundancy Cleanup

- Consolidated legacy dual-port `cull`/`edit` servers into a single-port unified local gateway serving `/shell`, `/cull`, `/edit`, `/api/events`, and `/api/edit/texture` from one origin (while retaining `--app cull|edit` standalone debug mode).
- Integrated AI Review directly into `web/cull/studio-review.js` (with 5-dimension score bars, AI IDs, and actionable critiques), retiring nested review iframes, `web/help.html`, and `lut-aliases.json`.
- Preserved all classic micro-interactions (`Let's start`, spring-animated `flow.js` cards, segmented slider, shimmer progress, FLIP zoom) and aligned backend runtime to `Python 3.13 + MLX Metal + PyObjC`.

---

## 2026-11-28 (Part 1) · DIT Hybrid Video Archiving, WebGL2 `sRGB Gamut Warning (G)`, and ANE Concurrency Gate

- **Hybrid Card Video Detection & APFS Archiving (`imaging/{formats,files}.py`, `cull/{pipeline,report,organize}.py`)**:
  - Detects companion video clips (`.mov/.mp4/.m4v/.avi/.mkv/.mts/.m2ts/.braw/.r3d`), displays a video badge with clip count and total GB in Studio Review, and archives clips to `<output>/<folder>/VIDEO/` via zero-space APFS `clonefile`.
- **WebGL2 `sRGB Gamut Warning (G)` (`web/edit/gl-canvas.js`)**:
  - Highlights out-of-sRGB-gamut pixels (`min < -0.002` or `max > 1.002` after linear ProPhoto→sRGB transform) in magenta diagonal hatching; bound to the `G` shortcut across all 5 languages.
- **60 MP RAW ANE Concurrency Gate (`cull/detect/apple_vision.py`)**:
  - Added `BoundedSemaphore(4)` and lazy `CIImage` creation, capping 272 × 60.1 MP Leica files at **`979 MB`** peak RSS.

---

## 2026-11-27 · Deep Pipeline Acceleration, M1 8 GB `S0` Stress Test & 5,408-Frame Eye-Sharpness Calibration

- Vectorized `focus_blur()` and `subject_sharpness()` into a single full-frame `cv2.Laplacian` slice (`28.7 ms → 11.19 ms`, **`2.56×`** speedup, zero mathematical drift).
- Parallelized batch XMP sidecar writes (`>16` photos) onto 4 E-core I/O workers (`120` XMPs in `11.6 ms`).
- Cached color matrices and active 3D LUT tensors in `edit/accel_metal.py` (`15.6 ms` Metal vs `29.7 ms` CPU, `max Δ = 0.000364`).
- Added 0-byte cloud placeholder pre-filtering in `imaging/{exif,preview}.py` and background neighbor prefetch (`2400px`) in Studio Review.
- Calibrated `_effective_blur()` (`0.55×frame + 0.45×eye`) across **5,408 real-world frames** (`blur_eye` `p90 = 0.56`) so portrait and pet bursts select the sharpest-eye representative.
- Stress-tested forced `S0` (8 GB M1) limits on 50 MP Sony `.ARW` + 199 MP pixel-shift + Ricoh `.DNG` sets with zero errors.

---

## 2026-11-26 · 2× Culling Speedup, Edit LRU Instant Switching, Protocol v1.1 Batch Reel & 500 MP Tolerance

- Downsampled analysis decodes directly to `FOCUS_SIDE = 2400px` and ran hybrid YuNet backfill at `960px`, speeding up 300-frame cat shoots `2.03×` (`42.96 s → 21.21 s`) and 601 × 50 MP `.ARW` cards by `43%` while dropping peak RSS by `719 MB`.
- Added hardware-adaptive `_open_lru` and `_tex_cache` in `edit/session.py`, cutting 52 MB `.ARW` round-trip switching from `328 ms` to `0.2 ms`.
- Fixed cold-start `open_batch` race condition when sending curated batches to `photo-cull-film` and added real-time theme broadcast.
- Raised Pillow pixel cap to **500 MP** and enabled `LOAD_TRUNCATED_IMAGES = True` for 199 MP pixel-shift and slightly truncated camera JPEGs.

---

## 2026-11-25 · Product Branding (`PhotocullGeRE`), 2K Superellipse Icon & First Standalone App Build

- Formally named **`PhotocullGeRE`** (`PhotocullGeRE.app`, Bundle ID `io.github.photocull-gere`, isolated namespace `~/.photo-cull-gere/`).
- Generated supersampled `2048×2048` superellipse (`n=4.6`) app icon and offline linear SVG icon library (`web/common/icons.js`).
- Built standalone `PhotocullGeRE.app` bundling Python 3.13, MLX Metal (`libmlx.dylib`, `mlx.metallib`), Apple Vision, and all models; added MLX Metal color consistency check (`max Δ = 0.00027`) to `desktop.py --selftest`.

---

## 2026-11-24 · `Photo-cull-GeRE` Heterogeneous Runtime, Native Studio Review, WebGL2 Darkroom & Card Safety

- Built `photo_cull/hw/` (`probe.py`, `qos.py`, `memory_broker.py`, `imageio_mac.py`), native `web/cull/studio-review.js`, and WebGL2 `RGBA16F` `web/edit/gl-canvas.js`.
- Enforced 100% zero-write protection for camera cards (`DCIM`), redirecting reports and edit records to `~/.photo-cull-gere/card-reports/`.
- Fixed move-mode organize marker files to prevent recursive re-culling of organized outputs.
- Added Flow Card final-step shortcuts directly to Film Lab and Darkroom Edit.

---

## Pre-A Foundation (2026-11-10 – 2026-11-22)

- Introduced staged versioning (`Pre-A`), `Let's start` launch flow, AI unified batch IDs (`AI<YYMMDD-HHMM>-<NNN>`), AI critique markdown/CSV exports, and 3–5 frame long-burst shortlisting.
- Added 5-language localization (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`) with locale-matched output folders and run reports.
- Migrated local face/eye detection from Haar cascades to OpenCV YuNet + Apple Vision hybrid detection with eye-sharpness threshold `eye_warn = 0.56`.
- Separated Film Lab into an independent GPLv3 plugin (`photo-cull-film`) communicating over open Protocol v1.
- Added dual-mode activation support (`signed` Ed25519 licenses and `passcode` PBKDF2-SHA256 hashes) and read-only `Check-Environment.command` diagnostics.
