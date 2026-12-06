# GeRE-Studio — Cross-Platform AI Photo Culling & Darkroom Studio

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

**`GeRE-Studio`** (formerly `Photo-cull-GeRE`) is a cross-platform photography culling, DIT ingest, and real-time color grading studio unified across **macOS Apple Silicon (`M1–M4`, `MLX Metal` + `PyObjC`)** and **Windows 11 (`NVIDIA CUDA` + `Edge WebView2`)**. Powered by a single-port local gateway, it integrates **Local + Vision LLM Culling**, **Native Burst & Eye-Focus Review**, **WebGL2 60fps `RGBA16F` Darkroom Editing**, and open **Protocol v1.1+** handoff with the standalone **[GeRE-Film](https://github.com/Hastin-moe/GeRE-Film)** spectral film darkroom into one zero-chroma neutral-gray workspace (`⌘1 / ⌘2 / ⌘3` or `Ctrl+1 / 2 / 3`).

- **Repository Guide**: [仓库说明.md](仓库说明.md) · [REPO_GUIDE.md](REPO_GUIDE.md)
- **Architecture Whitepaper**: [ARCHITECTURE.md](ARCHITECTURE.md)
- **Windows 11 + NVIDIA CUDA Hub**: **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)** (CUDA Architecture, Multi-Camera RTX Benchmarks & Porting Docs)
- **Standalone Spectral Film Lab (GPLv3)**: **[`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film)** · Legacy Plugin Archive: [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) · [docs/FILM_LAB_MODULE.md](docs/FILM_LAB_MODULE.md)
- **Changelog & Benchmarks**: [CHANGELOG.md](CHANGELOG.md) · **Pre-A Release Notes**: [docs/RELEASE-Pre-A.md](docs/RELEASE-Pre-A.md) · **Worklog**: [docs/WORKLOG.md](docs/WORKLOG.md) · **Beta Materials**: [beta-testing/README.md](beta-testing/README.md)

---

## Tribute & Lineage: Built on the Shoulders of `Photo-cull-RE`

**`GeRE-Studio` is a parallel heterogeneous-hardware architectural evolution of [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE).**

We gratefully acknowledge and preserve the foundational photography domain engineering and product craft established by **`Photo-cull-RE`**:
- **10-Point Culling Rubric & Contracts**: Local technical scoring (up to 6) + Vision LLM aesthetic review (Claude, ChatGPT, Gemini, Grok, DeepSeek, or local Ollama), hybrid Apple Vision + YuNet eye detection (`eye_warn = 0.56`), burst shortlisting, and Lightroom / Capture One compatible XMP sidecars.
- **Interaction & 5-Language Craft**: Guided `Let's start` gate, spring-animated **Flow Cards** + Pro Sidebar, 5-language localization (`zh-CN`, `zh-TW`, `en`, `ja`, `ko` — 1,114 verified strings each) with locale-matched output folders, and strict **DCIM 100% zero-write** camera-card safety.
- **Color Science & Open GPLv3 Isolation**: Linear ProPhoto RGB pipeline, 39 built-in Fujifilm GFX & Leica Look `.cube` 3D LUTs, and strict **Protocol v1.1** process isolation for the GPLv3 Spectral Film Lab powered by **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** (Andrea Volpato).

---

## What Changed Under the Hood: `Photo-cull-RE` vs. `GeRE-Studio`

| Subsystem | Original `Photo-cull-RE` Baseline | `GeRE-Studio` Unified Implementation (Mac Metal + Win CUDA) | Verified Impact |
| --- | --- | --- | --- |
| **Heterogeneous Hardware Scheduling** | Python 3.9 fixed CPU worker pools | CPython 3.13 + adaptive hardware tiers (Mac `S0–S3` P/E QoS + `vm_pressure`; Win `W0–W3` P/E core masks + VRAM budgeting) | Full-card culling **`2.17×–2.68×`** faster; 8 GB M1 `S0` **`2.26×`** faster; RSS **`-28.8%` to `-39.5%`** |
| **Decoding & Focus Analysis** | Full-res PIL decode + 64-tile `cv2.Laplacian` loop | `FOCUS_SIDE = 2400px` `libjpeg-turbo` DCT / Quartz `ImageIO`, single-pass vectorized `cv2.Laplacian`, `960px` concurrent YuNet | Sony α1 II 196×50.2 MP `.ARW`: **`9.07 s` (`21.61 photos/s`)**; Win i9+RTX 4090 913 RAW/JPGs: **`31.46 s` (`29.02 photos/s`)** |
| **Unified Gateway & Native Review** | Dual-port servers + nested `iframe`s | Single-port local gateway + zero-chroma CIE $L^*$ UI + native DOM review (`Space` 100% `focus_xy` eye zoom, `C` 2–4 frame sync compare, `VIDEO/` APFS `clonefile`) | Zero iframe overhead; instant eye-focus verification & zero-write `DCIM` card safety |
| **WebGL2 `RGBA16F` Darkroom & GPU Export** | CPU slider re-render (`35.2 ms`) + CPU striped export | **`~1.2 ms`** WebGL2 `RGBA16F` shader (`sRGB Gamut Warning (G)`, live LUT thumbs), `0.10 ms` LRU switch, Mac MLX Metal & Win Fused NVRTC CUDA export | Slider **`~29×`** faster; 60.4 MP Leica `.DNG` CUDA export **`102.41 ms`** (`PSNR 107.12 dB`), Metal **`718.5 ms`** |
| **Standalone Spectral Film Lab (`GeRE-Film`)** | Manual CLI `.venv` + serial frame develop | Detached **`GeRE-Film 2.0`** (`< 50 ms` instant boot, unified Metal+CUDA HAL, Classic 13 film formats, 4-strip Light Table, 3-stage pipelined tank) | Cold boot **`200.8×`** faster; 50 MP RAW chroma noise **`-68.2%`** |

---

## Pre-A G2 Download & Quick Install (macOS Apple Silicon)

Download from **GitHub Releases (`Pre-A-GeRE-G2`)**:
- **Option A · Full Bundle (Recommended)** (`PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip`): `PhotocullGeRE.app` + standalone `PhotoCullFilm.app` (GPLv3) + `Check-Environment.command`.
- **Option B · Lite Bundle** (`PhotocullGeRE-Pre-A-G2-Lite-macOS-arm64.zip`): `PhotocullGeRE.app` + optional GPLv3 Film Lab source.

Drag into `/Applications` and clear macOS quarantine once:
```bash
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app
```

---

## GeRE-Studio Family Repositories

| Repository | Role | Visibility | License |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** *(this repo)* | **Unified cross-platform (macOS + Windows) hub, architecture whitepapers & releases** | Public | Proprietary |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | Unified cross-platform main-app private core source | Private | Proprietary |
| [`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win) | Windows 11 + NVIDIA CUDA documentation, multi-camera benchmarks & transition releases | Public | Proprietary |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows transition private core source (consolidating into `GeRE-Studio-Core`) | Private | Proprietary |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | Standalone Spectral Film Darkroom Studio (Modern + Classic 13 Formats + 4-Strip Light Table) | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | Legacy plugin public archive (former `Photo-cull-GeRE-film`) | Public | **GPL-3.0-or-later** |

## License

`GeRE-Studio` is proprietary software (`Copyright (c) 2026 Hastin-moe. All rights reserved.` — see [LICENSE](LICENSE)). Companion Film Lab (`GeRE-Film` / `GeRE-Film-Legacy`, powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) by Andrea Volpato) is an independent **GNU GPL v3.0 or later** program distributed strictly under GPLv3 Mere Aggregation.
