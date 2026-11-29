# Companion Plugin Module: `Photo-cull-GeRE-film` (`1.0-beta-GeRE`)

**`Photo-cull-GeRE-film`** (`PhotoCullFilm.app`, standalone repository `Hastin-moe/Photo-cull-GeRE-film` — **scheduled for upcoming public open-source release under GPLv3**; complete corresponding source is already bundled in Release Option B's `photo-cull-film-plugin-GPLv3/` folder) is the standalone, process-isolated **Spectral Film Lab** plugin module of the **`PhotocullGeRE`** studio (`⌘1 Cull → ⌘2 Film Lab → ⌘3 Edit`).

---

## 1. Origin & Upstream Attribution

`Photo-cull-GeRE-film` (`1.0-beta-GeRE`) is built respectfully upon two foundational works:
1. **[`spektrafilm`](https://github.com/andreavolpato/spektrafilm)** by **Andrea Volpato** (KTH Royal Institute of Technology, Sweden; `GPL-3.0-or-later`, spectral datasets `CC BY-SA 4.0`, pinned commit `3bb2c2d`) — providing the measurement-grounded physical spectral film & print modeling (20 film stocks + 8 print papers, DIR couplers, emulsion sensitometry, halation, RA-4 / cine print enlarger projection, and scanner color science).
2. **Original `photo-cull-film` (`v0.1.0 → 1.0-beta`)** — which established the GPLv3 Protocol v1 plugin isolation architecture, the first Apple Silicon MLX Metal GPU port of `spektrafilm`'s pipeline, the emulsion-fixed Poisson grain model, tiled full-resolution Loupe rendering (`process_region`), and memory-mapped disk caching (`diskcache.py`).

---

## 2. Plugin-First Architecture & GPLv3 Mere Aggregation

`PhotocullGeRE.app` (proprietary) contains, imports, and links **zero** GPLv3 code. The two programs integrate exclusively as independent OS processes over **Protocol v1.1**:

- **Zero-Config `.app` Bundle Auto-Discovery**: `PhotocullGeRE.app` scans its sibling folder and `/Applications/*.app/Contents/Resources/plugin-manifest.json` (plus `~/.photo-cull/plugins/*.json`). Placing `PhotocullGeRE.app` and `PhotoCullFilm.app` together in `/Applications` automatically enables the **Film Lab (`⌘2`)** tab with zero CLI setup.
- **Process & Runtime Isolation**: `PhotoCullFilm.app` runs its own bundled Python 3.13 + `spektrafilm` + MLX Metal + `lensfun` environment, can be launched standalone by double-clicking it directly, and exposes a local `127.0.0.1` HTTP API for single-photo handoff (`open-plugin`), curated batch reels (`POST /api/plugin/open_batch`), live dark/light theme & 5-language broadcast (`postMessage`), and cross-process memory coordination (`gere-busy.json`).
- **Dual Distribution Packages**:
  - **Option A (`Full-macOS-arm64.zip`)**: Side-by-side `PhotocullGeRE.app` + standalone `PhotoCullFilm.app` (GPLv3 Mere Aggregation).
  - **Option B (`Lite-macOS-arm64.zip`)**: `PhotocullGeRE.app` + optional `photo-cull-film-plugin-GPLv3/` corresponding source folder.

---

## 3. Implementation Improvements Over `photo-cull-film 1.0-beta`

| Area | Original `1.0-beta` Baseline | `1.0-beta-GeRE` Implementation Improvements | Verified Metrics |
| --- | --- | --- | --- |
| **4-Stage Zero-Chroma-Noise Photochemical Pipeline** | Independent 3-channel RGB grain & RGB unsharp mask amplified color speckle on high-ISO RAWs; `Apple RAW` silently disabled when `lensfun` was enabled | **Stage 1 (`accel/chroma_nr.py`)**: Fused Metal GPU luma-guided two-scale à-trous joint bilateral RAW chroma NR in smooth signed-log opponent space (bit-exact luminance, `< 0.001` isoluminant red/green edge bleed) + `CIRAWFilter` & `lensfun` interoperability.<br/>**Stage 2 (`accel/grain.py`)**: Orthogonal projection of grain residual `Δd = d_grain − d_clean` along each stock's neutral H&D axis (`grain_chroma = 0%` pure silver-halide default; `15–30%` physical 8 μm dye-cloud diffusion; `100%` original 3-channel grain; unified across GPU and CPU float64 `darkroom`).<br/>**Stage 3 (`gpu_sim.py` / `cpu_tiled.py`)**: Chroma-preserving luminance scanner unsharp mask. | 50 MP Sony α1 II `.ARW` chroma noise **`-68.3%`** on GPU (`C/L: 1.54× → 0.46×`) and **`-68.1%`** on CPU `darkroom`; Metal RAW NR **`0.278 s`** (`< 80 MB` peak GPU); `29/29` stub + `53/53` `--real` tests passed |
| **1440P Instant Preview, `lensfun` GPU Cache & `.RW2` Fast Inspect** | Clicked photos triggered heavy renders; `lensfun` fell back to full-res CPU `scipy.map_coordinates` (~14 s on 50 MP RAW); `.RW2` inspect triggered full RAW demosaic (`1,337 ms`) | **`< 10 ms` 1440P embedded preview** on click with sticky **"Develop (1440P)"** action; Metal GPU sub-pixel `lensfun` resampling + `_LENS_GRID_CACHE`; fused `3×3` float32 WB/ACES→ProPhoto matrix; 64 KB `exifread` header fallback for `.RW2` | `1440P` lens correction **`231.4 ms → 47.1 ms` (`4.9×`, `0.0` pixel error)**; `.RW2` inspect **`1,336.9 ms → 4.23 ms` (`316×`)** |
| **Darkroom Workflow, Meter Lock & Card Safety** | Single-language scrollable panel; per-frame `auto_exposure` caused burst exposure breathing | **5-language zero-chroma darkroom UI** (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`), 4-step workflow tabs, 34 built-in presets, **Contact Sheet (`C`, ~0.36 s)**, **A/B Split (`\`)**, **Lock Meter** (`POST /api/lock_exposure`), Protocol v1.1 curated batch reel, M1 8 GB GPU clamp (`budget=0.35`, `pipeline=1`) + `clear_gpu_cache()`, and **100% zero-write `DCIM` protection** | Zero burst exposure flicker; safe 8 GB M1 execution; zero writes to camera memory cards |
| **Standalone `PhotoCullFilm.app` Bundle** | Required manual CLI Python 3.13 + `uv` setup | Frozen `film_desktop.py` + `tools/build_mac_app.py` resolving `lensfunpy`/`exiv2` duplicate `libintl.8.dylib` `@rpath` symbol collision via `@loader_path` binding, bundling portable `plugin-manifest.json` | `--selftest 9/9` passed; clean-`HOME` zero-config dual-app handoff verified |
| **Embedded `WKWebView` Loupe Viewer Sync** | Relied solely on `localStorage`, showing empty state inside `PhotocullGeRE.app` due to WebKit cross-origin `iframe` storage partitioning | Server-side **`GET/POST /api/view/sync`** state bus (auto-registered on `/api/open`, debounced slider sync, pre-open handshake), 5-language explanatory guidance, and live theme sync | Verified live Loupe photo sync inside `PhotocullGeRE.app` |
