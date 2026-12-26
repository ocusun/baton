# 바통 (Baton) — GitHub Pages 배포 패키지

서울 지하철 **2호선(#00A84D)**, **9호선(#BDB092 · 급행/일반)**, **신분당선(#D4003B)** 대상의 익명 구역 하차 예고 및 **자리 바통 넘기기(양보)** 모바일 웹 프로토타입입니다. 외부 CDN 의존성 없이 오프라인 및 GitHub Pages에서 즉시 동작합니다.

> 안내: 모든 혼잡도, 하차 예고, 공공 예측 착좌 확률 및 랭킹은 **프로토타입용 가상 시뮬레이션 데이터**이며, 실제 좌석 거래·예약 기능이 포함되지 않습니다.

## 포함된 파일
- `index.html` — 단독 실행 가능한 바통(Baton) 모바일 웹 앱 (`localStorage` 저장)
- `manifest.webmanifest` — 모바일 홈 화면 추가(PWA)용 매니페스트 (`short_name`: `바통`)
- `icon.svg` — 바통 앱 아이콘 (SVG)
- `README.md` — 배포 안내서

## GitHub Pages 배포 방법
1. GitHub에서 저장소(`baton` 등)를 열고 루트(`main` 브랜치)에 이 ZIP 내부의 4개 파일(`index.html`, `manifest.webmanifest`, `icon.svg`, `README.md`)을 업로드하고 Commit 합니다.
2. 저장소 상단 **Settings → Pages** 메뉴로 이동합니다.
3. **Build and deployment → Source**를 `Deploy from a branch`로 두고, Branch를 `main` / `/ (root)`로 선택한 뒤 **Save**를 누릅니다.
4. 약 1~2분 후 `https://<아이디>.github.io/<저장소이름>/` 주소로 접속해 스마트폰에서 열어보고, 브라우저 메뉴의 **홈 화면에 추가**를 누르면 앱처럼 실행할 수 있습니다.
