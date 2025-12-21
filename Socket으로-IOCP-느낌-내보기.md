<br>
<br>

**실제 IOCP를 직접 사용하지는 않지만,   
IOCP의 비동기 처리 흐름을 이해하기 위해 Socket 기반으로 유사한 구조를 직접 구성해본 과정을 정리한다.**    

<br>

---

<br>

### EAP (이벤트 기반 비동기 패턴)

SocketAsyncEventArgs를 이용하여 이벤트 기반 비동기 처리한다.     

이벤트 기반으로 동작하기 때문에 클라이언트 연결을 기다리기 위해 스레드를 블로킹한 채 유지할 필요가 없다.    

<br>

<details>
  <summary>서버 소스보기</summary>

```
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace ChatServer;

internal class Server
{
    static void Main(string[] args)
    {
        var serverSocket = new Socket(
            AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        var endPoint = new IPEndPoint(IPAddress.Loopback, 20000);

        serverSocket.Bind(endPoint);
        serverSocket.Listen(10);

        // SocketAsyncEventArgs
        //  비동기 소켓 작업에 필요한 정보를 담는 컨텍스트 객체
        //  ㄴ (비동기 작업 1개에 필요한 모든 상태와 결과를 담아두는 객체)
        var arg = new SocketAsyncEventArgs();
        
        // 비동기 작업이 끝났을 때 호출할 이벤트 핸들러를 등록
        arg.Completed += AcceptCompleted;
        
        // 비동기로 클라이언트 접속 기다림
        // [오해 금지] 이벤트 기반 비동기(IOCP 기반) 패턴 사용
        var pending = serverSocket.AcceptAsync(arg);
        // AcceptAsync는
        //  논리적으로는 연결 수락이지만
        //  OS 관점에서는 네트워크 소켓에 대한 I/O 작업으로 처리된다

        // I/O가 즉시 완료되면 false를 반환하고 Completed 이벤트가 호출되지 않음
        // 그 경우를 위해 직접 AcceptCompleted를 호출해 동일한 흐름으로 처리
        if (!pending)
            AcceptCompleted(serverSocket, arg);

        // 프로그램 종료 방지용 루프
        while (true)
            Thread.Sleep(1000);
        
        // Main 스레드
        //  - AcceptAsync를 호출해 I/O 작업을 OS(IOCP)에 등록

        // IOCP/ThreadPool 스레드
        //  - 클라이언트 접속 발생
        //  - Accept I/O 완료 시 AcceptCompleted(sender, args) 호출
    }
    
    private static void AcceptCompleted(object? sender, SocketAsyncEventArgs e)
    {
        // 연결된 클라 정보 확인
        var serverSocket = (Socket)sender!;
        var clientSocket = e.AcceptSocket;

        if (clientSocket != null)
        {
            Console.WriteLine($"{clientSocket.RemoteEndPoint}");
            
            // 방금 들어온 클라이언트에 대해 Receive 시작
            var arg = new SocketAsyncEventArgs();
            arg.Completed += ReceiveCompleted;
            var buffer = new byte[256];
            arg.SetBuffer(buffer, 0, buffer.Length);
    
            var bReceivePending = clientSocket.ReceiveAsync(arg);
            if (!bReceivePending)
                ReceiveCompleted(clientSocket, arg);
        }

        // 다음 클라이언트를 받기 위한 재등록
        // pending: 해당 I/O 작업이 OS에서 아직 진행 중인지 여부
        e.AcceptSocket = null;
        var bAcceptPending = serverSocket.AcceptAsync(e);
        
        // Accept가 즉시 완료된 경우
        // Completed 이벤트가 호출되지 않으므로 직접 콜백 호출
        if (!bAcceptPending)
            AcceptCompleted(serverSocket, e);
    }

    private static void ReceiveCompleted(object? sender, SocketAsyncEventArgs e)
    {
        // Receive 작업을 수행한 클라이언트 소켓
        var clientSocket = (Socket)sender!;
        
        // BytesTransferred < 1
        //  1. 정상적인 TCP 종료(상대가 연결 종료)
        //  2. 소켓 오류
        // 여기서는 클라이언트 종료로 처리
        if (e.BytesTransferred < 1)
        {
            Console.WriteLine("Client Disconnected");
            
            // 더 이상 통신하지 않으므로 소켓 정리
            clientSocket.Dispose();
            
            // Receive 컨텍스트(SocketAsyncEventArgs)도 더 이상 필요 없음
            e.Dispose();
            return;
        }

        // 수신된 데이터 처리
        // Buffer에는 이전 설정한 버퍼가 들어 있음
        if (e.Buffer != null)
        {
            Console.WriteLine(Encoding.UTF8.GetString(e.Buffer));

            // 다음 Receive를 대비해 버퍼 초기화
            //  (필수는 아니며, BytesTransferred로 유효 범위만 관리해도 된다)
            Array.Clear(e.Buffer);
        }
        
        // 다시 같은 클라이언트에 대해 Receive 등록
        // 이벤트 기반(IOCP) 비동기 처리
        var bReceivePending = clientSocket.ReceiveAsync(e);
        
        // Receive가 즉시 완료된 경우
        // Completed 이벤트가 호출되지 않으므로 직접 콜백 호출
        if (!bReceivePending)
            ReceiveCompleted(clientSocket, e);
    }
}
```

</details>

<details>
  <summary>클라이언트 소스보기</summary>

```
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace ChatServer.Client;

internal class Client
{
    static void Main(string[] args)
    {
        var clientSocket = new Socket(
            AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        var endPoint = new IPEndPoint(IPAddress.Loopback, 20000);

        var arg = new SocketAsyncEventArgs();
        arg.RemoteEndPoint = endPoint;
        arg.Completed += ConnectCompleted;

        var bConnectPending = clientSocket.ConnectAsync(arg);
        if (!bConnectPending)
            ConnectCompleted(clientSocket, arg);

        // 프로그램 종료 방지용 루프
        while (true)
            Thread.Sleep(1000);
    }
    
    private static void ConnectCompleted(object? sender, SocketAsyncEventArgs e)
    {
        var socket = (Socket)sender!;
        
        // Connect용 arg는 이제 필요 없음
        e.Dispose();

        // Send 전용 arg 준비
        var arg = new SocketAsyncEventArgs();
        arg.Completed += SendCompleted;

        // 전송 이벤트 등록
        SendCompleted(socket, arg);
    }

    private static void SendCompleted(object? sender, SocketAsyncEventArgs e)
    {
        var socket = (Socket)sender!;
    
        // 콘솔에서 보낼 문자열 입력 대기
        var str = Console.ReadLine();
        
        // 콘솔에서 받은 문자열이 null일 때 
        //  콘솔이 닫혔거나 입력 스트림이 종료된 상태
        if (str == null)
        {
            socket.Shutdown(SocketShutdown.Both);
            socket.Dispose();
            e.Dispose();
            return;
        }
        
        // 버퍼 세팅
        var buffer = Encoding.UTF8.GetBytes(str);
        e.SetBuffer(buffer, 0, buffer.Length);
            
        // 비동기 Send 등록
        var bSendPending = socket.SendAsync(e);
        
        // I/O가 즉시 끝난 경우에는 Completed 이벤트가 안 불리므로 직접 재호출
        if (!bSendPending)
            SendCompleted(socket, e);
    }
}
```

</details>

<br>

---

<br>

### APM (Begin/End 기반 비동기 패턴)

Begin과 End 메서드 쌍을 통해 비동기 작업의 시작과 완료를 표현하는 방식이다.    

비동기 작업이 완료되면 등록된 콜백을 통해 결과 처리가 이어진다.    

즉, 비동기 작업이 완료되면 등록된 콜백이 호출되고,    
콜백 내부에서 End 메서드를 통해 비동기 작업의 결과를 회수한다.

<br>

<details>
  <summary>서버 소스보기</summary>

```
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace ChatServer;

internal class Server
{
    static void Main(string[] args)
    {
        var serverSocket = new Socket(
            AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        var endPoint = new IPEndPoint(IPAddress.Loopback, 20000);

        serverSocket.Bind(endPoint);
        serverSocket.Listen(10);

        serverSocket.BeginAccept(AcceptCompleted, serverSocket);
        
        while (true)
            Thread.Sleep(1000);
    }
    
    private static void AcceptCompleted(IAsyncResult asyncResult)
    {
        var serverSocket = (Socket)asyncResult.AsyncState!;
        var clientSocket = serverSocket.EndAccept(asyncResult);

        Console.WriteLine($"{clientSocket.RemoteEndPoint}");
        
        serverSocket.BeginAccept(AcceptCompleted, serverSocket);
        
        var receiveBuffer = new byte[256];
        clientSocket.BeginReceive(
            receiveBuffer, 0, receiveBuffer.Length, 
            SocketFlags.None, 
            ReceiveCompleted, 
            (clientSocket, receiveBuffer));
    }

    private static void ReceiveCompleted(IAsyncResult asyncResult)
    {
        (Socket socket, byte[] buffer) = ((Socket, byte[]))asyncResult.AsyncState!;
        var bufferSize = socket.EndReceive(asyncResult);

        if (bufferSize < 1)
        {
            socket.Dispose();
            return;
        }

        Console.WriteLine(Encoding.UTF8.GetString(buffer));

        var receiveBuffer = new byte[256];
        socket.BeginReceive(
            receiveBuffer, 0, receiveBuffer.Length,
            SocketFlags.None,
            ReceiveCompleted,
            (socket, receiveBuffer));
    }
}
```

</details>


<details>
  <summary>클라이언트 소스보기</summary>

```
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace ChatServer.Client;

internal class Client
{
    static void Main(string[] args)
    {
        var clientSocket = new Socket(
            AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        var endPoint = new IPEndPoint(IPAddress.Loopback, 20000);
        
        clientSocket.BeginConnect(endPoint, ConnectCompleted, clientSocket);
        
        while (true)
            Thread.Sleep(1000);
    }
    
    private static void ConnectCompleted(IAsyncResult asyncResult)
    {
        var socket = (Socket)asyncResult.AsyncState!;
        socket.EndConnect(asyncResult);
        
        var str = Console.ReadLine();
        if (str == null)
        {
            socket.Dispose();
            return;
        }
        
        var sendBuffer = Encoding.UTF8.GetBytes(str);
        socket.BeginSend(
            sendBuffer, 0, sendBuffer.Length, 
            SocketFlags.None, 
            SendCompleted, 
            socket);
    }

    private static void SendCompleted(IAsyncResult asyncResult)
    {
        var socket = (Socket)asyncResult.AsyncState!;
        socket.EndSend(asyncResult);
    
        var str = Console.ReadLine();
        if (str == null)
        {
            socket.Dispose();
            return;
        }
        
        var sendBuffer = Encoding.UTF8.GetBytes(str);
        socket.BeginSend(
            sendBuffer, 0, sendBuffer.Length, 
            SocketFlags.None, 
            SendCompleted, 
            socket);
    }
}
```

</details>

<br>

---

<br>

### TAP (Task 기반 비동기 패턴)

Task를 통해 비동기 작업의 시작과 완료를 표현하는 방식이다.

비동기 작업은 Task로 반환되며, await를 통해 비동기 흐름을 동기 코드처럼 작성할 수 있다.

.NET에서는 현재 표준으로 사용된다.

<br>

<details>
  <summary>서버 소스보기</summary>

```
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace ChatServer;

internal class Server
{
    static async Task Main(string[] args)
    {
        var serverSocket = new Socket(
            AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        var endPoint = new IPEndPoint(IPAddress.Loopback, 20000);

        serverSocket.Bind(endPoint);
        serverSocket.Listen(10);

        while (true)
        {
            var clientSocket = await serverSocket.AcceptAsync();
            Console.WriteLine($"{clientSocket.RemoteEndPoint}");
            ThreadPool.QueueUserWorkItem(ReadAsync, clientSocket);
        }
    }
    
    private static async void ReadAsync(object? sender)
    {
        var clientSocket = (Socket)sender!;

        while (true)
        {
            var buffer = new byte[256];
            var bufferSize = 
                await clientSocket.ReceiveAsync(buffer, SocketFlags.None);
            
            if (bufferSize < 1)
            {
                clientSocket.Dispose();
                return;
            }

            Console.WriteLine(Encoding.UTF8.GetString(buffer));
        }
    }
}
```

</details>


<details>
  <summary>클라이언트 소스보기</summary>

```
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace ChatServer.Client;

internal class Client
{
    static async Task Main(string[] args)
    {
        var clientSocket = new Socket(
            AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        var endPoint = new IPEndPoint(IPAddress.Loopback, 20000);
        
        await clientSocket.ConnectAsync(endPoint);

        while (true)
        {
            var str = Console.ReadLine();
            
            if (str == null)
            {
                clientSocket.Dispose();
                return;
            }
            
            var sendBuffer = Encoding.UTF8.GetBytes(str);
            await clientSocket.SendAsync(sendBuffer, SocketFlags.None);
        }
    }
}
```

</details>

<br>

---

최종 결론
다만 IOCP와 유사한 구조를 만들기에는       
이벤트를 통해 I/O가 끝났다는 것은 알 수 있지만 I/O 완료 이후의 처리를 워커 스레드 풀 구조로는 구성하지 않았다.

<br>

> **워커 스레드 풀 구조가 중요**
>
> EAP는 이벤트 기반 비동기이지만
> 완료된 작업을 여러 개 동시에 처리하도록 구조를 나눠주지는 않는다.
> 만약 여러 작업을 동시에 처리하고 싶다면
> 워커 스레드 기반의 구조가 필요해진다.

<br>