---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "jmm", "happens-before", "concurrency", "memory-model"]
aliases: ["JMM", "Java Memory Model", "자바 메모리 모델", "happens-before"]
updated: 2026-12-01
---

# Java Memory Model과 happens-before

## 핵심 정의
작성자가 `data = 42`를 실행한 뒤 `volatile` 변수 `ready`에 `true`를 썼다. 독자가 그 `true`를 읽은 뒤 `data`를 읽으면, 다른 쓰기가 없는 이 예에서는 `42`가 보장된다. 준비 신호를 쓰기 전까지의 동작이 신호를 읽은 쪽에 공개된 것이다.

자바 메모리 모델(Java Memory Model, JMM)은 여러 스레드가 어떤 값을 관찰할 수 있는지 정한다. 위 보장을 잇는 순서 관계가 **happens-before**다. 벽시계에서 한 쓰기가 먼저 일어났다는 사실만으로 다른 스레드의 읽기와 이 관계가 생기지는 않는다.

## 동작 원리 / 구조

Java 5의 JSR-133은 기존 메모리 모델을 개정했다. 컴파일러와 CPU는 프로그램이 명세상 관찰할 수 있는 결과를 지키는 범위에서 명령을 재정렬할 수 있다.

JMM이 보장하는 대표적인 happens-before 규칙:

| 규칙 | 내용 |
|---|---|
| 프로그램 순서 규칙 | 한 스레드 내에서는 코드 순서대로 happens-before 성립 |
| 모니터 락 규칙 | 모니터 해제는 동기화 순서상 뒤따르는 같은 모니터의 획득에 happens-before |
| volatile 변수 규칙 | `volatile` 쓰기는 동기화 순서상 뒤따르는 같은 변수의 읽기에 happens-before |
| 스레드 시작 규칙 | `Thread.start()` 호출은 그 스레드 내부의 모든 액션에 happens-before |
| 스레드 종료 규칙 | 스레드의 모든 액션은 다른 스레드가 `join()` 등으로 실제 종료를 감지한 이후에 happens-before; 시간 제한 만료만으로는 불충분 |
| 인터럽트 규칙 | `interrupt()` 호출은 인터럽트를 감지하는 코드에 happens-before |
| 전이성(transitivity) | A happens-before B이고 B happens-before C이면 A happens-before C |

```mermaid
flowchart TB
    accTitle: ready를 거쳐 data가 공개되는 순서
    accDescr: 한 작성자가 data에 42를 쓴 뒤 volatile ready를 true로 쓴다. 읽는 스레드가 그 true를 읽은 뒤 data를 읽으면 42를 얻는다. 두 스레드 내부 순서는 ready의 쓰기와 후속 읽기로 이어진다.
    subgraph W["작성 스레드"]
        A["① data = 42"] -->|프로그램 순서| B["② ready = true"]
    end
    subgraph R["읽는 스레드"]
        C["③ ready를 읽어 true 확인"] -->|프로그램 순서| D["④ data 읽기: 42"]
    end
    B -->|같은 volatile 변수의 쓰기와 후속 읽기| C
```

`data`를 쓰는 곳이 위 작성 스레드 한 곳일 때, ①에서 ④까지 세 관계가 이어져 `42`를 읽는다. ③에서 `false`를 읽으면 아래 코드는 ④로 들어가지 않는다.

핵심은 `volatile` 쓰기 자체가 만드는 happens-before가 그 변수 하나에 국한되지 않는다는 점이다. `ready = true` 이전에 실행된 `data = 42`라는 일반 변수 쓰기까지, 전이성에 의해 `ready`를 읽은 이후의 코드에 함께 보이게 된다. 이 성질을 안전한 공개(safe publication)라고 부르며, 안전한 공개에는 락·volatile 외에도 클래스 초기화, 스레드 시작, 동시성 컬렉션 등 각 API의 보장을 사용할 수 있다. 예제는 writer가 data를 42로 설정한 후 변경하지 않는 일회성 공개를 가정한다.

```java
class Holder {
    int data;
    volatile boolean ready;

    void writer() {
        data = 42;      // (1) 일반 쓰기
        ready = true;    // (2) volatile 쓰기 - happens-before 경계
    }

    void reader() {
        if (ready) {              // (3) volatile 읽기
            System.out.println(data); // (4) 항상 42, happens-before 전이성 덕분
        }
    }
}
```

작성 순서를 `ready = true; data = 42;`로 바꾸면 변수가 여전히 `volatile`이어도 결과가 달라진다. 작성자가 첫 줄을 마친 순간 독자가 실행되면 `true`를 본 뒤 아직 초기값인 0을 읽을 수 있다. 신호 **뒤의 쓰기**까지 공개하는 관계는 없기 때문이다. 원래 순서에서 `volatile`까지 없애도 두 스레드를 잇는 같은 보장은 얻을 수 없다.

## 실무 관점
- happens-before는 "동시에 실행되지 않는다"는 상호 배제 보장이 아니라 "결과가 보이는 순서"에 대한 보장이다. 락은 상호 배제와 happens-before를 동시에 주지만, `volatile`은 happens-before만 주고 상호 배제는 주지 않는다는 점을 [[volatile과 가시성]]과 함께 구분해야 한다.
- 더블 체크 락킹, 지연 초기화 홀더(lazy initialization holder), 이벤트 발행 후 상태 공개 같은 패턴은 모두 happens-before 규칙에 의존한다. 락이나 `volatile` 없이 "생성자에서 다 채운 객체니까 안전하겠지"라고 가정하는 것이 실무에서 가장 흔한 오해다.
- `final` 필드는 생성자가 끝난 뒤 생성자 도중 `this`를 유출하지 않고 올바르게 구성된 객체를 다른 스레드가 관찰하면 별도 동기화 없이도 초기화 값이 보장된다. 이는 일반 필드까지 안전하게 공개하거나 참조의 발견 시점을 보장하는 규칙은 아니다. 이는 JMM이 `final` 필드에 대해 별도로 주는 보장으로, happens-before 일반 규칙과는 다른 특수 규칙이다.
- CPU 아키텍처(x86 vs ARM)마다 실제 메모리 재정렬 정도가 다르기 때문에, happens-before를 지키지 않은 코드가 x86 개발 환경에서는 우연히 잘 동작하다가 ARM 기반 서버나 클라우드 인스턴스에서 재현되는 버그로 나타나는 경우가 있다. "로컬에서는 문제없었다"는 근거가 되지 않는다.
- `java.util.concurrent`의 모든 동기화 클래스(`ReentrantLock`, `CountDownLatch`, `ConcurrentHashMap`의 put/get 등)는 각자의 방식으로 happens-before를 제공하도록 설계되어 있다. 직접 락을 설계하기보다 이런 검증된 컴포넌트를 우선 사용하는 것이 안전하다.

## 심화 Q&A

### Q. happens-before가 성립한다고 해서 두 스레드의 명령어가 실제로 그 순서대로 실행됨을 의미하는가?
happens-before는 다른 스레드가 어떤 쓰기를 관찰할 수 있는지 제약한다. 컴파일러와 CPU는 관찰 결과가 JMM의 규칙을 만족하는 범위에서 명령어를 재정렬할 수 있다.

### Q. 왜 자바는 순차 일관성(sequential consistency)을 기본으로 채택하지 않고 약한 메모리 모델을 택했는가?
순차 일관성에서는 모든 스레드가 메모리 연산을 하나의 전역 순서로 관찰한다. 이를 경쟁이 있는 코드에까지 강제하면 컴파일러와 CPU의 최적화를 제한한다.

JMM은 모든 순차 일관 실행에서 데이터 경쟁이 없는 프로그램의 모든 실행이 순차 일관되게 보인다고 보장한다(SC-for-DRF). 데이터 경쟁이 있어도 각 스레드의 프로그램 순서, 읽기·쓰기 제약, 인과성 규칙은 적용된다.

### Q. 두 스레드가 서로 다른 락 객체로 각각 동기화하면 happens-before가 성립하는가?
성립하지 않는다. 모니터 락 규칙은 "같은 락 객체"에 대한 unlock과 lock 사이에서만 happens-before를 만든다. 스레드 A가 락 X를 풀고 스레드 B가 락 Y를 잡는다는 사실만으로는 두 액션 사이에 관계가 생기지 않는다. 다른 volatile·스레드 시작 등의 연결이 있으면 별도의 happens-before가 성립할 수 있다. 서로 다른 락으로 같은 데이터를 보호하는 실수(lock의 불일치)는 상호 배제도, 가시성도 보장하지 못해 경쟁 상태(race condition)로 이어진다.

### Q. 왜 `synchronized` 블록 안에서 읽고 쓴 일반 변수까지 다른 스레드에 안전하게 보이는가?
모니터 락 규칙과 전이성이 함께 작동하기 때문이다. 락을 잡은 스레드가 블록 안에서 수행한 모든 쓰기는 그 스레드가 락을 해제하는 시점 이전에 일어난 것으로 취급되고, 그 unlock은 이후 같은 락을 획득하는 다른 스레드의 lock에 happens-before가 성립한다. 전이성에 의해 블록 안의 모든 쓰기가 다음 락 획득자에게 순서대로 보이게 된다. 이것이 `synchronized`가 원자성뿐 아니라 가시성까지 함께 해결하는 이유다.

### Q. 이중 검사 락킹(double-checked locking)에서 `volatile`을 빼면 왜 happens-before 관점에서 위험한가?
두 번째 검사를 잠금 안에 두더라도 첫 `instance` 읽기는 잠금 밖에 있다. `instance`가 일반 필드라면 이 읽기가 참조를 발견한 뒤 생성자가 쓴 일반 필드까지 관찰할 수 있다는 보장이 없다.

```text
작성 스레드가 생성자에서 일반 필드 초기화
  → volatile instance에 참조 쓰기
  → 읽는 스레드가 그 참조를 volatile로 읽음
  → 읽는 스레드에서 생성자가 쓴 값 관찰
```

`instance`를 `volatile`로 두면 가운데 두 동작이 연결되어 생성자 실행 중 쓰인 값도 공개된다. 생성 중 `this`를 다른 경로로 먼저 공개하는 경우는 이 쓰기가 보호하지 않는다.

### Q. `ConcurrentHashMap`에 값 객체를 넣으면 어느 쓰기까지 공개되는가?
A. Java SE 25에서 한 키를 삽입하거나 갱신한 연산은 그 매핑 값을 `null`이 아닌 결과로 반환한 해당 키의 `get()`에 happens-before한다. 예를 들어 `put(k, config)` 전에 `config`를 초기화한 쓰기는 이 매핑을 읽은 스레드에서 관찰할 수 있다. `put` 이후 같은 객체의 필드를 다시 수정한다면 그 변경에는 별도 동기화가 필요하다. 여러 키를 한 시점의 상태로 읽어야 하면 불변 스냅샷으로 묶거나 별도의 잠금으로 보호한다. [[ConcurrentHashMap]] 참고.

### Q. volatile로 데이터 경쟁을 없애면 여러 단계의 업무 연산도 안전한가?
A. `volatile int count`처럼 각 접근이 동기화돼도 `count++`의 읽기와 쓰기 사이에 다른 스레드가 끼어들면 갱신을 잃을 수 있다. 데이터 경쟁(data race)은 같은 변수의 충돌 접근이 happens-before로 정렬되지 않은 상태이며, 경쟁 상태(race condition)는 실행 순서 때문에 업무 결과가 달라지는 더 넓은 문제다. SC-for-DRF는 복합 연산의 원자성까지 제공하지 않는다.

### Q. `VarHandle.getAcquire()`와 `setRelease()`도 `volatile` 읽기·쓰기와 같은가?
A. 읽기가 같은 변수의 릴리스 쓰기가 저장한 값을 관찰하면, 릴리스 쓰기 전의 접근은 어콰이어 읽기 뒤의 접근에 앞서도록 보장된다. `getVolatile()`·`setVolatile()`에는 volatile 접근들 사이의 전체 순서 보장도 있다. `VarHandle`을 통하면 호출한 메서드의 접근 모드가 적용된다. 예를 들어 `get()`은 선언이 `volatile`인 필드도 일반 읽기로 접근한다.

### Q. 두 volatile 필드에 설정값을 각각 저장하면 일관된 설정 스냅샷인가?
A. 여러 필드를 한 설정으로 읽어야 하면 불변 설정 객체를 하나의 `volatile` 참조로 교체하고, 읽는 쪽은 참조를 한 번만 읽는다. 필드를 개별 `volatile`로 선언하면 첫 필드의 이전 값과 둘째 필드의 새 값이 섞일 수 있다. 양쪽에서 같은 락으로 필드를 묶는 방법도 있다.

## 관련 개념
- [volatile과 가시성](volatile과%20가시성.md)
- [synchronized와 Lock](synchronized와%20Lock.md)
- [ConcurrentHashMap](../컬렉션과%20스트림/ConcurrentHashMap.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)

## 참고 자료

- [JSR 133](https://jcp.org/en/jsr/detail?id=133) — Java 5에서 메모리 모델과 스레드 명세를 개정한 범위.
- [JLS 25 §17](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html) — happens-before·SC-for-DRF·final·volatile·스레드 종료 감지와 복합 연산의 원자성 경계.
- [Java SE 25 java.util.concurrent](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html) — 작업 제출·결과 회수·컬렉션의 메모리 일관성 계약.
- [Java SE 25 VarHandle](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/invoke/VarHandle.html) — 일반 접근·어콰이어/릴리스·volatile의 순서 보장과 필드 선언보다 우선하는 접근 모드.
- [Java SE 25 ConcurrentHashMap](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html) — 업데이트와 그 값을 반환한 키별 조회 사이의 happens-before, 집계 조회의 관찰 범위.
