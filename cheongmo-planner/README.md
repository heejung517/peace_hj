# 청모 플래너 (cheongmo-planner)

결혼 전 **청모(청첩모임)** 약속을 정리하는 정적 웹 페이지입니다.
설치나 로그인 없이 브라우저에서 바로 열리고, 입력한 일정은 **방문자 각자의 브라우저(localStorage)에만** 저장됩니다. 서버로 전송되는 데이터는 없습니다.

- 현재 배포 주소: https://heejung517.github.io/peace_hj/cheongmo-planner/
- 구성: 단일 `index.html` (외부 빌드 없음, JS/CSS 인라인)
- 기능: 본식 D-Day·진행률, 달력 / 전체 목록 / 지역별 3가지 보기, 상태 원터치 변경(미연락 → 조율중 → 확정 → 완료), 상태·**월·점심·저녁 필터 다중 선택**(월 필터는 일정에 있는 달마다 1월~12월 자동 생성), 약속 추가·수정·삭제(예정 월·식사 포함), 예식일 변경, 샘플 데이터로 초기화 / 전체 비우고 새로 시작
- 저장: `localStorage` 키 `cheongmo_planner_v1` (사용할 수 없는 브라우저에서는 인메모리로 동작)

## 피클 미니앱용 파일

`cheongmo-planner-pickle.html` 은 같은 화면을 피클(Pickle) 미니앱으로 만들 때 쓰는 독립 파일입니다.

- 만드는 법: `python3 tools/build_pickle_planner.py` — `index.html`에서 외부 CDN(Pretendard)과 '파일 받기' 링크만 걷어내고 안내 주석·'이 파일 쓰는 법'을 넣어 `web/cheongmo-planner/cheongmo-planner-pickle.html` 과 `downloads/청모일정관리_피클미니앱.html` 을 만듭니다. (화면을 고칠 때는 `index.html` 만 고치고 다시 빌드)
- 차이: 외부 네트워크 요청 0건(시스템 폰트 폴백), 같은 `localStorage` 키, 샘플 데이터 그대로

## 수정 방법

`index.html` 하나만 고치면 됩니다. 배포 중인 `peace_hj` 저장소의 `gh-pages` 브랜치 `cheongmo-planner/` 폴더에 올리면 GitHub Pages가 자동으로 다시 배포합니다.

## 디자인

- 글꼴: Pretendard(jsdelivr static) + `-apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", sans-serif` 폴백. 굵기는 400·500·600만 쓰고 `letter-spacing: -0.02em`으로 정돈합니다.
- 색: 화이트톤 — 바탕 `#F8F9FA`, 카드 `#FFFFFF`, 서브 `#F2F4F7`, 테두리 `#E8EAEE`. 강조색은 채도를 낮춘 파스텔(로즈 `#DFA3AA`, 세이지 `#8CBCA4`, 스카이 `#9BB4D4`, 라벤더 `#B0AAD2`)만 사용합니다.
- 상태색: 미연락=라이트그레이, 조율중=소프트 앰버, 확정=세이지, 완료=라벤더. D-Day·예식일·선택 셀은 로즈 톤.
- 다크모드는 기기 설정을 따라 자동 전환됩니다. 영역이 한 덩어리 검정으로 뭉개지지 않도록 명도를 단계로 나눕니다 — 바탕 `#0E1014` → 카드 `#1A1D24` → 카드 안 서브 박스(통계 4칸·탭바·입력칸·달력 칸) `#242933`, 테두리 `#323846`(카드)·`#2A2F3B`(서브 박스). 선택된 탭·D-Day 박스·상태 뱃지는 배경보다 한 단계 밝은 톤이나 테두리로 경계를 살립니다.

## 데이터

저장소에는 예시(샘플) 데이터만 들어 있으며, 실제 인물 정보는 포함하지 않습니다. 샘플은 가상의 예식일 **2027-04-17** 과 2·3월 청모 14팀(2월 8 · 3월 5 · 예정 월 미정 1)으로 구성됩니다.
