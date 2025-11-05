[C# 및 .NET에서 로깅_공식문서](https://learn.microsoft.com/ko-kr/dotnet/core/extensions/logging?tabs=command-line)  
[.NET 및 ASP.NET Core에서 로깅_공식문서](https://learn.microsoft.com/ko-kr/aspnet/core/fundamentals/logging/?view=aspnetcore-9.0&utm_source=chatgpt.com)  

<br>

### 기본 로깅 구성 정리 (.NET 9 기준)

기본 로깅은 세 가지 범주로 구분된다.

- **Default**  
  내가 작성한 코드의 로그

- **Microsoft / Microsoft.AspNetCore**  
  .NET 및 ASP.NET Core 내부 로그  
  ASP.NET Core 템플릿에서는 `Microsoft.AspNetCore`만 포함

- **Microsoft.Hosting.Lifetime**  
  애플리케이션의 시작·종료 등 호스트 생명주기 로그  
  ASP.NET Core에서는 기본적으로 자동 출력되지만,  
  명시적으로 관리하고 싶다면 `"Microsoft.Hosting.Lifetime": "Information"` 항목을 추가하면 됨

<br>

<img width="909" height="254" alt="image" src="https://github.com/user-attachments/assets/03c029e1-1a11-4e55-9e2f-5adc8237ee84" />
<img width="908" height="234" alt="image" src="https://github.com/user-attachments/assets/28b58710-b984-4eb9-929a-bf27a8803652" />

<br>
<br>

[serilog_깃허브](https://github.com/serilog/serilog/wiki/Getting-Started)  
[serilog_공식문서](https://github.com/serilog/serilog/wiki/configuration-basics)  

<br>

### Serilog (ASP.NET Core 통합 로거)
- **.NET의 기본 로깅 추상화(ILogger)를 대체**  
  `builder.Host.UseSerilog()` 호출 시 ASP.NET Core의 기본 로거가 Serilog 로거로 전환  
  이후 DI로 주입되는 `ILogger<T>`는 내부적으로 Serilog 구현체를 사용함

- **구조적 로깅(Structured Logging) 지원**  
  단순 문자열 로그가 아닌 JSON 형태로 데이터 구조를 기록할 수 있어,  
  로그 분석 시스템(예: Seq, Kibana, Loki 등)에서 필드 단위 검색이 가능함

<br>

Serilog를 통합하면 Console/File 등 다양한 Sink를 통해 로그를 구조적으로 관리할 수 있으며,   
`ILogger` 인터페이스 기반의 기존 코드와 완벽히 호환된다.

<br>

> **Sink(싱크)**   
> Serilog에서 출력 대상(output target)을 확장하는 라이브러리 단위  
> 예: `Serilog.Sinks.Console`, `Serilog.Sinks.File`, `Serilog.Sinks.Seq`  

<br>

> Serilog는 ASP.NET Core의 로깅 인프라를 확장하면서,  
> 구조적 로그(Structured Log)를 다양한 Sink를 통해 효율적으로 수집·분석할 수 있게 한다