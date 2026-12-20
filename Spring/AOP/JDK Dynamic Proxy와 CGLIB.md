---
category: "Spring/AOP"
tags: ["spring", "aop", "proxy", "jdk-dynamic-proxy", "cglib"]
aliases: ["JDK 동적 프록시"]
updated: 2026-12-20
---

# JDK Dynamic Proxy와 CGLIB

## 핵심 정의
Spring AOP의 프록시(proxy)는 호출자와 대상 객체 사이에서 인증이나 로깅 같은 [[프록시 기반 AOP 동작 원리#핵심 정의|공통 동작]]을 실행한다. JDK 동적 프록시(JDK Dynamic Proxy)는 JDK의 `java.lang.reflect.Proxy`로 인터페이스를 구현한다. CGLIB(Code Generation Library)는 대상 클래스를 상속하는 클래스를 런타임에 만들며, 스프링 코어에 재패키징되어 있다.

빈을 받는 코드에서 인터페이스를 쓰는지 구현 타입을 쓰는지 먼저 확인한다. [[#같은 `final` 메서드가 다른 값을 돌려준다면|같은 메서드를 호출해도]] 프록시 방식에 따라 공통 동작이 실행되는지, 어느 객체의 필드를 읽는지가 달라질 수 있다.

## 동작 원리 / 구조

| 기준 | JDK 동적 프록시 | CGLIB |
|---|---|---|
| 생성 타입 | 대상 인터페이스를 구현 | 대상 클래스를 상속 |
| 인터페이스 | 하나 이상 필요 | 없어도 가능 |
| 호출 대상 | 인터페이스의 public 메서드 | 재정의 가능한 public·protected·접근 가능한 package-private 메서드 |
| final 클래스 | 인터페이스를 통해 호출 가능 | 상속할 수 없어 생성 실패 |
| final 메서드 | 인터페이스 호출에 적용 가능 | 재정의할 수 없어 제외 |

두 방식 모두 `private`·`static` 메서드는 인스턴스 프록시로 가로채지 못한다. 두 프록시는 호출을 받는 위치가 다르다.

- **JDK 동적 프록시** — `Proxy.newProxyInstance`로 만든 프록시가 인터페이스 메서드와 `Object`의 `equals()`·`hashCode()`·`toString()` 호출을 `InvocationHandler.invoke()`에 넘긴다. Spring의 `JdkDynamicAopProxy`는 어드바이스 체인을 거쳐 대상에 위임할 수 있다. `getClass()`는 프록시 객체 자체의 실행 타입을 돌려준다.
- **CGLIB** — 대상 클래스를 상속하고 메서드를 재정의한다. 이 메서드에서 `MethodInterceptor.intercept()`를 거쳐 어드바이스 체인을 실행한다. Spring에서는 `CglibAopProxy`가 이를 담당한다.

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

### 인터페이스를 구현했는데도 CGLIB가 선택되는 경우

Spring Framework 7.1.1에서 `@EnableAspectJAutoProxy`만 켜고 각 빈의 `place()`를 같은 포인트컷에 맞췄다. 자동 프록시 생성기는 설정 콜백이나 특정 언어의 내부 인터페이스를 제외한 뒤 공개 메서드를 가진 인터페이스가 있는지 확인한다. 메서드가 없는 마커나 빈 초기화 전용 콜백만으로는 JDK 프록시를 선택하지 않는다.

| 대상이 구현한 인터페이스 | 선택된 프록시 |
|---|---|
| 없음 | CGLIB |
| `Serializable`만 | CGLIB |
| `InitializingBean`만 | CGLIB |
| `InitializingBean`과 `place()`를 선언한 `Orders` | JDK |
| `label()`만 선언한 `Described` | JDK |

마지막 행의 `Service`도 `place()`를 구현했다. 하지만 JDK 프록시에서는 `label()`만 호출할 수 있었고, 빈 이름으로 `Service.class`를 요구하자 `BeanNotOfRequiredTypeException`이 발생했다. **프록시 선택에 쓰인 인터페이스에 어드바이스 대상 메서드까지 선언돼 있는지** 확인한다.

Spring Boot의 AOP 자동 구성은 기본적으로 클래스 프록시를 사용한다. 이 표의 선택 과정을 따라가려면 `spring.aop.proxy-target-class=false`로 두고 다른 설정에서 클래스 프록시를 강제하는지도 확인한다.

Framework 7.0부터는 `@Proxyable(ProxyType.INTERFACES)` 또는 `TARGET_CLASS`를 `@Bean` 메서드나 컴포넌트에 붙여 빈별로 우선 적용할 수 있다. 전제는 해당 빈이 자동 프록시 대상이라는 점이다.

`execution(* com.example..*.*(..))`은 공개 메서드 외에도 매칭될 수 있다. 공개 메서드만 원하면 `execution(public * com.example..*.*(..))`로 제한한다. 다른 패키지에서 재정의할 수 없는 package-private 메서드나 개별 애노테이션의 가시성 조건도 확인한다.

## 실무 관점

### 같은 `final` 메서드가 다른 값을 돌려준다면

주문 서비스의 생성자에 `"order-42"`를 넘겼다. 호출자는 두 경우 모두 `Orders` 인터페이스로 `place()`를 호출한다. **같은 서비스와 같은 메서드를 쓰는데 프록시 종류만 바꿔도 반환값이 달라질까?**

아래 코드는 JDK 25·27에서 `org.springframework:spring-aop:7.1.1`과 그 의존성을 클래스 경로에 두고 `ProxyField.java`로 실행할 수 있다. 스프링 컨테이너 없이 `ProxyFactory`로 두 프록시를 만든다. 출력은 클래스 프록시 사용 여부, 어드바이스 실행 횟수, 반환값 순서다.

```java
import org.aopalliance.intercept.MethodInterceptor;
import org.springframework.aop.framework.ProxyFactory;

public class ProxyField {
    interface Orders { String place(); }
    public static class Service implements Orders {
        private final String key;
        public Service(String key) { this.key = key; }
        public final String place() { return key; }
    }

    public static void main(String[] args) {
        var target = new Service("order-42");
        for (boolean useClass : new boolean[]{false, true}) {
            var factory = new ProxyFactory(target);
            factory.setProxyTargetClass(useClass);
            int[] calls = {0};
            factory.addAdvice((MethodInterceptor) invocation -> {
                calls[0]++;
                return invocation.proceed();
            });
            Orders proxy = (Orders) factory.getProxy();
            String result = proxy.place();
            System.out.println(useClass + " " + calls[0] + " " + result);
        }
    }
}
```

| 프록시 | 어드바이스 | 필드를 읽은 곳 | 반환값 |
|---|---:|---|---|
| JDK (`false`) | 1회 | 대상 | `order-42` |
| CGLIB (`true`) | 0회 | 프록시 | `null` |

JDK 프록시는 인터페이스에서 호출을 받으므로 대상의 `final` 메서드까지 위임할 수 있다. 다만 구현 클래스인 `Service` 타입으로는 이 프록시를 받을 수 없다.

CGLIB는 이 메서드를 재정의하지 못해 프록시 객체에서 직접 실행했다. Objenesis로 만든 프록시 자신의 필드는 초기화되지 않아 `null`이 나왔다. 실행 로그에도 `final` 메서드를 가로챌 수 없다는 경고가 남았다.

`place()`에서만 `final`을 빼고 필드 선언은 유지하면 두 프록시 모두 어드바이스를 한 번 실행하고 `order-42`를 반환했다. CGLIB가 `place()`를 재정의할 수 있게 되자 호출을 원래 대상에 위임했기 때문이다.

### 호출이 다시 프록시를 지나는 조건

- 일반 Spring JDK AOP 프록시에서 인터페이스 `default` 메서드는 대상 객체를 `this`로 실행한다. 그 본문이 같은 인터페이스의 다른 메서드를 호출하면 프록시를 지나지 않는다.
- Spring Data 리포지토리의 기본 메서드는 전용 인터셉터가 `this`를 리포지토리 프록시에 바인딩한다. 같은 리포지토리의 다른 인터페이스 메서드를 호출하면 프록시를 다시 거치므로 `@Query`에 연결된 메서드도 호출할 수 있다.
- `@MockitoSpyBean`을 주입받아 반환값을 지정할 때도 캐시 프록시를 지날 수 있다. [[단위 테스트와 통합 테스트 경계#책 제목을 지정했는데 테스트에서 null이 나온다면|7번 책을 두 번 조회한 예]]에서는 프록시와 대상 중 어디에 값을 지정했는지에 따라 spy 호출이 0회와 1회로 갈렸다. Boot의 `@MockBean`·`@SpyBean`은 3.4에서 사용 중단 대상으로 지정되고 4.0에서 제거됐다. Boot 4에서는 `@MockitoBean`·`@MockitoSpyBean`을 쓴다.
- 클래스 기반 프록시를 지정하려면 해당 기능의 애노테이션에서 `proxyTargetClass`를 `true`로 설정한다. AOP는 `@EnableAspectJAutoProxy`, 트랜잭션은 `@EnableTransactionManagement`가 이 옵션을 제공한다.

## 심화 Q&A

### Q. 인터페이스가 있는 빈에도 클래스 프록시가 필요할까?
구현 클래스에만 선언한 public 메서드를 **다른 빈이 프록시를 통해** 호출해야 하거나, 호출자가 구현 클래스 타입으로 주입받아야 할 때 클래스 프록시가 선택지가 된다. 클래스 프록시를 사용해도 대상 객체가 내부에서 `this.method()`로 호출하면 어드바이스를 다시 통과하지 않는다.

### Q. 클래스와 메서드의 `final`은 각각 무엇을 막을까?
클래스의 `final`은 상속을, 메서드의 `final`은 오버라이딩을 막는다. CGLIB는 전자의 경우 프록시 클래스를 만들 수 없다. 후자의 경우 프록시가 생겨도 [[#같은 `final` 메서드가 다른 값을 돌려준다면|그 메서드를 가로채지 못한다]]. Lombok의 `@Value`처럼 생성한 클래스에 `final`을 붙이는 경우도 확인한다.

### Q. 프록시 생성 시 대상 생성자는 몇 번 호출될까?
위 예제에서는 생성자가 `new Service("order-42")`에서 한 번 실행된다. Spring이 Objenesis로 CGLIB 프록시를 만들 때는 대상 생성자를 다시 호출하지 않는다. JVM이 생성자 우회를 허용하지 않으면 생성자가 한 번 더 실행될 수 있으므로 디버그 로그를 확인한다.

### Q. Java 모듈 경계에서 CGLIB 프록시 생성이 실패한다면?
오류에 표시된 대상 패키지와 접근을 시도한 모듈을 확인한다. 클래스 정의나 리플렉션에 필요한 접근이 제한됐을 수 있다.

Spring 문서에서 예로 드는 `--add-opens=java.base/java.lang=ALL-UNNAMED`는 `java.lang` 패키지를 모든 이름 없는 모듈에 개방한다. 실제 대상 패키지나 호출 모듈이 다르면 이 옵션이 맞지 않을 수 있다. 필요한 범위만 열 수 있는지, 인터페이스 프록시를 쓸 수 있는지 검토한다.

### Q. 빈이 구현한 인터페이스를 JDK 프록시도 모두 노출할까?
JDK 프록시는 생성할 때 지정한 인터페이스들을 구현한다. Spring은 기본적으로 대상의 인터페이스들을 노출하지만 수동 프록시 설정이나 Framework 7.0의 `@Proxyable(interfaces = {...})`로 노출 범위를 제한할 수 있다. 어드바이스는 포인트컷에 매칭되는 메서드에만 적용되고, 프록시가 노출하지 않은 구현 클래스 고유의 메서드는 프록시를 통해 호출할 수 없다.

### Q. CGLIB를 쓸 때도 인터페이스를 따로 둘 이유가 있을까?
결제를 실제 승인사와 테스트용 구현으로 바꿔 연결하거나, 주문 모듈이 결제 모듈의 공개 계약에만 의존하게 하려면 인터페이스가 유용하다. CGLIB 자체는 인터페이스 없이도 클래스를 상속해 프록시를 만들 수 있다.

## 관련 개념
- [프록시 기반 AOP 동작 원리](프록시%20기반%20AOP%20동작%20원리.md) — 프록시를 주입받아도 `this.reserve()`에 공통 동작이 적용되지 않는 이유를 따라간다.
- [Advice 종류와 실행 순서](Advice%20종류와%20실행%20순서.md)

## 참고 자료

프록시 생성은 Spring Framework 7.0.9·7.1.0·7.1.1, 리포지토리의 기본 메서드 호출은 Spring Data Commons 4.1.1·4.2.0 기준이다.

### 프록시 선택과 위임

- [Proxying Mechanisms — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/proxying.adoc) — 상속·가시성·Objenesis·모듈 제약과 프록시 선택.
- [Spring Boot 4.2 AOP](https://docs.spring.io/spring-boot/reference/features/aop.html) — 클래스 프록시 기본값과 변경 속성.
- [Proxyable 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/annotation/Proxyable.html) — 빈별 프록시 방식·인터페이스 지정과 어드바이스 적용 전제.
- [ProxyProcessorSupport 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/framework/ProxyProcessorSupport.java) · [AopProxyUtils 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/framework/AopProxyUtils.java) — 자동 프록시 생성기의 인터페이스 검사와 콜백 제외 조건.
- [Declaring a Pointcut — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/core/aop/ataspectj/pointcuts.adoc) — CGLIB의 non-public 메서드 인터셉트 범위.
- [CglibAopProxy 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/framework/CglibAopProxy.java) · [ObjenesisCglibAopProxy](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/framework/ObjenesisCglibAopProxy.java) — `final` 메서드의 위임 제한과 프록시 인스턴스 생성 방식.

### JDK 프록시와 기본 메서드

- [Java SE 25 Proxy API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/reflect/Proxy.html) — 호출 핸들러에 전달되는 인터페이스·Object 메서드 범위.
- [Java 27 JLS 인터페이스 메서드](https://docs.oracle.com/javase/specs/jls/se27/html/jls-9.html#jls-9.4) — private/static 인터페이스 메서드의 선언과 상속 경계.
- [JdkDynamicAopProxy 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-aop/src/main/java/org/springframework/aop/framework/JdkDynamicAopProxy.java) — 일반 JDK AOP 프록시의 대상 조회와 인터셉터 체인.
- [DefaultMethodInvokingMethodInterceptor — Spring Data Commons 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-commons/4.2.0/src/main/java/org/springframework/data/projection/DefaultMethodInvokingMethodInterceptor.java) — 리포지토리 프록시를 `default` 메서드의 실행 대상으로 바인딩.
- [Boot 4 마이그레이션](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — Boot 4의 MockBean/SpyBean 제거와 MockitoBean/MockitoSpyBean 전환.
