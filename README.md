# GeRE-Studio 跨平台摄影选片与数字暗房工作站

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**GeRE-Studio**（原 `Photo-cull-GeRE`）是面向 **macOS Apple Silicon（M1–M4，`MLX Metal` + `PyObjC`）** 与 **Windows 11（`NVIDIA CUDA` + `Edge WebView2`）** 统一架构设计的本机摄影工作站。通过单端口本地网关，将 **本地技术筛选 + 视觉大模型审美细评**、**连拍与人眼焦点原生审片**、**WebGL2 60fps `RGBA16F` 浮点数字暗房编辑**，以及通过公开协议协同的独立光谱胶片暗房 **[GeRE-Film](https://github.com/Hastin-moe/GeRE-Film)** 整合在同一套零色偏中性灰界面中（`⌘1 / ⌘2 / ⌘3` 或 `Ctrl+1 / 2 / 3` 一键切换，两边状态实时保留）：

- **照片筛选与 DIT 入库**：先在本机离线完成焦点、运动模糊、曝光、人脸与闭眼检测（macOS 采用 Apple Vision ANE + 960px YuNet 混合回填；Windows 采用 ONNX Runtime CUDA 960px 并发池）及连拍/重拍分组，按 5,408 张实拍标定的「人眼锐度精彩帧权重」挑出最佳帧。入围照片可进一步交给 **Claude、ChatGPT、Gemini、Grok、DeepSeek** 或任意 OpenAI 兼容视觉模型（通义千问、Kimi、本地 Ollama 等）进行 **10 分制审美细评**（本地技术分最高 6 分，6 分以上由 AI 评定），自动折算星级与色标写入 Lightroom Classic / Capture One 兼容的 XMP。
- **实时浮点数字暗房编辑**：基于 **WebGL2 `RGBA16F` 线性 ProPhoto RGB 着色器**实现 `~1.2 ms` 滑块实时响应，支持 18% 标准中性灰背景（`B`）、高光/暗部裁切斑马纹（`J`）、**实时 sRGB 色域超限警告（`G`）**、曲线/直方图/波形图监看、内置 39 款富士 GFX 与徕卡 Look `.cube` 3D LUT 实时小样预览，以及 Metal / NVRTC 融合 CUDA 全分辨率分条导出（JPEG / 16-bit TIFF）。
- **独立光谱胶片暗房协同（`GeRE-Film`，GPLv3）**：独立进程运行的物理光谱胶片工作站（基于 [spektrafilm](https://github.com/andreavolpato/spektrafilm)），既可完全独立自启动（含 Modern 快冲、Classic 13 种真实胶片画幅装卷裁切与统一冲洗、4 条均分看片台），也可通过公开 `Protocol v1.1+` 接收主程序一键送入的精选卷轴（`⌘F`）。

**界面与文档语言**：**简体中文、繁體中文、English、日本語、한국어** 五种语言完整覆盖（1,114 条界面词条逐一校验，右上角一键切换，所有生成的报告与整理输出目录名均跟随所选语言）。

**安全保证**
- **原图像素永远不会被修改**：RAW 星级写入同名 `.xmp` 边车文件；JPEG 仅更新元数据段并逐字节校验图像数据，任何不一致立即放弃写入；首次修改第三方 XMP 前自动备份 `.xmp.cull-bak`。
- **相机存储卡（`DCIM`）100% 零写入保护**：直插 SD / CFexpress 卡审片时，报告与编辑记录自动重定向至本机 `~/.photo-cull-gere/card-reports/`，绝不向存储卡写入任何字节；伴随视频（`.MOV / .MP4 / .BRAW / .R3D`）整理时在 macOS 通过 APFS `clonefile` 零额外空间归档至 `VIDEO/`。
- **安全删除与复制优先**：「删除」仅移入系统废纸篓/回收站可随时恢复；整理输出默认为「复制」，不动原片目录。

---

## 致敬与架构演进：站在 `Photo-cull-RE` 的肩膀上

**`GeRE-Studio` 是 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 在异构硬件加速（Apple Silicon 统一内存与 NVIDIA CUDA）方向上的并行架构演进。** 我们完整继承并致敬 `Photo-cull-RE` 确立的 10 分制筛选标准、5,408 帧人眼阈值标定（`eye_warn = 0.56`）、`Let's start` 与弹性流式卡片交互、五语本地化规范、线性 ProPhoto 色彩管线与 GPLv3 插件隔离边界，并在底层执行引擎上完成了硬件级重构：

| 子系统 | `Photo-cull-RE` 基线 | `GeRE-Studio`（macOS Metal + Windows CUDA）升级 | 实测验证收益 |
| :--- | :--- | :--- | :--- |
| **异构硬件调度** | Python 3.9 固定 CPU 池 | CPython 3.13 + 自适应硬件分档（Mac `S0–S3` P/E 核 QoS + `vm_pressure`；Win `W0–W3` 大小核掩码 + 显存感知） | 整卡选片提速 **`2.17×–2.68×`**，8GB M1 `S0` 锁频提速 **`2.26×`**，内存降低 **`29%–40%`** |
| **高速解码与对焦分析** | 全尺寸 PIL 解码 + 64 格循环拉普拉斯 | `libjpeg-turbo` DCT / Quartz ImageIO 定长解码 + 单次全帧向量化 `cv2.Laplacian` + 960px 并发人脸检测 | 索尼 α1 II 196×50MP `.ARW` **`9.07 s`（`21.6 张/秒`）**；Win i9+RTX 4090 913 张原片 **`31.46 s`（`29.0 张/秒`）** |
| **网关与原生审片台** | 双端口服务 + 嵌套 `iframe` | 单端口统一本地网关 + 零色偏 CIE $L^*$ 暗房 + 原生 DOM 审片（`Space` 直达检测人眼 100% 放大，`C` 2–4 张连拍同步缩放比对） | 零 iframe 额外开销，秒级键盘审片与对焦核验 |
| **浮点暗房与 GPU 导出** | 拖动滑块走 CPU 渲染（`35.2 ms`） | WebGL2 `RGBA16F` 实时着色器（**`~1.2 ms`**）+ LRU `0.10 ms` 切图 + Mac MLX Metal / Win 融合 NVRTC CUDA 全尺寸导出 | 滑块提速 **`~29×`**；徕卡 60.4MP `.DNG` CUDA 导出 **`102.4 ms`**（`PSNR 107.1 dB`），Metal 导出 **`718.5 ms`** |
| **独立胶片暗房 (`GeRE-Film`)** | 手工注册 `.venv`、串行冲印 | 独立 `GeRE-Film` 2.0（`<50ms` 极速自启动、Metal+CUDA 统一 HAL、Classic 13 画幅、4 条看片台、3 阶段并发冲印罐） | 冷启动提速 **`200.8×`**，50MP RAW 胶片彩噪降低 **`-68.2%`** |

---

## 下载与快速安装（macOS Apple Silicon `Pre-A-GeRE-G2`）

前往本仓库 **GitHub Releases (`Pre-A-GeRE-G2`)** 下载：

1. **完整即用包（推荐）** `PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip`：内含主程序 `PhotocullGeRE.app` + 独立胶片暗房应用（内置 Python 3.13、`spektrafilm`、MLX Metal、`lensfun`），拖入 `/Applications` 即用。
2. **轻量包** `PhotocullGeRE-Pre-A-G2-Lite-macOS-arm64.zip`：含主程序 `PhotocullGeRE.app` 与环境检查脚本，体积更小。

首次打开未签名测试包前，请在终端执行一次放行命令：
```bash
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app
```

> Windows 11 + NVIDIA CUDA 版本的详细硬件基准、架构映射与部署指南请见 **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)**。

---

## GeRE-Studio 家族仓库与文档索引

| 仓库 | 定位说明 | 可见性 | 许可协议 |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** *(本仓库)* | **跨平台（macOS + Windows）统一文档、架构白皮书与发布总枢纽** | Public | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | 主程序统一跨平台私有核心源码仓 | Private | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win) | Windows 11 + NVIDIA CUDA 专项文档、多机身基准测试与过渡发布仓 | Public | 专有许可 |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows 过渡期私有适配源码仓（逐步并入 `GeRE-Studio-Core`） | Private | 专有许可 |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | 独立自启动物理光谱胶片暗房工作站（Modern + Classic 13 画幅 + 4 条看片台） | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | 早期插件模式公开历史归档仓（原 `Photo-cull-GeRE-film`） | Public | **GPL-3.0-or-later** |

- [仓库说明](仓库说明.md) · [系统架构白皮书 (`ARCHITECTURE.md`)](ARCHITECTURE.md) · [更新日志 (`CHANGELOG.md`)](CHANGELOG.md) · [Pre-A 发布说明 (`docs/RELEASE-Pre-A.md`)](docs/RELEASE-Pre-A.md) · [胶片模块协议说明 (`docs/FILM_LAB_MODULE.md`)](docs/FILM_LAB_MODULE.md) · [工程记录 (`docs/WORKLOG.md`)](docs/WORKLOG.md)

## 许可证

`GeRE-Studio` 主程序为专有软件（`Copyright (c) 2026 Hastin-moe. All rights reserved.`，见 [LICENSE](LICENSE)）。配套胶片暗房（`GeRE-Film` / `GeRE-Film-Legacy`，底层光谱模型由 Andrea Volpato 的 [spektrafilm](https://github.com/andreavolpato/spektrafilm) 驱动）为完全独立的 **GNU GPL v3.0 or later** 开源程序，随分发包并列提供时严格遵循 GPLv3 聚合分发（Mere Aggregation）条款。
