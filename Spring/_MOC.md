# Spring

[전체 목차](../00%20-%20Index.md) · [[#주제별 노트|주제별 목록]] · [[#증상에서 시작하기|증상별 찾기]]

Spring 빈의 생성과 요청 처리, DB 커밋, 테스트 경계를 다룬다.

## 추천 읽기 순서

서비스 객체가 언제 준비되고 재사용되는지 본 뒤, 주문 요청이 웹과 DB를 지나는 흐름을 읽는다.

1. **누가 서비스를 만들까?** [ApplicationContext](IoC와%20DI/ApplicationContext.md) → [Bean 생명주기](IoC와%20DI/Bean%20생명주기.md) → [[Bean 스코프#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|보고서 객체의 재사용과 새 생성]]. 주입받은 서비스 호출에 기능이 더해지는 지점은 [프록시 기반 AOP 동작 원리](AOP/프록시%20기반%20AOP%20동작%20원리.md)에서 본다.
2. **누가 컨트롤러를 부를까?** [Filter와 Interceptor](Spring%20MVC/Filter와%20Interceptor.md)에서 서블릿과 MVC의 경계를 보고, [DispatcherServlet 요청 처리 흐름](Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)에서 핸들러 선택과 응답 변환을 따라간다.
3. **언제 DB에 남을까?** [Transactional 동작 원리](데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)에서 트랜잭션 경계를 확인한다. [[JPA 영속성 컨텍스트#Flush 시점|재고 변경 SQL을 보낸 뒤 커밋하기 전]]에 같은 트랜잭션과 별도 트랜잭션이 읽은 수량을 비교한다. 500 응답 뒤 주문이 남았다면 [[Transactional 동작 원리#MVC가 응답 JSON을 만들기 전에 커밋하는 경우|JSON 변환과 DB 커밋 순서]]를 본다.

## 증상에서 시작하기

### 요청이 멈추거나 두 번 보일 때

**응답을 받기 전에 어디까지 도달했을까?**

| 관찰한 증상 | 먼저 확인할 것 |
|---|---|
| 로그인 화면이 열리지 않음 | [[Security Filter Chain#체인 매칭 범위와 로그인 엔드포인트\|로그인 경로를 맡은 보안 체인]] |
| 브라우저에 `OPTIONS`만 보임 | [[CORS 설정#CORS 프리플라이트(Preflight)\|프리플라이트 응답]] |
| `POST /publish`가 403 | [[Method Security와 CSRF 방어#같은 403이라도 서비스가 거부했을까?\|서비스 실행 여부와 남은 발행 기록]] |
| 필터의 본문 로그가 짧음 | [[Filter와 Interceptor#요청 본문을 기록하면 컨트롤러가 다시 읽을 수 있을까?\|필터와 컨트롤러가 각각 읽은 바이트]] |
| 본문은 보이지만 400 | [[Bean Validation#같은 등록 요청의 성공과 실패\|본문 변환과 DTO 검증 중 실패한 단계]] |
| SSE 이벤트가 늦게 도착 | [[HTTP 호출 타임아웃과 재시도 예산#서버가 쓴 시각과 클라이언트가 읽은 시각\|서버·프록시·클라이언트가 기록한 시각]] |

**두 번 보이는 것은 무엇일까?**

- 인터셉터가 주문 42를 두 번 기록했다면 [[DispatcherServlet 요청 처리 흐름#주문 조회가 비동기로 완료될 때|한 요청의 두 디스패치]]와 [[Micrometer와 분산 트레이싱 연동#주문 조회 한 건이 HTTP 타이머에 기록되는 시점|HTTP 타이머의 완료 횟수]]를 대조한다. `Callable` 워커에서만 [[Filter와 Interceptor#Q. 비동기 요청에서 같은 필터가 두 번 실행될 수 있을까?|요청 ID가 비는 경우]]도 있다.
- 두 번 구독했다면 [[WebClient와 RestTemplate#같은 사용자 조회를 두 번 구독하면?|같은 캐시를 공유했는지]]와 [[Spring Retry와 재시도 전략#두 번 구독했는데 실제 조회는 한 번인 이유|재시도 때 조회 함수를 다시 호출했는지]]를 확인한다.
- 내려받은 첫 줄만 두 번 보이면 [[Spring WebFlux와 리액티브 스트림#부분 응답을 다시 요청하면 어느 줄을 받는가?|첫 연결이 끊기기 전에 받은 바이트와 줄바꿈]]을 본다.

### 저장한 값과 조회한 값이 다를 때

- 목록 응답 하나에 SELECT가 늘어나면 [지연 로딩과 즉시 로딩](데이터%20접근과%20트랜잭션/지연%20로딩과%20즉시%20로딩.md) → [[N+1 문제#같은 팀 세 건에서 SELECT가 실행되는 시점|팀 세 건의 SELECT 비교]]를 읽는다. 회원이 빠졌다면 [[N+1 문제#쿼리 한 번으로 팀은 찾았는데 회원이 빠진다면|조회 조건이 컬렉션을 줄인 경우]]도 비교한다.
- 수량 10을 두 곳에서 바꿨다면 [[JPA 낙관적 락과 비관적 락#버전 열이 있는데도 첫 차감이 사라진다면|버전이 UPDATE 조건에 들어갔는지]] 확인한다. 두 갱신이 서로 다른 창고를 건드렸다면 [[트랜잭션 전파와 격리#UPDATE가 한 행을 바꿨는데 커밋에서 실패했다면|각 UPDATE와 마지막 커밋의 성공 여부]]를 구분한다.
- 이전 값이 남았다면 [[JPA 영속성 컨텍스트#1차 캐시 제거와 DB 재조회|같은 영속성 컨텍스트에서 다시 읽었는지]], [[다중 데이터소스와 라우팅#읽기/쓰기 분리를 지연 커넥션 획득으로 처리|어느 DB에 연결했는지]]부터 본다. 롤백한 가격이 보이면 [[Spring Cache 추상화#DB 롤백 뒤 캐시에는 어떤 가격이 남는가?|캐시에 값을 쓴 시점]]도 확인한다.

### 기동과 예약을 확인할 때

- 설정을 바꿔도 기대한 빈이 없으면 [외부 설정과 ConfigurationProperties](설정과%20확장/외부%20설정과%20ConfigurationProperties.md) → [Conditional과 조건부 빈](설정과%20확장/Conditional과%20조건부%20빈.md) → [[자동 구성 원리#사용자 빈이 자동 기본 빈의 등록에 미치는 영향|프로파일별 Worker 등록과 주입]] 순으로 값과 등록 조건을 확인한다.
- Config Server의 마지막 응답이 200인데도 기동에 실패하면 [[Spring Cloud Config와 서비스 디스커버리#요청이 여러 번 보이면 전부 재시도일까?|프로파일별 조회 결과]]를 본다. 포트는 열렸는데 준비 프로브가 실패하면 [[내장 WAS#포트가 열린 뒤 준비 상태가 바뀌는 시점|같은 포트의 일반 요청과 준비 프로브]]를 비교한다. 빌드 때 확정한 빈 구성은 [Spring AOT와 네이티브 이미지](Spring%20Boot%20내부%20동작/Spring%20AOT와%20네이티브%20이미지.md)에서 본다.
- 정산을 시작한 메서드가 끝났다면 [[Spring Scheduling#예약 메서드가 반환할 때 배치 상태|잡이 아직 실행 중인지]] 확인한다. 다음 실행에서 [[Spring Batch 아키텍처#Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?|어느 영수증부터 다시 읽는지]]는 파일 리더의 체크포인트를 본다.

### 테스트와 실제 요청이 다를 때

- [단위 테스트와 통합 테스트 경계](테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)에서 관찰할 결과를 정한다. MVC 응답은 [[MockMvc#두 가지 구성 방식|컨트롤러 직접 구성과 MVC 슬라이스]]에서 시작한다. 상태와 본문이 같아도 테스트에서 필터 헤더가 빠지면 [[MockMvc#같은 응답에서 필터 헤더가 빠지는 경우|필터를 등록한 경로]]를 확인한다.
- 첫 테스트만 성공하면 [[MockMvc#같은 모의 서비스를 쓰는데 두 번째 테스트만 404라면|모의 서비스의 응답을 설정한 시점]]을 확인한다. 두 번째 요청에서만 세션이 사라지면 [[MockMvc#Q. MockMvc에서 쿠키만 보내면 세션도 이어질까?|쿠키와 모의 세션 중 무엇을 넘겼는지]] 본다.
- 실제 DB 연동은 [[TestContainers#PostgreSQL에 연결한 뒤 검사할 값|PostgreSQL에 보낸 첫 쿼리]]에서 시작한다. 데이터가 예상과 다르면 [[단위 테스트와 통합 테스트 경계#설정한 주소와 실제 연결 주소가 다를 때|실제 JDBC 연결]]과 [[Spring 테스트 트랜잭션과 커밋 검증#MockMvc 비동기 쓰기와 테스트 롤백|응답과 롤백 뒤 남은 행]]을 확인한다.

## 주제별 노트

### IoC와 DI

- [Bean 생명주기](IoC와%20DI/Bean%20생명주기.md)
- [Bean 스코프](IoC와%20DI/Bean%20스코프.md)
- [ApplicationContext](IoC와%20DI/ApplicationContext.md)
- [순환 참조 문제](IoC와%20DI/순환%20참조%20문제.md)

### AOP

- [프록시 기반 AOP 동작 원리](AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [JDK Dynamic Proxy와 CGLIB](AOP/JDK%20Dynamic%20Proxy와%20CGLIB.md)
- [Advice 종류와 실행 순서](AOP/Advice%20종류와%20실행%20순서.md) — [[Advice 종류와 실행 순서#같은 대체 반환값인데 주문 저장 결과가 달라질 때|같은 대체 응답 뒤 주문이 남는 조건]].

### Spring MVC

- [DispatcherServlet 요청 처리 흐름](Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)
- [Filter와 Interceptor](Spring%20MVC/Filter와%20Interceptor.md)
- [Bean Validation](Spring%20MVC/Bean%20Validation.md) — [[DispatcherServlet 요청 처리 흐름#같은 숫자 인자를 두 번 보내면?|같은 숫자 인자를 두 번 보낼 때]]는 검증에 앞서 어떤 값이 선택되는지 확인한다.

### 데이터 접근과 트랜잭션

- [JPA 영속성 컨텍스트](데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [지연 로딩과 즉시 로딩](데이터%20접근과%20트랜잭션/지연%20로딩과%20즉시%20로딩.md)
- [N+1 문제](데이터%20접근과%20트랜잭션/N+1%20문제.md)
- [트랜잭션 전파와 격리](데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [Transactional 동작 원리](데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [JPA 낙관적 락과 비관적 락](데이터%20접근과%20트랜잭션/JPA%20낙관적%20락과%20비관적%20락.md)

### Spring Security

- [Security Filter Chain](Spring%20Security/Security%20Filter%20Chain.md)
- [JWT 인증](Spring%20Security/JWT%20인증.md)
- [OAuth2와 소셜 로그인](Spring%20Security/OAuth2와%20소셜%20로그인.md)
- [Method Security와 CSRF 방어](Spring%20Security/Method%20Security와%20CSRF%20방어.md)

### Spring Boot 내부 동작

- [자동 구성 원리](Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Spring AOT와 네이티브 이미지](Spring%20Boot%20내부%20동작/Spring%20AOT와%20네이티브%20이미지.md)
- [내장 WAS](Spring%20Boot%20내부%20동작/내장%20WAS.md)
- [Actuator와 헬스체크](Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)

### 테스트 전략

- [단위 테스트와 통합 테스트 경계](테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)
- [Spring 테스트 트랜잭션과 커밋 검증](테스트%20전략/Spring%20테스트%20트랜잭션과%20커밋%20검증.md)
- [MockMvc](테스트%20전략/MockMvc.md)
- [TestContainers](테스트%20전략/TestContainers.md)

### 웹 심화

- [WebClient와 RestTemplate](웹%20심화/WebClient와%20RestTemplate.md)
- [HTTP Service Client와 선언형 호출](웹%20심화/HTTP%20Service%20Client와%20선언형%20호출.md)
- [HTTP 호출 타임아웃과 재시도 예산](웹%20심화/HTTP%20호출%20타임아웃과%20재시도%20예산.md)
- [Spring WebFlux와 리액티브 스트림](웹%20심화/Spring%20WebFlux와%20리액티브%20스트림.md)
- [전역 예외 처리와 ControllerAdvice](웹%20심화/전역%20예외%20처리와%20ControllerAdvice.md)
- [CORS 설정](웹%20심화/CORS%20설정.md)
- [파일 업로드 처리](웹%20심화/파일%20업로드%20처리.md)

### 데이터 접근 심화

- [QueryDSL과 동적 쿼리](데이터%20접근%20심화/QueryDSL과%20동적%20쿼리.md)
- [Spring Data REST](데이터%20접근%20심화/Spring%20Data%20REST.md)
- [다중 데이터소스와 라우팅](데이터%20접근%20심화/다중%20데이터소스와%20라우팅.md)

### 인프라 연동

- [Spring Cloud Config와 서비스 디스커버리](인프라%20연동/Spring%20Cloud%20Config와%20서비스%20디스커버리.md)
- [Spring Retry와 재시도 전략](인프라%20연동/Spring%20Retry와%20재시도%20전략.md)
- [Spring Event와 비동기 처리](인프라%20연동/Spring%20Event와%20비동기%20처리.md) — 주문 알림이 빠졌다면 [[Spring Event와 비동기 처리#커밋은 됐는데 알림 워커가 실행되지 않는다면|실행기를 찾았는지]], [[Spring Event와 비동기 처리#제출이 거부된 주문은 DB에 남을까?|제출을 거부한 시점에 주문이 커밋됐는지]] 확인한다.

### 배치와 스케줄링
주기적인 작업 실행과 Spring Batch의 Job/Step 구조, 청크 처리, 재시작을 다룬다.
- [Spring Scheduling](배치와%20스케줄링/Spring%20Scheduling.md)
- [Spring Batch 아키텍처](배치와%20스케줄링/Spring%20Batch%20아키텍처.md)

### 설정과 확장

- [Bean 정의 방법 비교](설정과%20확장/Bean%20정의%20방법%20비교.md)
- [Conditional과 조건부 빈](설정과%20확장/Conditional과%20조건부%20빈.md)
- [외부 설정과 ConfigurationProperties](설정과%20확장/외부%20설정과%20ConfigurationProperties.md)

### API 설계와 문서화

- [OpenAPI와 Swagger 문서화](API%20설계와%20문서화/OpenAPI와%20Swagger%20문서화.md)
- [Spring HATEOAS](API%20설계와%20문서화/Spring%20HATEOAS.md)

### 캐시와 관측성

- [Spring Cache 추상화](캐시와%20관측성/Spring%20Cache%20추상화.md)
- [Micrometer와 분산 트레이싱 연동](캐시와%20관측성/Micrometer와%20분산%20트레이싱%20연동.md)

## 다른 분야와 연결

- **다른 스레드에 작업을 넘겼더니 요청 ID가 사라졌다면?** [ThreadLocal](../Java/동시성과%20멀티스레딩/ThreadLocal.md)에서 값을 읽는 스레드를 확인하고 [ExecutorService와 스레드 풀](../Java/동시성과%20멀티스레딩/ExecutorService와%20스레드%20풀.md)과 [가상 스레드](../Java/동시성과%20멀티스레딩/가상%20스레드.md)에서 작업을 실행하는 방식을 비교한다.
- **수정에 성공했는데 조회 결과가 그대로인가?** [HTTP 메서드와 상태 코드](../네트워크/HTTP와%20HTTPS/HTTP%20메서드와%20상태%20코드.md)에서 응답의 의미를, [트랜잭션 격리 수준](../데이터베이스/트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md)과 [MVCC](../데이터베이스/트랜잭션과%20동시성%20제어/MVCC.md)에서 조회 시점에 보이는 행 버전을 확인한다.
- **커밋한 변경은 어디까지 갔을까?** 이전 값을 돌려줬다면 [캐시와 DB 정합성](../캐시/분산%20캐시%20이슈/캐시와%20DB%20정합성.md), 이벤트가 누락됐다면 [트랜잭셔널 아웃박스](../메시지%20큐/이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md)를 본다.
- **어느 호출이 요청을 늦췄을까?** [관측 가능성 3요소](../인프라와%20운영/모니터링과%20로깅/관측%20가능성%203요소.md)에서 지연을 찾고 [분산 트레이싱](../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)에서 한 요청의 실행 구간을 비교한다.
