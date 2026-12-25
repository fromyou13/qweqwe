# 인계 메모
업데이트: 2026-12-25

## 마지막 요청
"너가 다 수정해봐" (앞 요청: 고칠 곳 점검, 화면 이상한 곳 점검)

## 진행 상태
점검에서 찾은 것 수정 완료, headless 확인 완료. **커밋·배포 안 함(사용자 확인 대기)**
- flashcard_app: 첫 단어 빠짐·쉼표 뜻 잘림·다음 뜻 미리 보임 수정, "북마크만 보기" 추가, 섞어도 북마크 유지
- tetris: RESET 뒤 스페이스 초기화, 맨 위 줄 지우기 오판 수정, 게임 오버 화면 추가, 조작 설명 밝게
- poke: 타입 배지 색 표시, 상세 창이 크롬북에 맞음, Esc로 닫기
- music: 음자리표를 SVG로 바꿔 줄에 맞춤(Bravura 글꼴 윤곽, OFL), 2단이 크롬북에 맞음, 오선만 가로 스크롤
- eng_2nd: Double Set이 크롬북에 맞음, A a g를 종이 안으로 / index: 휴대폰 배치, 글꼴 주소, "영어 4선 판서"로 이름 변경
- eng_word_relay, random-number-checker, char_count: 크롬북·휴대폰 배치 수정
- 모든 페이지에 나가기 버튼, .vercelignore 추가(.claude, 테스트 파일은 배포 제외)

## 다음 할 일
- 확인받으면 커밋·push → 배포 뒤 https://qweqwe-rose.vercel.app/.claude/handoff.md 가 404인지 확인
- 선택 대기: 안 쓰는 파일 eng.html, api/poke-image.js를 지울지
- 테트리스와 포켓몬은 휴대폰 전용 배치가 없음(PC 화면이 작게 보임, 테트리스는 키보드 필요)
- 월드컵 시트에 "멜론"이 두 줄 있음 → 사용자가 시트에서 한 줄 지우면 됨

## 주의할 점
- 월드컵 디자인 기준: 축구 요소 금지, 선거 요소(기호 번호, 투표용지, 도장, 후보/당선) 금지, 유치하거나 밋밋하면 안 됨
- 거절된 방향: 초록/주황 색, 무대, 폴라로이드, 원색 반반, 깔끔한 앱 느낌(밋밋), 사진색 번짐 배경. 흑백+노랑 포스터는 A+D로 방향이 바뀌어 안 씀
- 시트 첫 줄부터 전부 데이터로 읽음 → 맨 위에 제목 행을 넣으면 안 됨(제목이 카테고리로 나옴)
- 월드컵 페이지는 파일을 더블클릭(file://)해서 열면 시트 로딩 오류가 남. 이전 주소도 같음. 로컬 서버나 배포 주소로 확인할 것.
- 새 시트의 첫 탭은 catchmind라서 URL에 gid를 빼면 다른 데이터가 나옴.
- 시트 열 순서: 카테고리, 이름, 이미지 주소
- 시트를 고친 직후에는 구글이 옛 내용과 새 내용을 번갈아 보냄(2026-12-25 20:14 기준 이미지 주소 48개/0개가 섞여 나옴). 코드 문제가 아니니 몇 분 뒤 새로고침.
- 시트: https://docs.google.com/spreadsheets/d/e/2PACX-1vQDKhqco-cW24v9ZcNt3ZDaDLW7b0lIOdY6-Yh5YGY6DRqB4fTWvBfSG-ZGPw1o2RIdsZsVHguntlhV/pub?gid=297127712&single=true&output=csv
- 월드컵 배포 주소: https://qweqwe-rose.vercel.app/premium_worldcup.html (push하면 Vercel 자동 배포)
- 화면 기준: 크롬북(1366x650), 큰 화면(1920x950), 휴대폰(390x800)에서 확인. 월드컵 시안: https://claude.ai/artifact/Xtd82sXZMy1eJCLbA16r7o
