---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "concurrency", "scopedvalue", "virtual-thread", "threadlocal"]
aliases: ["범위 지정 값"]
updated: 2026-12-20
---

# ScopedValue

## 핵심 정의
`ScopedValue`는 호출자가 정한 값을 그 호출 아래에서 읽을 수 있게 하는 키다. 예를 들어 요청 처리기가 키에 요청 ID `R1`을 연결(바인딩)하면 서비스 메서드는 인수로 받지 않아도 같은 키에서 `R1`을 읽을 수 있다.

값이 보이는 동안을 **동적 범위**라고 한다. 중첩 호출이 끝나거나 예외로 빠져나오면 [[#중첩 호출에서 보이는 요청 ID|이전 바인딩이 복원된다]]. 키가 가리키는 객체의 내부 상태까지 불변이 되지는 않는다.

Java 25에서 정식 기능이 됐고 플랫폼 스레드와 가상 스레드 모두 지원한다. 이 노트는 Java SE 27 계약을 기준으로 한다.

## 동작 원리 / 구조

Java 25 이상 기본 JShell에서 아래 클래스를 선언한다. `RequestContext.handle("R1")`은 요청 ID를 바인딩하고 같은 스레드에서 `service()`를 호출해 `"request=R1"`을 반환한다.

```java
final class RequestContext {
    private static final ScopedValue<String> REQUEST_ID =
        ScopedValue.newInstance();

    static String handle(String id) {
        return ScopedValue.where(REQUEST_ID, id).call(() -> service());
    }

    static String service() {
        return "request=" + REQUEST_ID.get();
    }
}
```

`where()`는 키와 값의 매핑을 담은 `ScopedValue.Carrier`를 반환한다. `run()` 또는 `call()`을 실행하는 동안 그 매핑이 현재 스레드에 바인딩된다. 키는 정적 필드여도 두 요청이 같은 키를 다른 값에 바인딩할 수 있다. 바인딩되지 않은 키에 `get()`을 호출하면 `NoSuchElementException`이 발생한다. 값이 선택적이면 `isBound()`나 `orElse()`로 처리한다.

같은 JShell에서 이번에는 `RequestContext.service()`를 직접 호출하면 `NoSuchElementException`이 발생한다. 앞선 `handle`의 `call()`이 끝나면서 `R1`의 바인딩도 끝났기 때문이다.

`RequestContext.handle(null)`도 키에 값을 바인딩한다. `isBound()`는 `true`이고 `get()`과 `orElse("미지정")`은 모두 `null`이다. 그래서 `service()`가 `"request=null"`을 반환한다. `orElse("미지정")`은 바인딩이 없을 때만 기본값을 쓴다.

기본값 자리에 `null`을 넘기는 경우는 다르다. Java 25·27에서 `orElse(null)`은 `R1`이 바인딩돼 있어도 `NullPointerException`을 던진다.

### 중첩 호출에서 보이는 요청 ID

아직 요청 ID가 없는 스레드에서 `ScopedValue.where(REQUEST_ID, "R1")`으로 키와 값을 묶은 `Carrier`를 만들었다. 이때는 `R1`이 보이지 않는다. 바깥 `run()`으로 실행을 시작한 뒤, 안쪽 `run()`에서 `R2`를 바인딩해 `service()`를 한 번 더 호출한다.

```text
R1의 Carrier 생성 → 바인딩 없음
바깥 run 시작 → R1
  service() → request=R1
  안쪽 run 시작 → R2
    service() → request=R2
  안쪽 run 종료 → R1 복귀
  service() → request=R1
바깥 run 종료 → 바인딩 없음
```

JBR 25.0.3과 Oracle JDK 27.0.1.1에서 안쪽 `run()`이 정상 종료한 경우와 바깥에서 그 예외를 잡은 경우의 값이 같았다. 복귀하면 바깥의 `R1`을 읽고, 그 실행까지 끝나면 바인딩이 사라진다.

### Carrier 구성과 수명
`ScopedValue.Carrier`는 명시적으로 추가한 키와 값만 담는다. [[가상 스레드#동작 원리 / 구조|캐리어 스레드]]는 가상 스레드를 실행하는 플랫폼 스레드를 뜻한다. `carrier.where(KEY, value)`로 키를 추가하면 새 Carrier가 만들어진다. `carrier = carrier.where(KEY, value)`처럼 반환된 객체로 바인딩한다(Java SE 25·27).

`base = ScopedValue.where(REQUEST_ID, "R1")`로 시작해 `extended = base.where(REGION, "서울")`로 지역을 추가하자. 두 Carrier 모두 `REQUEST_ID`는 `"R1"`이다. 바깥에서 `REGION`을 바인딩하지 않았다면 지역만 다르다.

- `base.call(() -> REGION.orElse("미지정"))`은 `"미지정"`을 반환한다.
- `extended.call(REGION::get)`은 `"서울"`을 반환한다.

`run()`이 끝난 뒤 바인딩과 값에 각각 무엇이 남는지 Java 25 이상 JShell에서 확인할 수 있다.

```java
var key = ScopedValue.<List<String>>newInstance();
var ids = new ArrayList<>(List.of("A"));
ScopedValue.where(key, ids).run(() -> key.get().add("B"));
System.out.println(key.isBound()); // false
System.out.println(ids);           // [A, B]
```

바깥쪽에서 보관한 `ids`에는 B가 남았다. 바인딩은 끝났어도 안팎에서 같은 목록을 참조했기 때문이다. Carrier를 정적 필드나 대기 작업에 보관하면 그 매핑도 값을 계속 참조한다. 하위 호출에서 목록을 바꾸지 못하게 하려면 [[불변 객체#입력 목록을 복사한 일정표|입력 목록을 복사하는 경계]]를 정한다.

### 중첩과 전파
- 중첩한 `where(KEY, otherValue).run(...)` 안에서는 새 값이 보이고 종료 후 바깥 값이 복원된다. 안쪽에서 예외가 발생해도 복원된다. 바깥 바인딩을 영구 갱신하는 `set()`은 없다.
- `Thread.start()`, `Thread.ofVirtual().start()`로 시작한 스레드는 현재 바인딩을 자동 상속하지 않는다. 실행기의 다른 작업 스레드로 제출할 때도 자동 전파를 기대하지 않는다. 호출 스레드에서 즉시 실행하는 작업이 현재 스코프의 값을 읽는 것과는 구분한다.
- `StructuredTaskScope`는 생성할 때의 바인딩을 캡처하고 그 범위에서 fork한 자식에게 상속한다. **ScopedValue는 정식 API지만 StructuredTaskScope는 Java 27에서도 일곱 번째 프리뷰**다. 두 API의 안정성·컴파일 옵션을 혼동하지 않는다.
- Java SE 25·27에서 새 중첩 바인딩 안에서는 바깥에서 연 스코프의 `fork()`를 호출할 수 없다. 자식이 공유할 문맥을 먼저 바인딩한 다음 그 범위 안에서 스코프를 열고 닫는다. 한 자식의 하위 호출에만 문맥이 필요하면 자식 작업 내부에서 새 범위를 연다.

`main`이 `R1`에 바인딩된 상태에서 스코프를 열고, 새로 `R1`을 바인딩한 안쪽에서 `fork()`를 호출하면 `StructureViolationException`이 발생한다. 문자열 내용이 같아도 바인딩 범위가 달라졌기 때문이다.

세 환경 모두 `allSuccessfulOrThrow()`가 바인딩을 검사하기 전에 하위 작업을 Joiner에 등록했다. 바깥으로 돌아와 유효한 작업을 하나 더 제출해도 앞서 등록된 작업은 값을 제공하지 못했다. 버전마다 `IllegalStateException`을 관찰한 시점이 달랐다.

- JDK 25.0.2와 JBR 25.0.3에서는 `join()`이 결과 스트림을 반환했다. 이를 소비하며 `Subtask::get`을 호출할 때 실패했다.
- Oracle JDK 27.0.1.1에서는 결과 목록을 만드는 `join()`에서 바로 실패했다.

실패한 스코프는 닫고, 올바른 바인딩에서 새 스코프를 연다.

## 실무 관점
- 키에 접근할 수 있는 코드만 값을 읽거나 중첩 바인딩을 만들 수 있다. 키는 필요한 범위에만 노출하고, 필요하면 값을 읽는 메서드만 공개한다.
- 위 `ids`를 `record` 필드에 그대로 넣어도 같은 목록을 가리킨다. 하위 호출이 B를 추가하면 바깥에서도 `[A, B]`가 보인다. 대신 `[A]`일 때 `List.copyOf(ids)`를 담으면 원본에 B를 추가해도 복사본은 `[A]`다. 복사본에 직접 추가하면 `UnsupportedOperationException`이 난다. 여러 작업이 같은 가변 목록을 수정해야 한다면 변경을 동기화한다.
- 명시적 인자 전달이 간단한 관계에서는 인자를 우선 사용한다. ScopedValue도 숨은 입력이므로 깊은 호출 계층에서 반복 전달이 실제 부담인 문맥에 적용한다.
- Spring의 기존 `ThreadLocal` 기반 트랜잭션·보안 문맥이나 로그에 추적 ID를 담는 MDC가 자동 전환되는 것은 아니다. 비동기 경계에서 어떤 문맥을 전파할지 각각의 통합 API와 수명을 확인한다.

## 심화 Q&A

### Q. ThreadLocal의 remove 누락이 사라지면 메모리 누수도 없어지는가?
바인딩 수명은 run/call 종료에 맞춰 정리되지만, 값이나 값에서 꺼낸 참조를 정적 컬렉션·캐시·미완료 작업에 저장하면 계속 살아 있다. 끝나지 않는 스코프도 값을 오래 보유한다. 자동 바인딩 정리와 객체의 모든 참조 제거는 다르다.

### Q. 중첩 바인딩을 허용하는데 왜 단방향 데이터 전달이라고 하는가?
안쪽 호출은 자기 하위 범위에 새 값을 제공할 수 있지만, 실행을 마치고 돌아오면 호출자의 값이 복구된다. 호출자에게 결과를 돌려줘야 하면 반환값이나 명시적 결과 객체를 쓴다. 공유 가변 값의 필드를 바꾸어 이 원칙을 우회하면 동기화·수명 문제도 다시 생긴다.

### Q. 실행기에 제출한 작업도 요청 ID를 읽을 수 있는가?
바인딩 범위 안에서 같은 스레드가 직접 실행한다면 읽을 수 있다. `R1`을 바인딩하고 `CompletableFuture.supplyAsync(KEY::get, executor)`로 읽었다. `KEY`는 요청 ID를 담은 `ScopedValue<String>`이다. JBR 25와 Oracle JDK 27에서 실행기만 바꿨다.

- `Runnable::run`은 호출 스레드에서 실행해 `join()`이 `R1`을 반환했다.
- `Executors.newSingleThreadExecutor()`의 워커에는 바인딩이 없었다. `join()`이 던진 `CompletionException`의 원인은 `NoSuchElementException`이었다.

`CallerRunsPolicy`를 설정한 풀에서는 [[ThreadLocal#풀이 가득 찼을 때만 요청 ID가 사라진다면|포화돼 제출자가 직접 실행할 때만]] `R1`이 보일 수 있다. 실행 위치와 무관하게 값을 넘기려면 제출 전에 읽고 작업 안에서 새 범위에 바인딩한다. 작업이 요청보다 오래 살아도 되는지, 누가 취소할지도 정한다.

### Q. 작업마다 수정하는 스레드 로컬 캐시도 바꾸면 좋은가?
스레드마다 재사용하며 내용을 바꾸는 버퍼나 캐시를 `ScopedValue`로 그대로 대체하기는 어렵다. `ScopedValue`는 하위 호출이 상위 호출의 문맥을 읽게 한다. 특히 가상 스레드마다 큰 캐시를 만들면 메모리 비용이 커지므로 먼저 캐시를 공유할 범위를 정한다.

## 관련 개념
- [ThreadLocal](ThreadLocal.md)
- [가상 스레드](가상%20스레드.md)
- [불변 객체](../언어%20핵심/불변%20객체.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md)

## 참고 자료

- [Java SE 25 ScopedValue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html) — `where`의 `null` 바인딩과 `orElse`의 기본값 조건.
- [Java SE 27 ScopedValue](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/ScopedValue.html) — Since 25, 동적 스코프, 키 접근, 상속·값 동기화 조건.
- [Java SE 25 ScopedValue.Carrier](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.Carrier.html) — 명시적 매핑, where의 새 Carrier 반환, 불변·스레드 안전성, run/call의 현재 스레드 바인딩 복원.
- [Java SE 27 ScopedValue.Carrier](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/ScopedValue.Carrier.html) — 명시적 매핑·불변 Carrier·where·run·call과 현재 스레드 바인딩 복원.
- [Java SE 25 List.copyOf](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#copyOf(java.util.Collection)) — 원본 목록이 바뀌어도 당시의 원소를 유지하는 수정 불가 목록.
- [Java SE 25 Executor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Executor.html) · [CompletableFuture](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html) — 실행기가 고르는 호출 스레드·워커와 `join()`의 실패 전달.
- [Java SE 27 Preview API 목록](https://docs.oracle.com/en/java/javase/27/docs/api/preview-list.html) — JEP 533 Structured Concurrency (Seventh Preview).
- [Java SE 25 StructuredTaskScope](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html) — 스코프 캡처와 `fork()` 바인딩 검사.
- [Java SE 27 StructuredTaskScope](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html) — 생성 시 캡처, fork와 close의 바인딩·수명 제약.
- [OpenJDK 25 StructuredTaskScopeImpl](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/StructuredTaskScopeImpl.java) — Joiner 등록과 스레드 시작의 순서.
- [OpenJDK 27 Joiners](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/Joiners.java) — `allSuccessfulOrThrow()`의 결과 목록 조립.
