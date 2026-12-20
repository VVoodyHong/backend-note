---
category: "Spring/데이터 접근과 트랜잭션"
tags: ["spring", "transactional", "aop", "proxy", "transaction"]
aliases: ["@Transactional", "선언적 트랜잭션 관리"]
updated: 2026-12-20
---

# Transactional 동작 원리

## 핵심 정의
`@Transactional`은 트랜잭션 관리를 선언하는 애노테이션이다. Spring의 기본 프록시는 전파 규칙에 따라 트랜잭션을 시작하거나 기존 트랜잭션에 참여한다. 명령형 매니저는 대상 메서드의 반환값이나 예외와 롤백 규칙을 보고 완료 절차를 진행한다. 리액티브 매니저는 반환한 `Publisher`를 구독할 때 경계를 열고 완료·오류·취소 신호에 따라 종료한다.

Framework 7.1.0과 H2 2.5.252에서 바깥 트랜잭션 없이 서비스 프록시를 호출해 서비스가 새 트랜잭션을 시작하도록 했다. 두 실행 모두 서비스가 빈 테이블에 영수증 42를 쓰고 `IOException`을 던졌다. 호출이 끝난 뒤 새 조회에서 확인한 행은 롤백 규칙에 따라 달랐다.

| 롤백 규칙 | 호출 뒤 영수증 42 |
|---|---|
| `@Transactional` 기본값 | 행 1개 남음 |
| `IOException`을 롤백 대상으로 지정 | 행 없음 |

기본 규칙으로 남은 행이 있으면 [[#Q. 파일 저장에 실패한 영수증 42를 다시 처리하면 왜 DB 오류가 나는가?|같은 번호로 재시도할 때 중복 키 오류]]가 먼저 난다. HTTP 요청을 재시도할 때도 [[#MVC가 응답 JSON을 만들기 전에 커밋하는 경우|실패한 응답보다 커밋이 앞섰는지]] 확인한다.

## 동작 원리 / 구조

### 프록시 생성과 호출 흐름

앞의 영수증은 동기 JDBC의 새 물리 트랜잭션에서 저장했다. 매니저가 연결의 `autoCommit`을 끄고 시작한다. 지연 획득을 설정하면 연결을 빌리는 시점이 늦어질 수 있다.

컨테이너가 [[프록시 기반 AOP 동작 원리#컨테이너가 프록시를 준비하는 시점|빈을 초기화하면서]] 트랜잭션 어드바이스를 붙일 프록시를 준비한다. 사용할 프록시의 종류는 [[JDK Dynamic Proxy와 CGLIB#인터페이스를 구현했는데도 CGLIB가 선택되는 경우|프록시에 노출할 인터페이스와 설정]]에 따라 달라진다.

```mermaid
---
config:
  sequence:
    width: 50
    messageMargin: 20
    mirrorActors: false
---
sequenceDiagram
    accTitle: 트랜잭션 프록시가 커밋이나 롤백을 선택하는 시점
    accDescr: 프록시는 서비스를 실행한 뒤 그 결과와 예외 규칙을 보고 매니저에게 롤백 또는 커밋을 요청한다. 커밋 시도 자체도 실패할 수 있으므로 호출자가 최종 결과를 받는 때는 그 뒤다.
    participant C as 호출자
    participant P as 프록시
    participant S as 서비스
    participant T as 매니저

    C->>P: 호출
    P->>T: 시작
    P->>S: 실제 호출
    S-->>P: 결과 또는 예외
    alt 롤백 대상
        P->>T: 롤백
    else 커밋 경로
        P->>T: 커밋 시도
    end
    P-->>C: 결과 또는 예외
```

영수증 예제에서 서비스는 두 번 모두 예외를 던졌다. 기본 규칙이면 매니저에게 커밋을, `rollbackFor = IOException.class`를 지정하면 롤백을 요청한다. 기존 트랜잭션에 참여한 내부 메서드의 경우 물리 커밋은 바깥 경계에서 시도한다.

- `PlatformTransactionManager` (JPA 환경에서는 보통 `JpaTransactionManager`): 실제 트랜잭션 시작/커밋/롤백을 담당하는 추상화. 데이터 접근 기술(JDBC, JPA, 여러 리소스를 다루는 JTA 등)에 따라 구현체가 다르다.
- `TransactionInterceptor` — 프록시가 호출을 가로챈 뒤 명령형 또는 리액티브 트랜잭션 매니저를 이용해 경계를 관리하는 AOP 어드바이스.
- `TransactionAttribute`: `@Transactional`의 속성(propagation, isolation, timeout, readOnly, rollbackFor 등)을 담은 메타데이터.

### 프록시 기반이기 때문에 생기는 제약
- **자기 호출(self-invocation)** — 대상 빈 내부에서 `this.method()`로 부르면 해당 호출에 대한 트랜잭션 인터셉터를 거치지 않는다. 이미 열려 있는 트랜잭션은 계속 사용할 수 있다.
- **클래스 기반 프록시의 제약**: CGLIB는 `private`·`final` 메서드를 가로챌 수 없다. JDK 프록시는 인터페이스 호출을 가로채므로 target 구현 메서드가 final이라는 이유만으로 적용 불가가 되는 것은 아니다.
- **생성자에서의 DB 작업** — 생성자 자체는 빈의 프록시를 통과하지 않는다. 다만 이미 시작한 트랜잭션은 사용할 수 있다. Framework 7.1.1과 H2 2.5.252에서 `TransactionTemplate` 안에서 지연 싱글톤을 처음 조회했다. 생성자의 `JdbcTemplate`이 영수증 42를 삽입했고, 바깥 트랜잭션을 롤백하자 0행이 남았다. 빈이 만들어지는 시점에 따라 달라질 쓰기는 명시적인 서비스 메서드에 둔다.

### 예외와 롤백 규칙
프록시 밖으로 `RuntimeException`이나 `Error`가 전파되면 기본적으로 롤백을 요청한다. 체크 예외(`IOException` 등)가 전파되면 기본적으로 커밋을 시도한다. 예외를 처리한 위치와 트랜잭션에 이미 붙은 롤백 표시도 결과에 영향을 준다.

메서드별로는 `rollbackFor`와 `noRollbackFor`로 예외를 지정한다. 두 규칙이 모두 맞으면 실제 예외와 상속 거리가 가까운 쪽이 이긴다. 예를 들어 `rollbackFor = Exception.class`와 `noRollbackFor = ExpectedFailure.class`를 함께 쓰면 `ExpectedFailure`를 던져도 인터셉터가 롤백을 요청하지 않는다. DB/JPA가 이미 표시한 rollback-only 상태는 유지된다.

애플리케이션 전체에서 체크 예외도 기본 롤백하려면 Spring 6.2부터 `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)`를 사용할 수 있다.

`rollbackForClassName`과 `noRollbackForClassName`은 예외와 상위 타입의 전체 클래스명에서 부분 문자열을 찾는다. 예를 들어 `"ReportFailure"`는 상속 관계가 없는 `ReportFailureFollowup`에도 일치할 수 있다. `*` 등의 와일드카드는 해석하지 않는다. 타입과 하위 타입을 기준으로 판단할 때는 클래스 리터럴을 사용한다.

첫 표의 영수증 42를 저장하는 서비스 메서드다. 여기서 쓰는 `@Transactional`은 `org.springframework.transaction.annotation` 패키지에 있다.

```java
@Transactional(rollbackFor = IOException.class)
public void process() throws IOException {
    jdbc.update("insert into receipt (id) values (?)", 42);
    throw new IOException("확인 파일을 쓸 수 없음");
}
```

`jdbc`는 트랜잭션 매니저와 같은 데이터소스를 사용하는 `JdbcTemplate`이다. `jakarta.transaction.Transactional`로 같은 규칙을 지정하려면 `rollbackOn = IOException.class`를 쓴다. Framework 7.1.1의 `DataSourceTransactionManager`와 H2 2.5.252에서 매번 빈 테이블로 시작했다. 두 애너테이션 모두 [[#핵심 정의|첫 표]]와 같이 기본 설정에서는 1행, 롤백 대상을 지정하면 0행이 남았다.

테스트가 바깥 트랜잭션을 열고 호출하면 기본 롤백으로 두 결과의 차이를 가릴 수 있다. [[Spring 테스트 트랜잭션과 커밋 검증#Q. 서비스의 체크 예외 롤백 규칙은 어떻게 검증하는가?|같은 영수증으로 바깥 트랜잭션을 비교한 결과]]를 확인한다.

실제 파일과 DB를 함께 쓰는 경우는 [[파일 업로드 처리#전송된 파일과 DB 메타데이터가 서로 다른 결과로 남는 경우|파일 복사 뒤 메타데이터 등록]]에서 비교한다.

### Future 반환과 롤백 시점

Spring Framework 6.1부터 명령형 트랜잭션의 일반 프록시 경로는 대상 메서드가 반환한 `Future`가 그 시점에 이미 예외로 완료되었는지 확인한다. Framework 7.1.0에서는 `CompletableFuture.failedFuture(...)`처럼 이미 완료된 결과의 실패 원인에 같은 롤백 규칙을 적용한다. 예를 들어 기본 정책에서는 `RuntimeException` 원인의 실패가 롤백 대상이다.

Framework 7.1.0과 H2 2.5.252에서 서비스 프록시를 호출해 영수증 42를 삽입하고 `CompletableFuture`를 반환했다. 바깥 트랜잭션은 없고, 같은 `IllegalStateException`으로 완료하는 시점만 바꿨다. `join()`은 두 경우 모두 이 원인을 담은 `CompletionException`을 던졌다.

| Future가 실패한 시점 | 프록시 반환 직후의 영수증 | `join()` 실패 뒤의 영수증 |
|---|---|---|
| 서비스가 Future를 반환하기 전 | 0행 | 0행 |
| 프록시가 Future를 반환한 뒤 | 1행 | 1행 |

미완료 `Future`를 반환하면 프록시는 완료를 기다리지 않고 트랜잭션을 끝낸다. 비동기 업무의 DB 작업까지 롤백해야 한다면 그 작업이 실제로 실행되는 경계에서 트랜잭션을 연다.

### 리액티브 반환과 취소

`ReactiveTransactionManager`를 쓰면 반환한 Publisher를 구독할 때 트랜잭션을 시작한다. 리소스는 Reactor Context에 연결한다. 첫 요소를 받았다는 사실로 커밋을 판단할 수 없다.

- **트랜잭션 바깥에서 한 건만 받기** — 첫 요소 뒤 취소가 활성 트랜잭션에 닿으면 이미 실행한 SQL도 롤백한다. 바깥에서 `next()`를 붙여도 취소가 전달될 수 있다.

  ```java
  operator.transactional(source)
          .take(1);
  ```
- **트랜잭션 안쪽에서 소스 줄이기** — `take(1)`이 만든 소스는 첫 건을 전달한 뒤 트랜잭션 연산자에 정상 완료를 알린다. 이 경우 커밋할 수 있다.

  ```java
  operator.transactional(source.take(1));
  ```

Framework 7.1.0, Reactor Netty 1.4.0의 HTTP/1.1, H2 2.5.252에서 WebFlux가 진행 상태를 SSE로 보냈다. 서버는 R2DBC로 행을 INSERT하고 `started`를 보낸 뒤 다음 신호를 기다렸다. `TransactionalOperator`는 **응답 Flux 전체**를 감쌌다.

클라이언트가 `started`를 받은 직후에는 두 경로 모두 **별도 DB 연결에서 0행**이었다. 종료 뒤에는 서버의 트랜잭션 동기화 콜백과 별도 DB 조회로 다음 결과를 확인했다.

| HTTP 200과 `started` 수신 뒤 | 클라이언트가 더 받은 이벤트 | 서버 트랜잭션 종료 뒤 DB |
|---|---|---|
| 서버가 다음 값을 보내고 정상 완료 | `done` | 커밋, 1행 |
| 클라이언트가 구독을 취소하고 서버에 취소가 전달됨 | 없음 | 롤백, 0행 |

서버가 파일을 보내기 **전에 이미 커밋한** 다운로드 시작 기록은 클라이언트가 취소해도 남는다. 실제로 [[HTTP 호출 타임아웃과 재시도 예산#200을 받은 뒤 다운로드가 시간 초과로 끝나는 경우|상태 200과 첫 두 바이트만 받고 중단한 경우]]에도 시작 기록은 1건이었다.

#### 같은 대체값으로 끝나도 저장 결과가 다를 때

R2DBC로 주문 42를 삽입한 다음 애플리케이션이 `IllegalStateException`을 발생시켰다. 이 오류만 `onErrorResume`으로 받아 `pending`을 반환했고, 복구 연산자의 위치만 바꿨다. 두 경우 모두 INSERT는 1행에 적용됐고 구독자는 `pending`을 받았다.

| 복구 연산자의 위치 | 트랜잭션 종료 순서 | 별도 연결의 주문 42 |
|---|---|---|
| `transactional(...)` 안쪽 | 복구 → 커밋 | 1행 |
| `transactional(...)` 바깥 | 롤백 → 복구 | 0행 |

안쪽에서 복구하면 트랜잭션 연산자는 대체 Publisher의 정상 완료를 받는다. 바깥에서는 트랜잭션 연산자가 원래 오류로 롤백하고, 그 오류를 받은 `onErrorResume`이 대체값을 만든다. Framework 7.0.9·Reactor 3.8.7과 Framework 7.1.0·Reactor 3.9.0에서 동일했으며, 두 구성 모두 `r2dbc-h2` 1.1.0.RELEASE와 H2 2.5.252를 사용했다.

### MVC가 응답 JSON을 만들기 전에 커밋하는 경우

주문 API가 500을 반환하면 주문을 다시 만들어도 될까? Boot 4.2.1·Framework 7.1.1·Jackson 3.1.9·H2 2.5.252에서 `POST /orders/{id}`를 두 번 호출했다. `@Transactional`을 붙인 컨트롤러가 주문을 삽입하고 응답 객체를 반환한다.

두 요청에서 **상태값을 읽는 동작**만 바꿨다. 42번의 접근자는 `STORED`를 반환하고 43번의 접근자는 예외를 던진다.

| 발생 순서 | 주문 42 | 주문 43 |
|---|---|---|
| 컨트롤러 실행 중 | INSERT | INSERT |
| 프록시에서 반환 직전 | DB 커밋 | DB 커밋 |
| Jackson이 상태값을 읽을 때 | `STORED` | 예외 |
| HTTP 응답 | 200 | 500 |
| 응답 뒤 새로 조회 | 42번 1행 | 43번 1행 |

43번에서 MVC가 `HttpMessageNotWritableException`을 처리할 때 **HTTP 응답은 아직 확정되지 않아** 500을 보낼 수 있었다. 반면 **DB 커밋은 끝난 뒤**였다. 다시 주문하기 전에 원래 요청의 처리 결과부터 확인한다.

## 실무 관점
- **`readOnly = true`의 적용 범위** — Hibernate는 읽기 전용 상태와 flush 모드를 조정할 수 있다. JDBC 쓰기 차단 여부는 매니저·드라이버·DB에 따라 다르다. 복제본으로 조회를 보내려면 [[다중 데이터소스와 라우팅#읽기/쓰기 분리를 지연 커넥션 획득으로 처리|읽기 전용 풀을 고르는 시점]]도 맞춘다.
- **업무 단위와 응답 처리** — 함께 커밋할 변경은 서비스에서 묶는다. 명령형 트랜잭션을 컨트롤러에 적용해도 메서드 호출이 끝나면 [[#MVC가 응답 JSON을 만들기 전에 커밋하는 경우|응답 직렬화 전에 커밋]]할 수 있다. 메서드 안에서 외부 API를 기다리면 DB 연결까지 오래 점유할 수 있다.
- **프록시가 가로채는 메서드** — Spring 6.0부터 기본 클래스 기반 트랜잭션 프록시는 `protected`와 패키지 접근 메서드도 처리한다. JDK 프록시는 `public` 인터페이스 메서드를 대상으로 한다. `publicMethodsOnly=true`로 제한했는지, 호출이 실제로 프록시를 거쳤는지 확인한다.
- **캐시와 DB의 롤백 범위** — 가격을 바꾸고 같은 트랜잭션에서 다시 읽은 뒤 롤백하면, 일반 로컬 캐시에는 미커밋 가격이 남을 수 있다. [[Spring Cache 추상화#DB 롤백 뒤 캐시에는 어떤 가격이 남는가?|캐시 제거를 커밋 뒤로 미룬 실험]]에서 DB 값과 다음 조회 값을 비교한다.
- **테스트 종료 시 정리** — 테스트 트랜잭션에 참여한 변경은 기본적으로 롤백된다. [[Spring 테스트 트랜잭션과 커밋 검증#MockMvc 비동기 쓰기와 테스트 롤백|별도 스레드의 쓰기]]나 실제 서버 요청, `REQUIRES_NEW`가 독립적으로 커밋한 값은 새 연결에서 조회하고 정리한다.

### 실행기가 꽉 찰 때만 주문과 영수증이 함께 롤백된다면

주문 서비스가 42번을 INSERT하고 다른 빈의 영수증 저장 메서드를 호출한다. 이 메서드에는 `@Async`와 `@Transactional`을 함께 붙였다. 주문 서비스는 반환된 `CompletableFuture`가 정상 완료될 때까지 기다린 뒤 자기 트랜잭션을 롤백한다. 주문 42는 항상 사라진다. **영수증도 사라질까?**

Framework 7.1.1과 H2 2.5.252에서 `@EnableAsync`와 `@EnableTransactionManagement`를 켰다. 실행기는 워커 한 개, 대기열 0칸, 거부 정책은 `CallerRunsPolicy`다. 영수증은 미커밋 주문이 보이지 않아도 저장할 수 있게 외래 키가 없는 별도 테이블에 넣었다.

이 구성에서 비동기 인터셉터가 먼저 실행기에 작업을 넘긴다. 트랜잭션 인터셉터는 **그 작업을 실행하는 스레드**에서 전파 규칙을 적용한다.

| 실행기 · 전파 | 저장을 맡은 스레드 | 주문 42 조회 | 롤백 뒤 영수증 |
|---|---|---|---|
| 여유 · 기본 | 워커 | 안 보임 | 1행 |
| 포화 · 기본 | 호출자 | 보임 | 0행 |
| 포화 · 새 트랜잭션 | 호출자 | 안 보임 | 1행 |

- **기본 전파**(`REQUIRED`)에서 워커는 새 트랜잭션을 시작한다. 풀이 차면 호출자가 직접 실행하므로 그때만 주문과 같은 DB 연결을 썼다.
- **새 트랜잭션**(`REQUIRES_NEW`)에서는 호출자가 실행해도 별도 연결을 썼다. 워커가 실행했을 때도 영수증은 한 행 남았다. [[트랜잭션 전파와 격리#안쪽 트랜잭션에서 커넥션을 빌릴 수 있는가?|추가 연결을 얻을 수 있는지]]도 확인한다.

영수증 메서드 안에서 `TransactionSynchronizationManager.isActualTransactionActive()`는 모두 `true`였다. 어떤 트랜잭션에 참여했는지는 실행 스레드와 DB 세션 ID, 롤백 뒤 남은 행을 대조해 구분했다.

## 심화 Q&A

### Q. `this.inner()`도 새 트랜잭션을 열까?
기본 프록시 모드에서 `this.inner()`는 실제 대상 빈을 직접 호출하므로 `REQUIRES_NEW`가 적용되지 않는다. 바깥에서 이미 트랜잭션을 열었다면 그 안에서 SQL을 실행한다.

Framework 7.1.1과 H2 2.5.252에서 바깥 메서드가 영수증 42를 넣고 안쪽이 43을 넣었다. 안쪽이 정상 반환한 뒤 바깥에서 `IllegalStateException`을 던졌다.

| 43을 넣은 호출 | 안쪽 선언 | 남은 번호 |
|---|---|---|
| 자기 호출 | `REQUIRES_NEW` | 없음 |
| 다른 빈의 프록시 | `REQUIRED` | 없음 |
| 다른 빈의 프록시 | `REQUIRES_NEW` | 43 |

첫째 줄에서는 안쪽 선언을 읽지 않았다. 둘째 줄에서는 선언을 읽고 바깥 트랜잭션에 참여했다. 셋째 줄에서만 43의 커밋이 끝난 뒤 바깥 트랜잭션으로 돌아왔다.

### Q. 트랜잭션 매니저가 둘이면 어느 DB가 롤백될까?
선택된 로컬 매니저가 관리하는 DB에서만 롤백된다. Framework 7.1.1에서 주문 DB의 매니저 이름을 `transactionManager`, 감사 DB의 매니저 이름을 `auditTx`로 정했다. 두 H2 2.5.252 DB의 기본 자동 커밋은 켜져 있다.

빈 테이블에서 주문 DB에 영수증 42, 감사 DB에 기록 43을 `JdbcTemplate`으로 넣고 `IllegalArgumentException`을 던졌다. 주문 매니저를 `@Primary`로 두고 메서드·클래스의 지정만 바꿨다.

| 선택 조건 | 롤백한 DB | 남은 ID |
|---|---|---|
| `@Transactional`만 사용 | 주문 | 43 |
| 클래스에 감사 매니저 지정 | 감사 | 42 |
| 같은 클래스의 메서드에 주문 매니저 지정 | 주문 | 43 |

클래스의 `@Qualifier("auditTx")`보다 메서드의 `@Transactional("transactionManager")`가 우선했다. 선택하지 않은 쪽의 INSERT는 자동 커밋됐다.

`@Primary`까지 빼고 아무 지정 없이 호출하면 컨텍스트는 시작됐지만 첫 호출에서 `NoUniqueBeanDefinitionException`이 발생했다. 본문은 실행되지 않았다. `TransactionManagementConfigurer`로 기본 매니저를 지정할 수도 있다. 두 DB의 변경을 함께 확정해야 한다면 [[다중 데이터소스와 라우팅#Q. 두 DB를 함께 변경할 때 어떤 보장이 필요할까?|로컬 트랜잭션과 2단계 커밋의 차이]]를 확인한다.

### Q. AspectJ를 적용하면 자기 호출도 가로챌 수 있을까?
트랜잭션 애스펙트를 위빙한 클래스라면 `this.inner()`에도 적용된다. AspectJ 위빙(weaving)은 컴파일하거나 클래스를 로드할 때 바이트코드에 어드바이스를 삽입한다. 프록시 방식을 유지할 때는 독립적으로 커밋할 작업을 별도 빈에 두고 프록시를 통해 호출한다.

### Q. `readOnly = true`에서 INSERT가 거부되는 조건은?
PostgreSQL에서 **실제 트랜잭션이 읽기 전용**이면 일반 테이블의 INSERT가 SQLSTATE `25006`으로 거부된다. Spring의 `readOnly = true`가 DB까지 전달됐는지는 같은 연결에서 `SHOW transaction_read_only`로 확인한다.

Framework 7.1.1의 `DataSourceTransactionManager`, pgJDBC 42.7.15, PostgreSQL 19.0에서 새 읽기 전용 트랜잭션마다 영수증 42를 넣었다. 드라이버의 `readOnlyMode`와 매니저의 `setEnforceReadOnly` 설정을 바꿔 서버가 받은 명령과 결과를 비교했다.

| 드라이버 모드 | 강제 설정 | DB 읽기 전용 | 일반 테이블 |
|---|---|---|---|
| `transaction` | 끔 | on | 거부 |
| `ignore` | 끔 | off | 성공 |
| `ignore` | 켬 | on | 거부 |

기본 모드인 첫 행은 자동 커밋을 끈 연결에서 `BEGIN READ ONLY`로 시작했다. 둘째 행에서 드라이버는 JDBC 힌트를 무시했다. 셋째 행에서는 매니저가 `SET TRANSACTION READ ONLY`를 별도로 보냈다. 이 SQL을 지원하는 DB에서 쓸 수 있는 방식이다.

두 가지 조건을 더 바꿔 보자.

- **같은 연결에 미리 만든 임시 테이블**에는 세 경우 모두 INSERT가 성공했다.
- **이미 시작한 쓰기 트랜잭션**에 `REQUIRED`로 참여하자 세 경우 모두 바깥의 읽기·쓰기 설정을 따라 일반 테이블에도 저장됐다.

#### JPA에서 필드를 바꾸거나 벌크문을 실행하면?

Framework 7.1.1의 `JpaTransactionManager`와 Hibernate 7.4.18.Final로 새 읽기 전용 트랜잭션을 열었다. 트랜잭션 전용 세션은 `FlushMode.MANUAL`이었고, 수량 10으로 읽어 온 재고는 읽기 전용 상태였다. 매번 같은 초기값으로 H2 2.5.252에서 수량을 8로 바꿨다.

| 변경 방법 | 실행 직후 객체 | 커밋 뒤 DB |
|---|---:|---:|
| 수량 필드 수정 후 `flush()` | 8 | 10 |
| JPQL 벌크 UPDATE | 10 | 8 |

첫 행에서는 읽기 전용 엔티티의 필드 변경이 DB에 반영되지 않았다. 둘째 행의 [[JPA 영속성 컨텍스트#벌크 UPDATE 전후에 무엇을 동기화할까?|벌크문은 DB를 직접 변경]]했다. 쓰기를 차단해야 한다면 DB의 트랜잭션 모드와 계정 권한도 확인한다.

### Q. 명령형 트랜잭션에서 여러 DAO는 어떻게 같은 커넥션을 쓰는가?
같은 데이터소스를 쓰는 `JdbcTemplate`은 `DataSourceUtils`로 현재 트랜잭션의 연결을 찾는다. `TransactionSynchronizationManager`는 스레드마다 데이터소스나 `EntityManagerFactory`를 키로 자원을 관리한다. `@TransactionalEventListener`가 사용하는 완료 콜백도 여기에 등록된다.

[[다중 데이터소스와 라우팅#같은 풀을 썼는데 영수증 하나만 롤백된 이유|두 템플릿에 라우터와 원본 풀을 따로 주입한 예]]처럼 같은 스레드에서 같은 DB를 써도 연결이 달라질 수 있다.

Boot 4.2.1의 `JpaTransactionManager`, HikariCP, H2 2.5.252에서 재고 1번의 수량 10을 8로 바꿨다. 격리 수준은 `READ COMMITTED`다. 같은 시점에 `JdbcTemplate`과 원본 풀에서 직접 빌린 **별도 연결**로 같은 행을 읽었다.

| 조회 시점 | `JdbcTemplate` | 별도 연결 |
|---|---:|---:|
| 관리 객체만 변경 | 10 | 10 |
| `flush()` 직후 | 8 | 10 |
| 커밋 뒤 새 조회 | 8 | 8 |

첫 행에서는 아직 UPDATE가 실행되지 않았다. [[JPA 영속성 컨텍스트#Q. `flush()`와 `commit()`은 어떻게 다른가?|SQL을 보낸 뒤]]에야 같은 트랜잭션의 `JdbcTemplate`이 8을 읽었다. 두 번째 행에서 커밋 대신 롤백하면 이후 두 경로 모두 10을 읽었다. 스레드를 옮긴 비동기 작업에는 이 명령형 트랜잭션의 연결이 전파되지 않는다.

### Q. 파일 저장에 실패한 영수증 42를 다시 처리하면 왜 DB 오류가 나는가?
첫 요청의 `IOException`이 호출자에게 전달될 때 DB에는 이미 행이 남아 있을 수 있다. [[#예외와 롤백 규칙|영수증을 저장하는 메서드]]에 `receipt(id int primary key)`를 사용했다. 파일 쓰기 실패는 INSERT 직후 `IOException`을 던져 재현했다. Framework 7.1.1과 H2 2.5.252에서 같은 ID로 서비스 프록시를 두 번 호출했다.

- 기본 규칙에서는 첫 호출이 `IOException`으로 끝나도 42번이 커밋됐다. 재시도는 `IOException`을 던지는 줄에 이르기 전 INSERT에서 `DuplicateKeyException`으로 실패했다.
- `rollbackFor = IOException.class`를 적용하면 두 번 모두 INSERT 이후 `IOException`이 발생했다. 각 호출이 롤백돼 42번은 남지 않았다.

재시도 계획을 세울 때는 실패 직후 새 트랜잭션에서 확인한 DB 상태와 이미 생성한 파일의 상태를 함께 본다.

## 관련 개념
- [트랜잭션 전파와 격리](트랜잭션%20전파와%20격리.md) — 안쪽 작업의 예외를 바깥에서 잡은 뒤 커밋하면 두 재고 행에 무엇이 남는지 확인한다.
- [JPA 영속성 컨텍스트](JPA%20영속성%20컨텍스트.md)
- [프록시 기반 AOP 동작 원리](../AOP/프록시%20기반%20AOP%20동작%20원리.md)

## 참고 자료

Spring Framework 6.2·7.0·7.1의 프록시 기반 트랜잭션을 다룬다. 예외로 완료된 `Future`의 롤백은 6.1부터 지원하며 구현 조건은 7.1.0 기준이다.

리액티브 구독 취소는 Framework 7.0.9·7.1.0과 r2dbc-h2 1.1.0.RELEASE, H2 2.4.240·2.5.252에서 비교했다.

읽기 전용 예제는 Framework 7.1.1에서 JDBC에 pgJDBC 42.7.15와 PostgreSQL 19.0, JPA에 Hibernate ORM 7.4.18.Final과 H2 2.5.252를 썼다.

### 트랜잭션 경계와 롤백 규칙

- [Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) — 가시성·기본 속성·rollbackOn·매니저 지정.
- Spring Framework 7.1.1 [Spring 애너테이션 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/annotation/SpringTransactionAnnotationParser.java#L77-L89) · [Jakarta 애너테이션 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/annotation/JtaTransactionAnnotationParser.java#L61-L68) — `rollbackFor`와 `rollbackOn`을 각각 롤백 규칙으로 변환하는 과정.
- [TransactionAspectSupport 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionAspectSupport.java) — 메서드와 대상 클래스의 한정자, 기본 트랜잭션 매니저 선택 순서.
- [Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) — 참여 트랜잭션과 rollback-only.
- [AbstractPlatformTransactionManager 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java) — 참여/새 물리 트랜잭션의 commit 경계와 rollback-only 분기.
- [RollbackRuleAttribute 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/RollbackRuleAttribute.java) — 클래스 타입과 예외명 패턴의 매칭.
- [RuleBasedTransactionAttribute 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/RuleBasedTransactionAttribute.java) — 상속 거리가 가장 가까운 규칙 선택.

### 반환값과 비동기 완료·취소

- [Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — Framework 6.1 이후 반환 시 이미 실패한 Future의 롤백.
- [TransactionAspectSupport 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionAspectSupport.java) — Future 반환 시 실패 원인의 롤백 판정과 리액티브 취소 시 롤백 경로.
- [Programmatic Transaction Management — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/data-access/transaction/programmatic.adoc) — `TransactionalOperator`의 완료와 취소 계약.
- [TransactionalOperatorImpl 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-tx/src/main/java/org/springframework/transaction/reactive/TransactionalOperatorImpl.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/reactive/TransactionalOperatorImpl.java) — 완료·오류·취소 신호에 따라 종료를 결정하는 코드.
- [Framework 7.1.1의 비동기 어드바이스 순서](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncAnnotationBeanPostProcessor.java#L74-L78) · [작업 안에서 다음 인터셉터 호출](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-aop/src/main/java/org/springframework/aop/interceptor/AsyncExecutionInterceptor.java#L98-L115) · [명령형 트랜잭션의 스레드 범위](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/annotation/Transactional.java#L87-L94) — 실행기 제출 뒤 트랜잭션 경계를 정하는 위치.
- [JDK 25 CallerRunsPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.CallerRunsPolicy.html) — 포화된 실행기가 종료 전 제출 스레드에서 작업을 실행하는 조건.
- [MVC의 메서드 호출과 반환값 처리 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/ServletInvocableHandlerMethod.java#L104-L126) — 컨트롤러 반환 뒤 메시지 변환으로 넘기는 순서.

### 연결 공유와 테스트 트랜잭션

- [JpaTransactionManager 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/orm/jpa/JpaTransactionManager.html) — 리소스 바인딩과 JDBC/JPA 경계.
- [Spring Transaction Resource Synchronization](https://docs.spring.io/spring-framework/reference/data-access/transaction/tx-resource-synchronization.html) — `JdbcTemplate`·`DataSourceUtils`의 트랜잭션 연결 사용과 `TransactionAwareDataSourceProxy`.
- [TestContext transaction management](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html) — 테스트 관리 트랜잭션·별도 스레드·독립 애플리케이션 트랜잭션.

### 읽기 전용 설정과 쓰기 제한

- [HibernateJpaDialect 7.1.1 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-orm/src/main/java/org/springframework/orm/jpa/vendor/HibernateJpaDialect.java#L138-L170) — 읽기 전용 트랜잭션의 flush 모드와 트랜잭션 전용 세션의 기본 읽기 전용 상태.
- [DataSourceTransactionManager 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java#L431-L452) — JDBC 힌트와 명시 SQL 강제의 차이.
- [pgJDBC 연결 설정](https://jdbc.postgresql.org/documentation/use/#connection-parameters) — readOnlyMode 설정과 BEGIN READ ONLY 조건.
- [42.7.15 PGProperty](https://github.com/pgjdbc/pgjdbc/blob/REL42.7.15/pgjdbc/src/main/java/org/postgresql/PGProperty.java#L614-L621) — readOnlyMode의 기본값.
- [PostgreSQL 19 SET TRANSACTION](https://www.postgresql.org/docs/19/sql-set-transaction.html) — 읽기 전용 트랜잭션의 명령 제한과 임시 테이블 예외.
