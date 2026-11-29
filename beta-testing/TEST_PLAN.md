# PhotocullGeRE Pre-A Beta Test Plan

## Objectives

1. Validate end-to-end stability of the Apple Silicon heterogeneous `GeRE` architecture across `S0` (8 GB M1) through `S3` (48 GB+ Max/Ultra) hardware tiers.
2. Verify real-world culling precision (`hybrid` Apple Vision + YuNet detection and eye-weighted burst selection) across diverse camera bodies (Sony, Leica, Panasonic, Fujifilm, Nikon, Canon, Ricoh).
3. Verify WebGL2 `RGBA16F` real-time editing and MLX Metal full-resolution export parity across sRGB and wide-gamut ProPhoto workflows.
4. Validate zero-config dual-app GPLv3 Mere Aggregation (`PhotocullGeRE.app` + `PhotoCullFilm.app`), including Protocol v1 `.app` auto-discovery, batch reel handoff, and Loupe Viewer synchronization inside `WKWebView`.

## Target Hardware & Media Matrix

- **Hardware Tiers**: `S0` (8 GB M1/M2), `S1` (16–18 GB M1–M4), `S2` (24–36 GB Pro), `S3` (48 GB+ Max/Ultra).
- **OS Versions**: macOS 13 Ventura, macOS 14 Sonoma, macOS 15 Sequoia, macOS 26 Tahoe (`arm64`).
- **Media Formats**: `.ARW`, `.DNG`, `.RW2`, `.RAF`, `.NEF`, `.CR3`, `.JPG`, `.HEIC`, pixel-shift high-MP frames (up to 500 MP), and hybrid photo + video cards (`.MOV / .MP4 / .BRAW / .R3D`).

## Exit Criteria for Next Stage

- Zero data-loss or memory-card write-safety defects.
- Zero unhandled crashes or OOM kills across 500+ frame RAW batches on 8 GB `S0` and 24 GB `S2`.
- Consistent dual-app Film Lab launch, Loupe View sync, and zero-chroma-noise export verification across clean macOS environments.
