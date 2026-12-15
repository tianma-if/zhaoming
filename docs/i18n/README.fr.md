<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero.png" alt="Zhaoming (照命) — Cosmologie traditionnelle, interface moderne" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/Démo_en_ligne-zhaoming.app-black" alt="Démo en ligne" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <strong>Français</strong> ·
  <a href="./README.de.md">Deutsch</a>
</p>

`Zhaoming` est un atelier moderne d'IA, **100 % open source et sans publicité**, dédié au calcul et à l'analyse des arts divinatoires et de la métaphysique traditionnelle chinoise.

Conçu pour rompre avec les sites de voyance surchargés de publicités et de superstition, Zhaoming associe **une interface sobre, des calculs rigoureux et des grands modèles de langage modernes** au sein d'un espace de travail épuré.

Essayer en ligne : **[https://www.zhaoming.app](https://www.zhaoming.app)**

## Systèmes pris en charge

Calcul de thèmes et tirages pour six disciplines traditionnelles, tous accompagnés d'une interprétation IA en streaming :

- **BaZi (Quatre Piliers)** : Thème des Quatre Piliers, correction de l'heure solaire vraie, grands cycles (Dayun), Dix Dieux, Shensha et analyse des Cinq Éléments.
- **Zi Wei Dou Shu** : Tracé en anneau creux 4×4 des douze palais et analyse des étoiles majeures.
- **Les Trois Systèmes (San Shi)** : Qimen Dunjia, Taiyi Shenshu et Da Liu Ren.
- **Six Lignes (Liu Yao)** : Tirage d'hexagrammes, assemblage des lignes et lecture des lignes mutantes.
- **Meihua Yishu (Fleur de Prunier)** : Tirage, hexagrammes principal/nucléaire/muté, relations Corps-Usage et jugements de base.
- **Poids des Os (Chenggu)** : Calcul traditionnel de Yuan Tiangang et commentaire des versets classiques.

## Aperçus en production

Toutes les captures ci-dessous proviennent de [zhaoming.app](https://www.zhaoming.app). Cliquez sur une image pour l'afficher en haute résolution.

### Zi Wei Dou Shu

![Thème circulaire 4×4 Zi Wei Dou Shu](../screenshots/ziwei-chart.png)

### Thème BaZi & Interprétation IA

| Quatre Piliers et radar des Cinq Éléments | Rapport d'analyse IA en streaming |
| :---: | :---: |
| ![Thème BaZi et radar des Cinq Éléments](../screenshots/bazi-chart.png) | ![Rapport d'analyse IA en streaming](../screenshots/bazi-ai.png) |

### Les Trois Systèmes (Qimen Dunjia · Taiyi Shenshu · Da Liu Ren)

| Qimen Dunjia · Grille des Neuf Palais | Taiyi Shenshu · Grille combinée 16 externes / 9 internes |
| :---: | :---: |
| ![Grille Qimen Dunjia](../screenshots/qimen-chart.png) | ![Grille Taiyi Shenshu](../screenshots/taiyi-chart.png) |

![Da Liu Ren : Douze Branches, Quatre Leçons et Trois Transmissions](../screenshots/liuren-chart.png)

### Six Lignes (Liu Yao) & Meihua Yishu

| Six Lignes · Hexagrammes principal / muté & lignes mutantes | Meihua Yishu · Principal / Nucléaire / Muté & Corps-Usage |
| :---: | :---: |
| ![Résultat Six Lignes](../screenshots/liuyao-chart.png) | ![Résultat Meihua Yishu](../screenshots/meihua-chart.png) |

### Poids des Os (Yuan Tiangang)

![Résultat Poids des Os](../screenshots/chenggu-chart.png)

## Guide développeur

<details>
<summary>Stack technique & Déploiement</summary>

- **Framework** : `Next.js 16.2.6` (`App Router`) · `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **UI & Formulaires** : `Tailwind CSS 4` · `shadcn/ui` (`new-york`) · `Radix UI` · `React Hook Form` + `Zod`
- **Authentification & Base de données** : `Better Auth` · `Neon Postgres`
- **IA** : `Vercel AI SDK 6` · `OpenAI-compatible Provider` (configuré par défaut sur `OpenRouter`)
- **Moteurs de calcul** : `lunar-typescript` · `iztro`
- **Déploiement** : `Vercel` (domaine de production : [https://www.zhaoming.app](https://www.zhaoming.app))

</details>

<details>
<summary>Développement local</summary>

Le projet utilise `Bun` comme gestionnaire de paquets.

1. **Variables d'environnement** : Copiez `.env.example` vers `.env.local` et renseignez la base de données, Better Auth et les clés LLM selon les commentaires :
   ```bash
   cp .env.example .env.local
   ```
2. **Installer les dépendances** :
   ```bash
   bun install
   ```
3. **Initialiser la base de données** :
   - Lancez `bunx better-auth migrate` pour créer/migrer les tables d'authentification (ou activez Neon Auth dans votre tableau de bord).
   - Exécutez les scripts SQL de [db/migrations/](../../db/migrations/) dans l'ordre numérique.
4. **Démarrer le serveur local** :
   ```bash
   bun run dev
   ```

L'application écoute par défaut sur `http://localhost:5555` (en développement, si un domaine de production est chargé par erreur, l'authentification bascule automatiquement sur localhost afin d'éviter les erreurs Google OAuth `Invalid origin`). Utilisez `bun run lint` et `bun run build` pour la vérification et le build.

</details>

<details>
<summary>Arborescence</summary>

```text
src/
  app/            # Pages App Router (marketing / auth / dashboard) et routes API
  components/
    divination/   # Thèmes, cartes d'analyse et formulaires de tirage
    layout/       # Squelette d'application et navigation
    prose/        # Composants Markdown et typographie
    ui/           # Composants de base shadcn/ui
  lib/            # Moteurs (divination), IA, authentification (auth), BDD (db.ts), blog, i18n
  types/          # Types TypeScript partagés
db/migrations/    # Migrations SQL
```

</details>

## Remerciements

- **[FateMaster.AI](https://www.fatemaster.ai/)**: Source d'inspiration pour le positionnement produit et le design d'interaction moderne.
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**: Base utilisée pour la mise en page et l'ossature du tableau de bord.
