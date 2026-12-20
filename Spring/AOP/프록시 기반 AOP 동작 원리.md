---
category: "Spring/AOP"
tags: ["spring", "aop", "proxy", "spring-framework", "di"]
aliases: ["Spring AOP", "스프링 AOP", "Aspect-Oriented Programming", "관점 지향 프로그래밍"]
updated: 2026-12-20
---

# 프록시 기반 AOP 동작 원리

## 핵심 정의
관점 지향 프로그래밍(Aspect-Oriented Programming, AOP)은 로깅·트랜잭션처럼 여러 메서드에 공통으로 필요한 동작을 업무 코드에서 분리한다. Spring AOP에서는 대상 객체 앞에서 호출을 받는 **프록시**(proxy)가 공통 동작을 실행한다.

예를 들어 주문 서비스의 공개 메서드가 얼마나 걸리는지 기록해 보자. **무엇을 할지** 정한 시간 측정 코드가 어드바이스(advice)이고, **어디에 적용할지** 정한 ‘주문 서비스의 공개 메서드’라는 조건이 포인트컷(pointcut)이다. 자동 프록시 생성기는 이 둘을 묶은 어드바이저(advisor)를 보고 프록시를 만들 빈을 고른다.

[[JDK Dynamic Proxy와 CGLIB#핵심 정의|JDK 동적 프록시와 CGLIB]]는 각각 인터페이스를 구현하거나 대상 클래스를 상속해 호출을 받는 프록시 클래스를 만든다. AspectJ는 위빙(weaving)으로 대상 클래스 자체를 변경한다. 두 방식의 차이는 [[#호출을 받는 객체에 따라 달라지는 어드바이스|주문 서비스 안에서 자기 메서드를 다시 호출할 때]] 드러난다.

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

그림에서 `place()`와 `reserve()`는 모두 어드바이스 대상이다. `place()`를 한 번 호출하면 두 메서드의 본문은 모두 실행되지만, **프록시가 받는 호출은 한 번**이다. 이처럼 대상이 자신의 메서드를 직접 부르는 것을 자기 호출(self-invocation)이라고 한다.

### 컨테이너가 프록시를 준비하는 시점

Spring AOP의 자동 프록시 생성기는 빈을 초기화할 때 메서드 호출을 가로챌 프록시가 필요한지 결정한다.

1. 빈 후처리기(`BeanPostProcessor`)인 자동 프록시 생성기가 초기화 과정에 개입한다.
2. Advisor의 포인트컷(pointcut)으로 대상 빈의 클래스와 메서드에 적용할 어드바이스를 찾는다.
3. 적용할 어드바이스가 있으면 JDK 동적 프록시 또는 CGLIB로 빈을 감싼다.
4. 호출자가 주입받은 프록시의 메서드를 호출하면 `MethodInterceptor` 체인이 시작된다. 체인이 `proceed()`로 이어지면 대상 메서드가 실행된다.

Framework 7.0.9·7.1.0의 단독 애노테이션 설정에서 `@EnableTransactionManagement`의 프록시 모드는 `InfrastructureAdvisorAutoProxyCreator`를 사용했다. `@EnableAspectJAutoProxy`를 활성화하면 `AnnotationAwareAspectJAutoProxyCreator`를 사용한다. 두 설정을 함께 쓰면 더 넓은 범위를 지원하는 후자 하나가 자동 프록시 생성기로 등록된다.

### 호출을 받는 객체에 따라 달라지는 어드바이스

인터페이스 `OrderService`에는 `place()`와 `reserve()`가 모두 선언돼 있다. `example` 패키지의 구현 클래스 `OrderServiceImpl`을 프록시로 감싸고, Spring Framework 7.1.1에서 외부가 `place()`를 호출할 때 두 포인트컷을 비교했다.

- `this(example.OrderServiceImpl)`은 호출자가 받은 **프록시**의 타입을 검사한다.
- `target(example.OrderServiceImpl)`은 프록시가 호출할 **대상**의 타입을 검사한다.

| 포인트컷 | JDK | CGLIB |
|---|---|---|
| `this` | 불일치 | 일치 |
| `target` | 일치 | 일치 |

JDK 프록시는 `OrderService` 인터페이스를 구현하고 CGLIB 프록시는 `OrderServiceImpl`을 상속한다. 두 프록시의 실제 대상은 같다.

반면 그림의 `this.reserve()`에서 `this`는 **메서드 본문을 실행하는 대상 객체**다. 어느 프록시에서도 이 내부 호출은 새 체인을 거치지 않았다. 외부에서 주입받은 `OrderService`의 `reserve()`를 직접 부르면 표와 같이 포인트컷을 다시 검사한다.

## 실무 관점
- `@Transactional`, `@Async`, `@Cacheable`, `@Retryable`로 선언한 동작이 빠지면 호출부의 참조부터 따라간다. 컨테이너에서 받은 프록시, `new`로 만든 객체, 대상 메서드 안의 `this`는 같은 메서드를 불러도 통과하는 경로가 다르다.
- 예를 들어 `place()`에 트랜잭션이 열려 있을 때 `this.reserve()`를 호출하면 `reserve()`에 붙인 `REQUIRES_NEW`가 적용되지 않는다. 재고 예약도 기존 트랜잭션 안에서 실행된다.
- 호출이 프록시에 도달한 뒤에는 메서드의 가시성과 포인트컷을 본다. 예를 들어 `private` 메서드에 적은 `@Transactional`은 프록시가 그 메서드를 가로채지 못하므로 외부 트랜잭션 경계를 만들지 못한다.
- Spring Boot의 AOP 자동 구성이 켜져 있고 AspectJ가 클래스 경로에 있으면 `@EnableAspectJAutoProxy`를 따로 붙이지 않아도 된다. 클래스 프록시와 인터페이스 프록시의 가시성 차이는 [[JDK Dynamic Proxy와 CGLIB#동작 원리 / 구조|메서드별 적용 범위]]에서 비교한다.

## 심화 Q&A

### Q. AspectJ 위빙은 프록시 없이 어떻게 자기 호출에 개입할까?
AspectJ는 컴파일이나 클래스 로딩 단계에 대상 바이트코드를 바꾼다. 위빙한 메서드는 `this.reserve()`처럼 프록시를 거치지 않은 호출에서도 어드바이스를 실행할 수 있다. 필드 접근, 생성자, `private` 메서드까지 처리할 수 있으며 AJC 컴파일러나 로드타임 위버 등이 필요하다.

Spring AOP에서는 컨테이너가 빈을 자동으로 감싸거나 `ProxyFactory`로 직접 프록시를 만들 수 있다. 두 경우 모두 호출이 프록시에 도달해야 한다.

### Q. 재고 예약을 별도 트랜잭션으로 실행하려면 어디서 호출할까?
주문 서비스에서 주입받은 재고 서비스의 프록시를 통해 `reserve()`를 호출한다. 재고 서비스의 이 메서드에는 `@Transactional(propagation = Propagation.REQUIRES_NEW)`를 선언한다.

**재고 예약이 끝난 뒤 주문을 롤백하면** 어떤 결과가 남을까? 같은 트랜잭션 매니저를 쓰고 재고 예약은 정상적으로 반환했다고 하자.

- `REQUIRES_NEW`라면 재고 예약은 이미 별도로 커밋돼 남는다.
- 기본값 `REQUIRED`라면 다른 빈을 호출해도 열린 주문 트랜잭션에 참여하므로 재고 예약도 취소된다.

[[Transactional 동작 원리#Q. `this.inner()`도 새 트랜잭션을 열까?|호출 경로와 전파 설정을 하나씩 바꾼 예제]]에서 자기 호출까지 비교할 수 있다.

같은 빈에서 `AopContext.currentProxy()`로 호출하려면 `exposeProxy=true`와 현재 프록시 호출 문맥이 필요하다. 이 방식은 업무 코드가 Spring AOP에 의존한다.

### Q. 생성자에서 주입받을 프록시를 아직 만들 수 없다면?
A와 B가 서로를 생성자 인자로 요구하면 먼저 노출할 인스턴스가 없어 `BeanCurrentlyInCreationException`이 발생할 수 있다.

일반적인 생성자 주입에서는 의존 빈을 준비한 뒤 대상 빈을 생성한다. 한쪽만 생성자 주입을 쓰는 경우에는 어떤 인스턴스가 먼저 생성되는지를 본다. 양쪽을 setter로 주입하면 [[순환 참조 문제#조기 프록시로 호출한 대상의 상태|조기 프록시를 거쳐]] 초기화 중인 대상까지 호출이 닿을 수 있다.

### Q. `@Async`와 `@Transactional`을 함께 쓰면 어느 스레드에서 실행될까?
비동기 프록시가 별도 워커에 작업을 넘긴 뒤 그곳에서 트랜잭션을 시작하면 메서드 본문과 DB 작업은 워커에서 실행된다. 호출자의 명령형 트랜잭션은 그 스레드로 전파되지 않는다. 워커가 별도 서비스 빈의 프록시를 부르면 새 트랜잭션을 열 수 있다.

같은 메서드에 두 기능을 적용했다면 프록시의 중첩과 어드바이저(Advisor) 순서, 실행기 정책을 확인한다. 실행기가 포화돼 `CallerRunsPolicy`가 호출자 스레드에서 실행한 경우에는 [[Transactional 동작 원리#실행기가 꽉 찰 때만 주문과 영수증이 함께 롤백된다면|호출자와 영수증 저장이 같은 트랜잭션에 참여]]했다. 비동기 빈과 트랜잭션 업무 빈을 분리하면 실행 순서를 추적하기 쉽다. [[Spring Event와 비동기 처리#거부해도 예외가 없으면 어떻게 될까?|호출자 실행과 조용한 폐기의 차이]]도 확인한다.

### Q. 프록시 호출 비용을 어떻게 비교할까?
같은 대상과 입력으로 직접 호출, 어드바이스가 없는 프록시, 실제 어드바이스를 붙인 프록시를 비교한다. 먼저 세 경우 모두 같은 결과가 나오는지 확인한다. [[JDK Dynamic Proxy와 CGLIB#같은 `final` 메서드가 다른 값을 돌려준다면|호출이 위임되지 않은 경우]]를 섞으면 측정한 작업 자체가 다르다.

호출 부하와 JVM의 예열 조건을 맞춘 뒤 포인트컷 검사, 로그 기록, 트랜잭션 등 어느 단계에서 시간이 늘었는지 프로파일로 확인한다.

## 관련 개념
- [JDK Dynamic Proxy와 CGLIB](JDK%20Dynamic%20Proxy와%20CGLIB.md)
- [Advice 종류와 실행 순서](Advice%20종류와%20실행%20순서.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md) — `this.inner()`와 다른 빈의 `inner()`에서 예외 뒤에 남은 행을 비교한다.

## 참고 자료

Spring Framework 7.0·7.1의 프록시 AOP를 다룬다. 가로챌 수 있는 메서드의 범위는 프록시 종류와 선언적 기능별로 구분한다.

- Proxying Mechanisms [Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/proxying.adoc)·[7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/aop/proxying.adoc) — 자기 호출의 수신 객체·프록시 종류·final/private 제약과 수동 ProxyFactory 구성.
- [Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html) — `REQUIRED`의 기존 트랜잭션 참여와 `REQUIRES_NEW`의 독립적인 커밋.
- [Spring Boot 4.2 AOP](https://docs.spring.io/spring-boot/reference/features/aop.html) — AspectJ 자동 프록시 활성화 조건.
- [AopConfigUtils 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-aop/src/main/java/org/springframework/aop/config/AopConfigUtils.java) — 같은 인프라 빈에 프록시 생성기 등록 및 우선순위 적용.
- [Declaring a Pointcut — Framework 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/framework-docs/modules/ROOT/pages/core/aop/ataspectj/pointcuts.adoc) — `this`와 `target`이 검사하는 객체, 자기 호출과 CGLIB 가시성.
- [Declaring Advice — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/ataspectj/advice.adoc) — 정상 반환의 AfterReturning·예외의 AfterThrowing·finally 성격의 After.
- [Task Execution and Scheduling — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/integration/scheduling.adoc) — 실행기 위임과 CallerRunsPolicy의 제출 스레드 실행.
