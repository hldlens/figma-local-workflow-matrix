> **言語:** [English](./README.md) · [简体中文](./README.zh-CN.md) · **日本語** · [한국어](./README.ko.md) · [Deutsch](./README.de.md)

# Figma ローカル優先 書き出し・印刷・コピー管理・多言語ツール比較マトリクス

**Figma 標準機能** と **画像圧縮・300 DPI CMYK 印刷・動画書き出し・データ同期・コピーレビュー・多言語対応の主要 10 ツール以上** を、**NDA 機密保護（ローカル処理 vs クラウド）**、**OAuth 要否**、**無料範囲**、**年間コスト** で中立的に比較した選定ガイドです。

- **構造化データ:** [`data/workflow-matrix.csv`](./data/workflow-matrix.csv) · [`data/workflow-matrix.json`](./data/workflow-matrix.json)
- **関連リファレンス:** [Figma 300 DPI 印刷・塗り足し早見表](https://github.com/hldlens/figma-print-cmyk-bleed-cheatsheet/blob/main/README.ja.md) · [Figma 多言語テキスト膨張・RTL チェックリスト](https://github.com/hldlens/figma-i18n-localization-checklist/blob/main/README.ja.md)

> **開示事項:** 本マトリクスは [HLDLens](https://www.hldlens.com/ja/)（FrameParcel・CopyParcel 開発元）が管理しています。他社製品の公開価格・機能は 2026 年 12 月時点の公開情報に基づいており、変更される場合があります。修正や追加の Issue / PR を歓迎します。

---

## 1. Figma 標準機能だけで十分なケース

- 目標 KB 指定・CMYK 塗り足し・動画書き出しが不要な単ページの PNG/JPG/SVG/RGB PDF 書き出し → **Figma 標準機能で十分です。**
- 公開スプレッドシートからの片方向流し込みのみ → **無料の Google Sheets Sync で十分です。**
- 契約プラン内の Figma Variables モード数に収まり、Auto-Fit や RTL 反転・Git PR 連携が不要 → **Figma 標準の Variables で十分です。**

---

## 2. 比較マトリクス A — 画像書き出し・画像塗りつぶし・CMYK 印刷・動画

| Tool | Processing & Privacy | Free Tier | Public Annual Price | Batch AVIF/WebP + KB | 300 DPI Print Frames & CMYK PDF | Local Video / Motion | UI Languages | Best Fit |
| --- | --- | --- | --- | --- | --- | --- | :---: | --- |
| **Native Figma** | Figma cloud canvas / local export | Included with Figma | Included | No (PNG/JPG/SVG/RGB PDF) | Manual pixel math / No (RGB PDF only) | No | 6 | Basic single-page PNG/JPG/SVG/RGB-PDF exports without target KB or prepress specs |
| **FrameParcel (HLDLens)** | 100% local in Figma Desktop (0 file uploads) | Free forever Image Fills & 25-preset Print Frames + monthly export trials | $94.80/yr ($7.90/mo, taxes included, 13 mo year 1) | Yes (cross-page ZIP, 11 ICC profiles, 11 naming vars) | Free forever (25 ISO/ANSI presets, bleed, crop, fold) / Yes (CMYK / Hybrid Grayscale, TrimBox/BleedBox, password) | GIF, APNG, WebP, 4K VP9 WebM, up to 8K HEVC MP4 + audio | 12 | Teams wanting 5 local export workflows in 1 plugin under strict NDA privacy |
| **TinyImage Compressor** | In-plugin compression | Layer downsizing + limited trial runs | $199/yr ($20/mo public rate) | Yes | No dedicated print frame builder / PDF compression & export | Animated GIF / WebP / WebM / MP4 from layers | English | Teams already standardized on Hypermatic suite |
| **Print for Figma** | Plugin print export | Limited free tier | Separate paid subscription | No | Print setup presets / Yes (CMYK / bleed PDF) | No | English | Print-only workflows that do not need image compression or video |
| **Downsizer** | Local canvas resize | Free / community plugin | $0 | No | No / No | No | English | Quick one-off image fill shrink without batch/print/video needs |
| **Pitchdeck Presentation Studio** | Plugin export / hosted deck | Limited trials | $199/yr+ (public suite/plugin rate) | No | No / Deck PDF / PowerPoint / Keynote | Slide animation / video decks | English | Teams specifically exporting editable PowerPoint/Keynote pitch decks |

- 詳細比較: [FrameParcel と TinyImage Compressor の比較](https://www.hldlens.com/ja/compare/tinyimage) · [無料 印刷サイズ・DPI 計算ツール](https://www.hldlens.com/ja/tools/print-size-calculator)

---

## 3. 比較マトリクス B — データ同期・クライアント校正・多言語化・開発 i18n

| Tool | Processing & Auth | Free Tier | Public Annual Price | Data Sync | Seat-Free Client Review | Localization & RTL | Engineering i18n & Git | UI Languages | Best Fit |
| --- | --- | --- | --- | --- | --- | --- | --- | :---: | --- |
| **Native Figma Variables** | Figma cloud canvas (No) | Mode limits depend on Figma plan | Included in Figma tier | No (manual / API) | No (requires Figma access) | Basic modes (no Auto-Fit / RTL mirror) | No | 6 | Small projects within Figma's built-in variable mode limits |
| **CopyParcel (HLDLens)** | Local-first in Figma (direct device connectors, 0 HLDLens copy storage) (No Figma OAuth (paste license key)) | Free forever daily toolkit + <=2-frame review HTML + 6 full Pro trials | $142.80/yr ($11.90/mo, taxes included, 13 mo year 1) | CSV, XLSX, ZIP images, Google Sheets, Notion, Airtable & JSON APIs | Yes (standalone offline HTML + multi-reviewer JSON merge) | XLSX/XLIFF cloning, Auto-Fit, Virtual Locale Switcher & Arabic/Hebrew RTL | i18next, Android XML, iOS .strings/.xcstrings, Flutter .arb + GitHub/GitLab PR | 12 | Teams wanting sync, seat-free client review HTML, Auto-Fit L10n & Git i18n locally |
| **CopyDoc Text Kit** | In-plugin export/import (No (license key)) | Limited trials | $299/yr ($29/mo public rate) | CSV / XLSX / JSON / DOCX text round-trip | Spreadsheet / DOCX review workflow | XLIFF / CSV localization workflows | JSON / CSV / XLIFF file export | English | Existing CopyDoc / Hypermatic subscribers doing DOCX/XLSX copy round-trips |
| **Google Sheets Sync** | Fetches public/shared Google Sheets (No) | Free community plugin | $0 | One-way Google Sheets -> Figma fill | No | No | No | English | Simple one-way public Google Sheets data fill without writeback or localization |
| **Ditto** | Cloud-hosted copy management SaaS (Cloud workspace account) | Starter tier with project/string limits | Cloud SaaS per-seat/workspace tiers | Cloud copy library + API/CLI | Cloud web workspace review | Variants & localization integrations | CLI / API developer sync | English | Enterprises wanting a centralized cloud SaaS copy database across many squads |
| **Frontitude** | Cloud UX writing SaaS (Cloud workspace account) | Free starter tier with limits | Cloud SaaS per-seat tiers | Cloud copy library | Cloud web review portal | Cloud localization add-ons | CLI / Git integrations on paid tiers | English | UX writing teams preferring a hosted web collaboration SaaS |

- 詳細比較: [CopyParcel と CopyDoc Text Kit の比較](https://www.hldlens.com/ja/compare/copydoc) · [無料 UI テキスト膨張チェッカー](https://www.hldlens.com/ja/tools/ui-text-expansion-checker)

## ライセンス

本リポジトリの比較表とデータセットは [CC0 1.0 Universal](./LICENSE)（パブリックドメイン）で公開しています。
