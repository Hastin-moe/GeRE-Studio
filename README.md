# PhotocullGeRE

**`PhotocullGeRE`** (`Photo-cull-GeRE`) is an Apple Silicon-native photography culling, DIT ingest, and real-time color grading studio built for **macOS 13+ (`arm64`, M1–M4)**. Powered by a unified single-port local gateway, it integrates **Local + Vision LLM Culling**, **Native Burst & Eye-Focus Review**, **WebGL2 60fps `RGBA16F` Darkroom Editing**, and **Protocol v1.1 Spectral Film Lab integration** into one zero-chroma neutral-gray workspace (`⌘1 / ⌘2 / ⌘3`).

- **Architecture Whitepaper**: [ARCHITECTURE.md](ARCHITECTURE.md)
- **Changelog & Benchmarks**: [CHANGELOG.md](CHANGELOG.md)
- **Pre-A Release Overview**: [docs/RELEASE-Pre-A.md](docs/RELEASE-Pre-A.md)
- **Engineering Worklog**: [docs/WORKLOG.md](docs/WORKLOG.md)
- **Beta Testing Materials**: [beta-testing/README.md](beta-testing/README.md)
- **Repository Guide**: [REPO_GUIDE.md](REPO_GUIDE.md)

---

## Key Capabilities

1. **Apple Silicon Heterogeneous Engine (`S0` 8 GB M1 Baseline to `S3` Max/Ultra)**:
   - Auto-profiles P/E CPU cores, Metal GPU cores, Apple Neural Engine (ANE), and unified memory (`~/.photo-cull-gere/hw-profile.json`) with dynamic `vm_pressure` gating via direct `sysctlbyname`.
   - Combines `libjpeg-turbo` DCT + Quartz `ImageIO` hardware decoding, zero-re-encode Apple Vision ANE cascade (`BoundedSemaphore(4)`) + OpenCV YuNet `960px` fallback, single-pass vectorized Laplacian re-blur, and eye-sharpness burst selection calibrated on 5,408 real-world frames:
     - **50.2 MP Sony α1 II `.ARW`** (196 frames): **`21.61 photos/s`** (`9.07 s` total, `2.68×` vs baseline).
     - **60.1 MP Leica M11 `.DNG+.JPG`** (136 pairs / 272 files): **`8.34 s` total** (`2.67×` vs baseline), peak RSS stabilized at **`979 MB`**.
     - **M1 8 GB (`S0`) baseline lock** (`workers=3`, `1.28 GB` budget): **`2.26×`** faster end-to-end with zero OOM or swap thrash.
     - Supports up to **500 MP** pixel-shift images and gracefully skips 0-byte cloud placeholder files.

2. **Spring-Animated Flow Cards & Native Studio Review**:
   - Seamless state sharing between guided **Flow Cards** and the **Pro Sidebar**; supports both Social Quick Picks (8/16/32 frames) and 10-point Full Culling (Claude, ChatGPT, Gemini, Grok, DeepSeek, or local Ollama).
   - Native DOM review workspace with collapsible burst stacks (`G`/`S`), **one-key `Space` 100% zoom directly to detected eye coordinates (`focus_xy`)**, **synchronized 2–4 frame burst zoom/pan comparison (`C`)**, and one-click batch send to [Photo-cull-GeRE-film](https://github.com/Hastin-moe/Photo-cull-GeRE-film) (`⌘F`, GPLv3 process-isolated).

3. **WebGL2 60fps Floating-Point Darkroom & MLX Metal Export**:
   - `~1.2 ms · GPU` real-time `RGBA16F` linear ProPhoto shader pipeline with 18% neutral gray surround (`B`), highlight/shadow clipping zebras (`J`), **real-time `sRGB Gamut Warning (G)`**, live current-photo thumbnails for 39 built-in `.cube` 3D LUTs, and LRU instant photo switching (`0.10 ms` round-trip cache hit).
   - MLX Metal GPU striped full-resolution export with direct `uint16` upload and GPU-side quantization (`max Δ = 0.00027` vs CPU reference; `PSNR 53.8–57.2 dB`).

4. **Zero-Write Camera Card (`DCIM`) Safety & Hybrid Video Archiving**:
   - Original pixels are never modified; `DCIM` memory cards are **100% write-protected** (reports and edit records redirect to `~/.photo-cull-gere/card-reports/`).
   - Automatically detects companion video clips (`.MOV / .MP4 / .BRAW / .R3D`) and archives them into `VIDEO/` via zero-space APFS `clonefile` during organization.

5. **Protocol v1 Zero-Config Dual-App Film Lab Integration (GPLv3 Mere Aggregation)**:
   - `PhotocullGeRE.app` automatically discovers standalone Protocol v1 `.app` plugin bundles (such as **`PhotoCullFilm.app`**, GPLv3) placed alongside it or in `/Applications`, launching them in an isolated process with zero code coupling.
   - `photo-cull-film 1.0-beta-GeRE` features a 4-stage zero-chroma-noise photochemical pipeline (Metal GPU luma-guided RAW chroma NR, pure silver-halide CMY negative density grain with `0%` default chroma noise, and chroma-preserving luminance scanner sharpening — reducing 50 MP `.ARW` chroma noise by `68.2%`).

6. **5 UI Languages**: `en`, `zh-CN`, `zh-TW`, `ja`, `ko` (1,114 verified strings each).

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

The companion Film Lab (`photo-cull-film` / `PhotoCullFilm.app`) is an independent program licensed under **GNU GPL v3.0 or later** and is distributed strictly under GPLv3 Mere Aggregation with full source availability at `https://github.com/Hastin-moe/Photo-cull-GeRE-film`.
