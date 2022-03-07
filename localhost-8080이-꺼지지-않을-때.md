## 특정 포트 프로세스를 중단시키는 법

영한님 강의를 듣다가 미션을 구현하려고 프로젝트를 실행했더니 강의 들을 때 연결한 상태로 나오는 에러 발생

- 터미널에서
  - sudo lsof -i :portNumber
  - PID 번호 확인
  - kill PID
  - 이래도 안 되면, kill -9 PID

[참고한곳](https://stackoverflow.com/questions/12397175/how-do-i-close-an-open-port-from-the-terminal-on-the-mac)