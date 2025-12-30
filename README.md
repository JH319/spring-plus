# 📁 TODO 서비스 개선 프로젝트

## ⚙️ 개발 환경
* **Language** : Java (JDK 17.0)
* **Framework** : Spring Boot 3.5.7
* **Database** : MySQL
* **ORM** : Spring Data JPA, QueryDSL
* **Build Tool** : Gradle
* **AOP** : Spring AOP
* **Testing** : JUnit5, Mockito, Postman
* **Authentication/Authorization** : JWT (Custom Filter & ArgumentResolver)

<br>

## 🔎 단계별 구현 내용 (Level 1 & 2)
1️⃣ **할 일 저장 기능 버그 수정 (@Transactional)**
- 상황 : `/todos` API 호출 시 읽기 전용 연결 에러로 인한 저장 실패 발생
- 해결 : `TodoService.saveTodo` 메서드에 `@Transactional` 어노테이션을 적용하여 쓰기 트랜잭션 권한을 부여하고 데이터 정합성을 확보

<br>

2️⃣ **유저 닉네임 기능 및 JWT 확장**
- 요구사항 : 유저 테이블에 `nickname` 컬럼 추가 및 JWT에 닉네임 정보 포함
- 해결 : User 엔티티에 닉네임 필드 추가 및 회원가입 로직 수정<br>
&nbsp; &nbsp; &nbsp; &nbsp; JwtUtil을 수정하여 토큰 생성 시 닉네임을 Claim에 추가하고, 프론트엔드에서 활용 가능하도록 구현

<br>

3️⃣ **JPA를 활용한 할 일 조건 검색**
- 요구사항 : `날씨(weather)` 및 `수정일 기준 기간(startDate, endDate)` 검색 기능 추가
- 해결 : JPQL을 사용하여 조건 유무에 따른 동적 쿼리 로직을 서비스 레이어에 구현하여 검색 편의성을 높임

<br>

4️⃣ **컨트롤러 유닛 테스트 보완**
- 상황 : 존재하지 않는 할 일 조회 시 예외 발생 테스트 실패
- 해결 : MockMvc 환경에서 예외 처리 핸들러가 정확한 에러 메시지와 상태 코드를 반환하도록 테스트 로직을 수정하여 테스트 통과

<br>

5️⃣ **AOP를 이용한 관리자 접근 로그**
- 상황: 관리자 권한 변경 로직 실행 전 로그가 남지 않는 문제
- 해결: `AdminAccessLoggingAspect`의 조인포인트(Pointcut)를 수정하여 `UserAdminController` 실행 전(@Before) 정상적으로 동작하도록 수정

<br>

6️⃣ **JPA Cascade를 이용한 담당자 자동 등록**
- 요구사항 : 할 일 저장 시 생성한 유저를 자동으로 담당자(Manager) 명단에 추가
- 해결 : `Todo`와 `Manager` 엔티티 간에 `CascadeType.ALL` 설정을 적용하여, 별도의 저장 호출 없이 할 일 저장 시 담당자 정보가 함께 영속화되도록 구현

<br>

7️⃣ **Comment N+1 문제 최적화**
- 상황 : 댓글 목록 조회 시 연관 유저 조회를 위한 불필요한 추가 쿼리 다량 발생
- 해결 : `fetch join`을 적용하여 댓글과 작성자 정보를 한 번에 조회함으로써 데이터베이스 부하를 줄이고 응답 속도를 개선함

<br>

8️⃣ **QueryDSL 도입 및 리팩토링**
- 요구사항 : 기존 JPQL 기반의 `findByIdWithUser`를 QueryDSL로 전환
- 해결 : `CustomRepository` 패턴을 도입하여 QueryDSL 환경 구축<br>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 자바 코드로 쿼리를 작성하여 컴파일 시점의 오류 체크가 가능하게 하고, `fetchJoin()`을 통해 N+1 문제를 해결함
