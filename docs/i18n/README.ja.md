<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero.png" alt="照命 (Zhaoming) — Traditional Cosmology, Modern Interface" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/オンライン体験-zhaoming.app-black" alt="オンライン体験" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <strong>日本語</strong> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a> ·
  <a href="./README.de.md">Deutsch</a>
</p>

`照命` は、**完全オープンソース・広告なし**のモダンな AI 東洋命理・占術ワークスペースです。

広告が多く雑然とした従来の占いサイトのあり方を見直し、**端正なビジュアル設計、論理的な命盤推算、そして最新の大規模言語モデル**を組み合わせた、静かで洗練されたデジタル鑑定環境を提供します。

オンラインで試す：**[https://www.zhaoming.app](https://www.zhaoming.app)**

## 対応する命理・占術

以下の 6 つの伝統占術の命盤作成と推算に対応し、すべて AI ストリーミング鑑定を備えています：

- **四柱推命（八字）**：四柱命盤、真太陽時補正、大運、通変星（十神）、神殺、五行バランス分析。
- **紫微斗数**：4×4 中空環状命盤の描画と十二宮・主星解析。
- **三式占術**：奇門遁甲、太乙神数、大六壬。
- **六爻占術**：立卦、装卦、動爻解析。
- **梅花易数（梅花心易）**：立卦、本卦・互卦・変卦、体用生剋と基本断語。
- **称骨算命（骨重占い）**：袁天罡の骨重算出と伝統的な判詞解説。

## 鑑定結果スクリーンショット

以下はすべて [zhaoming.app](https://www.zhaoming.app) の本番環境スクリーンショットです。クリックすると高解像度で表示できます。

### 紫微斗数

![紫微斗数 4×4 中空環状命盤](../screenshots/ziwei-chart.png)

### 四柱推命（八字）と AI 鑑定

| 四柱命盤と五行レーダーチャート | AI ストリーミング詳細鑑定レポート |
| :---: | :---: |
| ![四柱命盤と五行レーダーチャート](../screenshots/bazi-chart.png) | ![AI ストリーミング鑑定レポート](../screenshots/bazi-ai.png) |

### 三式占術（奇門遁甲 · 太乙神数 · 大六壬）

| 奇門遁甲 · 九宮盤 | 太乙神数 · 外十六宮 / 内九宮 複合盤 |
| :---: | :---: |
| ![奇門遁甲 九宮盤](../screenshots/qimen-chart.png) | ![太乙神数 複合盤](../screenshots/taiyi-chart.png) |

![大六壬 十二地支・四課三伝](../screenshots/liuren-chart.png)

### 六爻占術と梅花易数

| 六爻占術 · 本卦 / 変卦と動爻解析 | 梅花易数 · 本互変卦と体用生剋 |
| :---: | :---: |
| ![六爻占術の鑑定結果](../screenshots/liuyao-chart.png) | ![梅花易数の鑑定結果](../screenshots/meihua-chart.png) |

### 袁天罡 称骨算命

![袁天罡 称骨算命の結果](../screenshots/chenggu-chart.png)

## 開発者ガイド

<details>
<summary>技術スタックとデプロイ</summary>

- **フレームワーク**：`Next.js 16.2.6`（`App Router`）· `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **UI・フォーム**：`Tailwind CSS 4` · `shadcn/ui`（`new-york`）· `Radix UI` · `React Hook Form` + `Zod`
- **認証・データベース**：`Better Auth` · `Neon Postgres`
- **AI**：`Vercel AI SDK 6` · `OpenAI-compatible Provider`（デフォルトは `OpenRouter`）
- **暦・命盤エンジン**：`lunar-typescript` · `iztro`
- **デプロイ**：`Vercel`（本番ドメイン：[https://www.zhaoming.app](https://www.zhaoming.app)）

</details>

<details>
<summary>ローカル開発</summary>

パッケージマネージャには `Bun` を使用します。

1. **環境変数の設定**：`.env.example` を `.env.local` にコピーし、コメントに従ってデータベース・Better Auth・LLM の設定を記入します：
   ```bash
   cp .env.example .env.local
   ```
2. **依存関係のインストール**：
   ```bash
   bun install
   ```
3. **データベースの初期化**：
   - `bunx better-auth migrate` を実行して認証テーブルを作成・マイグレーションします（マネージド Neon Auth を使用する場合は管理画面で有効化）。
   - [db/migrations/](../../db/migrations/) 配下の SQL スクリプトをファイル名番号順に実行します。
4. **開発サーバーの起動**：
   ```bash
   bun run dev
   ```

ローカルのデフォルト URL は `http://localhost:5555` です（開発環境に本番ドメインの認証設定が混入しても、Google OAuth の `Invalid origin` を防ぐため自動的にローカル URL へフォールバックします）。チェックとビルドには `bun run lint` / `bun run build` を使用できます。

</details>

<details>
<summary>ディレクトリ構成</summary>

```text
src/
  app/            # ページルート（marketing / auth / dashboard）および API
  components/
    divination/   # 各占術の命盤・分析カード・鑑定フォーム
    layout/       # ページシェルとナビゲーションレイアウト
    prose/        # Markdown・本文タイポグラフィコンポーネント
    ui/           # shadcn/ui 基本コンポーネント
  lib/            # 命盤アルゴリズム（divination）、AI、認証（auth）、DB（db.ts）、ブログ（blog）、多言語（i18n）
  types/          # 共通型定義
db/migrations/    # SQL マイグレーションファイル
```

</details>

## 謝辞

- **[FateMaster.AI](https://www.fatemaster.ai/)**：プロダクトの方向性とモダンなインタラクション設計に大きな着想を得ました。
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**：ダッシュボードのレイアウトおよび基本構造のベースとして活用しています。
