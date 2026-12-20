---
category: "Java/테스트와 진단"
tags: ["java", "mockito", "목킹", "단위테스트", "스텁"]
updated: 2026-12-20
---

# Mockito 활용법

## 핵심 정의
Mockito는 외부 API나 저장소 같은 협력 객체(collaborator)를 테스트용 객체인 목(mock)으로 대체한다. 스텁 설정(stubbing)은 목의 반환값이나 예외를 정하고, 호출 검증(`verify`)은 코드가 실행된 뒤 목에 기록된 호출을 확인한다.

[[#Strict Stubbing과 ArgumentCaptor|결제 요청 검증 예제]]에서는 `@Mock`으로 만든 `PaymentGateway` 목을 `@InjectMocks`가 실제 `OrderService`의 생성자에 넣는다. `service.pay(10_000)`을 실행한 뒤 `verify`로 `charge()` 호출을 확인하고 `ArgumentCaptor`로 전달된 금액을 꺼내 비교한다.

DB 커밋은 [[Spring 테스트 트랜잭션과 커밋 검증#flush, clear, commit은 검증 대상이 다르다|쓰기와 커밋을 구분하는 통합 테스트]]로 확인한다.

## 동작 원리 / 구조

### mock vs spy

Jupiter 5.13.4와 Mockito 5.24.0의 테스트 메서드에서 실행한다. `java.util.List`와 `java.util.ArrayList`를 가져온다. `org.mockito.Mockito`의 메서드와 `org.junit.jupiter.api.Assertions.assertEquals`는 정적 임포트한다. 빈 목록의 첫 원소를 읽으면 무엇이 나올까?

```java
List<String> mockedList = mock(List.class);
List<String> spiedList = spy(new ArrayList<>());

when(mockedList.get(0)).thenReturn("first");
doReturn("stubbed").when(spiedList).get(0);

assertEquals("first", mockedList.get(0));
assertEquals("stubbed", spiedList.get(0));
assertEquals(0, spiedList.size());
```

`doReturn`으로 정한 것은 `get(0)`의 응답뿐이다. 원소를 넣지 않았으므로 실제 `size()`는 0이다.

`when(spiedList.get(0)).thenReturn("next")`를 쓰면 **언제 실행했는지**에 따라 결과가 달라진다.

- 위 코드에서 `doReturn` 줄을 이 식으로 **교체**하면 아직 스텁이 없다. `when`의 인자를 구할 때 실제 목록을 읽다가 `IndexOutOfBoundsException`이 발생한다.
- 위 코드 **끝에 추가**하면 기존 스텁이 `"stubbed"`를 반환하므로 새 설정을 등록할 수 있다. 다음 `get(0)`은 `"next"`를 반환한다.

일반 `mock`은 스텁을 설정하지 않은 호출에 기본 응답(Answer)을 돌려준다. [[#미설정 비동기 메서드의 반환값|비동기 메서드의 기본 응답]]은 Mockito 버전에 따라 달라진다. `spy(real)`은 원본 상태를 복사한 별도 객체다. 원본을 바꿨을 때 spy에도 같은 변화가 반영된다고 가정하면 안 된다.

### 목 생성과 스텁 매칭 흐름
```mermaid
sequenceDiagram
    accTitle: 빈 목의 get 호출을 스텁으로 만드는 두 단계
    accDescr: 첫 get(0)은 호출 한 건을 기록하고 null을 반환한다. thenReturn이 이 기록을 지우고 first를 답으로 등록한다. 두 번째 get(0)은 first를 반환하며 이 호출 한 건만 검증 기록에 남는다.
    participant T as 테스트
    participant M as 목 리스트
    participant S as Mockito

    T->>M: mockedList.get(0) 먼저 실행
    M->>S: get(0) 기록
    M-->>T: 기본 응답 null
    T->>S: when으로 직전 호출 선택
    T->>S: thenReturn으로 first 지정
    Note over S: 설정 호출 제거 후<br/>스텁 등록
    T->>M: 다시 get(0)
    M->>S: get(0) 기록
    M-->>T: first 반환
```
첫 `get(0)`은 `when(...)`보다 먼저 실행된다. `thenReturn`은 설정에 쓴 호출을 검증 기록에서 뺀 뒤 스텁을 등록한다.

- `assertEquals` 안에서 `mockedList.get(0)`을 호출해 `"first"`를 읽었다. 이 시점에 `verify(mockedList).get(0)`을 실행하면 한 번의 호출을 확인한다.
- 스텁이 없는 `mockedList.get(1)`은 `null`을 반환한다.

### Strict Stubbing과 ArgumentCaptor

Jupiter 5.13.4와 `org.mockito:mockito-junit-jupiter:5.24.0`을 쓴 `OrderServiceTest.java`다. 결제 요청을 `record`로 선언하므로 Java 16 이상 문법을 사용한다. `MockitoExtension`이 목 객체를 준비하면 결제 게이트웨이 호출 여부를 먼저 확인한 뒤 요청 금액을 검사한다.

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.verify;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock PaymentGateway gateway;
    @InjectMocks OrderService service;
    record PaymentRequest(int amount) {}
    interface PaymentGateway {
        void charge(PaymentRequest request);
    }

    static class OrderService {
        private final PaymentGateway gateway;

        OrderService(PaymentGateway gateway) {
            this.gateway = gateway;
        }

        void pay(int amount) {
            var request = new PaymentRequest(amount);
            gateway.charge(request);
        }
    }

    @Test
    void 결제_요청_금액_검증() {
        service.pay(10_000);

        ArgumentCaptor<PaymentRequest> captor =
                ArgumentCaptor.forClass(PaymentRequest.class);
        verify(gateway).charge(captor.capture());
        assertEquals(10_000, captor.getValue().amount());
    }
}
```
금액이 `10_000`인 요청이 한 번 들어와 검증을 통과한다. `pay()` 본문을 바꿔 호출이 빠지거나 금액이 틀렸을 때와 [[#Q. 추가 결제를 놓치지 않고 횟수와 금액을 함께 검사하려면?|추가 결제가 발생했을 때]]를 비교해 보자.

| `pay()`의 동작 | 처음 실패하는 곳 |
|---|---|
| 아무것도 호출하지 않음 | `verify()`에서 `Wanted but not invoked` |
| `9_000`으로 한 번 호출 | `assertEquals()`에서 기대값 10000, 실제값 9000 |

결제 테스트에는 반환값을 지정한 스텁이 없다. [[#mock vs spy|앞의 목록 테스트]]로 돌아가 `MockitoExtension`을 적용한다. 기본으로 켜진 엄격한 스텁 검사(strict stubbing)는 쓰지 않은 스텁을 찾는다.

`when`과 `doReturn`으로 두 스텁을 등록한 채 단언 세 줄만 지워 보자. [[#Q. 쓰지 않은 스텁은 언제 지워야 할까?|두 스텁을 모두 쓰지 않아]] 테스트가 끝날 때 `UnnecessaryStubbingException`이 발생한다.

Mockito 5.24.0의 `MockitoExtension`을 쓴 테스트에서 위 리스트 목의 `get(0)`을 한 번 호출해 `"first"`를 받았다. 스텁 설정에 `lenient()`를 붙일 때만, 별도 `verify()` 전에 실행한 `verifyNoMoreInteractions(mockedList)`의 결과가 달라졌다.

| 스텁 설정 | 미검증 호출 검사 |
|---|---|
| 일반 | 통과 |
| `lenient()` | `NoInteractionsWanted` |

두 경우 모두 실제 호출 기록은 한 건이었다. `STRICT_STUBS`가 일반 스텁에 매칭된 호출을 자동으로 검증 처리한다. `lenient()`를 쓴 경우에도 `verify(mockedList).get(0)`으로 그 호출을 먼저 검증하면 통과했다.

### 호출 인자 캡처는 상태 스냅샷이 아니다
Mockito 5.24.0의 `ArgumentCaptor`는 인자 객체의 참조를 보관한다. 금액이 `10_000`인 요청을 넘기고 같은 객체의 금액을 `20_000`으로 바꿔 다시 넘겼다. `getAllValues()`에서 두 참조가 같은 객체를 가리켜 금액이 둘 다 `20_000`으로 보였다.

두 호출의 금액을 비교하려면 위의 `PaymentRequest`처럼 호출마다 새 불변 요청을 만들거나 `doAnswer`에서 호출 당시 금액을 기록한다.

### 미설정 비동기 메서드의 반환값

기본 설정의 목에 `CompletableFuture<String> find()`를 선언하고 스텁 없이 호출했다. JDK 25·27에서 Mockito 버전만 바꾸면 결과가 달랐다.

| Mockito | `find()`가 반환한 값 |
|---|---|
| 5.20.0 | `null` |
| 5.24.0 | 이미 완료된 Future. `join()`의 결과가 `null` |

두 버전에서 반환 타입을 `Future`나 `CompletionStage`로 선언해도 같은 차이가 있었다. 테스트하고 싶은 상황이 ‘아직 조회 중’이라면 직접 미완료 Future를 반환하고 완료 시점을 정한다.

Java 16 이상에서는 `Lookup` 인터페이스도 아래처럼 테스트 메서드 안에 선언할 수 있다. `java.util.concurrent.CompletableFuture`를 가져오고 Jupiter의 `assertFalse`, `assertEquals`와 Mockito의 `mock`, `when`을 정적 임포트한다.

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
테스트 클래스 안에 `LegacyClock`과 `fixedTime()`을 함께 둔다. `java.time.Instant`, `org.mockito.MockedStatic`, `org.junit.jupiter.api.Test`를 가져오고 `mockStatic`과 `assertEquals`를 정적 임포트한다. 고정한 시각과 실제 반환값이 같은지 확인한다.

```java
// 테스트 클래스 안의 보조 타입. java.time.Clock에는 정적 now()가 없다.
static class LegacyClock {
    static Instant now() { return Instant.now(); }
}

@Test
void fixedTime() {
    Instant fixedInstant = Instant.parse("2026-09-08T00:00:00Z");
    try (MockedStatic<LegacyClock> mocked = mockStatic(LegacyClock.class)) {
        mocked.when(LegacyClock::now).thenReturn(fixedInstant);
        assertEquals(fixedInstant, LegacyClock.now());
        mocked.verify(LegacyClock::now);
    }
}
```
`MockedStatic`은 [[#Q. `mockStatic()`을 썼는데 워커가 원래 메서드를 호출하는 이유는?|목을 만든 스레드]]에서 `close()`할 때까지 유효하다. 위처럼 try-with-resources를 쓰면 본문에서 예외가 발생해도 목을 닫는다.

## 실무 관점
- **결제 검증**에서는 금액이 `10_000`인 요청이 한 번 있었는지와 [[#Q. 추가 결제를 놓치지 않고 횟수와 금액을 함께 검사하려면?|다른 금액의 요청도 있었는지]]를 구분한다. 추가 결제까지 막아야 한다면 전체 호출 횟수와 각 금액을 확인한다. 내부 메서드 순서까지 고정하면 구현만 바뀌어도 테스트가 깨질 수 있다.
- **DB 접근이나 외부 호출**이 있는 객체를 spy로 감싸면 [[#Q. spy에 스텁만 등록했는데 실제 메서드가 호출된 이유는?|스텁을 설정할 때도 실제 코드가 실행될 수 있다]].
- `@InjectMocks`가 의존성을 찾지 못하면 일부 필드가 `null`로 남을 수 있다. [[#Q. 테스트 필드의 목과 서비스가 쓰는 목이 달라지는 이유는?|테스트 필드와 서비스가 쓰는 목이 같은지]] 불분명하면 생성자를 직접 호출해 조립한다.
- Mockito 5의 기본 인라인 방식은 Byte Buddy로 클래스를 계측해 `final` 클래스와 메서드도 다룬다. 종전 `mockito-inline` 기능이 기본 구현에 포함됐다. 개별 목에 `MockMakers.SUBCLASS`를 선택하면 상속이 필요하므로 `final` 클래스나 메서드를 목으로 바꿀 수 없다.
- Java 21 이상에서는 동적 에이전트 부착 경고와 제한을 피하려면 `mockito-core`를 `-javaagent`로 지정한다. IDE나 빌드 도구가 실제로 **테스트를 실행하는 JVM**에 전달해야 한다. `-XX:-EnableDynamicAgentLoading`으로 동적 로딩을 막은 상태에서 에이전트를 미리 로드하지 않으면 인라인 방식이 초기화 단계에서 실패할 수 있다.
- `any(String.class)`와 `anyString()`은 `null`을 받지 않는다. `null`만 받으려면 `isNull()`, 문자열과 `null`을 모두 받으려면 `nullable(String.class)`를 쓴다. 인자 없는 `any()`는 `null`도 받는다. `null`일 때만 스텁이 적용되지 않으면 `lenient()`를 쓰기 전에 매처를 확인한다.

## 심화 Q&A

### Q. spy에 스텁만 등록했는데 실제 메서드가 호출된 이유는?
`when(spy.method(arg))`의 인자를 평가하려고 먼저 `spy.method(arg)`를 호출한다. 아직 스텁이 없으면 실제 메서드가 실행돼 DB에 쓰거나 외부 요청을 보낼 수 있다. `doReturn(value).when(spy).method(arg)`는 실제 호출 없이 반환값을 등록한다.

### Q. 쓰지 않은 스텁은 언제 지워야 할까?
기대한 호출이 빠졌거나 인자가 달라졌다면 먼저 그 원인을 확인한다. `MockitoExtension`의 엄격한 검사에서 `UnnecessaryStubbingException`이 나더라도 실제 실행 경로에 필요 없는 스텁만 지운다.

[[#mock vs spy|목록 예제]]에 `MockitoExtension`을 적용한다. 스텁 두 개는 그대로 두고 첫 단언 `assertEquals("first", mockedList.get(0));`만 `mockedList.get(1);`로 바꾼다. 나머지 단언은 통과하지만 테스트가 끝날 때 `get(0)`에 등록한 목록 목의 스텁 하나가 미사용으로 보고된다. 어떤 인덱스를 읽어야 하는지부터 확인한다.

공통 `@BeforeEach`의 스텁이 일부 테스트에만 필요하면 해당 테스트로 옮긴다. 공통 설정으로 남겨 둘 이유가 있다면 그 스텁에만 `lenient()`를 적용한다.

### Q. `mockStatic()`을 썼는데 워커가 원래 메서드를 호출하는 이유는?
활성화한 정적 메서드 목은 생성한 스레드에서만 적용된다. 다른 워커에서 실행하면 원래 구현이 호출될 수 있다. `close()`를 빠뜨리면 같은 스레드를 재사용하는 후속 테스트에도 목이 남는다. 비동기 경로에서 정적 호출을 대체해야 한다면 주입 가능한 객체로 감싸는 방법을 검토한다.

### Q. 추가 결제를 놓치지 않고 횟수와 금액을 함께 검사하려면?
`verify(mock, times(n))`으로 호출 횟수를 정하고 `ArgumentCaptor`로 각 요청을 받는다. 결제 예제에서 `service.pay(10_000)` 뒤에 `service.pay(9_000)`을 한 번 더 호출해 보자.

`verify(gateway).charge(new PaymentRequest(10_000))`은 여전히 통과한다. 기본 검증 횟수 1회는 **지정한 인자와 일치한 호출**만 세기 때문에 다른 금액의 추가 결제는 놓친다.

`verify(gateway).charge(captor.capture())`는 두 요청 모두 조건에 맞아 `TooManyActualInvocations`로 실패한다. 두 결제 모두 의도했다면 `verify(gateway, times(2)).charge(captor.capture())`로 검증한다. Mockito 5.24.0에서 캡처한 값은 `PaymentRequest` 객체다. 각 요청의 `amount()`로 금액을 읽었다.

```text
getValue() → 마지막 요청
  amount() → 9000

getAllValues() → 요청 두 건
  각 amount() → [10000, 9000]
```

마지막 금액만 검사하면 첫 결제의 금액이 바뀌어도 알아내지 못한다.

### Q. `void` 메서드나 예외를 던지는 메서드는 어떻게 스텁하는가?
`names.clear()`는 `void`라서 `when()`의 인자로 넘길 수 없다. 던질 예외를 `doThrow()`로 정하고 `.when(names).clear()`로 호출을 지정한다. 인자를 읽거나 콜백을 흉내 낼 때는 같은 순서로 `doAnswer()`를 쓴다.

앞의 목록 예제와 같은 테스트 클래스에 Jupiter의 `assertThrows`도 정적 임포트한다. 아래 코드는 새 테스트 메서드에 넣는다.

```java
List<?> names = mock(List.class);
doThrow(new IllegalStateException("closed"))
        .when(names).clear();
assertThrows(IllegalStateException.class, names::clear);
verify(names).clear();
```

설정에 쓴 `clear()`는 스텁을 등록한다. `assertThrows` 안의 `clear()`가 예외로 끝나도 그 호출은 한 번으로 검증된다.

### Q. 테스트 필드의 목과 서비스가 쓰는 목이 달라지는 이유는?
병렬 테스트가 같은 필드에 목과 서비스를 담으면 한 테스트가 준비한 목을 다른 테스트가 바꿀 수 있다. `PER_METHOD`로 인스턴스를 나누고 각 테스트가 쓰는 스텁을 해당 테스트에서 준비한다.

**순차 실행인데도 두 번째 결제 검증만 실패한다면?** Jupiter 5.13.4와 Mockito 5.24.0에서 [[#Strict Stubbing과 ArgumentCaptor|OrderServiceTest의 결제 요청 검증]]을 두 번 반복한다. 다음 두 애노테이션은 `org.junit.jupiter.api`에서 가져온다.

1. 클래스에 `@TestInstance(TestInstance.Lifecycle.PER_CLASS)`를 붙인다.
2. 메서드의 `@Test`를 `@RepeatedTest(2)`로 바꾼다.

테스트 필드와 서비스 내부의 목이 같은지 확인한다. `org.mockito.Mockito.mockingDetails`를 정적 임포트하고 `service.pay(10_000);` 직후, 검증이 실패하기 전에 아래 코드를 넣는다.

```java
var field = mockingDetails(gateway);
var injected = mockingDetails(service.gateway);
System.out.println(gateway == service.gateway);
System.out.println(field.getInvocations().size());
System.out.println(injected.getInvocations().size());
```

첫 목을 A, 새 목을 B라고 하자. JDK 25·27에서 각 반복마다 같은 객체인지, 두 목에 각각 몇 건이 기록됐는지를 차례로 출력했다.

| 반복 | 동일 여부 | 테스트 필드 | 서비스 내부 |
|---|---|---|---|
| 1 | `true` | A, 1회 | A, 1회 |
| 2 | `false` | B, 0회 | A, 2회 |

`MockitoExtension`은 두 번째 실행 전에 `@Mock gateway`를 새 목 B로 바꿨다. `@InjectMocks`는 기존 `service`를 재사용했고 생성자가 받은 `final` 필드는 A를 유지했다. 두 번째 `verify(gateway)`가 B에서 호출을 찾지 못해 `Wanted but not invoked`로 실패했다.

[[JUnit5 심화와 테스트 전략#테스트 생명주기(Lifecycle)|기본 생명주기 PER_METHOD]]로 바꾸자 두 번 모두 통과했다. `PER_CLASS`를 유지할 때도 `service` 필드에서 `@InjectMocks`를 빼고 `@BeforeEach`마다 `service = new OrderService(gateway)`로 조립하면 순차 실행 두 건이 통과했다. 이 방법도 병렬로 같은 필드에 쓰는 문제는 남는다.

## 관련 개념
- [JUnit5 심화와 테스트 전략](JUnit5%20심화와%20테스트%20전략.md)
- [단위 테스트와 통합 테스트 경계](../../Spring/테스트%20전략/단위%20테스트와%20통합%20테스트%20경계.md)
- [MockMvc](../../Spring/테스트%20전략/MockMvc.md)

## 참고 자료

### 목의 종류와 JVM 설정

- [Mockito 5.24.0 API 소스](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/Mockito.java) — 기본 inline 구현, spy 상태 복사, `doReturn`과 `verify`의 기본 검증 횟수, 테스트 JVM에서의 에이전트 설정.
- [Mockito 5.24.0 MockMakers](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/MockMakers.java) — 개별 목의 구현 선택과 subclass의 final 제약.
- [JEP 451](https://openjdk.org/jeps/451) — JVM 시작 시 로드하는 에이전트와 동적 로딩 제한의 적용 범위.
- [JLS 16 §14.3](https://docs.oracle.com/javase/specs/jls/se16/html/jls-14.html#jls-14.3)와 [JEP 395](https://openjdk.org/jeps/395) — 블록 안의 인터페이스 선언과 레코드 도입.

### 호출 기록과 스텁 매칭

- [MockHandlerImpl 5.24.0](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/handler/MockHandlerImpl.java#L85-L103) — 호출 기록과 스텁 후보 등록.
- [MockitoCore 5.24.0](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/MockitoCore.java#L140-L150) — when에서 직전 스텁 대상을 읽는 흐름.
- [Mockito 5.24.0 InvocationContainerImpl](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/stubbing/InvocationContainerImpl.java#L50-L62) — 스텁 등록에 사용한 호출을 검증 기록에서 제거하는 경로.
- [MockitoExtension 5.24.0](https://github.com/mockito/mockito/blob/v5.24.0/mockito-extensions/mockito-junit-jupiter/src/main/java/org/mockito/junit/jupiter/MockitoExtension.java#L129-L161) — STRICT_STUBS 기본값과 테스트 인스턴스 초기화.
- [Mockito 5.24.0 Strictness](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/quality/Strictness.java) · [스텁 매칭 구현](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/junit/DefaultStubbingLookupListener.java#L39-L65) — strict stubbing에서 매칭된 호출의 자동 검증.
- [Mockito 5.24.0 UnnecessaryStubbingException](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/exceptions/misusing/UnnecessaryStubbingException.java#L12-L21) — 사용되지 않은 스텁과 검사 예외를 지정할 수 있는 범위.

### 인자 검증과 호출 횟수

- [Mockito 5.24.0 ArgumentMatchers](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/ArgumentMatchers.java) — any·typed any·isNull·nullable의 null 계약.
- [Mockito 5.24.0 ArgumentCaptor](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/ArgumentCaptor.java) — 호출 검증 때 `capture()`로 기록한 인자와 `getValue()`·`getAllValues()` 조회.
- [Mockito 5.24.0 CapturingMatcher](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/matchers/CapturingMatcher.java#L74-L83) — 인자를 가리키는 참조를 캡처 목록에 저장하는 구현.
- [MockingDetails 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/MockingDetails.java) — `getInvocations()`로 특정 목에 기록된 호출 조회.
- [JUnit Jupiter 5.13.4 Assertions.assertEquals](https://docs.junit.org/5.13.4/api/org.junit.jupiter.api/org/junit/jupiter/api/Assertions.html#assertEquals(int,int)) — 정수의 기대값·실제값 비교.

### 비동기 반환값과 목의 적용 범위

- [ReturnsEmptyValues 5.24.0 소스](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/stubbing/defaultanswers/ReturnsEmptyValues.java#L167-L171) — `CompletableFuture`·`CompletionStage`·`Future`를 반환하는 메서드에 스텁이 없을 때 `CompletableFuture.completedFuture(null)`을 돌려주는 분기.
- [ReturnsEmptyValues 5.20.0 소스](https://github.com/mockito/mockito/blob/v5.20.0/mockito-core/src/main/java/org/mockito/internal/stubbing/defaultanswers/ReturnsEmptyValues.java#L109-L201) — 기본형·컬렉션·`Optional`의 기본값과 별도 분기가 없는 `Future`의 `null` 반환 경로.
- [MockedStatic 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/MockedStatic.java) — 생성 스레드의 정적 목 범위와 close 수명.
- [InjectMocks 5.24.0](https://raw.githubusercontent.com/mockito/mockito/v5.24.0/mockito-core/src/main/java/org/mockito/InjectMocks.java) — 생성자·세터·필드 주입 순서와 `final` 필드 제외.
- [Mockito 5.24.0 FieldInitializer](https://github.com/mockito/mockito/blob/v5.24.0/mockito-core/src/main/java/org/mockito/internal/util/reflection/FieldInitializer.java#L139-L145) — 초기화 대상 필드에 이미 들어 있는 인스턴스를 반환하는 경로.
