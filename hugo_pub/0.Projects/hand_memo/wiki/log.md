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

## [2026-12-10] requirements | REQ-013·014 추가 (사용자 승인)
- 변경: wiki/versions/v1/requirements.md
- 메모: REQ-013 공유용 프리셋(카톡·문자·SNS), REQ-014 메시지 카테고리(QT/안내장/일반메모). Q3 해소.

## [2026-12-10] requirements | REQ-015 추가 (배경 키워드 검색)
- 변경: wiki/versions/v1/requirements.md, wiki/research/배경-이미지-생성-방식-비교.md (E안 추가)
- 메모: Unsplash/Pexels/Pixabay 검색으로 배경 선택. 한→영 키워드 매핑, 키 보호용 서버리스 프록시, Canvas taint 대응 필요.

## [2026-12-10] requirements | REQ-016 추가 (가독성 보장)
- 변경: wiki/versions/v1/requirements.md
- 메모: 자동 대비(상대휘도→글씨색·스크림, 4.5:1) + 수동 조정. 열린 질문 Q1~Q7 정리(해소 4건, 설계 제안 3건).

## [2026-12-10] design | ②설계 — 설계안·ADR 4건·계획·검증계획
- 변경: design_v1.md(루트), wiki/architecture/시스템-아키텍처.md, wiki/decisions/ADR-0001~0004, wiki/versions/v1/plan.md, wiki/versions/v1/test-plan.md, wiki/index.md
- 메모: 앱구조 A안(정적 SPA+Cloudflare Worker), Canvas 2D+jsPDF, 배경 4소스 하이브리드(AI는 v2), 폰트 원본 TTF 자체 호스팅. 템플릿 9조합. TEST-01~18. 사용자 승인 대기.

## [2026-12-10] develop | ③개발 — M1~M6 구현 완료
- 변경: `~/my_projects/hand_memo` 전체, wiki/versions/v1/tasks.md, wiki/modules/모듈-구성.md, wiki/index.md, wiki/overview.md, ADR-0003(구현 메모), raw/test-logs/2026-12-10-v1-unit.log
- 메모: ADR 4건 accepted. `tsc` 0 errors · Vitest 22/22 · build 성공. 브라우저 검증: 카테고리/규격 전환, 검색 24건+크레딧, 사진 배경 자동 대비 4.83:1, 밤하늘 16.89:1, PNG 2.0MB/JPG 122KB/PDF 229KB 다운로드 확인. Openverse 401 → Wikimedia 기본으로 교체. 남은 일: TASK-16(E2E), TASK-17(교보문고 확인), TASK-18(배포).

## [2026-12-10] develop | 운영 배포 — Cloudflare Pages
- 변경: `functions/api/backgrounds.ts`, `functions/api/image.ts`, `package.json`(deploy 스크립트), `public/fonts/KyoboHandwriting2019.ttf`, `.env`/`.env.example`, wiki/modules/모듈-구성.md, wiki/versions/v1/tasks.md, ADR-0004
- 메모: https://hand-memo.pages.dev 배포 (프로젝트 hand-memo, TASK-18 완료). 공식 TTF 반영(7.4MB→전송 1.46MB). UNSPLASH_ACCESS_KEY Pages 시크릿 등록 → 운영 검색 24건 전부 Unsplash. 폰 접속 확인 가능.
