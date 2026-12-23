# WorkLog

개인 업무 메모장. 폰에서 할 일을 한 줄로 적고, 마감 순서대로 본다.

- 앱 주소: https://01022250558men-eng.github.io/worklog/
- 화면: 폴더, 목록 구분(할 일 / 답변 대기 / 완료 / 달력), 아래쪽 입력 막대. PC에서는 폴더가 왼쪽에 놓인다.
- 달력에서 날짜를 누르면 그날 업무가 아래에 나오고, 입력 막대의 마감일도 그 날짜로 맞춰진다.
- 업무를 누르면 날짜·시간·요청자·폴더·상태·메모를 고친다. 완료와 삭제는 5초 안에 되돌릴 수 있다.
- 화면에서 뺀 항목(분류, 태그, 즐겨찾기, 수행 시간, MIT 등)은 `worklog.json`에 그대로 남아 있고 엑셀 저장에는 분류·태그·수행 시간이 함께 나온다.
- 이 저장소(공개)에는 앱 코드만 있다. 업무 데이터는 비공개 저장소 `worklog-data`의 `worklog.json`에 저장된다.
- 각 기기에서 처음 열 때 GitHub 토큰을 한 번 넣는다. 토큰은 그 기기 브라우저에만 저장된다.
  - 토큰 만들기: https://github.com/settings/personal-access-tokens/new
  - Repository access: Only select repositories → `worklog-data`
  - Permissions: Contents → Read and write
- 동기화: 바꿀 때마다 1초 뒤 저장, 다른 기기 변경은 20초마다와 창으로 돌아올 때 반영. 두 기기에서 동시에 바꾸면 업무별로 나중에 바꾼 쪽을 살려 합친다.
