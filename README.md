# WorkLog

개인 업무 메모장. 요청자·할 일·마감일을 30초 안에 기록하고, 내 할 일과 답변 대기를 나눠 관리한다.

- 앱 주소: https://01022250558men-eng.github.io/worklog/
- 이 저장소(공개)에는 앱 코드만 있다. 업무 데이터는 비공개 저장소 `worklog-data`의 `worklog.json`에 저장된다.
- 각 기기에서 처음 열 때 GitHub 토큰을 한 번 넣는다. 토큰은 그 기기 브라우저에만 저장된다.
  - 토큰 만들기: https://github.com/settings/personal-access-tokens/new
  - Repository access: Only select repositories → `worklog-data`
  - Permissions: Contents → Read and write
- 동기화: 바꿀 때마다 1초 뒤 저장, 다른 기기 변경은 20초마다와 창으로 돌아올 때 반영. 두 기기에서 동시에 바꾸면 업무별로 나중에 바꾼 쪽을 살려 합친다.
