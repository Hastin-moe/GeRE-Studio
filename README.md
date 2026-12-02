# PhotocullGeRE

**`PhotocullGeRE`** (`Photo-cull-GeRE`) is an Apple Silicon-native photography culling, DIT ingest, and real-time color grading studio built for **macOS 13+ (`arm64`, M1–M4)**. Powered by a unified single-port local gateway, it integrates **Local + Vision LLM Culling**, **Native Burst & Eye-Focus Review**, **WebGL2 60fps `RGBA16F` Darkroom Editing**, and **Protocol v1.1 Spectral Film Lab integration** into one zero-chroma neutral-gray workspace (`⌘1 / ⌘2 / ⌘3`).

- **Architecture Whitepaper**: [ARCHITECTURE.md](ARCHITECTURE.md)
- **Film Lab Plugin Module (`1.0-beta-GeRE`)**: [docs/FILM_LAB_MODULE.md](docs/FILM_LAB_MODULE.md) · [`Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film) (macOS Metal + Windows CUDA [`win-cuda-port`](https://github.com/Hastin-moe/Photo-cull-GeRE-film/tree/win-cuda-port))
- **Windows 11 + NVIDIA CUDA Edition**: **[`Photo-cull-GeRE-for-win-release`](https://github.com/Hastin-moe/Photo-cull-GeRE-for-win-release)** (Architecture, RTX Benchmarks & Porting Docs)
- **Changelog & Benchmarks**: [CHANGELOG.md](CHANGELOG.md)
- **Pre-A Release Overview**: [docs/RELEASE-Pre-A.md](docs/RELEASE-Pre-A.md)
- **Engineering Worklog**: [docs/WORKLOG.md](docs/WORKLOG.md)
- **Beta Testing Materials**: [beta-testing/README.md](beta-testing/README.md)
- **Repository Guide**: [REPO_GUIDE.md](REPO_GUIDE.md)

---

## Tribute & Lineage: Built on the Shoulders of `Photo-cull-RE`

**`PhotocullGeRE` (`Photo-cull-GeRE`) is a parallel Apple Silicon architectural evolution of [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE).**

We gratefully acknowledge and pay tribute to the foundational design, photography domain engineering, and product craft established by the original **`Photo-cull` / `Photo-cull-RE`** project:
- **Core Culling Methodology & Contracts**: The 10-point local + Vision LLM scoring rubric, hybrid Apple Vision + OpenCV YuNet face/eye detection pipeline, real-world calibrated eye-sharpness threshold (`eye_warn = 0.56`), long-burst shortlisting, AI unified batch numbering (`AI<YYMMDD-HHMM>-<NNN>`), and Lightroom-compatible XMP star sidecar workflow.
- **Signature Interaction & Localization Craft**: The welcoming `Let's start` folder gate, spring-animated frosted **Flow Cards** paired with the Pro Sidebar, 5-language localization (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`) with locale-matched output folders, and read-only `Check-Environment` diagnostics.
- **Color Science & Open Plugin Ecosystem**: The linear ProPhoto RGB color pipeline, 39 built-in Fujifilm GFX & Leica Look sRGB 3D LUTs, and the clean **Protocol v1** process-isolation boundary separating the proprietary main app from the independent GPLv3 Film Lab (itself powered by **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** by **Andrea Volpato**, and building directly upon the original `photo-cull-film 1.0-beta` Apple Silicon MLX port and Loupe Viewer).

`PhotocullGeRE` intentionally preserves these proven UX patterns, scoring contracts, and file safety guarantees while re-architecting the underlying execution engine specifically for **Apple Silicon unified-memory hardware**.

---

## What Changed Under the Hood: `Photo-cull-RE` vs. `PhotocullGeRE`

| Subsystem | Original `Photo-cull-RE` Baseline | `PhotocullGeRE` Implementation Improvements | Verified Impact (`photo-cull-bench`) |
| --- | --- | --- | --- |
| **Runtime & Hardware Scheduling** | Python 3.9 CPU-centric stack with fixed worker pools and subprocess memory polling | Native **CPython 3.13 + MLX Metal + PyObjC 13** with `photo_cull/hw/`: 4-tier adaptive profiling (**`S0` 8 GB M1 → `S3` 48 GB+ Max/Ultra**), `pthread` P-core (`USER_INITIATED`) vs. E-core (`UTILITY`) QoS routing, zero-subprocess `ctypes` `sysctlbyname` `vm_pressure` (`WARN` vs. `CRITICAL`), and `BoundedSemaphore(4)` ANE concurrency gating | Full-card culling **`2.17×–2.68×`** faster; per-worker RSS **`-28.8%` to `-39.5%`**; locked M1 8 GB `S0` baseline **`2.26×`** faster (`31.62 s → 13.98 s`) |
| **Image Decoding & Focus Analysis** | Full-resolution PIL/LANCZOS decode, 64× per-tile `cv2.Laplacian` calls, `1600px` YuNet inference, serial XMP writes | Hardware-sized `FOCUS_SIDE = 2400px` decode (`libjpeg-turbo` 1/8 DCT for JPEG, Quartz `ImageIO` for HEIC/HEIF), OpenCV NEON SIMD `INTER_AREA`, **single-pass full-frame vectorized `cv2.Laplacian`** (`2.56×` faster, bit-exact math), `960px` YuNet hybrid backfill, **5,408-frame calibrated `_effective_blur()`** eye-weighted burst selection, 4-worker E-core parallel XMP writing, 500 MP cap & 0-byte cloud placeholder filtering | Sony α1 II 196×50.2 MP `.ARW`: **`24.29 s → 9.07 s` (`21.61 photos/s`)**; Leica M11 272×60.1 MP: **`22.30 s → 8.34 s`** (`979 MB` peak RSS); 60 MP JPG thumbnail `119.6 ms → 2.01 ms` |
| **Gateway & Review Workspace** | Dual-port `cull` / `edit` local servers and nested review `iframe`s; warm-tinted `#f4f3ef` UI | **Single-port unified local gateway** serving `/shell`, `/cull`, `/edit`, SSE `/api/events`, and binary `/api/edit/texture` from one origin; **zero-chroma CIE $L^*$ neutral darkroom UI**; **Native DOM Studio Review** (`120`-frame progressive mount, `Space` 100% zoom onto detected `focus_xy` eyes, `C` synchronized 2–4 frame burst zoom/pan, neighbor prefetch, DIT companion `VIDEO/` APFS `clonefile` archiving, 100% zero-write `DCIM` protection) | Zero iframe nesting overhead; instant keyboard review & eye-focus verification; prevents accidental camera-card writes or missed video clips |
| **Darkroom Editing & Export** | Server-side CPU preview re-render on slider drag, cold disk reload on photo switch, CPU striped full-res export | **WebGL2 `RGBA16F` linear ProPhoto GPU shader** (`gl-canvas.js`) with 18% neutral calibration gray (`B`), clipping zebras (`J`), real-time **`sRGB Gamut Warning (G)`**, offscreen FBO live LUT thumbnails, `_open_lru` + `_tex_cache`, and **MLX Metal striped export** with cached 3D LUT tensors, direct `uint16` GPU upload, and GPU-side quantization | Slider latency **`35.2 ms → ~1.2 ms` (`~29×`)**; 50 MP `.ARW` round-trip switch **`668.16 ms → 0.10 ms` (`6,682×`)**; 60.1 MP `.DNG` render kernel **`1,300 ms → 718.5 ms` (`1.81×`, `max Δ = 0.00027`, `PSNR 53.8–57.2 dB`)** |
| **Film Lab & Dual-App Delivery (GPLv3)** | Manual CLI `.venv` registration; naive independent 3-channel RGB grain & RGB sharpening causing color speckle on high-ISO RAWs | **Protocol v1 `.app` bundle auto-discovery** (`PhotocullGeRE.app` + standalone `PhotoCullFilm.app` under GPLv3 Mere Aggregation, zero CLI setup); **4-stage zero-chroma-noise photochemical pipeline** (fused Metal GPU luma-guided RAW chroma NR + pure silver-halide CMY negative density residual grain + chroma-preserving luminance sharpening); 1440P `< 10 ms` preview + `Lock Meter` + `lensfun` GPU grid cache + server-side `/api/view/sync` fixing `WKWebView` Loupe Viewer | 50 MP `.ARW` film chroma noise **`-68.2%`** (`0.278 s` Metal RAW NR); Panasonic `.RW2` inspect **`316×`** faster (`1,337 ms → 4.23 ms`); `1440P` lens correction **`4.9×`** faster; zero-config dual-app handoff |

---

## Key Capabilities

1. **Apple Silicon Heterogeneous Engine (`S0` 8 GB M1 Baseline to `S3` Max/Ultra)**:
   - Auto-profiles P/E CPU cores, Metal GPU cores, Apple Neural Engine (ANE), and unified memory (`~/.photo-cull-gere/hw-profile.json`) with dynamic `vm_pressure` gating.
   - Supports up to **500 MP** pixel-shift images and gracefully skips 0-byte cloud placeholder files.
2. **Spring-Animated Flow Cards & Native Studio Review**:
   - Seamless state sharing between guided **Flow Cards** and the **Pro Sidebar**; supports both Social Quick Picks (8/16/32 frames) and 10-point Full Culling (Claude, ChatGPT, Gemini, Grok, DeepSeek, or local Ollama).
   - Native DOM review workspace with collapsible burst stacks (`G`/`S`), **one-key `Space` 100% zoom directly to detected eye coordinates (`focus_xy`)**, **synchronized 2–4 frame burst zoom/pan comparison (`C`)**, and one-click batch send to [Photo-cull-GeRE-film](https://github.com/Hastin-moe/Photo-cull-GeRE-film) (`⌘F`, open-source GPLv3 process-isolated plugin).
3. **WebGL2 60fps Floating-Point Darkroom & MLX Metal Export**:
   - `~1.2 ms · GPU` real-time `RGBA16F` linear ProPhoto shader pipeline with 18% neutral gray surround (`B`), highlight/shadow clipping zebras (`J`), **real-time `sRGB Gamut Warning (G)`**, live current-photo thumbnails for 39 built-in `.cube` 3D LUTs, and LRU instant photo switching (`0.10 ms` cache hit).
4. **Zero-Write Camera Card (`DCIM`) Safety & Hybrid Video Archiving**:
   - Original pixels are never modified; `DCIM` memory cards are **100% write-protected** (reports and edit records redirect to `~/.photo-cull-gere/card-reports/`).
   - Automatically detects companion video clips (`.MOV / .MP4 / .BRAW / .R3D`) and archives them into `VIDEO/` via zero-space APFS `clonefile` during organization.
5. **5 UI Languages**: `en`, `zh-CN`, `zh-TW`, `ja`, `ko` (1,114 verified strings each).

---

## Companion Plugin Module: `Photo-cull-GeRE-film` (Spectral Film Lab · Public GPLv3)

Designed as a **process-isolated plugin module** (`⌘1 Cull → ⌘2 Film Lab → ⌘3 Edit`), **[`Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film)** (`PhotoCullFilm.app`, version **`1.0-beta-GeRE`**) brings physically based spectral film development powered by **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** (Andrea Volpato) directly into `PhotocullGeRE` while keeping strict GPLv3 / proprietary isolation. The complete GPLv3 source code is publicly available at **[github.com/Hastin-moe/Photo-cull-GeRE-film](https://github.com/Hastin-moe/Photo-cull-GeRE-film)** (and also bundled in Release Option B's `photo-cull-film-plugin-GPLv3/`). See **[docs/FILM_LAB_MODULE.md](docs/FILM_LAB_MODULE.md)** for full technical details.

- **Zero-Config Dual-App Discovery**: Place `PhotocullGeRE.app` and `PhotoCullFilm.app` together in `/Applications` — `PhotocullGeRE` discovers the standalone plugin automatically via Protocol v1 (`plugin-manifest.json`), with zero CLI setup and zero code coupling.
- **4-Stage Zero-Chroma-Noise Photochemical Engine**:
  - **Pre-Film Metal GPU Luma-Guided RAW Chroma NR** (`0.278 s` on 50 MP `.ARW`, bit-exact luminance, `< 0.001` red/green edge bleed, compatible with `CIRAWFilter` + `lensfun`);
  - **Pure Silver-Halide Negative Density Residual Grain** (`0%` grain chroma noise by default, optional `15–30%` physical 8 μm dye-cloud scatter, unified across Metal GPU & CPU float64 `darkroom`);
  - **Chroma-Preserving Luminance Scanner Sharpening** (**`-68.2%`** chroma noise reduction on 50 MP Sony α1 II `.ARW`; `29/29` stub + `53/53` `--real` tests passed).
- **Darkroom Productivity & `WKWebView` Reliability**: 20 film stocks + 8 print papers, 34 presets, `< 10 ms` 1440P embedded preview + sticky **"Develop (1440P)"**, Contact Sheet (`C`, `~0.36 s`), A/B Split (`\`), **Lock Meter** (eliminates burst exposure breathing), `4.9×` faster GPU `lensfun` grid cache, `316×` faster `.RW2` inspect (`4.23 ms`), 10-bit HEIF / Adaptive HDR HEIF export, `DCIM` zero-write protection, and server-side **`/api/view/sync`** ensuring full-resolution Loupe Viewer synchronization inside `PhotocullGeRE.app`.

---

## Pre-A G2 Download & Quick Install (macOS Apple Silicon)

Download from **GitHub Releases (`Pre-A-GeRE-G2`)** — choose one of two packages:

| Package | Contents | Best For |
| --- | --- | --- |
| **Option A · Full Bundle (Recommended)** (`PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip`) | `PhotocullGeRE.app` + standalone `PhotoCullFilm.app` (GPLv3, bundled Python 3.13, `spektrafilm`, MLX Metal, `lensfun`) + `Check-Environment.command` | Zero-CLI, drag-and-drop immediate use |
| **Option B · Lite + Optional Source** (`PhotocullGeRE-Pre-A-G2-Lite-macOS-arm64.zip`) | `PhotocullGeRE.app` + `Check-Environment.command` + optional `photo-cull-film-plugin-GPLv3/` source folder | Smaller download; install Film Lab later if desired |

### First-Launch Gatekeeper Approval (Unsigned Pre-A Build)

Drag `PhotocullGeRE.app` (and `PhotoCullFilm.app` for Option A) into `/Applications`, then run once in Terminal:

```bash
# Option A (Full Bundle)
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app

# Option B (Lite Bundle)
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app
```

> **Note**: Pre-A G2 is a **no-passcode test build** for Apple Silicon Macs (`macOS 13+`, `macOS 14+` recommended). Settings and logs live in `~/.photo-cull-gere/` and do not interfere with any legacy installation.

---

## License

`PhotocullGeRE` (`Photo-cull-GeRE`) is proprietary software (`Copyright (c) 2026 Hastin-moe. All rights reserved.`). See [LICENSE](LICENSE).

The companion Film Lab (`Photo-cull-GeRE-film` / `PhotoCullFilm.app`, powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) by Andrea Volpato) is an independent program licensed under **GNU GPL v3.0 or later** and is distributed strictly under GPLv3 Mere Aggregation with full public source code at [`https://github.com/Hastin-moe/Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film).
