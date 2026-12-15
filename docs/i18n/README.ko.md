<p align="center">
  <a href="https://www.zhaoming.app">
    <img src="../hero.png" alt="조명 (照命 · Zhaoming) — Traditional Cosmology, Modern Interface" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.zhaoming.app"><img src="https://img.shields.io/badge/온라인_체험-zhaoming.app-black" alt="온라인 체험" /></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-AGPL_3.0-blue.svg" alt="License" /></a>
</p>

<p align="center">
  <a href="../../README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a> ·
  <a href="./README.de.md">Deutsch</a>
</p>

`조명(照命)`은 **완전 오픈소스·무광고** 현대적 AI 동양 명리·점술 분석 워크스페이스입니다.

광고로 가득하고 복잡하며 미신적인 기존 운세 사이트에서 벗어나, **절제된 시각 언어, 체계적인 명반 계산, 그리고 최신 대형 언어 모델**을 결합한 깔끔한 디지털 명리 워크스페이스를 제공합니다.

온라인 체험: **[https://www.zhaoming.app](https://www.zhaoming.app)**

## 지원 명리 및 점술 체계

6가지 전통 명리·점술 체계의 명반 작성과 추산을 지원하며, 모두 실시간 AI 스트리밍 해석이 통합되어 있습니다:

- **사주팔자 (八字)**: 사주 명반, 진태양시 보정, 대운, 십신, 신살 및 오행 분석.
- **자미두수 (紫微斗數)**: 4×4 중공 환형 명반 렌더링 및 12궁·주성 분석.
- **삼식 (三式)**: 기문둔갑, 태을신수, 대육임.
- **육효 점술 (六爻)**: 작괘, 장괘(납갑) 및 동효 해석.
- **매화역수 (梅花易數)**: 작괘, 본괘·호괘·변괘, 체용 생극 및 기본 단사.
- **칭골산명 (稱骨算命)**: 원천강 골중 계산 및 전통 평어 해설.

## 실제 분석 결과 화면

아래 이미지는 모두 [zhaoming.app](https://www.zhaoming.app) 실제 서비스 화면입니다. 이미지를 클릭하면 원본 해상도로 볼 수 있습니다.

### 자미두수 (紫微斗數)

![자미두수 4×4 중공 환형 명반](../screenshots/ziwei-chart.png)

### 사주팔자 명반 및 AI 해석

| 사주 명반 및 오행 레이더 차트 | AI 스트리밍 심층 해석 보고서 |
| :---: | :---: |
| ![사주 명반 및 오행 레이더 차트](../screenshots/bazi-chart.png) | ![AI 스트리밍 해석 보고서](../screenshots/bazi-ai.png) |

### 삼식 (기문둔갑 · 태을신수 · 대육임)

| 기문둔갑 · 구궁반 | 태을신수 · 외 16궁 / 내 9궁 복합반 |
| :---: | :---: |
| ![기문둔갑 구궁반](../screenshots/qimen-chart.png) | ![태을신수 복합반](../screenshots/taiyi-chart.png) |

![대육임 12지지 및 사과삼전](../screenshots/liuren-chart.png)

### 육효 점술 및 매화역수

| 육효 · 본괘 / 변괘 및 동효 해석 | 매화역수 · 본·호·변괘 및 체용 생극 |
| :---: | :---: |
| ![육효 해석 결과](../screenshots/liuyao-chart.png) | ![매화역수 해석 결과](../screenshots/meihua-chart.png) |

### 원천강 칭골산명

![원천강 칭골산명 결과](../screenshots/chenggu-chart.png)

## 개발자 가이드

<details>
<summary>기술 스택 및 배포</summary>

- **프레임워크**: `Next.js 16.2.6` (`App Router`) · `React 19.2.4` · `TypeScript 5` · `Bun >= 1.3`
- **UI 및 폼**: `Tailwind CSS 4` · `shadcn/ui` (`new-york`) · `Radix UI` · `React Hook Form` + `Zod`
- **인증 및 데이터베이스**: `Better Auth` · `Neon Postgres`
- **AI**: `Vercel AI SDK 6` · `OpenAI-compatible Provider` (기본 `OpenRouter` 연동)
- **만세력 및 명반 엔진**: `lunar-typescript` · `iztro`
- **배포**: `Vercel` (프로덕션 도메인: [https://www.zhaoming.app](https://www.zhaoming.app))

</details>

<details>
<summary>로컬 개발</summary>

이 프로젝트는 패키지 매니저로 `Bun`을 사용합니다.

1. **환경 변수 설정**: `.env.example`을 `.env.local`로 복사한 뒤 주석에 따라 데이터베이스, Better Auth, LLM 설정을 입력합니다:
   ```bash
   cp .env.example .env.local
   ```
2. **의존성 설치**:
   ```bash
   bun install
   ```
3. **데이터베이스 초기화**:
   - `bunx better-auth migrate`를 실행해 인증 테이블을 생성/마이그레이션합니다 (관리형 Neon Auth 사용 시 대시보드에서 활성화).
   - [db/migrations/](../../db/migrations/) 폴더의 SQL 파일을 번호 순서대로 실행합니다.
4. **개발 서버 실행**:
   ```bash
   bun run dev
   ```

기본 로컬 주소는 `http://localhost:5555`입니다 (개발 환경에 프로덕션 인증 도메인이 잘못 주입되더라도 Google OAuth `Invalid origin` 오류를 방지하기 위해 로컬 주소로 자동 폴백됩니다). 코드 검사와 빌드는 `bun run lint` 및 `bun run build`로 실행합니다.

</details>

<details>
<summary>디렉터리 구조</summary>

```text
src/
  app/            # 라우트 페이지 (marketing / auth / dashboard) 및 API
  components/
    divination/   # 각 명리·점술 명반, 분석 카드, 입력 폼 컴포넌트
    layout/       # 페이지 셸 및 내비게이션 레이아웃
    prose/        # Markdown 및 본문 타이포그래피 컴포넌트
    ui/           # shadcn/ui 기본 컴포넌트
  lib/            # 명반 알고리즘 (divination), AI, 인증 (auth), DB (db.ts), 블로그 (blog), 다국어 (i18n)
  types/          # 공통 TypeScript 타입 정의
db/migrations/    # SQL 마이그레이션 스크립트
```

</details>

## 감사의 말

- **[FateMaster.AI](https://www.fatemaster.ai/)**: 제품 방향성과 현대적인 인터랙션 설계에 영감을 주었습니다.
- **[next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)**: 대시보드 워크스페이스 레이아웃과 기본 골격의 토대가 되었습니다.
