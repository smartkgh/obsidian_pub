---
type: decision
title: "ADR-0004 폰트 원본 TTF 자체 호스팅"
status: accepted
version: v1
tags: [폰트, 라이선스]
sources:
  - "raw/research/2026-12-10-교보손글씨-2019-라이선스.md"
related:
  - "[[v1 계획]]"
  - "[[교보손글씨-2019-라이선스]]"
created: "2026-12-10"
updated: "2026-12-10"
---

# ADR-0004 폰트 원본 TTF 자체 호스팅

## 배경
교보손글씨 2019 라이선스는 인쇄·웹·**서버 내 폰트 탑재(임베딩)** 를 허용하지만,
**수정·디지털 포맷 변경·재배포·재판매**를 금지한다. ([[교보손글씨-2019-라이선스]])

## 선택지
| 선택지 | 장점 | 단점 |
|---|---|---|
| A. 원본 TTF 자체 호스팅, `format('truetype')` | 문언 그대로 "수정 없는 탑재", 변환 없음 | 파일 3~5MB, 첫 로딩 느림 |
| B. TTF→WOFF2 변환 후 서빙 | 로딩 1MB 미만 | "디지털 포맷 변경" 금지 조항 위반 소지 |
| C. 제3자 CDN(눈누 jsDelivr) 링크 | 간편, 용량 888KB | 제3자 재배포물 이용 논란, 외부 의존 |
| D. Google Fonts류 오픈 폰트로 대체 | 라이선스 자유 | 요구 폰트가 아님(프로젝트 목적 상실) |

## 결정
**A안: 원본 TTF를 그대로 정적 자산으로 자체 호스팅.**
- `@font-face { font-family: 'KyoboHandwriting2019'; src: url('/fonts/KyoboHandwriting2019.ttf') format('truetype'); font-display: swap; }`
- 폰트 파일을 사용자에게 **다운로드시켜 주는 UI/엔드포인트 금지**
- 배포 전 교보문고 고객센터(1544-1900)에 TTF 웹 서빙 허용 확인 1회, 결과를 이 ADR에 기록

## 이유
- "변환 금지" 조항과 충돌 없이 "임베딩 허용" 조항을 그대로 쓸 수 있는 유일한 안전 조합
- 외부 CDN 재배포물 이용 리스크 제거
- 로딩 지연은 `font-display: swap` + 프리로드 + 서비스워커 캐시로 상쇄

## 영향
- 바뀌는 문서/모듈: `public/fonts/`, `design_v1.md` §7, TEST-01·TEST-11
- 관련 요구사항: REQ-003, REQ-012
- 확인 결과(승인/조건부)는 이 ADR "확인 기록" 절에 추가할 것

## 확인 기록
- 2026-12-10: 공식 원본 `KyoboHandwriting2019.ttf`(7.4MB, TrueType) `public/fonts/`에 반영, 운영 배포 완료. 전송 시 Cloudflare 자동 압축으로 1.46MB.
- (미완료) 교보문고(1544-1900) 문의 결과 기재 예정 — 정식 공개 전 필수

## 근거
- [[교보손글씨-2019-라이선스]]
