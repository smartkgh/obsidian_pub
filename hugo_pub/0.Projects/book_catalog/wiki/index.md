---
type: index
title: Index
updated: 2026-12-09
---

# Index

위키 전체 목차. 에이전트는 작업 전에 이 파일을 먼저 읽는다. 페이지를 만들거나 지우면 여기를 갱신한다.

- [[overview]] — 프로젝트 요약
- [[log]] — 작업 기록

## Versions
| 버전 | 상태 | 요약 |
|---|---|---|
| v1 | in-progress | 책장 사진 → OCR → 중복 필터 → 엑셀 웹 도구. [[versions/v1/requirements\|요구사항]] · [[versions/v1/plan\|계획]] · [[versions/v1/test-plan\|검증 계획]] · [[versions/v1/tasks\|작업 목록]] · [[versions/v1/verification\|검증 결과]] |

## Research
- [[OCR-엔진-비교]] — 무료 OCR 4종 표본 비교 (Vision 76%, Paddle 72%, 합치면 81%)
- [[표본-사진-정답-목록]] — 표본 사진 4장 정답표 (고유 60권)

## Concepts
- [[책등-글자-방향]] — 회전 쓰기, 세워 쌓은 세로쓰기, 짧은 가로쓰기

## Architecture
- [[시스템-구조]] — 전체 흐름, 모듈, 확장 교체 지점
- [[인식-파이프라인]] — 사진 → OCR → 책 분리 → 필드 나누기
- [[데이터-모델]] — 테이블, 상태, 엑셀 열

## Decisions
- [[ADR-0001-OCR-엔진-구성]] — PaddleOCR 기본 + Mac Vision 보조
- [[ADR-0002-책등-단위-분리]] — 글자 상자 x 군집
- [[ADR-0003-중복-판정과-반영-시점]] — 3단계 판정 + 시리즈 보호, 확정 후 반영
- [[ADR-0004-기술-스택과-확장-구조]] — FastAPI, SQLAlchemy, DB 대기열, 빌드 없는 화면
- [[ADR-0005-같은-와이파이-휴대폰-접속]] — `--lan` 옵션일 때만 네트워크에 열기

## Modules
- [[ocr-엔진]] — PaddleOCR·Vision 엔진 구현
- [[인식-파이프라인-모듈]] — 사진 → 책 후보 행 (현재 72.7%)
- [[중복-판정]] — 신규/기존/의심 판정, 같은 사진 보호, 확정
- [[웹-앱]] — API, 화면, 작업 대기열, 엑셀, 실행 방법

## Queries
