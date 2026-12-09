---
type: module
title: OCR 엔진
tags:
  - ocr
sources: []
related:
  - "[[ADR-0001-OCR-엔진-구성]]"
  - "[[인식-파이프라인]]"
created: 2026-12-09
updated: 2026-12-09
---

# OCR 엔진

> 항상 최신 코드 상태를 반영한다.

## 역할
설정에 적힌 이름으로 OCR 엔진을 만들고, 이미지 한 장에서 글자 상자(`TextBox`)를 뽑는다.

## 코드 위치
- `~/my_projects/book_catalog/src/book_catalog/ocr/`

## 주요 구성
| 이름 | 설명 |
|---|---|
| `base.TextBox` | 글자, 꼭짓점 4개(원본 좌표), 신뢰도, 엔진, 회전 각도 |
| `base.OcrEngine` | `recognize(image) -> list[TextBox]` 인터페이스 |
| `paddle.PaddleEngine` | det `PP-OCRv5_mobile_det`, rec `korean_PP-OCRv5_mobile_rec`. 모델은 처음 쓸 때 한 번 불러오고, 스레드 잠금으로 동시 사용을 막는다 |
| `vision.VisionEngine` | macOS Vision (ko-KR, en-US, accurate). macOS가 아니면 만들 때 오류가 나고, `build_engines`가 건너뛴다 |
| `build_engines(names)` | `["paddle", "vision"]` 등 이름 목록 → 엔진 목록 |

## 의존 관계
- 사용하는 모듈: 없음 (paddleocr 3.8.0, paddlepaddle 3.3.1, pyobjc-framework-Vision)
- 사용되는 곳: [[인식-파이프라인-모듈]], `bench/cache_ocr.py`

## 관련 요구사항 / 결정
- REQ-002, REQ-009
- [[ADR-0001-OCR-엔진-구성]]

## 변경 이력
| 버전 | 변경 내용 |
|---|---|
| v1 | 최초 구현 (2026-12-09) |
