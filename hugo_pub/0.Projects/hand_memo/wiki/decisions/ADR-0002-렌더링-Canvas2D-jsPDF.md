---
type: decision
title: "ADR-0002 렌더링 — Canvas 2D 직접 그리기 + jsPDF"
status: accepted
version: v1
tags: [렌더링, 캔버스, PDF]
sources:
  - "https://developer.mozilla.org/ko/docs/Web/API/CanvasRenderingContext2D/measureText"
related:
  - "[[v1 계획]]"
  - "[[웹-렌더링-기술-비교]]"
  - "[[ADR-0001-앱-구조-정적SPA-워커]]"
created: "2026-12-10"
updated: "2026-12-10"
---

# ADR-0002 렌더링 — Canvas 2D 직접 그리기 + jsPDF

## 배경
핵심 요구는 ①긴 글 자동 맞춤(REQ-004) ②자동 대비(REQ-016) ③미리보기=출력 픽셀 일치(REQ-009) ④300dpi PNG + PDF(REQ-007/008).
DOM 스크린샷 방식은 폰트 로드 타이밍·CORS·화질 문제가 잦고, 자동 맞춤을 위해 결국 폰트 측정을 따로 해야 한다.

## 선택지
| 선택지 | 장점 | 단점 |
|---|---|---|
| A. Canvas 2D 직접 | 측정 API 그대로, 완전 제어, 의존성 0, 출력=미리보기 | 레이아웃 직접 계산 |
| B. html-to-image / html2canvas | CSS로 디자인, 개발 빠름 | 웹폰트 미적용 사례, iOS 화질·메모리, 자동 맞춤 별도 |
| C. 서버 satori + resvg | 품질 일정, 한글 서브셋 제어 | 서버 필요, CSS 부분 지원 |
| D. 서버 Playwright 캡처 | 브라우저 동일 결과 | 서버 무겁고 느림, 무료 티어 부담 |

## 결정
**A안: Canvas 2D 직접 그리기. PDF는 캔버스 PNG를 jsPDF에 삽입.**

## 이유
- `measureText` 기반 줄바꿈·크기 축소가 REQ-004의 구현 그 자체
- 자동 대비(REQ-016)도 텍스트 영역 픽셀 샘플링으로 자연스럽게 구현
- 미리보기 캔버스와 출력 캔버스가 같은 함수 → 픽셀 일치 보장
- 서버 불필요 → REQ-005(Q5) "브라우저 로컬 처리" 충족

## 영향
- 바뀌는 문서/모듈: `design_v1.md` §7, `시스템-아키텍처`
- 관련 요구사항: REQ-002, REQ-004, REQ-007, REQ-008, REQ-009, REQ-016
- 주의: 한글 줄바꿈은 음절 단위 폴백 필수(공백 없는 문자열 대비)

## 근거
- [[웹-렌더링-기술-비교]]
