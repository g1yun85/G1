# 도블 도안 메이커 (AI 누끼 · GitHub Pages)

내 사진으로 "모든 카드 쌍에 같은 그림이 딱 1개"인 도블(Spot It!) 도안을 만드는 단일 HTML 웹앱입니다.
피클 미니앱 `도블 도안 메이커`의 원본은 외부 네트워크가 막혀 있어, AI 배경제거(누끼)가 실제로 돌아가도록 독립 웹페이지로 옮긴 사본입니다.

- 배포 주소: https://g1yun85.github.io/dobble-maker/
- 저장소: https://github.com/g1yun85/dobble-maker

## 기능
- 도블 크기 선택(맛보기 7장 · 미니 13장 · 스탠다드 31장 · 정품 57장)과 수학 검증
- 사진 여러 장 올리기(기기 IndexedDB 저장), 칸별 확대·위치 조정
- **AI 배경제거(누끼)**: 원터치 자동 · 일괄 자동 · 배경 클릭 제거 · 객체 선택·살리기 · 브러시 지우기/복원 · 실행취소 · 원본 복원 · 투명 PNG 저장
- 카드 스타일(모양·테두리색·배경색·회전/크기), 짝 찾기 테스트 게임, A4 인쇄용 PNG 도안(6/9/12장)

## AI 배경제거 구성
| 항목 | 내용 |
| --- | --- |
| 모델 | ISNet general-use (`isnet_quint8`, int8 양자화) — 44.35 MB |
| 라이브러리 | `@imgly/background-removal` 1.7.0 (jsDelivr ESM, AGPL-3.0 — 번들하지 않고 CDN에서 로드) |
| 런타임 | ONNX Runtime Web 1.21.0 (WASM 단일 스레드, 11.82 MB) |
| 모델·WASM 출처 | `https://staticimgly.com/@imgly/background-removal-data/1.7.0/dist/` |
| 첫 다운로드 | 약 56.2 MB (모델 44.35 + WASM 11.82 + mjs 0.03) — 브라우저 캐시에 남아 이후 재사용 |

- 추론은 브라우저(WebAssembly) 안에서만 실행되며 사진은 어떤 외부 서버로도 전송되지 않습니다.
- 인터넷이 없거나 CDN·모델 로드에 실패하면 내장 9종 영상처리 엔진(Flood Fill·연결요소·외곽선 보정·Trimap·RGB Guided Filter·Alpha Matting·Morphology·Gaussian Blur·Max Alpha Union)으로 자동 대체되고, 브러시 보정은 어느 결과에도 그대로 쓸 수 있습니다.
