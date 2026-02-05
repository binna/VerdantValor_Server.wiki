[참고한 블로그1](https://daco2020.tistory.com/439)

<br>

---

<br>

## Repository 패턴

도메인 계층이 데이터 저장소를 직접 다루지 않도록 하여    
데이터 접근과 관련된 구현 세부 사항을 숨기기 위한 패턴이다.    



- [Repositories](https://github.com/binna/VerdantValor_Server/tree/main/SharedLibrary/Efcore/Repositories)

<br>

---

<br>

## 왜 사용?
Repository는 도메인 객체를 메모리 컬렉션처럼 다룰 수 있도록 추상화하여,  
서비스 계층이 저장소 구현에 의존하지 않도록 한다.    

이를 통해 데이터 저장 방식 변경 시     
비즈니스 로직 수정 범위를 최소화할 수 있다.    

