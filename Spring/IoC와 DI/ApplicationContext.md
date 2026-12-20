---
category: "Spring/IoC와 DI"
tags: ["spring", "applicationcontext", "ioc", "di"]
aliases: ["IoC", "제어의 역전", "DI", "의존성 주입", "Dependency Injection"]
updated: 2026-12-20
---

# ApplicationContext

## 핵심 정의
`ApplicationContext`는 Spring이 관리하는 객체인 빈(bean)을 만들고 연결하는 컨테이너의 기능을 제공한다. 주문 서비스가 주문을 만들었다고 알리려면 이벤트 발행기가 필요하다. [[#주문 서비스가 발행기를 받는 시점|누가 언제 발행기를 준비할까?]]

- **제어의 역전(Inversion of Control, IoC)** — 어떤 발행기를 쓸지 정하고 서비스에 연결하는 일을 컨테이너와 설정 코드가 맡는다.
- **의존성 주입(Dependency Injection, DI)** — 이 예에서 IoC를 구현하는 방법이다. 주문 서비스는 생성자에 필요한 발행기 타입을 선언하고 밖에서 그 객체를 받는다.

## 동작 원리 / 구조

### 주문 서비스가 발행기를 받는 시점

Spring Framework 7.1.0 또는 7.1.1의 `spring-context`와 그 의존성이 있는 프로젝트에서 `OrderEventDemo.java`를 실행한다. 주문 저장은 생략했다. **서비스를 처음 조회하기 전**에 이미 생성 로그가 찍힐지 예상해 보자.

```java
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.context.annotation.*;
import org.springframework.context.event.EventListener;

public class OrderEventDemo {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext()) {
            ctx.register(AppConfig.class);
            System.out.println("설정 등록");
            ctx.refresh();
            System.out.println("서비스 조회");
            var service = ctx.getBean(OrderService.class);
            service.create(42);
            System.out.println("발행 반환");
        }
    }
}

@Configuration
class AppConfig {
    @Bean
    OrderService orderService(ApplicationEventPublisher events) {
        System.out.println("서비스 생성");
        return new OrderService(events);
    }

    @Bean
    OrderAudit audit() { return new OrderAudit(); }
}

record OrderService(ApplicationEventPublisher events) {
    void create(long id) {
        events.publishEvent(new OrderCreated(id));
    }
}

record OrderCreated(long id) {}

class OrderAudit {
    @EventListener
    void record(OrderCreated event) {
        System.out.println("기록 " + event.id());
    }
}
```

두 Spring 버전 모두 JBR 25.0.3과 Oracle JDK 27.0.1.1에서 같은 순서로 출력됐다.

```text
설정 등록
서비스 생성
서비스 조회
기록 42
발행 반환
```

1. `register`가 `AppConfig`의 빈 정의(`BeanDefinition`)를 등록한다. 아직 주문 서비스는 없다.
2. `refresh`가 설정의 `@Bean` 메서드를 읽어 빈 정의를 추가한다. 이 단계에서 `BeanFactoryPostProcessor`가 인스턴스 생성 전의 정의를 바꿀 수 있다.
3. 컨테이너가 즉시 초기화할 싱글톤을 만들면서 `orderService(events)`를 호출한다. 컨테이너가 넘겨 준 발행기를 설정 코드가 그대로 `new OrderService(events)`에 넣는다. `OrderService` 안에서는 `getBean`을 호출할 필요가 없다. [[Bean 생명주기#동작 원리 / 구조|초기화 전후의 후처리기]]는 이때 만들어진 객체에 개입한다.
4. `ContextRefreshedEvent` 발행을 거쳐 갱신이 끝나면 `main`이 이미 만들어진 서비스를 조회한다. `create(42)`가 이벤트를 발행하고, 기본 동기 설정에서는 `OrderAudit`이 42를 기록한 뒤에야 발행 호출이 반환된다.

### 한 줄을 바꾸면 로그가 어떻게 달라질까?

원래 코드에서 한 번에 한 가지만 바꿨다. 기동 중에 주문 서비스를 요구하는 다른 빈은 없다.

| 바꾼 부분 | 관찰한 결과 |
|---|---|
| `orderService`의 `@Bean` 옆에 `@Lazy` 추가 | 조회 로그 뒤에 서비스가 생성된다. 이어서 42가 기록된다. |
| `audit`의 `@Bean`만 제거 | 기록 없이 발행이 반환된다. 이벤트를 받을 리스너가 없다. |
| `ctx.refresh()` 생략 | 조회 로그 직후 빈을 찾는 단계에서 실패한다. 생성과 발행은 실행되지 않는다. |

마지막 행에서 `getBean`은 컨텍스트가 갱신되지 않아 `IllegalStateException`을 던진다. `new AnnotationConfigApplicationContext(AppConfig.class)`로 시작하면 생성자가 등록과 갱신을 모두 수행한다.

`@Lazy`를 붙여도 기동 중 다른 빈이 요구하면 [[#Q. 싱글톤의 의존성 오류는 기동할 때 드러날까?|주입 방식에 따라 생성 시점이 달라진다]].

기존 앱에서는 `OrderAudit`를 컴포넌트 스캔이나 `@Bean`으로 등록한다. [[Spring Event와 비동기 처리#Q. 트랜잭션 없이 발행해도 커밋 후 리스너가 실행될까?|커밋 뒤에 실행할 리스너]]와 [[Spring Event와 비동기 처리#실행기가 제출을 거부하면 리스너는 실행될까?|비동기 실행기가 제출을 거부한 경우]]에는 발행 반환만으로 기록 여부를 판단할 수 없다.

### 컨테이너가 제공하는 기능

| 필요한 일 | 컨테이너의 계약 |
|---|---|
| 빈 생성·조회 | `BeanFactory` 계열 |
| 언어별 메시지 | `MessageSource` |
| 이벤트 발행 | `ApplicationEventPublisher` |
| 리소스 패턴 검색 | `ResourcePatternResolver` |
| 프로파일·설정 조회 | `EnvironmentCapable` |

컨텍스트가 사용하는 자동 주입 가능 팩토리 자체가 필요할 때는 `getAutowireCapableBeanFactory()`로 접근한다.

위 예제는 Java 설정을 직접 등록하는 `AnnotationConfigApplicationContext`를 썼다. Spring Boot에서 `SpringApplication.run()`은 앱에 맞는 컨텍스트를 만들어 반환한다. 내장 서블릿 서버에서는 `AnnotationConfigServletWebServerApplicationContext`, 리액티브 웹 서버에서는 `AnnotationConfigReactiveWebServerApplicationContext`를 쓴다.

Boot 4.2에서는 컨텍스트 갱신 뒤 `ApplicationStartedEvent`를 발행하고 Runner를 실행한다. `ApplicationReadyEvent` 뒤에야 `AvailabilityChangeEvent`로 `ReadinessState.ACCEPTING_TRAFFIC`을 알린다. [[내장 WAS#포트가 열린 뒤 준비 상태가 바뀌는 시점|Runner가 실행되는 동안 받은 HTTP 응답]]을 보면 컨텍스트 갱신과 트래픽 수락을 구분할 수 있다.

### 부모·자식 컨텍스트의 이벤트 전달

부모와 자식 컨텍스트에 각각 `audit`이라는 **같은 이름**으로 `OrderAudit`를 등록했다. Framework 7.1.1 기본 동기 구성에서 같은 컨텍스트로 `getBean("audit")`를 호출한 뒤 `OrderCreated(42)`를 발행했다.

| 출발 컨텍스트 | 이름으로 조회한 빈 | 발행이 끝나기 전 기록 |
|---|---|---|
| 자식 | 자식의 `audit` | 자식의 `42` → 부모의 `42` |
| 자식 리스너가 기록 직후 예외를 던짐 | 자식의 `audit` | 자식의 `42`만 기록 |
| 부모 | 부모의 `audit` | 부모의 `42` |

자식에 같은 이름이 있으면 빈 조회는 거기서 끝난다. 이벤트는 자식의 리스너 호출이 끝난 뒤 부모에도 발행한다. 기본 동기 설정에서 자식 리스너가 던진 `IllegalStateException`이 발행자에게 전파되자 부모 리스너는 실행되지 않았다.

## 실무 관점

### 팩터리와 팩터리가 만든 객체를 따로 조회하기

`BeanFactory`는 빈을 찾는 컨테이너이고 `FactoryBean<T>`는 그 안에서 `T`를 만드는 빈이다. Framework 7.1.1에서 `reportClient`라는 이름으로 `FactoryBean<Client>`를 싱글톤으로 등록했다. 두 이름을 각각 두 번 조회해 `==`로 비교했다.

- `getBean("&reportClient")`는 두 번 모두 **같은 팩터리**를 반환했다.
- `getBean("reportClient")`는 팩터리가 만든 `Client`를 반환했다. `isSingleton()`이 `true`이고 같은 객체를 제공하는 구현에서는 두 참조가 같았다. `false`이고 `getObject()`가 매번 새 객체를 만드는 구현에서는 달랐다.

테스트에서 팩터리와 결과물 중 무엇이 대체되는지는 [[단위 테스트와 통합 테스트 경계#팩터리로 만든 빈을 대체할 때|reportClient의 mock과 spy 비교]]에서 본다.

### 기동과 종료에서 확인할 항목

- **조회 범위** — 자식은 부모의 빈을 조회할 수 있지만 부모는 자식의 빈을 조회할 수 없다. 예를 들어 루트와 `DispatcherServlet` 컨텍스트를 분리한 구성에서 공통 서비스는 루트에 둔다.
- **기동 시간** — 컨텍스트 하나의 초기화가 오래 걸리면 `@ComponentScan`의 범위와 `@Import` 대상을 확인한다. 비슷한 컨텍스트가 테스트마다 다시 뜨면 아래 캐시 키를 비교한다.
- **정상 종료** — `ConfigurableApplicationContext.close()`나 JVM 종료 훅은 `ContextClosedEvent` 발행, 생명주기 빈 정지, 관리 대상 싱글톤 소멸 순으로 진행한다. [[Bean 생명주기#종료 콜백이 늦으면 자원은 언제 닫힐까?|보고서 워커의 종료 로그]]에서 정지 완료 통지가 늦은 경우를 볼 수 있다.

  Spring Boot 3.4부터는 기본적으로 종료 중 새 요청을 거절하고 진행 중인 요청이 끝나기를 기다린다. 새 요청을 거절하는 방식은 내장 서버마다 다르며 다음 기본 대기 시간은 종료 단계(phase) 하나에 적용된다.

  ```properties
  spring.lifecycle.timeout-per-shutdown-phase=30s
  ```

  `server.shutdown=immediate`로 요청 완료 대기를 끌 수 있다. SIGKILL은 정상 종료 절차를 거치지 않는다.

## 심화 Q&A

### Q. 싱글톤의 의존성 오류는 기동할 때 드러날까?
`ApplicationContext`는 `refresh()` 중 즉시 초기화할 싱글톤을 만들므로, 해당 빈의 설정·의존성 오류가 기동 때 드러난다. `BeanFactory`만 사용하면서 사전 생성을 호출하지 않으면 오류가 해당 빈을 조회할 때까지 드러나지 않을 수 있다.

지연 초기화(`@Lazy`)를 붙인 빈도 다른 싱글톤을 만들 때 직접 필요하면 그때 생성된다. Framework 7.0.9·7.1.0에서 같은 지연 싱글톤 `ReportClient`를 주입하는 방식을 바꿔 보면 다음과 같다.

| 주입 방식 | `ReportClient` 생성 시점 |
|---|---|
| `ReportClient` | refresh 중 의존성을 채울 때 |
| `ObjectProvider`로 조회 | 처음 `getObject()`를 호출할 때. refresh에서 조회하지 않았다면 이후까지 미뤄진다. |

### Q. 주문 저장 뒤 언제 이벤트를 발행하고 언제 직접 호출할까?
주문 저장 코드가 기록·알림 담당자를 일일이 알 필요가 없을 때 이벤트가 유용하다. 반면 호출자가 다음 단계로 넘어가려면 예약 성공 여부를 받아야 하는 경우에는 직접 호출이 그 의존 관계를 보여 준다.

기본 동기 발행에서는 [[#부모·자식 컨텍스트의 이벤트 전달|주문 42의 자식 리스너]]처럼 한 리스너의 예외가 발행자까지 전파될 수 있다.

### Q. 부모와 자식에 같은 타입의 빈이 있으면 어느 쪽을 쓸까?
자식의 `getBean(Client.class)`은 자식 안에서 빈 하나를 찾으면 그 빈을 돌려준다. 반면 자식 빈의 생성자에 `Client`를 자동 주입할 때는 부모의 빈도 후보가 된다.

부모에 `parentClient`, 자식에 `childClient`라는 이름으로 `Client`를 하나씩 등록했다. 아래 세 줄은 자식 컨텍스트인 `child`에서 조회한 결과다.

```java
child.getBean(Client.class);             // childClient
child.getBeanNamesForType(Client.class); // childClient
BeanFactoryUtils.beanNamesForTypeIncludingAncestors(
    child, Client.class);                // childClient, parentClient
```

자식에 지연 생성 빈을 두고 그 생성자 인자를 `Client target`으로 선언했다. 인자 이름은 두 빈의 이름과 모두 다르고 `@Qualifier`는 없다. Spring Framework 7.1.0·7.1.1에서 우선 후보(`@Primary`) 지정만 바꿨다.

| 우선 후보 | 직접 조회 | 생성자에 주입 |
|---|---|---|
| 없음 | 자식 | 후보가 둘이라 실패 |
| 부모만 | 자식 | 부모 |
| 자식만 | 자식 | 자식 |
| 부모와 자식 모두 | 자식 | 자식 |

첫 행에서는 `NoUniqueBeanDefinitionException`이 원인이 되어 빈 생성이 실패했다. 마지막 행처럼 우선 후보가 서로 다른 계층에 하나씩 있으면 자식 쪽이 선택된다.

이번에는 **두 빈의 이름까지 같게** 했다. 자식의 빈이 부모의 같은 이름을 가리므로 부모만 우선 후보로 지정해도 두 경로 모두 자식 빈을 사용했다. 테스트에서도 [[단위 테스트와 통합 테스트 경계#자식에서 모의 객체를 찾았는데 실제 객체가 주입된다면|자식에 등록한 모의 객체와 실제 주입된 객체]]를 비교해 볼 수 있다.

### Q. `@SpringBootTest`가 컨텍스트를 다시 만드는 이유는?
테스트 프로파일·속성·등록 클래스·컨텍스트 사용자 지정이 다르면 캐시 키가 달라질 수 있다. `@DynamicPropertySource`, `@MockitoBean`, `@MockitoSpyBean`의 실제 설정도 키에 영향을 준다. Boot의 `@MockBean`·`@SpyBean`은 3.4에서 deprecated되고 4.0에서 제거됐다.

같은 설정을 쓰는 테스트는 불필요한 프로파일·속성·mock 차이를 줄인다. 별도 JVM, `@DirtiesContext`, 캐시 용량으로 인한 축출도 재사용을 제한한다. 설정을 공유할 수 있는 범위는 테스트의 요구로 정한다.

### Q. 설정값만 바꿀 때도 프로파일이 필요할까?
개발과 운영에서 같은 빈을 쓰고 API 주소만 다르면 프로파일 없이 값을 바꿀 수 있다. `Environment`가 파일·환경 변수·명령행 인자 등에서 설정한 우선순위에 따라 값을 찾는다. 개발에서만 대체 클라이언트를 등록하려면 그 빈에 `@Profile("dev")`를 붙인다. 여러 프로파일을 함께 켤 때는 실제로 등록된 후보와 최종 설정값을 모두 확인한다.

## 관련 개념

- [Bean 생명주기](Bean%20생명주기.md)
- [Bean 스코프](Bean%20스코프.md)
- [Spring Event와 비동기 처리](../인프라%20연동/Spring%20Event와%20비동기%20처리.md) — 주문 42의 발행 시점과 커밋 시점 중 언제 알림을 실행기에 넘기는지 비교한다.

## 참고 자료

주문 예제는 Spring Framework 7.1.0·7.1.1의 기본 동기 구성, `ReportClient`의 지연 주입은 7.0.9·7.1.0 기준이다. 내장 서버 예시는 Boot 3.5, 종료 기본값은 3.4 이후, 기동 이벤트는 4.2를 기준으로 한다.

### 빈 등록과 주입 후보 선택

- [애노테이션 기반 컨텍스트 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/annotation/AnnotationConfigApplicationContext.java) — 생성자에 넘긴 클래스의 등록과 자동 refresh.
- [의존성 주입](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html#beans-constructor-injection) · [빈 메서드의 매개변수](https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html#beans-java-dependencies) · [컨테이너가 제공하는 의존성](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html) — Spring Framework 7.1의 생성자 주입과 `ApplicationEventPublisher` 해석.
- [Lazy-initialized Beans — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/dependencies/factory-lazy-init.adoc) — 빈 사전 생성과 다른 싱글톤이 요구하는 지연 빈의 생성 시점.
- [BeanFactoryUtils 7.1 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/beans/factory/BeanFactoryUtils.html#beanNamesForTypeIncludingAncestors(org.springframework.beans.factory.ListableBeanFactory,java.lang.Class)) — 부모 포함 타입 조회와 같은 이름의 처리.
- [단일 빈 조회](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultListableBeanFactory.java#L545-L559) · [자동 주입 후보 수집](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultListableBeanFactory.java#L1957-L1963) · [우선 후보 결정](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/DefaultListableBeanFactory.java#L2090-L2113) — Framework 7.1.1에서 부모 컨텍스트까지 조회하는 조건과 로컬 우선 후보 선택.
- [Spring Framework 7.1.0 BeanFactory API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/beans/factory/BeanFactory.html) — `FactoryBean`의 생성물 조회와 `&` 접두사를 사용한 팩터리 조회.

### 컨텍스트 계층과 팩터리

- [ApplicationContext 7.1.1](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/context/ApplicationContext.html) — 상속 관계와 getAutowireCapableBeanFactory.
- [Additional Capabilities — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/context-introduction.adoc) — 메시지·이벤트·리소스와 기본 동기 발행.
- [`AbstractApplicationContext` 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java) · [`ConfigurationClassPostProcessor` 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/annotation/ConfigurationClassPostProcessor.java) — 설정 클래스 해석과 빈 초기화 순서, 로컬 이벤트 전달 뒤 부모에 발행.
- [Spring Framework 7.1.1 FactoryBean](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/FactoryBean.java) — `getObject()`의 결과와 `isSingleton()`의 관계.

### 기동·종료와 테스트 컨텍스트

- [Boot application events](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.application-events-and-listeners) — Boot 4.2의 컨텍스트 refresh, Runner, ReadyEvent와 트래픽 수락 상태 발행 순서.
- [Graceful Shutdown](https://docs.spring.io/spring-boot/3.5/reference/web/graceful-shutdown.html) — 종료 중 새 요청 처리와 유예 시간.
- [Spring Boot 3.4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes) — graceful shutdown 기본 활성화 시점.
- [Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — 종료 phase당 기본 시간과 shutdown hook.
- [Context Caching](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/ctx-management/caching.html) — 설정 키·customizer·DirtiesContext·축출·JVM 프로세스 경계.
- [Boot 4 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — Boot 4의 MockBean·SpyBean 제거.
