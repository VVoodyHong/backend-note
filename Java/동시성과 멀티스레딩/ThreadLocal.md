---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "threadlocal", "concurrency", "memory-leak"]
aliases: ["스레드 로컬"]
updated: 2026-12-20
---

# ThreadLocal

## 핵심 정의
`ThreadLocal<T>`로 같은 키를 읽어도 각 스레드는 자신에게 저장된 값을 받는다. 예를 들어 요청을 처리하는 스레드의 로그 추적 ID를 저장해 두면, 같은 스레드에서 실행한 하위 메서드도 그 ID를 읽을 수 있다.

스레드별로 구분되는 것은 키와 값의 연결이다. 여러 스레드가 [[#Q. 같은 `ThreadLocal`을 쓰면 저장한 배열도 스레드마다 분리되는가?|같은 가변 객체를 값으로 저장했다면]] 그 객체를 바꾸는 연산은 별도로 동기화한다.

호출자가 정한 문맥을 호출 범위 안에서만 읽으면 된다면 Java 25에서 정식화된 [[ScopedValue#중첩 호출에서 보이는 요청 ID|ScopedValue의 바인딩 복원]]과 비교한다.

## 동작 원리 / 구조

| 같은 `traceId`에 값을 쓴 워커 | 그 워커의 `get()` 결과 |
|---|---|
| A가 `set("R1")` | `"R1"` |
| B가 `set("R2")` | `"R2"` |
| A가 `remove()`한 뒤 | A는 기본값 `null`, B는 계속 `"R2"` |

`ThreadLocal`의 값은 `ThreadLocal` 객체 자체가 아니라 각 `Thread` 객체 내부의 `ThreadLocalMap`에 저장된다. 이 맵의 키가 `ThreadLocal` 인스턴스(정확히는 그 인스턴스를 가리키는 약한 참조, `WeakReference`)이고 값이 실제 데이터다.

```java
public class RequestContext {
    private static final ThreadLocal<String> traceId = new ThreadLocal<>();

    public static void set(String id) { traceId.set(id); }
    public static String get() { return traceId.get(); }
    public static void clear() { traceId.remove(); } // 이 요청이 설정한 바인딩을 정리
}
```

- `set(value)`: 현재 스레드의 `ThreadLocalMap`에 `(this, value)`를 저장.
- `get()`: 현재 스레드에 값이 없으면 `initialValue()`(기본 `null`)로 초기화한 뒤 값을 반환한다.
- `remove()`: 현재 스레드의 항목을 제거한다. 다음 `get()`은 다시 초기화한다. `set(null)`은 값으로 `null`을 저장하므로 다음 `get()`에서 초기화하지 않는다.

초기값이 `null`이면 `set(null)`과 `remove()`의 차이가 잘 보이지 않는다. 초기화 함수가 문자열을 돌려주게 하고 **같은 스레드에서** 세 번 읽어 보자. JShell에서는 중괄호까지 한 블록으로 실행한다.

```java
{
    var trace = ThreadLocal.withInitial(() -> "새 요청");
    System.out.println(trace.get()); // 새 요청
    trace.set(null);
    System.out.println(trace.get()); // null
    trace.remove();
    System.out.println(trace.get()); // 새 요청
}
```

하나의 워커가 요청을 연달아 처리한다고 하자. 첫 요청이 `set("R1")` 뒤 정리를 건너뛰면, 다음 요청이 값을 설정하기 전의 `get()`도 `"R1"`을 읽는다. 첫 요청의 `finally`에서 `clear()`를 실행하면 같은 위치에서 기본값 `null`을 읽는다.

`InheritableThreadLocal`은 자식 스레드를 만드는 시점의 부모 값으로 자식의 초기 바인딩을 정한다. 생성된 스레드를 나중에 `start()`하더라도 그 사이에 부모 바인딩을 바꾼 결과는 다시 상속하지 않는다.

## 실무 관점
최상위 요청이 처음 만든 문맥은 요청이 끝날 때 지운다. 위 `RequestContext`를 선언한 JShell에서 아래 메서드를 추가한다. 같은 스레드에서 `task.run()`이 예외를 던져도 `finally`가 `clear()`를 호출해 다음 요청에 값이 남지 않는다.

```java
void request(String id, Runnable task) {
    RequestContext.set(id);
    try {
        task.run();
    } finally {
        RequestContext.clear();
    }
}
```

- Spring MVC의 `RequestContextHolder`는 요청 속성을 스레드에 연결한다. `@Async` 등으로 다른 워커에 넘길 때 필요한 값은 작업 인자나 `TaskDecorator`로 전달한다.
- 로그에 추적 ID를 담는 MDC(Mapped Diagnostic Context)는 로깅 구현에 따라 동작이 달라진다. SLF4J 2.0.20과 Logback 1.6.8에서 제출 스레드가 `R1`을 넣어도 단일 워커는 `null`을 읽었다. ID를 전달해 워커가 직접 설정하자 `R1`을 읽었고, `finally`에서 지운 뒤 다음 작업은 `null`을 읽었다.
- 가상 스레드마다 큰 값을 따로 보관하면 동시에 살아 있는 스레드 수만큼 메모리 사용량이 늘 수 있다. 읽기 전용 문맥이라면 [[ScopedValue#중첩 호출에서 보이는 요청 ID|범위를 벗어날 때 바인딩이 풀리는 ScopedValue]]도 검토한다.
- 요청 ID를 메서드마다 암묵적으로 읽으면 호출에 필요한 값이 시그니처에 드러나지 않는다. 호출자가 직접 전달해도 될 값인지 먼저 살핀다.
- 스레드마다 `SimpleDateFormat`을 보관하던 날짜 포맷터는 여러 스레드가 공유할 수 있는 `DateTimeFormatter`로 바꿀 수 있다.

### 중첩 호출에서는 정리보다 이전 문맥 복원이 먼저다
[[#동작 원리 / 구조|RequestContext 클래스]]와 [[#실무 관점|최상위 요청을 처리하는 request]]를 선언한 JShell에 아래 메서드를 추가한다. 이미 `R1`을 쓰던 스레드가 잠시 `R2`로 바꿨다면 안쪽 작업이 끝날 때 `R1`을 돌려놓는다. 이 예제에서 기본값 `null`은 ‘문맥 없음’이다.

```java
void nested(String id, Runnable task) {
    String previous = RequestContext.get();
    RequestContext.set(id);
    try {
        task.run();
    } finally {
        if (previous == null) RequestContext.clear();
        else RequestContext.set(previous);
    }
}
```

같은 스레드에서 바깥 요청, 안쪽 작업, 바깥 요청 복귀, 전체 종료 순으로 읽는다. 중괄호까지 한 번에 실행하면 `R1 → R2 → R1 → null`이 출력된다.

```java
{
    Runnable show = () -> System.out.println(RequestContext.get());
    request("R1", () -> {
        show.run();
        nested("R2", show);
        show.run();
    });
    show.run();
}
```

이제 `nested("R2", show);`만 `request("R2", show);`로 바꾸고 마지막 블록을 다시 실행한다. 세 번째 값이 `null`로 달라진다. 안쪽 `finally`가 바깥 요청의 값까지 지웠다.

`get()`은 처음 읽을 때 초기값을 만든다. `null`도 유효한 값이거나 `withInitial`의 초기화 여부까지 보존해야 한다면 이전 값만으로 두 상태를 구분할 수 없다. 이때는 문맥의 유무를 따로 기록한다.

#### 풀이 가득 찼을 때만 요청 ID가 사라진다면

제출자가 `ThreadLocal`과 `ScopedValue`에 각각 `R1`을 두고 `supplyAsync`로 D를 제출했다. D는 두 값을 읽고 `ThreadLocal`만 `D`로 바꾼 뒤 `finally`에서 `remove()`를 호출했다. Oracle JDK 25·27에서 [[ExecutorService와 스레드 풀#Q. `CallerRunsPolicy`가 배압 제어 수단으로 동작하는 원리는 무엇인가?|같은 설정의 풀에 CallerRunsPolicy를 적용하고]] 부하만 바꿨다.

- **D만 제출**하면 새 워커에서 `ThreadLocal`은 `null`이고 `ScopedValue`는 바인딩되지 않았다. `join()` 뒤 제출자에게는 두 값 모두 `R1`이 남았다.
- **A·C가 워커 둘을 쓰고 B가 큐를 채우면** 제출자가 D를 직접 실행해 두 값 모두 `R1`을 읽었다. `join()` 뒤 제출자의 `ThreadLocal`은 `null`이었고 `ScopedValue`는 그대로 `R1`이었다.

둘째 경우 D는 제출자 안의 중첩 호출이다. 위 `nested`처럼 원래 값을 복원해야 한다.

## 심화 Q&A

### Q. `ThreadLocalMap`의 키가 약한 참조여도 값이 남는 이유는?
OpenJDK 25에서 `ThreadLocalMap`의 항목은 키를 약하게, 값을 강하게 참조한다. 워커가 살아 있으면 맵과 항목을 거쳐 값으로 이어지는 강한 참조가 남을 수 있다.

```text
살아 있는 워커
└─ ThreadLocalMap
   └─ Entry
      ├─ 약한 참조 → ThreadLocal 키
      └─ 강한 참조 → 값
```

GC가 키에 약하게만 도달할 수 있다고 판단하면 약한 참조를 지운다. 어느 GC에서 지울지는 정해져 있지 않다. 이후 그 항목에서 키를 읽으면 `null`이지만 값은 남아 있다.

같은 워커가 다른 키로 `get()`·`set()`·`remove()`를 호출하면 맵에서 키가 `null`인 항목을 지우기도 한다. 매번 맵 전체를 정리하지는 않는다. 지우지 않은 값은 워커가 종료될 때까지 남을 수 있어 오래 쓰는 워커에 값이 쌓이기도 한다.

값의 수명을 소유한 작업은 키에 접근할 수 있을 때 같은 워커의 `finally`에서 `remove()`를 호출한다. [[#실무 관점|요청이 설정한 값을 제거하는 코드]]

### Q. `InheritableThreadLocal`은 제출할 때마다 상속되는가?
상속 시점은 워커를 생성할 때다. 위의 `traceId`를 `InheritableThreadLocal`로 바꾸고, 제출 스레드에 `R1`이 있을 때 첫 제출로 단일 워커를 생성했다고 하자.

- 첫 작업은 `R1`을 읽는다. 제출 스레드가 `R2`로 바꿔도 같은 워커의 두 번째 작업은 여전히 `R1`을 읽는다.
- 요청 문맥을 설정하기 전에 워커를 미리 만들면 두 작업 모두 기본값 `null`을 읽을 수 있다.

기본 `childValue`는 자식 스레드를 만들 때 값의 참조를 복사한다. `Thread.ofVirtual().unstarted(...)`로 자식을 만든 뒤 부모가 `set()`으로 다른 리스트를 지정해도 자식은 처음 받은 참조를 유지한다.

부모에 리스트 `[A]`를 넣었다. 자식을 **생성한 뒤 시작하기 전**에 부모가 두 번 변경한다. 아래 값은 각 스레드가 상속 키로 가리키는 리스트다.

| 순서 | 부모 | 자식 |
|---|---|---|
| 자식 생성 | `[A]` | 같은 `[A]` |
| 부모가 기존 리스트에 B 추가 | `[A, B]` | 같은 `[A, B]` |
| 부모가 `set`으로 새 리스트 지정 | `[X]` | `[A, B]` |
| 자식이 실행돼 C 추가 | `[X]` | `[A, B, C]` |

부모가 자식의 `join()`에서 돌아온 뒤 상속 키를 읽으면 `[X]`다. 별도로 보관했던 기존 리스트에서는 자식이 추가한 C도 보인다.

가상 스레드를 작업마다 하나씩 만들어도 생성 시점의 상속은 기본으로 켜져 있다. 부모에 `req-7`을 넣고 새 가상 스레드만 상속을 끄면 그 스레드에서는 `null`을 읽는다. Java 21 이상 JShell에서 확인할 수 있다.

```java
var request = new InheritableThreadLocal<String>();
var threads = Thread.ofVirtual();
threads.inheritInheritableThreadLocals(false);
var factory = threads.factory();
try (var pool = Executors.newThreadPerTaskExecutor(factory)) {
    request.set("req-7");
    System.out.println(request.get()); // req-7
    String child = pool.submit(() -> request.get()).get();
    System.out.println(child); // null
} finally {
    request.remove();
}
```

### Q. 요청 값은 누가 원래대로 돌려놓을까?
`ThreadLocal`은 호출자가 직접 정리한다. `set()`으로 값을 설정했다면 같은 스레드가 다음 일을 맡기 전에 `remove()`하거나 바깥 값을 복원한다.

`ScopedValue`(JEP 506)는 `ScopedValue.where(key, value).run(...)` 범위를 벗어나면 바깥 바인딩을 자동으로 복원한다. 이때 다른 곳에 저장한 참조나 값 객체의 변경까지 되돌리지는 않는다.

자식에게 바인딩을 물려주는 기능은 `StructuredTaskScope` 같은 구조화된 경로에서 지원한다. 임의의 `Thread`나 `Executor`에서의 결과는 [[ScopedValue#Q. 실행기에 제출한 작업도 요청 ID를 읽을 수 있는가?|요청 ID를 읽는 실행기 비교]]를 참고한다.

### Q. 워커에서 요청 ID를 읽으려면 언제 값을 복사해야 하는가?
제출 스레드에서 필요한 값을 캡처하고 작업을 실행하는 스레드에서 잠시 바인딩한다. Spring의 `ThreadPoolTaskExecutor`는 `TaskDecorator`에 실행할 작업을 넘긴 뒤 풀에 제출한다. `decorate()`와 그 메서드가 반환한 `Runnable`의 실행 시점을 나누어야 한다.

Spring Framework 7.0.9·7.1.0에서 워커 하나를 먼저 기다리게 했다. 제출자는 요청 ID `R1`을 넣어 둔 상태로 작업을 큐에 제출했다. 자기 ID를 `R2`로 바꾼 뒤에야 워커가 대기 작업을 실행하게 했다.

| `traceId.get()`으로 값을 읽은 위치 | 작업에서 읽은 ID |
|---|---|
| 작업을 큐에 넣기 전 `decorate()`에서 캡처 | `R1` |
| 반환된 `Runnable` 안에서 워커가 읽음 | `null` |

두 경우 모두 제출자의 값은 `R2`였다. 먼저 캡처한 값은 작업이 큐에서 기다리는 동안에도 유지된다. 바인딩을 마친 뒤에는 [[#중첩 호출에서는 정리보다 이전 문맥 복원이 먼저다|실행 스레드의 이전 문맥]]을 복원한다. 업무 값은 메서드 인자로 명시할 수 있고, 리액티브 체인의 문맥은 Reactor Context에 둘 수 있다.

### Q. 같은 `ThreadLocal`을 쓰면 저장한 배열도 스레드마다 분리되는가?
스레드마다 바인딩이 따로 있어도 같은 배열을 저장하면 그 배열은 공유한다. JBR 25와 Oracle JDK 27에서 `new ThreadLocal<int[]>()`로 키를 하나 만들었다.

1. `main`이 배열 `a = new int[]{1}`을 키에 저장했다.
2. 새 가상 스레드에서 처음 `get()`한 값은 `null`이었다. 이 스레드도 `set(a)`를 한 뒤 `get()[0] = 2`를 실행하고 `remove()`했다.
3. `main`이 `join()`으로 종료를 기다린 뒤 `get()[0]`을 읽자 2였다.

`remove()`로 지운 것은 가상 스레드 쪽 바인딩이다. 배열을 동시에 수정해야 한다면 별도 동기화가 필요하다.

## 관련 개념
- [메모리 누수](../JVM과%20메모리%20관리/메모리%20누수.md) — 워커를 재사용할 때 이전 요청의 값이 남는 경로를 찾는다.
- [가상 스레드](가상%20스레드.md)
- [ScopedValue](ScopedValue.md)
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md) — 워커와 큐가 모두 차면 `CallerRunsPolicy`는 작업 D를 어느 스레드에서 실행할까?

## 참고 자료

### 스레드별 값과 상속

- [Java SE 25 ThreadLocal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ThreadLocal.html) — get·initialValue·set·remove와 제거 후 재초기화.
- [OpenJDK jdk-25-ga ThreadLocal](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/lang/ThreadLocal.java) — 약한 키·강한 값과 접근 경로별 stale entry 정리.
- [Java SE 25 InheritableThreadLocal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/InheritableThreadLocal.html) — 생성 시 상속과 기본 `childValue`의 참조 공유.
- [Java SE 25 Thread.Builder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.Builder.html) — `inheritInheritableThreadLocals`의 기본값과 설정.
- [Java SE 25 Executors](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executors.html) — 지정 팩토리 또는 가상 스레드를 사용하는 작업별 실행기.

### 호출 범위와 요청 문맥

- [Java SE 25 ThreadPoolExecutor.CallerRunsPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.CallerRunsPolicy.html) — 호출 스레드 실행 시 기존 문맥이 있을 수 있는 경계.
- [Java SE 25 ScopedValue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html) — 동적 바인딩·재바인딩·구조화된 상속.
- [JEP 506](https://openjdk.org/jeps/506) — 버전 이력·Java 25 정식화.
- [Java SE 27 ScopedValue](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/ScopedValue.html) — 중첩 재바인딩과 예외 종료 시 복원, 일반 Thread의 비상속.
- [Spring Framework 7.1.0 RequestContextHolder](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/RequestContextHolder.java) — 요청 속성을 현재 스레드에 연결하는 두 저장소.
- [Spring Framework 7.1.0 ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java#L284-L293) — 스레드 풀에 제출하기 전에 `TaskDecorator`를 호출하는 위치.
- [SLF4J MDC](https://www.slf4j.org/api/org/slf4j/MDC.html) — 로깅 구현에 위임하는 API와 현재 스레드의 문맥.
