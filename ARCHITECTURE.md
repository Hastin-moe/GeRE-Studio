# PhotocullGeRE System Architecture Whitepaper

- **Project**: `PhotocullGeRE` (Repository: `Photo-cull-GeRE`, Bundle ID: `io.github.photocull-gere`)
- **Platform**: macOS 13.0+ (Apple Silicon M1–M4 native `arm64`, `CPython 3.13.18` + `MLX Metal 0.32.4` + `PyObjC 13.0`)
- **Configuration Isolation**: Independent namespace `~/.photo-cull-gere/` (zero conflict with parallel installations; discovers external GPLv3 plugins via `~/.photo-cull/plugins/` and side-by-side / `/Applications` `.app` Protocol v1 bundles)

---

## 0. Heritage & Engineering Evolution from `Photo-cull-RE`

`PhotocullGeRE` (`Photo-cull-GeRE`) is built directly upon the product design, photography culling semantics, and open plugin contracts created by the original **[`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)** project (and its companion **`photo-cull-film`**, powered by **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** by Andrea Volpato).

- **Faithfully Preserved from `Photo-cull-RE`**: 10-point local + Vision LLM scoring rubric, hybrid Apple Vision + OpenCV YuNet face/eye detection (`eye_warn = 0.56`), long-burst shortlisting, AI batch IDs, Lightroom-compatible XMP sidecars, `Let's start` & spring-animated Flow Cards, 5-language localization (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`), linear ProPhoto RGB color math, 39 built-in `.cube` 3D LUTs, and strict GPLv3 process isolation.
- **Re-Architected for Apple Silicon**:
  1. **Unified Runtime & Heterogeneous Scheduling**: Replaced Python 3.9 fixed CPU pools and subprocess memory polling with `CPython 3.13 + MLX Metal + PyObjC 13`, `photo_cull/hw/` (`S0–S3` adaptive profiles, `pthread` P/E-core QoS, `ctypes` `sysctlbyname` `vm_pressure`, `BoundedSemaphore(4)` ANE gating).
  2. **High-Throughput Local Culling**: Replaced full-res PIL decode + 64× tile Laplacian + serial XMP writes with `2400px` `libjpeg-turbo` DCT / Quartz `ImageIO` decode, single-pass vectorized `cv2.Laplacian` (`2.56×`), `960px` YuNet hybrid backfill, 5,408-frame calibrated `_effective_blur()` eye-weighted burst selection, and 4-worker E-core XMP writes (**`2.17×–2.68×` end-to-end speedup**).
  3. **Single-Port Gateway & Native Studio Review**: Consolidated dual-port servers and nested review iframes into one local origin (`/shell`, `/cull`, `/edit`, SSE `/api/events`, binary `/api/edit/texture`), added zero-chroma CIE $L^*$ darkroom UI, native DOM Studio Review (`Space` 100% `focus_xy` zoom, `C` 2–4 frame burst sync compare), `DCIM` 100% zero-write protection, and companion `VIDEO/` APFS `clonefile` archiving.
  4. **GPU-First Darkroom & Metal Export**: Replaced server-side CPU slider renders (`35.2 ms`) and CPU-only export with a frontend WebGL2 `RGBA16F` shader (`~1.2 ms`, `sRGB Gamut Warning (G)`, live FBO LUT previews), `_open_lru` (`0.10 ms` switch), and MLX Metal striped export with direct `uint16` GPU upload & GPU-side quantization (`max Δ = 0.00027`, `PSNR 53.8–57.2 dB`).
  5. **Zero-Config Dual-App GPLv3 Delivery**: Added generic Protocol v1 `.app` bundle auto-discovery (`PhotocullGeRE.app` + standalone `PhotoCullFilm.app` with 4-stage zero-chroma-noise photochemical pipeline and server-side `/api/view/sync` `WKWebView` Loupe sync).

---

## 1. Design Philosophy & Architectural Boundaries

1. **Apple Silicon Heterogeneous Scheduling (`S0` 8 GB M1 Baseline → `S3` Max/Ultra)**:
   - Routes decoding, computer vision, real-time grading, and full-resolution export directly to the optimal hardware unit:
     - **Media Engine / Quartz `ImageIO` & `libjpeg-turbo` DCT** for fast thumbnail & analysis decoding;
     - **16-Core Apple Neural Engine (ANE)** via zero-re-encode Apple Vision `CGImage` cascade (`BoundedSemaphore(4)`);
     - **Performance Cores (`QOS_CLASS_USER_INITIATED`)** for compute-intensive focus/scoring pools;
     - **Efficiency Cores (`QOS_CLASS_UTILITY`)** for parallel XMP sidecar writing and APFS cloning;
     - **Metal GPU** for frontend WebGL2 `RGBA16F` 60fps grading and backend MLX striped full-resolution export.
2. **Single-Port Unified Local Gateway**:
   - Consolidates culling and editing onto a single local `ThreadingHTTPServer` serving `/shell`, `/cull`, `/edit`, SSE live telemetry `/api/events`, and binary floating-point texture streams `/api/edit/texture` from one origin.
   - External process-isolated plugins (such as GPLv3 `photo-cull-film`) run in a sandboxed `iframe` communicating exclusively over `127.0.0.1` HTTP and `window.postMessage`.
3. **Zero-Chroma Digital Darkroom UI with Preserved Micro-Interactions**:
   - Neutral CIE $L^*$ grayscale tokens eliminate warm-cast color judgment bias; includes offline vector iconography (`web/common/icons.js`) and one-key canvas surround switching (darkroom gray / **`#777777` 18% neutral calibration gray (`B`)** / pure black).
   - Preserves classic interactions including the `Let's start` launch screen, frosted spring-physics Flow Cards (`flow.js` Web Animations API), segmented slider transitions, progress shimmer, and FLIP zoom transitions (respecting `prefers-reduced-motion`).
4. **DIT-Grade Original Media & Memory Card Safety**:
   - Source pixels are never overwritten; camera cards containing `DCIM` are **100% write-protected** (reports and edit records redirect to `~/.photo-cull-gere/card-reports/` and no `.xmp` files are written to the card).
   - Automatically detects companion video clips (`.MOV / .MP4 / .BRAW / .R3D`) and archives them into `VIDEO/` via zero-space APFS `clonefile` during organization.

---

## 2. Full-Stack Topology

```mermaid
flowchart TB
    subgraph Host["macOS Native Desktop Host (desktop.py · PhotocullGeRE.app)"]
        WK["Apple WKWebView (Metal WebGL2 Accelerated)<br/>Native Folder Picker · Child Windows · Close-Guard Safety Hook"]
    end

    subgraph Frontend["Zero-Build Native Frontend (web/)"]
        SH["Unified Shell web/shell/index.html<br/>Let's start · ⌘1..⌘9 Instant Switch · Theme/5-Lang Broadcast"]
        CU["Culling & Native Review Studio web/cull/<br/>Spring Flow Cards (flow.js) ⇄ Pro Sidebar Shared State<br/>Native Review & 2-4 Burst Sync Zoom Compare (studio-review.js)"]
        ED["WebGL2 60fps Darkroom web/edit/<br/>RGBA16F Linear ProPhoto Shader (gl-canvas.js)<br/>Clipping Zebras (J) · sRGB Gamut Warning (G) · Live FBO LUT Wall"]
        PL["GPLv3 Sandboxed Plugin Slot (Protocol v1.1)<br/>photo-cull-film / PhotoCullFilm.app Isolated Process"]
    end

    subgraph Gateway["Single-Port Unified Gateway (photo_cull/server/ · Python 3.13)"]
        HD["Handler (Unified Router)<br/>REST /api/* · SSE /api/events · Binary /api/edit/texture & lut_data<br/>Token-Free Load Probe GET /busy · open_batch Curated Reel Handoff"]
    end

    subgraph Engine["Core Imaging & Heterogeneous Engine (photo_cull/)"]
        HW["Hardware Layer photo_cull/hw/<br/>probe.py (S0-S3) · qos.py (P/E Routing)<br/>memory_broker.py (vm_pressure) · imageio_mac.py (Quartz)"]
        CL["Culling & DIT Pipeline photo_cull/cull/<br/>ANE Vision (4-Slot Sem) + YuNet 960px Hybrid + focus_xy<br/>Single-Pass Laplacian · Eye-Weighted Burst Pick · APFS Photo/VIDEO Archive"]
        EG["Precision Color & Export photo_cull/edit/<br/>16-bit Linear ProPhoto Decode + Multi-Photo _open_lru<br/>accel_metal.py (MLX Metal Cached 3D LUT Striped Export, max Δ=0.00027)"]
    end

    WK --> SH
    SH --> CU & ED
    SH -. "postMessage / HTTP (GPLv3 Isolated)" .-> PL
    CU & ED <--> HD
    HD --> HW & CL & EG
```

---

## 3. Repository Directory Layout

```text
Photo-cull-GeRE-src/
├── desktop.py                     # macOS WKWebView host & 21-item full-stack --selftest
├── gui.py                         # Single-port local gateway CLI (--app all|cull|edit)
├── cull.py                        # Headless CLI batch culling & organization
├── Start-PhotocullGeRE.command    # Auto-verifies Python 3.13 env & launches unified studio
├── Build-Mac-App.command          # Builds standalone PhotocullGeRE.app & distribution zip
├── ARCHITECTURE.md                # This architecture whitepaper
├── CHANGELOG.md                   # Complete version history & benchmark records
├── README.md                      # English overview & quick start
├── photo_cull/
│   ├── version.py / edition.py    # Single source of truth for version & activation mode
│   ├── paths.py / i18n.py         # ~/.photo-cull-gere path contract & 5-language loader
│   ├── activation.py              # Ed25519 signed license & PBKDF2-SHA256 passcode verifier
│   ├── hw/                        # Apple Silicon heterogeneous runtime
│   │   ├── probe.py               # Chip/P&E/GPU/RAM probing & S0–S3 tier derivation
│   │   ├── qos.py                 # pthread QoS binding (P-core vs E-core)
│   │   ├── memory_broker.py       # sysctlbyname vm_pressure gate & gere-busy.json lease
│   │   └── imageio_mac.py         # Quartz CGImageSource decode & zero-re-encode CGImage
│   ├── imaging/                   # Cross-camera I/O (500 MP cap, 0-byte guard, DCIM, VIDEO)
│   ├── cull/                      # 10-point culling engine (Vision+YuNet, eye blur, organize)
│   ├── edit/                      # Linear ProPhoto darkroom (LRU cache, 3D LUT, MLX Metal)
│   └── server/                    # Unified HTTP/SSE gateway & Protocol v1.1 plugin host
├── web/
│   ├── common/                    # tokens.css (L* grayscale), icons.js, hw-pill.js, i18n.js
│   ├── shell/index.html           # Unified shell (Let's start, live views, plugin sandbox)
│   ├── cull/                      # Culling studio (app.js, flow.js, studio-review.js)
│   ├── edit/                      # Darkroom (gl-canvas.js WebGL2 shader, app.js, LUT wall)
│   ├── report/                    # Self-contained offline report.html template
│   └── activate/index.html        # Optional release activation view
├── locales/                       # 5 complete UI dictionaries (en, zh-CN, zh-TW, ja, ko)
├── luts/                          # 39 built-in sRGB 3D LUTs (Fujifilm GFX 20 + Leica Look 19)
├── packaging/                     # 2K superellipse icon.icns, PyInstaller spec, Check-Environment
├── tools/                         # Env bootstrap, app builder, release exporter, health check
├── tests/                         # 18 automated regression test suites
└── docs/                          # Design documents, test plan, release notes & worklogs
```

---

## 4. Core Subsystem Specifications

### 4.1 Four-Tier Adaptive Hardware Profiles (`photo_cull/hw/probe.py`)

| Tier | Unified Memory | Representative Macs | Culling Budget | P-Core Workers | Export Pipeline |
| :-: | :--- | :--- | :-: | :-: | :-: |
| **S0** | `≤ 10 GB` | M1 / M2 (8 GB) | **1.28 GB** | `3` | `1` (anti-swap lock) |
| **S1** | `11 – 20 GB` | M1–M4 (16–18 GB) | **3.20 GB** | `4 – 6` | `2` |
| **S2** | `21 – 40 GB` | M1–M4 Pro (24–36 GB) | **5.50 GB** | `6 – 10` | `3` |
| **S3** | `≥ 41 GB` | Max / Ultra (48 GB+) | **9.50 GB** | `8 – 12` | `3` |

### 4.2 High-Speed Local Detection & Burst Representative Selection (`photo_cull/cull/`)

1. **Zero-Re-Encode Vision + YuNet Hybrid Detection**:
   - `load_preview()` decodes directly at `FOCUS_SIDE = 2400px` (`libjpeg-turbo` 1/8 DCT for JPEG, Quartz `ImageIO` for HEIC/HEIF), reducing transient memory by 75%.
   - `apple_vision.py` gates concurrent ANE requests via `BoundedSemaphore(4)` (keeping 272 × 60.1 MP Leica files at **`979 MB` peak RSS**), merges face and animal requests in one ANE call, instantiates `CIImage` only when faces exist, and records normalized eye coordinates (`focus_xy`).
   - In `hybrid` mode, `960px` OpenCV YuNet backfills profile or partially occluded faces.
2. **Vectorized Re-Blur & 5,408-Frame Eye-Sharpness Calibration**:
   - `focus_blur()` and `subject_sharpness()` replace 64 tile calls with a **single full-frame `cv2.Laplacian`** slice (`28.7 ms → 11.19 ms`, **`2.56×`** speedup, mathematically identical).
   - Validated across 5,408 real-world frames (`blur_eye` `p90 = 0.56`), `scoring.py:highlight()` uses `_effective_blur()` (`0.55×frame + 0.45×eye`) so shallow-DOF portrait and pet bursts pick the frame with razor-sharp eyes.

### 4.3 WebGL2 60fps Darkroom & MLX Metal Striped Export (`web/edit/` & `photo_cull/edit/`)

- **Frontend `~1.2 ms · GPU` Pipeline (`gl-canvas.js`)**: Receives linear ProPhoto `RGBA16F` textures from `/api/edit/texture` and uploads `.cube` 3D LUTs as hardware 3D textures. Exposure, white balance, RAW highlight roll-off, radial lens vignette, monotonic cubic tone curves, 3D LUT interpolation, clipping zebras (`J`), and `sRGB Gamut Warning (G)` execute in a single fragment pass; offscreen FBOs render live current-photo previews across the LUT library.
- **Backend MLX Metal Export (`accel_metal.py`)**: Keeps color matrices and active 3D LUT tensors resident in Metal memory, uploads `uint16` directly, and quantizes `uint8/uint16` on GPU before readback (`max Δ = 0.00027` vs CPU reference; `PSNR 53.8–57.2 dB`).

### 4.4 Protocol v1.1 Cross-Process Plugin Architecture & `Photo-cull-GeRE-film` Module (Strict GPLv3 Isolation)

- `Photo-cull-GeRE` contains **zero** `photo-cull-film` or `spektrafilm` imports or code.
- **Discovery (`photo_cull/server/plugins.py`)** merges:
  1. User-registered manifests in `~/.photo-cull/plugins/*.json`;
  2. Generic Protocol v1 `.app` bundle auto-discovery scanning sibling directories of `PhotocullGeRE.app` and `/Applications/*.app/Contents/Resources/plugin-manifest.json` (with runtime binary validation and portable `~` path expansion).
- **Communication Contract**: Single-photo handoff (`open-plugin`), curated batch reel handoff (`POST /api/plugin/open_batch`), live dark/light theme & 5-language broadcast (`postMessage`), and cross-process memory coordination (`gere-busy.json`).
- **Companion Film Lab Module (`Photo-cull-GeRE-film` / `PhotoCullFilm.app`, `1.0-beta-GeRE`, GPLv3)**:
  - Powered by [`spektrafilm`](https://github.com/andreavolpato/spektrafilm) (Andrea Volpato) and building on `photo-cull-film 1.0-beta`, packaged as an independent self-contained `.app` (`film_desktop.py`, `libintl.8.dylib` `@loader_path` fix, `--selftest 9/9`).
  - Implements a **4-stage zero-chroma-noise photochemical pipeline** (fused Metal GPU luma-guided RAW chroma NR `0.278 s`, pure silver-halide CMY negative density residual grain with optional 8 μm dye-cloud scatter, chroma-preserving luminance sharpening — `-68.2%` chroma noise on 50 MP `.ARW`), `< 10 ms` 1440P preview, GPU `_LENS_GRID_CACHE` (`4.9×`), `Lock Meter`, `DCIM` zero-write safety, and server-side **`GET/POST /api/view/sync`** for `WKWebView` cross-origin Loupe Viewer synchronization. See [docs/FILM_LAB_MODULE.md](docs/FILM_LAB_MODULE.md).
