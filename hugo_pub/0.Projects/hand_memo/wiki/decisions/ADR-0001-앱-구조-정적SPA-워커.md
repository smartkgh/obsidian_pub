---
type: decision
title: "ADR-0001 앱 구조 — 정적 SPA + Cloudflare Worker"
status: accepted
version: v1
tags: [아키텍처, 배포]
sources:
  - "https://developers.cloudflare.com/workers/"
related:
  - "[[v1 계획]]"
  - "[[시스템-아키텍처]]"
  - "[[ADR-0002-렌더링-Canvas2D-jsPDF]]"
created: "2026-12-10"
updated: "2026-12-10"
---

# ADR-0001 앱 구조 — 정적 SPA + Cloudflare Worker

## 배경
요구사항 대부분이 브라우저에서 끝난다(입력·렌더링·내보내기). 서버가 필요한 것은 배경 검색 API 키 보호 하나뿐이다.
그런데 검색 기능(REQ-015) 때문에 아예 없는 서버를 고를 수는 없다.

## 선택지
| 선택지 | 장점 | 단점 |
|---|---|---|
| A. Vite 정적 SPA + Cloudflare Worker | 번들 최소, CDN 서빙, 무료, 워커 분리로 키 보호 | 워커 코드 별도 배포 단위 |
| B. Next.js + Vercel | API Route 일체화, satori 등 서버렌더 확장 용이 | 프레임워크 오버헤드, SSR 불필요 |
| C. 단일 HTML + Netlify Function | 빌드 없음, 가장 단순 | 규모 커지면 유지보수 어려움, 테스트 곤란 |

## 결정
**A안: Vite + TypeScript + Preact SPA, Cloudflare Pages 배포, 검색 프록시는 Cloudflare Worker.**

## 이유
- REQ-001~011, 013, 014, 016은 전부 클라이언트에서 해결 가능
- 서버 요구가 "키 숨기기" 하나라 서버리스 프록시 1개가 최소 비용
- 정적 배포는 대역폭 무제한·콜드스타트 없음
- Canvas 직접 렌더링과 궁합이 좋음(번들 작을수록 첫 로딩 빠름, TTF 용량 상쇄)

## 영향
- 바뀌는 문서/모듈: `design_v1.md` §3–4, `시스템-아키텍처`
- 관련 요구사항: REQ-001, REQ-009, REQ-010, REQ-011, REQ-015
- 리스크: 워커 장애 시 검색만 불가(나머지 기능 정상) — 허용 가능

## 근거
- [[배경-이미지-생성-방식-비교]] (E안: 키 보호용 프록시 필요)
- [[웹-렌더링-기술-비교]] (Canvas 클라이언트 렌더 권장)
