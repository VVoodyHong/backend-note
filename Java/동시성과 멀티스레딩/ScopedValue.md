---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "동시성", "scopedvalue", "가상스레드", "threadlocal"]
aliases: ["범위 지정 값"]
updated: 2026-12-01
---

# ScopedValue

## 핵심 정의
요청을 받는 메서드에서 요청 식별자를 한 번 정하고, 이 호출 아래의 여러 메서드에서 읽게 할 때 `ScopedValue`를 사용할 수 있다. 값을 사용할 수 있는 동적 범위(dynamic scope)는 바인딩을 열어 실행하는 동안이다.

Java 25에서 정식화됐고, 이 노트는 Java SE 27 계약을 기준으로 한다. 플랫폼 스레드와 가상 스레드에서 모두 사용할 수 있다.

값 객체 전체를 불변으로 바꾸는 기능은 아니다. 스코프 동안 **키와 값의 바인딩**을 유지하고 실행이 정상·예외로 끝나면 이전 바인딩을 복원한다. 요청 식별자·인증된 사용자·테넌트처럼 호출자가 정하고 하위 계층이 읽는 문맥(context)에 적합하다.

## 동작 원리 / 구조

```java
final class RequestContext {
    private static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

    static String handle(String id) {
        return ScopedValue.where(REQUEST_ID, id).call(() -> service());
    }

    static String service() {
        return "request=" + REQUEST_ID.get();
    }
}
```

`where()`가 만든 carrier에 바인딩 후보를 담고, `run()` 또는 `call()`이 실제 실행 범위를 연다. 키는 정적 필드여도 바인딩은 스레드별이므로 두 요청이 같은 키를 다른 값에 바인딩할 수 있다. 범위 밖의 `get()`은 `NoSuchElementException`을 던진다. 값이 선택적이면 `isBound()`나 `orElse()`로 처리한다.

같은 스레드에서 처음 바인딩이 없는 상태로 바깥 요청 `R1`을 열고 하위 호출에서 `R2`를 잠시 바인딩한 경우다.

예제의 `handle("R1")`만 호출하면 서비스가 `"request=R1"`을 반환한다. 표의 `R2`는 이 호출 안에 `ScopedValue.where(REQUEST_ID, "R2").call(RequestContext::service)`를 한 번 더 넣었을 때의 값이다.

| 살펴보는 시점 | 서비스가 읽는 값 |
|---|---|
| `R1`의 `call()` 시작 전 | 바인딩 없음. `get()`은 `NoSuchElementException` |
| 바깥 `R1`의 서비스 | `R1` |
| 안쪽 `R2`의 서비스 | `R2` |
| 안쪽 실행 뒤 바깥으로 복귀 | 다시 `R1` |
| 바깥 `call()` 종료 후 | 바인딩 없음. `get()`은 `NoSuchElementException` |

### Carrier 구성과 수명
`Carrier`는 명시적으로 담은 키·값 매핑이며 현재 스레드의 전체 문맥을 자동 캡처하는 객체가 아니다. `carrier.where(KEY, value)`는 새 Carrier를 반환하므로 조건부로 키를 추가할 때 반환값을 버리면 기존 매핑은 바뀌지 않는다. `carrier = carrier.where(KEY, value)`처럼 새 객체를 사용한다(Java SE 25·27).

예를 들어 `base = ScopedValue.where(REQUEST_ID, "R1")`이고 `extended = base.where(REGION, "서울")`이라고 하자. 바깥에 기존 `REGION` 바인딩이 없다면 `base.call(() -> REGION.orElse("미지정"))`은 `"미지정"`, `extended.call(REGION::get)`은 `"서울"`을 반환한다. 두 carrier에서 `REQUEST_ID`는 모두 `"R1"`이다.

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

JDK 25.0.2·27.0.1.1의 `allSuccessfulOrThrow()` 구현은 바인딩을 검사하기 전에 하위 작업을 Joiner에 등록했다. 이 예외를 잡고 바깥으로 돌아와 유효한 작업을 하나 더 제출해도, 앞서 등록된 작업은 값을 제공할 수 없다. 25.0.2에서는 결과 스트림의 `Subtask::get`에서, 27.0.1.1에서는 결과 목록을 만드는 `join()`에서 `IllegalStateException`이 발생했다. 실패한 스코프는 닫고, 올바른 바인딩에서 새 스코프를 연다.

## 실무 관점
- 키에 접근할 수 있는 코드만 값을 읽거나 중첩 바인딩을 만들 수 있다. 키는 필요한 범위에만 노출하고, 필요하면 값을 읽는 메서드만 공개한다.
- `record` 안에 가변 Map/List를 넣어 공유하면 바인딩이 고정되어도 데이터 경쟁은 생긴다. 복사한 불변 값이나 적절한 동기화로 값 자체를 보호한다.
- 명시적 인자 전달이 간단한 관계에서는 인자를 우선 사용한다. ScopedValue도 숨은 입력이므로 깊은 호출 계층에서 반복 전달이 실제 부담인 문맥에 적용한다.
- Spring의 기존 `ThreadLocal` 기반 트랜잭션·보안·MDC가 자동 전환되는 것은 아니다. 비동기 경계에서 어떤 문맥을 전파할지 각각의 통합 API와 수명을 확인한다.

## 심화 Q&A

### Q. ThreadLocal의 remove 누락이 사라지면 메모리 누수도 없어지는가?
A. 바인딩 수명은 run/call 종료에 맞춰 정리되지만, 값이나 값에서 꺼낸 참조를 정적 컬렉션·캐시·미완료 작업에 저장하면 계속 살아 있다. 끝나지 않는 스코프도 값을 오래 보유한다. 자동 바인딩 정리와 객체의 모든 참조 제거는 다르다.

### Q. 중첩 바인딩을 허용하는데 왜 단방향 데이터 전달이라고 하는가?
A. 안쪽 호출은 자기 하위 범위에 새 값을 제공할 수 있지만, 실행을 마치고 돌아오면 호출자의 값이 복구된다. 호출자에게 결과를 돌려줘야 하면 반환값이나 명시적 결과 객체를 쓴다. 공유 가변 값의 필드를 바꾸어 이 원칙을 우회하면 동기화·수명 문제도 다시 생긴다.

### Q. 작업을 비동기 실행기에 던지기만 하면 무엇이 실패하는가?
A. 실행기 스레드에 해당 바인딩이 없으므로 `get()`이 실패할 수 있다. 전달할 값을 제출 전에 읽어 작업 안에서 새 스코프로 명시적으로 바인딩할 수 있지만, 작업이 요청보다 오래 살아도 되는지와 취소 책임은 별도로 설계해야 한다. 자동 상속만을 위해 프리뷰 API를 도입하지 말고 실행 수명 요구까지 함께 판단한다.

### Q. 작업마다 수정하는 스레드 로컬 캐시도 바꾸면 좋은가?
A. ScopedValue는 호출 문맥을 아래로 읽기 전달하는 용도다. 스레드마다 재사용하며 내용을 바꾸는 버퍼·캐시와는 목적이 다르다. 특히 가상 스레드에서 큰 캐시를 스레드마다 만들면 수가 많아져 메모리 비용이 커질 수 있으므로, 캐시 범위 자체를 먼저 검토한다.

## 관련 개념
- [ThreadLocal](ThreadLocal.md)
- [가상 스레드](가상%20스레드.md)
- [불변 객체](../언어%20핵심/불변%20객체.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md)

## 참고 자료

- [Java SE 27 ScopedValue](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/ScopedValue.html) — Since 25, 동적 스코프, 키 접근, 상속·값 동기화 조건.
- [Java SE 27 ScopedValue.Carrier](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/lang/ScopedValue.Carrier.html) — 명시적 매핑·불변 Carrier·where·run·call과 현재 스레드 바인딩 복원.
- [Java SE 27 Preview API 목록](https://docs.oracle.com/en/java/javase/27/docs/api/preview-list.html) — JEP 533 Structured Concurrency (Seventh Preview).
- [Java SE 27 StructuredTaskScope](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html) — 생성 시 캡처, fork와 close의 바인딩·수명 제약.
- [Java SE 25 StructuredTaskScope](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html) — 스코프 캡처와 `fork()` 바인딩 검사.
- [OpenJDK 25 StructuredTaskScopeImpl](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/StructuredTaskScopeImpl.java) — Joiner 등록과 스레드 시작의 순서.
- [OpenJDK 27 Joiners](https://raw.githubusercontent.com/openjdk/jdk/jdk-27-ga/src/java.base/share/classes/java/util/concurrent/Joiners.java) — `allSuccessfulOrThrow()`의 결과 목록 조립.
- [Java SE 25 ScopedValue.Carrier](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.Carrier.html) — 명시적 매핑, where의 새 Carrier 반환, 불변·스레드 안전성, run/call의 현재 스레드 바인딩 복원.
