<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero.png" alt="Zhaoming (照命) — Traditionelle Kosmologie, moderne Oberfläche" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/Live--Demo-zhaoming.app-black" alt="Live-Demo" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a> ·
  <strong>Deutsch</strong>
</p>

`Zhaoming` ist eine **vollständig quelloffene, werbefreie** moderne KI-Arbeitsumgebung für traditionelle chinesische Metaphysik, Horoskop-Berechnung und Analyse.

Anstelle überladener, werbelastiger Wahrsage-Websites verbindet Zhaoming **ein reduziertes visuelles Design, strukturierte Berechnungen und moderne Sprachmodelle** zu einem ruhigen digitalen Arbeitsplatz.

Online testen: **[https://www.zhaoming.app](https://www.zhaoming.app)**

## Unterstützte Systeme

Diagrammberechnung und Auswertung für sechs traditionelle Systeme, jeweils mit KI-Streaming-Deutung in Echtzeit:

- **BaZi (Vier Säulen)**: Vier-Säulen-Diagramm, Korrektur der wahren Sonnenzeit, Glückszyklen (Dayun), Zehn Götter, Shensha und Fünf-Elemente-Analyse.
- **Zi Wei Dou Shu**: 4×4-Ringdiagramm der zwölf Paläste mit Stern- und Palastanalyse.
- **Die Drei Systeme (San Shi)**: Qimen Dunjia, Taiyi Shenshu und Da Liu Ren.
- **Sechs Linien (Liu Yao)**: Hexagramm-Wurf, Linienaufbau und Deutung wandlungsfähiger Linien.
- **Meihua Yishu (Pflaumenblüten-Orakel)**: Wurf, Primär-/Kern-/Wandlungshexagramm, Körper-Nutzen-Beziehungen und Kerndeutungen.
- **Knochengewicht-Orakel (Chenggu)**: Klassische Berechnung nach Yuan Tiangang samt traditioneller Vers-Auslegung.

## Live-Screenshots

Alle folgenden Screenshots stammen direkt aus der Live-Umgebung unter [zhaoming.app](https://www.zhaoming.app). Zum Vergrößern einfach anklicken.

### Zi Wei Dou Shu

![Zi Wei Dou Shu 4×4-Ringdiagramm](../screenshots/ziwei-chart.png)

### BaZi-Diagramm & KI-Deutung

| Vier Säulen & Fünf-Elemente-Radar | KI-Streaming-Tiefenanalyse |
| :---: | :---: |
| ![BaZi-Diagramm & Fünf-Elemente-Radar](../screenshots/bazi-chart.png) | ![KI-Streaming-Tiefenanalyse](../screenshots/bazi-ai.png) |

### Die Drei Systeme (Qimen Dunjia · Taiyi Shenshu · Da Liu Ren)

| Qimen Dunjia · Neun-Paläste-Tafel | Taiyi Shenshu · Kombinierte 16-Außen- / 9-Innen-Tafel |
| :---: | :---: |
| ![Qimen Dunjia Tafel](../screenshots/qimen-chart.png) | ![Taiyi Shenshu Tafel](../screenshots/taiyi-chart.png) |

![Da Liu Ren: Zwölf Zweige, Vier Lektionen und Drei Übertragungen](../screenshots/liuren-chart.png)

### Sechs Linien (Liu Yao) & Meihua Yishu

| Sechs Linien · Primär- / Wandlungshexagramm & Wandlungslinien | Meihua Yishu · Primär / Kern / Wandlung & Körper-Nutzen |
| :---: | :---: |
| ![Sechs-Linien-Ergebnis](../screenshots/liuyao-chart.png) | ![Meihua-Yishu-Ergebnis](../screenshots/meihua-chart.png) |

### Knochengewicht-Orakel (Yuan Tiangang)

![Knochengewicht-Ergebnis](../screenshots/chenggu-chart.png)

## Entwicklerhandbuch

<details>
<summary>Tech-Stack & Deployment</summary>

- **Framework**: `Next.js 16.2.6` (`App Router`) · `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **UI & Formulare**: `Tailwind CSS 4` · `shadcn/ui` (`new-york`) · `Radix UI` · `React Hook Form` + `Zod`
- **Authentifizierung & Datenbank**: `Better Auth` · `Neon Postgres`
- **KI**: `Vercel AI SDK 6` · `OpenAI-compatible Provider` (standardmäßig für `OpenRouter` konfiguriert)
- **Berechnungs-Engines**: `lunar-typescript` · `iztro`
- **Deployment**: `Vercel` (Produktionsdomain: [https://www.zhaoming.app](https://www.zhaoming.app))

</details>

<details>
<summary>Lokale Entwicklung</summary>

Das Projekt verwendet `Bun` als Paketmanager.

1. **Umgebungsvariablen einrichten**: `.env.example` nach `.env.local` kopieren und Datenbank-, Better-Auth- sowie LLM-Einstellungen gemäß den Kommentaren ausfüllen:
   ```bash
   cp .env.example .env.local
   ```
2. **Abhängigkeiten installieren**:
   ```bash
   bun install
   ```
3. **Datenbank initialisieren**:
   - `bunx better-auth migrate` ausführen, um die Auth-Tabellen anzulegen/zu migrieren (oder verwaltetes Neon Auth im Dashboard aktivieren).
   - Die SQL-Skripte in [db/migrations/](../../db/migrations/) in numerischer Reihenfolge ausführen.
4. **Entwicklungsserver starten**:
   ```bash
   bun run dev
   ```

Standardmäßig läuft die Anwendung unter `http://localhost:5555` (werden in der Entwicklung versehentlich Produktionsdomains geladen, fällt die Authentifizierung automatisch auf localhost zurück, um Google-OAuth-Fehler wie `Invalid origin` zu vermeiden). Für Linting und Produktions-Build stehen `bun run lint` und `bun run build` bereit.

</details>

<details>
<summary>Verzeichnisstruktur</summary>

```text
src/
  app/            # App-Router-Seiten (marketing / auth / dashboard) & API-Routen
  components/
    divination/   # Diagramm-Ansichten, Analysekarten und Eingabeformulare
    layout/       # App-Shell und Navigationslayout
    prose/        # Markdown- und Typografie-Komponenten
    ui/           # shadcn/ui-Basiskomponenten
  lib/            # Engines (divination), KI, Auth, Datenbank (db.ts), Blog, i18n
  types/          # Gemeinsame TypeScript-Typen
db/migrations/    # SQL-Datenbankmigrationen
```

</details>

## Danksagung

- **[FateMaster.AI](https://www.fatemaster.ai/)**: Inspiration für Produktpositionierung und modernes Interaktionsdesign.
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**: Grundlage für Layout und Grundgerüst des Dashboards.
