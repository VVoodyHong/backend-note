---
category: "Spring/IoC와 DI"
tags: ["spring", "bean", "lifecycle", "ioc"]
updated: 2026-12-01
---

# Bean 생명주기

## 핵심 정의
빈 생명주기(lifecycle)는 Spring이 빈을 생성하고 의존성을 주입한 뒤 초기화하며, 관리 범위가 끝나면 소멸을 처리하는 흐름이다. 코드는 각 시점에 실행할 작업을 콜백으로 등록한다.

생성자에서는 생성자로 받은 의존성을 사용한다. 그다음 설정되는 필드나 setter 주입 값까지 필요한 초기화는 의존성 주입 후 콜백에서 실행한다. 소멸 콜백의 실행 여부는 빈의 스코프에 따른다.

## 동작 원리 / 구조

컨테이너가 만든 빈은 같은 초기화 단계를 지나도 스코프에 따라 마지막 책임자가 달라진다.

```mermaid
flowchart TD
    accTitle: 초기화 뒤 싱글톤과 프로토타입의 정리 책임
    accDescr: 생성과 주입 뒤 초기화 메서드를 호출하고 후처리기가 프록시를 적용할 수 있다. 컨테이너가 관리 싱글톤의 소멸을 처리하는 반면, 프로토타입의 사용 후 정리는 호출자가 맡는다.
    A["생성자 호출 → 필드·setter 주입"] --> B["Aware 콜백과 초기화 전 처리<br/>@PostConstruct"]
    B --> C["초기화 메서드<br/>afterPropertiesSet → init-method"]
    C --> D["초기화 후 처리<br/>AOP 프록시 적용 가능"]
    D --> E["관리 싱글톤<br/>컨테이너가 소멸 처리"]
    D --> F["프로토타입<br/>호출자가 정리"]
```

서로 다른 메서드에 소멸 콜백을 등록하면 `@PreDestroy` → `DisposableBean.destroy()` → 빈 정의의 `destroyMethod` 순서로 호출된다. 초기화 때도 어노테이션 → 인터페이스 → 설정 지정 메서드 순서다. 같은 메서드를 여러 메커니즘으로 지정했다면 중복 호출하지 않는다. `@PostConstruct` 자체도 초기화 전 BeanPostProcessor 처리 중 실행되고, `ApplicationContextAware` 등 일부 Aware 콜백 역시 후처리기로 실행되므로 위 그림은 일반적인 단계의 요약이다.

예를 들어 `Resource` 빈에 여섯 개의 서로 다른 메서드로 콜백을 등록했다. 다음 빈 정의에서 `open`과 `release`는 설정으로 이름을 지정한 두 메서드다.

```java
@Bean(initMethod = "open", destroyMethod = "release")
Resource resource() {
    return new Resource();
}
```

| 컨테이너 동작 | 같은 `Resource`에서 관찰한 메서드 순서 |
|---|---|
| 컨텍스트 초기화 | `@PostConstruct setup()` → `afterPropertiesSet()` → `open()` |
| 컨텍스트 정상 종료 | `@PreDestroy finish()` → `destroy()` → `release()` |

`Resource`는 `InitializingBean`과 `DisposableBean`을 구현한다. 싱글톤의 메서드를 호출해 작업 하나가 끝났을 때는 첫 행만 실행된 상태다. 두 번째 행은 컨텍스트가 그 싱글톤을 소멸시킬 때 실행된다.

`BeanPostProcessor`는 Bean의 초기화 전/후에 개입하는 컨테이너 확장 지점이다. 의존성 주입을 다루는 확장 인터페이스도 이 계열이며, `@Autowired` 처리와 AOP 프록시 생성에 사용된다. 다만 후처리기 등록 중 먼저 만들어진 Bean은 모든 후처리기를 거치지 못할 수 있어, 모든 Bean에 같은 처리 단계가 적용된다고 가정하지 않는다.

프로토타입 빈의 생성과 초기화는 컨테이너가 맡고, 사용이 끝난 뒤의 소멸 처리는 호출자가 맡는다. Framework 7.1.0의 보고서 예에서 명시적으로 `destroyBean(beanName, instance)`을 호출한 대상만 소멸 콜백을 한 번 받았다. 이후 컨텍스트를 닫아도 다른 프로토타입의 콜백은 호출되지 않았다. 한 작업에서 실제 대상이 몇 개 생기는지는 [[Bean 스코프#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|프로바이더와 스코프 프록시 비교]]에서 볼 수 있다.

## 실무 관점

- 리소스 정리(커넥션 풀 종료, 캐시 flush, 파일 핸들 close)는 `@PreDestroy`에 두는 것이 관례다. `@Component` + `@PostConstruct`/`@PreDestroy` 조합이 `InitializingBean`/`DisposableBean` 인터페이스 구현보다 Spring 종속성이 낮아 선호된다.
- `@Bean` 메서드로 등록한 외부 라이브러리 클래스는 인터페이스를 구현하게 만들 수 없으므로 `@Bean(initMethod = "init", destroyMethod = "close")` 방식을 쓴다. `close`/`shutdown` 같은 이름의 메서드는 Spring이 자동으로 추론해 호출하기도 한다(destroyMethod 추론, 기본값 `(inferred)`).
- **초기화 순서에 의존하는 코드** — 생성자에서 필드 주입 값에 접근하면 아직 값이 들어오지 않았다. `@PostConstruct`가 다른 빈의 준비까지 요구하면 의존 관계를 드러낸다. 생성·초기화 순서를 정해야 하면 `@DependsOn`으로 표현하고, 나중에 실행해도 되는 작업은 지연 호출이나 이벤트로 옮긴다.
- 애플리케이션 종료 시 소멸 콜백이 호출되려면 컨테이너가 정상적으로 `close()`되어야 한다. `kill -9`처럼 강제 종료하면 소멸 콜백이 스킵될 수 있으므로, 운영 환경에서는 SIGTERM 기반 그레이스풀 셧다운(graceful shutdown) 설정이 함께 필요하다.
- 컨텍스트 갱신이 끝난 뒤 작업하려면 `ApplicationListener`로 `ContextRefreshedEvent`를 받는다. 여러 컴포넌트의 시작·종료 순서까지 지정하려면 `SmartLifecycle`의 phase를 사용한다.
- **비동기 종료의 완료 통지**: `SmartLifecycle.stop(Runnable)`은 종료 완료 후 전달받은 callback을 실행해야 한다. 메서드만 반환하고 callback을 누락하면 컨테이너가 해당 phase의 완료를 타임아웃까지 기다릴 수 있다. 단순히 작업 취소를 요청한 시점과 실제 종료 시점을 구분하며, 오랜 작업의 재처리·복구는 종료 콜백 하나에만 의존하지 않는다.
- **너무 이른 Bean 생성**: 후처리기에 업무 서비스 빈을 직접 주입하면 자동 프록시 생성기가 등록되기 전에 서비스가 만들어져 `@Transactional` 등이 빠질 수 있다. 기동 로그의 `not eligible for getting processed by all BeanPostProcessors`를 확인하고 후처리기 의존 관계를 줄인다. 후처리기용 `@Bean`은 `static`으로 선언하되, 메서드 인자로 업무 빈을 받으면 그 빈의 조기 생성까지 막아주지는 않는다.

## 심화 Q&A

### Q. `@PostConstruct`와 생성자 내부 초기화 로직의 차이는 무엇이고, 각각 어떤 초기화에 적합한가?
생성자로 받은 의존성은 생성자 본문에서 사용할 수 있다. 필드와 setter로 주입되는 값은 생성자 뒤에 설정된다. Framework 7.1 문서에서 개별 싱글톤 초기화 메서드는 컨테이너의 생성 잠금 안에서 실행된다. `@PostConstruct`에서는 설정 검증과 객체 자체의 초기화에 집중한다. 다른 빈을 조회하거나 오래 걸리는 작업은 일반 싱글톤 초기화 이후의 `SmartInitializingSingleton`, 컨텍스트 이벤트 또는 `SmartLifecycle`로 옮기고 각 콜백이 실행되는 시점을 확인한다.

### Q. 순환 참조 상황에서 두 Bean이 서로의 `@PostConstruct`에서 상대방 메서드를 호출하면 어떤 문제가 생기는가?
A의 필드를 채우는 중 B를 만들면, B의 초기화 콜백은 A의 `@PostConstruct`보다 먼저 실행될 수 있다. B가 A의 준비된 자원을 사용한다고 가정하면 필드 주입은 성공해도 실제 작업에서 실패한다. [[순환 참조 문제]]의 조기 참조 표에서 A가 완성되는 시점과 B에 참조가 전달되는 시점을 구분할 수 있다.

### Q. 빈 초기화 전후에 후처리기가 동작한다면 AOP 프록시는 보통 언제 생기는가?
`BeanPostProcessor`에는 초기화 전과 후에 호출되는 메서드가 있다. 일반적인 AOP 프록시는 초기화가 끝난 뒤 `postProcessAfterInitialization`에서 생성된다. 즉 원본 Bean의 초기화(`@PostConstruct` 등)가 완전히 끝난 뒤, 그 결과물을 감싸는 프록시 객체로 교체되어 컨테이너에 등록된다. 따라서 `@PostConstruct` 내부의 `this` 참조는 프록시가 아닌 원본(target) 객체를 가리키며, 이 시점에 `this.method()`로 자기 자신의 트랜잭션/캐시 어노테이션이 붙은 메서드를 호출하면 AOP가 적용되지 않는 자기 호출(self-invocation) 문제가 발생할 수 있다.

### Q. 프로토타입 스코프 Bean의 소멸 콜백이 호출되지 않는 이유와, 그럼에도 리소스 정리가 필요하다면 어떻게 처리해야 하는가?
프로토타입 인스턴스를 받은 호출자가 자원 정리를 책임진다. 빈 정의에 설정한 여러 소멸 콜백을 적용하려면 [[Bean 스코프]]의 팩토리 `destroyBean(beanName, instance)`를 사용한다. 애플리케이션이 직접 만든 자원 소유 객체는 사용 범위에서 `close()`로 정리할 수 있다.

### Q. 초기화 콜백에서 예외가 발생하면 컨테이너 부팅에 어떤 영향을 주는가?
일반적인 eager singleton 초기화 중 콜백이 실패하면 Bean 생성 예외가 전파되어 컨텍스트 refresh가 실패한다. lazy/prototype Bean은 실제 조회 시점에 실패할 수 있다. 실패한 Bean이 초기화 도중 직접 확보한 자원은 스스로 정리하도록 작성하고, 이미 등록된 singleton의 정리와 실패한 객체 자체의 정리 책임을 구분한다. 생성·종료 실패를 포함한 자원 해제 경로를 검증한다.

### Q. `SmartLifecycle` phase와 빈 초기화 순서는 같은가?
phase는 컴포넌트의 **시작·정지** 순서다. 작은 phase부터 시작하고 큰 phase부터 정지한다. 같은 phase 안의 상대 순서는 보장되지 않는다. `@DependsOn`이 있으면 의존 대상의 시작 메서드를 먼저, 정지 메서드를 나중에 호출한다. 비동기 `stop(Runnable)`은 메서드가 반환된 뒤에도 작업이 계속될 수 있으므로 정지 호출 순서와 완료 시점은 구분한다.

다른 빈이 참조하지 않는 세 싱글톤을 모두 `@Lazy`로 등록했다고 하자. 리스너 두 개는 `@Bean` 반환 타입에서 `SmartLifecycle` 구현임을 알 수 있다. Framework 7.0.9·7.1.0의 기본 컨텍스트에서 각각 언제 초기화·시작되는지 확인한 결과다.

| 빈 | 컨텍스트 초기화 직후 | 이어서 `context.start()` 호출 |
|---|---|---|
| 일반 빈, 조회 없음 | 생성 전 | 생성 전 |
| 자동 시작 리스너 | 생성·시작 완료 | 실행 중 |
| 수동 시작 리스너 | 생성 완료, 정지 상태 | 시작 |

기본 생명주기 처리기가 리스너를 찾을 때 인스턴스를 생성한다. 수동 리스너의 `isAutoStartup() == false`는 자동 **시작**을 제어한다. 이미 생성된 두 리스너는 정상 종료 시 소멸 콜백을 받지만 한 번도 생성하지 않은 일반 빈에는 호출할 객체가 없다.

## 관련 개념

- [Bean 스코프](Bean%20스코프.md) — 싱글톤을 닫을 때 실행된 소멸 콜백이 프로토타입에도 자동 적용되는지 비교한다.
- [ApplicationContext](ApplicationContext.md)
- [순환 참조 문제](순환%20참조%20문제.md)

## 참고 자료

적용 범위: Spring Framework 7.0.9·7.1.0의 기본 컨텍스트에서 싱글톤의 초기화, 생명주기 시작과 정상 종료.

- [Customizing the Nature of a Bean](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html) — Framework 7.1의 콜백 순서, 싱글톤 생성 잠금, 일반 싱글톤 초기화 이후의 실행 지점과 AOP 적용 시점.
- [Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html) — 생성자·필드 주입 시점과 순환 의존성.
- [Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html) — prototype의 소멸 관리 책임.
- [SmartLifecycle 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/SmartLifecycle.html) — phase·depends-on·정지 callback·lazy 초기화.
- [DefaultLifecycleProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/support/DefaultLifecycleProcessor.java) — 지연 초기화된 `SmartLifecycle`의 탐색, 자동 시작 조건, phase 단위 종료 대기.
- [DefaultLifecycleProcessor 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/support/DefaultLifecycleProcessor.html) — phase별 시작·정지와 종료 대기 제한.
- [Container Extension Points](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html) — 후처리기의 조기 초기화와 static·의존성 없는 등록 권고.
- [PostProcessorRegistrationDelegate 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/support/PostProcessorRegistrationDelegate.java) — 후처리기 단계별 등록과 조기 생성 경고.
