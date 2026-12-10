---
type: verification
title: v1 검증 결과
status: done
version: v1
tags:
  - verify
sources:
  - raw/test-logs/2026-12-09-v1-TEST-pytest.log
  - raw/test-logs/2026-12-09-v1-TEST-01-02-07-09-실제OCR.log
  - raw/test-logs/2026-12-09-v1-TEST-03.log
  - raw/test-logs/2026-12-09-v1-TEST-04-05.log
  - raw/test-logs/2026-12-09-v1-TEST-06-11-화면.log
  - raw/test-logs/2026-12-09-v1-TEST-13.log
  - raw/test-logs/2026-12-09-v1-TEST-13-360px.log
  - raw/test-logs/2026-12-09-v1-TEST-14.log
  - raw/test-logs/2026-12-09-v1-TEST-15.log
related:
  - "[[versions/v1/test-plan|v1 검증 계획]]"
  - "[[versions/v1/requirements|v1 요구사항]]"
  - "[[표본-사진-정답-목록]]"
  - "[[중복-판정]]"
created: 2026-12-09
updated: 2026-12-10
---

# v1 검증 결과

> 결과를 있는 그대로 기록한다. 실패를 숨기지 않는다.

## 요약
- 실행일: 2026-12-09 (코드: `~/my_projects/book_catalog`, git 커밋 전 작업 트리. 사용자 요청으로 아직 커밋하지 않음)
- 통과 13 / 부분 통과 1 (TEST-07) / 실패 1 (TEST-09). 수동 확인 항목(TEST-11 Excel 앱, TEST-15 실제 휴대폰)은 사용자가 2026-12-10에 확인했다
- 자동 테스트 88개 모두 통과. 실제 OCR 끝-끝 실행은 깨끗한 임시 DB에서 했다.

## 결과
| ID | REQ | 결과 | 로그 | 비고 |
|---|---|---|---|---|
| TEST-01 | REQ-001 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-01-02-07-09-실제OCR.log`, pytest `test_01` | 실제 OCR: 4장 모두 `done`, 166초(장당 약 42초), 검토 행 63개(신규 62, 의심 1). 고유 책 제목 44/60(73.3%) |
| TEST-02 | REQ-001 | 통과 | 같은 로그, pytest `test_02`, `test_02b` | 실제 OCR 21개(20장 + 손상 1): 완료 20, 실패 1(`broken.jpeg`: "이미지 파일을 열 수 없습니다"), 809초(13.5분, 장당 40초). 진행 API가 한 장씩 늘어남 |
| TEST-03 | REQ-002 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-03.log` | 기본 설정에서 paddle(`PP-OCRv5_mobile_det` + `korean_PP-OCRv5_mobile_rec`)과 vision. `engines = ["paddle"]` 설정에서 paddle만. 외부 OCR API 호출 없음 |
| TEST-04 | REQ-003 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-04-05.log` | 66행 중 48행, **72.7%** (기준 70%). paddle만 71.2%, vision만 71.2% |
| TEST-05 | REQ-003 | 통과 | 같은 로그 | 출판사가 빈칸이거나 `?`인 책에 출판사를 채운 경우 0/10 |
| TEST-06 | REQ-004 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-06-11-화면.log`, pytest `test_06*` | 헤드리스 Chrome으로 검토 화면 조작: 제목 수정, 행 삭제, 행 추가 → 확정 → 목록과 엑셀에 반영됨 |
| TEST-07 | REQ-005 | **부분 통과** | 실제 OCR 로그, pytest `test_07` | 두 사진에 다 나온 책 6권 중 5권이 한 행으로 합쳐짐(인식 2회). 나머지 1권 "자기 결정"은 사진 003에서 OCR이 읽지 못해 합칠 대상이 없었음. 아래 "실패 및 조치" 참고 |
| TEST-08 | REQ-005 | 통과 | pytest `test_matching.py` (`test_series_never_auto`, `test_volume_number_protected`, `test_same_photo_rows_are_never_auto_merged`) | 철학 통조림, 시대예보, 10대 마주 시리즈가 자동으로 합쳐지지 않음 |
| TEST-09 | REQ-005 | **실패** | 실제 OCR 로그, pytest `test_09`, `test_09b` | 같은 4장을 다시 올리면 새 행 0개, 63행 모두 `기존` → 이 부분은 맞음. 하지만 확정 뒤 63권 중 **62권만** 중복 횟수가 +1 됨. 아래 "실패 및 조치" 참고. 사진에 없는 기존 책이 그대로인 것은 pytest `test_09b`로 통과 |
| TEST-10 | REQ-006 | 통과 | pytest `test_10_11_export_filters_and_columns` | `신규만` 파일에는 신규 행만, 전체 목록 파일에는 books 전체 |
| TEST-11 | REQ-007 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-06-11-화면.log` | 열 7개 확인. macOS 미리보기(Quick Look)에서 한글 정상(`raw/assets/2026-12-09-v1-TEST-11-엑셀-미리보기.png`). Microsoft Excel 앱에서 열리는 것을 사용자가 확인(2026-12-10) |
| TEST-12 | REQ-008 | 통과 | pytest `test_12_persist_and_import_roundtrip`, `test_first_run_creates_missing_data_folder` | 앱을 다시 켜도 목록 유지. 내보낸 엑셀을 가져오면 새 행 0개 |
| TEST-13 | REQ-009 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-13.log`, `...-TEST-13-360px.log` | 인터페이스: `OcrEngine`, `FileStorage`, `JobQueue`(Protocol)와 DB(SQLAlchemy URL + Alembic). SQLite 전용 코드는 `PRAGMA`(WAL, foreign_keys)와 `render_as_batch` 두 곳뿐이고 모두 `url.startswith("sqlite")` 조건 안에 있음. 360px 폭에서 가로 넘침 없음. PostgreSQL 실제 접속은 사용자 결정으로 미룸 |
| TEST-14 | REQ-010 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-14.log` | `.venv`·`data`를 뺀 복사본에서 `uv sync` → `uv run book-catalog` → `localhost:8000` 200. uv 다운로드 캐시가 이미 있는 Mac이라 새 Mac보다 빠름(처음 설치 시간은 측정 안 함) |
| TEST-15 | REQ-011 | 통과 | `raw/test-logs/2026-12-09-v1-TEST-15.log` | `--lan`: 휴대폰 주소 출력, LAN 주소(192.168.0.150)로 화면 200, HEIC 사진 업로드 → 43초 뒤 15행 인식, 미리보기 JPEG. 옵션 없이 실행하면 LAN 주소는 연결 거부. 실제 휴대폰에서 접속해 카메라로 찍어 올리고 인식되는 것을 사용자가 사용해 확인(2026-12-10, 업로드 #6 `카메라_01.jpg`, 8행) |

## 실패 및 조치
| ID | 원인 | 조치 | 재검증 결과 |
|---|---|---|---|
| TEST-09 | **중복 판정 결함.** 업로드 #1의 사진 004에서 서로 다른 책 두 권이 둘 다 "철학통조림"으로 읽혔다. 같은 사진 보호 규칙 때문에 한 행이 `중복 의심`이 되었고, 확정할 때 "다른 책"으로 판단해 목록에 책 2권(id 61, 62)으로 들어갔다. 다시 올리자 두 행이 **모두 같은 책(61)** 에 `기존`으로 붙어 61은 +2, 62는 +0이 되었다. 원인은 기존 목록과 비교할 때 한 업로드의 여러 행이 같은 책 하나에 붙는 것을 막지 않는 것이다(`matching/service.py` `rematch_upload`) | **v1에서는 고치지 않음** (사용자 결정 2026-12-10: "일단 현재 상황대로 둬"). 고치려면 [[ADR-0003-중복-판정과-반영-시점]]에 "한 업로드 안에서 기존 책 하나에는 행 하나만 붙는다(점수 높은 순 1:1 배정, 이미 다른 행이 가져간 책은 다음 후보로)"를 더하고 코드와 테스트를 고쳐야 한다(설계 변경) | 미실행 |
| TEST-07 | 결함이 아니라 OCR 인식 한계. "자기 결정"이 사진 002에서만 읽혔고 003에서는 읽히지 않았다. 두 사진에서 모두 읽힌 5권은 모두 합쳐졌다. 검증 계획의 "겹친 8회"는 제목이 보이지 않는 책까지 센 숫자이고, 제목이 보이는 책만 세면 6권 6회다(계획의 숫자 오류). 채점 스크립트는 "나의 글로 세상을 1밀리미터라도…"를 정답과 짝짓지 못했지만(앞부분을 못 읽어 유사도 79), DB를 보면 두 사진의 행이 한 행으로 합쳐져 있다 | 기준은 바꾸지 않고 "부분 통과"로 기록한다. 인식률 개선은 v2 후보([[versions/v1/requirements\|REQ-003]] 변경 이유와 같음) | — |

## 관찰 (통과/실패와 별개)
- 저자 칸에 역자가 섞이는 경우: "사피엔스" 저자가 "조현욱 옮김 I 이태수"로 들어감. 세로줄(`|`)이 영문 `I`로 읽혀서 옮김 표지가 나뉘지 않았다. 검토 화면에서 고칠 수 있으며, 인식 개선 후보로 둔다.
- 휴대폰 카메라 업로드(2026-12-10, 사용자 실제 사용): 1장 처리에 4분 55초가 걸렸다. 업로드 10초 뒤 Mac이 잠자기(Idle Sleep)에 들어갔다가 4분 28초 뒤에 깨어나 마저 처리했다(macOS `pmset -g log`와 DB의 photos.started_at/finished_at으로 확인). 실제 인식 시간은 약 30초다. 지금은 사진 한 장의 인식 시간에 제한(타임아웃)이 없다. 처리하는 동안 잠자기를 막는 것과 사진별 시간 제한은 제안했지만, 사용자 결정(2026-12-10)으로 v1에서는 바꾸지 않는다. 당장은 `caffeinate -i uv run book-catalog --lan`으로 실행하면 피할 수 있다.
- 처리 속도: 장당 약 40초(Paddle + Vision, 0/90/270° 세 방향). 20장이면 약 13~14분.
