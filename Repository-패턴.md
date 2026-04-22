## 개요


Repository 패턴은  
도메인 계층이 데이터 저장소를 직접 다루지 않도록 하고, 데이터 접근 로직을 별도로 분리하기 위한 패턴이다.    

이를 통해 데이터 접근 구현을 숨기고, 비즈니스 로직이 저장소 구현에 의존하지 않도록 만든다.    


## 실제 적용

- [Repositories](https://github.com/binna/VerdantValor_Server/tree/main/SharedLibrary/Efcore/Repositories)


## 왜 사용?

Repository는 도메인 객체를 메모리 컬렉션처럼 다룰 수 있도록 추상화하여, 서비스가 저장소 구현에 직접 의존하지 않도록 한다.  
이를 통해 데이터 저장 방식이 변경되더라도 비즈니스 로직 수정 범위를 최소화할 수 있다.    

결과적으로 이 패턴은 관심사 분리를 가능하게 하며, 이를 통해 유지보수성과 확장성을 높일 수 있다.


## 참고

- [참고한 블로그](https://daco2020.tistory.com/439)
