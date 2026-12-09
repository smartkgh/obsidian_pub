---
type: decision
title: ADR-0001 OCR 엔진 구성
status: accepted
version: v1
tags:
  - ocr
sources:
  - "raw/research/2026-12-09-ocr-엔진-비교-실험/"
related:
  - "[[OCR-엔진-비교]]"
  - "[[인식-파이프라인]]"
created: 2026-12-09
updated: 2026-12-09
---

# ADR-0001 OCR 엔진 구성

## 배경
REQ-002는 무료 한국어 OCR을, REQ-003은 제목 80% 인식을, REQ-009는 나중에 Linux 서버로 옮길 수 있는 구조를 요구한다. [[OCR-엔진-비교]] 결과 단독 엔진은 Vision 76.1%, PaddleOCR 71.6%로 80%에 못 미쳤고, 둘을 합쳐야 80.6%가 나왔다.

## 선택지
| 선택지 | 장점 | 단점 |
|---|---|---|
| A. PaddleOCR만 | 서버와 로컬이 같은 동작 | 표본 71.6%로 목표 미달 |
| B. Vision만 | 빠르다(4장 7초) | Mac 전용이라 서버로 옮길 수 없다. 세워 쌓은 세로쓰기를 못 읽는다 |
| C. PaddleOCR 기본 + Mac이면 Vision 결과 합치기 | 표본 80.6%. 서버에서는 Paddle만 써도 동작은 같다 | 엔진 두 개를 관리해야 한다. 서버 정확도는 Paddle 단독 수준이다 |
| D. 유료 클라우드 OCR | 정확도가 높을 수 있다 | REQ-002(무료)에 어긋난다 |

## 결정
C를 고른다. `OcrEngine` 인터페이스(`recognize(image) -> [TextBox(text, polygon, score)]`)를 두고 `PaddleEngine`과 `VisionEngine`을 구현한다. 설정의 `ocr.engines`에 쓸 엔진을 나열하며, 기본값은 macOS에서 `[paddle, vision]`, 그 밖의 OS에서 `[paddle]`이다.

## 이유
- 표본에서 목표를 넘은 유일한 조합이다.
- 두 엔진의 강점이 겹치지 않는다. Vision은 회전 쓰기에, Paddle은 세워 쌓은 세로쓰기에 강하다.
- 인터페이스로 나눠 두면 서버 확장 때 Vision을 빼거나 다른 엔진(예: Paddle server 모델)을 넣기 쉽다.

## 영향
- 바뀌는 문서/모듈: [[인식-파이프라인]], 외부 코드 `app/ocr/`
- 관련 요구사항: REQ-002, REQ-003, REQ-009
- 버전 고정: `paddleocr==3.8.0`, `paddlepaddle==3.3.1`. 3.0 조합에서는 실패했다. 인식 모델 `korean_PP-OCRv5_mobile_rec`은 이름으로 직접 지정한다.
- 서버 확장 때는 Paddle 단독 정확도를 높이는 작업이 따로 필요하다(v2 후보).

## 근거
- [[OCR-엔진-비교]]
