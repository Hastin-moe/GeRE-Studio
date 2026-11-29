# Repository Guide (`Photo-cull-GeRE`)

This public repository stores **documentation, architecture whitepapers, beta-testing records, and GitHub Release binaries** for **`PhotocullGeRE`** (`Photo-cull-GeRE`, macOS Apple Silicon).

## Repository Separation

| Repository | Visibility | Purpose |
| --- | :-: | --- |
| **`Hastin-moe/Photo-cull-GeRE`** *(this repo)* | Public | Public-facing English documentation, architecture specs, beta-testing logs, and GitHub Release binary archives (`Pre-A-GeRE-G2`, etc.). Contains **zero source code** and **zero secrets/passcodes**. |
| **`Hastin-moe/Photo-cull-GeRE-src`** | Private | Complete `PhotocullGeRE` source code, 3D LUT assets, ONNX detection models, build scripts, and 18 automated test suites. |
| **`Hastin-moe/Photo-cull-GeRE-film`** | Upcoming Open Source (GPLv3 · currently private staging) | Independent spectral film lab plugin (`photo-cull-film` / `PhotoCullFilm.app`), licensed under GNU GPL v3.0 or later and strictly process-isolated from `PhotocullGeRE` via Protocol v1.1. Scheduled to open publicly as an open-source repository; complete corresponding GPLv3 source is currently bundled inside Release Option B (`photo-cull-film-plugin-GPLv3/`). |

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
