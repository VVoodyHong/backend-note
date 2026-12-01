---
category: "Spring/AOP"
tags: ["spring", "aop", "proxy", "jdk-dynamic-proxy", "cglib"]
updated: 2026-12-01
---

# JDK Dynamic Proxy와 CGLIB

## 핵심 정의
Spring AOP 프록시(proxy)는 클라이언트의 호출을 받아 어드바이스를 실행하고 대상 객체에 위임한다. JDK 동적 프록시(JDK Dynamic Proxy)는 JDK의 `java.lang.reflect.Proxy`로 인터페이스를 구현한다. CGLIB(Code Generation Library)는 대상 클래스를 상속하는 클래스를 런타임에 만들며, 스프링 코어에 재패키징되어 있다.

빈을 받는 코드에서 인터페이스를 쓰는지 구현 타입을 쓰는지 먼저 확인한다. 프록시가 노출하는 타입은 실제 호출이 어드바이스를 통과할 수 있는 범위를 정한다.

## 동작 원리 / 구조

| 기준 | JDK 동적 프록시 | CGLIB |
|---|---|---|
| 생성 타입 | 대상 인터페이스를 구현 | 대상 클래스를 상속 |
| 인터페이스 | 하나 이상 필요 | 없어도 가능 |
| 호출 대상 | 인터페이스의 public 메서드 | 재정의 가능한 public·protected·접근 가능한 package-private 메서드 |
| final 클래스 | 인터페이스를 통해 호출 가능 | 상속할 수 없어 생성 실패 |
| final 메서드 | 인터페이스 호출에 적용 가능 | 재정의할 수 없어 제외 |

두 방식 모두 private·static 메서드는 인스턴스 프록시로 가로채지 못한다. JDK는 `Proxy.newProxyInstance`로 프록시를 생성하고, Spring의 CGLIB는 일반적으로 Objenesis를 사용해 프록시 인스턴스 생성 시 대상 생성자를 다시 호출하지 않는다. public 메서드만 적용하려면 포인트컷으로 범위를 지정한다. 성능은 실제 JDK와 호출·어드바이스 구성으로 측정한다.

동작 흐름:
- **JDK Dynamic Proxy**: `InvocationHandler`를 구현한 객체가 프록시로 들어오는 모든 메서드 호출을 가로채 `invoke()`로 위임한다. Spring은 `JdkDynamicAopProxy`가 이 역할을 하며, 내부적으로 어드바이스 체인을 실행한 뒤 target의 실제 메서드를 리플렉션으로 호출한다.
- **CGLIB**: 대상 클래스를 상속한 서브클래스를 바이트코드 조작으로 생성하고, 오버라이드된 메서드 안에서 `MethodInterceptor.intercept()`를 통해 어드바이스 체인을 실행한다. Spring에서는 `CglibAopProxy`가 이를 담당한다.

아래 그림은 클래스 프록시 강제나 빈별 지정이 없는 Framework 기본 선택을 요약한다.

```mermaid
flowchart TD
    accTitle: 별도 프록시 정책이 없을 때의 선택
    accDescr: 대상에 프록시할 인터페이스가 있으면 JDK 프록시를 만들고, 없으면 CGLIB로 하위 클래스를 만든다. 호출자가 사용할 수 있는 타입도 이 선택에 따라 달라진다.
    A["대상 빈<br/>별도 프록시 정책 없음"] --> B{"프록시할<br/>인터페이스가 있나?"}
    B -->|있음| C["JDK 프록시"]
    B -->|없음| D["CGLIB 프록시"]
    C --> E["인터페이스로 호출"]
    D --> F["대상 타입으로 호출"]
```

**기본 선택과 빈별 예외** — Spring Framework 7.0.9에서는 별도 지정이 없으면 인터페이스를 구현한 대상에 JDK 프록시를, 나머지에는 CGLIB를 사용한다. `proxyTargetClass=true`와 Spring Boot AOP 자동 구성의 기본값은 클래스 프록시를 선택한다.

Framework 7.0부터는 `@Proxyable(ProxyType.INTERFACES)` 또는 `TARGET_CLASS`를 `@Bean` 메서드나 컴포넌트에 붙여 빈별로 우선 적용할 수 있다. 전제는 해당 빈이 자동 프록시 대상이라는 점이다.

**메서드 가시성(visibility) 관련 주의**: JDK 프록시는 public 인터페이스 메서드를 노출한다. CGLIB는 public·protected와 접근 가능한 package-private 메서드도 가로챌 수 있다. `execution(* com.example..*.*(..))`이 public만 매칭한다고 가정하면 안 된다. public만 원하면 `execution(public * com.example..*.*(..))`로 제한한다. 실제 호출이 프록시를 거쳐야 한다는 조건과 개별 어노테이션 기능의 가시성 정책은 별도로 적용된다.

## 실무 관점
- `UserService`로 빈을 받는 호출자와 `UserServiceImpl`로 받는 호출자는 프록시 타입이 바뀔 때 영향을 다르게 받는다. 주입할 타입부터 정하고, 구현체 메서드에 `final`이 있으면 아래의 실제 호출 경로를 확인한다.
- **CGLIB 사용 시 주의점**:
  - 클래스나 메서드에 `final`이 붙어 있으면 프록시 생성 자체가 실패하거나(클래스 final) 해당 메서드에 어드바이스가 적용되지 않는다(메서드 final). Lombok의 `@Value`(불변 클래스)나 유틸성 final 클래스에 AOP를 걸려다 실패하는 사례가 흔하다.
  - Spring 7.0.9·7.1.0의 일반 CGLIB AOP 프록시에서 `final` 인스턴스 메서드는 프록시 객체에서 직접 실행된다. Objenesis로 만든 프록시의 초기화되지 않은 필드를 읽으면 `null`·기본값을 받거나 NPE가 날 수 있다. 프록시를 통해 호출할 메서드의 `final`을 제거하거나 적합한 인터페이스 프록시를 사용한다.
  - 대상 객체의 생성자는 의존성을 주입받아 실행된다. Objenesis는 **그 대상을 감쌀 프록시 인스턴스**를 만들 때 생성자의 중복 실행을 피한다. 따라서 대상의 초기화와 프록시 자신의 필드를 구별해야 한다.
  - 패키지 프라이빗(package-private) 메서드는 다른 패키지에서는 오버라이드가 불가능해 어드바이스가 적용되지 않는다.
- **JDK Dynamic Proxy 사용 시 주의점**
  - `UserService` 인터페이스를 구현한 `UserServiceImpl`의 JDK 프록시는 `UserService` 타입으로 사용한다. 구현 클래스 타입으로 캐스팅하거나 주입받으면 타입 불일치가 발생할 수 있다. 호출을 가로채는 지점은 프록시의 인터페이스 메서드이므로 구현 메서드에 `final`이 붙어도 이 경로에는 어드바이스를 적용할 수 있다.
  - 일반적인 대상 객체를 감싼 Spring JDK AOP 프록시에서 인터페이스 `default` 메서드는 대상 객체를 `this`로 실행한다. 그 본문이 같은 인터페이스의 다른 메서드를 호출하면 프록시를 지나지 않는다. Spring Data 리포지토리의 기본 메서드는 전용 인터셉터가 `this`를 리포지토리 프록시에 바인딩해 실행한다. 그 안에서 같은 리포지토리의 다른 인터페이스 메서드를 호출하면 프록시를 다시 거치므로 `@Query`에 연결된 메서드도 호출할 수 있다.
- 테스트에서 `@MockitoBean`/`@MockitoSpyBean`과 AOP를 함께 사용하면 테스트가 프록시와 대상 중 어느 객체를 검증하는지 확인한다. 예전 Boot의 `@MockBean`/`@SpyBean`은 3.4에서 deprecated됐고 4.0에서 제거됐으므로 Boot 4 예제에 사용하지 않는다.
- 클래스 기반 프록시를 지정하려면 해당 기능의 애노테이션에서 `proxyTargetClass`를 `true`로 설정한다. AOP는 `@EnableAspectJAutoProxy`, 트랜잭션은 `@EnableTransactionManagement`가 이 옵션을 제공한다.

## 심화 Q&A

### Q. 같은 빈에 인터페이스가 있는데도 CGLIB를 강제로 쓰고 싶은 이유는 무엇인가?
구현 클래스에만 선언한 public 메서드를 **다른 빈이 프록시를 통해** 호출해야 하거나, 호출자가 구현 클래스 타입으로 주입받아야 할 때 클래스 프록시가 선택지가 된다. 클래스 프록시를 사용해도 대상 객체가 내부에서 `this.method()`로 호출하면 어드바이스를 다시 통과하지 않는다.

### Q. CGLIB가 `final` 클래스를 프록시하지 못하는 근본 이유는?
CGLIB는 대상 클래스를 상속하는 서브클래스를 생성하는 방식이기 때문이다. Java 언어 스펙상 `final` 클래스는 상속이 금지되어 있으므로 서브클래스 생성 자체가 불가능하다. 같은 이유로 `final` 메서드는 오버라이드할 수 없어 그 메서드만 어드바이스 적용에서 제외된다. 이는 CGLIB의 구현 한계가 아니라 JVM/언어 차원의 제약이다.

### Q. Objenesis는 왜 필요하고, 어떤 트레이드오프가 있는가?
Objenesis는 프록시 인스턴스를 만들 때 대상 생성자를 다시 호출하지 않게 한다. 실제 target 객체의 생성자와 의존성 주입은 정상적으로 수행되므로 target의 필수 초기화가 생략되는 것은 아니다. JVM이 생성자 우회를 허용하지 않으면 이중 호출과 관련 로그가 생길 수 있으며, 모듈 접근 제약도 따로 확인해야 한다.

### Q. 모듈 시스템(JPMS) 환경에서 CGLIB 프록시 생성이 실패할 수 있는 경우는?
CGLIB의 클래스 정의·리플렉션 접근은 모듈의 공개/개방 여부에 영향을 받는다. 공식 문서는 module path에서 `java.lang`의 클래스를 프록시하는 경우 같은 제약과 `--add-opens=java.base/java.lang=ALL-UNNAMED`가 필요한 경우를 설명한다. 이를 모든 구성에서 불가능하다거나 `--add-opens`가 언제나 해결한다고 일반화하면 안 된다. 오류에 나온 대상 모듈·패키지·호출 모듈을 확인하고 최소 범위의 개방, 인터페이스 프록시, 대상 설계 변경 중 적합한 방법을 선택한다.

### Q. 인터페이스가 여러 개인 빈을 JDK Dynamic Proxy로 감싸면 어떤 일이 일어나는가?
`Proxy.newProxyInstance`는 지정한 여러 인터페이스를 함께 구현할 수 있다. Spring은 기본적으로 대상의 인터페이스들을 노출하지만 수동 프록시 설정이나 Framework 7.0의 `@Proxyable(interfaces = {...})`로 노출 범위를 제한할 수 있다. 어드바이스는 포인트컷에 매칭되는 메서드에만 적용되고, 프록시가 노출하지 않은 구현 클래스 고유의 메서드는 프록시를 통해 호출할 수 없다.

### Q. Spring Boot 기본값이 CGLIB인데 굳이 인터페이스를 만들어야 하는 이유가 있는가?
AOP 프록시 방식 선택과는 별개로, 인터페이스는 테스트 시 mock 대체 용이성, 모듈 간 의존 역전(DIP), 다중 구현체 교체 가능성 등 설계적 이유로 여전히 유효하다. 다만 "AOP가 적용되려면 인터페이스가 필요하다"는 것은 CGLIB 도입 이후 더 이상 사실이 아니므로, 인터페이스 도입 여부는 순수하게 설계 관점에서 판단해야 한다.

## 관련 개념
- [프록시 기반 AOP 동작 원리](프록시%20기반%20AOP%20동작%20원리.md)
- [Advice 종류와 실행 순서](Advice%20종류와%20실행%20순서.md)

## 참고 자료

적용 범위: Spring Framework 7.0.9·7.1.0 프록시 AOP 및 Spring Data Commons 4.1.1·4.2.0 기본 메서드 호출.

- [Proxying Mechanisms — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/proxying.adoc) — 상속·가시성·Objenesis·모듈 제약과 프록시 선택.
- [Declaring a Pointcut — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/ataspectj/pointcuts.adoc) — CGLIB의 non-public 메서드 인터셉트 범위.
- [CglibAopProxy 7.0.9 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-aop/src/main/java/org/springframework/aop/framework/CglibAopProxy.java) — final 메서드의 target 미위임과 프록시 필드 접근 경계.
- [JdkDynamicAopProxy 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-aop/src/main/java/org/springframework/aop/framework/JdkDynamicAopProxy.java) — 일반 JDK AOP 프록시의 대상 조회와 인터셉터 체인.
- [DefaultMethodInvokingMethodInterceptor — Spring Data Commons 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-commons/4.2.0/src/main/java/org/springframework/data/projection/DefaultMethodInvokingMethodInterceptor.java) — 리포지토리 프록시를 `default` 메서드의 실행 대상으로 바인딩.
- [Proxyable 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/annotation/Proxyable.html) — 빈별 프록시 방식·인터페이스 지정과 어드바이스 적용 전제.
- [Boot 4 마이그레이션](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — Boot 4의 MockBean/SpyBean 제거와 MockitoBean/MockitoSpyBean 전환.
- [Java 27 JLS 인터페이스 메서드](https://docs.oracle.com/javase/specs/jls/se27/html/jls-9.html#jls-9.4) — private/static 인터페이스 메서드의 선언과 상속 경계.
