# 인계 메모
업데이트: 2026-12-25

## 마지막 요청
월드컵 시트를 새 구글 시트의 월드컵 탭으로 바꿔줘
(https://docs.google.com/spreadsheets/d/e/2PACX-1vQDKhqco-cW24v9ZcNt3ZDaDLW7b0lIOdY6-Yh5YGY6DRqB4fTWvBfSG-ZGPw1o2RIdsZsVHguntlhV/pub?output=csv)

## 진행 상태
완료 (커밋 안 함). premium_worldcup.html의 SHEET_URL을 `worldcup` 탭(gid=297127712)으로 교체.
로컬 서버 + headless Chrome에서 과일/동물/이름 카테고리 표시 확인.

## 다음 할 일
- 선택 대기: 시트에 제목 행이 없어 첫 행(과일,사과)이 게임에서 빠짐.
  시트 맨 위에 제목 행을 넣을지, 코드의 `.slice(1)`을 뺄지 (둘 중 하나만 해야 함)

## 주의할 점
- 월드컵 페이지는 파일을 더블클릭(file://)해서 열면 시트 로딩 오류가 남. 이전 주소도 같음. 로컬 서버나 배포 주소로 확인할 것.
- 새 시트의 첫 탭은 catchmind라서 URL에 gid를 빼면 다른 데이터가 나옴.
- 시트 열 순서: 카테고리, 이름, 이미지 주소
