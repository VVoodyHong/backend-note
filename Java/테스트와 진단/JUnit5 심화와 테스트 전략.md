---
category: "Java/테스트와 진단"
tags: ["java", "junit5", "jupiter", "테스트전략", "확장모델"]
aliases: ["JUnit Jupiter"]
updated: 2026-12-20
---

# JUnit5 심화와 테스트 전략

## 핵심 정의
Gradle에서 `@Test` 메서드를 돌리면 JUnit Platform이 등록된 엔진에 테스트 탐색·실행을 맡긴다. **Jupiter**는 JUnit 5 테스트를 작성하는 모델과 실행 엔진을 제공한다. 기존 JUnit 3·4 테스트를 같은 실행에서 다루는 호환 엔진은 **Vintage**다.

Jupiter는 클래스마다 runner를 하나 고르던 JUnit 4의 `@RunWith`와 달리 여러 확장(Extension)을 [[#Q. 여러 `Extension`을 동시에 등록했을 때 실행 순서는 어떻게 보장되는가?|등록한 순서에 따라 조합한다]]. 예를 들어 같은 테스트에서 목 객체 초기화와 Spring 컨텍스트 관리를 맡길 수 있다.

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
JUnit Platform을 사용하는 빌드에 Jupiter와 Vintage 엔진이 둘 다 등록되면 JUnit 5와 기존 JUnit 3·4 테스트를 한 번에 실행할 수 있다. 어떤 테스트가 빠졌다면 먼저 해당 엔진이 등록됐는지 확인한다.

### 확장 모델(Extension Model)
`@ExtendWith`로 등록하는 `Extension`은 목적별 인터페이스로 세분화되어 있다.

- **클래스 전체**에서 공유할 자원은 `BeforeAllCallback`에서 열고 `AfterAllCallback`에서 닫는다.
- **테스트 호출**마다 필요한 상태는 `BeforeEachCallback`에서 준비하고 `AfterEachCallback`에서 정리한다.
- **의존성 주입**에는 생성자·메서드 인자를 공급하는 `ParameterResolver`와 인스턴스 생성 후 필드를 채울 수 있는 `TestInstancePostProcessor`를 쓴다.
- **실행 여부**는 `ExecutionCondition`으로 정한다. 테스트 하나나 테스트를 묶은 컨테이너에 조건을 적용할 수 있다.

`@ExtendWith`의 목록 순서와 상속 관계가 확장 등록 순서를 정한다. `@RegisterExtension` 필드로도 등록할 수 있다. Spring의 `SpringExtension`과 Testcontainers의 `@Testcontainers`도 이 확장 모델을 쓴다. [[#파라미터화·동적 테스트|동적 테스트]]에서는 준비·정리 콜백이 팩토리 호출을 감싼다.

### 테스트 생명주기(Lifecycle)
Jupiter 5.13.4와 파라미터화 테스트 모듈 `junit-jupiter-params`를 사용한다. 아래 `RequestLifecycleTest.java`는 같은 테스트 메서드에 `A`, `B`를 순서대로 전달한다. 두 번째 호출도 필드 `calls`에서 0을 읽을까?

```java
import org.junit.jupiter.api.TestInstance;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import static org.junit.jupiter.api.Assertions.assertEquals;

@TestInstance(TestInstance.Lifecycle.PER_METHOD)
class RequestLifecycleTest {
    int calls;

    @ParameterizedTest
    @ValueSource(strings = {"A", "B"})
    void eachRequestStartsFresh(String id) {
        assertEquals(1, ++calls, id);
    }
}
```

`++calls`는 필드를 먼저 1 늘린 뒤 그 값을 `assertEquals`에 넘긴다. 순차 실행에서 인스턴스 생명주기만 바꿔 비교했다.

```text
PER_METHOD  A 0 → 1   B 0 → 1
PER_CLASS   A 0 → 1   B 1 → 2
```

기본값 `PER_METHOD`에서는 각 호출이 새 인스턴스를 받는다. `PER_CLASS`에서는 B가 A의 결과 `1`을 이어받아 기대값 `1`과 실제값 `2`가 달라진다. `@BeforeEach`에서 `calls = 0`으로 초기화하면 같은 인스턴스를 써도 둘 다 통과한다.

**테스트마다 입력 목록도 새로 만들어질까?** 인스턴스 생명주기는 `PER_METHOD`로 두고 `@MethodSource`에서 두 번의 호출에 쓸 목록을 준비했다. 각 호출에서 받은 목록에 `100`을 추가하고 테스트 인스턴스의 `calls`도 한 번씩 늘렸다. 순차 실행한 두 호출에서 각각 추가 직후 값을 읽었다.

| 소스가 건넨 인자 | `calls` | 목록 크기 |
|---|---|---|
| 같은 `ArrayList`를 두 번 | 1 → 1 | 1 → 2 |
| 호출마다 새 `ArrayList` | 1 → 1 | 1 → 1 |

테스트 인스턴스를 새로 만들어도 전달받은 가변 인자는 이전 호출과 공유할 수 있다. 입력을 바꾸는 테스트라면 소스에서 각 호출에 따로 사용할 값을 준비한다.

`PER_CLASS`에서는 `@BeforeAll`을 인스턴스 메서드로 선언할 수 있다. `PER_METHOD`로 바꿔도 `static` 필드나 외부 DB까지 격리되지는 않는다. 테스트 인스턴스를 새로 만들었는데 감사 행이 남는다면, [[Spring 테스트 트랜잭션과 커밋 검증#테스트와 서비스가 공유하는 경계|서비스가 참여한 트랜잭션]]까지 확인한다.

### 파라미터화·동적 테스트

아래 두 메서드만 새 테스트 클래스 안에 넣는다. 앞의 `@ParameterizedTest`와 `assertEquals`에 더해 Jupiter의 `@CsvSource`, `@TestFactory`, `DynamicTest`, `assertTrue`와 `java.util.stream.Stream`을 가져온다. CSV 두 행과 가격 세 개를 합쳐 테스트 다섯 건이 통과한다.

```java
@ParameterizedTest
@CsvSource({"1,2,3", "10,20,30"})
void sum(int a, int b, int expected) {
    assertEquals(expected, a + b);
}

@TestFactory
Stream<DynamicTest> dynamicPricingTests() {
    return Stream.of(100, 200, 300)
        .map(p -> DynamicTest.dynamicTest(
            "price=" + p, () -> assertTrue(p > 0)));
}
```

`@ParameterizedTest`는 같은 메서드를 입력마다 호출한다. `@MethodSource`나 `@ArgumentsSource`로 입력을 실행 중에 만들 수도 있다. `@TestFactory`는 실행할 테스트 자체를 만든다. [[#Q. 입력마다 `@BeforeEach`가 필요하면 어떤 테스트를 쓰는가?|준비와 정리를 몇 번 실행하는지]] 비교해 보자.

| 사례 | 테스트 실행 | 준비·정리 호출 |
|---|---:|---|
| `sum()`에 CSV 2행 | 2회 | 각 행을 감싸므로 각각 2회 |
| 팩토리가 동적 테스트 3개 생성 | 3회 | 팩토리 기준으로 각각 1회 |

위 가격 `100`, `200`, `300`을 `@ValueSource`에도 넣고, 두 방식 모두 `PER_METHOD`로 순차 실행했다. `@BeforeEach`에서 `calls = 0`으로 초기화하고 테스트 본문에서 `++calls`를 기록했다. Jupiter 5.13.4에서 관측한 값이다.

| 실행 방식 | 가격 `100` | `200` | `300` |
|---|---:|---:|---:|
| 파라미터화 테스트 | 1 | 1 | 1 |
| 동적 테스트 | 1 | 2 | 3 |

세 람다는 팩토리를 실행한 테스트 인스턴스의 같은 필드를 읽었다. 이 실행에서 팩토리에 대응하는 `@AfterEach`는 세 가격을 모두 검사한 뒤 한 번 호출돼 `calls = 3`을 읽었다.

#### CSV 한 행에서 변환·단언·열 개수 검사가 실패하는 지점

Jupiter 5.13.4에서 위 `sum()`의 첫 CSV 행은 그대로 두고 둘째 행만 바꿔 각각 실행했다.

| 바꾼 둘째 행 | `sum()` 본문 | 실패 지점 |
|---|---|---|
| `10,20,31` | 실행 | `assertEquals`에서 기대값 31과 실제 30이 다름 |
| `x,20,30` | 실행 전 실패 | 첫 인자를 `int`로 변환하는 단계 |

두 실행 모두 둘째 행은 실패 한 건으로 집계됐다. `@BeforeEach`와 `@AfterEach`를 추가하자 두 경우 모두 그 호출의 준비·정리가 실행됐다. 변환 실패에서 발생한 `ParameterResolutionException`의 `index 0`은 첫 매개변수 `a`를 가리킨다.

둘째 행에 열을 하나 더 넣어 `10,20,30,31`로 바꾸면 기본 설정에서는 **통과한다**. `sum()`에는 처음 세 값만 전달돼 마지막 `31`은 검증에 쓰이지 않는다.

Jupiter 5.13.4에서 열 개수까지 검사하려면 `org.junit.jupiter.params.ArgumentCountValidationMode`를 가져오고 `sum()`의 기존 `@ParameterizedTest`만 다음과 같이 바꾼다.

```java
@ParameterizedTest(
    argumentCountValidation = ArgumentCountValidationMode.STRICT
)
```

JBR 25와 Oracle JDK 27에서 매개변수 3개에 인자 4개를 전달한 이 행은 `PreconditionViolationException`으로 실패했다. `sum()` 본문은 실행되지 않았다.

`@CsvSource(textBlock = ...)`에서는 Java가 먼저 텍스트 블록의 값을 만든 뒤 Jupiter가 CSV를 파싱한다. 아래 네 줄을 텍스트 블록에 넣으면 Jupiter 5.13.4의 기본 설정에서 두 번째 `String` 인자가 이렇게 전달된다.

| 소스의 한 줄 | 두 번째 인자 |
|---|---|
| `bare, A\s` | `"A"` |
| `quoted,'A '` | `"A "` |
| `empty,''` | `""` |
| `missing,` | `null` |

첫 줄의 `\s`는 [[Text Block#Q. 줄 끝의 `\s`는 왜 공백으로 남을까?|텍스트 블록에서 공백으로 바뀌지만]], CSV 파서는 따옴표 밖의 앞뒤 공백을 걷어 낸다. 공백이 검사 대상이라면 작은따옴표로 감싼다. 따옴표를 붙인 빈 필드와 값이 빠진 필드도 서로 다른 입력으로 검증한다.

## 실무 관점
- `PER_CLASS`여도 파라미터화 테스트의 각 호출 전에는 `@BeforeEach`가 실행된다. 한 번만 필요한 준비는 `@BeforeAll`로 옮기고 공유되는 가변 필드는 테스트마다 초기화한다. 목을 새로 만들었다면 [[Mockito 활용법#Q. 테스트 필드의 목과 서비스가 쓰는 목이 달라지는 이유는?|서비스에도 새 목이 들어갔는지]] 확인한다.
- Testcontainers 2.0.5의 Jupiter 확장은 `static @Container`를 클래스 단위로 공유한다. 인스턴스 필드는 테스트 메서드마다 시작·종료하므로 `PER_CLASS`만 바꿔도 기동 횟수는 그대로다.
- `@Tag("unit")`과 `@Tag("integration")`으로 파이프라인 단계를 구분한다. 단위 테스트만 실행하려면 Maven Surefire에 `-Dgroups=unit`을 넘기거나 Gradle에 `useJUnitPlatform { includeTags("unit") }`를 지정한다.
- 병렬 실행 기능을 켜도 기본 실행 모드는 `same_thread`다. 동시 실행할 대상에 `CONCURRENT`를 지정한다. `PER_CLASS`나 `MethodOrderer`를 쓰는 클래스의 메서드를 병렬로 실행하려면 `@Execution(CONCURRENT)`를 명시한다.
- 공유 자원에 같은 이름의 `@ResourceLock`을 쓰면 읽기(`READ`)끼리는 함께 실행할 수 있고 쓰기(`READ_WRITE`)와의 중첩은 막는다. 메서드의 잠금은 `@BeforeEach` 이전부터 `@AfterEach` 이후까지 유지된다.
- JUnit 4의 `@Before`·`@RunWith`를 Jupiter 테스트에 붙여도 Jupiter의 준비 메서드나 확장으로 등록되지 않는다. 테스트 클래스에서 사용하는 엔진에 맞춰 Jupiter의 `@BeforeEach`·`@ExtendWith` 등을 선택한다.

테스트 클래스패스의 루트에 `junit-platform.properties`를 둔다. 일반적인 위치는 `src/test/resources`다. 첫 줄은 병렬 실행 기능을 켜고 둘째 줄은 테스트 인스턴스의 **기본** 생명주기를 바꾼다.

```properties
junit.jupiter.execution.parallel.enabled=true
junit.jupiter.testinstance.lifecycle.default=per_class
```

[[#테스트 생명주기(Lifecycle)|처음의 RequestLifecycleTest]]는 `@TestInstance`로 `PER_METHOD`를 명시해 둬서 두 호출 모두 통과한다. 그 애노테이션을 지우고 다시 실행하면 둘째 설정이 적용된다. `calls`를 따로 초기화하지 않았다면 B에서 2가 나와 실패한다. 같은 테스트 클래스패스를 쓰는 다른 테스트에도 영향을 주므로 실험 뒤에는 두 설정을 원래대로 돌린다.

### JDK 27에서 콘솔 실행기 사용

이 노트의 Jupiter 계약은 JUnit 5.13.4 기준이다. JUnit 6.1.3은 실행 JDK 17 이상을 요구하며 Vintage를 폐기 예정으로 표시한다. Spring Boot의 의존성 버전 목록(Bill of Materials, BOM)을 쓰면 거기서 관리하는 JUnit 버전과 빌드 도구가 실제 선택한 버전을 함께 확인한다.

JDK 27에서 `--illegal-final-field-mutation=deny`로 실행하면 JUnit 5.13.4의 Platform Console Standalone 1.13.4가 `execute`의 명령행 옵션을 읽다가 `IllegalAccessException`으로 실패할 수 있다.

JUnit 6.1.3의 ConsoleLauncher는 이 `final` 필드 변경을 제거했다. 테스트 본문에 들어가기 전에 실패하면 JVM 옵션과 실제 콘솔 실행기 버전부터 확인한다.

### 타임아웃의 실행 스레드와 자원 정리
JUnit 5.13.4에서 시간 초과 단언은 **어느 스레드가 실행하는지**에 따라 동작이 다르다.

- `assertTimeout`은 호출 스레드에서 본문을 끝까지 실행한 뒤 소요 시간을 판정한다. 무한 대기는 끊지 못한다.
- `assertTimeoutPreemptively`는 다른 스레드에서 본문을 실행하고 시간을 넘기면 실행기의 `shutdownNow()`로 작업 스레드에 인터럽트를 요청한다. 호출 스레드의 일반 `ThreadLocal` 값과 Mockito의 정적 메서드 목은 자동으로 전달되지 않는다.

Spring 테스트 트랜잭션이 호출 스레드에 묶여 있다면 다른 스레드에서 실행한 DB 변경이 테스트 트랜잭션 밖에서 커밋될 수 있다. 이 변경은 테스트 종료 때 함께 롤백되지 않는다.

`@Timeout`의 `SAME_THREAD`는 원래 스레드에서 실행하고 다른 스레드가 인터럽트를 보낸다. `SEPARATE_THREAD`는 위의 선점형 단언과 같은 스레드 경계가 생긴다. 기본 `INFERRED`는 설정을 따르며 별도 지정이 없으면 `SAME_THREAD`로 해석된다.

#### 타임아웃이 보고된 뒤에도 실행되는 작업

JUnit 5.13.4에서 선점형 검증의 작업이 인터럽트를 받은 뒤에도 래치에서 다시 기다리게 했다. 호출자는 타임아웃 실패를 확인한 뒤에만 래치를 풀었다. 작업은 대기를 마친 뒤 래치와 별개인 카운터를 1 늘린다. JBR 25.0.3과 Oracle JDK 27.0.1.1에서 같은 순서였다.

```text
호출자  타임아웃 실패 확인
작업    래치 대기 중 · 카운터 0

호출자  래치 해제
작업    카운터 1로 변경 후 종료
```

인터럽트는 작업에 종료를 요청한다. 실패를 보고한 시점과 작업이 끝나 소켓·트랜잭션을 정리한 시점을 따로 확인한다. 외부 호출에는 자체 타임아웃도 설정한다.

## 심화 Q&A

### Q. 여러 `Extension`을 동시에 등록했을 때 실행 순서는 어떻게 보장되는가?
`@ExtendWith`에 A, B 순서로 등록하면 `BeforeEachCallback`은 A → B, `AfterEachCallback`은 B → A로 실행된다. 먼저 준비한 자원을 나중에 정리하는 구조다.

상속 계층에서는 상위 클래스의 확장이 먼저 등록된다. `@RegisterExtension` 필드의 기본 순서는 결정적이지만 선언 순서와 다를 수 있다. 순서가 중요하면 해당 필드에 `@Order`를 붙인다.

### Q. 정적 목과 `@MockitoBean`은 누가 공유할까?
정적 메서드 목은 생성한 스레드에, `@MockitoBean`으로 등록한 싱글턴 목은 Spring 애플리케이션 컨텍스트에 속한다.

- Mockito `MockedStatic`으로 `"mock"`을 반환하도록 설정했다. 같은 메서드를 호출해도 [[Mockito 활용법#Q. `mockStatic()`을 썼는데 워커가 원래 메서드를 호출하는 이유는?|다른 워커에서는 원래 값]]인 `"real"`이 나왔다.
- Spring Framework 7.1.1에서 구성과 `@MockitoBean` 필드가 같은 테스트 클래스 두 개를 준비했다. 캐시된 컨텍스트를 함께 쓰는 동안 한쪽에서 설정한 반환값을 다른 쪽도 읽었다. 테스트 메서드가 끝나면 기본적으로 목을 초기화하므로 동시에 실행 중인 다른 테스트가 스텁을 잃을 수 있다.

공유 목을 쓸 때는 같은 Jupiter 실행에서 그 목을 쓰는 테스트 모두에 `@ResourceLock("service")`처럼 같은 키를 지정한다. 기본 접근 모드는 `READ_WRITE`다. 이 잠금으로 정적 목이 다른 스레드까지 전달되지는 않는다.

### Q. 입력마다 `@BeforeEach`가 필요하면 어떤 테스트를 쓰는가?
가격만 달라지고 각 사례를 실행하기 전에 `@BeforeEach`로 준비해야 한다면 `@ParameterizedTest`가 맞는다. 입력을 런타임에 만들 때도 `@MethodSource`를 쓸 수 있다.

실행할 검증 코드나 컨테이너 계층을 동적으로 만들려면 `@TestFactory`와 `DynamicTest`를 쓴다. 이때 준비·정리 콜백이 감싸는 범위는 팩토리다. 위 `calls`처럼 앞선 테스트가 남긴 값을 읽지 않으려면 가변 상태를 각 동적 테스트의 실행 코드 안에서 생성한다.

### Q. JUnit 4의 `TestRule`과 Jupiter 확장은 실행에 어떻게 참여하는가?
JUnit 4의 `TestRule`은 테스트 실행을 나타내는 `Statement`를 감싼다. 여러 규칙을 `RuleChain`으로 조합할 수 있다.

JUnit 5의 `Extension`은 역할에 맞는 인터페이스를 구현한다. 예를 들어 `BeforeEachCallback`은 실행 전 준비를 맡고 `ParameterResolver`는 메서드에 전달할 인자를 결정한다. 한 테스트에 트랜잭션·컨테이너·목을 담당하는 여러 확장을 함께 등록할 수 있다.

### Q. `@Nested` 안의 테스트만 실행해도 바깥 준비 코드가 도는가?
중첩 테스트 하나를 실행해도 바깥 클래스의 준비와 정리가 함께 실행된다. Jupiter 5.13.4에서 주문 테스트 안에 결제 `@Nested` 클래스를 두고, 두 클래스에 `@BeforeEach`와 `@AfterEach`를 하나씩 선언했다. 결제 테스트 한 건의 실행 순서다.

```text
주문 준비
  결제 준비
    결제 테스트
  결제 정리
주문 정리
```

주문 준비에서 이미 결제를 요청했다면 결제 테스트 본문의 첫 요청이 실제로는 두 번째일 수 있다. 모든 하위 테스트에 필요한 준비만 바깥에 두고, 특정 상태를 만드는 호출은 해당 테스트 가까이 둔다.

## 관련 개념
- [Mockito 활용법](Mockito%20활용법.md)
- [MockMvc](../../Spring/테스트%20전략/MockMvc.md)
- [단위 테스트와 통합 테스트 경계](../../Spring/테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)
- [TestContainers](../../Spring/테스트%20전략/TestContainers.md)

## 참고 자료

### 실행 엔진과 확장 순서

- [JUnit 5.13.4 User Guide](https://docs.junit.org/5.13.4/user-guide/) — Platform·Jupiter·Vintage의 역할과 확장 모델.
- [JUnit 4.13.2 TestRule](https://junit.org/junit4/javadoc/4.13.2/org/junit/rules/TestRule.html) — Statement 장식과 Rule 조합.
- JUnit 5.13.4 [인스턴스 생명주기](https://docs.junit.org/5.13.4/user-guide/#writing-tests-test-instance-lifecycle) · [중첩 테스트](https://docs.junit.org/5.13.4/user-guide/#writing-tests-nested) · [확장 순서](https://docs.junit.org/5.13.4/user-guide/#extensions-execution-order) — 기본 생명주기 설정과 바깥·안쪽 테스트의 준비 순서, 콜백의 실행 범위.
- [JUnit 5.13.4 TestMethodTestDescriptor](https://github.com/junit-team/junit5/blob/r5.13.4/junit-jupiter-engine/src/main/java/org/junit/jupiter/engine/descriptor/TestMethodTestDescriptor.java#L148-L166) — 테스트 메서드를 호출하는 단계와 준비·정리 메서드의 실행 순서.
- [Testcontainers Jupiter Integration](https://java.testcontainers.org/test_framework_integration/junit_5/) — static/인스턴스 컨테이너 생명주기와 확장.
- [Testcontainers 2.0.5 TestcontainersExtension](https://github.com/testcontainers/testcontainers-java/blob/2.0.5/modules/junit-jupiter/src/main/java/org/testcontainers/junit/jupiter/TestcontainersExtension.java#L47-L102) — 클래스에서 공유하는 정적 컨테이너와 메서드마다 다시 시작하는 인스턴스 컨테이너의 구분.

### 입력별 테스트와 동적 테스트

- JUnit 5.13.4 [@CsvSource](https://docs.junit.org/5.13.4/user-guide/#writing-tests-parameterized-tests-sources-CsvSource) · [인자 변환](https://docs.junit.org/5.13.4/user-guide/#writing-tests-parameterized-tests-argument-conversion) · [인자 개수 검사](https://docs.junit.org/5.13.4/user-guide/#writing-tests-parameterized-tests-argument-count-validation) — 공백과 빈 값의 구분, 매개변수 타입 변환과 `argumentCountValidation`.
- [JUnit 5.13.4 Dynamic Tests](https://docs.junit.org/5.13.4/user-guide/#writing-tests-dynamic-tests) — 팩토리에서 만든 테스트 간 인스턴스 상태와 생명주기 콜백의 범위.

### 실행 버전과 콘솔 호환성

- [Spring Boot Gradle Plugin의 의존성 관리](https://docs.spring.io/spring-boot/gradle-plugin/managing-dependencies.html) — `spring-boot-dependencies` BOM과 실제 버전 선택.
- [JUnit 6.0.0 User Guide](https://docs.junit.org/6.0.0/user-guide/) — Java 17 실행 요구 사항.
- [JUnit 6.1.3 Overview](https://docs.junit.org/6.1.3/overview.html) — Java 17 이상 실행 요구와 Vintage deprecation.
- [JEP 500](https://openjdk.org/jeps/500) — JDK 26부터 제공되는 `final` 필드 변경 검사와 `deny` 동작.
- [JUnit 6.1.3 Release Notes](https://docs.junit.org/6.1.3/release-notes.html) — ConsoleLauncher의 `final` 필드 변경 제거.

### 타임아웃과 공유 자원의 범위

- JUnit 5.13.4 [타임아웃 스레드 모드](https://docs.junit.org/5.13.4/user-guide/#writing-tests-declarative-timeouts-thread-mode) · [병렬 실행 설정](https://docs.junit.org/5.13.4/user-guide/#writing-tests-parallel-execution-config) — `@Timeout`의 실행 스레드와 병렬 실행을 제어하는 설정.
- [JUnit 5.13.4 Assertions](https://docs.junit.org/5.13.4/api/org.junit.jupiter.api/org/junit/jupiter/api/Assertions.html#preemptive-timeouts-heading) — 다른 스레드에서 실행하는 선점형 타임아웃과 인터럽트 뒤 남을 수 있는 작업.
- [JUnit 5.13.4 AssertTimeoutPreemptively 소스](https://github.com/junit-team/junit5/blob/r5.13.4/junit-jupiter-api/src/main/java/org/junit/jupiter/api/AssertTimeoutPreemptively.java#L75-L117) — 제한 시간을 둔 `Future.get()`에서 실패를 만들고 `finally`에서 `shutdownNow()`를 호출하는 흐름.
- [Mockito 5.20.0 MockedStatic](https://raw.githubusercontent.com/mockito/mockito/v5.20.0/mockito-core/src/main/java/org/mockito/MockedStatic.java) — 스레드 범위와 종료.
- [Spring TestContext Caching](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/ctx-management/caching.html) — Spring TestContext의 캐시 키와 bean override.
- [Spring Framework 7.1.1 MockitoBean](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/bean/override/mockito/MockitoBean.java#L78-L84)와 [기본 초기화 시점](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-test/src/main/java/org/springframework/test/context/bean/override/mockito/MockitoBean.java#L186-L192) — 싱글턴 목과 메서드 종료 후 초기화.
- [JUnit 5.13.4 ResourceLock](https://docs.junit.org/5.13.4/api/org.junit.jupiter.api/org/junit/jupiter/api/parallel/ResourceLock.html) — 접근 모드와 테스트 수명주기를 덮는 잠금 범위.
