---
type: log
title: Log
---

# Log

작업 기록. 새 기록은 맨 아래에 추가하고 기존 기록은 고치지 않는다.

## [2026-11-25] version | 위키 템플릿 생성
- 변경: AGENTS.md, README.md, wiki/index.md, wiki/overview.md, templates/

## [2026-12-09] requirements | v1 요구사항 초안 작성, 프로젝트 설정
- 변경: AGENTS.md(0. 프로젝트 설정), wiki/overview.md, wiki/index.md, wiki/versions/v1/requirements.md
- 메모: 사용자 답변을 바탕으로 작성. 결과물은 웹 업로드 → 무료 한국어 OCR → 중복 확인·필터 → xlsx이고, 필드는 제목·저자·역자·출판사(안 보이면 빈칸)이다. 표본 사진 4장(raw/assets)에서 세로쓰기 책등과 사진 간 겹침을 확인했다. 열린 질문 4개는 승인을 기다린다.

## [2026-12-09] requirements | v1 열린 질문 답변 반영
- 변경: wiki/versions/v1/requirements.md (REQ-003, 005, 007, 008 수정, REQ-009, 010 추가)
- 메모: 인식률 목표는 제목 80%로 정했다. 저장소는 SQLite에 엑셀 가져오기를 보조로 둔다. 빠진 책은 표시하지 않고 중복만 센다. 실행은 localhost로 하고 인터넷 확장을 고려한다.

## [2026-12-09] requirements | v1 요구사항 승인
- 변경: wiki/versions/v1/requirements.md (REQ-001 수용 기준 보강: 최소 20장, 진행 표시, 실패 격리 / status done)
- 메모: 사용자가 승인했다. REQ-005 "중복 횟수" 해석도 확인했다. ① 조사 단계를 시작한다.

## [2026-12-09] research | 무료 OCR 엔진 비교 실험
- 변경: raw/research/2026-12-09-ocr-엔진-비교-실험/ (원본), wiki/research/OCR-엔진-비교.md, wiki/research/표본-사진-정답-목록.md, wiki/concepts/책등-글자-방향.md, index.md, overview.md
- 메모: 제목 인식률은 Vision 76.1%, PaddleOCR 71.6%, EasyOCR 17.9%, Tesseract 13.4%였고, Vision과 PaddleOCR을 합치면 80.6%다. 이 점수는 책 단위 분리 전의 상한값이다. paddlepaddle 3.0에서는 실패해서 3.3.1로 올렸다. 정답표 `?` 항목은 사용자 확인이 필요하다.

## [2026-12-09] design | v1 설계안 작성
- 변경: decisions/ADR-0001~0004, architecture/시스템-구조.md, 인식-파이프라인.md, 데이터-모델.md, versions/v1/plan.md, versions/v1/test-plan.md, index.md, overview.md
- 메모: 사용자가 조사 결과 수준(약 80%)을 받아들였다. 설계는 PaddleOCR과 Vision 병행, x 군집으로 책 분리, 3단계 중복 판정과 확정 후 반영, FastAPI·SQLAlchemy·DB 대기열이다. 승인을 기다린다.

## [2026-12-09] design | PostgreSQL 검증 연기, 작업 일시 중단
- 변경: versions/v1/test-plan.md (TEST-13), decisions/ADR-0004, overview.md("다음에 이어서 할 일")
- 메모: 사용자 결정으로 PostgreSQL 실제 검증은 인터넷 확장 때 한다. 사용자가 퇴근해서 작업을 멈췄다. ② 설계는 아직 승인 전이다.

## [2026-12-09] design | v1 설계 승인
- 변경: versions/v1/plan.md (승인 체크), decisions/ADR-0001~0004 (accepted), architecture/* (승인 표시), index.md
- 메모: 사용자가 설계를 승인했다. 노트북을 켜 둔 채 퇴근하는 동안 ③ 개발 1~3단계(책 단위 인식률 측정)까지 진행하고, 목표에 못 미치면 멈추고 기록하기로 했다.

## [2026-12-09] develop | TASK-01~08 구현, 책 단위 인식률 중간 측정
- 변경: versions/v1/tasks.md(새로 만듦), modules/ocr-엔진.md, modules/인식-파이프라인-모듈.md, decisions/ADR-0002(구현 메모), architecture/인식-파이프라인.md, architecture/시스템-구조.md, overview.md, index.md, raw/test-logs/2026-12-09-v1-TEST-04-중간측정.log
- 메모: 코드는 ~/my_projects/book_catalog(src/book_catalog)에 있고 아직 커밋 전이다. 책 단위 제목 인식률은 72.7%(48/66)로 목표 80%에 못 미친다. 합의한 대로 여기서 멈추고 사용자 결정을 기다린다. 책 분리 방식은 ADR-0002 선택지 A 안에서 union-find를 기울기 보정 1차원 분리로 바꿨다.

## [2026-12-09] requirements | REQ-003 인식률 목표 변경 (80% → 70%)
- 변경: versions/v1/requirements.md (변경 표에 REQ-003, REQ-004 추가), versions/v1/test-plan.md (TEST-04 기준), overview.md
- 메모: 사용자가 현재 인식률(72.7%)을 받아들였다. 인식 뒤 목록을 보는 화면을 원한다고 명시했다(REQ-004 검토 화면 + 전체 목록 화면). TASK-09부터 다시 진행한다.

## [2026-12-09] develop | TASK-09~15 구현 완료 (중복 판정, 대기열, API, 화면, 엑셀, README, 테스트)
- 변경: versions/v1/tasks.md(status done), modules/중복-판정.md, modules/웹-앱.md(새로 만듦), decisions/ADR-0003(구현 메모: 같은 사진 보호), index.md, overview.md
- 메모: 자동 테스트 87개가 통과했다. 실제 OCR 처음부터 끝까지 확인: 4장을 약 2분 40초에 처리해 고유 도서 75.0%, 확정 63권, 엑셀까지 받았다. 실제 실행에서 찾은 문제 6건을 고쳤다(tasks.md 진행 메모). 코드는 아직 커밋 전이다. ④ 검증은 승인을 기다린다.

## [2026-12-09] requirements | REQ-011 추가 (같은 와이파이 휴대폰 접속)
- 변경: versions/v1/requirements.md (REQ-011, 범위), decisions/ADR-0005(새로 만듦), versions/v1/tasks.md (TASK-16), versions/v1/test-plan.md (TEST-15), index.md
- 메모: 사용자 요청. 로그인이 없으므로 `--lan` 옵션을 줄 때만 네트워크에 연다. 사용자가 ④ 검증 진행을 승인했고, git 커밋은 하지 말라고 했다.

## [2026-12-09] develop | TASK-16 완료 (같은 와이파이 휴대폰 접속, 카메라 버튼, HEIC)
- 변경: versions/v1/tasks.md (TASK-16 완료, status done), modules/웹-앱.md
- 메모: `uv run book-catalog --lan` 으로 실행하면 휴대폰 주소를 터미널과 화면에 보여 준다. 터치 기기에서는 "카메라로 찍기" 버튼으로 한 장씩 찍어 모은다. 자동 테스트는 88개. 화면 확인 중 `hidden` 속성이 CSS에 덮이는 문제를 찾아 고쳤다.

## [2026-12-09] verify | v1 검증 (TEST-01~15)
- 변경: versions/v1/verification.md (새로 만듦), index.md, raw/test-logs/2026-12-09-v1-TEST-*.log 9개, raw/assets/2026-12-09-v1-TEST-*.png 4개
- 메모: 통과 13, 부분 통과 1(TEST-07, OCR이 한 권을 못 읽음), 실패 1(TEST-09). TEST-09는 중복 판정 결함이다: 한 업로드의 여러 행이 기존 책 하나에 함께 붙을 수 있어, 제목이 같게 읽힌 책 2권 중 1권의 중복 횟수가 오르지 않았다. 설계 변경(ADR-0003)이 필요해 사용자 결정을 기다린다. TEST-11(Excel 앱)과 TEST-15(실제 휴대폰)는 사용자 수동 확인이 남았다. TEST-13 로그는 처음 만들 때 셸 glob 오류로 검색이 비어 있어서, 만든 직후 같은 이름으로 다시 썼다. git 커밋은 하지 않았다(사용자 요청).

## [2026-12-10] query | 휴대폰 업로드가 느린 원인, 인식 타임아웃
- 변경: versions/v1/verification.md (TEST-09 조치, 관찰 항목)
- 메모: 휴대폰 카메라 사진 1장 처리에 4분 55초가 걸린 것은 Mac 잠자기 때문이다(실제 인식은 약 30초). 지금은 인식 타임아웃이 없다. 처리 중 잠자기를 막는 것, 사진별 시간 제한, TEST-09 결함 수정을 제안했다. 사용자는 "일단 현재 상황대로 둬"라고 답했고, 코드는 바꾸지 않았다.

## [2026-12-10] verify | 수동 확인 완료 (TEST-11, TEST-15)
- 변경: versions/v1/verification.md (status done)
- 메모: 사용자가 내보낸 엑셀이 Excel 앱에서 잘 열린다고 확인했다. 휴대폰 카메라 업로드는 사용자가 실제로 써 봤다(업로드 #6). ④ 검증 끝. ⑤ 보고는 승인을 기다린다.
