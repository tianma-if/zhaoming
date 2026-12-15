<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="./docs/hero.png" alt="Zhaoming (照命) — Traditional Cosmology, Modern Interface" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/Live_Demo-zhaoming.app-black" alt="Live Demo" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="./docs/i18n/README.zh-CN.md">简体中文</a> ·
  <a href="./docs/i18n/README.zh-TW.md">繁體中文</a> ·
  <a href="./docs/i18n/README.ja.md">日本語</a> ·
  <a href="./docs/i18n/README.ko.md">한국어</a> ·
  <a href="./docs/i18n/README.es.md">Español</a> ·
  <a href="./docs/i18n/README.fr.md">Français</a> ·
  <a href="./docs/i18n/README.de.md">Deutsch</a>
</p>

`Zhaoming` is a **fully open-source, ad-free** modern AI workbench for traditional Chinese metaphysics charting and analysis.

Designed to move past cluttered, ad-heavy, and superstitious fortune-telling websites, Zhaoming combines **restrained visual design, structured chart calculation, and modern large language models** into a clean digital workbench.

Try it online: **[https://www.zhaoming.app](https://www.zhaoming.app)**

## Supported Systems

Charting and calculation across six traditional systems, all paired with real-time AI streaming interpretations:

- **Bazi (Four Pillars)**: Four Pillars charting, true solar time correction, major luck cycles (Dayun), Ten Gods, Shensha, and Five Elements analysis.
- **Zi Wei Dou Shu**: 4×4 hollow ring palace chart rendering and star-palace breakdown.
- **Three Systems (San Shi)**: Qimen Dunjia, Taiyi Shenshu, and Da Liu Ren.
- **Six Yao (Liu Yao)**: Hexagram casting, line assembly, and moving-line interpretation.
- **Meihua Yishu**: Casting, primary/mutual/changed hexagrams, Body-Use element relations, and core judgments.
- **Weight of Bones (Chenggu)**: Yuan Tiangang's bone-weight calculation and traditional verse commentary.

## Live Screenshots

All screenshots below are captured from [zhaoming.app](https://www.zhaoming.app). Click any image to view full resolution.

### Zi Wei Dou Shu

![Zi Wei Dou Shu 4×4 Hollow Ring Chart](./docs/screenshots/ziwei-chart.png)

### Bazi Chart & AI Reading

| Four Pillars Chart & Five Elements Radar | Streaming AI Deep Reading |
| :---: | :---: |
| ![Bazi Chart & Five Elements Radar](./docs/screenshots/bazi-chart.png) | ![Streaming AI Deep Reading](./docs/screenshots/bazi-ai.png) |

### Three Systems (Qimen Dunjia · Taiyi Shenshu · Da Liu Ren)

| Qimen Dunjia · Nine Palaces Board | Taiyi Shenshu · 16-Outer / 9-Inner Combined Board |
| :---: | :---: |
| ![Qimen Dunjia Board](./docs/screenshots/qimen-chart.png) | ![Taiyi Shenshu Board](./docs/screenshots/taiyi-chart.png) |

![Da Liu Ren Twelve Branches, Four Lessons & Three Transmissions](./docs/screenshots/liuren-chart.png)

### Six Yao & Meihua Yishu

| Six Yao · Primary / Changed Hexagrams & Moving Lines | Meihua Yishu · Primary / Mutual / Changed & Body-Use |
| :---: | :---: |
| ![Six Yao Result](./docs/screenshots/liuyao-chart.png) | ![Meihua Yishu Result](./docs/screenshots/meihua-chart.png) |

### Weight of Bones (Yuan Tiangang's Chenggu)

![Weight of Bones Result](./docs/screenshots/chenggu-chart.png)

## Developer Guide

<details>
<summary>Tech Stack & Deployment</summary>

- **Framework**: `Next.js 16.2.6` (`App Router`) · `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **UI & Forms**: `Tailwind CSS 4` · `shadcn/ui` (`new-york`) · `Radix UI` · `React Hook Form` + `Zod`
- **Auth & Database**: `Better Auth` · `Neon Postgres`
- **AI**: `Vercel AI SDK 6` · `OpenAI-compatible Provider` (configured for `OpenRouter` by default)
- **Charting Engines**: `lunar-typescript` · `iztro`
- **Deployment**: `Vercel` (production domain: [https://www.zhaoming.app](https://www.zhaoming.app))

</details>

<details>
<summary>Local Development</summary>

This project uses `Bun` as its package manager.

1. **Configure environment variables**: Copy `.env.example` to `.env.local` and fill in your database, Better Auth, and LLM settings following the comments inside:
   ```bash
   cp .env.example .env.local
   ```
2. **Install dependencies**:
   ```bash
   bun install
   ```
3. **Initialize the database**:
   - Run `bunx better-auth migrate` to create/migrate Better Auth tables (or enable managed Neon Auth in your dashboard).
   - Run the SQL migration files in [db/migrations/](./db/migrations/) in numerical filename order.
4. **Start the dev server**:
   ```bash
   bun run dev
   ```

The app runs at `http://localhost:5555` by default (if production auth domains are pulled into development by mistake, auth falls back to localhost to prevent Google OAuth `Invalid origin` errors). Use `bun run lint` and `bun run build` for linting and production builds.

</details>

<details>
<summary>Directory Structure</summary>

```text
src/
  app/            # App Router pages (marketing / auth / dashboard) & API routes
  components/
    divination/   # Chart views, analysis cards, and reading forms
    layout/       # App shell and navigation layout
    prose/        # Markdown and prose typography components
    ui/           # shadcn/ui primitives
  lib/            # Charting engines (divination), AI, auth, database (db.ts), blog, i18n
  types/          # Shared TypeScript types
db/migrations/    # SQL database migrations
```

</details>

## Acknowledgements

- **[FateMaster.AI](https://www.fatemaster.ai/)**: Inspired the product positioning and modern interaction design.
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**: Foundation for the dashboard workspace layout and shell.
