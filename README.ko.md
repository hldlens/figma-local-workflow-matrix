> **언어:** [English](./README.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · **한국어** · [Deutsch](./README.de.md)

# Figma 로컬 우선 내보내기·인쇄·카피 협업·현지화 플러그인 비교 매트릭스

**Figma 기본 기능**과 **이미지 압축·300 DPI CMYK 인쇄·비디오 내보내기·데이터 동기화·카피 검수·다국어 현지화 주요 10개 이상 도구**를 **NDA 보안(로컬 처리 vs 클라우드 SaaS)**, **OAuth 필요 여부**, **무료 범위**, **연간 시트 비용** 기준으로 객관적으로 비교한 선택 가이드입니다.

- **구조화 데이터:** [`data/workflow-matrix.csv`](./data/workflow-matrix.csv) · [`data/workflow-matrix.json`](./data/workflow-matrix.json)
- **관련 오픈 레퍼런스:** [Figma 300 DPI 인쇄·도련 치트시트](https://github.com/hldlens/figma-print-cmyk-bleed-cheatsheet/blob/main/README.ko.md) · [Figma 다국어 텍스트 팽창·RTL 체크리스트](https://github.com/hldlens/figma-i18n-localization-checklist/blob/main/README.ko.md)

> **안내:** 이 매트릭스는 [HLDLens](https://www.hldlens.com/ko/)(FrameParcel 및 CopyParcel 개발사)가 유지 관리합니다. 타사 도구의 요금과 기능은 2026년 12월 공개 정보를 기준으로 하며 변경될 수 있습니다. 수정이나 추가 제안을 위한 Issue/PR을 환영합니다.

---

## 1. Figma 기본 기능만으로 충분한 경우

- 목표 KB 제한, CMYK 도련 PDF, 영상 인코딩이 필요 없는 단일 페이지 PNG/JPG/SVG/RGB PDF 내보내기 → **Figma 기본 기능으로 충분합니다.**
- 공개 Google 시트에서 단방향 채우기만 필요한 경우 → **무료 Google Sheets Sync로 충분합니다.**
- Figma 기본 Variables 모드 한도 내에서 단순 다국어 전환만 필요한 경우 → **Figma 기본 Variables로 충분합니다.**

---

## 2. 비교 매트릭스 A — 이미지 내보내기·채우기 최적화·CMYK 인쇄·비디오

| Tool | Processing & Privacy | Free Tier | Public Annual Price | Batch AVIF/WebP + KB | 300 DPI Print Frames & CMYK PDF | Local Video / Motion | UI Languages | Best Fit |
| --- | --- | --- | --- | --- | --- | --- | :---: | --- |
| **Native Figma** | Figma cloud canvas / local export | Included with Figma | Included | No (PNG/JPG/SVG/RGB PDF) | Manual pixel math / No (RGB PDF only) | No | 6 | Basic single-page PNG/JPG/SVG/RGB-PDF exports without target KB or prepress specs |
| **FrameParcel (HLDLens)** | 100% local in Figma Desktop (0 file uploads) | Free forever Image Fills & 25-preset Print Frames + monthly export trials | $94.80/yr ($7.90/mo, taxes included, 13 mo year 1) | Yes (cross-page ZIP, 11 ICC profiles, 11 naming vars) | Free forever (25 ISO/ANSI presets, bleed, crop, fold) / Yes (CMYK / Hybrid Grayscale, TrimBox/BleedBox, password) | GIF, APNG, WebP, 4K VP9 WebM, up to 8K HEVC MP4 + audio | 12 | Teams wanting 5 local export workflows in 1 plugin under strict NDA privacy |
| **TinyImage Compressor** | In-plugin compression | Layer downsizing + limited trial runs | $199/yr ($20/mo public rate) | Yes | No dedicated print frame builder / PDF compression & export | Animated GIF / WebP / WebM / MP4 from layers | English | Teams already standardized on Hypermatic suite |
| **Print for Figma** | Plugin print export | Limited free tier | Separate paid subscription | No | Print setup presets / Yes (CMYK / bleed PDF) | No | English | Print-only workflows that do not need image compression or video |
| **Downsizer** | Local canvas resize | Free / community plugin | $0 | No | No / No | No | English | Quick one-off image fill shrink without batch/print/video needs |
| **Pitchdeck Presentation Studio** | Plugin export / hosted deck | Limited trials | $199/yr+ (public suite/plugin rate) | No | No / Deck PDF / PowerPoint / Keynote | Slide animation / video decks | English | Teams specifically exporting editable PowerPoint/Keynote pitch decks |

- 상세 비교: [FrameParcel vs TinyImage Compressor](https://www.hldlens.com/ko/compare/tinyimage) · [무료 인쇄 크기·DPI 계산기](https://www.hldlens.com/ko/tools/print-size-calculator)

---

## 3. 비교 매트릭스 B — 데이터 동기화·클라이언트 카피 검수·다국어·개발 i18n

| Tool | Processing & Auth | Free Tier | Public Annual Price | Data Sync | Seat-Free Client Review | Localization & RTL | Engineering i18n & Git | UI Languages | Best Fit |
| --- | --- | --- | --- | --- | --- | --- | --- | :---: | --- |
| **Native Figma Variables** | Figma cloud canvas (No) | Mode limits depend on Figma plan | Included in Figma tier | No (manual / API) | No (requires Figma access) | Basic modes (no Auto-Fit / RTL mirror) | No | 6 | Small projects within Figma's built-in variable mode limits |
| **CopyParcel (HLDLens)** | Local-first in Figma (direct device connectors, 0 HLDLens copy storage) (No Figma OAuth (paste license key)) | Free forever daily toolkit + <=2-frame review HTML + 6 full Pro trials | $142.80/yr ($11.90/mo, taxes included, 13 mo year 1) | CSV, XLSX, ZIP images, Google Sheets, Notion, Airtable & JSON APIs | Yes (standalone offline HTML + multi-reviewer JSON merge) | XLSX/XLIFF cloning, Auto-Fit, Virtual Locale Switcher & Arabic/Hebrew RTL | i18next, Android XML, iOS .strings/.xcstrings, Flutter .arb + GitHub/GitLab PR | 12 | Teams wanting sync, seat-free client review HTML, Auto-Fit L10n & Git i18n locally |
| **CopyDoc Text Kit** | In-plugin export/import (No (license key)) | Limited trials | $299/yr ($29/mo public rate) | CSV / XLSX / JSON / DOCX text round-trip | Spreadsheet / DOCX review workflow | XLIFF / CSV localization workflows | JSON / CSV / XLIFF file export | English | Existing CopyDoc / Hypermatic subscribers doing DOCX/XLSX copy round-trips |
| **Google Sheets Sync** | Fetches public/shared Google Sheets (No) | Free community plugin | $0 | One-way Google Sheets -> Figma fill | No | No | No | English | Simple one-way public Google Sheets data fill without writeback or localization |
| **Ditto** | Cloud-hosted copy management SaaS (Cloud workspace account) | Starter tier with project/string limits | Cloud SaaS per-seat/workspace tiers | Cloud copy library + API/CLI | Cloud web workspace review | Variants & localization integrations | CLI / API developer sync | English | Enterprises wanting a centralized cloud SaaS copy database across many squads |
| **Frontitude** | Cloud UX writing SaaS (Cloud workspace account) | Free starter tier with limits | Cloud SaaS per-seat tiers | Cloud copy library | Cloud web review portal | Cloud localization add-ons | CLI / Git integrations on paid tiers | English | UX writing teams preferring a hosted web collaboration SaaS |

- 상세 비교: [CopyParcel vs CopyDoc Text Kit](https://www.hldlens.com/ko/compare/copydoc) · [무료 UI 텍스트 팽창 검사기](https://www.hldlens.com/ko/tools/ui-text-expansion-checker)

## 라이선스

이 저장소의 비교표와 데이터셋은 [CC0 1.0 Universal](./LICENSE) 퍼블릭 도메인으로 제공됩니다.
