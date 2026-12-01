---
category: "Spring/IoC와 DI"
tags: ["spring", "applicationcontext", "ioc", "container"]
updated: 2026-12-01
---

# ApplicationContext

## 핵심 정의
`ApplicationContext`는 Spring의 IoC(Inversion of Control, 제어의 역전) 컨테이너를 사용하는 기본 인터페이스다. `BeanFactory`가 제공하는 빈 생성·의존성 조립·생명주기 관리에 더해 메시지 국제화, 이벤트 발행·구독, 리소스 로딩, AOP 연동, 프로파일과 속성 조회를 제공한다.

`SpringApplication.run()`은 애플리케이션에 맞는 구현체를 만들어 반환한다. 빈 조회나 이벤트 발행에는 이 객체를 사용한다.

## 동작 원리 / 구조

| 필요한 일 | 컨테이너의 계약 |
|---|---|
| 빈 생성·조회 | `BeanFactory` 계열 |
| 언어별 메시지 | `MessageSource` |
| 이벤트 발행 | `ApplicationEventPublisher` |
| 리소스 패턴 검색 | `ResourcePatternResolver` |
| 프로파일·설정 조회 | `EnvironmentCapable` |

컨텍스트가 사용하는 자동 주입 가능 팩토리 자체가 필요할 때는 `getAutowireCapableBeanFactory()`로 접근한다.

대표 구현체:

- `AnnotationConfigApplicationContext`: `@Configuration` 클래스 기반, 순수 Java 설정 애플리케이션에서 사용.
- 내장 서블릿 서버를 쓰는 Boot 앱은 아래 첫 번째 구현체를 사용한다.
- 리액티브 웹 서버를 쓰는 Boot 앱은 두 번째 구현체를 사용한다.

```text
AnnotationConfigServletWebServerApplicationContext
AnnotationConfigReactiveWebServerApplicationContext
```

컨테이너 초기화 흐름은 대략 다음과 같다.

1. `BeanDefinition` 등록 — 컴포넌트 스캔, `@Configuration` 클래스 파싱, XML 등에서 Bean 메타데이터 수집.
2. `BeanFactoryPostProcessor` 실행 — `BeanDefinition` 자체를 조작(예: `PropertySourcesPlaceholderConfigurer`가 `${}` 플레이스홀더 해석).
3. Bean 인스턴스화 및 의존성 주입, `BeanPostProcessor` 체인 적용 ([[Bean 생명주기]] 참고).
4. `ContextRefreshedEvent`를 발행하고 컨텍스트 refresh를 마친다. Spring Boot 4.2에서는 이후 `ApplicationStartedEvent` → Runner 실행 → `ApplicationReadyEvent` 순으로 이어진다. 트래픽 수락 상태인 `ReadinessState.ACCEPTING_TRAFFIC`의 `AvailabilityChangeEvent`는 `ApplicationReadyEvent` 뒤에 발행된다. 컨텍스트가 초기화된 시점과 프로브가 트래픽 수락을 알리는 시점을 구분한다.

```java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);
OrderService orderService = context.getBean(OrderService.class);
```

컨테이너가 리스너를 빈으로 관리하면 발행자는 리스너의 메서드를 직접 찾을 필요가 없다. 예를 들어 주문 42번을 알리는 경우다.

```java
record OrderCreated(long id) {}

@Component
class OrderAudit {
    @EventListener
    void record(OrderCreated event) {
        System.out.println("기록 " + event.id());
    }
}
```

이 리스너를 등록한 기본 컨텍스트에서 `context.publishEvent(new OrderCreated(42))`를 호출하면 `기록 42`가 출력된 뒤 호출자에게 제어가 돌아온다. 커밋 뒤에만 실행해야 하는 작업이나 비동기 실행기의 선택은 [[Spring Event와 비동기 처리]]에서 다룬다.

## 실무 관점

- `BeanFactory`는 빈을 **찾는 컨테이너**, `FactoryBean<T>`는 컨테이너 안에서 **T를 만드는 빈**이다. 예를 들어 `reportClient`라는 이름으로 `FactoryBean<Client>`를 등록하면 `context.getBean("reportClient")`는 `Client`를, `context.getBean("&reportClient")`는 팩터리 자체를 반환한다. 싱글톤 팩터리가 결과도 싱글톤으로 제공하면 같은 이름의 두 조회는 같은 `Client`를 돌려준다.
- 멀티 모듈/멀티 컨텍스트 구성(부모-자식 컨텍스트)에서는 자식 컨텍스트가 부모의 Bean을 조회할 수 있지만 반대는 불가능하다. 과거 Spring MVC의 `DispatcherServlet` 컨텍스트(자식)와 루트 `ApplicationContext`(부모) 분리 구조가 대표 사례이며, Spring Boot는 대부분 단일 컨텍스트로 단순화되어 있다.
- 테스트에서는 `@SpringBootTest`가 매번 새 컨텍스트를 띄우면 테스트 스위트 전체가 느려진다. Spring TestContext Framework는 동일한 설정 조합에 대해 컨텍스트를 캐싱하므로, 테스트 클래스마다 프로파일/프로퍼티 조합을 불필요하게 바꾸면 캐시 미스가 늘어 빌드 시간이 급격히 늘어나는 문제가 흔하다.
- 대량 Bean을 가진 대형 애플리케이션에서는 컴포넌트 스캔 범위(`@ComponentScan` base package)를 과도하게 넓게 잡으면 컨텍스트 초기화 시간이 늘어난다. 필요한 패키지로 스캔 범위를 좁히거나 `@Import`로 명시적 조립을 고려한다.
- `ConfigurableApplicationContext`의 `close()`나 등록된 JVM shutdown hook을 통한 정상 종료에서는 관리 대상 singleton의 소멸 콜백이 실행된다. Spring Boot 3.4부터는 기본적으로 종료 중 새 요청을 거절하고 진행 중인 요청이 끝나기를 기다린다. 새 요청을 거절하는 방식은 내장 서버마다 다르다. 다음 기본 대기 시간은 종료 단계(phase) 하나에 적용된다.

  ```properties
  spring.lifecycle.timeout-per-shutdown-phase=30s
  ```

  `server.shutdown=immediate`로 요청 완료 대기를 끌 수 있다. SIGKILL은 정상 종료 절차를 거치지 않는다.

## 심화 Q&A

### Q. `BeanFactory`와 `ApplicationContext`의 싱글톤 Bean 초기화 시점 차이가 실무에서 어떤 차이를 만드는가?
`ApplicationContext`는 refresh 중 즉시 초기화할 싱글톤을 만들므로, 해당 빈의 설정·의존성 오류가 기동 때 드러난다. `BeanFactory`만 사용하면서 사전 생성을 호출하지 않으면 오류가 해당 빈을 조회할 때까지 드러나지 않을 수 있다.

지연 초기화(`@Lazy`)를 붙인 빈도 다른 싱글톤을 만들 때 직접 필요하면 그때 생성된다. Framework 7.0.9·7.1.0에서 같은 지연 싱글톤 `ReportClient`를 주입하는 방식을 바꿔 보면 다음과 같다.

| 주입 방식 | `ReportClient` 생성 시점 |
|---|---|
| `ReportClient` | refresh 중 의존성을 채울 때 |
| `ObjectProvider`로 조회 | 처음 `getObject()`를 호출할 때. refresh에서 조회하지 않았다면 이후까지 미뤄진다. |

### Q. `ApplicationEventPublisher`를 이용한 이벤트 발행과 직접 메서드 호출의 트레이드오프는 무엇인가?
이벤트 기반 방식은 발행자(publisher)가 구독자(listener)의 존재나 개수를 알 필요가 없어 결합도를 낮추고, 여러 리스너가 동일 이벤트에 반응하도록 쉽게 확장할 수 있다. 반면 호출 흐름이 코드 상에서 명시적으로 보이지 않아 추적이 어려워지고, 기본적으로 동기(synchronous) 처리이기 때문에 하나의 리스너가 예외를 던지면 이후 리스너 실행과 트랜잭션 흐름에 영향을 줄 수 있다. `@TransactionalEventListener`로 트랜잭션 커밋 이후 실행되도록 분리하거나, `@Async`로 비동기 처리해 발행자와 리스너의 실패를 격리하는 설계가 자주 쓰인다.

### Q. 부모-자식 컨텍스트 구조에서 동일한 타입의 Bean이 양쪽에 정의되어 있으면 어떤 일이 벌어지는가?
부모에 `parentClient`, 자식에 `childClient`라는 이름으로 같은 타입 `Client`를 하나씩 등록했다. Framework 7.1.0에서 자식 컨텍스트로 단일 빈을 조회하면 로컬 후보인 `childClient`를 반환한다. 부모의 이름까지 열거하려면 조회 범위를 명시한다.

```java
child.getBean(Client.class);          // childClient
child.getBeanNamesForType(Client.class); // childClient
BeanFactoryUtils.beanNamesForTypeIncludingAncestors(
    child, Client.class);             // childClient, parentClient
```

자식 컨텍스트에서 생성자 인자 `Client target`을 자동 주입할 때는 부모 후보도 참여한다. 한 후보를 고를 한정자·우선순위·이름 일치가 없으면 `NoUniqueBeanDefinitionException` 때문에 빈 생성이 실패한다. 부모와 자식에서 **빈 이름까지 같은 경우**에는 자식 정의가 부모 정의를 가린다.

### Q. `@SpringBootTest`의 컨텍스트 캐싱이 깨지는 대표적인 원인은 무엇이고 어떻게 피하는가?
테스트 프로파일·속성·등록 클래스·컨텍스트 사용자 지정이 다르면 캐시 키가 달라질 수 있다. `@DynamicPropertySource`, `@MockitoBean`, `@MockitoSpyBean`의 실제 설정도 키에 영향을 준다. Boot의 `@MockBean`·`@SpyBean`은 3.4에서 deprecated되고 4.0에서 제거됐다.

같은 설정을 쓰는 테스트는 불필요한 프로파일·속성·mock 차이를 줄인다. 별도 JVM, `@DirtiesContext`, 캐시 용량으로 인한 축출도 재사용을 제한한다. 설정을 공유할 수 있는 범위는 테스트의 요구로 정한다.

### Q. `Environment` 추상화와 프로파일(profile)은 `ApplicationContext`의 어떤 문제를 해결하기 위해 도입되었는가?
운영/개발/테스트 환경마다 다른 데이터소스, 외부 API 엔드포인트 같은 설정을 코드 변경 없이 전환할 필요가 있다. `Environment`는 프로퍼티 소스(파일, 환경 변수, 커맨드라인 인자 등)를 우선순위를 가진 계층으로 추상화하고, `@Profile`은 특정 프로파일이 활성화된 경우에만 특정 Bean 정의를 컨테이너에 등록하도록 조건화한다. 이를 통해 동일한 코드베이스와 아티팩트를 여러 환경에 재사용할 수 있게 된다. 다만 프로파일 조합이 많아지면(`dev,local,mysql`처럼) 어떤 Bean이 실제로 활성화되는지 추적하기 어려워지는 복잡도 트레이드오프가 있다.

## 관련 개념

- [Bean 생명주기](Bean%20생명주기.md)
- [Bean 스코프](Bean%20스코프.md)
- [순환 참조 문제](순환%20참조%20문제.md)

## 참고 자료

적용 범위: Spring Framework 7.0·7.0.9, 지연 초기화는 7.0.9·7.1.0 기준. Boot 3.5의 서버 예시와 3.4 이후 종료 기본값, Boot 4.2의 기동 이벤트 순서.

- [BeanFactoryUtils 7.1 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/beans/factory/BeanFactoryUtils.html#beanNamesForTypeIncludingAncestors(org.springframework.beans.factory.ListableBeanFactory,java.lang.Class)) — 부모 포함 타입 조회와 같은 이름의 처리.
- [Spring Framework 7.1.0 BeanFactory API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/beans/factory/BeanFactory.html) — `FactoryBean`의 생성물 조회와 `&` 접두사를 사용한 팩터리 조회.
- [ApplicationContext API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/ApplicationContext.html) — 상속 관계와 getAutowireCapableBeanFactory.
- [Lazy-initialized Beans — Framework 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/dependencies/factory-lazy-init.adoc) — 빈 사전 생성과 다른 싱글톤이 요구하는 지연 빈의 생성 시점.
- [Additional Capabilities](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html) — 메시지·이벤트·리소스·계층 컨텍스트.
- [Context Caching](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/ctx-management/caching.html) — 설정 키·customizer·DirtiesContext·축출·JVM 프로세스 경계.
- [Graceful Shutdown](https://docs.spring.io/spring-boot/3.5/reference/web/graceful-shutdown.html) — 종료 중 새 요청 처리와 유예 시간.
- [Spring Boot 3.4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes) — graceful shutdown 기본 활성화 시점.
- [Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html) — 종료 phase당 기본 시간과 shutdown hook.
- [Boot application events](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.application-events-and-listeners) — Boot 4.2의 컨텍스트 refresh, Runner, ReadyEvent와 트래픽 수락 상태 발행 순서.
- [Boot 4 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — Boot 4의 MockBean·SpyBean 제거.
