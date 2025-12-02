[ADO.NET_공식문서](https://learn.microsoft.com/ko-kr/dotnet/framework/data/adonet/?utm_source=chatgpt.com)    

<br>

### JDBC (Java Database Connectivity)
Java 표준 DB 엑세스 API   
Driver 로드 반드시 필요 → Connection 획득 → 쿼리 작업 → 결과 처리 → 리소스 정리    

<br>
<hr>
<br>

### ADO.NET
.NET용 데이터 엑세스 프레임워크     
Driver 로드 필요 없음 → Connection 획득 → 쿼리 작업 → 결과 처리 → 리소스 정리      

<br>
<hr>
<br>

**JDBC는 Java 표준 API, ADO.NET은 .NET에 통합된 Provider 기반 프레임워크라는 차이가 있다**

<br>
<hr>
<br>

### Repository (데이터 접근 추상화)
데이터 접근 계층(DAO)을 추상화하는 디자인 패턴이다   
데이터베이스, 파일, API 등 저장소의 구체적인 접근 방식을 숨기고,   
일관된 인터페이스를 통해 데이터를 조회·수정할 수 있도록 한다