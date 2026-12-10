---
type: plan
title: v1 계획
aliases:
  - "v1 계획"
status: draft
version: v1
tags: [설계, 웹앱]
related:
  - "[[v1 요구사항]]"
  - "[[시스템-아키텍처]]"
  - "[[ADR-0001-앱-구조-정적SPA-워커]]"
  - "[[ADR-0002-렌더링-Canvas2D-jsPDF]]"
  - "[[ADR-0003-배경-소스-하이브리드]]"
  - "[[ADR-0004-폰트-원본TTF-자체호스팅]]"
  - "[[v1 검증 계획]]"
created: "2026-12-10"
updated: "2026-12-10"
---

# v1 계획

## 개요
정적 SPA(Vite + TypeScript + Preact)에서 Canvas 2D로 템플릿을 렌더링해 PNG/JPG/PDF로 내보낸다.
배경 검색만 Cloudflare Worker 프록시(키 보호)를 거친다. 상세 설계는 프로젝트 루트 `design_v1.md`.

## 설계
- 아키텍처: [[시스템-아키텍처]]
- 관련 결정: [[ADR-0001-앱-구조-정적SPA-워커]], [[ADR-0002-렌더링-Canvas2D-jsPDF]], [[ADR-0003-배경-소스-하이브리드]], [[ADR-0004-폰트-원본TTF-자체호스팅]]

## 요구사항별 구현 방안
| REQ | 구현 방안 | 영향 받는 모듈 |
|---|---|---|
| REQ-001 | 카테고리별 입력 폼, 상태 store 즉시 반영 | components/FieldForm, store |
| REQ-002 | 규격 3종(76×76 / 105×148 / 148×100mm), 캔버스 비율 전환 | templates/registry, render/renderer |
| REQ-003 | 원본 TTF @font-face, document.fonts.load 후 렌더 | public/fonts, render/renderer |
| REQ-004 | measureText 기반 줄바꿈(음절 폴백) + 크기 단계 축소 | render/text-fit |
| REQ-005 | 자체 제작 배경 30종 + 절차적 변형 | backgrounds/curated, procedural |
| REQ-006 | 카테고리·문장 감성 태그 → 배경 추천 필터 | data/tag-map, BackgroundPanel |
| REQ-007 | 목표 dpi 배율 캔버스 → PNG Blob | export/png, presets |
| REQ-008 | 캔버스 PNG → jsPDF mm 페이지 삽입 | export/pdf |
| REQ-009 | store 변경 디바운스 100ms → 미리보기 재렌더 | store, Preview |
| REQ-010 | 모바일 상하 스택 레이아웃, 375px 기준 | components/*, CSS |
| REQ-011 | localStorage에 Doc 직렬화 저장·복원 | store |
| REQ-012 | 원본 TTF만 서빙, 폰트 다운로드 UI 금지, 크레딧 표기 | public/fonts, Worker |
| REQ-013 | 프리셋 5종(print-300/share-1200/square-1080/story-1350/pdf) | export/presets |
| REQ-014 | 카테고리 3 × 규격 3 = 9 템플릿 JSON, 필드 정의 분리 | templates/qt·notice·memo |
| REQ-015 | Worker → Unsplash(search) → Pexels 폴백, 한→영 사전 | worker/, backgrounds/search |
| REQ-016 | 상대휘도→글씨색·스크림 자동(4.5:1) + 슬라이더 수동 | render/contrast, StylePanel |

## 마일스톤
| 단계 | 내용 | REQ |
|---|---|---|
| M1 | 스캐폴드·폰트·기본 렌더 | 001, 003, 009 |
| M2 | 규격·템플릿 9조합·자동 맞춤 | 002, 004, 014 |
| M3 | 배경 4소스·Worker 검색 | 005, 006, 015 |
| M4 | 자동 대비·스타일 패널 | 016 |
| M5 | 내보내기 프리셋·반응형·로컬 저장 | 007, 008, 010, 011, 013 |
| M6 | 검증 TEST-01~12·라이선스 확인 | 012 |

## 위험 요소
| 위험 | 영향 | 대응 |
|---|---|---|
| 폰트 TTF 서빙 라이선스 해석 | 서비스 중단 | 배포 전 교보문고 확인, ADR-0004에 기록 |
| TTF 용량(3~5MB) | 첫 렌더 지연 | swap + preload + 캐시 |
| 카톡 압축 | 공유 품질 저하 | share-1200 프리셋, 최소 글자 크기 가이드 |
| 키워드 매핑 품질 | 검색 무관 결과 | 사전 확장 + 원문 병행 검색 |
| 외부 이미지 CORS | 저장 실패 | crossorigin + Worker 프록시 폴백 |
| iOS 메모리 | 300dpi 실패 | 기기 감지 안내, 데스크톱 권장 |

## 승인
- [x] 사용자 승인 (날짜: 2026-12-10) — 앱구조 A안, Canvas 2D+jsPDF, 배경 하이브리드, 원본 TTF, 9조합, 코드 위치 `~/my_projects/hand_memo`
