---
category: "Spring/AOP"
tags: ["spring", "aop", "advice", "aspectj", "order"]
aliases: ["어드바이스", "@Around"]
updated: 2026-12-20
---

# Advice 종류와 실행 순서

## 핵심 정의
[[프록시 기반 AOP 동작 원리#핵심 정의|Spring의 관점 지향 프로그래밍(AOP)]]에서 어드바이스(advice)는 주문 상태를 조회하기 전에 인증하거나 조회에 걸린 시간을 재는 것처럼 메서드 실행에 덧붙이는 동작이다. 이렇게 동작을 적용할 수 있는 지점을 조인포인트(join point)라고 한다. Spring AOP는 프록시가 가로챈 메서드 실행에 어드바이스를 적용한다.

한 메서드에 여러 어드바이스를 적용하면 순서에 따라 예외를 받는 쪽이 달라진다. 주문 42를 저장하다 실패한 뒤 호출자는 똑같이 `pending`을 받아도 [[#같은 대체 반환값인데 주문 저장 결과가 달라질 때|DB에 주문이 남는 경우와 사라지는 경우]]가 갈린다.

## 동작 원리 / 구조

### 단일 Aspect 내 실행 순서
하나의 애스펙트(aspect)에 모은 다섯 어드바이스를 주문 42의 상태 조회에 적용한다. `@Around`에서 `proceed()`를 한 번 호출하며, 어드바이스 자체는 실패하지 않는 예다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 18
---
flowchart TB
    accTitle: 주문 42 조회가 성공하거나 예외로 끝날 때의 어드바이스 순서
    accDescr: Around의 proceed 호출 뒤 Before와 주문 42 조회가 실행된다. 조회가 접수 상태를 반환하면 AfterReturning, 예외를 던지면 AfterThrowing이 실행된다. 두 경로 모두 After가 끝나면 같은 Around의 proceed 호출 지점에서 접수 값을 받거나 예외를 받는다.
    A["@Around에서 proceed()<br/>→ @Before"] --> C["주문 42 조회"]
    C -->|접수 반환| D["@AfterReturning"]
    C -->|조회 예외| E["@AfterThrowing"]
    D --> F["@After"]
    E --> F
    F --> G["같은 @Around로 복귀<br/>반환값 또는 예외"]
```

정상 경로에서는 `proceed()`가 `"접수"`를 반환한다. 실패 경로에서는 같은 호출 지점에서 예외가 던져지므로 `catch`로 대체 값을 반환하거나 `finally`에서 정리할 수 있다.

### 어드바이스 타입별 특징
- `@Before`는 대상 메서드 앞에서 실행된다. 정상 반환하면 안쪽 호출을 계속하고, 인증에 실패해 예외를 던지면 중단한다.
- `@Around`는 안쪽 체인을 감싼다. `ProceedingJoinPoint.proceed()`의 호출 횟수·시점·인자를 정하고 반환값도 바꿀 수 있다. 호출을 생략하면 대상 메서드와 안쪽 어드바이스를 모두 건너뛴다.
- `@AfterReturning`은 정상 반환값을 읽을 수 있다. 이 어드바이스가 호출자에게 다른 객체를 대신 전달할 수는 없다.
- `@AfterThrowing`은 대상에서 전파되는 예외를 관찰한다. 여기서 정상 반환으로 복구할 수는 없고, 새 예외를 던지면 원래 예외를 가릴 수 있다.
- `@After`는 실행이 이 어드바이스까지 진입했다면 `finally`처럼 정상·예외 경로 모두에서 실행된다.

### 다수 Aspect 간 실행 순서
서로 다른 애스펙트가 같은 호출에 적용되면 `@Order`나 `Ordered`로 우선순위를 정한다. 숫자가 작은 쪽이 다른 애스펙트를 감싼다. 두 `@Around`가 한 번씩 `proceed()`를 호출하고 대상이 정상 반환하는 예다.

```text
순서 1 진입
  순서 2 진입
    주문 42 조회 → 접수
  순서 2 복귀
순서 1 복귀
```

같은 Aspect 안에서 같은 타입의 어드바이스가 여러 개 매칭되면 실행 순서는 정의되지 않는다. 소스 코드 선언 순서나 클래스 파일의 메서드 순서에 의존하지 않는다.

## 실무 관점
주문 42를 저장하는 메서드에 시간 측정 어드바이스와 트랜잭션 어드바이스를 함께 적용했다. 바깥에 기존 트랜잭션이 없고, 메서드는 성공한다. Spring Framework 7.1.0과 H2에서 측정 위치만 바꿔 관찰한 순서다.

| 측정 위치 | 관찰한 순서 |
|---|---|
| 트랜잭션 바깥 | 측정 시작 → 주문 저장 → 커밋 완료 → 측정 종료 |
| 트랜잭션 안쪽 | 측정 시작 → 주문 저장 → 측정 종료 → 커밋 완료 |

두 경우 모두 주문 한 건이 남지만, 안쪽에서 잰 시간에는 커밋을 기다린 시간이 빠진다. 커밋 완료는 트랜잭션 동기화의 `afterCommit()`으로 확인했다. `@Order`는 서로 다른 어드바이스의 순서를 정하므로 등록된 트랜잭션 Advisor의 우선순위와 함께 확인한다.

**`proceed()`를 꼭 한 번 호출해야 할까?** 캐시 적중처럼 건너뛸 의도가 있을 때는 호출하지 않을 수 있다. 반대로 재시도용 어드바이스가 여러 번 호출하면 안쪽 어드바이스와 대상 메서드도 다시 실행될 수 있다. 재시도가 트랜잭션 경계의 안쪽에 있으면 실패한 같은 트랜잭션을 반복 사용할 수 있으므로 [[Spring Retry와 재시도 전략#실무 관점|각 시도에서 새 트랜잭션을 여는 조건]]과 업무 부수 효과를 확인한다.

### 호출자가 예외를 받았는데 실패 로그가 없는 경우

처음 그림과 같은 다섯 어드바이스를 한 애스펙트에 둔다. Spring Framework 7.1.1에서 같은 예외를 던지는 위치만 바꿨다. `@Around`는 예외를 그대로 전달한다.

세 경우 모두 예외는 `@Around`의 `proceed()`를 거쳐 호출자에게 돌아온다. 표는 그 안쪽에서 실패 기록(`@AfterThrowing`)과 정리(`@After`)가 실행됐는지 보여 준다.

| 예외가 난 곳 | 조회 | 기록·정리 |
|---|---|---|
| `@Before` | 미실행 | 없음 |
| 조회 메서드 | 실패 | 실패 기록 → 정리 |
| `@AfterReturning` | 성공 | 정리 |

`@Before`에서 중단되면 안쪽 실패 로깅까지 진입하지 않는다. `@AfterReturning`에서 실패했을 때도 이미 정상 반환 경로로 나온 상태다. 세 경우를 모두 기록하려면 이 호출들을 감싼 `@Around`의 `proceed()`에서 예외를 관찰한다.

### 같은 대체 반환값인데 주문 저장 결과가 달라질 때

바깥에 기존 트랜잭션이 없는 상태에서 주문 42를 삽입했다. 삽입이 성공하자 대상 메서드가 업무용 런타임 예외를 던졌다. 복구용 `@Around`는 이 예외를 잡아 `pending`을 반환한다. Spring Framework 7.1.0과 H2 2.5.252에서 트랜잭션 Advisor 순서를 20에 두고, 복구 순서만 바꾼 뒤 DB를 다시 조회했다.

| 복구 순서 | 트랜잭션 Advisor가 본 결과 | 호출 결과 · 남은 주문 |
|---|---|---|
| 10 · 트랜잭션 바깥 | 업무 예외를 받아 롤백 | `pending` · 0건 |
| 30 · 트랜잭션 안쪽 | `pending`이 반환되어 커밋 | `pending` · 1건 |

테스트에서는 호출자가 읽은 대체값과 커밋 후 행 수를 따로 확인한다. 예외가 트랜잭션 경계까지 전파됐을 때 적용되는 규칙은 [[Transactional 동작 원리#예외와 롤백 규칙|예외와 롤백 규칙]]에서 다룬다.

## 심화 Q&A

### Q. 언제 `@Before`로 충분하고 언제 `@Around`가 필요할까?
호출 전이나 정상 반환 뒤에만 동작을 넣으려면 `@Before`나 `@AfterReturning`으로 범위를 고정한다. `@Around`에서는 `ProceedingJoinPoint.proceed()`를 직접 다루므로 호출을 빠뜨리면 안쪽 체인이 실행되지 않는다. 대체 반환값처럼 호출 결과를 바꾸는 경우에 이 제어가 필요하다.

### Q. 같은 애스펙트의 `@Before` 두 개는 어느 쪽이 먼저일까?
Spring의 `@Aspect` 클래스에서 같은 타입의 어드바이스끼리는 실행 순서가 정의되지 않는다. 순서가 필요하면 하나의 어드바이스 메서드 안에서 명시적으로 호출하거나, 별도 Aspect로 분리하고 서로 다른 `@Order`를 지정한다.

### Q. 인증이 거절됐는데 왜 기존 작업까지 롤백될까?

기존 트랜잭션에 참여한 인터셉터가 인증 예외를 관찰하면 그 트랜잭션에 롤백 표시를 남길 수 있다. 인증이 그 인터셉터보다 먼저 호출을 중단하면 결과가 달라진다.

호출자가 먼저 트랜잭션을 열고 주문 42의 **시도 기록**을 쓴다. 이어서 다른 빈의 `saveOrder()`를 호출하고 인증 실패 예외(`RuntimeException`)를 잡은 뒤 커밋을 시도한다. Spring Framework 7.1.1과 H2 2.5.252에서 트랜잭션 어드바이스의 순서는 20, 전파는 기본 `REQUIRED`로 고정했다. 인증용 `@Before`가 속한 애스펙트의 순서만 바꿨다.

| 인증 순서 | 예외를 잡은 직후 | 종료 후 시도 기록 |
|---|---|---|
| 10 · 참여 전 거절 | 롤백 표시 없음 | 1건 |
| 30 · 참여 후 거절 | 롤백 표시 있음 | 0건 |

두 경우 모두 주문 저장 메서드 본문은 실행되지 않았다. 순서가 30이면 예외가 트랜잭션 인터셉터를 통과한 뒤 호출자에게 전달된다. 호출자가 예외를 잡아도 [[트랜잭션 전파와 격리#rollback-only 표시 뒤 바깥에서 보이는 값|이미 남은 롤백 표시]] 때문에 커밋 시도에서 `UnexpectedRollbackException`이 발생했다.

기존 트랜잭션이 없는 호출도 비교해 보자. 순서가 10이면 인증 검사 때 트랜잭션이 아직 없었고, 30이면 새 트랜잭션 안에서 검사한 뒤 롤백했다.

### Q. `@AfterReturning`에서 반환 객체를 바꾸면 호출자에게 보일까?

`@AfterReturning`이 받은 가변 객체의 필드를 바꾸면 호출자도 바뀐 값을 본다. 어드바이스의 매개변수에 새 객체를 대입해도 호출자가 받는 객체는 그대로다.

Framework 7.0.9·7.1.0에서 주문 42의 상태 `접수`를 가변 객체에 넣어 반환했다. `@AfterReturning`이 `확인`을 기록하는 위치만 바꿨다.

| 어드바이스에서 한 일 | 호출자가 읽은 상태 |
|---|---|
| 매개변수에 새 상태 객체를 대입 | `접수` |
| 받은 객체의 상태 필드를 변경 | `확인` |

두 경우 모두 `returning`으로 받은 객체와 호출자가 받은 객체를 `==`로 비교한 결과는 `true`였다. 호출자에게 다른 객체를 돌려주려면 `@Around`에서 `proceed()`의 결과를 받아 새 객체를 반환한다.

### Q. `@Around`가 복구한 실패를 어느 어드바이스가 볼까?
대상 메서드가 던진 예외는 같은 애스펙트의 `@AfterThrowing`이 본다. 바깥 애스펙트의 `@AfterReturning`은 복구된 값을 본다. Framework 7.1.1에서 주문 조회가 실패하고 `@Around`가 `"pending"`을 반환한 순서다.

```text
주문 조회에서 예외 발생
  안쪽 @AfterThrowing
  안쪽 @After
  @Around가 잡아 pending 반환
바깥 @AfterReturning → pending
```

안쪽 `@AfterReturning`은 실행되지 않는다. 예외가 이미 그 지점을 지나 `@Around`에 도달했기 때문이다.

### Q. 주문 저장에만 붙인 감사 로그가 조회에도 남는지 어떻게 검사할까?
같은 빈에서 적용할 메서드와 제외할 메서드를 하나씩 호출해 어드바이스별 실행 횟수와 순서를 확인한다. 예를 들어 주문 저장에만 감사 로그가 필요하면 저장에서 한 번, 조회에서 0번이어야 한다. 두 메서드 모두에서 남는다면 `@annotation`이나 패키지·메서드를 한정한 `execution` 표현식으로 적용 범위를 좁힌다.

## 관련 개념
- [프록시 기반 AOP 동작 원리](프록시%20기반%20AOP%20동작%20원리.md)
- [JDK Dynamic Proxy와 CGLIB](JDK%20Dynamic%20Proxy와%20CGLIB.md) — 같은 `final` 메서드에 어드바이스가 적용될 때와 호출 자체를 가로채지 못할 때를 비교한다.

## 참고 자료

Spring Framework 7.0·7.1에서 `@AspectJ` 형식으로 선언한 Spring AOP를 다룬다.

- [Declaring Advice](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html) — Spring Framework 7.1.1의 `proceed()` 호출 횟수, 반환·예외 경계, 어드바이스 우선순위.
- [정상 반환 인터셉터 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-aop/src/main/java/org/springframework/aop/framework/adapter/AfterReturningAdviceInterceptor.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-aop/src/main/java/org/springframework/aop/framework/adapter/AfterReturningAdviceInterceptor.java) — 어드바이스 호출 뒤 대상의 반환 참조를 그대로 전달한다.
- [트랜잭션과 프로파일링 어드바이스의 순서](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/applying-more-than-just-tx-advice.html) — 트랜잭션의 시작과 완료를 포함해 측정하는 어드바이스 배치.
- [Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) — Framework 7.1의 `REQUIRED` 참여 범위와 롤백 표시가 바깥 커밋에 미치는 영향.
- [Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — 트랜잭션 경계를 벗어난 예외와 롤백 규칙.
- [TransactionAspectSupport 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionAspectSupport.java) — 안쪽 체인의 예외와 정상 반환을 처리하는 위치.
