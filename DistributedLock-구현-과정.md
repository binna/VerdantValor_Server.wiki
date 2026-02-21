


## 1. TcpClient를 이용한 Redis 서버 직접 연결 ([구현코드](https://github.com/binna/VerdantValor_Server/blob/main/SharedLibrary/Redis/Implementations/DistributedLockRawRedis.cs))

DB 커넥션 풀에서 아이디어를 얻어,     
매 요청마다 연결을 생성하지 않고 하나의 커넥션을 재사용하는 방식으로 구현했다.

<br>

### Redis 응답

Redis는 다양한 타입을 반환하지만,    
Distributed Lock을 구현하는 과정에서는 integer, string, nil 세 가지 타입만 사용되었다.    

<br>

▼ Redis CLI를 통해 락 획득 및 해제 동작을 직접 검증했다.    
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/e934b8b7-c890-4d68-b378-66490c4cf2ac" />

<br>

### TcpClient 사용 시 동시성 문제

Redis는 싱글 스레드 기반으로 동작하며, 각 명령은 원자적으로 처리된다.    
그래서 처음에는 코드 상에서 별도의 락이 필요 없다고 생각했다.    

<br>

하지만 TcpClient로 Redis에 직접 연결해 사용해보니,    
하나의 TCP 커넥션(NetworkStream)을 여러 비동기 작업이 동시에 사용할 경우    
Read, Write 과정에서 무한 대기가 발생했다.    

<br>

이는 Redis의 문제가 아니라,    
하나의 커넥션에 대해 동시 요청을 허용한 내 코드 설계 문제였다.    

<br>

이를 해결하기 위해 한 커넥션에서는 한 번에 하나의 요청만 수행되도록    
임계영역을 구성하여 동기화 처리했다.

<br>

▼ 해당 동기화 처리는 아래 코드에서 확인할 수 있다.    
[코드 1](https://github.com/binna/VerdantValor_Server/blob/main/SharedLibrary/Redis/Implementations/DistributedLockRawRedis.cs#L91), 
[코드 2](https://github.com/binna/VerdantValor_Server/blob/main/SharedLibrary/Redis/Implementations/DistributedLockRawRedis.cs#L122)




