# Maple-Planner

[플래너](https://havati-k.github.io/Maple-Planner/) · [가계부 탭](https://havati-k.github.io/Maple-Planner/#ledger) · [가계부 단독 화면](https://havati-k.github.io/Maple-Planner/ledger/)

GitHub Pages에서 저장소 루트를 배포한다. 별도 빌드 없이 `index.html`이 같은 저장소의 `ledger/`를 불러온다. 가계부 아이콘과 설치용 매니페스트도 이 폴더에 있다.

## 기존 가계부 사용 시

이전 가계부와 같은 브라우저 프로필에서 새 주소를 열면 기존 본 서버·챌린저스 기록을 그대로 읽는다. 예전 주소로 만든 즐겨찾기와 홈 화면 바로가기는 새 주소로 교체한다. 새 화면에서 기록을 확인하기 전에는 브라우저의 사이트 데이터를 지우지 않는다.

플래너와 가계부는 각자의 Google Drive 파일을 쓴다. 다른 브라우저나 기기에서는 가계부의 드라이브 받기 또는 JSON 백업 불러오기를 사용한다.

## 개발

가계부의 수익 계산을 수정할 때는 `ledger/index.html`의 `compute()`와 플래너의 `ledger()`를 함께 확인한다. 통합 기준은 기존 Havati-K/maple-ledger의 커밋 `32b3ca13e6308a3d74205fe2e0aeadc095b26723`이다.
