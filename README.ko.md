# GeRE-Studio — 크로스플랫폼 AI 사진 셀렉트 & 디지털 암실 스튜디오

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · **한국어**

**GeRE-Studio**(구 `Photo-cull-GeRE`)는 **macOS Apple Silicon(M1–M4, `MLX Metal` + `PyObjC`)** 과 **Windows 11(`NVIDIA CUDA` + `Edge WebView2`)** 을 단일 아키텍처로 통합한 로컬 사진 워크스테이션입니다. 단일 포트 로컬 게이트웨이를 통해 **로컬 기술 선별 + 비전 LLM 심미 평가**, **연사 및 눈 초점 네이티브 검수**, **WebGL2 60fps `RGBA16F` 디지털 암실 편집**, 그리고 공개 프로토콜로 연동되는 독립형 분광 필름 암실 **[GeRE-Film](https://github.com/Hastin-moe/GeRE-Film)** 을 무채색 뉴트럴 그레이 통합 화면(`⌘1 / ⌘2 / ⌘3`)에서 제공합니다:

- **AI 사진 셀렉트 & DIT 인제스트**: 초점·블러·노출·얼굴 및 눈감음 검출과 연사 그룹핑을 로컬에서 수행하고, 5,408장의 실사로 보정된 눈 선명도 가중치로 베스트 컷을 고릅니다. 선별된 사진은 **Claude, ChatGPT, Gemini, Grok, DeepSeek** 또는 로컬 Ollama 등으로 **10점 만점 심미 평가**를 거쳐 Lightroom Classic / Capture One 호환 XMP 별점·컬러 라벨로 기록됩니다.
- **WebGL2 `RGBA16F` 실시간 암실 편집**: 리니어 ProPhoto RGB 셰이더로 슬라이더 응답 **`~1.2 ms`** 를 달성하며, 18% 중성 회색 배경(`B`), 클리핑 지브라(`J`), **실시간 sRGB 색역 초과 경고(`G`)**, 내장 39종 `.cube` 3D LUT(Fujifilm GFX / Leica Look) 실시간 썸네일 및 Metal / 융합 NVRTC CUDA 풀 해상도 내보내기를 지원합니다.
- **독립 분광 필름 암실 연동 (`GeRE-Film`, GPLv3)**: [spektrafilm](https://github.com/andreavolpato/spektrafilm) 기반의 독립 실행 앱(Modern / Classic 13종 포맷 / 4줄 라이트테이블)으로 단독 구동되며, `Protocol v1.1+` 를 통해 셀렉트 사진을 원클릭 전송(`⌘F`)할 수 있습니다.

**5개 국어 완벽 지원**: **简体中文, 繁體中文, English, 日本語, 한국어**(UI 1,114개 문자열 검증 완료, 생성되는 리포트 및 정리 폴더명도 선택한 언어를 따름).

**안전 보장**
- **원본 이미지 픽셀은 절대 수정되지 않습니다**: RAW는 `.xmp` 사이드카에, JPEG는 메타데이터 세그먼트에만 기록 후 픽셀 바이트를 대조합니다. 타사 XMP 최초 수정 전 `.xmp.cull-bak` 백업을 자동 생성합니다.
- **카메라 메모리카드(`DCIM`) 100% 제로 쓰기 보호**: 메모리카드 직접 검수 시 리포트와 편집 기록을 로컬 `~/.photo-cull-gere/card-reports/` 로 리다이렉트하여 카드에 단 1바이트도 쓰지 않습니다.

---

## `Photo-cull-RE` 에 대한 경의 및 핵심 진화

`GeRE-Studio`는 [`Photo-cull-RE`](https://github.com/Hastin-moe/Photo-cull-RE) 의 워크플로우 철학과 안전 규격을 계승하면서 Apple Silicon 및 NVIDIA CUDA 하드웨어 가속 엔진으로 재설계되었습니다:
- **로컬 셀렉트 속도 `2.17×–2.68×` 향상**: Sony α1 II 196×50.2MP `.ARW` **`9.07 s`(`21.6장/초`)**, Windows i9+RTX 4090에서 913장 **`31.46 s`(`29.0장/초`)**.
- **암실 슬라이더 응답 `~29×` 향상(`~1.2 ms`)**: Leica 60.4MP `.DNG` 융합 CUDA 내보내기 **`102.4 ms`**(`PSNR 107.1 dB`), Apple Metal **`718.5 ms`**.

---

## 다운로드 및 빠른 설치 (macOS Apple Silicon `Pre-A-GeRE-G2`)

**GitHub Releases (`Pre-A-GeRE-G2`)** 에서 `PhotocullGeRE-Pre-A-G2-Full-macOS-arm64.zip` 을 받아 `/Applications` 에 넣은 뒤 최초 1회 아래 명령을 실행하세요:
```bash
xattr -dr com.apple.quarantine /Applications/PhotocullGeRE.app /Applications/PhotoCullFilm.app
```

> Windows 11 + NVIDIA CUDA 버전의 상세 벤치마크 및 가이드는 **[`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win)** 에서 확인할 수 있습니다.

---

## GeRE-Studio 패밀리 저장소

| 저장소 | 역할 | 공개 여부 | 라이선스 |
| :--- | :--- | :---: | :---: |
| **[`Hastin-moe/GeRE-Studio`](https://github.com/Hastin-moe/GeRE-Studio)** *(현재 저장소)* | **크로스플랫폼(macOS + Windows) 통합 허브, 아키텍처 백서 및 릴리스** | Public | 독점 라이선스 |
| [`Hastin-moe/GeRE-Studio-Core`](https://github.com/Hastin-moe/GeRE-Studio-Core) | 메인 앱 통합 비공개 코어 소스 | Private | 독점 라이선스 |
| [`Hastin-moe/GeRE-Studio-Win`](https://github.com/Hastin-moe/GeRE-Studio-Win) | Windows 11 + NVIDIA CUDA 문서, 멀티 카메라 벤치마크 및 전환기 릴리스 | Public | 독점 라이선스 |
| [`Hastin-moe/GeRE-Studio-Win-Core`](https://github.com/Hastin-moe/GeRE-Studio-Win-Core) | Windows 전환기 비공개 코어 소스 | Private | 독점 라이선스 |
| [`Hastin-moe/GeRE-Film`](https://github.com/Hastin-moe/GeRE-Film) | 독립 실행 물리 분광 필름 암실 스튜디오 (Modern + Classic 13포맷 + 4줄 라이트테이블) | Private | **GPL-3.0-or-later** |
| [`Hastin-moe/GeRE-Film-Legacy`](https://github.com/Hastin-moe/GeRE-Film-Legacy) | 구 플러그인 공개 아카이브(구 `Photo-cull-GeRE-film`) | Public | **GPL-3.0-or-later** |

- [저장소 안내 (`仓库说明.md`)](仓库说明.md) · [아키텍처 백서 (`ARCHITECTURE.md`)](ARCHITECTURE.md) · [변경 이력 (`CHANGELOG.md`)](CHANGELOG.md) · [Pre-A 안내 (`docs/RELEASE-Pre-A.md`)](docs/RELEASE-Pre-A.md) · [필름 연동 명세 (`docs/FILM_LAB_MODULE.md`)](docs/FILM_LAB_MODULE.md)

## 라이선스

`GeRE-Studio` 본체는 독점 소프트웨어입니다(`Copyright (c) 2026 Hastin-moe. All rights reserved.` — [LICENSE](LICENSE) 참조). 연동 필름 암실(`GeRE-Film` / `GeRE-Film-Legacy`, [spektrafilm](https://github.com/andreavolpato/spektrafilm) 기반)은 독립된 **GNU GPL v3.0 or later** 프로그램입니다.
