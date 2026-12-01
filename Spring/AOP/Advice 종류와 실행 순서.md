---
category: "Spring/AOP"
tags: ["spring", "aop", "advice", "aspectj", "order"]
updated: 2026-12-01
---

# Advice 종류와 실행 순서

## 핵심 정의
Spring AOP에서 프록시를 거친 메서드 실행이 조인포인트(join point)다. 여기에 인증이나 시간 측정처럼 덧붙이는 동작을 어드바이스(advice)라고 한다.

## 동작 원리 / 구조

### 단일 Aspect 내 실행 순서
같은 Aspect의 다섯 어드바이스가 주문 42의 상태 조회를 대상으로 한다. `@Around`가 `proceed()`를 한 번 호출하면 `@Before`를 거쳐 주문 메서드에 들어간다. 어드바이스 자체는 실패하지 않는다.

| 주문 메서드의 결과 | 이어서 실행되는 순서 |
|---|---|
| 상태 `"접수"` 반환 | `@AfterReturning` → `@After` |
| 조회 예외 발생 | `@AfterThrowing` → `@After` |

두 경로 모두 바깥 `@Around`로 돌아온다. 정상 경로에서는 `proceed()`가 `"접수"`를 반환한다. 실패 경로에서는 같은 호출 지점에서 예외가 던져지므로 `catch`로 대체 값을 반환하거나 `finally`에서 정리할 수 있다.

### 어드바이스 타입별 특징
- **`@Before`**는 대상 메서드 앞에서 실행된다. 정상 반환하면 안쪽 호출을 계속하고, 인증에 실패해 예외를 던지면 중단한다.
- **`@Around`**는 안쪽 체인을 감싼다. `ProceedingJoinPoint.proceed()`의 호출 횟수·시점·인자를 정하고 반환값도 바꿀 수 있다. 호출을 생략하면 대상 메서드와 안쪽 어드바이스를 모두 건너뛴다.
- **`@AfterReturning`**은 정상 반환값을 읽을 수 있다. 이 어드바이스가 호출자에게 다른 객체를 대신 전달할 수는 없다.
- **`@AfterThrowing`**은 대상에서 전파되는 예외를 관찰한다. 여기서 정상 반환으로 복구할 수는 없고, 새 예외를 던지면 원래 예외를 가릴 수 있다.
- **`@After`**는 실행이 이 어드바이스까지 진입했다면 `finally`처럼 정상·예외 경로 모두에서 실행된다.

### 다수 Aspect 간 실행 순서
서로 다른 Aspect가 같은 조인포인트를 매칭할 경우, Spring AOP는 AspectJ의 우선순위(precedence) 규칙을 따른다.
- Aspect 간 순서는 `@Order(n)` 애노테이션(숫자가 낮을수록 높은 우선순위) 또는 `Ordered` 인터페이스 구현으로 제어한다.
- "들어갈 때"는 우선순위가 높은(숫자가 작은) Aspect의 전처리 어드바이스가 먼저 실행되고, "나갈 때"는 반대로 우선순위가 높은 Aspect의 후처리 어드바이스가 나중에 실행된다. 즉 높은 우선순위 Aspect가 낮은 우선순위 Aspect를 감싸는(sandwich) 구조가 된다.

```
[Order=1] Around 전 → [Order=2] Around 전 → 대상 메서드
→ [Order=2] Around 후 → [Order=1] Around 후
```

같은 Aspect 안에서 같은 타입의 어드바이스가 여러 개 매칭되면 실행 순서는 정의되지 않는다. 소스 코드 선언 순서나 클래스 파일의 메서드 순서에 의존하지 않는다.

## 실무 관점
주문 42를 저장하는 메서드에 시간 측정 어드바이스와 트랜잭션 어드바이스를 함께 적용했다. 바깥에 기존 트랜잭션이 없고, 메서드는 성공한다. Spring Framework 7.1.0과 H2에서 측정 위치만 바꿔 관찰한 순서다.

| 측정 위치 | 관찰한 순서 |
|---|---|
| 트랜잭션 바깥 | 측정 시작 → 주문 저장 → 커밋 완료 → 측정 종료 |
| 트랜잭션 안쪽 | 측정 시작 → 주문 저장 → 측정 종료 → 커밋 완료 |

두 경우 모두 주문 한 건이 남지만, 안쪽에서 잰 시간에는 커밋을 기다린 시간이 빠진다. 커밋 완료는 트랜잭션 동기화의 `afterCommit()`으로 확인했다. `@Order`는 서로 다른 어드바이스의 순서를 정하므로 등록된 트랜잭션 Advisor의 우선순위와 함께 확인한다.

- **`proceed()`의 호출 횟수**: 캐시 적중처럼 건너뛸 의도가 있을 때는 호출하지 않을 수 있다. 반대로 재시도용 어드바이스가 여러 번 호출하면 안쪽 어드바이스와 대상 메서드도 다시 실행될 수 있다. 재시도가 트랜잭션 경계의 안쪽에 있으면 실패한 같은 트랜잭션을 반복 사용할 수 있으므로 [[Spring Retry와 재시도 전략]]의 순서와 업무 부수 효과를 확인한다.
- **예외를 처리하는 어드바이스** — `@AfterThrowing`에서 새 예외를 던지면 원래 예외가 가려질 수 있다. 예외를 받아 대체 결과를 반환하려면 `@Around`에서 처리한다.
- `@After`(finally)에서 리소스 정리를 할 때 예외가 발생한 상태라는 것을 인지하지 못하고 정상 흐름을 가정한 코드를 작성하면, 예외 상황에서 NPE 등 2차 장애로 이어질 수 있다.
- 성능이 중요한 경로에서는 어드바이스 개수가 늘어날수록 체인이 길어지므로, 꼭 필요한 조인포인트에만 포인트컷을 좁게 설계하는 것이 좋다.

## 심화 Q&A

### Q. `@Around`만으로 나머지 네 가지 어드바이스를 모두 대체할 수 있는데, 왜 여전히 세분화된 어드바이스 타입을 쓰는가?
호출 전이나 정상 반환 뒤에만 동작을 넣으려면 `@Before`나 `@AfterReturning`으로 범위를 고정한다. `@Around`에서는 `ProceedingJoinPoint.proceed()`를 직접 다루므로 호출을 빠뜨리면 안쪽 체인이 실행되지 않는다. 대체 반환값처럼 호출 결과를 바꾸는 경우에 이 제어가 필요하다.

### Q. 같은 Aspect에 `@Before`가 여러 메서드로 선언되어 있을 때 실행 순서를 어떻게 보장하는가?
Spring의 `@Aspect` 클래스에서 같은 타입의 어드바이스끼리는 실행 순서가 정의되지 않는다. 순서가 필요하면 하나의 어드바이스 메서드 안에서 명시적으로 호출하거나, 별도 Aspect로 분리하고 서로 다른 `@Order`를 지정한다.

### Q. 인증(Aspect A, `@Order(1)`)과 트랜잭션(Aspect B, `@Order(2)`)이 같은 메서드에 걸려 있고, 인증에서 예외를 던지면 트랜잭션은 어떻게 되는가?
해당 프록시에서 인증 Aspect가 바깥을 감싸고 안쪽 체인으로 진행하기 전에 예외를 던지면, 그 안쪽 트랜잭션 Advisor에는 진입하지 않는다. 따라서 그 Advisor가 새 트랜잭션을 시작하는 일도 없다. 다만 호출자가 이미 시작한 외부 트랜잭션까지 없다는 뜻은 아니다. 예외가 외부 트랜잭션 경계로 전파되면 해당 경계의 롤백 규칙이 적용된다.

### Q. `@AfterReturning`에서 반환값을 "교체할 수 없다"는 제약을 실무에서 우회해야 한다면 어떻게 하는가?
`@AfterReturning`의 `returning` 속성은 기존 반환 객체를 바인딩할 뿐 다른 반환 참조로 교체할 수 없다. 객체 자체가 가변이면 그 상태는 변경할 수 있다. 반환값 변형(예: 응답 마스킹, 래핑)이 필요하면 `@Around`에서 `proceed()`의 반환값을 받아 가공한 뒤 그 값을 리턴해야 한다. 이는 어드바이스 타입 선택이 "관찰만 할 것인가, 개입할 것인가"에 달려 있다는 근본 기준을 보여주는 사례다.

### Q. 같은 Aspect의 `@Around`와 `@Before`가 동시에 걸려 있을 때, `@Around`가 예외를 삼키면 `@AfterThrowing`이나 `@AfterReturning`은 어떻게 되는가?
Framework 7.1.0에서 대상 주문 메서드는 예외를 던지고, 이를 감싼 `@Around`는 예외를 받아 `"pending"`을 반환하도록 했다. 관찰 순서는 **안쪽 `@AfterThrowing` → 안쪽 `@After` → `@Around`의 `catch` → 바깥 Aspect의 `@AfterReturning`에서 반환값 `"pending"` 확인**이었다. 같은 호출에서 안쪽은 예외를, 바깥은 복구된 반환값을 관찰한다. 안쪽 `@AfterReturning`이 다시 실행되지는 않는다.

### Q. 포인트컷 표현식이 넓어서 같은 메서드에 우연히 여러 Aspect가 매칭될 때, 이를 사전에 감지하는 방법은?
런타임에 자동으로 경고해주는 기본 기능은 없으므로, 코드 리뷰나 통합 테스트에서 실제 실행 로그 순서를 확인하는 것이 현실적이다. 포인트컷을 가능한 한 좁고 명시적으로(`@annotation`, 특정 패키지 한정 `execution` 표현식 등) 작성해 의도치 않은 중첩 적용을 예방하는 것이 근본 대책이다.

## 관련 개념
- [프록시 기반 AOP 동작 원리](프록시%20기반%20AOP%20동작%20원리.md)
- [JDK Dynamic Proxy와 CGLIB](JDK%20Dynamic%20Proxy와%20CGLIB.md)

## 참고 자료

적용 범위: Spring Framework 7.0·7.1의 @AspectJ 스타일 Spring AOP.

- [Declaring Advice](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html) — Spring Framework 7.1의 `proceed()` 호출 횟수, 반환·예외 경계, 어드바이스 우선순위.
- [트랜잭션과 프로파일링 어드바이스의 순서](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/applying-more-than-just-tx-advice.html) — 트랜잭션의 시작과 완료를 포함해 측정하는 어드바이스 배치.
- [Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — 트랜잭션 경계를 벗어난 예외와 롤백 규칙.
