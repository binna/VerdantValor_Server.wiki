[참고한 블로그1](https://ks1171-park.tistory.com/114)     
[참고한 블로그2](https://yoo-dev.tistory.com/52)    

<br>

---

<br>

### Git 서브모듈(Submodule)
레포지토리 내부에 다른 레포지토리를 포함해 사용할 수 있는 기능이다.

부모 레포지토리는 서브모듈 레포지토리의 특정 커밋을 참조하며,    
서브모듈은 자동으로 최신으로 업데이트 되지 않기 때문에 필요할 때 명시적으로 업데이트해야 한다.

또한 부모 레포지토리는 서브모듈의 브랜치를 추적하는 것이 아니라, 특정 커밋 해시를 저장하여 버전을 고정한다.

<br>

#### 서브모듈 추가
git submodule add <repo-url>

#### 서브모듈 초기화
주로 clone 후 서브모듈 설정을 로컬에 적용할 때 사용
```
git submodule init
```

#### 서브모듈 업데이트
```
git submodule update
```

#### 원격 최신 커밋으로 업데이트
```
git submodule update --remote
```

#### 하위 서브모듈까지 업데이트
```
git submodule update --recursive
```

<br>

---

<br>

현재 프로젝트에서는 [메인 레포지토리](https://github.com/binna/VerdantValor_Server) 안에 
[서브모듈 레포지토리](https://github.com/binna/VerdantValor_Shared)를 두어 관리하고 있다.

<br>

### 왜 사용?
서버와 클라이언트에서 공통으로 사용하는 코드를 공유하기 위해 사용했다.

<br>

---

<br>

예전에 어뮤징파크에서 SVN을 사용할 때는    
비슷한 기능으로 SVN External Link를 이용해 여러 서버에서 공통으로 사용하는 DTO를 공유했는데,    
이번에는 Git 환경에서 그 역할을 Submodule로 구성했다.    
