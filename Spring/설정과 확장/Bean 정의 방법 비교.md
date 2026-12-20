---
category: "Spring/설정과 확장"
tags: ["spring", "bean", "configuration", "beandefinition"]
aliases: ["BeanDefinition", "빈 정의"]
updated: 2026-12-20
---

# Bean 정의 방법 비교

## 핵심 정의
빈 정의(`BeanDefinition`)는 Spring이 어떤 빈을 어떻게 만들지 `BeanFactory`에 전달하는 메타데이터다. XML의 `<bean>`, `@Component`를 찾는 컴포넌트 스캔(component scan), `@Configuration`의 `@Bean` 메서드는 각각 다른 입력에서 이 정의를 만든다.

예를 들어 `JdbcTemplate`을 만들려면 연결에 쓸 `DataSource`가 필요하다. `@Bean` 메서드에 조립 방법을 적으면 Spring은 이를 빈 정의로 등록하고 객체가 필요할 때 메서드를 호출한다. 메서드 안에서 `dataSource()`를 직접 호출하면 [[#`@Configuration`의 full mode와 lite mode|설정에 따라 기존 빈을 받거나 새 객체를 만든다]].

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 빈 정의를 등록한 뒤 객체를 만드는 시점
    accDescr: XML·스캔·Bean 메서드 등의 입력은 빈 정의로 등록된다. 일반 싱글톤은 기동 중에, 지연 싱글톤이나 프로토타입은 의존성을 해석하거나 조회하는 시점에 만들어질 수 있다.
    A["XML · 스캔<br/>@Bean"] --> F["빈 정의 등록"]
    B["정의 후처리기<br/>함수형 등록"] --> F
    F -->|일반 싱글톤| G["기동 중 생성"]
    F -->|지연 · 프로토타입| H["필요할 때 생성<br/>재사용은 스코프에 따름"]
```

| 정의 방식 | 컨테이너에 등록하는 시점 |
|---|---|
| XML | 설정 파일을 읽을 때 |
| 컴포넌트 스캔 | 클래스패스에서 후보를 찾을 때 |
| `@Bean` | 설정 클래스와 조립 코드를 해석할 때 |
| 정의 후처리기 | 빈 팩토리 후처리 단계 |
| 함수형 등록 | 컨텍스트 구성 코드가 공급 함수를 등록할 때 |

기존 XML은 프로파일로 나눌 수 있다. 스캔 대상과 `@Bean`에는 `@Conditional` 또는 `@Profile`로 조건을 둔다. 후처리기나 함수형 등록에서는 등록 코드가 조건을 판정한다. 직접 수정할 수 없는 외부 클래스의 조립 방법은 `@Bean`으로 표현할 수 있다.

위에서 정의를 등록하는 단계와 실제 객체를 만드는 단계가 나뉜다. 지연 싱글톤도 다른 일반 싱글톤의 필수 의존성이라면 그 빈을 생성하는 동안 함께 만들어진다.

표의 정의 후처리기는 `BeanDefinitionRegistryPostProcessor`다. 특정 설정을 가져올 때만 정의를 추가하는 `ImportBeanDefinitionRegistrar`와는 [[#Q. 기능별 빈 추가와 전체 정의 후처리는 어떻게 다른가?|컨테이너가 건네는 정보]]가 다르다.

### `@Configuration`의 full mode와 lite mode

기본 설정인 `@Configuration(proxyBeanMethods = true)`를 전체 모드(full mode)라고 한다. Spring이 CGLIB로 설정 클래스의 하위 클래스를 만든다. 이 클래스는 아래 `jdbcTemplate()`에서 `dataSource()`를 직접 호출해도 컨테이너를 거쳐 해당 스코프의 빈을 받게 한다.

```java
@Configuration // proxyBeanMethods 기본값 true
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new DriverManagerDataSource("jdbc:h2:mem:orders");
    }

    @Bean
    public JdbcTemplate jdbcTemplate() {
        return new JdbcTemplate(dataSource());
    }
}
```

`proxyBeanMethods = false`인 경량 모드(lite mode)에서는 직접 호출을 가로채지 않는다. Framework 7.1.0·7.1.1에서 `dataSource()` 본문 실행 횟수와 컨테이너의 `DataSource` 빈이 `JdbcTemplate.getDataSource()`와 같은 객체인지 확인했다.

| 설정과 연결 방식 | 본문 호출 | 같은 객체 |
|---|---:|---|
| full, 메서드 직접 호출 | 1회 | 예 |
| lite, 메서드 직접 호출 | 2회 | 아니요 |
| lite, 파라미터 주입 | 1회 | 예 |

경량 모드에서 직접 호출하면 등록한 데이터소스 외에 하나가 더 생긴다. 메서드가 연결 풀을 만드는 코드라면 두 풀로 갈라질 수 있다. **`jdbcTemplate()`만** 다음과 같이 바꾸면 두 모드 모두 등록된 빈을 받는다.

```java
@Bean
public JdbcTemplate jdbcTemplate(DataSource dataSource) {
    return new JdbcTemplate(dataSource);
}
```

### 함수형 빈 등록

Spring 5부터 `GenericApplicationContext.registerBean(...)`에 빈을 만들 함수도 전달할 수 있다. 앞의 `DataSource`를 이 방식으로 등록하면 언제 객체가 생길까? Spring Context와 JDBC가 있는 `main()`에서 확인한다.

```java
try (var ctx = new GenericApplicationContext()) {
    ctx.registerBean("db", DataSource.class,
        () -> new DriverManagerDataSource("jdbc:h2:mem:orders"));
    System.out.println(ctx.containsBeanDefinition("db"));
    System.out.println(ctx.getBeanFactory().containsSingleton("db"));
    ctx.refresh();
    System.out.println(ctx.getBeanFactory().containsSingleton("db"));
}
```

Framework 7.1.1에서 출력은 `true → false → true`였다. 등록 직후에는 `db` 정의만 있고, `refresh()`가 기본 싱글톤을 만들면서 공급 함수를 호출했다.

## 실무 관점

- 직접 작성한 서비스는 `@Service` 등으로 스캔할 수 있다. 외부 클래스의 생성자에 무엇을 넘길지 지정해야 할 때는 `@Bean`을 사용한다.
- 스캔 범위가 넓어 의도하지 않은 빈이 등록된다면 `@ComponentScan`의 대상 패키지를 좁히거나 `@Import`로 필요한 설정을 지정한다.
- 구현 타입으로 빈을 찾아야 하면 `@Bean`의 선언 반환 타입을 확인한다. [[자동 구성 원리#Q. 같은 구현체를 반환해도 기본 빈이 등록될 수 있을까?|사용자 빈이 생성되기 전후의 후보 목록]]에서 같은 팩토리가 만든 객체를 언제 찾을 수 있는지 비교한다.
- `BeanDefinitionRegistryPostProcessor`는 일반 빈을 만들기 전에 동작한다. 이때 다른 빈을 먼저 생성하지 않고 정의만 조정한다.

### 빈 후보를 고르기 전에 스캔이 멈춘 경우

컴포넌트 스캔은 클래스 파일에서 메타데이터를 읽어 후보를 고른다. Framework 7.1.1을 JDK 25와 27에서 실행하면 이 과정에 JDK의 클래스 파일 API(Class-File API)를 쓴다.

나머지 코드는 Java 25로 컴파일하고 스캔 패키지에 빈으로 등록하지 않을 `Extra.class`를 하나 넣었다. JDK 27의 `javac`로 이 파일만 다시 만들며 결과를 비교했다.

| `Extra` 빌드 옵션 | JDK 25 실행 | JDK 27 실행 |
|---|---|---|
| `--release 27` | 스캔 실패 | 기동 |
| `--release 25` | 기동 | 기동 |

첫 행에서 JDK 25는 `BeanDefinitionStoreException`을 냈다. 원인 메시지는 `Unsupported class file version: 71`이었다. 예외에 적힌 파일이 [[클래스 파일 구조와 바이트코드#배포 호환성은 클래스 버전과 API를 함께 확인한다|실행 JDK가 읽을 수 있는 버전]]인지 확인한다. 빌드 대상 버전을 바꿨다면 이전 출력 디렉터리에 남은 파일도 살핀다.

## 심화 Q&A

### Q. 언제 `proxyBeanMethods = false`를 선택할까?
다른 `@Bean` 메서드를 직접 호출할 필요가 없고 위처럼 파라미터로 의존성을 받을 때 `false`를 쓸 수 있다. 그러면 해당 설정 클래스의 CGLIB 서브클래스 생성을 생략한다. 실제 기동 시간 차이는 같은 빈 구성으로 측정한다. 두 설정에서 풀을 각각 몇 개 만들었는지 먼저 확인해야 같은 일을 비교할 수 있다.

### Q. 같은 타입의 빈 두 개는 등록할 때 충돌할까?
이름이 다르면 타입이 같아도 여러 빈을 등록할 수 있다. 이름까지 같으면 등록 경로에 따라 스캔 충돌 예외나 `BeanDefinitionOverrideException`이 발생할 수 있다. Boot는 기본적으로 빈 정의 덮어쓰기를 허용하지 않는다.

설정 클래스 자신도 빈이다. Framework 7.1.1에서 `Tx`라는 설정 클래스의 `@Bean` 메서드를 `tx()`로 두자 두 빈의 기본 이름이 `tx`로 겹쳤다. 컨텍스트는 등록 중 `BeanDefinitionStoreException`으로 실패했다. 메서드 이름을 `transactionManager()`로 바꾸자 기동했다. 이 충돌은 주입할 후보를 정하기 전에 발생하므로 `@Primary`로 풀 수 없다.

Framework 7.0.9·7.1.0에서 단일 빈을 주입할 때는 `@Qualifier`로 후보를 좁힌다. 유일한 `@Primary`가 있으면 그 빈을, 없으면 유일하게 남은 정규 후보(`@Fallback`이 아닌 빈)를 선택할 수 있다. Java 파라미터 이름으로 일치시키려면 `-parameters`가 필요하다. 하나를 고를 수 없으면 `NoUniqueBeanDefinitionException`이 발생한다.

`@Bean(defaultCandidate = false)`를 지정한 빈은 한정자로 선택할 수 있다. [[자동 구성 원리#사용자 빈이 자동 기본 빈의 등록에 미치는 영향|같은 Worker의 등록과 주입 비교]]에서 `@Fallback`을 붙인 경우에는 `customWorker`만 등록됐고, 기본 후보에서 제외한 경우에는 두 빈이 등록돼 한정자에 따라 선택할 빈이 달라졌다.

`List<T>`는 조건에 맞는 `@Primary`·`@Fallback` 빈을 함께 담으며 `@Order`로 순서를 정한다.

### Q. XML 설정을 일부만 Java로 옮길 수 있을까?
기존 XML의 일부만 Java 설정으로 옮길 때는 `@ImportResource`로 남은 XML을 읽을 수 있다. 이때 이미 옮긴 빈이 XML에도 남아 있는지 확인한다.

### Q. 기능별 빈 추가와 전체 정의 후처리는 어떻게 다른가?
라이브러리 사용자가 `@EnableReports`를 붙인 경우에만 리포트 빈을 추가하고 싶다면 그 애노테이션에서 `@Import`로 `ImportBeanDefinitionRegistrar`를 연결한다. 등록의 출발점은 기능을 켠 설정 클래스다.

빈을 만들기 전에 컨테이너의 기존 정의를 찾아 수정하거나 여러 정의를 더 등록해야 한다면 `BeanDefinitionRegistryPostProcessor`가 그 목록을 받는다. 어느 설정이 자신을 import했는지와 독립적으로 전체 레지스트리를 다루는 단계다.

### Q. 일반 기동에 성공한 `db` 빈이 AOT에서 실패할 수 있을까?
Framework 7.1.1에서 람다로 등록한 `db` 빈은 일반 기동에 성공했지만 AOT 코드 생성에서 실패했다. 앞의 데이터소스를 만드는 코드를 `make()`로 옮겼다. 한 컨텍스트에는 `registerBean("db", DataSource.class, () -> make())`를 쓰고, 다른 컨텍스트에는 `@Bean DataSource db() { return make(); }`를 선언했다.

| 등록 방식 | 일반 기동의 `make()` 호출 | AOT 코드 생성 |
|---|---:|---|
| 람다로 공급 함수 전달 | 1회 | 실패 |
| `@Bean` 메서드 | 1회 | 성공 |

두 경우 모두 Spring의 사전 처리(Ahead-of-Time, AOT) 단계에서는 `make()`를 호출하지 않았다. 이때 Spring은 필요한 인프라 빈을 준비하고, 빌드 시점의 빈 정의로부터 실행 시 쓸 생성·주입 코드를 만든다. 기본 생성기는 위 람다를 처리하지 못해 `AotBeanProcessingException`을 냈다.

이 오류는 네이티브 이미지 빌드에 들어가기 전에 발생한다. [[Spring AOT와 네이티브 이미지#실행 파일에서 실제로 읽힌 리소스|실행 파일에 리소스를 포함하는 힌트]]를 추가해도 빈 등록 코드를 만들 수 없는 문제는 남는다.

### Q. XML과 자바 설정에 흩어진 `Worker` 빈은 어디서 왔을까?
기동한 컨텍스트에서 타입에 맞는 이름을 찾고 각 정의의 리소스와 팩토리 메서드를 확인한다. 다음은 Framework 7.1.1의 `AnnotationConfigApplicationContext ctx`에서 빈 세 개를 찾는 코드다.

```java
var factory = ctx.getBeanFactory();
for (String name : ctx.getBeanNamesForType(Worker.class)) {
    var def = factory.getBeanDefinition(name);
    System.out.println(name);
    System.out.println(def.getResourceDescription());
    System.out.println(def.getFactoryMethodName());
}
```

여기서는 파일 경로와 바깥 클래스 이름을 생략했다. 이 예제의 `Config`는 `@ImportResource`로 XML을 함께 읽는다.

| 빈 이름 | 등록한 곳 |
|---|---|
| `scannedWorker` | 스캔한 `Scanned.class` |
| `manualWorker` | `Config`의 `manualWorker()` |
| `oldWorker` | `old.xml` |

이 중 팩토리 메서드 이름이 찍힌 빈은 `manualWorker` 하나다. 나머지 두 빈에서는 `null`이 나왔다. 여기서 `ctx.getBean(Worker.class)`를 호출하면 우선순위가 같은 세 후보 중 하나를 고르지 못한다. 설정을 옮기는 중이었다면 `old.xml`과 `Config`에서 같은 역할을 두 번 선언했는지 대조한다. 용도가 다르면 주입 지점에서 한정자로 구분한다.

## 관련 개념

- [Bean 생명주기](../IoC와%20DI/Bean%20생명주기.md)
- [Bean 스코프](../IoC와%20DI/Bean%20스코프.md)
- [자동 구성 원리](../Spring%20Boot%20내부%20동작/자동%20구성%20원리.md)
- [Conditional과 조건부 빈](Conditional과%20조건부%20빈.md) — 같은 빈 정의라도 어떤 프로파일과 설정값을 읽어야 등록되는지 살펴본다.

## 참고 자료

Spring Framework 7.0.9·7.1.0·7.1.1에서 빈을 정의하고 주입 후보를 고르는 과정과 Spring AOT 처리를 다룬다.

### 빈 등록과 설정 클래스 처리

- [Java 설정 기본 개념](https://docs.spring.io/spring-framework/reference/core/beans/java/basic-concepts.html) — full/lite 구성과 직접 호출.
- [Framework 7.0.9의 @Bean 고정 문서](https://github.com/spring-projects/spring-framework/blob/v7.0.9/framework-docs/modules/ROOT/pages/core/beans/java/bean-annotation.adoc) — @Bean 선언 반환형과 생성 전 타입 예측의 경계.
- [ConfigurationClassBeanDefinitionReader 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/annotation/ConfigurationClassBeanDefinitionReader.java#L215-L227) — 설정 클래스와 `@Bean` 메서드의 이름 충돌.
- [GenericApplicationContext 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/context/support/GenericApplicationContext.java) — `registerBean()`에서 공급 함수를 빈 정의에 보관하는 동작.
- [BeanDefinition 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/config/BeanDefinition.java) — 정의를 읽어 온 리소스와 팩토리 메서드 이름.
- [메타데이터 판독기 선택](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java24/org/springframework/core/type/classreading/MetadataReaderFactoryDelegate.java#L22-L28) · [클래스 파일 해석](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-core/src/main/java24/org/springframework/core/type/classreading/ClassFileMetadataReader.java#L34-L42) — Framework 7.1.1의 Java 24 이상 전용 구현과 [Java 27 클래스 파일 버전](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/classfile/ClassFile.html#JAVA_27_VERSION).

### 빈 생성과 주입 후보 선택

- [Lazy-initialized Beans](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-lazy-init.html) — 일반 싱글톤이 요구하는 지연 빈의 생성 시점.
- [Primary and Fallback 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/annotation-config/autowired-primary.adoc) — 단일 주입의 `@Primary`·`@Fallback` 선택.
- [Autowired Qualifiers 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/annotation-config/autowired-qualifiers.adoc) — 후보 범위와 이름 매칭 및 Java 파라미터 이름 조건.
- [Autowired 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/framework-docs/modules/ROOT/pages/core/beans/annotation-config/autowired.adoc) — 목록 주입과 `@Order`.

### AOT와 자동 구성

- [AOT 컨텍스트 준비](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/context/aot/ApplicationContextAotGenerator.java#L40-L53) · [빈 등록 코드 생성기](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-beans/src/main/java/org/springframework/beans/factory/aot/DefaultBeanRegistrationCodeFragments.java#L68-L74) — Framework 7.1.1의 사전 처리와 공급 함수 검사.
- [Spring AOT](https://docs.spring.io/spring-framework/reference/core/aot.html) — 빈 정의 처리·조건 고정·생성 코드와 힌트.
- [사용자 자동 구성](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html) — 자동 구성의 빈 조건과 사용자 설정.
