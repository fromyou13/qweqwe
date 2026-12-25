## 2026-12-25 점검에서 찾은 버그와 화면 문제 전부 수정
- 결과: 플래시카드·테트리스·포켓몬·오선보 버그, 크롬북/휴대폰 배치, 나가기 버튼, 기록 공개 차단. 커밋·배포는 확인 대기
- 바뀐 파일: eng.html을 뺀 모든 HTML, char_style.css, .vercelignore(새 파일)

## 2026-12-25 전체 파일 점검
- 결과: 플래시카드, 테트리스, 첫 화면 버그와 .claude 기록 공개 노출 확인. 화면 점검에서 포켓몬 타입 배지 안 보임, 음자리표 어긋남, 크롬북 잘림도 확인. 수정은 선택 대기(목록은 handoff.md)
- 바뀐 파일: 없음(기록만)

## 2026-12-25 월드컵 새 디자인을 실제 페이지에 적용
- 결과: 남색+자두 색으로 확정, 첫 화면 사진 제거, 고를 때 체크 표시 제거. headless로 전체 40개까지 진행 확인. 커밋·배포는 확인 대기
- 바뀐 파일: premium_worldcup.html

## 2026-12-25 월드컵 2차 시안: A 배치 + D 느낌
- 결과: 여러 방향(무대, 폴라로이드, 색깔 대결, 깔끔한 앱, 사진색 배경 등) 거절 후 A+D 조합으로 확정, 캔버스에 추가. 초록/주황 거절, 색 6가지 중 선택 대기
- 바뀐 파일: 없음(기록만)

## 2026-12-25 이상형 월드컵 디자인 시안 4개 제작
- 결과: A 경기장, B 대진표, C 전체 화면 사진, D 선거 벽보(추천). 선택 대기. https://claude.ai/artifact/Xtd82sXZMy1eJCLbA16r7o
- 바뀐 파일: 없음(기록만)

## 2026-12-25 월드컵 시트가 안 불러와지는 문제 수정·배포
- 결과: 시트 이미지 열이 비어 CSV가 2칸이 되자 모든 줄이 버려짐 → 이미지 칸 없이도 읽게 수정, 0→52개. 커밋 5a688b9, 배포 주소에서 확인
- 바뀐 파일: premium_worldcup.html

## 2026-12-25 월드컵 첫 줄(과일,사과) 누락 수정·배포
- 결과: .slice(1) 제거, 51→52개. 커밋 0656373, 배포 주소에서 확인
- 바뀐 파일: premium_worldcup.html

## 2026-12-25 월드컵 시트를 새 시트의 worldcup 탭으로 교체
- 결과: SHEET_URL 변경(gid=297127712), 이전 시트와 데이터 동일, headless 확인 완료. 첫 행 누락 문제는 선택 대기
- 바뀐 파일: premium_worldcup.html

## 2026-10-13 영어 끝말잇기 단어 사전과 테스트 추가 (커밋으로만 확인)
- 바뀐 파일: data/word-relay-dictionary.js, data/english-words-license.txt, eng_word_relay.html, word-relay.test.cjs

## 2026-09-22 영어 끝말잇기 수정, word-relay-policy.js 추가 (커밋으로만 확인)
- 바뀐 파일: eng_word_relay.html, word-relay-policy.js

## 2026-07-14 페이지별 파비콘 추가, index와 월드컵 수정 (커밋으로만 확인)
- 바뀐 파일: favicons/*, index.html, premium_worldcup.html 외 각 페이지

## 2026-06-05 google-worldcup.html 삭제, premium_worldcup.html 확장 (커밋으로만 확인)
- 바뀐 파일: google-worldcup.html, index.html, premium_worldcup.html

## 2026-05-21 포켓몬 데이터 파일 추가 (커밋으로만 확인)
- 바뀐 파일: data/pokemon-index.json, data/pokemon-details.json, poke.html
