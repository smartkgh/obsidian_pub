---
type: plan
title: hand_memo 설계안 v1
status: draft
version: v1
tags: [설계, 웹앱, 캔버스]
related:
  - "[[v1 요구사항]]"
  - "[[시스템-아키텍처]]"
  - "[[ADR-0001-앱-구조-정적SPA-워커]]"
  - "[[ADR-0002-렌더링-Canvas2D-jsPDF]]"
  - "[[ADR-0003-배경-소스-하이브리드]]"
  - "[[ADR-0004-폰트-원본TTF-자체호스팅]]"
created: "2026-12-10"
updated: "2026-12-10"
---

# hand_memo 설계안 v1

> 이 문서는 설계 대안과 기술 선택을 담는다. 위키 추적용 요약은 `wiki/versions/v1/plan.md`.

## 1. 개요

메모·안내장·QT 글을 **교보손글씨 2019**로 카드/엽서/포스트잇 템플릿 위에 렌더링해
**PNG·JPG·PDF**로 내려받는 **서버 없는(정적) 웹앱** + 배경 검색용 얇은 프록시.

핵심 원칙:
1. 렌더링은 **클라이언트 Canvas 2D** — 자동 맞춤·대비 계산에 폰트 측정 API가 필수
2. 입력 → 미리보기 → 내보내기가 **1초 안에** 끝나는 UX
3. 폰트·이미지 **라이선스 준수**를 구조적으로 보장 (폰트 파일 다운로드 불가, 크레딧 자동 표기)

## 2. 사용자 흐름

```
① 카테고리 선택 (QT / 안내장 / 일반메모)
 → ② 규격 선택 (포스트잇 / 카드 / 엽서)
 → ③ 내용 입력 (카테고리별 필드 폼)
 → ④ 배경 선택 [기본 라이브러리 | 키워드 검색 | 내 사진 | 절차적]
 → ⑤ 글씨 스타일 (자동 대비 켜짐 → 필요시 수동 조정)
 → ⑥ 실시간 미리보기
 → ⑦ 내보내기 (인쇄용 PNG / 카톡용 JPG / PDF / 공유)
```

모든 단계는 한 화면(좌: 입력·설정, 우: 미리보기). 모바일은 상하 스택.

## 3. 대안 비교 (앱 구조)

| | A안: 정적 SPA + Cloudflare Worker | B안: Next.js + Vercel | C안: 단일 HTML + Netlify Function |
|---|---|---|---|
| 스택 | Vite + TypeScript + Preact + Canvas 2D | Next.js 15 App Router (+React) | 순수 HTML/CSS/JS 1파일 |
| 호스팅 | Cloudflare Pages (무료) | Vercel (무료) | Netlify (무료) |
| 프록시 | Worker (무료 10만 req/일) | API Route | Netlify Function |
| 장점 | 번들 작음·빠른 로딩·완전 정적 자산·워커 분리 | 생태계·SSR 여지·satori 등 서버렌더 확장 쉬움 | 빌드 불필요·가장 단순 |
| 단점 | 서버 기능 필요 시 워커 코드 별도 관리 | 프레임워크 오버헤드, 클라이언트 렌더만 쓰는데 SSR 불필요 | 코드 3천 줄 넘어가면 유지보수 지옥, 테스트 어려움 |
| 우리 요구 적합 | ★★★★★ | ★★★★ | ★★ |
| 월 비용 | 0원 | 0원 | 0원 |

**추천: A안** — 요구사항이 전부 클라이언트에서 해결되고, 서버가 필요한 건 검색 API 키 보호뿐이라 워커 1개로 충분. 정적 자산은 CDN 캐시로 로딩 최소화.

### 기술 스택 상세

| 영역 | 선택 | 대안 | 선택 이유 |
|---|---|---|---|
| 언어 | TypeScript | JS | 타입으로 템플릿/스타일 모델 안전 |
| UI | Preact + 자체 CSS | React, Svelte, 바닐라 | 3KB급, 훅 편의, 빌드 단순 (React도 무방) |
| 빌드 | Vite | esbuild 직접, Next | 표준·빠름 |
| 렌더 | Canvas 2D 직접 | html-to-image, satori | measureText 기반 자동 맞춤·대비 계산 ([[ADR-0002-렌더링-Canvas2D-jsPDF]]) |
| PDF | jsPDF | print CSS, 서버 PDF | 클라이언트 생성, 규격 mm 지정 |
| 폰트 | 교보손글씨2019 TTF 원본 `@font-face` | woff2 변환 | 라이선스 "포맷 변경 금지" ([[ADR-0004-폰트-원본TTF-자체호스팅]]) |
| 상태 | 자체 store + localStorage | zustand, redux | 화면 1개, 상태 단순 (REQ-011) |
| 배경 검색 | Wikimedia Commons 기본(무키) + Unsplash/Pexels 키 우선 | Pixabay | 키 없이도 동작 + 품질 옵션 ([[ADR-0003-배경-소스-하이브리드]]) |
| 테스트 | Vitest + Playwright | Jest, Cypress | Vite 네이티브, E2E 다운로드 검증 |
| 배포 | Cloudflare Pages + Workers | Vercel | 무료·무제한 대역폭 |

## 4. 아키텍처

```
┌─────────────── 브라우저 (정적 SPA) ───────────────┐
│ 입력 폼 ── 상태 store ── 템플릿 레지스트리        │
│     │            │              │                │
│     └──────→ 렌더러 (Canvas 2D) ←┘               │
│                │  ├ 배경 레이어 (이미지/절차적)   │
│                │  ├ 스크림·블러·밝기              │
│                │  ├ 텍스트 레이어 (자동 맞춤)     │
│                │  └ 장식 레이어                  │
│                └→ 미리보기 캔버스 / 내보내기      │
│                        ├ PNG (300dpi)            │
│                        ├ JPG (공유 프리셋)        │
│                        └ jsPDF                    │
└──────────────┬───────────────────────────────────┘
               │ fetch (/api/backgrounds?q=교회)
        ┌──────▼──────────┐
        │ Cloudflare Worker │  키 보관, 한→영 매핑, 응답 정규화
        └──────┬──────────┘
               ├→ Unsplash API
               └→ Pexels API (폴백)
```

## 5. 데이터 모델

```ts
type Category = 'qt' | 'notice' | 'memo';
type FormatId = 'postit' | 'card' | 'postcard';
// postit 76×76mm, card 105×148mm, postcard 148×100mm

interface Template {
  id: string;                 // 'qt-postcard-01'
  category: Category;
  format: FormatId;
  textArea: { x: number; y: number; w: number; h: number }; // 0~1 비율
  align: 'left' | 'center' | 'right';
  fields: FieldDef[];         // 카테고리별 필드
  decorations?: Decoration[]; // 테이프·스티커·라인
  defaultStyle: Partial<TextStyle>;
}

interface Doc {
  category: Category;
  format: FormatId;
  templateId: string;
  fields: Record<string, string>;   // qt: {date, body, ref, note} / notice: {title, when, where, who, body, contact} / memo: {body}
  background: Background;
  style: TextStyle;
}

type Background =
  | { type: 'curated'; id: string; tags: string[] }                       // 기본 라이브러리 30종
  | { type: 'procedural'; seed: number; palette: string[] }               // 그라데이션·수채화
  | { type: 'search'; url: string; thumb: string; source: 'unsplash'|'pexels';
      credit: { name: string; link: string } }                            // 크레딧 자동 표시
  | { type: 'upload'; dataUrl: string };                                  // 내 사진

interface TextStyle {
  textColor: string;                                   // 자동 계산 or 사용자 지정
  scrim: { color: string; opacity: number };           // 0~0.7
  blur: number;                                        // 0~20px
  brightness: number;                                  // -50~+50
  anchor: 'tl'|'tc'|'tr'|'ml'|'mc'|'mr'|'bl'|'bc'|'br';
  paperLayer: boolean;                                 // 반투명 종이 박스
  shadow: boolean;
  autoContrast: boolean;                               // 기본 true
}
```

## 6. 템플릿 2축 구조 (v1: 9조합 × 1종)

| 카테고리 ＼ 규격 | 포스트잇 76×76 | 카드 105×148 | 엽서 148×100 |
|---|---|---|---|
| QT | 말씀 한 구절 + 날짜 | 대표 레이아웃(중앙 정렬) | 말씀 + 출처 하단 |
| 안내장 | 미니 공지 | 대표 레이아웃(제목+목록) | 정보형 가로 배치 |
| 일반메모 | 대표 레이아웃(자유 배치) | 손글씨 카드 | 여백 넉넉한 엽서 |

템플릿 레지스트리는 코드가 아닌 **JSON 객체 배열**로 정의 → 디자인 추가/수정이 코드 변경 없이 가능.

## 7. 렌더링 파이프라인

```
render(doc):
  1. 폰트 로드 보장: await document.fonts.load('64px "KyoboHandwriting2019"')
  2. 캔버스 크기 = 규격(mm→px, 배율 = 목표dpi/25.4)
  3. drawBackground()
     - image/절차적 그리기, cover-fit
     - ctx.filter = `blur(${blur}px) brightness(${100+brightness}%)`
  4. drawScrim(): rgba 오버레이 (autoContrast면 여기서 계산값 사용)
  5. fitText():   // REQ-004
     - lineHeight = fontSize * 1.6
     - wrapText(): 공백 기준 + 한글 음절 단위 폴백
     - 초과 시 fontSize 2px씩 감소, 최소 14px까지
     - 그래도 초과 → 말줄임 + 경고 배지
  6. drawText(): 그림자/외곽선 옵션, 정렬·앵커
  7. drawDecorations()
```

### 자동 대비 알고리즘 (REQ-016)

```
1. 텍스트 영역만 64×64로 축소 샘플링
2. 상대휘도 L = 0.2126R' + 0.7152G' + 0.0722B'   (sRGB 선형화)
3. 글씨색 후보 {#1A1A1A, #FFFFFF} 중 대비비 높은 쪽 선택
   contrast = (Lmax+0.05)/(Lmin+0.05)
4. contrast < 4.5 이면 스크림 불투명도 5%씩 증가 (최대 70%)
5. 그래도 < 4.5 → 그림자 ON (blur 0.4em, 검정 40%)
6. 결과: {textColor, scrim.opacity, shadow} 를 style에 반영 (사용자가 수동 변경 시 autoContrast=false)
```

## 8. 배경 소스 파이프라인

| 소스 | 구현 | 비고 |
|---|---|---|
| 기본 라이브러리 | 자체 제작 30종 (SVG 그라데이션·수채화·종이질감·꽃·하늘) | 번들 포함, 오프라인 |
| 절차적 | 시드 기반 그라데이션+노이즈+브러시 | 새로고침마다 다른 변형 |
| 키워드 검색 | Worker → Unsplash(키 있으면) → Pexels(키 있으면) → Wikimedia Commons(기본) | 한→영 사전 47개, `cross/church/christmas/...`, 크레딧 자동 표시, User-Agent 필수 |
| 내 사진 | `<input type="file">` → createImageBitmap, EXIF 회전 보정 | 5MB 제한, 자동 리사이즈 |

- 검색 이미지는 `crossorigin="anonymous"`로 로드(CORS) → 실패 시 Worker 바이너리 프록시 경유 (canvas taint 회피)
- 모든 배경에 스크림 + (선택) 블러 기본 적용

## 9. 내보내기 프리셋 (REQ-007/008/013)

| 프리셋 | 목적 | 크기 | 포맷 | 품질 |
|---|---|---|---|---|
| print-300 | 인쇄/실물 | mm × 300dpi (엽서 1748×1181) | PNG | 무손실 |
| share-1200 | 카톡·문자 | 장변 1200px, 원비율 | JPG | q90 |
| square-1080 | 카톡 프로필·배경 | 1080×1080 (재배치) | JPG | q90 |
| story-1350 | 인스타·스토리 | 1080×1350 | JPG | q90 |
| pdf | 보관·인쇄 | 규격 mm 1페이지 | PDF | 이미지 q92 |
| (옵션) share-api | 모바일 공유 시트 | 동일 파일 | Web Share API | — |

## 10. 파일 구조 (예정 코드 경로: `~/my_projects/hand_memo`)

```
hand_memo/
├── index.html
├── package.json / vite.config.ts / tsconfig.json
├── public/
│   ├── fonts/KyoboHandwriting2019.ttf      # 원본, 변환 금지
│   └── backgrounds/ (30종 webp)
├── src/
│   ├── main.tsx
│   ├── store.ts
│   ├── components/  (CategoryPicker, FormatPicker, FieldForm, BackgroundPanel,
│   │                 StylePanel, Preview, ExportPanel)
│   ├── render/      (renderer.ts, text-fit.ts, contrast.ts, layers.ts)
│   ├── templates/   (qt.ts, notice.ts, memo.ts, registry.ts)
│   ├── backgrounds/ (curated.ts, procedural.ts, search.ts, upload.ts)
│   ├── export/      (presets.ts, png.ts, jpg.ts, pdf.ts)
│   └── data/keyword-map.json
├── worker/          (index.ts — /api/backgrounds)
├── tests/           (unit/*.test.ts, e2e/*.spec.ts)
└── design_v1.md     # 이 문서 사본
```

## 11. 마일스톤

| 단계 | 내용 | 연결 REQ |
|---|---|---|
| M1 | 스캐폴드, 폰트 로드, 빈 캔버스+텍스트 렌더 | REQ-001, 003, 009 |
| M2 | 규격 3종, 템플릿 9조합, 자동 맞춤 | REQ-002, 004, 014 |
| M3 | 배경 4소스 + Worker 검색 | REQ-005, 006, 015 |
| M4 | 자동 대비 + 스타일 패널 | REQ-016 |
| M5 | 내보내기 프리셋 + 반응형 + 로컬 저장 | REQ-007, 008, 010, 011, 013 |
| M6 | 검증(TEST-01~12), 라이선스 점검 | REQ-012 |

## 12. 위험 요소

| 위험 | 영향 | 대응 |
|---|---|---|
| 폰트 라이선스 재해석 (TTF 서빙이 "임베딩"인지) | 서비스 중단 | 배포 전 교보문고 확인 1회, 확인 결과를 ADR-0004에 기록 |
| TTF 3~5MB 로딩 지연 (모바일) | 첫 렌더 지연 | `font-display: swap` + 로딩 스피너 + 로컬 캐시 |
| 카톡 자동 압축으로 글씨 뭉개짐 | 공유 품질 | share-1200 프리셋 + 최소 글자크기 가이드 (TEST-12) |
| 한→영 키워드 매핑 품질 | 검색 결과 무관 | 사전 확장 + 검색어 그대로 전달 병행 |
| Unsplash/Pexels 레이트리밋 | 검색 실패 | Pexels 폴백 + 5분 캐시 |
| iOS Safari 캔버스 메모리 | 다운로드 실패 | 300dpi 출력은 데스크톱 권장 안내, 기기 감지 |
| 외부 이미지 CORS/taint | 저장 실패 | crossorigin 로드 + Worker 프록시 폴백 |

## 13. 결정 필요 (사용자 승인)

- [ ] **앱 구조 A안** (정적 SPA + Cloudflare Worker) — ADR-0001
- [ ] **렌더링 Canvas 2D + jsPDF** — ADR-0002
- [ ] **배경 하이브리드 4소스, AI 생성은 v2** — ADR-0003
- [ ] **폰트 원본 TTF 자체 호스팅** — ADR-0004
- [ ] **템플릿 9조합(3×3)으로 v1 시작**
- [ ] **코드 위치 `~/my_projects/hand_memo`**
