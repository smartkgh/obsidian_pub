---
type: tasks
title: v1 작업 목록
status: done
version: v1
tags: []
related:
  - "[[versions/v1/plan|v1 계획]]"
created: 2026-12-09
updated: 2026-12-09
---

# v1 작업 목록

코드 경로: `~/my_projects/book_catalog` (패키지는 `src/book_catalog/`. 설계 문서의 `app/…`는 `src/book_catalog/…`에 해당한다)

| 완료 | ID | 작업 | REQ | 코드 위치 | 비고 |
|---|---|---|---|---|---|
| [x] | TASK-01 | 프로젝트 뼈대: uv, Python 3.12, FastAPI, 설정 파일, git | REQ-010 | `pyproject.toml`, `src/book_catalog/config.py` | |
| [x] | TASK-02 | DB 모델(SQLAlchemy)과 Alembic 이전 | REQ-008, REQ-009 | `src/book_catalog/db/` | |
| [x] | TASK-03 | `OcrEngine` 인터페이스, PaddleEngine, VisionEngine | REQ-002 | `src/book_catalog/ocr/` | |
| [x] | TASK-04 | 정답표 CSV와 벤치마크 도구 | REQ-003 | `bench/` | |
| [x] | TASK-05 | 파이프라인: 여러 방향 OCR, 좌표 복원, 상자 정리 | REQ-003 | `src/book_catalog/pipeline/orient.py`, `segment.py` | |
| [x] | TASK-06 | 파이프라인: 책 분리(x 군집) | REQ-003 | `src/book_catalog/pipeline/segment.py` | |
| [x] | TASK-07 | 파이프라인: 필드 나누기, 출판사 사전 | REQ-003 | `src/book_catalog/pipeline/fields.py`, `publishers_seed.py` | |
| [x] | TASK-08 | **책 단위 인식률 측정 및 중간 보고** | REQ-003 | `bench/` | **72.7% (48/66), 목표 80% 미달** → 중단하고 보고 |
| [x] | TASK-09 | 중복 판정(정규화, 3단계, 시리즈 보호, 합치기) | REQ-005 | `src/book_catalog/matching/` | |
| [x] | TASK-10 | 파일 저장소, 작업 대기열, 워커 | REQ-001, REQ-009 | `src/book_catalog/storage/`, `jobs/`, `services.py` | |
| [x] | TASK-11 | API: 업로드, 진행 상태, 후보 편집, 확정 | REQ-001, REQ-004, REQ-005 | `src/book_catalog/api/app.py` | |
| [x] | TASK-12 | 화면: 업로드·진행·검토·확정 (모바일 폭 대응) | REQ-001, REQ-004, REQ-006, REQ-009 | `src/book_catalog/web/` | |
| [x] | TASK-13 | 엑셀 내보내기(필터)·가져오기 | REQ-006, REQ-007, REQ-008 | `src/book_catalog/excel/` | |
| [x] | TASK-14 | README, 실행 명령 | REQ-010 | `README.md`, `config.example.toml`, `main.py` | |
| [x] | TASK-15 | 자동 테스트(pytest) | 전체 | `tests/` (87개) | |
| [x] | TASK-16 | 같은 와이파이 휴대폰 접속(`--lan`, 휴대폰 주소 출력·화면 안내), 카메라로 찍기 버튼, HEIC 사진 지원 | REQ-011 | `src/book_catalog/main.py`, `netinfo.py`, `pipeline/orient.py`, `api/app.py`, `web/` | ADR-0005 |

## 진행 메모
- 2026-12-09: 설계 승인. 사용자가 퇴근한 동안 TASK-01~08까지 진행하기로 했다.
- 2026-12-09: TASK-01~07을 구현하고 TASK-08(책 단위 인식률)을 측정했다. 원본: `raw/test-logs/2026-12-09-v1-TEST-04-중간측정.log`
  - 결과: Paddle+Vision **72.7%(48/66)**, Paddle만 71.2%, Vision만 71.2%. 목표 80%에 못 미쳐 약속대로 여기서 멈춘다.
  - 실패 18건: 책 분리·제목 조립 10건, OCR 오독 5건, 정답 정의 문제 3건 (자세한 내용은 [[ADR-0002-책등-단위-분리]] 구현 메모)
  - 조정 과정: 53% → (영문 원제 제외, 중복 줄 제거) 75%(사진 3장 기준) → 사진 4장 68% → (기울기 보정 1차원 분리) 70% → (열 단위 읽기 순서, 큰 글자 우선) 72.7%. 뒤로 갈수록 한 곳을 고치면 다른 곳이 틀려 표본 4장에 과적합되는 경향이 보였다.
  - 코드는 아직 커밋하지 않았다(사용자 요청 시 커밋).
- 2026-12-09 (이어서): 사용자 결정으로 REQ-003 목표를 70%로 바꾸고 TASK-09~15를 구현했다.
  - 자동 테스트 87개 통과 (`uv run pytest`, OCR 대신 표본 4장의 고정 결과 사용)
  - 실제 OCR로 처음부터 끝까지 확인(임시 DB): 표본 4장 업로드 → 약 2분 40초 → 검토 행 63개, 고유 도서 기준 제목 인식 45/60(75.0%) → 의심 1건 판정 → 확정 63권 → 엑셀 내려받기
  - 실제 실행에서 찾아 고친 문제: (1) 처음 실행할 때 data 폴더가 없으면 앱이 뜨지 않음 (2) 같은 사진의 두 책이 같은 제목으로 읽혀 자동으로 합쳐짐 → 같은 사진 보호 규칙 추가 (3) 한 줄의 "지음, 옮김"이 역자 칸에 통째로 들어감 (4) 4000px보다 큰 사진에서 강조 위치가 어긋남 (5) 휴대폰 폭에서 표가 화면을 넘침 (6) 강조 테두리가 너무 가늘어 보이지 않음 → 책등 확대 보기 추가
  - 설계와 다른 점: 행 "나누기"는 합쳐진 행 분리로 구현했다(한 행을 두 책으로 쪼개는 기능은 없고, 행 추가로 대신한다)
