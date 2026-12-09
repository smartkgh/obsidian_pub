---
type: tasks
title: v1 작업 목록
status: in-progress
version: v1
tags: []
related:
  - "[[versions/v1/plan|v1 계획]]"
created: 2026-12-09
updated: 2026-12-09
---

# v1 작업 목록

코드 경로: `~/my_projects/book_catalog`

| 완료 | ID | 작업 | REQ | 코드 위치 | 비고 |
|---|---|---|---|---|---|
| [ ] | TASK-01 | 프로젝트 뼈대: uv, Python 3.12, FastAPI, 설정 파일, git | REQ-010 | `pyproject.toml`, `app/config.py` | |
| [ ] | TASK-02 | DB 모델(SQLAlchemy)과 Alembic 이전 | REQ-008, REQ-009 | `app/db/` | |
| [ ] | TASK-03 | `OcrEngine` 인터페이스, PaddleEngine, VisionEngine | REQ-002 | `app/ocr/` | |
| [ ] | TASK-04 | 정답표 CSV와 벤치마크 도구 | REQ-003 | `bench/` | |
| [ ] | TASK-05 | 파이프라인: 여러 방향 OCR, 좌표 복원, 상자 정리 | REQ-003 | `app/pipeline/` | |
| [ ] | TASK-06 | 파이프라인: 책 분리(x 군집) | REQ-003 | `app/pipeline/segment.py` | |
| [ ] | TASK-07 | 파이프라인: 필드 나누기, 출판사 사전 | REQ-003 | `app/pipeline/fields.py` | |
| [ ] | TASK-08 | **책 단위 인식률 측정 및 중간 보고** | REQ-003 | `bench/` | 3단계 끝 |
| [ ] | TASK-09 | 중복 판정(정규화, 3단계, 시리즈 보호, 합치기) | REQ-005 | `app/matching/` | |
| [ ] | TASK-10 | 파일 저장소, 작업 대기열, 워커 | REQ-001, REQ-009 | `app/storage/`, `app/jobs/` | |
| [ ] | TASK-11 | API: 업로드, 진행 상태, 후보 편집, 확정 | REQ-001, REQ-004, REQ-005 | `app/api/` | |
| [ ] | TASK-12 | 화면: 업로드·진행·검토·확정 (모바일 폭 대응) | REQ-001, REQ-004, REQ-006, REQ-009 | `app/web/` | |
| [ ] | TASK-13 | 엑셀 내보내기(필터)·가져오기 | REQ-006, REQ-007, REQ-008 | `app/excel/` | |
| [ ] | TASK-14 | README, 실행 명령 | REQ-010 | `README.md` | |
| [ ] | TASK-15 | 자동 테스트(pytest) | 전체 | `tests/` | |

## 진행 메모
- 2026-12-09: 설계 승인. 사용자가 퇴근한 동안 TASK-01~08까지 진행하기로 했다.
