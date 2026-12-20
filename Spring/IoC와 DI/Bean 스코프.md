---
category: "Spring/IoC와 DI"
tags: ["spring", "bean", "scope", "ioc"]
aliases: ["빈 스코프", "Bean Scope"]
updated: 2026-12-20
---

# Bean 스코프

## 핵심 정의
빈 스코프(bean scope)는 Spring이 같은 빈을 다시 요청받았을 때 **기존 객체를 돌려줄지, 새 객체를 만들지** 정한다. 예를 들어 보고서 생성기를 두 번 조회하면 기본 싱글톤(singleton)은 같은 객체를, 프로토타입(prototype)은 서로 다른 객체를 돌려준다. 웹에서는 요청(request)이나 세션(session) 단위로 객체를 공유할 수도 있다.

스코프가 다른 빈을 함께 주입할 때는 인스턴스가 필요한 시점과 컨테이너에 조회하는 시점을 비교한다. 싱글톤 생성 중 프로토타입을 직접 주입하면 조회는 한 번뿐이다. [[#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|보고서를 두 번 만들어도 같은 객체를 쓰는 이유]]다.

## 동작 원리 / 구조

Spring이 기본 제공하는 스코프는 다음과 같다.

| 스코프 | 범위 | 사용 가능 컨텍스트 |
|---|---|---|
| singleton | 컨테이너의 Bean 정의당 인스턴스 1개 (기본값) | 모든 컨테이너 |
| prototype | 조회(`getBean`)할 때마다 새 인스턴스 | 모든 컨테이너 |
| request | HTTP 요청 1개당 인스턴스 1개 | 웹 애플리케이션 컨텍스트 |
| session | HTTP 세션 1개당 인스턴스 1개 | 웹 애플리케이션 컨텍스트 |
| application | ServletContext당 인스턴스 1개 | 웹 애플리케이션 컨텍스트 |
| websocket | WebSocket 세션당 인스턴스 1개 | 웹소켓 컨텍스트 |

### 같은 보고서 작업에서 몇 개의 객체를 쓰는가?

보고서 생성기는 `prepare()`에서 출력 형식을 기억하고 `generate()`에서 그 값을 돌려준다. 먼저 `ReportGenerator`를 프록시 없는 프로토타입으로 등록한다.

```java
@Component
@Scope("prototype")
public class ReportGenerator {
    private String format = "기본";

    public void prepare(String format) {
        this.format = format;
    }

    public String generate() {
        return format;
    }
}
```

`ReportService`가 `ReportGenerator`를 직접 주입받거나, `ObjectProvider`를 주입받아 `run()`에서 생성기를 조회한다. 두 구성에서 각각 보고서 작업을 두 번 호출했다. R1과 R2는 한 구성 안의 서로 다른 생성기다.

| 시점 | 직접 주입 | 프로바이더 주입 |
|---|---|---|
| 서비스 생성 | R1 생성·주입 | 프로바이더만 주입 |
| 첫 실행 | R1 사용 | R1 생성·사용 |
| 두 번째 실행 | 같은 R1 사용 | 새 R2 생성·사용 |

프로바이더를 쓰는 열에서는 매 실행의 `getObject()`가 새 인스턴스를 요청한다.

이제 보고서 작업 한 번만 본다. `prepare("PDF")`로 형식을 지정한 뒤 `generate()`의 반환값을 읽는다. 이번 비교는 프로바이더로 생성기 하나를 얻어 두는 방식과 프로토타입 스코프 프록시를 쓰는 방식이다. 두 메서드가 같은 대상에서 실행되어야 `"PDF"`가 반환된다.

| 호출 순서 | 대상을 한 번 조회 | 프로토타입 스코프 프록시 |
|---|---|---|
| `prepare("PDF")` | R1에 PDF 저장 | R1에 PDF 저장 |
| `generate()` | 같은 R1에서 `"PDF"` 반환 | 새 R2에서 초기값 `"기본"` 반환 |

Framework 7.1.0에서 생성기의 `@Scope`에 `proxyMode = ScopedProxyMode.TARGET_CLASS`를 추가하고 그 프록시를 주입하면 메서드마다 다른 대상을 찾았다. 아래 서비스는 처음의 `@Scope("prototype")`을 그대로 두고 **작업 한 번에 한 객체만** 얻는다.

```java
@Component
public class ReportService {
    private final ObjectProvider<ReportGenerator> generators;

    public ReportService(ObjectProvider<ReportGenerator> generators) {
        this.generators = generators;
    }

    public String run() {
        ReportGenerator report = generators.getObject();
        report.prepare("PDF");
        return report.generate();
    }
}
```

여기서 `run()` 본문만 아래처럼 바꾸면 어떤 값이 나올까? 프록시 없는 프로토타입과 같은 프로바이더를 그대로 쓴다.

```java
generators.getObject().prepare("PDF");
return generators.getObject().generate();
```

<details>
<summary>두 줄에서 각각 어떤 객체를 얻었을까?</summary>
<p>첫 줄은 R1을 얻어 형식을 <code>"PDF"</code>로 바꾼다. 둘째 줄은 새 R2를 얻으므로 <code>generate()</code>는 초기값 <code>"기본"</code>을 반환한다. Framework 7.1.1에서 같은 프로바이더를 썼지만 프로토타입을 두 번 조회했다.</p>
</details>

### 비동기에서 같은 요청 스코프 빈을 읽는 위치

Servlet의 request/session 스코프 Bean을 싱글톤에 주입할 때는 스코프 프록시 또는 `ObjectProvider`로 실제 조회를 지연한다. `@RequestScope`·`@SessionScope`는 기본적으로 클래스 기반 프록시를 사용하며, 인터페이스 기반 프록시도 선택할 수 있다. 프록시는 메서드 호출 시 현재 스코프의 실제 객체를 찾는다.

Framework 7.1.0의 전체 MVC 컨텍스트를 사용한 MockMvc 테스트다. 보고서 요청마다 `@RequestScope` 빈의 일련번호를 읽었다. 하나는 MVC가 `Callable`을 실행했고, 다른 하나는 애플리케이션의 별도 실행기가 `DeferredResult`를 완료했다.

첫 디스패치(`REQUEST`)와 결과를 처리하는 재디스패치(`ASYNC`)에서는 각 요청의 일련번호가 같았다. 두 디스패치 사이에서만 차이가 났다.

| 처리 방식 | 두 디스패치 | 작업 스레드 |
|---|---|---|
| `Callable` | 1번 | 1번 |
| `DeferredResult` | 2번 | 스코프 비활성 |

MVC는 `Callable` 실행 스레드에 요청 속성을 연결한다. 별도 설정이 없는 애플리케이션 실행기의 스코프 프록시 호출은 `ScopeNotActiveException`으로 실패했다. 그 작업에서는 컨트롤러에서 미리 읽은 일련번호를 값으로 전달해 사용할 수 있었다.

### 같은 요청 객체를 찾았다면 자원도 열려 있을까?

요청 객체를 다시 찾아도 이미 소멸 콜백이 실행됐을 수 있다. 위 예제에서 작업 스레드가 읽을 수 있었던 `Callable` 경로를 살펴보자.

Framework 7.1.1과 Tomcat 11.0.30에서 요청마다 `@RequestScope` 빈을 처음 읽는 위치만 바꿨다. `@PreDestroy`가 실행되면 빈의 상태가 ‘열림’에서 ‘닫힘’으로 바뀐다. 순서를 고정하려고 첫 디스패치에서 서블릿이 반환된 뒤에만 작업 스레드가 빈을 읽도록 했다.

| 처음 읽는 위치 | 작업 스레드 | 재디스패치에서 읽은 값 |
|---|---|---|
| 컨트롤러 | 1번 닫힘 | 1번 닫힘 |
| 작업 스레드 | 2번 열림 | 2번 열림 |
| 재디스패치 | 조회 생략 | 3번 열림 |

세 요청에서 **소멸 콜백**은 언제 실행됐을까?

- **1번**은 첫 디스패치가 끝날 때 닫혔다. 이후 두 번의 조회에서도 같은 객체를 찾았다.
- **2번**은 재디스패치가 끝날 때까지 콜백이 실행되지 않았다.
- **3번**은 재디스패치에서 읽은 뒤 그 디스패치가 끝날 때 닫혔다.

빈은 서블릿 요청에 저장되지만 소멸 콜백은 **빈을 만들 때 연결된 요청 속성 객체**(`ServletRequestAttributes`)에 등록된다. 이 구성에서 `FrameworkServlet`은 각 디스패치를 끝낼 때 해당 속성 객체의 `requestCompleted()`를 호출한다. 작업 스레드에는 별도의 속성 객체를 연결했다가 해제하므로 2번의 콜백은 두 디스패치의 종료 처리에 포함되지 않았다.

#### 같은 빈을 조금 더 일찍 읽으면 달라질까?

첫 행처럼 컨트롤러에서 빈을 만들되, 이번에는 [[DispatcherServlet 요청 처리 흐름#주문 조회가 비동기로 완료될 때|비동기 시작 콜백과 작업의 순서]]를 바꿨다. 작업 스레드는 각 요청에서 컨트롤러가 만든 객체를 그대로 찾았다.

```text
시작 콜백이 반환되기 전에 읽음
  작업에서 열림 → 소멸 콜백
  재디스패치에서 닫힘

첫 디스패치가 끝난 뒤에 읽음
  소멸 콜백 → 작업에서 닫힘
  재디스패치에서 닫힘
```

작업이 빨리 시작하면 이미 닫힌 자원을 읽는 문제가 드러나지 않을 수 있다. 비동기 작업에는 필요한 요청 값을 먼저 읽어 넘긴다. 파일처럼 작업이 끝날 때까지 열어 둬야 하는 자원은 작업 안에서 열고 닫으면 정리 시점을 제어할 수 있다.

## 실무 관점

- **요청별 상태** — 여러 요청이 같은 싱글톤을 쓴다. 보고서 형식을 서비스 필드에 두면 한 요청이 PDF를 지정한 직후 다른 요청이 그 값을 바꿀 수 있다. 요청마다 다른 값은 인자·지역 변수나 요청 스코프에 둔다.
- **공유 상태** — 공유 캐시·연결 풀처럼 여러 호출이 함께 쓸 값은 [[#Q. 싱글톤에서 요청마다 다른 값과 공유할 값을 어떻게 관리할까?|동시에 바꿔도 되는 범위]]를 정한다. 싱글톤 스코프만으로 스레드 안전성이 보장되지는 않는다.
- **사용 후 정리** — 프로토타입은 사용을 마친 호출자가 정리한다. 컨테이너의 소멸 절차도 적용하려면 `ConfigurableBeanFactory`의 `destroyBean(beanName, instance)`에 빈 이름과 실제로 사용한 생성기 객체를 넘긴다. [[Bean 생명주기#프로토타입의 정리 책임|빈 이름을 생략했을 때 빠지는 정리 작업]]을 확인한다.
- 스코프 프록시에는 대상 조회와 위임 비용이 있다. 클래스 기반 프록시는 CGLIB의 상속 제약 때문에 `final` 클래스와 `final` 메서드를 가로챌 수 없다. 인터페이스 기반 프록시는 구현 클래스가 final이어도 사용할 수 있지만 프록시 인터페이스에 노출된 메서드로 접근한다.
- **테스트 환경** — Servlet 스코프가 필요하면 Spring의 웹 테스트 지원을 사용하거나 `RequestContextHolder`에 테스트용 요청 속성을 연결하고 `finally`에서 해제한다. 비즈니스 로직만 검사한다면 객체를 직접 생성할 수 있다.

### 테스트에서만 보고서 형식이 남는다면

[[#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|두 번 조회하는 보고서 코드]]에서 첫 생성기에 PDF를 지정하고 두 번째 생성기의 형식을 읽었다. Spring Framework 7.1.1과 Mockito 5.24.0에서 같은 `ObjectProvider`를 썼다.

| 프로토타입 구성 | 두 번 얻은 참조 | 읽은 형식 |
|---|---|---|
| 프록시 없음 | 서로 다름 | 기본 |
| 프록시 없이 `@MockitoSpyBean` 적용 | 같음 | PDF |
| 클래스 기반 스코프 프록시 | 같음 | 기본 |

둘째 행에서는 테스트가 프로토타입을 **싱글톤 spy**로 바꿨다. 셋째 행에서 같은 것은 프록시다. 메서드를 호출할 때마다 다른 생성기를 찾으므로 PDF 설정은 남지 않는다. 이 스코프 프록시에까지 `@MockitoSpyBean`을 붙이면 테스트 본문에 들어가기 전에 `IllegalStateException`을 원인으로 초기화가 실패했다.

### 빈 후보가 두 개라면 어떤 객체를 돌려줄까?

프린터 P1과 P2가 같은 타입으로 등록돼 있다고 하자. `ObjectProvider`에서 `getIfAvailable()`은 후보가 없을 때, `getIfUnique()`는 우선할 후보를 가릴 수 없을 때도 `null`을 돌려줄 수 있다.

| 등록한 프린터 | 사용 가능 여부 | 한 대로 결정 |
|---|---|---|
| 없음 | `null` | `null` |
| P1만 | P1 | P1 |
| 두 대, 우선순위 같음 | 예외 | `null` |
| P1만 `@Primary` | P1 | P1 |
| 두 대 모두 `@Primary` | 예외 | 예외 |

가운데 열은 `getIfAvailable()`, 오른쪽은 `getIfUnique()`다. Framework 7.0.9·7.1.1에서 두 대에 모두 `@Primary`를 붙이면 두 조회 모두 `NoUniqueBeanDefinitionException`을 던졌다.

7.1.1에서 기본 프린터를 반환하는 함수도 넘겨 봤다. 표에서 `null`인 자리만 기본 프린터로 바뀌었다. 예외가 나는 구성에서는 기본값으로 넘어가지 않았다.

## 심화 Q&A

### Q. 프로바이더에서 한 번만 꺼냈는데 왜 보고서 형식이 사라졌을까?
프로토타입에 스코프 프록시까지 적용하면 `getObject()`를 한 번만 호출해도 메서드마다 대상이 달라진다. Framework 7.1.1에서 [[#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|앞의 보고서 작업]]은 `"기본"`을 반환했다. 지역 변수에 담긴 것이 프록시라서 `prepare()`와 `generate()`가 서로 다른 대상을 찾았다. 작업 내내 같은 상태를 써야 한다면 프록시 없는 프로토타입을 한 번 조회해 보관한다.

### Q. `@Lookup`과 `ObjectProvider`의 차이는?
`@Lookup`은 컨테이너가 조회 메서드를 재정의한다. `ObjectProvider`는 호출자가 필요한 시점에 직접 빈을 조회한다.

- `@Lookup`은 컨테이너가 서브클래스를 만들 수 있어야 한다. 추상 메서드와 임시 구현(stub) 모두 가능하지만 클래스나 메서드가 `final`이면 재정의할 수 없다. `@Bean` 메서드에서 직접 반환한 인스턴스에도 적용할 수 없다.
- `ObjectProvider`는 작업마다 인스턴스를 꺼내 쓰는 시점이 코드에 드러난다. `getIfAvailable()` 같은 선택적 조회도 지원한다.

### Q. 요청 빈을 싱글톤에 직접 주입하면 항상 기동에 실패할까?
요청이 없는 기동 단계에서 싱글톤이 프록시 없는 요청 빈을 요구하면 `ScopeNotActiveException` 때문에 싱글톤 생성이 실패한다. 반대로 **첫 요청 중 싱글톤을 만들면** 주입이 성공해도 잘못된 객체를 계속 쓸 수 있다.

Framework 7.1.1에서 지연 생성 싱글톤을 첫 요청에서 꺼냈다. 요청별 보고서 빈은 생성 순서대로 1번, 2번이다. 요청을 바꾼 뒤 같은 싱글톤에서 번호를 다시 읽었다.

| 번호를 읽은 경로 | 첫 요청 | 둘째 요청 |
|---|---:|---:|
| 프록시 없이 직접 주입한 필드 | 1 | 1 |
| 각 요청에서 프로바이더로 조회 | 1 | 2 |
| 요청 스코프 프록시의 메서드 | 1 | 2 |

첫 행에서 필드는 첫 요청의 객체를 계속 가리켰다. 요청이 끝나도 싱글톤 필드는 다시 주입되지 않는다.

활성 요청이 없을 때도 주의한다. Framework 7.0.9·7.1.0에서 프록시 없는 요청 빈은 `ObjectProvider.getIfAvailable()`로 조회하면 `null`이었다. 프록시 빈은 조회에 성공해도 메서드를 부를 때 `ScopeNotActiveException`이 발생했다.

### Q. 싱글톤에서 요청마다 다른 값과 공유할 값을 어떻게 관리할까?
요청별 값은 메서드 인자와 지역 변수에 두고, 싱글톤의 여러 호출이 함께 바꾸는 값은 연산 단위에 맞춰 보호한다.

- **요청 문맥** — `ThreadLocal`로 요청 ID를 보관했다면 작업을 끝낼 때 `finally`에서 정리한다. 같은 스레드의 중첩 호출이 임시로 값을 바꾼 경우에는 [[ThreadLocal#중첩 호출에서는 정리보다 이전 문맥 복원이 먼저다|바깥 요청의 ID를 복원한다]].
- **공유 상태** — 요청 수 하나를 늘릴 때는 `AtomicInteger`를 쓸 수 있다. 재고와 예약 수량을 함께 바꿔야 한다면 두 변경을 같은 동기화 범위에 둔다. 요청 스코프를 써도 같은 요청의 여러 스레드가 그 빈을 함께 바꾸는 상황은 별도로 보호해야 한다.

### Q. 커스텀 스코프(custom scope)는 어떻게 만들고 언제 필요한가?
테넌트나 배치 작업별로 생성부터 소멸까지 함께 관리해야 할 때 `Scope`를 구현해 `ConfigurableBeanFactory.registerScope()`로 등록한다. 테넌트별로 인스턴스를 공유한다면 같은 테넌트의 두 요청이 다른 스레드로 가도 같은 객체를 찾아야 한다. `ThreadLocal`에 객체를 두면 재사용 경계가 스레드가 된다.

테넌트 식별자와 빈 이름으로 객체를 찾는 방법, 동시 생성 제어, 테넌트 종료 시 소멸 콜백 실행을 함께 설계한다. 설정값만 재사용하려면 테넌트별 캐시로 충분한지도 검토한다.

## 관련 개념

- [Bean 생명주기](Bean%20생명주기.md)
- [ApplicationContext](ApplicationContext.md)
- [DispatcherServlet 요청 처리 흐름](../Spring%20MVC/DispatcherServlet%20요청%20처리%20흐름.md) — 작업 스레드의 조회가 최초 요청의 비동기 시작 콜백보다 먼저 끝난 경우와 나중에 끝난 경우를 비교한다.

## 참고 자료

Spring Framework 7.0.9·7.1.0·7.1.1을 다룬다. `request`·`session`·`application` 스코프는 Servlet 웹 컨텍스트를 기준으로 한다. 비동기 요청 예제에는 Tomcat 11.0.30을 썼다.

### 스코프와 인스턴스 조회

- [Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html) — Bean 정의별 singleton·prototype 생명주기·웹 스코프·scoped proxy의 호출별 대상 조회.
- [Bean Scopes — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/factory-scopes.adoc) · [ScopedProxyFactoryBean 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-aop/src/main/java/org/springframework/aop/scope/ScopedProxyFactoryBean.java) — 같은 스코프 프록시를 통해 메서드 호출마다 새 프로토타입 대상을 얻는 동작.
- [ConfigurableBeanFactory 7.1.0 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/beans/factory/config/ConfigurableBeanFactory.html#destroyBean(java.lang.String,java.lang.Object)) — 팩토리에서 얻은 인스턴스의 명시적 소멸 처리.
- [Lookup 7.1.0](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/beans/factory/annotation/Lookup.html) — 메서드 주입의 구현과 final/@Bean 제한.
- [Framework 7.1.1의 MockitoSpyBean](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/bean/override/mockito/MockitoSpyBean.java#L80-L92) · [스코프 프록시 검사](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/bean/override/mockito/SpringMockResolver.java#L80-L92) — 테스트에서 싱글톤으로 바뀌는 경우와 대상 객체가 바뀌는 프록시의 제한.
- [ObjectProvider 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/beans/factory/ObjectProvider.html) — 후보 부재·복수 후보·getIfAvailable/getIfUnique와 공급자 오버로드.
- [Framework 7.1.1의 다중 후보 선택](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultListableBeanFactory.java#L1587-L1620)과 [중복 Primary 검사](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultListableBeanFactory.java#L2093-L2112) — 후보를 정하지 못했을 때와 우선 후보 선언이 충돌했을 때의 차이.
- [DefaultListableBeanFactory 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultListableBeanFactory.java) — 후보 선택, 중복 Primary 예외, 비활성 스코프에서 ObjectProvider 선택 조회.

### 비동기 요청과 소멸 콜백

- [ThreadLocal Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ThreadLocal.html) — Java SE 25의 현재 스레드 값 교체·삭제 범위.
- [Spring MVC 비동기 요청 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/web/webmvc/mvc-ann-async.adoc) — `Callable`의 실행 주체와 애플리케이션이 `DeferredResult`를 완료하는 경로.
- [FrameworkServlet 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/FrameworkServlet.java) — Callable의 요청 속성 재연결과 디스패치 종료 처리.
- [디스패치 종료](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/FrameworkServlet.java#L981-L1005) · [작업 스레드 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webmvc/src/main/java/org/springframework/web/servlet/FrameworkServlet.java#L1181-L1198) — Framework 7.1.1에서 각 스레드에 요청 속성을 연결·해제하는 시점.
- [요청 빈 조회](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/context/request/ServletRequestAttributes.java#L130-L138) · [소멸 콜백 등록](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/context/request/ServletRequestAttributes.java#L219-L223) · [완료 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/context/request/AbstractRequestAttributes.java#L30-L39) — Framework 7.1.1의 요청 속성 조회와 소멸 콜백 실행 범위.
