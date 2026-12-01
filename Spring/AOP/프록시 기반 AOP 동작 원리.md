---
category: "Spring/AOP"
tags: ["spring", "aop", "proxy", "spring-framework", "di"]
aliases: ["Spring AOP", "스프링 AOP"]
updated: 2026-12-01
---

# 프록시 기반 AOP 동작 원리

## 핵심 정의
Spring AOP(Aspect-Oriented Programming)는 로깅·트랜잭션처럼 여러 메서드에 공통으로 필요한 동작을 각 업무 메서드에서 분리한다. 컨테이너는 어드바이스가 적용되는 빈을 프록시(proxy)로 감싼다. 호출자가 받은 프록시가 부가 기능을 실행한 뒤 실제 대상에 위임한다.

JDK 동적 프록시와 CGLIB는 이 호출을 받는 프록시 클래스의 바이트코드를 생성할 수 있다. AspectJ는 위빙(weaving)으로 대상 클래스 자체를 변경한다. 두 방식의 차이는 아래 주문 예제처럼 대상 메서드 본문에서 다시 호출할 때 드러난다.

## 동작 원리 / 구조
주문 서비스의 `place()`가 같은 객체의 `reserve()`를 직접 호출한다. 호출자가 주입받은 프록시를 실제로 통과하는 화살표를 따라가 보자.

```mermaid
---
config:
  sequence:
    width: 52
---
sequenceDiagram
    accTitle: 외부 place 호출과 내부 reserve 호출
    accDescr: 호출자가 프록시의 place를 부르면 어드바이스 체인을 지나 대상에 도달한다. 대상이 자기 reserve를 부를 때는 새 체인이 열리지 않는다. 결과나 예외는 처음 체인을 따라 호출자에게 돌아온다.
    participant C as 호출자
    participant P as 프록시·체인
    participant T as 대상
    C->>P: place()
    P->>P: 실행 전 처리
    P->>T: place()
    T->>T: this.reserve()
    T-->>P: 결과 또는 예외
    P->>P: 실행 후 처리
    P-->>C: 결과 또는 예외
```

핵심 제약은 이 구조에서 자연스럽게 도출된다.
- **프록시를 거치지 않는 호출은 부가 기능이 적용되지 않는다.** 같은 클래스 내부에서 `this.method()` 형태로 자기 자신의 다른 메서드를 호출하면 프록시를 우회하므로 self-invocation 문제가 발생한다.
- **프록시 종류와 어드바이스의 정책에 따라 가시성이 다르다.** JDK 프록시는 public 인터페이스 메서드 호출을 가로챈다. CGLIB는 프록시를 통한 public·protected 호출과 접근 가능한 package-private 호출도 가로챌 수 있다. public만 대상으로 삼으려면 포인트컷에 이를 명시한다. `private`·`final` 메서드는 클래스 기반 프록시로 가로챌 수 없으며, `@Transactional` 등 개별 기능의 메타데이터 처리 정책도 별도로 확인한다.
- **자동 프록시는 컨테이너가 관리하는 대상에 적용된다.** 직접 `new`로 만든 객체에는 자동 적용되지 않는다. 다만 Spring의 `ProxyFactory`로 수동 생성한 객체를 명시적으로 프록시로 감싸는 것은 가능하다.
- **`this`와 `target` 포인트컷** — `this(타입)`은 호출자가 받은 프록시의 타입을, `target(타입)`은 그 뒤에서 호출되는 대상 객체의 타입을 본다. 예를 들어 `ServiceApi`를 구현한 `ServiceImpl`이 JDK 프록시 뒤에 있으면 `target(ServiceImpl)`은 매칭될 수 있지만 `this(ServiceImpl)`은 매칭되지 않는다. 구현 클래스로 매칭되더라도 실제 호출은 프록시가 노출하는 메서드를 거쳐야 한다.

### 컨테이너가 프록시를 준비하는 시점

Spring AOP의 자동 프록시 생성기는 빈을 초기화할 때 메서드 호출을 가로챌 프록시가 필요한지 결정한다.

1. 빈 후처리기(`BeanPostProcessor`)인 자동 프록시 생성기가 초기화 과정에 개입한다.
2. Advisor의 포인트컷(pointcut)으로 대상 빈의 클래스와 메서드에 적용할 어드바이스를 찾는다.
3. 적용할 어드바이스가 있으면 JDK 동적 프록시 또는 CGLIB로 빈을 감싼다.
4. 호출자가 주입받은 프록시의 메서드를 호출하면 `MethodInterceptor` 체인이 시작된다. 체인이 `proceed()`로 이어지면 대상 메서드가 실행된다.

Framework 7.0.9·7.1.0의 단독 애노테이션 설정에서 `@EnableTransactionManagement`의 프록시 모드는 `InfrastructureAdvisorAutoProxyCreator`를 사용했다. `@EnableAspectJAutoProxy`를 활성화하면 `AnnotationAwareAspectJAutoProxyCreator`를 사용한다. 두 설정을 함께 쓰면 더 넓은 범위를 지원하는 후자 하나가 자동 프록시 생성기로 등록된다.

### 호출을 받는 객체에 따라 달라지는 어드바이스

`OrderService.place()`는 주문을 처리하며 본문에서 `this.reserve()`로 재고를 예약한다. 두 public 메서드는 모두 인터페이스에 선언되어 있고 어드바이스 적용 대상이다.

| 호출 경로 | 대상 앞에서 실행되는 어드바이스 |
|---|---|
| 외부 → 프록시의 `place()` | `place()`용 |
| 대상의 `place()` → 자기 `reserve()` | 없음 |
| 외부 → 프록시의 `reserve()` | `reserve()`용 |

가운데 행에서도 재고 예약 메서드 본문은 실행된다. 수신자가 같은 대상 객체여서 두 번째 프록시 호출이 생기지 않는다.

## 실무 관점
- `@Transactional`, `@Async`, `@Cacheable`, `@Retryable`로 선언한 동작이 빠지면 호출부의 참조부터 따라간다. 컨테이너에서 받은 프록시, `new`로 만든 객체, 대상 메서드 안의 `this`는 같은 메서드를 불러도 통과하는 경로가 다르다.
- **자기 호출에서 빠지는 트랜잭션 경계** — `this`로 내부 메서드를 부르면 `REQUIRES_NEW`가 적용되지 않는다. 외곽 트랜잭션이 열려 있다면 그 안에서 실행된다. 내부 메서드를 다른 빈으로 옮기면 호출이 프록시를 지난다. `AopContext.currentProxy()`를 쓰려면 `exposeProxy=true`와 프록시 호출 문맥이 필요하다.
- 호출이 프록시에 도달한 뒤에는 메서드의 가시성과 포인트컷을 본다. 예를 들어 `private` 메서드에 적은 `@Transactional`은 프록시가 그 메서드를 가로채지 못하므로 외부 트랜잭션 경계를 만들지 못한다.
- Spring Boot에서는 `@EnableAspectJAutoProxy`를 명시하지 않아도 AOP starter 의존성이 있으면 자동 설정된다.

## 심화 Q&A

### Q. Spring AOP와 AspectJ의 위빙(weaving) 방식은 근본적으로 어떻게 다른가?
Spring AOP는 런타임 프록시 기반으로 메서드 실행 조인포인트(join point)를 지원한다. 일반 자동 프록시 대상은 컨테이너가 관리하는 빈이지만, 앞서 설명한 `ProxyFactory`의 수동 프록시도 가능하다. AspectJ는 컴파일 타임/로드 타임 위빙으로 대상 바이트코드를 수정해 필드 접근·생성자·private 메서드와 self-invocation까지 처리할 수 있다. 대신 AJC 컴파일러나 로드타임 위버 등 별도 구성이 필요하다.

### Q. self-invocation 문제를 해결하는 방법들을 비교하면?
(1) 메서드를 별도 빈/클래스로 분리해 외부에서 호출하도록 구조 변경 — 가장 권장되는 방식, 관심사 분리 관점에서도 자연스럽다. (2) `AopContext.currentProxy()`를 사용해 프록시를 통해 자기 자신을 호출 — `exposeProxy=true` 설정이 필요하고 코드가 AOP 구현에 종속되어 결합도가 높아진다. (3) AspectJ 로드타임 위빙으로 전환 — 근본 해결이지만 설정 복잡도가 크게 증가한다. 실무에서는 보통 (1)을 우선 고려한다.

### Q. 프록시 대상 빈이 필드 주입이 아니라 생성자 주입을 받을 때 프록시 생성 시점이 문제가 될 수 있는가?
순환 참조가 없는 일반적인 경우 문제 없다. 다만 생성자 주입 + 순환 의존성 조합에서는 스프링이 프록시를 조기 노출(early reference)하는 캐싱 메커니즘을 생성자 주입에는 적용할 수 없어 `BeanCurrentlyInCreationException`이 발생할 수 있다. 이는 AOP 자체 문제라기보다 순환 참조 설계 문제로 접근해야 한다.

### Q. `@Async`와 `@Transactional`을 같은 메서드에 함께 붙이면 실행 순서가 보장되는가?
두 기능의 실행 순서는 프록시의 중첩과 어드바이저(Advisor)의 순서에 따른다. 작업이 워커 스레드로 넘어가면 호출자의 명령형 트랜잭션은 전파되지 않는다. 워커가 별도 서비스 빈의 프록시를 부르면 새 트랜잭션을 열 수 있다.

실행기가 포화되어 `CallerRunsPolicy`로 호출자 스레드에서 실행되면 다른 결과가 나올 수 있다. 비동기 빈과 트랜잭션 업무 빈을 분리하면 어느 스레드에서 어떤 프록시를 호출하는지 확인하기 쉽다. 실행기 경계는 [[Spring Event와 비동기 처리]]에서 다룬다.

### Q. 프록시 방식이 성능에 미치는 영향을 실측 없이 판단해도 되는가?
안 된다. 비용은 프록시 종류, 어드바이스 수, 동적 포인트컷, JIT 최적화와 호출 부하에 따라 달라진다. 특정 시간 단위나 호출 횟수를 일반화하지 말고 실제 경로를 프로파일링하거나 적절한 벤치마크로 비교한다.

## 관련 개념
- [JDK Dynamic Proxy와 CGLIB](JDK%20Dynamic%20Proxy와%20CGLIB.md)
- [Advice 종류와 실행 순서](Advice%20종류와%20실행%20순서.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)

## 참고 자료

적용 범위: Spring Framework 7.0·7.0.9의 프록시 AOP와 7.1.0의 자기 호출. 선언적 기능별 메서드 가시성 정책은 별도.

- Proxying Mechanisms [Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/proxying.adoc)·[7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/aop/proxying.adoc) — 자기 호출의 수신 객체·프록시 종류·final/private 제약과 수동 ProxyFactory 구성.
- [AopConfigUtils 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-aop/src/main/java/org/springframework/aop/config/AopConfigUtils.java) — 같은 인프라 빈에 프록시 생성기 등록 및 우선순위 적용.
- [Declaring a Pointcut — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/ataspectj/pointcuts.adoc) — 프록시·대상 타입을 검사하는 this·target과 CGLIB 가시성.
- [Declaring Advice — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/ataspectj/advice.adoc) — 정상 반환의 AfterReturning·예외의 AfterThrowing·finally 성격의 After.
- [Task Execution and Scheduling — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/integration/scheduling.adoc) — 실행기 위임과 CallerRunsPolicy의 제출 스레드 실행.
