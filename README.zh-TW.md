# GeRE-Studio 跨平台攝影選片與數位暗房工作站

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**GeRE-Studio**（原 `Photo-cull-GeRE`）是面向 **macOS Apple Silicon（M1–M4，`MLX Metal` + `PyObjC`）** 與 **Windows 11（`NVIDIA CUDA` + `Edge WebView2`）** 統一架構設計的本機攝影工作站。透過單一連接埠本機閘道器，將 **本機技術篩選 + 視覺大模型審美細評**、**連拍與人眼焦點原生審片**、**WebGL2 60fps `RGBA16F` 浮點數位暗房編輯**，以及透過公開協定協同的獨立光譜膠片暗房 **[GeRE-Film](https://github.com/Hastin-moe/GeRE-Film)** 整合在同一套零色偏中性灰介面中（`⌘1 / ⌘2 / ⌘3` 或 `Ctrl+1 / 2 / 3` 一鍵切換，狀態即時保留）：

- **照片篩選與 DIT 入庫**：先在本機離線完成對焦、模糊、曝光、人臉與閉眼偵測，以及連拍/重拍分組，依 5,408 張實拍標定的「人眼銳利度精彩格權重」挑出最佳格；入圍照片可再交由 **Claude、ChatGPT、Gemini、Grok、DeepSeek** 或任意 OpenAI 相容視覺模型（本地 Ollama 等）進行 **10 分制審美細評**，自動換算星級與色標寫入 Lightroom Classic / Capture One 相容的 XMP。
- **即時浮點數位暗房編輯**：基於 **WebGL2 `RGBA16F` 線性 ProPhoto RGB 著色器**達成 `~1.2 ms` 滑桿即時反應，支援 18% 標準中性灰背景（`B`）、裁切斑馬紋（`J`）、**即時 sRGB 色域超限警告（`G`）**、內建 39 款富士 GFX 與徠卡 Look `.cube` 3D LUT 即時小樣，以及 Metal / NVRTC 融合 CUDA 全解析度匯出（JPEG / 16-bit TIFF）。
- **獨立光譜膠片暗房協同（`GeRE-Film`，GPLv3）**：獨立程序運作的物理光譜膠片工作站（基於 [spektrafilm](https://github.com/andreavolpato/spektrafilm)），包含 Modern 快沖、Classic 13 種真實膠片畫幅裝卷裁切與統一沖洗、4 條均分看片台，亦可透過 `Protocol v1.1+` 接收主程式一鍵送入的精選卷軸（`⌘F`）。

**介面與文件語言**：完整支援 **简体中文、繁體中文、English、日本語、한국어** 五種語言（1,114 條詞條逐一校驗，右上角即時切換，所有產生的報告與整理資料夾名稱皆跟隨所選語言）。

**安全保證**
- **原圖像素永遠不會被修改**：RAW 星級寫入 `.xmp` 邊車檔；JPEG 僅更新中繼資料並逐位元組核對影像資料；首次修改第三方 XMP 前自動備份 `.xmp.cull-bak`。
- **相機記憶卡（`DCIM`）100% 零寫入保護**：直插記憶卡審片時，報告與編輯記錄自動重新導向至 `~/.photo-cull-gere/card-reports/`，絕不寫入記憶卡；伴隨影片（`.MOV / .MP4 / .BRAW / .R3D`）整理時自動歸檔至 `VIDEO/`。
- **安全刪除與複製優先**：「刪除」僅移至垃圾桶/資源回收筒可隨時還原；整理輸出預設為「複製」。

---

## 致敬與架構演進：承襲自 `Photo-cull-RE`

`GeRE-Studio` 致敬並承襲 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 的 10 分制篩選方法論、五語本地化與檔案安全規範，針對 Apple Silicon 統一記憶體與 Windows NVIDIA CUDA 進行底層加速重構：
- **整卡選片提速 `2.17×–2.68×`**：索尼 α1 II 196×50MP `.ARW` 僅需 **`9.07 s`（`21.6 張/秒`）**；Windows i9 + RTX 4090 處理 913 張多機身原片僅 **`31.46 s`（`29.0 張/秒`）**。
- **暗房滑桿延遲 `35.2 ms → ~1.2 ms`（`~29×`）**：徠卡 60.4MP `.DNG` 全尺寸融合 CUDA 匯出 **`102.4 ms`**（`PSNR 107.1 dB`），Apple Metal 匯出 **`718.5 ms`**。

---

## 下載與快速安裝（macOS Apple Silicon `Pre-A-GeRE-G2`）

前往 **GitHub Releases (`Pre-A-GeRE-G2`)** 下載 `PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip`（含主程式與獨立膠片暗房）或 `Lite` 包，拖入 `/Applications` 後執行一次放行命令即可使用：
```bash
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app
```

> Windows 11 + NVIDIA CUDA 版本的詳細硬體基準與架構說明請見 **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)**。

---

## GeRE-Studio 家族倉庫與文件導覽

| 倉庫 | 定位說明 | 可見性 | 授權條款 |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** *(本倉庫)* | **跨平台（macOS + Windows）統一文件、架構白皮書與發佈總樞紐** | Public | 專有授權 |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | 主程式統一跨平台私有核心原始碼倉 | Private | 專有授權 |
| [`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win) | Windows 11 + NVIDIA CUDA 專項文件、多機身基準測試與過渡發佈倉 | Public | 專有授權 |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows 過渡期私有適配原始碼倉（逐步併入 `GeRE-Studio-Core`） | Private | 專有授權 |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | 獨立自啟動物理光譜膠片暗房工作站（Modern + Classic 13 畫幅 + 4 條看片台） | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | 早期外掛模式公開歷史封存倉（原 `Photo-cull-GeRE-film`） | Public | **GPL-3.0-or-later** |

- [倉庫說明](仓库说明.md) · [系統架構白皮書 (`ARCHITECTURE.md`)](ARCHITECTURE.md) · [更新日誌 (`CHANGELOG.md`)](CHANGELOG.md) · [Pre-A 發佈說明 (`docs/RELEASE-Pre-A.md`)](docs/RELEASE-Pre-A.md) · [膠片模組協定 (`docs/FILM_LAB_MODULE.md`)](docs/FILM_LAB_MODULE.md) · [工程記錄 (`docs/WORKLOG.md`)](docs/WORKLOG.md)

## 授權條款

`GeRE-Studio` 主程式為專有軟體（`Copyright (c) 2026 Hastin-moe. All rights reserved.`，見 [LICENSE](LICENSE)）。獨立膠片暗房（`GeRE-Film` / `GeRE-Film-Legacy`，基於 [spektrafilm](https://github.com/andreavolpato/spektrafilm)）以 **GNU GPL v3.0 or later** 獨立授權並嚴格保持程序隔離。
