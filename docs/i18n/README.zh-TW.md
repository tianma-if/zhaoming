<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero-zh.png" alt="照命 (Zhaoming) — 傳統命理，現代介面" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/線上體驗-zhaoming.app-black" alt="線上體驗" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a> ·
  <a href="./README.de.md">Deutsch</a>
</p>

`照命` 是一個**純開源、無廣告**的現代化 AI 傳統命理排盤與分析系統。

我們致力於打破傳統算命網站充斥廣告、頁面嘈雜且帶有迷信色彩的現狀，以**克制的視覺語言、理性的資料推演與現代大型語言模型**，提供一個乾淨、現代的數位命理工作台。

線上存取：**[https://www.zhaoming.app](https://www.zhaoming.app)**

## 支援的命理門類

涵蓋以下數術門類的排盤與測算，均支援 AI 智慧串流解盤：

- **八字排盤**：四柱排盤、真太陽時修正、大運、十神、神煞與五行分析。
- **紫微斗數**：4×4 中空環形星盤繪製與宮位解析。
- **三式排盤**：奇門遁甲、太乙神數、大六壬。
- **六爻占卜**：起卦、裝卦與動爻解析。
- **梅花易數**：起卦、本互變卦、體用生剋與基礎斷語。
- **稱骨算命**：袁天罡稱骨斤兩計算與批註。

## 測算結果實拍

以下截圖均來自 [zhaoming.app](https://www.zhaoming.app) 線上環境，點擊圖片可檢視高清原圖。

### 紫微斗數

![紫微斗數 4×4 中空環形星盤](../screenshots/ziwei-chart.png)

### 八字排盤與 AI 解讀

| 四柱排盤與五行雷達圖 | AI 串流深度解盤報告 |
| :---: | :---: |
| ![八字排盤與五行雷達圖](../screenshots/bazi-chart.png) | ![AI 串流解讀報告](../screenshots/bazi-ai.png) |

### 三式排盤（奇門遁甲 · 太乙神數 · 大六壬）

| 奇門遁甲 · 九宮盤面 | 太乙神數 · 外十六宮 / 內九宮組合盤面 |
| :---: | :---: |
| ![奇門遁甲九宮盤面](../screenshots/qimen-chart.png) | ![太乙神數組合盤面](../screenshots/taiyi-chart.png) |

![大六壬十二地支與四課三傳](../screenshots/liuren-chart.png)

### 六爻占卜與梅花易數

| 六爻占卜 · 本卦 / 變卦與動爻解析 | 梅花易數 · 本互變卦與體用生剋 |
| :---: | :---: |
| ![六爻解卦結果](../screenshots/liuyao-chart.png) | ![梅花易數解卦結果](../screenshots/meihua-chart.png) |

### 袁天罡稱骨算命

![袁天罡稱骨結果](../screenshots/chenggu-chart.png)

## 開發者指南

<details>
<summary>技術棧與部署</summary>

- **框架**：`Next.js 16.2.6`（`App Router`）· `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **介面與表單**：`Tailwind CSS 4` · `shadcn/ui`（`new-york`）· `Radix UI` · `React Hook Form` + `Zod`
- **驗證與資料庫**：`Better Auth` · `Neon Postgres`
- **AI 能力**：`Vercel AI SDK 6` · `OpenAI-compatible Provider`（預設串接 `OpenRouter`）
- **排盤引擎**：`lunar-typescript` · `iztro`
- **線上部署**：`Vercel`（正式網域：[https://www.zhaoming.app](https://www.zhaoming.app)）

</details>

<details>
<summary>本地開發</summary>

專案統一使用 `Bun` 作為套件管理工具。

1. **設定環境變數**：複製 `.env.example` 為 `.env.local`，依註解填寫資料庫、Better Auth 與大型模型設定：
   ```bash
   cp .env.example .env.local
   ```
2. **安裝相依套件**：
   ```bash
   bun install
   ```
3. **初始化資料庫**：
   - 執行 `bunx better-auth migrate` 建立／遷移驗證資料表（若使用 Neon Auth 託管則於後台啟用即可）。
   - 依檔名編號順序執行 [db/migrations/](../../db/migrations/) 下的 SQL 遷移腳本。
4. **啟動開發伺服器**：
   ```bash
   bun run dev
   ```

預設存取位址為 `http://localhost:5555`（開發環境若誤用正式網域，驗證邏輯會優先回退至本地位址，避免 Google OAuth 出現 `Invalid origin`）。可使用 `bun run lint` 與 `bun run build` 進行檢查與建置。

</details>

<details>
<summary>目錄結構</summary>

```text
src/
  app/            # 路由頁面（marketing / auth / dashboard）與 API
  components/
    divination/   # 各門類排盤、分析卡片、測算表單等業務元件
    layout/       # 頁面外框與導覽佈局
    prose/        # Markdown 與文章排版元件
    ui/           # shadcn/ui 基礎元件
  lib/            # 排盤演算法（divination）、AI、驗證（auth）、資料庫（db.ts）、部落格（blog）、多語系（i18n）
  types/          # 全域型別定義
db/migrations/    # 業務 SQL 遷移腳本
```

</details>

## 鳴謝與致敬

- **[FateMaster.AI](https://www.fatemaster.ai/)**：啟發了本專案的產品定位與現代化互動設計理念。
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**：後台工作台版面與骨架結構基於此進行二次開發。
