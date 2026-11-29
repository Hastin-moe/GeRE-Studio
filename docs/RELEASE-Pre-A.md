# PhotocullGeRE Pre-A Release Overview

> **Pre-release (Apple Silicon macOS `arm64`, macOS 13+ / 14+ recommended).**
> Current test build: **`Pre-A-GeRE-G2`** (no activation passcode required; available as Option A Full Bundle and Option B Lite Bundle).

Starting from this milestone, versioning uses stage-based releases: **`Pre-A`** succeeds `1.9-beta` and builds directly on the pioneering design and photography workflow of the original **[`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE)** project — preserving its 10-point culling rubric, hybrid Apple Vision + YuNet detection, Flow Cards UX, 5-language localization, and open GPLv3 plugin boundary (with Film Lab powered by **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** by Andrea Volpato) while re-architecting the execution stack natively for Apple Silicon (`GeRE`).

---

## Highlights & Improvements Over Upstream `Photo-cull-RE`

- **`Let's start` Unified Launch Experience**: Choose a photo folder once on launch and share it seamlessly across Culling, Film Lab (`⌘2`), and Darkroom Edit (`⌘3`), without failing on disconnected external drives.
- **Native Studio Review & Burst Sync Compare**: Review all culled frames directly in native DOM (`G`/`S` collapsible bursts, `Space` 100% zoom directly to detected `focus_xy` eyes, `C` synchronized 2–4 frame burst zoom/pan, `1–9`/`0` rating, `X` reject) with live XMP sidecar sync.
- **AI Critique Batch IDs & Documents**: AI-reviewed photos are numbered `AI<YYMMDD-HHMM>-<NNN>` and optionally renamed as `<Category><Score>_<AI_ID>_<Original>_R<0-5>` on copy, with companion Markdown/CSV critique summaries.
- **Long-Burst Shortlisting (3–5 Frames)**: High-FPS bursts select 3–5 time-spaced highlights based on `_effective_blur()` (eye-weighted sharpness), sending only the top representative to Vision LLM review by default.
- **Apple Silicon Heterogeneous Engine (`S0–S3`)**: Auto-profiles chip cores, Metal GPU, ANE, and RAM; delivers `2.17×–2.68×` faster real-world culling, `~1.2 ms` WebGL2 `RGBA16F` real-time editing with `sRGB Gamut Warning (G)`, and MLX Metal striped export (`max Δ = 0.00027`).
- **Zero-Write Camera Card (`DCIM`) & Hybrid Video Archive**: Never modifies files on camera memory cards (`DCIM`); automatically detects companion `.MOV/.MP4/.BRAW/.R3D` clips and archives them into `VIDEO/` via APFS `clonefile`.
- **Protocol v1 Zero-Config Dual-App Film Lab (GPLv3 Mere Aggregation)**: `PhotocullGeRE.app` automatically discovers standalone `PhotoCullFilm.app` (GPLv3, 4-stage zero-chroma-noise photochemical engine) placed alongside it or in `/Applications`, with zero code coupling.

---

## First-Launch Installation

Drag `PhotocullGeRE.app` (and `PhotoCullFilm.app` in Option A) to `/Applications`, then clear the unsigned quarantine attribute once in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app
```

Alternatively, double-click the app once, dismiss the prompt, and approve it under **System Settings → Privacy & Security → Open Anyway**.
