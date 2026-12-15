<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero.png" alt="Zhaoming (照命) — Cosmología tradicional, interfaz moderna" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/Demo_en_vivo-zhaoming.app-black" alt="Demo en vivo" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="./README.fr.md">Français</a> ·
  <a href="./README.de.md">Deutsch</a>
</p>

`Zhaoming` es un entorno moderno con IA, **100 % de código abierto y sin anuncios**, para el cálculo y análisis de la metafísica tradicional china.

Creado como alternativa a los sitios de adivinación saturados de anuncios y superstición, Zhaoming combina **un diseño visual sobrio, cálculos estructurados y modelos de lenguaje modernos** en un espacio de trabajo limpio.

Pruébalo en línea: **[https://www.zhaoming.app](https://www.zhaoming.app)**

## Sistemas compatibles

Cálculo y trazado de cartas para seis sistemas tradicionales, todos integrados con lectura por IA en tiempo real (streaming):

- **BaZi (Cuatro Pilares)**: Carta de los Cuatro Pilares, corrección de hora solar verdadera, ciclos de suerte (Dayun), Diez Dioses, Shensha y análisis de los Cinco Elementos.
- **Zi Wei Dou Shu**: Carta de palacios en anillo hueco 4×4 y análisis de estrellas y palacios.
- **Los Tres Sistemas (San Shi)**: Qimen Dunjia, Taiyi Shenshu y Da Liu Ren.
- **Seis Líneas (Liu Yao)**: Tirada de hexagramas, ensamblaje de líneas e interpretación de líneas móviles.
- **Meihua Yishu (Flor del Ciruelo)**: Tirada, hexagramas primario/mutuo/cambiado, relación Cuerpo-Uso y dictámenes base.
- **Peso de los Huesos (Chenggu)**: Cálculo tradicional de Yuan Tiangang y comentario de versos clásicos.

## Capturas en vivo

Todas las capturas corresponden al entorno real de [zhaoming.app](https://www.zhaoming.app). Haz clic en cualquier imagen para verla en alta resolución.

### Zi Wei Dou Shu

![Carta circular 4×4 de Zi Wei Dou Shu](../screenshots/ziwei-chart.png)

### Carta BaZi y lectura con IA

| Cuatro Pilares y radar de los Cinco Elementos | Lectura profunda con IA en streaming |
| :---: | :---: |
| ![Carta BaZi y radar de los Cinco Elementos](../screenshots/bazi-chart.png) | ![Lectura profunda con IA](../screenshots/bazi-ai.png) |

### Los Tres Sistemas (Qimen Dunjia · Taiyi Shenshu · Da Liu Ren)

| Qimen Dunjia · Tablero de los Nueve Palacios | Taiyi Shenshu · Tablero combinado 16 externos / 9 internos |
| :---: | :---: |
| ![Tablero de Qimen Dunjia](../screenshots/qimen-chart.png) | ![Tablero de Taiyi Shenshu](../screenshots/taiyi-chart.png) |

![Da Liu Ren: Doce Ramas, Cuatro Lecciones y Tres Transmisiones](../screenshots/liuren-chart.png)

### Seis Líneas (Liu Yao) y Meihua Yishu

| Seis Líneas · Hexagramas primario / cambiado y líneas móviles | Meihua Yishu · Primario / Mutuo / Cambiado y Cuerpo-Uso |
| :---: | :---: |
| ![Resultado de Seis Líneas](../screenshots/liuyao-chart.png) | ![Resultado de Meihua Yishu](../screenshots/meihua-chart.png) |

### Peso de los Huesos (Yuan Tiangang)

![Resultado de Peso de los Huesos](../screenshots/chenggu-chart.png)

## Guía para desarrolladores

<details>
<summary>Stack tecnológico y despliegue</summary>

- **Framework**: `Next.js 16.2.6` (`App Router`) · `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **UI y formularios**: `Tailwind CSS 4` · `shadcn/ui` (`new-york`) · `Radix UI` · `React Hook Form` + `Zod`
- **Autenticación y base de datos**: `Better Auth` · `Neon Postgres`
- **IA**: `Vercel AI SDK 6` · `OpenAI-compatible Provider` (configurado por defecto para `OpenRouter`)
- **Motores de cálculo**: `lunar-typescript` · `iztro`
- **Despliegue**: `Vercel` (dominio de producción: [https://www.zhaoming.app](https://www.zhaoming.app))

</details>

<details>
<summary>Desarrollo local</summary>

El proyecto utiliza `Bun` como gestor de paquetes.

1. **Configurar variables de entorno**: Copia `.env.example` a `.env.local` y completa la base de datos, Better Auth y el proveedor LLM según los comentarios:
   ```bash
   cp .env.example .env.local
   ```
2. **Instalar dependencias**:
   ```bash
   bun install
   ```
3. **Inicializar la base de datos**:
   - Ejecuta `bunx better-auth migrate` para crear/migrar las tablas de autenticación (o activa Neon Auth gestionado en el panel).
   - Ejecuta los scripts SQL en [db/migrations/](../../db/migrations/) siguiendo el orden numérico de los archivos.
4. **Iniciar el servidor de desarrollo**:
   ```bash
   bun run dev
   ```

La dirección local por defecto es `http://localhost:5555` (si se cargan por error dominios de producción en desarrollo, la autenticación vuelve a localhost para evitar errores `Invalid origin` en Google OAuth). Usa `bun run lint` y `bun run build` para verificación y compilación.

</details>

<details>
<summary>Estructura de directorios</summary>

```text
src/
  app/            # Rutas de App Router (marketing / auth / dashboard) y API
  components/
    divination/   # Cartas, tarjetas de análisis y formularios de lectura
    layout/       # Estructura principal y navegación
    prose/        # Componentes de Markdown y tipografía
    ui/           # Componentes base de shadcn/ui
  lib/            # Motores (divination), IA, autenticación (auth), BD (db.ts), blog, i18n
  types/          # Tipos compartidos de TypeScript
db/migrations/    # Migraciones SQL de negocio
```

</details>

## Agradecimientos

- **[FateMaster.AI](https://www.fatemaster.ai/)**: Inspiró el enfoque del producto y su diseño moderno de interacción.
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**: Base utilizada para la estructura del panel de trabajo.
