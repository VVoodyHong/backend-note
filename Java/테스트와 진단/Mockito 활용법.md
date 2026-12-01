---
category: "Java/테스트와 진단"
tags: ["java", "mockito", "목킹", "단위테스트", "스텁"]
updated: 2026-12-01
---

# Mockito 활용법

## 핵심 정의
Mockito는 테스트하는 코드가 외부 API나 저장소 같은 협력 객체(collaborator)에 어떻게 의존하는지 확인할 수 있게 해준다. 테스트에서 실제 호출을 대신할 객체를 만들어 반환값이나 예외를 설정하고, 어떤 인자로 호출됐는지 검증할 수 있다.

예를 들어 결제 요청을 넘긴 뒤 `verify`로 금액을 확인할 수 있다. 이 검증은 게이트웨이 메서드의 호출을 관찰한다. 실제 DB 커밋까지 확인할 때는 [[Spring 테스트 트랜잭션과 커밋 검증#flush, clear, commit은 검증 대상이 다르다|쓰기와 커밋을 구분하는 통합 테스트]]가 필요하다.

## 동작 원리 / 구조

### mock vs spy
```java
List<String> mockedList = mock(List.class);
List<String> spiedList = spy(new ArrayList<>());

when(mockedList.get(0)).thenReturn("first");
doReturn("stubbed").when(spiedList).get(0);
```
위 `spiedList`는 빈 리스트다. Mockito 5.24.0에서 `when`의 인자로 `spiedList.get(0)`을 평가하면 스텁을 등록하기도 전에 실제 메서드가 `IndexOutOfBoundsException`을 던진다. 예제처럼 `doReturn`으로 먼저 값을 정하면 `get(0)`은 `"stubbed"`이고, 스텁하지 않은 `size()`는 `0`이다.

일반 `mock`은 미스텁 호출에 기본 Answer를 사용한다. `spy(real)`는 원본 호출을 단순 위임하는 래퍼가 아니라 원본 상태를 복사한 별도 객체로 동작하므로 원본과 spy의 상태 변화가 항상 함께 반영된다고 가정하면 안 된다.

### 목 생성과 스텁 매칭 흐름
```mermaid
sequenceDiagram
    accTitle: 빈 목의 get 호출을 스텁으로 만드는 두 단계
    accDescr: 첫 get(0)은 아직 스텁이 없어 null을 반환하지만 호출 기록을 남긴다. when과 thenReturn이 first를 등록한 뒤 같은 get(0)은 first를 반환한다.
    participant T as 테스트
    participant M as 목 리스트
    participant S as 호출 기록

    T->>M: mockedList.get(0) 먼저 실행
    M-->>S: get과 인자 0을 기록
    M-->>T: 기본 Answer인 null
    T->>S: when이 직전 호출 기록을 가져옴
    T->>S: thenReturn으로 first 등록
    T->>M: 다시 get(0)
    M-->>T: 이번에는 first 반환
```
그림의 첫 번째 `get(0)`은 스텁을 설정하는 식의 인자라서 `when(...)`보다 먼저 실행된다. 그때는 `null`이 돌아오지만 Mockito는 메서드와 인자 0을 기록해 둔다. 설정 후 `mockedList.get(0)`은 `"first"`를, 스텁이 없는 `mockedList.get(1)`은 기본값 `null`을 반환한다. 바로 앞의 빈 spy는 기본 Answer 대신 실제 메서드를 호출하므로 스텁을 등록하는 순서가 결과를 바꾼다.

### Strict Stubbing과 ArgumentCaptor

이 테스트는 JUnit Jupiter로 실행하며 `org.mockito:mockito-junit-jupiter`가 필요하다. `MockitoExtension`은 이 의존성이 제공한다.

```java
@ExtendWith(MockitoExtension.class) // strict stubs가 기본 활성화
class OrderServiceTest {
    @Mock PaymentGateway gateway;
    @InjectMocks OrderService service;
    record PaymentRequest(int amount) {}
    interface PaymentGateway { void charge(PaymentRequest request); }
    static class OrderService {
        private final PaymentGateway gateway;
        OrderService(PaymentGateway gateway) { this.gateway = gateway; }
        void pay(int amount) { gateway.charge(new PaymentRequest(amount)); }
    }

    @Test
    void 결제_요청_금액_검증() {
        service.pay(10_000);

        ArgumentCaptor<PaymentRequest> captor = ArgumentCaptor.forClass(PaymentRequest.class);
        verify(gateway).charge(captor.capture());
        assertEquals(10_000, captor.getValue().amount());
    }
}
```
`MockitoExtension`을 쓰면 strict stubbing이 기본값이 되어, 실행 중 한 번도 매칭되지 않은 스텁이 있으면 `UnnecessaryStubbingException`으로 테스트를 실패시킨다. 이는 죽은 스텁(불필요한 설정)이 테스트를 무의미하게 통과시키는 것을 방지한다.

### 호출 인자 캡처는 상태 스냅샷이 아니다
Mockito 5.24.0의 `ArgumentCaptor`는 인자 객체의 참조를 보관한다. 같은 가변 요청을 금액 `10_000`으로 한 번 넘긴 뒤 `20_000`으로 고쳐 다시 넘기면, 검증 때 `getAllValues()`가 가리키는 두 참조에서 모두 `20_000`을 읽을 수 있다. 두 호출의 금액을 비교하려면 위의 `PaymentRequest`처럼 호출마다 별도의 불변 요청을 만들거나, `doAnswer`에서 호출 당시 금액을 별도로 기록한다.

### 미설정 비동기 메서드의 반환값

기본 설정의 목에 `CompletableFuture<String> find()`를 선언하고 스텁 없이 호출했다. JDK 25·27에서 Mockito 버전만 바꾸면 결과가 달랐다.

| Mockito | `find()`가 반환한 값 |
|---|---|
| 5.20.0 | `null` |
| 5.24.0 | 이미 완료된 Future. `join()`의 결과가 `null` |

두 버전에서 반환 타입을 `Future`나 `CompletionStage`로 선언해도 같은 차이가 있었다. 테스트하고 싶은 상황이 ‘아직 조회 중’이라면 직접 미완료 Future를 반환하고 완료 시점을 정한다.

```java
interface Lookup { CompletableFuture<String> find(); }
var lookup = mock(Lookup.class);
var source = new CompletableFuture<String>();
when(lookup.find()).thenReturn(source);

var length = lookup.find().thenApply(String::length);
assertFalse(length.isDone());
source.complete("ABC");
assertEquals(3, length.join().intValue());
```

실제 조회가 시간 내에 끝나지 않거나 취소될 때 후속 단계가 받는 결과는 [[CompletableFuture#조합 결과와 실제 작업 종료|Future 완료와 작업 종료]]에서 확인한다.

### 정적 메서드 목킹
```java
// 테스트 클래스 안의 보조 타입. java.time.Clock에는 정적 now()가 없다.
static class LegacyClock {
    static Instant now() { return Instant.now(); }
}

// 테스트 메서드 안
Instant fixedInstant = Instant.parse("2026-09-08T00:00:00Z");
try (MockedStatic<LegacyClock> mocked = mockStatic(LegacyClock.class)) {
    mocked.when(LegacyClock::now).thenReturn(fixedInstant);
    assertEquals(fixedInstant, LegacyClock.now());
    mocked.verify(LegacyClock::now);
} // 스코프 종료 시 자동으로 원복
```
`MockedStatic`은 생성한 스레드에서 close할 때까지 유효하다. try-with-resources는 정상·예외 종료 때 close를 보장하는 사용 패턴이며 필수 문법은 아니다. 다른 스레드의 정적 호출에는 이 목이 적용되지 않는다.

## 실무 관점
- 과도한 목킹(over-mocking)은 구현 세부사항에 테스트가 결합되게 만든다. 리팩터링만 해도 로직은 안 바뀌었는데 테스트가 깨지는 상황이 반복되면, 검증 대상을 행위(behavior)가 아니라 내부 호출 순서 하나하나로 잡고 있는 것은 아닌지 점검한다.
- `spy`는 레거시 코드에서 일부만 대체하고 싶을 때 유용하지만, 실제 로직이 실행되므로 DB 접근이나 외부 호출이 섞인 객체를 spy로 감싸면 단위 테스트가 통합 테스트로 변질된다.
- 정적 메서드 목킹(`mockStatic`)은 설계상 정적 의존을 주입 가능한 구조로 바꾸기 어려운 레거시 코드에 대한 임시방편으로 쓰고, 신규 코드는 애초에 정적 유틸에 대한 의존을 인터페이스 뒤로 감춰 일반 목으로 대체 가능하게 설계하는 것이 낫다.
- **테스트 객체의 조립** — `@InjectMocks`가 필요한 의존성을 찾지 못하면 일부 필드가 `null`로 남을 수 있다. 어떤 의존성이 들어가는지 테스트에서 드러내려면 생성자를 직접 호출해 조립한다.
- Mockito 5의 기본 inline mock maker는 Byte Buddy로 계측해 `final` 클래스와 메서드도 다룬다. 기존 `mockito-inline` 기능이 기본 구현에 포함되었다. Java 21+의 동적 agent 부착 경고·제한을 피하려면 테스트 JVM 시작 시 `mockito-core`를 `-javaagent`로 지정하는 공식 설정을 적용한다. 테스트 JVM이 `-XX:-EnableDynamicAgentLoading`으로 런타임 에이전트 로딩을 막고 있다면, 시작 시 `-javaagent`로 로드하지 않은 inline mock maker는 초기화 단계에서 실패할 수 있다. `-javaagent`는 IDE나 빌드 도구가 실제 테스트를 실행하는 JVM에 전달한다. 개별 목에 `MockMakers.SUBCLASS`를 선택할 수 있으며, 이 방식은 상속이 필요해 final 클래스와 final 메서드를 목킹할 수 없다.
- `any(String.class)`·`anyString()`은 null을 매칭하지 않는다. nullable 입력 경로를 검증하려면 `isNull()` 또는 `nullable(String.class)`를 의도에 맞게 사용한다. 타입 인자 없는 `any()`는 null도 매칭하므로 서로 같은 계약으로 취급하지 않는다. null 경로에서 스텁이 적용되지 않는 문제를 lenient 설정으로 덮지 않는다.
- 튜닝 포인트: `lenient()`로 특정 스텁만 strict 검증에서 제외할 수 있어, 공통 `@BeforeEach`에서 여러 테스트가 공유하는 스텁 중 일부 테스트에서만 쓰이는 경우 예외 처리에 활용한다.

## 심화 Q&A

### Q. `mock`과 `spy`를 혼동해서 쓰면 어떤 장애 패턴이 나타나는가?
A. `spy`로 감싼 객체에 `when(spy.method(arg))` 형태로 스텁하면, 스텁이 등록되기 전에 실제 메서드가 먼저 호출된다. 이 메서드가 외부 API 호출이나 상태 변경을 수반하면 테스트 실행 중 의도치 않은 부작용(실제 DB write, 외부 호출)이 발생할 수 있다. `doReturn().when(spy).method(arg)` 패턴을 쓰면 실제 호출 없이 스텁만 등록되므로 이 문제를 피할 수 있다.

### Q. `UnnecessaryStubbingException`은 왜 발생하고, 무조건 없애는 게 맞는가?
A. Strict stubbing 모드에서 등록한 스텁 중 테스트 실행 경로에서 한 번도 매칭되지 않은 것이 있으면 발생한다. 대부분은 리팩터링 후 남은 죽은 코드라 제거가 맞지만, 여러 테스트 메서드가 공유하는 `@BeforeEach` 설정에서 특정 테스트만 그 스텁을 안 쓰는 구조라면 설계를 재검토하거나 `lenient()`로 예외 처리하는 것이 실용적이다.

### Q. 정적 메서드 목킹(`mockStatic`)이 왜 "최후의 수단"으로 취급되는가?
A. 클래스 코드는 계측되지만 활성 static mock의 효과는 생성 스레드에 한정된다. 비동기 작업의 다른 스레드에는 목이 적용되지 않으며, close를 빠뜨리면 같은 테스트 실행 스레드를 재사용한 후속 테스트에 영향을 줄 수 있다. 또한 정적 의존을 목킹해야만 테스트가 가능하다는 것 자체가 설계상 의존성 주입이 안 되어 있다는 신호이므로, 근본적으로는 정적 호출을 주입 가능한 협력자 뒤로 감싸는 리팩터링이 우선이다.

### Q. `verify(mock, times(n))`과 `ArgumentCaptor`를 함께 써야 하는 경우는 언제인가?
A. 단순히 몇 번 호출됐는지만 확인할 때는 `times(n)`으로 충분하지만, 전달된 인자의 내부 필드 값까지 검증해야 한다면(예: 결제 금액, 이벤트 페이로드) `ArgumentCaptor`로 실제 호출 인자를 캡처해 별도로 단언(assert)해야 한다. 인자 매칭 자체를 조건으로 걸고 싶다면 커스텀 `ArgumentMatcher`를 쓰는 것이 캡처보다 실패 메시지가 명확할 때도 있다.

### Q. `void` 메서드나 예외를 던지는 메서드는 어떻게 스텁하는가?
`void` 메서드의 호출 결과는 `when`의 인자로 줄 수 없다. 아래는 목 목록의 `clear()`를 호출하면 예외가 나도록 등록하는 예다. 호출 인자를 읽거나 콜백 동작을 모사할 때는 같은 순서로 `doAnswer`를 사용한다.

```java
List<?> names = mock(List.class);
doThrow(new IllegalStateException("closed"))
        .when(names).clear();
assertThrows(IllegalStateException.class, names::clear);
```

### Q. Mockito의 strict stubbing과 JUnit 5의 병렬 실행을 같이 쓸 때 주의할 점은?
A. `MockitoExtension`이 관리하는 목 상태는 스레드 로컬이 아니라 테스트 인스턴스 단위이므로, `PER_CLASS` 생명주기에 병렬 실행을 조합하면 여러 스레드가 같은 인스턴스의 목 상태를 동시에 건드려 스텁 기록이 뒤섞일 수 있다. 병렬 실행 대상 테스트는 `PER_METHOD`(기본값)를 유지해 인스턴스와 목을 테스트 인스턴스 간 공유를 줄이는 것이 안전하다. Mockito의 stubbing/verify 문법 진행 상태에는 ThreadLocal도 사용되지만 목 자체의 공유 상태를 보호하는 장치는 아니다.

## 관련 개념
- [JUnit5 심화와 테스트 전략](JUnit5%20심화와%20테스트%20전략.md)
- [단위 테스트와 통합 테스트 경계](../../Spring/테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)
- [MockMvc](../../Spring/테스트%20전략/MockMvc.md)

## 참고 자료

- [Mockito 5.24.0 API 소스](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/Mockito.java) — 기본 inline 구현, spy 상태 복사, doReturn, 테스트 JVM에서의 에이전트 설정.
- [MockedStatic 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/MockedStatic.java) — 생성 스레드의 정적 목 범위와 close 수명.
- [MockitoCore 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/internal/MockitoCore.java) — when에서 직전 스텁 대상을 읽는 흐름.
- [MockHandlerImpl 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/internal/handler/MockHandlerImpl.java) — 호출 기록과 스텁 후보 등록.
- [InjectMocks 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/InjectMocks.java) — 생성자·세터·필드 주입의 순서와 제약.
- [JUnit Jupiter 5.13.4 Assertions.assertEquals](https://docs.junit.org/5.13.4/api/org.junit.jupiter.api/org/junit/jupiter/api/Assertions.html#assertEquals(int,int)) — 정수의 기대값·실제값 비교.
- [MockitoExtension 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-extensions/mockito-junit-jupiter/src/main/java/org/mockito/junit/jupiter/MockitoExtension.java) — STRICT_STUBS 기본값과 테스트 인스턴스 초기화.
- [ReturnsEmptyValues 5.24.0 소스](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/internal/stubbing/defaultanswers/ReturnsEmptyValues.java) — 비동기 반환 타입 세 가지에서 사용하는 기본 완료값.
- [ReturnsEmptyValues 5.20.0 소스](https://raw.githubusercontent.com/mockito/mockito/v5.20.0/mockito-core/src/main/java/org/mockito/internal/stubbing/defaultanswers/ReturnsEmptyValues.java) — 기본 Answer의 기본형·컬렉션·Optional 처리와 미설정 Future가 `null`이던 경계.
- [Mockito 5.24.0 MockMakers](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/MockMakers.java) — 개별 목의 구현 선택과 subclass의 final 제약.
- [JEP 451](https://openjdk.org/jeps/451) — JVM 시작 시 로드하는 에이전트와 동적 로딩 제한의 적용 범위.
- [Mockito 5.24.0 CapturingMatcher](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/internal/matchers/CapturingMatcher.java) — 인자를 가리키는 참조를 캡처 목록에 저장하는 구현.
- [Mockito 5.24.0 ArgumentMatchers](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/ArgumentMatchers.java) — any·typed any·isNull·nullable의 null 계약.
