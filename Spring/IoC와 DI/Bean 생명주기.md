---
category: "Spring/IoC와 DI"
tags: ["spring", "bean", "lifecycle", "ioc"]
aliases: ["빈 생명주기", "Bean Lifecycle"]
updated: 2026-12-20
---

# Bean 생명주기

## 핵심 정의
빈 생명주기(bean lifecycle)는 Spring이 객체를 만들어 의존성을 주입하고 초기화한 뒤, 사용이 끝난 객체를 정리하기까지의 과정이다. **언제부터 객체를 사용할 수 있고, 누가 자원을 닫아야 할까?** 생성자에서 필드 주입 값을 읽으면 아직 값이 없고, 프로토타입 빈을 사용한 뒤 [[#프로토타입의 정리 책임|컨테이너만 닫으면 그 객체의 자원이 남을 수 있다]].

## 동작 원리 / 구조

컨테이너가 만든 빈은 같은 초기화 단계를 지나도 스코프에 따라 마지막 책임자가 달라진다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
---
flowchart TD
    accTitle: 초기화 뒤 싱글톤과 프로토타입의 정리 책임
    accDescr: 생성과 주입 뒤 초기화 메서드를 호출하고 후처리기가 프록시를 적용할 수 있다. 컨테이너가 관리 싱글톤의 소멸을 처리하는 반면, 프로토타입의 사용 후 정리는 호출자가 맡는다.
    A["생성자 호출 → 필드·setter 주입"] --> B["Aware 콜백과 초기화 전 처리<br/>@PostConstruct"]
    B --> C["초기화 메서드<br/>afterPropertiesSet → init-method"]
    C --> D["초기화 후 처리<br/>AOP 프록시 적용 가능"]
    D --> E["관리 싱글톤<br/>컨테이너가 소멸 처리"]
    D --> F["프로토타입<br/>호출자가 정리"]
```

일부 Aware 콜백과 `@PostConstruct`는 초기화 전 빈 후처리기(`BeanPostProcessor`)가 호출한다. 같은 메서드를 여러 방식으로 등록하면 한 번만 호출한다.

`Resource` 빈에 여섯 개의 서로 다른 콜백을 등록했다. `InitializingBean`과 `DisposableBean`을 구현하고 `setup()`에 `@PostConstruct`, `finish()`에 `@PreDestroy`를 붙였다. 아래 빈 정의에서 나머지 두 메서드를 지정한다.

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

싱글톤의 메서드를 호출해 작업 하나가 끝났을 때는 첫 행만 실행된 상태다. 두 번째 행은 컨텍스트가 그 싱글톤을 소멸시킬 때 실행된다.

`BeanPostProcessor`는 빈의 초기화 전후에 개입할 수 있는 확장 지점이다. Spring은 이 인터페이스와 하위 인터페이스를 구현한 후처리기로 `@Autowired` 주입을 처리하고 [[프록시 기반 AOP 동작 원리#핵심 정의|공통 동작을 실행할 AOP 프록시]]를 만든다. 후처리기를 미처 다 등록하기 전에 만든 빈은 일부 처리를 놓칠 수 있다.

Framework 7.0.9·7.1.0에서 같은 `Resource`에 `BeanNameAutoProxyCreator`로 CGLIB 프록시를 적용했다. `setup()` 안의 `this.use()`와 `getBean()`으로 받은 객체의 `use()`를 각각 한 번 호출했다.

| 확인 시점 | 관찰한 객체 |
|---|---|
| 생성자와 초기화 콜백의 `this` | 원본 `Resource` |
| 초기화 후 자동 프록시 처리 | 원본을 받아 CGLIB 프록시 반환 |
| `getBean()` 반환 | 후처리기가 반환한 같은 프록시 |

`use()` 본문은 두 호출 모두 원본 객체에서 실행됐다. 어드바이스 호출은 `setup()` 안에서 0회, `getBean()`으로 받은 프록시에서 1회였다.

### 프로토타입의 정리 책임

[[Bean 스코프#같은 보고서 작업에서 몇 개의 객체를 쓰는가?|보고서 생성기]]를 한 번 조회해 사용한 뒤 정리해 보자. 프록시 없는 프로토타입에 서로 다른 두 가지 정리 작업이 있다. `ReportGenerator` 클래스의 `finish()`에 `@PreDestroy`를 붙였고, 설정 클래스에서 `release()`를 소멸 메서드로 지정했다.

```java
@Bean(destroyMethod = "release")
@Scope("prototype")
ReportGenerator reportGenerator() {
    return new ReportGenerator();
}
```

아래는 초기화한 `AnnotationConfigApplicationContext context`에서 실행하는 작업이다. 보고서 생성에 실패해도 `finally`에서 두 정리 작업을 호출한다.

```java
var factory = context.getBeanFactory();
var generator = context.getBean(ReportGenerator.class);
try {
    generator.prepare("PDF");
    generator.generate();
} finally {
    factory.destroyBean("reportGenerator", generator);
}
```

같은 설정에서 새 생성기를 하나씩 얻어 `finally`만 바꿨다. Spring Framework 7.1.0·7.1.1에서 관찰한 결과다.

| 정리 방법 | 실행된 메서드 |
|---|---|
| 생략하고 컨텍스트만 닫기 | 없음 |
| 직접 `release()` 호출 | `release()` |
| 팩토리에 객체만 전달 | `finish()` |
| 팩토리에 빈 이름과 객체 전달 | `finish()` → `release()` |

`factory.destroyBean(generator)`는 후처리기를 통해 객체의 `@PreDestroy`를 실행한다. 이름까지 넘기면 팩토리가 **빈 정의**를 찾아 거기에 지정한 `release()`도 실행한다. 같은 설정에서 하나 더 조회해 둔 생성기는 컨텍스트를 닫아도 어느 메서드도 실행되지 않았다.

## 실무 관점

### 외부에서 관리하는 자원도 자동으로 닫힐까?

외부 라이브러리 객체를 `@Bean`으로 등록하면 Spring이 인자가 없는 공개 `close()`나 `shutdown()`을 소멸 메서드로 추론할 수 있다. 이 동작은 자원을 실제로 누가 열었는지와 무관하다.

Framework 7.1.1에서 `AutoCloseable`을 구현한 싱글톤 `Client`에 별도 `@PreDestroy stop()`을 두고 컨텍스트를 닫았다. 빈을 등록하는 메서드의 선언만 바꾼 결과다.

| 빈 선언 | 종료 때 호출한 메서드 |
|---|---|
| `@Bean` | `stop()` → `close()` |
| `@Bean(destroyMethod = "")` | `stop()` |

빈 문자열은 소멸 메서드 **추론**을 끈다. 컨테이너 밖에서 관리하는 자원이라면 다른 소멸 콜백이 그 자원을 함께 닫지 않는지도 확인한다.

### 초기화와 종료 순서를 정할 때

- **초기화 순서에 의존하는 코드** — 생성자에서 필드 주입 값에 접근하면 아직 값이 들어오지 않았다. `@PostConstruct`가 다른 빈의 준비까지 요구하면 의존 관계를 드러낸다. 생성·초기화 순서를 정해야 하면 `@DependsOn`으로 표현하고, 나중에 실행해도 되는 작업은 지연 호출이나 이벤트로 옮긴다.
- 정상 종료 시에는 컨테이너가 소멸 콜백을 실행한다. `kill -9`로 강제 종료하면 이 절차를 거칠 수 없으므로 진행 중인 작업의 복구를 종료 콜백에만 맡기지 않는다.
- 컨텍스트 갱신이 끝난 뒤 작업하려면 `ApplicationListener`로 `ContextRefreshedEvent`를 받는다. 여러 컴포넌트의 시작·종료 순서까지 지정하려면 `SmartLifecycle`의 phase를 사용한다.
- `SmartLifecycle.stop(Runnable)`은 정지 작업이 **끝난 뒤** 전달받은 콜백을 실행한다. `stop()`이 반환돼도 콜백을 누락하면 컨테이너가 해당 단계의 대기 한도까지 기다릴 수 있다.

### 기동 경고만으로 트랜잭션 프록시 누락을 알 수 있을까?

`not eligible for getting processed by all BeanPostProcessors`는 빈이 모든 후처리기의 등록을 기다리지 않고 먼저 생성됐다는 경고다. **어떤 후처리기가 이미 등록돼 있었는지**에 따라 트랜잭션은 동작할 수도 있다.

Framework 7.1.1의 `@EnableTransactionManagement` 구성에서 보고서 서비스의 `write()`에 `@Transactional`을 붙였다. 후처리기는 모두 `static @Bean` 메서드로 만들었다. 서비스에 대한 경고와 기동 후 외부에서 호출한 `write()`의 트랜잭션 상태를 비교했다.

| 후처리기에서 서비스를 얻는 시점 | 경고 | 트랜잭션 |
|---|---|---|
| 우선 등록 중에 직접 주입 | 있음 | 없음 |
| 우선 등록 중에 공급자를 즉시 호출 | 있음 | 없음 |
| 기동 뒤에 공급자 호출 | 없음 | 활성 |
| 순서를 지정하지 않은 후처리기에 직접 주입 | 있음 | 활성 |

앞의 세 후처리기는 우선 등록을 요청하는 `PriorityOrdered`를 구현했다. 이 단계에서 서비스를 만들면 자동 프록시 생성기가 아직 등록되지 않았다. 공급자(`ObjectProvider`)로 받아도 곧바로 `getObject()`를 부르면 생성 시점은 같다.

마지막 경우에는 자동 프록시 생성기가 먼저 등록돼 보고서 서비스에 프록시가 적용됐다. 후처리기에서 업무 빈 의존성을 줄이고, 경고가 보이면 해당 빈이 실제로 프록시인지와 메서드 안에서 트랜잭션이 시작됐는지를 확인한다.

### 종료 콜백이 늦으면 자원은 언제 닫힐까?

`ReportWorker`(phase 10)가 보고서를 기록하는 `ReportSink`(phase 0)를 사용한다. Framework 7.1.0에서 단계별 대기 한도를 300ms로 두고 컨텍스트를 닫았다. 두 경우 모두 `ContextClosedEvent`가 먼저 발행됐고, 이어 워커의 `stop(Runnable)`이 호출됐다. 워커가 완료를 통지하는 시점만 바꿨다.

| 워커의 완료 통지 | 그 뒤 관찰한 순서 |
|---|---|
| 한도 안에 통지 | 워커 작업 종료 → `ReportSink.stop()` → 두 빈의 소멸 콜백 |
| 컨텍스트가 닫힌 뒤 통지 | 대기 한도 경과 → `ReportSink.stop()` → 두 빈의 소멸 콜백 → 워커 작업 종료 |

두 빈의 `@PreDestroy`는 의존하는 워커에서 먼저, `ReportSink`에서 나중에 실행됐다. 둘째 경우에는 늦게 끝난 워커가 이미 닫힌 `ReportSink`를 관찰했다. 종료 로그를 볼 때는 이벤트 발행, 정지 요청, 작업 완료 통지를 각각 확인한다.

## 심화 Q&A

### Q. 초기화는 생성자에서 할까, `@PostConstruct`에서 할까?
생성자 인자만으로 준비할 수 있으면 생성자에서 처리한다. 필드나 setter로 주입한 값까지 필요하면 주입이 끝난 뒤 실행되는 `@PostConstruct`를 쓴다.

Framework 7.1에서 개별 싱글톤의 초기화 메서드는 생성 잠금 안에서 실행된다. 여기서는 설정 검증과 객체 자체의 초기화에 집중한다. 다른 빈을 조회하거나 오래 걸리는 작업은 일반 싱글톤 준비 뒤에 호출되는 `SmartInitializingSingleton`이나 컨텍스트 이벤트, [[#Q. `SmartLifecycle` phase와 빈 초기화 순서는 같은가?|컴포넌트 시작 단계]]로 옮긴다.

### Q. 서로 참조하는 빈이 초기화 중에 상대를 호출해도 될까?
A의 필드를 채우는 중 B를 만들면, B의 초기화 콜백은 A의 `@PostConstruct`보다 먼저 실행될 수 있다. B가 A의 준비된 자원을 사용한다고 가정하면 필드 주입은 성공해도 실제 작업에서 실패한다. [[순환 참조 문제#조기 프록시로 호출한 대상의 상태|초기화 중 두 빈의 상태]]를 보면 A가 완성되는 시점과 B에 참조가 전달되는 시점을 구분할 수 있다.

### Q. 빈의 초기화 콜백에서도 AOP 프록시를 거칠까?
앞의 `Resource.setup()`에서 부른 `this.use()`는 프록시를 거치지 않고 원본 객체에서 실행됐다. 일반적인 자동 프록시 생성기는 초기화가 끝난 뒤 `postProcessAfterInitialization()`에서 프록시를 반환한다. 그 호출에 트랜잭션이나 캐시가 필요하면 초기화 뒤 다른 빈이 주입받은 프록시로 호출하도록 경계를 정한다.

### Q. 초기화에 실패한 빈의 소멸 콜백도 실행될까?
초기화를 마치지 못한 빈에는 소멸 콜백이 아직 등록되지 않았다. 즉시 생성할 싱글톤이 이 단계에서 실패하면 컨텍스트 갱신(`refresh`)도 실패하면서 이미 준비된 싱글톤을 정리한다.

Framework 7.1.1에서 `ReportWorker`가 생성자로 `ReportSink`를 받는다. 두 빈에 모두 `@PreDestroy`를 두고 워커의 `@PostConstruct`에서 예외를 던졌다.

```text
ReportSink 초기화 완료
  → ReportWorker 초기화 실패
  → ReportSink 소멸 콜백 실행
  → 호출자에 BeanCreationException
```

완성된 `ReportSink`와 달리 워커의 소멸 콜백은 실행되지 않았다. 워커가 초기화 도중 직접 연 자원은 예외가 난 경로에서 닫아야 한다.

워커만 지연 생성으로 바꾸고 다른 빈이 워커를 요구하지 않게 하자 `refresh()`는 성공했다. 첫 `getBean()`에서 같은 예외가 났지만 `ReportSink`는 그때도 살아 있었다. 이 경우 `ReportSink`의 소멸 콜백은 나중에 컨텍스트를 닫을 때 실행됐다.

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

- [Bean 스코프](Bean%20스코프.md) — 보고서 작업에서 프로바이더 조회 횟수와 스코프 프록시가 정리할 객체 수를 어떻게 바꾸는지 확인한다.
- [ApplicationContext](ApplicationContext.md)
- [순환 참조 문제](순환%20참조%20문제.md)

## 참고 자료

Spring Framework 7.0.9·7.1.0·7.1.1의 기본 컨텍스트에서 싱글톤의 초기화부터 시작·소멸까지 다룬다.

### 빈 생성과 후처리기 등록

- [Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html) — 생성자·필드 주입 시점과 순환 의존성.
- [빈 생성 순서](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractAutowireCapableBeanFactory.java#L585-L635) · [컨텍스트 갱신 실패 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/support/AbstractApplicationContext.java#L617-L641) — Framework 7.1.1의 초기화 후 소멸 콜백 등록과 이미 생성한 싱글톤 정리.
- [Customizing the Nature of a Bean](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html) — Framework 7.1의 콜백 순서, 싱글톤 생성 잠금, 일반 싱글톤 초기화 이후의 실행 지점과 AOP 적용 시점.
- [Container Extension Points](https://docs.spring.io/spring-framework/reference/core/beans/factory-extension.html) — 후처리기의 조기 초기화와 static·의존성 없는 등록 권고.
- [PostProcessorRegistrationDelegate 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/support/PostProcessorRegistrationDelegate.java) — 후처리기 단계별 등록과 조기 생성 경고.

### 자원 정리와 종료 순서

- [Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html) · [ConfigurableBeanFactory 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/config/ConfigurableBeanFactory.java) — 프로토타입의 정리 책임과 이름·실제 인스턴스를 받는 `destroyBean`.
- [객체만 받는 호출](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractAutowireCapableBeanFactory.java#L438-L441) · [빈 정의를 찾는 호출](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractBeanFactory.java#L1227-L1242) · [소멸 처리기](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/support/DisposableBeanAdapter.java#L97-L161) — Framework 7.1.1의 `destroyBean` 두 오버로드와 소멸 메서드 선택.
- [Framework `Bean.destroyMethod`](https://docs.spring.io/spring-framework/docs/7.1.1/javadoc-api/org/springframework/context/annotation/Bean.html#destroyMethod()) — 종료 메서드 자동 추론과 빈 문자열 옵션.
- [SmartLifecycle 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/SmartLifecycle.html) — phase·depends-on·정지 callback·lazy 초기화.
- [DefaultLifecycleProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/context/support/DefaultLifecycleProcessor.java) — 지연 초기화된 `SmartLifecycle` 탐색, 자동 시작 조건, phase별 정지 콜백 대기와 한도 경과 뒤 처리.
- [DefaultLifecycleProcessor 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/context/support/DefaultLifecycleProcessor.html) — phase별 시작·정지와 종료 대기 제한.
