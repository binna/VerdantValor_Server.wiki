<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/a340050b-728d-471e-8951-920c0a18374f" />

<br><br>

1. 클라이언트에서 ID/PW로 웹 서버에 로그인 요청
2. 로그인 성공 시 웹 서버가 세션 ID를 발급하고 세션 로그인 처리
3. 클라이언트가 채팅 서버 접속 URL을 웹 서버에 요청
4. 웹 서버가 채팅 서버 접속 URL을 클라이언트에 응답
5. 클라이언트가 세션 ID를 활용하여 채팅 서버에 접속   
  (세션 정보는 Redis를 통해 웹 서버와 공유)