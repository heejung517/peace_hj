# 청모 플래너 (cheongmo-planner)

결혼 전 **청모(청첩모임)** 약속을 정리하는 정적 웹 페이지입니다.
설치나 로그인 없이 브라우저에서 바로 열리고, 입력한 일정은 **방문자 각자의 브라우저(localStorage)에만** 저장됩니다. 서버로 전송되는 데이터는 없습니다.

- 현재 배포 주소: https://heejung517.github.io/peace_hj/cheongmo-planner/
- 구성: 단일 `index.html` (외부 빌드 없음, JS/CSS 인라인)
- 기능: 본식 D-Day·진행률, 달력 / 전체 목록 / 지역별 3가지 보기, 상태 원터치 변경(미연락 → 조율중 → 확정 → 완료), 약속 추가·수정·삭제, 예식일 변경, 샘플 데이터로 초기화 / 전체 비우고 새로 시작
- 저장: `localStorage` 키 `cheongmo_planner_v1` (사용할 수 없는 브라우저에서는 인메모리로 동작)

## 수정 방법

`index.html` 하나만 고치면 됩니다. 배포 중인 `peace_hj` 저장소의 `gh-pages` 브랜치 `cheongmo-planner/` 폴더에 올리면 GitHub Pages가 자동으로 다시 배포합니다.

## 데이터

저장소에는 예시(샘플) 데이터만 들어 있으며, 실제 인물 정보는 포함하지 않습니다.
