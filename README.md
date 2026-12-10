# 오늘의 말씀

매일 아침 9시에 새 성경 구절로 바뀌는, 홈 화면용 정적 웹앱입니다.

- `index.html` — 화면. 날짜로 오늘의 구절을 계산해 그립니다(서버·빌드 불필요).
- `data.json` — 구절 목록 `{ verses: [{ ref, text }] }`. `epoch`(기준일)부터 하루에 하나씩 순서대로 돌아갑니다.
- `assets/room.jpg` — 방 그림(예수님 캐릭터).
- `assets/icon.png`, `manifest.webmanifest` — 홈 화면 아이콘·설정.

## 규칙

1. 구절은 **개역한글**(퍼블릭 도메인)만 씁니다. 개역개정 등 저작권이 있는 역본은 넣지 않습니다.
2. 말씀은 페이지가 날짜로 계산하므로 매일 push할 필요가 없습니다. 구절을 더하거나 바꿀 때만 `data.json`을 고치고 push합니다.
3. `epoch`를 바꾸면 오늘 나올 구절이 달라집니다. 순서를 바꾸려면 `verses` 배열 순서를 바꾸면 됩니다.
4. 이 저장소는 공개입니다. 개인 정보(이름·연락처·계정·장소 등)를 넣지 않습니다.

## 배포

- GitHub Pages: Settings → Pages → Branch `main` / root. (Pages 설정 변경은 저장소 관리자 권한이 필요해 직접 해야 합니다.)

## 출처

- 본문: 개역한글(1961, 퍼블릭 도메인) — https://github.com/yuhwan/Bible-krv
