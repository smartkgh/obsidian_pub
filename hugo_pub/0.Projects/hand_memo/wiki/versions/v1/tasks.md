---
type: tasks
title: v1 작업 목록
aliases:
  - "v1 작업 목록"
status: in-progress
version: v1
tags: [개발]
related:
  - "[[v1 계획]]"
  - "[[모듈-구성]]"
created: "2026-12-10"
updated: "2026-12-10"
---

# v1 작업 목록

코드 위치: `~/my_projects/hand_memo`

| 완료 | ID | 작업 | REQ | 코드 위치 | 비고 |
|---|---|---|---|---|---|
| [x] | TASK-01 | 스캐폴드 (Vite+TS+Preact), 타입 모델 | REQ-001 | `package.json`, `src/types.ts` | M1 |
| [x] | TASK-02 | 폰트 로딩·@font-face (원본 TTF 우선, woff 폴백) | REQ-003 | `src/styles.css`, `src/types.ts` ensureFont | M1 |
| [x] | TASK-03 | 텍스트 자동 맞춤 (줄바꿈·축소·말줄임) | REQ-004 | `src/render/text-fit.ts` | M1 |
| [x] | TASK-04 | 렌더 파이프라인 (배경→스크림→종이→텍스트→장식→크레딧) | REQ-001, 009 | `src/render/renderer.ts` | M1 |
| [x] | TASK-05 | 자동 대비 (상대휘도 → 글씨색·스크림 4.5:1) | REQ-016 | `src/render/contrast.ts` | M4 |
| [x] | TASK-06 | 템플릿 9조합 레지스트리 (3카테고리×3규격) | REQ-002, 014 | `src/templates/registry.ts` | M2 |
| [x] | TASK-07 | 기본 배경 30종 (절차적 그리기) + 카테고리 추천 | REQ-005, 006 | `src/backgrounds/curated.ts` | M3 |
| [x] | TASK-08 | 키워드 검색 (Wikimedia 기본 / Unsplash·Pexels 키) + 한→영 사전 | REQ-015 | `src/server/search.ts`, `src/data/keyword-map.json` | M3 |
| [x] | TASK-09 | 검색·이미지 프록시 (Worker + dev 미들웨어 동일 라우트) | REQ-015 | `worker/index.ts`, `vite.config.ts` | M3 |
| [x] | TASK-10 | 사진 업로드 배경 | REQ-015 | `src/backgrounds/load.ts`, `src/app.tsx` | M3 |
| [x] | TASK-11 | 내보내기 프리셋 5종 (300dpi PNG/JPG×3/PDF) | REQ-007, 008, 013 | `src/export/presets.ts`, `src/export/export.ts` | M5 |
| [x] | TASK-12 | 스타일 패널 (자동대비·색·스크림·흐림·밝기·위치·종이·그림자) | REQ-016 | `src/app.tsx` | M4 |
| [x] | TASK-13 | 반응형 레이아웃 (940px 이하 상하 배치) | REQ-010 | `src/styles.css` | M5 |
| [x] | TASK-14 | 로컬 저장·복원 (localStorage) | REQ-011 | `src/store.ts` | M5 |
| [x] | TASK-15 | 단위 테스트 22개 (맞춤·대비·해상도) | REQ-004, 007, 016 | `tests/*.test.ts` | M6 |
| [ ] | TASK-16 | Playwright E2E (다운로드·375px 뷰포트) | REQ-010, 013 | `tests/e2e` | 미착수 |
| [ ] | TASK-17 | 교보문고 라이선스 확인 후 ADR-0004 기록 | REQ-012 | — | 공식 TTF 반영은 완료, 문의만 남음 |
| [x] | TASK-18 | Cloudflare Pages + Functions 배포 | — | `functions/api/*`, `package.json` deploy | https://hand-memo.pages.dev |

## 진행 메모
- 2026-12-10: M1~M6 핵심 구현 완료. `tsc` 0 errors, Vitest 22/22 통과, `vite build` 성공.
- 브라우저 검증: QT/안내장/일반메모 전환, 규격 1:1·105:148·148:100 전환, 검색 24건 + 크레딧 표시, 사진 배경 + 자동 대비(4.83:1, 16.89:1), 내보내기 PNG 2.0MB / JPG 122KB / PDF 229KB 생성 확인.
- Openverse는 2026-12-10 현재 401을 반환해 기본 검색을 Wikimedia Commons로 변경 (ADR-0003 구현 메모).
