<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero-zh.png" alt="照命 (Zhaoming) — 传统命理，现代界面" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/在线体验-zhaoming.app-black" alt="在线体验" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a> ·
  <a href="./README.de.md">Deutsch</a>
</p>

`照命` 是一个**纯开源、无广告**的现代化 AI 传统命理排盘与分析系统。

我们致力于打破传统算命网站充斥广告、页面嘈杂且带有迷信色彩的现状，用**克制的视觉语言、理性的数据推演与现代大模型**，提供一个干净、现代的数字命理工作台。

在线访问：**[https://www.zhaoming.app](https://www.zhaoming.app)**

## 支持的命理门类

涵盖以下数术门类的排盘与测算，均支持 AI 智能流式解盘：

- **八字排盘**：四柱排盘、真太阳时修正、大运、十神、神煞与五行分析。
- **紫微斗数**：4×4 中空环形星盘绘制与宫位解析。
- **三式排盘**：奇门遁甲、太乙神数、大六壬。
- **六爻占卜**：起卦、装卦与动爻解析。
- **梅花易数**：起卦、本互变卦、体用生克与基础断语。
- **称骨算命**：袁天罡称骨斤两计算与批注。

## 测算结果实拍

以下截图均来自 [zhaoming.app](https://www.zhaoming.app) 线上环境，点击图片可查看高清原图。

### 紫微斗数

![紫微斗数 4×4 中空环形星盘](../screenshots/ziwei-chart.png)

### 八字排盘与 AI 解读

| 四柱排盘与五行雷达图 | AI 流式深度解盘报告 |
| :---: | :---: |
| ![八字排盘与五行雷达图](../screenshots/bazi-chart.png) | ![AI 流式解读报告](../screenshots/bazi-ai.png) |

### 三式排盘（奇门遁甲 · 太乙神数 · 大六壬）

| 奇门遁甲 · 九宫盘面 | 太乙神数 · 外十六宫 / 内九宫组合盘面 |
| :---: | :---: |
| ![奇门遁甲九宫盘面](../screenshots/qimen-chart.png) | ![太乙神数组合盘面](../screenshots/taiyi-chart.png) |

![大六壬十二地支与四课三传](../screenshots/liuren-chart.png)

### 六爻占卜与梅花易数

| 六爻占卜 · 本卦 / 变卦与动爻解析 | 梅花易数 · 本互变卦与体用生克 |
| :---: | :---: |
| ![六爻解卦结果](../screenshots/liuyao-chart.png) | ![梅花易数解卦结果](../screenshots/meihua-chart.png) |

### 袁天罡称骨算命

![袁天罡称骨结果](../screenshots/chenggu-chart.png)

## 开发者指南

<details>
<summary>技术栈与部署</summary>

- **框架**：`Next.js 16.2.6`（`App Router`）· `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **界面与表单**：`Tailwind CSS 4` · `shadcn/ui`（`new-york`）· `Radix UI` · `React Hook Form` + `Zod`
- **鉴权与数据**：`Better Auth` · `Neon Postgres`
- **AI 能力**：`Vercel AI SDK 6` · `OpenAI-compatible Provider`（默认接入 `OpenRouter`）
- **排盘引擎**：`lunar-typescript` · `iztro`
- **线上部署**：`Vercel`（生产域名：[https://www.zhaoming.app](https://www.zhaoming.app)）

</details>

<details>
<summary>本地开发</summary>

项目统一使用 `Bun` 作为包管理器。

1. **配置环境变量**：复制 `.env.example` 为 `.env.local`，按注释填写数据库、Better Auth 与大模型配置：
   ```bash
   cp .env.example .env.local
   ```
2. **安装依赖**：
   ```bash
   bun install
   ```
3. **初始化数据库**：
   - 执行 `bunx better-auth migrate` 生成/迁移认证表（如使用 Neon Auth 托管则在后台开启）。
   - 按文件名编号顺序执行 [db/migrations/](../../db/migrations/) 下的 SQL 脚本。
4. **启动服务**：
   ```bash
   bun run dev
   ```

默认访问地址为 `http://localhost:5555`（开发环境若误配生产域名，鉴权逻辑会优先回退到本地地址，避免 Google OAuth 出现 `Invalid origin`）。可使用 `bun run lint` 与 `bun run build` 进行检查与构建。

</details>

<details>
<summary>目录结构</summary>

```text
src/
  app/            # 路由页面（marketing / auth / dashboard）与 API
  components/
    divination/   # 各门类排盘、分析卡片、测算表单等业务组件
    layout/       # 页面壳与导航布局
    prose/        # Markdown 与内容排版组件
    ui/           # shadcn/ui 基础组件
  lib/            # 排盘算法（divination）、AI、鉴权（auth）、数据库（db.ts）、博客（blog）、多语言（i18n）
  types/          # 全局类型定义
db/migrations/    # 业务 SQL 迁移脚本
```

</details>

## 鸣谢与致敬

- **[FateMaster.AI](https://www.fatemaster.ai/)**：启发了本项目的产品定位与现代化交互设计理念。
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**：后台工作台布局与骨架结构基于此二次开发。
