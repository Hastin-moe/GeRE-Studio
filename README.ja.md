# GeRE-Studio — クロスプラットフォーム AI 写真セレクト＆デジタル暗室スタジオ

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語** · [한국어](README.ko.md)

**GeRE-Studio**（旧 `Photo-cull-GeRE`）は、**macOS Apple Silicon（M1–M4、`MLX Metal` + `PyObjC`）** と **Windows 11（`NVIDIA CUDA` + `Edge WebView2`）** を単一アーキテクチャで統合したローカル完結型の写真ワークステーションです。単一ポートのローカルゲートウェイ上で、**ローカル技術判定＋視覚 LLM 審美評価**、**連写＆瞳ピントネイティブ検品**、**WebGL2 60fps `RGBA16F` デジタル暗室編集**、および公開プロトコルで連携する独立型・分光フィルム暗室 **[GeRE-Film](https://github.com/Hastin-moe/GeRE-Film)** を無彩色ニュートラルグレーの統合画面（`⌘1 / ⌘2 / ⌘3`）にまとめています：

- **AI 写真セレクト＆DIT 取り込み**：ピント・ブレ・露出・顔と目つぶり検出、連写グルーピングをローカル実行し、5,408 枚の実写で較正した瞳シャープネス重みでベストカットを選出。さらに **Claude、ChatGPT、Gemini、Grok、DeepSeek** やローカル Ollama 等で **10 点満点の審美評価**を行い、Lightroom Classic / Capture One 互換の XMP 星評価・カラーラベルを書き出します。
- **WebGL2 `RGBA16F` リアルタイム暗室編集**：リニア ProPhoto RGB シェーダーによりスライダー応答 **`~1.2 ms`** を実現。18% グレー背景（`B`）、白飛び・黒つぶれゼブラ（`J`）、**リアルタイム sRGB 色域外警告（`G`）**、内蔵 39 種 `.cube` 3D LUT（Fujifilm GFX / Leica Look）ライブサムネイル、Metal / 融合 NVRTC CUDA フル解像度書き出しに対応。
- **独立分光フィルム暗室との連携（`GeRE-Film`、GPLv3）**：[spektrafilm](https://github.com/andreavolpato/spektrafilm) ベースの独立アプリとして単体起動（Modern / Classic 13 画角 / 4 列ライトテーブル）でき、`Protocol v1.1+` 経由でセレクト写真を一括送信（`⌘F`）することも可能です。

**5 言語完全対応**：**简体中文・繁體中文・English・日本語・한국어**（UI 1,114 項目検証済、出力フォルダ名も選択言語に自動追従）。

**安全設計**
- **元画像のピクセルは一切変更しません**：RAW は `.xmp` サイドカー、JPEG はメタデータ領域のみ更新しピクセルをバイト単位で照合。既存の他社 XMP 初回更新時は `.xmp.cull-bak` を自動退避します。
- **メモリーカード（`DCIM`）100% ゼロ書き込み保護**：カード直挿し時はレポート・編集記録をローカル `~/.photo-cull-gere/card-reports/` へ自動退避し、カードへは 1 バイトも書き込みません。

---

## `Photo-cull-RE` への敬意と主な進化点

`GeRE-Studio` は [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) の設計思想と安全基準を継承しつつ、Apple Silicon と NVIDIA CUDA 向けに実行エンジンを再設計しました：
- **ローカルセレクト `2.17×–2.68×` 高速化**：Sony α1 II 196×50.2MP `.ARW` を **`9.07 s`（`21.6 枚/秒`）**、Windows i9+RTX 4090 で 913 枚を **`31.46 s`（`29.0 枚/秒`）** で処理。
- **暗室スライダー応答 `~29×` 高速化（`~1.2 ms`）**：Leica 60.4MP `.DNG` 融合 CUDA 書き出し **`102.4 ms`**（`PSNR 107.1 dB`）、Apple Metal **`718.5 ms`**。

---

## ダウンロードと導入（macOS Apple Silicon `Pre-A-GeRE-G2`）

**GitHub Releases (`Pre-A-GeRE-G2`)** から `PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip` を取得し、`/Applications` に配置後、初回のみ以下を実行してください：
```bash
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app
```

> Windows 11 + NVIDIA CUDA 版の詳細は **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)** をご覧ください。

---

## GeRE-Studio ファミリーリポジトリ

| リポジトリ | 役割 | 公開区分 | ライセンス |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** *(本リポジトリ)* | **クロスプラットフォーム統合ハブ・設計白書・リリース** | Public | プロプライエタリ |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | 本体統合コア非公開ソース | Private | プロプライエタリ |
| [`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win) | Windows 11 + NVIDIA CUDA ドキュメント・実機ベンチマーク・移行期リリース | Public | プロプライエタリ |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows 移行期非公開コアソース | Private | プロプライエタリ |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | 独立起動・物理分光フィルム暗室スタジオ（Modern + Classic 13画角 + 4列ライトテーブル） | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | 旧プラグイン公開アーカイブ（旧 `Photo-cull-GeRE-film`） | Public | **GPL-3.0-or-later** |

- [リポジトリ案内 (`仓库说明.md`)](仓库说明.md) · [設計白書 (`ARCHITECTURE.md`)](ARCHITECTURE.md) · [変更履歴 (`CHANGELOG.md`)](CHANGELOG.md) · [Pre-A 案内 (`docs/RELEASE-Pre-A.md`)](docs/RELEASE-Pre-A.md) · [フィルム連携仕様 (`docs/FILM_LAB_MODULE.md`)](docs/FILM_LAB_MODULE.md)

## ライセンス

`GeRE-Studio` 本体はプロプライエタリソフトウェアです（`Copyright (c) 2026 Hastin-moe. All rights reserved.`、[LICENSE](LICENSE)）。フィルム暗室（`GeRE-Film` / `GeRE-Film-Legacy`、[spektrafilm](https://github.com/andreavolpato/spektrafilm) 使用）は独立した **GNU GPL v3.0 or later** プログラムです。
