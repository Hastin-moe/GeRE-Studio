# PhotocullGeRE Pre-A (G2) · Beta Tester Guide

Thank you for testing **`PhotocullGeRE`**! It runs locally on your Apple Silicon Mac to automatically detect soft focus, closed eyes, and duplicate bursts, surface top picks, organize folders, write Lightroom-compatible XMP star ratings, edit in real time on Metal/WebGL2, and optionally hand off photos to the standalone GPLv3 **Film Lab (`PhotoCullFilm.app`)**.

This is a **Pre-A test build** (no activation passcode required). Please read the three safety notes below first.

---

## Three Safety Notes First

1. **Test on a copy of your photos first** rather than your sole original backup. Organize defaults to **Copy**, not Move.
2. **Avoid working directly on camera memory cards (`DCIM`)** as your primary workflow — even though `PhotocullGeRE` enforces 100% zero-write protection on `DCIM` paths, copying cards to local storage first is always safer and faster.
3. **Send diagnostics, not personal keys**: Logs in `~/.photo-cull-gere/logs/` contain filenames, scores, and timings only — **zero photos and zero API keys**.

---

## System Requirements

- **Apple Silicon Mac** (M1 / M2 / M3 / M4 series). Intel Macs are not supported.
- **macOS 13+** (**macOS 14+** recommended for full Apple Vision ANE eye/animal detection).
- Works from **8 GB unified memory** (`S0` low-memory profile) up to **48 GB+ Max/Ultra** (`S3`).

---

## Installation (Choose Option A or Option B)

- **Option A · Full Bundle (`PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip`, Recommended)**:
  Unzip and drag **both** `PhotocullGeRE.app` and `PhotoCullFilm.app` into `/Applications` (or keep them side-by-side in the same folder). `PhotocullGeRE.app` will automatically detect `PhotoCullFilm.app` and show the **Film Lab** tab with zero CLI setup.
- **Option B · Lite Bundle (`PhotocullGeRE-Pre-A-G2-Lite-macOS-arm64.zip`)**:
  Unzip and drag `PhotocullGeRE.app` into `/Applications`. If you want Film Lab later, open `photo-cull-film-plugin-GPLv3/` and double-click `Install-Film-Env.command`.

### First-Launch Approval (Unsigned Build — One-Time Only)

After moving the app(s) into `/Applications`, open **Terminal** and run:

```bash
# Option A (both apps at once)
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app

# Option B (main app only)
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app
```

Or double-click each app once → click **Done** → open **System Settings → Privacy & Security** → click **Open Anyway**.

If anything fails to launch, double-click **`Check-Environment.command`** to generate a read-only diagnostic report in `~/.photo-cull-gere/logs/env-check/`.

---

## Suggested Test Checklist

| # | Area | What to Try |
| :-: | --- | --- |
| 1 | End-to-End Flow | Pick a photo folder on `Let's start` → run **Flow Cards** through to **Studio Review** |
| 2 | Culling Accuracy | Check if clearly blurry frames slipped into Picks, or sharp favorites were rejected |
| 3 | Eye-Focus Zoom | Press `Space` in Studio Review to jump 100% onto detected eyes (`focus_xy`); verify `eye_soft` flags |
| 4 | Burst Compare | Press `C` on a burst stack to compare 2–4 frames with synchronized zoom and pan |
| 5 | Organize & Video | Run **Organize (Copy)** with XMP ratings; verify folder structure and companion `VIDEO/` archiving |
| 6 | Darkroom Edit | Switch to **Edit (`⌘3`)**: test sliders (`~1 ms` WebGL2), `B` (18% gray), `J` (zebras), `G` (sRGB gamut), 3D LUTs, and export |
| 7 | Film Lab (Option A) | Click **Send to Film Lab** or open **Film Lab (`⌘2`)**: test presets, Grain Chroma Noise (`0%` default), Loupe View (`放大查看` / Loupe), and export |
| 8 | Large Batch | Test a 200–1,000 frame RAW/JPEG shoot and check responsiveness and memory stability |

---

## How to Report Feedback

Please include:
1. **What happened** (steps taken, expected vs actual behavior, screenshots if helpful).
2. **Mac model, unified memory, and macOS version** (Apple Menu → *About This Mac*).
3. **Camera model, file format (RAW/JPEG/HEIF), and approximate frame count**.
4. **Run logs** (optional, most helpful): Press `⌘⇧G` in Finder, go to `~/.photo-cull-gere/logs/runs/`, zip the affected session folder, and attach it.
