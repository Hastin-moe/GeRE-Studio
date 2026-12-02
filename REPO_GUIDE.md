# Repository Guide (`Photo-cull-GeRE`)

This public repository stores **documentation, architecture whitepapers, beta-testing records, and GitHub Release binaries** for **`PhotocullGeRE`** (`Photo-cull-GeRE`, macOS Apple Silicon).

## Repository Separation

| Repository | Visibility | Purpose |
| --- | :-: | --- |
| **[`Hastin-moe/Photo-cull-GeRE`](https://github.com/Hastin-moe/Photo-cull-GeRE)** *(this repo)* | Public | Public-facing English documentation, architecture specs, beta-testing logs, and GitHub Release binary archives (`Pre-A-GeRE-G2`, etc.) for macOS Apple Silicon. Contains **zero source code** and **zero secrets/passcodes**. |
| **`Hastin-moe/Photo-cull-GeRE-src`** | Private | Complete macOS `PhotocullGeRE` source code, 3D LUT assets, ONNX detection models, build scripts, and 18 automated test suites. |
| **[`Hastin-moe/Photo-cull-GeRE-for-win-release`](https://github.com/Hastin-moe/Photo-cull-GeRE-for-win-release)** | Public | Windows 11 + NVIDIA CUDA edition documentation, architecture whitepaper, RTX multi-camera benchmark reports, porting guides, and future Windows Release archives. |
| **`Hastin-moe/Photo-cull-GeRE-for-win-srs`** | Private | Windows 11 host compatibility layer (`win_host_compat/`), CUDA darkroom engine, environment bootstrap, and real-media benchmark source. |
| **[`Hastin-moe/Photo-cull-GeRE-film`](https://github.com/Hastin-moe/Photo-cull-GeRE-film)** | Public (GPLv3) | Independent spectral film lab plugin (`photo-cull-film` / `PhotoCullFilm.app` on macOS Metal + [`win-cuda-port`](https://github.com/Hastin-moe/Photo-cull-GeRE-film/tree/win-cuda-port) on Windows NVIDIA CUDA), licensed under GNU GPL v3.0 or later and strictly process-isolated from `PhotocullGeRE` via Protocol v1.1. |

## Directory Overview

| Path | Description |
| --- | --- |
| `README.md` | Project overview, key capabilities, and Pre-A G2 quick installation |
| `ARCHITECTURE.md` | Apple Silicon heterogeneous engine, single-port gateway, WebGL2/MLX, and Protocol v1.1 specification |
| `CHANGELOG.md` | Complete release changelog and real-hardware benchmark records |
| `LICENSE` | Proprietary license notice and third-party / GPLv3 plugin boundary statement |
| `docs/RELEASE-Pre-A.md` | Pre-A stage release notes and upgrade guide |
| `docs/FILM_LAB_MODULE.md` | Companion `Photo-cull-GeRE-film` (`1.0-beta-GeRE`) plugin architecture, tribute & photochemical upgrades |
| `docs/WORKLOG.md` | Engineering milestone worklog and verification summary |
| `beta-testing/` | Beta test plan, tester guide, version log, feedback log, and access record template (no real keys or passcodes) |
