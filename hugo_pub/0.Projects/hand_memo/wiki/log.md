---
type: log
title: Log
---

# Log

작업 기록. 새 기록은 맨 아래에 추가하고 기존 기록은 고치지 않는다.

## [2026-11-25] version | 위키 템플릿 생성
- 변경: AGENTS.md, README.md, wiki/index.md, wiki/overview.md, templates/

## [2026-12-10] requirements | v1 요구사항 초안
- 변경: wiki/versions/v1/requirements.md, wiki/overview.md, wiki/index.md, AGENTS.md (0. 프로젝트 설정)
- 메모: REQ-001~012 작성. 열린 질문 Q1(배경 자동화)·Q2(폰트 라이선스)·Q4(템플릿 우선순위) 등 7건. 사용자 승인 대기.

## [2026-12-10] research | ①조사 — 폰트 라이선스·배경 방식·렌더링 기술
- 변경: raw/research/2026-12-10-교보손글씨-2019-라이선스.md, wiki/research/교보손글씨-2019-라이선스.md, wiki/research/배경-이미지-생성-방식-비교.md, wiki/research/웹-렌더링-기술-비교.md, wiki/index.md, wiki/overview.md
- 메모: 폰트는 웹·서버 임베딩 허용 확인(변환·재배포는 금지 → 원본 TTF 자체 호스팅). 배경은 큐레이션+절차적+업로드 기본, AI 생성은 서버 프록시 옵션 권장. 렌더링은 Canvas 2D+jsPDF 권장.
