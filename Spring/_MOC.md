# Spring

Spring 빈의 생성과 요청 처리, DB 커밋, 테스트 경계를 다룬다.

## 추천 읽기 순서

처음에는 주문 요청 하나를 따라가며 세 경계를 연결한다.

1. **누가 서비스를 만들까?** [ApplicationContext](IoC와%20DI/ApplicationContext.md) → [Bean 생명주기](IoC와%20DI/Bean%20생명주기.md) → [Bean 스코프](IoC와%20DI/Bean%20스코프.md). 주입받은 서비스 호출에 기능이 더해지는 지점은 [프록시 기반 AOP 동작 원리](AOP/프록시%20기반%20AOP%20동작%20원리.md)에서 본다.
2. **누가 컨트롤러를 부를까?** [Filter와 Interceptor](Spring%20MVC/Filter와%20Interceptor.md)에서 서블릿과 MVC의 경계를 보고, [DispatcherServlet 요청 처리 흐름](Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)에서 핸들러 선택과 응답 변환을 따라간다.
3. **언제 DB에 남을까?** [Transactional 동작 원리](데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)에서 트랜잭션 경계를, [JPA 영속성 컨텍스트](데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)에서 변경 감지와 flush 시점을 확인한다.

### 궁금한 상황에서 시작하기

- 요청이 컨트롤러에 닿지 않으면 [[Security Filter Chain#체인 매칭 범위와 로그인 엔드포인트|보안 체인 선택]]을 본다. 브라우저에 `OPTIONS`만 보이면 [[CORS 설정#CORS 프리플라이트(Preflight)|프리플라이트 응답]], 서비스 호출에서 거부되면 [[Method Security와 CSRF 방어#Method Security|메서드 인가]]로 간다.
- 목록 응답 하나에 SELECT가 늘어나면 [지연 로딩과 즉시 로딩](데이터%20접근과%20트랜잭션/지연%20로딩과%20즉시%20로딩.md) → [N+1 문제](데이터%20접근과%20트랜잭션/N+1%20문제.md)를 읽는다. 동시에 수정한 값이 어긋나면 [트랜잭션 전파와 격리](데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md) → [JPA 낙관적 락과 비관적 락](데이터%20접근과%20트랜잭션/JPA%20낙관적%20락과%20비관적%20락.md), 저장한 값이 복제본에 보이지 않으면 [다중 데이터소스와 라우팅](데이터%20접근%20심화/다중%20데이터소스와%20라우팅.md)으로 간다.
- 설정을 바꿔도 기대한 빈이 없으면 [외부 설정과 ConfigurationProperties](설정과%20확장/외부%20설정과%20ConfigurationProperties.md) → [Conditional과 조건부 빈](설정과%20확장/Conditional과%20조건부%20빈.md) → [자동 구성 원리](Spring%20Boot%20내부%20동작/자동%20구성%20원리.md) 순으로 값과 등록 조건을 확인한다. 실행 중 준비 상태는 [Actuator와 헬스체크](Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md), 빌드 때 확정한 빈 구성은 [Spring AOT와 네이티브 이미지](Spring%20Boot%20내부%20동작/Spring%20AOT와%20네이티브%20이미지.md)에서 본다.
- 정산 작업을 언제 시작할지는 [Spring Scheduling](배치와%20스케줄링/Spring%20Scheduling.md), 중단된 작업을 어디서 재시작할지는 [Spring Batch 아키텍처](배치와%20스케줄링/Spring%20Batch%20아키텍처.md)에서 확인한다.
- [단위 테스트와 통합 테스트 경계](테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)에서 관찰할 결과를 정한다. MVC 응답은 [MockMvc](테스트%20전략/MockMvc.md), 실제 DB나 브로커 연동은 [TestContainers](테스트%20전략/TestContainers.md), 커밋 뒤에 남은 값은 [Spring 테스트 트랜잭션과 커밋 검증](테스트%20전략/Spring%20테스트%20트랜잭션과%20커밋%20검증.md)으로 이어간다.

## IoC와 DI

- [Bean 생명주기](IoC와%20DI/Bean%20생명주기.md)
- [Bean 스코프](IoC와%20DI/Bean%20스코프.md)
- [ApplicationContext](IoC와%20DI/ApplicationContext.md)
- [순환 참조 문제](IoC와%20DI/순환%20참조%20문제.md)

## AOP

- [프록시 기반 AOP 동작 원리](AOP/프록시%20기반%20AOP%20동작%20원리.md)
- [JDK Dynamic Proxy와 CGLIB](AOP/JDK%20Dynamic%20Proxy와%20CGLIB.md)
- [Advice 종류와 실행 순서](AOP/Advice%20종류와%20실행%20순서.md)

## Spring MVC

- [DispatcherServlet 요청 처리 흐름](Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md)
- [Filter와 Interceptor](Spring%20MVC/Filter와%20Interceptor.md)
- [Bean Validation](Spring%20MVC/Bean%20Validation.md)

## 데이터 접근과 트랜잭션

- [JPA 영속성 컨텍스트](데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [지연 로딩과 즉시 로딩](데이터%20접근과%20트랜잭션/지연%20로딩과%20즉시%20로딩.md)
- [N+1 문제](데이터%20접근과%20트랜잭션/N+1%20문제.md)
- [트랜잭션 전파와 격리](데이터%20접근과%20트랜잭션/트랜잭션%20전파와%20격리.md)
- [Transactional 동작 원리](데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [JPA 낙관적 락과 비관적 락](데이터%20접근과%20트랜잭션/JPA%20낙관적%20락과%20비관적%20락.md)

## Spring Security

- [Security Filter Chain](Spring%20Security/Security%20Filter%20Chain.md)
- [JWT 인증](Spring%20Security/JWT%20인증.md)
- [OAuth2와 소셜 로그인](Spring%20Security/OAuth2와%20소셜%20로그인.md)
- [Method Security와 CSRF 방어](Spring%20Security/Method%20Security와%20CSRF%20방어.md)

## Spring Boot 내부 동작

- [자동 구성 원리](Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Spring AOT와 네이티브 이미지](Spring%20Boot%20내부%20동작/Spring%20AOT와%20네이티브%20이미지.md)
- [내장 WAS](Spring%20Boot%20내부%20동작/내장%20WAS.md)
- [Actuator와 헬스체크](Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)

## 테스트 전략

- [단위 테스트와 통합 테스트 경계](테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)
- [Spring 테스트 트랜잭션과 커밋 검증](테스트%20전략/Spring%20테스트%20트랜잭션과%20커밋%20검증.md)
- [MockMvc](테스트%20전략/MockMvc.md)
- [TestContainers](테스트%20전략/TestContainers.md)

## 웹 심화

- [WebClient와 RestTemplate](웹%20심화/WebClient와%20RestTemplate.md)
- [HTTP Service Client와 선언형 호출](웹%20심화/HTTP%20Service%20Client와%20선언형%20호출.md)
- [HTTP 호출 타임아웃과 재시도 예산](웹%20심화/HTTP%20호출%20타임아웃과%20재시도%20예산.md)
- [Spring WebFlux와 리액티브 스트림](웹%20심화/Spring%20WebFlux와%20리액티브%20스트림.md)
- [전역 예외 처리와 ControllerAdvice](웹%20심화/전역%20예외%20처리와%20ControllerAdvice.md)
- [CORS 설정](웹%20심화/CORS%20설정.md)
- [파일 업로드 처리](웹%20심화/파일%20업로드%20처리.md)

## 데이터 접근 심화

- [QueryDSL과 동적 쿼리](데이터%20접근%20심화/QueryDSL과%20동적%20쿼리.md)
- [Spring Data REST](데이터%20접근%20심화/Spring%20Data%20REST.md)
- [다중 데이터소스와 라우팅](데이터%20접근%20심화/다중%20데이터소스와%20라우팅.md)

## 인프라 연동

- [Spring Cloud Config와 서비스 디스커버리](인프라%20연동/Spring%20Cloud%20Config와%20서비스%20디스커버리.md)
- [Spring Retry와 재시도 전략](인프라%20연동/Spring%20Retry와%20재시도%20전략.md)
- [Spring Event와 비동기 처리](인프라%20연동/Spring%20Event와%20비동기%20처리.md)

## 배치와 스케줄링
주기적인 작업 실행과 Spring Batch의 Job/Step 구조, 청크 처리, 재시작을 다룬다.
- [Spring Scheduling](배치와%20스케줄링/Spring%20Scheduling.md)
- [Spring Batch 아키텍처](배치와%20스케줄링/Spring%20Batch%20아키텍처.md)

## 설정과 확장

- [Bean 정의 방법 비교](설정과%20확장/Bean%20정의%20방법%20비교.md)
- [Conditional과 조건부 빈](설정과%20확장/Conditional과%20조건부%20빈.md)
- [외부 설정과 ConfigurationProperties](설정과%20확장/외부%20설정과%20ConfigurationProperties.md)

## API 설계와 문서화

- [OpenAPI와 Swagger 문서화](API%20설계와%20문서화/OpenAPI와%20Swagger%20문서화.md)
- [Spring HATEOAS](API%20설계와%20문서화/Spring%20HATEOAS.md)

## 캐시와 관측성

- [Spring Cache 추상화](캐시와%20관측성/Spring%20Cache%20추상화.md)
- [Micrometer와 분산 트레이싱 연동](캐시와%20관측성/Micrometer와%20분산%20트레이싱%20연동.md)

## 다른 분야 연결

- Java의 실행 모델: [ThreadLocal](../Java/동시성과%20멀티스레딩/ThreadLocal.md), [ExecutorService와 스레드 풀](../Java/동시성과%20멀티스레딩/ExecutorService와%20스레드%20풀.md), [가상 스레드](../Java/동시성과%20멀티스레딩/가상%20스레드.md)
- HTTP와 데이터베이스: [HTTP 메서드와 상태 코드](../네트워크/HTTP와%20HTTPS/HTTP%20메서드와%20상태%20코드.md), [트랜잭션 격리 수준](../데이터베이스/트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md), [MVCC](../데이터베이스/트랜잭션과%20동시성%20제어/MVCC.md)
- 캐시와 이벤트: [캐시와 DB 정합성](../캐시/분산%20캐시%20이슈/캐시와%20DB%20정합성.md), [트랜잭셔널 아웃박스](../메시지%20큐/이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md)
- 운영과 진단: [관측 가능성 3요소](../인프라와%20운영/모니터링과%20로깅/관측%20가능성%203요소.md), [분산 트레이싱](../시스템%20설계/대규모%20트래픽%20설계/분산%20트레이싱.md)
