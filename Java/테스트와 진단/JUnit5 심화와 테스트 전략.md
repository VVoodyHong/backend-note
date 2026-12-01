---
category: "Java/테스트와 진단"
tags: ["java", "junit5", "jupiter", "테스트전략", "확장모델"]
updated: 2026-12-01
---

# JUnit5 심화와 테스트 전략

## 핵심 정의
Gradle에서 `@Test` 메서드를 돌리면 JUnit Platform이 등록된 엔진에 테스트 탐색·실행을 맡긴다. **Jupiter**는 JUnit 5 테스트를 작성하는 모델과 실행 엔진을 제공한다. 기존 JUnit 3·4 테스트를 같은 실행에서 다루는 호환 엔진은 **Vintage**다.

Jupiter는 클래스마다 runner를 하나 고르던 JUnit 4의 `@RunWith`와 달리 여러 확장(Extension)을 조합할 수 있다. 예를 들어 같은 테스트에서 목 객체 초기화와 Spring 컨텍스트 관리를 맡길 수 있다.

## 동작 원리 / 구조

### 아키텍처
```mermaid
graph TD
    accTitle: 빌드 도구에서 실행한 테스트가 Jupiter와 Vintage로 전달되는 경로
    accDescr: IDE나 빌드 도구가 Launcher를 호출하면 JUnit Platform이 엔진에 테스트 발견과 실행을 맡긴다. Jupiter는 Jupiter 테스트를, Vintage는 JUnit 3·4 테스트를 실행한다.
    L["테스트 실행 요청 · Launcher"] --> P["JUnit Platform"]
    P --> J[Jupiter Engine]
    P --> V[Vintage Engine]
    J --> E1["Jupiter 테스트"]
    V --> E2["레거시 JUnit 3/4 테스트"]
    IDE[IDE/Gradle/Maven] --> L
```
IDE나 빌드 도구는 Launcher API 하나만 알면 되고, Platform이 등록된 엔진(Jupiter, Vintage, 혹은 Spock 같은 서드파티 엔진)에 실행을 위임한다. 덕분에 하나의 빌드에서 JUnit 4/5 테스트를 동시에 돌릴 수 있다(마이그레이션 과도기 지원).

### 확장 모델(Extension Model)
`@ExtendWith`로 등록하는 `Extension`은 목적별 인터페이스로 세분화되어 있다.

| 확장 API | 언제 무엇을 하는가 |
|---|---|
| `BeforeAllCallback` | 클래스 시작 전 공유 자원 열기 |
| `AfterAllCallback` | 클래스 종료 뒤 자원 닫기 |
| `BeforeEachCallback` | 개별 테스트 호출 전 상태 준비 |
| `AfterEachCallback` | 호출 뒤 상태 정리 |
| `ParameterResolver` | 생성자·메서드 인자의 값 공급 |
| `TestInstancePostProcessor` | 인스턴스 생성 뒤 필드 주입 등 처리 |
| `ExecutionCondition` | 테스트·컨테이너 실행 여부 판단 |

아래의 동적 테스트 예제에서는 준비·정리 콜백이 팩토리 호출을 감싼다. 팩토리가 반환한 개별 테스트마다 다시 호출되지는 않는다.

클래스/메서드의 `@ExtendWith` 목록 순서와 상속 규칙에 따라 확장이 등록되며, `@RegisterExtension` 필드로 프로그래밍 방식 등록도 가능하다. Spring의 `SpringExtension`, Testcontainers의 `@Testcontainers` 지원도 이 모델 위에 구현되어 있다.

### 테스트 생명주기(Lifecycle)
```java
@TestInstance(TestInstance.Lifecycle.PER_METHOD)
class OrderServiceTest {
    int calls;

    @ParameterizedTest
    @ValueSource(strings = {"A", "B"})
    void eachRequestStartsFresh(String id) {
        assertEquals(1, ++calls, id);
    }
}
```

Jupiter 기본 설정에서는 A와 B가 각각 새 테스트 인스턴스를 받는다. 두 호출 모두 자기 필드에서 0을 읽고 이를 1로 늘려 통과한다. 순차 실행에서 애노테이션만 `PER_CLASS`로 바꾸면 같은 인스턴스를 써서 두 번째 호출은 2를 읽고 실패한다. `@BeforeEach`에서 `calls = 0`으로 초기화하면 다시 둘 다 통과한다.

`PER_CLASS`에서는 `@BeforeAll`을 인스턴스 메서드로 선언할 수 있다. `PER_METHOD`로 바꿔도 static 필드나 외부 DB까지 격리되지는 않는다. 테스트 인스턴스를 새로 만들었는데 감사 행이 남는다면, [[Spring 테스트 트랜잭션과 커밋 검증#테스트와 서비스가 공유하는 경계|서비스가 참여한 트랜잭션]]까지 확인한다.

### 파라미터화·동적 테스트
```java
@ParameterizedTest
@CsvSource({"1,2,3", "10,20,30"})
void sum(int a, int b, int expected) {
    assertEquals(expected, a + b);
}

@TestFactory
Stream<DynamicTest> dynamicPricingTests() {
    return Stream.of(100, 200, 300)
        .map(p -> DynamicTest.dynamicTest("price=" + p, () -> assertTrue(p > 0)));
}
```
`@ParameterizedTest`도 `@MethodSource`·`@ArgumentsSource` 등으로 런타임에 입력을 생성한다. 차이는 파라미터화 테스트가 같은 테스트 메서드를 인자별로 호출하는 반면 `@TestFactory`는 실행할 테스트 자체를 동적으로 만든다는 점이다. 위 예제에서 실행이 정상적으로 끝났다면 각 방식의 생명주기 호출 횟수는 다음과 같다.

| 사례 | 테스트 실행 | 준비·정리 호출 |
|---|---:|---|
| `sum()`에 CSV 2행 | 2회 | 각 행을 감싸므로 각각 2회 |
| 팩토리가 동적 테스트 3개 생성 | 3회 | 팩토리 호출을 감싸므로 각각 1회 |

## 실무 관점
- `PER_CLASS`는 테스트 인스턴스를 공유하며, `@BeforeEach`의 초기화를 자동으로 1회로 바꾸지는 않는다. 공통 초기화는 `@BeforeAll` 등 실제 자원 생명주기에 맞는 경계로 옮긴다. Testcontainers 2.0.5의 Jupiter 확장은 static `@Container`를 클래스 단위로 공유하고 인스턴스 필드는 테스트 메서드마다 시작·종료하므로, PER_CLASS만 바꿔 기동 횟수가 줄어든다고 가정하지 않는다. 공유된 가변 필드는 테스트 오염을 만들 수 있으므로 자원 공유와 테스트 상태 격리를 구분한다.
- `@Tag("unit")`, `@Tag("integration")`로 태깅해 Maven Surefire의 `groups` 설정(예: `-Dgroups=unit`)이나 Gradle `useJUnitPlatform { includeTags("unit") }`로 필터링하면, 빠른 단위 테스트와 느린 통합 테스트를 파이프라인 단계별로 분리할 수 있다.
- 병렬 기능을 켜고 실행 모드를 `CONCURRENT`로 지정해야 테스트가 동시에 실행될 수 있다. 기본 모드는 `same_thread`다. `PER_CLASS`나 `MethodOrderer`를 쓴 클래스에서 메서드끼리 병렬 실행하려면 `@Execution(CONCURRENT)`를 명시한다. 정적 필드·공유 스키마에 붙인 같은 이름의 `@ResourceLock`은 읽기끼리(`READ`)는 함께 허용하고 쓰기(`READ_WRITE`)와의 중첩은 막는다. 메서드의 잠금은 `@BeforeEach` 이전부터 `@AfterEach` 이후까지 유지한다.
- 흔한 실수: Vintage 엔진에 의존해 JUnit 4 스타일(`@Before`, `@RunWith(SpringRunner.class)`)과 JUnit 5 스타일을 섞어 쓰다가 확장 동작이 기대와 다르게 나오는 경우. 신규 코드는 Jupiter 확장(`@ExtendWith(SpringExtension.class)` 또는 `@SpringBootTest`)으로 통일한다.
`junit-platform.properties`에서 아래 두 설정은 독립적이다. 첫 줄은 병렬 실행 기능을 켜고, 둘째 줄은 인스턴스 수명을 클래스 단위로 바꾼다. 둘째 설정을 전역에 적용하기 전에는 기존 테스트가 메서드마다 새 인스턴스를 가정하는지 확인한다.

```properties
junit.jupiter.execution.parallel.enabled=true
junit.jupiter.testinstance.lifecycle.default=per_class
```

### JDK 27에서 콘솔 실행기 사용

이 노트의 Jupiter 계약은 JUnit 5.13.4 기준이다. JUnit 6.1.3은 실행 JDK 17 이상을 요구하며 Vintage를 폐기 예정으로 표시한다. JUnit 버전을 바꿀 때는 빌드 도구와 Spring Boot BOM이 정하는 버전을 함께 확인한다.

JDK 27에서 `--illegal-final-field-mutation=deny`를 적용한 경우, JUnit 5.13.4에 해당하는 Platform Console Standalone 1.13.4의 `execute`가 명령행 옵션을 읽으면서 `IllegalAccessException`으로 실패할 수 있다. JUnit 6.1.3의 ConsoleLauncher는 이 `final` 필드 변경을 제거했다. 실행기 초기화 단계에서 실패하면 테스트 본문보다 JVM 옵션과 실제 콘솔 실행기 버전을 먼저 확인한다.

### 타임아웃의 실행 스레드와 자원 정리
JUnit 5.13.4의 `assertTimeout`은 호출 스레드에서 본문을 끝까지 실행한 뒤 소요 시간을 판정한다. 시간 초과를 감지해도 본문 실행을 중간에 멈추지 않으므로 무한 대기를 끊는 수단으로 쓰지 않는다. `assertTimeoutPreemptively`는 별도 스레드에서 실행하고 시간 초과 시 취소·인터럽트를 요청한다. 일반 `ThreadLocal` 값과 호출 스레드에 등록한 Mockito static mock은 그 스레드에 자동 전달되지 않는다.

특히 Spring 테스트 트랜잭션이 호출 스레드에 바인딩된 상태에서 preemptive assertion 안으로 DB 호출을 옮기면 테스트 트랜잭션 밖에서 변경이 커밋되어 롤백되지 않을 수 있다. `@Timeout`도 실행 모드에 따라 다르다. `SAME_THREAD`는 원래 스레드에서 실행하다 다른 스레드가 인터럽트하고, `SEPARATE_THREAD`는 위와 같은 스레드 경계가 생긴다. 기본 `INFERRED`는 설정을 따르며 별도 지정이 없으면 `SAME_THREAD`로 해석된다.

타임아웃 실패가 작업·소켓·트랜잭션의 종료까지 증명하지는 않는다. 인터럽트를 무시하는 본문은 assertion이 실패한 뒤에도 실행할 수 있다. 외부 호출 자체의 timeout을 설정하고, 테스트가 만든 작업의 종료와 자원 정리를 확인해 다음 테스트로 부작용이 넘어가지 않게 한다.

## 심화 Q&A

### Q. 여러 `Extension`을 동시에 등록했을 때 실행 순서는 어떻게 보장되는가?
A. 기본적으로 `@ExtendWith`에 나열한 순서, 클래스 계층에서는 상위 클래스의 확장이 먼저 등록된 순서를 따른다. `BeforeEachCallback`은 등록 순서대로, `AfterEachCallback`은 역순으로 실행되어 스택(stack)처럼 자원을 정리하는 wrapping 계약이다. `@RegisterExtension` 필드의 기본 순서는 결정적이지만 선언 순서가 아니다. 필드 확장 순서가 중요하면 해당 필드에 `@Order`를 사용한다.

### Q. 병렬 테스트 실행에서 Mockito의 static mock이나 Spring `@MockitoBean`을 쓸 때 왜 문제가 생기는가?
A. `MockedStatic`의 효과는 생성 스레드에만 적용되므로 다른 작업 스레드에서는 원래 구현이 호출될 수 있다. close 누락도 후속 테스트를 오염시킨다. Spring 컨텍스트는 같은 캐시 키인 테스트 사이에 재사용되며, 이때 같은 singleton mock을 병렬로 스텁·reset하면 서로 간섭한다. 서로 다른 키의 컨텍스트가 같은 항목을 공유하는 것은 아니다. 공유 목 테스트는 순차 실행하거나 공통 ResourceLock으로 접근을 조정하고, 비동기 코드에는 주입 가능한 의존성을 사용한다.

### Q. `@ParameterizedTest`와 `@TestFactory` 기반 동적 테스트는 언제 구분해서 써야 하는가?
A. 각 입력이 동일한 검증 메서드를 따르고 호출마다 생명주기·인자 변환·확장 지원이 필요하면 `@ParameterizedTest`가 리포트 가독성과 IDE 지원 면에서 유리하다. 런타임 입력이라는 이유만으로 DynamicTest가 필요한 것은 아니다. 실행할 검증 코드나 동적 컨테이너 계층 자체를 생성하려면 `@TestFactory`/`DynamicTest`가 적합하다. JUnit Jupiter 5.13.4에서 `@BeforeEach`·`@AfterEach`와 대응 확장 콜백은 팩토리 메서드를 기준으로 실행된다. 생성된 `DynamicTest`마다 상태가 초기화되지는 않으므로, 각 테스트의 가변 상태는 해당 테스트의 실행 코드 안에서 생성한다.

### Q. JUnit 4의 `@Rule`/`@ClassRule`과 JUnit 5의 `Extension`은 근본적으로 무엇이 다른가?
A. JUnit 4 `TestRule`은 테스트 실행을 나타내는 Statement를 감싸는 방식이다. 바이트코드 위빙이 필수인 구조는 아니며 여러 Rule을 RuleChain 등으로 조합할 수 있다. `Extension`은 인터페이스 조합 방식이라 하나의 테스트 클래스에 목적이 다른 여러 확장(트랜잭션 롤백, 컨테이너 생명주기, 목 초기화 등)을 독립적으로 조립할 수 있고, `ParameterResolver`처럼 `@Rule`로는 불가능했던 메서드 파라미터 주입도 지원한다.

### Q. `@Nested` 클래스를 남용하면 어떤 문제가 생기는가?
A. BDD 스타일로 상황(context)별 테스트를 그룹화하는 데는 유용하지만, 중첩이 깊어지면 `@BeforeEach`가 계층마다 누적 실행되어 실제 실행 흐름을 추적하기 어려워지고, 실패 리포트의 계층 구조가 복잡해 CI 로그에서 원인 파악이 느려진다. 2단계 이상 중첩은 지양하고, 공통 설정은 별도 헬퍼 메서드나 확장으로 뽑아내는 편이 낫다.

## 관련 개념
- [Mockito 활용법](Mockito%20활용법.md)
- [MockMvc](../../Spring/테스트%20전략/MockMvc.md)
- [단위 테스트와 통합 테스트 경계](../../Spring/테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)
- [TestContainers](../../Spring/테스트%20전략/TestContainers.md)

## 참고 자료

- [JUnit 5.13.4 User Guide](https://docs.junit.org/5.13.4/user-guide/) — Platform/Jupiter/Vintage, 확장 순서·인스턴스 생명주기·동적 테스트 콜백, 병렬 설정·태그와 타임아웃 스레드 모드.
- [JUnit 6.0.0 User Guide](https://docs.junit.org/6.0.0/user-guide/) — Java 17 실행 요구 사항.
- [JUnit 4.13.2 TestRule](https://junit.org/junit4/javadoc/4.13.2/org/junit/rules/TestRule.html) — Statement 장식과 Rule 조합.
- [Mockito 5.20.0 MockedStatic](https://raw.githubusercontent.com/mockito/mockito/v5.20.0/mockito-core/src/main/java/org/mockito/MockedStatic.java) — 스레드 범위와 종료.
- [Spring TestContext Caching](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/ctx-management/caching.html) — Spring TestContext의 캐시 키와 bean override.
- [Testcontainers Jupiter Integration](https://java.testcontainers.org/test_framework_integration/junit_5/) — static/인스턴스 컨테이너 생명주기와 확장.
- [JUnit 6.1.3 Overview](https://docs.junit.org/6.1.3/overview.html) — Java 17 이상 실행 요구와 Vintage deprecation.
- [JUnit 6.1.3 Release Notes](https://docs.junit.org/6.1.3/release-notes.html) — ConsoleLauncher의 `final` 필드 변경 제거.
- [JUnit 5.13.4 ResourceLock](https://docs.junit.org/5.13.4/api/org.junit.jupiter.api/org/junit/jupiter/api/parallel/ResourceLock.html) — 접근 모드와 테스트 수명주기를 덮는 잠금 범위.
- [JEP 500](https://openjdk.org/jeps/500) — JDK 26부터 제공되는 `final` 필드 변경 검사와 `deny` 동작.
- [JUnit 5.13.4 AssertTimeoutPreemptively 소스](https://raw.githubusercontent.com/junit-team/junit5/r5.13.4/junit-jupiter-api/src/main/java/org/junit/jupiter/api/AssertTimeoutPreemptively.java) — JUnit 5.13.4 preemptive timeout의 Future 취소와 실행기 종료 경로.
- [Testcontainers 2.0.5 TestcontainersExtension](https://raw.githubusercontent.com/testcontainers/testcontainers-java/2.0.5/modules/junit-jupiter/src/main/java/org/testcontainers/junit/jupiter/TestcontainersExtension.java) — Testcontainers 2.0.5 static 공유·인스턴스 컨테이너 재시작.
