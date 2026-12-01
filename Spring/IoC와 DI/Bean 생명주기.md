---
category: "Spring/IoC와 DI"
tags: ["spring", "bean", "lifecycle", "ioc"]
updated: 2026-12-01
---

# Bean 생명주기

## 핵심 정의
빈 생명주기(lifecycle)는 Spring이 빈을 생성하고 의존성을 주입한 뒤 초기화하고, 관리 범위가 끝나면 소멸을 처리하는 흐름이다. Spring이 호출 시점을 결정하는 방식이 IoC(Inversion of Control, 제어의 역전)이며, 애플리케이션 코드는 콜백을 등록해 그 시점에 필요한 작업을 실행한다.

생성자에서는 생성자로 받은 의존성을 사용한다. 그다음 설정되는 필드나 setter 주입 값까지 필요한 초기화는 의존성 주입 후 콜백에서 실행한다. 소멸 콜백의 실행 여부는 빈의 스코프에 따른다.

## 동작 원리 / 구조

전체 흐름은 다음과 같다.

```mermaid
flowchart TD
    A[Bean 정의 로딩<br/>BeanDefinition 등록] --> B[생성자 의존성 해결<br/>인스턴스 생성]
    B --> C[프로퍼티/의존성 주입<br/>Setter, Field]
    C --> D[Aware 인터페이스 콜백<br/>BeanNameAware, ApplicationContextAware 등]
    D --> E[BeanPostProcessor<br/>초기화 전 처리와 PostConstruct]
    E --> F[초기화 콜백<br/>InitializingBean.afterPropertiesSet → 커스텀 init-method]
    F --> G[BeanPostProcessor<br/>postProcessAfterInitialization]
    G --> H[초기화 완료]
    H -->|관리 싱글톤| I[컨테이너 종료]
    I --> J["소멸 콜백<br/>@PreDestroy → DisposableBean.destroy → destroy-method"]
    H -->|프로토타입 반환| P[호출자가 사용 및 정리]
```

초기화/소멸 콜백을 여러 방식으로 등록하면 서로 다른 메서드는 어노테이션 → 인터페이스 → 설정 지정 메서드 순서로 호출된다. 같은 메서드를 여러 메커니즘으로 지정했다면 중복 호출하지 않는다. `@PostConstruct` 자체도 초기화 전 BeanPostProcessor 처리 중 실행되고, `ApplicationContextAware` 등 일부 Aware 콜백 역시 후처리기로 실행되므로 위 그림은 일반적인 단계의 요약이다.

```java
@Component
public class OrderService implements InitializingBean, DisposableBean {

    @PostConstruct
    public void init() {
        // 1순위: 어노테이션 기반 초기화
    }

    @Override
    public void afterPropertiesSet() {
        // 2순위: 인터페이스 기반 초기화
    }

    @Override
    public void destroy() {
        // 소멸 시 호출, 예: 리소스 반납
    }
}
```

`BeanPostProcessor`는 Bean의 초기화 전/후에 개입하는 컨테이너 확장 지점이다. 의존성 주입을 다루는 확장 인터페이스도 이 계열이며, `@Autowired` 처리와 AOP 프록시 생성에 사용된다. 다만 후처리기 등록 중 먼저 만들어진 Bean은 모든 후처리기를 거치지 못할 수 있어, 모든 Bean에 같은 처리 단계가 적용된다고 가정하지 않는다.

프로토타입(prototype) 스코프 Bean은 컨테이너가 생성과 초기화까지만 관여하고, 소멸 콜백은 호출하지 않는다. 소멸 시점 관리 책임이 컨테이너에서 클라이언트 코드로 넘어가기 때문이다.

## 실무 관점

- 리소스 정리(커넥션 풀 종료, 캐시 flush, 파일 핸들 close)는 `@PreDestroy`에 두는 것이 관례다. `@Component` + `@PostConstruct`/`@PreDestroy` 조합이 `InitializingBean`/`DisposableBean` 인터페이스 구현보다 Spring 종속성이 낮아 선호된다.
- `@Bean` 메서드로 등록한 외부 라이브러리 클래스는 인터페이스를 구현하게 만들 수 없으므로 `@Bean(initMethod = "init", destroyMethod = "close")` 방식을 쓴다. `close`/`shutdown` 같은 이름의 메서드는 Spring이 자동으로 추론해 호출하기도 한다(destroyMethod 추론, 기본값 `(inferred)`).
- 흔한 장애 패턴: 생성자에서 아직 주입되지 않은 다른 Bean의 메서드를 호출하거나, `@PostConstruct` 시점에 다른 Bean의 초기화가 끝나지 않은 상태를 가정하고 로직을 짜서 발생하는 초기화 순서 의존 버그. 초기화 순서를 코드로 강제하고 싶다면 `@DependsOn`을 명시하거나, 애초에 순서 의존을 없애는 설계(지연 초기화, 이벤트 기반)로 바꾸는 게 근본 해결책이다.
- 애플리케이션 종료 시 소멸 콜백이 호출되려면 컨테이너가 정상적으로 `close()`되어야 한다. `kill -9`처럼 강제 종료하면 소멸 콜백이 스킵될 수 있으므로, 운영 환경에서는 SIGTERM 기반 그레이스풀 셧다운(graceful shutdown) 설정이 함께 필요하다.
- `ApplicationListener<ContextRefreshedEvent>`나 `SmartLifecycle`은 단순 초기화 콜백보다 더 세밀한 시작/종료 순서 제어가 필요할 때(예: 여러 컴포넌트 간 시작 순서 보장) 사용한다.
- **비동기 종료의 완료 통지**: `SmartLifecycle.stop(Runnable)`은 종료 완료 후 전달받은 callback을 실행해야 한다. 메서드만 반환하고 callback을 누락하면 컨테이너가 해당 phase의 완료를 타임아웃까지 기다릴 수 있다. 단순히 작업 취소를 요청한 시점과 실제 종료 시점을 구분하며, 오랜 작업의 재처리·복구는 종료 콜백 하나에만 의존하지 않는다.
- **너무 이른 Bean 생성**: 후처리기에 업무 서비스 빈을 직접 주입하면 자동 프록시 생성기가 등록되기 전에 서비스가 만들어져 `@Transactional` 등이 빠질 수 있다. 기동 로그의 `not eligible for getting processed by all BeanPostProcessors`를 확인하고 후처리기 의존 관계를 줄인다. 후처리기용 `@Bean`은 `static`으로 선언하되, 메서드 인자로 업무 빈을 받으면 그 빈의 조기 생성까지 막아주지는 않는다.

## 심화 Q&A

### Q. `@PostConstruct`와 생성자 내부 초기화 로직의 차이는 무엇이고, 각각 어떤 초기화에 적합한가?
생성자로 받은 의존성은 생성자 본문에서 사용할 수 있다. 필드와 setter로 주입되는 값은 생성자 뒤에 설정된다. Framework 7.1 문서에서 개별 싱글톤 초기화 메서드는 컨테이너의 생성 잠금 안에서 실행된다. `@PostConstruct`에서는 설정 검증과 객체 자체의 초기화에 집중한다. 다른 빈을 조회하거나 오래 걸리는 작업은 일반 싱글톤 초기화 이후의 `SmartInitializingSingleton`, 컨텍스트 이벤트 또는 `SmartLifecycle`로 옮기고 각 콜백이 실행되는 시점을 확인한다.

### Q. 순환 참조 상황에서 두 Bean이 서로의 `@PostConstruct`에서 상대방 메서드를 호출하면 어떤 문제가 생기는가?
Spring이 순환 참조 자체를 해결(3차 캐시를 통한 조기 참조 노출)했더라도, 그 시점에 상대 Bean은 아직 초기화 콜백이 끝나지 않은 "생성 중" 상태일 수 있다. 즉 프록시나 초기화 미완료 객체를 참조하게 되어 `NullPointerException`이나 예상과 다른 상태를 만날 수 있다. 이런 문제는 생명주기 콜백 순서를 어노테이션만으로는 강제할 수 없다는 근본적 한계를 보여주며, 설계 단계에서 상호 의존을 제거하는 것이 정답이다.

### Q. `BeanPostProcessor`의 `postProcessBeforeInitialization`과 `postProcessAfterInitialization`은 각각 언제 AOP 프록시 생성에 관여하는가?
AOP 프록시는 일반적으로 `postProcessAfterInitialization` 단계에서 생성된다. 즉 원본 Bean의 초기화(`@PostConstruct` 등)가 완전히 끝난 뒤, 그 결과물을 감싸는 프록시 객체로 교체되어 컨테이너에 등록된다. 따라서 `@PostConstruct` 내부의 `this` 참조는 프록시가 아닌 원본(target) 객체를 가리키며, 이 시점에 `this.method()`로 자기 자신의 트랜잭션/캐시 어노테이션이 붙은 메서드를 호출하면 AOP가 적용되지 않는 자기 호출(self-invocation) 문제가 발생할 수 있다.

### Q. 프로토타입 스코프 Bean의 소멸 콜백이 호출되지 않는 이유와, 그럼에도 리소스 정리가 필요하다면 어떻게 처리해야 하는가?
프로토타입 인스턴스를 받은 호출자가 자원 정리를 책임진다. 빈 정의에 설정한 여러 소멸 콜백을 적용하려면 [[Bean 스코프]]의 팩토리 `destroyBean(beanName, instance)`를 사용한다. 애플리케이션이 직접 만든 자원 소유 객체는 사용 범위에서 `close()`로 정리할 수 있다.

### Q. 초기화 콜백에서 예외가 발생하면 컨테이너 부팅에 어떤 영향을 주는가?
일반적인 eager singleton 초기화 중 콜백이 실패하면 Bean 생성 예외가 전파되어 컨텍스트 refresh가 실패한다. lazy/prototype Bean은 실제 조회 시점에 실패할 수 있다. 실패한 Bean이 초기화 도중 직접 확보한 자원은 스스로 정리하도록 작성하고, 이미 등록된 singleton의 정리와 실패한 객체 자체의 정리 책임을 구분한다. 생성·종료 실패를 포함한 자원 해제 경로를 검증한다.

### Q. `SmartLifecycle` phase와 빈 초기화 순서는 같은가?
A. phase는 lifecycle의 시작·정지 순서다. 작은 값부터 시작하고 큰 값부터 정지하며, 같은 phase 안의 상대 순서는 보장되지 않는다. `@DependsOn` 관계가 있으면 phase보다 의존 순서가 먼저 적용된다. 의존 대상의 시작 메서드를 먼저 호출하고 정지 메서드는 나중에 호출한다. Framework 7.0.9·7.1.0에서 비동기 `stop(Runnable)`은 호출이 돌아온 뒤 종료 작업이 계속될 수 있으므로 의존 대상의 정지가 앞선 콜백 완료보다 먼저 시작될 수 있다. 초기화 콜백은 별도 순서를 따르며, 자동 시작 `SmartLifecycle` 빈은 보통 컨텍스트 시작 때 생성된다.

## 관련 개념

- [[Bean 스코프]]
- [[ApplicationContext]]
- [[순환 참조 문제]]

## 참고 자료

적용 범위: Spring Framework 7.0·7.0.9의 일반적인 singleton 초기화와 종료.

- [Customizing the Nature of a Bean](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html) — Framework 7.1의 콜백 순서, 싱글톤 생성 잠금, 일반 싱글톤 초기화 이후의 실행 지점과 AOP 적용 시점.
- [Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html) — 생성자·필드 주입 시점과 순환 의존성.
- [Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html) — prototype의 소멸 관리 책임.
- [SmartLifecycle 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/SmartLifecycle.html) — phase·depends-on·정지 callback·lazy 초기화.
- [DefaultLifecycleProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/support/DefaultLifecycleProcessor.java) — 의존 순서에 따른 정지 호출과 phase 단위 콜백 대기.
- [DefaultLifecycleProcessor 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/support/DefaultLifecycleProcessor.html) — phase별 시작·정지와 종료 대기 제한.
- [Container Extension Points](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html) — 후처리기의 조기 초기화와 static·의존성 없는 등록 권고.
- [PostProcessorRegistrationDelegate 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/context/support/PostProcessorRegistrationDelegate.java) — 후처리기 단계별 등록과 조기 생성 경고.
