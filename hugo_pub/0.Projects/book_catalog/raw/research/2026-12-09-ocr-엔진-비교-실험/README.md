# OCR 엔진 비교 실험 원본 (2026-12-09)

- 수집일: 2026-12-09
- 대상: raw/assets/KakaoTalk_Photo_2026-12-09-*.jpeg (4장, 4000×1716)
- 정답 기준: wiki/research/표본-사진-정답-목록.md (제목 67개, 사진별 출현 기준)
- 환경: Apple M3 Pro, macOS (Darwin 25.6), Python 3.9.6 venv, CPU만 사용
- 엔진과 설정:
  - vision: macOS Vision VNRecognizeTextRequest (accurate, ko-KR+en-US), pyobjc 11.1
  - tesseract: 5.5.5 + tessdata_best kor+eng (psm 11), kor_vert (psm 5)
  - easyocr: 1.7.2, ["ko","en"], gpu=False
  - paddle: paddleocr 3.8.0 / paddlepaddle 3.3.1, det=PP-OCRv5_mobile_det, rec=korean_PP-OCRv5_mobile_rec, textline orientation on, mkldnn off
- 방법: 사진마다 원본, 시계방향 90°, 반시계 90° 세 방향으로 인식해 텍스트를 합친다. 정규화(공백·기호 제거)한 정답 제목과 rapidfuzz partial_ratio ≥ 80이면 인식 성공으로 본다.
- 파일: `<engine>_<사진번호>.txt` = 인식된 텍스트 원문, `<engine>_summary.json` = 제목별 점수와 처리 시간
- 실험 스크립트는 scratchpad(임시)에 있었고, ③ 개발 단계에서 외부 코드 저장소의 벤치마크 도구로 옮긴다.
- 참고: paddlepaddle 3.0.0과 paddleocr 3.8 조합에서는 모델을 불러오지 못하거나(strides 속성 오류) 멈췄다. paddlepaddle 3.3.1로 해결했다. 인식 모델 이름을 지정하지 않으면 lang="korean"이어도 PP-OCRv6 기본 모델이 불려 글자가 깨졌다.
