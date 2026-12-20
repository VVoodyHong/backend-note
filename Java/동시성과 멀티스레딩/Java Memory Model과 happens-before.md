---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "jmm", "happens-before", "concurrency", "memory-model"]
aliases: ["JMM", "Java Memory Model", "자바 메모리 모델", "happens-before"]
updated: 2026-12-20
---

# Java Memory Model과 happens-before

## 핵심 정의
한 스레드가 `data = 42`를 실행한 뒤 `volatile` 변수 `ready`에 `true`를 썼다. 다른 스레드가 그 `true`를 읽은 뒤 `data`를 읽으면, 다른 쓰기가 없는 이 예에서는 `42`가 보장된다. 준비 신호를 보내기 전의 쓰기가 그 신호를 읽은 쪽에 공개된 것이다.

자바 메모리 모델(Java Memory Model, JMM)은 여러 스레드가 어떤 값을 관찰할 수 있는지 정한다. 위 보장을 잇는 순서 관계가 **happens-before**다. 벽시계에서 한 쓰기가 먼저 일어났다는 사실만으로 다른 스레드의 읽기와 이 관계가 생기지는 않는다.

## 동작 원리 / 구조

Java 5의 JSR-133은 기존 메모리 모델을 개정했다. 컴파일러와 CPU는 프로그램에서 관찰할 수 있는 결과가 명세를 지키는 범위에서 [[#Q. happens-before가 실제 명령어 순서까지 고정하는가?|명령어 순서를 바꿀 수 있다]].

아래에서 `A → B`는 A가 B에 **happens-before** 관계로 앞선다는 뜻이다. 모니터와 `volatile`에서 ‘이후’는 동기화 순서를 따른다.

| 규칙 | 이어지는 동작 |
|---|---|
| 프로그램 순서 | 같은 스레드에서 앞선 동작 → 뒤따르는 동작 |
| 모니터 | 잠금 해제 → 이후 같은 모니터 획득 |
| `volatile` | 쓰기 → 이후 같은 변수 읽기 |
| 스레드 시작 | `start()` 호출 → 시작한 스레드의 모든 동작 |
| 스레드 종료 | 스레드의 모든 동작 → 다른 스레드가 그 종료를 감지 |
| 인터럽트 | `interrupt()` 호출 → 인터럽트 감지 |
| 전이성 | `A → B`와 `B → C`가 성립하면 `A → C` |

시간 제한을 둔 `join()`이 돌아와도 대상 스레드가 계속 실행 중이면 종료를 감지한 것이 아니다. 아래 그림은 프로그램 순서와 `volatile` 규칙이 전이성으로 이어지는 경우다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 30
---
flowchart TB
    accTitle: ready를 거쳐 data가 공개되는 순서
    accDescr: 작성 스레드가 data에 42를 쓴 뒤 volatile ready를 true로 쓴다. 읽는 스레드가 그 true를 읽은 뒤 data를 읽으면 42를 얻는다. 두 스레드의 프로그램 순서를 volatile ready의 쓰기와 후속 읽기가 연결한다.
    W["작성 스레드<br/>① data = 42<br/>↓ 프로그램 순서<br/>② ready = true"]
    R["읽는 스레드<br/>③ ready에서 true 읽기<br/>↓ 프로그램 순서<br/>④ data에서 42 읽기"]
    W -->|② → ③ · volatile| R
```

그림의 `data`에는 작성자 한 명이 한 번만 쓴다. `ready`를 통해 ①에서 ④까지 세 관계가 이어지므로 일반 필드인 `data`에 쓴 42도 전달된다. 이를 안전한 공개(safe publication)라고 한다.

두 스레드가 **같은 `Holder` 인스턴스**의 `writer()`와 `reader()`를 한 번씩 호출한다고 하자. ③에서 `false`를 읽으면 출력이 없고, `true`를 읽으면 ④에서 42를 출력한다.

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

`writer()`의 순서를 `ready = true; data = 42;`로 바꿔 보자. `ready`가 여전히 `volatile`이어도 두 문장 사이에 `reader()`가 실행되면 `true`를 본 뒤 `data`의 초기값 0을 읽을 수 있다. 신호 **뒤의 쓰기**까지 공개하지는 않기 때문이다. 원래 순서에서도 `volatile`을 빼면 두 스레드를 잇는 같은 보장은 없다.

## 실무 관점
- **다른 스레드에 결과를 넘길 때**는 쓰기부터 읽기까지 화살표를 잇는다. 위 예에서는 `data = 42`가 신호보다 앞서고 독자가 `ready == true`를 본 뒤에 `data`를 읽는다. [[#Q. `ConcurrentHashMap`에 값 객체를 넣으면 어느 쓰기까지 공개되는가?|맵에 객체를 넣을 때도]] `put()` 전의 쓰기와 그 뒤의 변경을 구분한다.
- **여러 단계가 한 번에 끝나야 한다면** 그 사이에 다른 스레드가 끼어들 수 있는지 본다. `volatile`만 쓰면 [[#Q. volatile로 데이터 경쟁을 없애면 여러 단계의 업무 연산도 안전한가?|0에서 두 번 증가시킨 결과가 1이 되거나]] [[#Q. 두 volatile 필드에 설정값을 각각 저장하면 일관된 설정 스냅샷인가?|서로 다른 버전의 설정값이 섞일 수 있다]]. 여러 스레드의 갱신을 모두 보존하려면 읽기부터 쓰기까지 같은 락으로 보호하거나 원자적 갱신 연산을 쓴다.
- **생성자가 채운 값**에는 별도 규칙이 있다. 생성 도중 `this`가 밖으로 새지 않고 올바르게 생성된 객체를 독자가 관찰하면 `final` 필드의 초기값이 보장된다. 다른 일반 필드가 모두 보이거나 참조 자체를 곧 발견한다는 보장까지 생기지는 않는다. [[#Q. 이중 검사 락에서 `volatile`이 필요한 읽기는 어느 쪽인가?|락 없이 먼저 읽는 참조]]의 공개 경로도 확인한다.

## 심화 Q&A

### Q. happens-before가 실제 명령어 순서까지 고정하는가?
happens-before는 다른 스레드가 어떤 쓰기를 관찰할 수 있는지 제약한다. 컴파일러와 CPU는 관찰 결과가 JMM의 규칙을 만족하는 범위에서 명령어를 재정렬할 수 있다.

### Q. JMM은 언제 순차 일관성을 보장하는가?
올바르게 동기화한 프로그램의 모든 실행은 순차 일관성(sequential consistency, SC)을 만족하는 것처럼 보인다. 각 스레드 안의 순서를 유지한 채 모든 메모리 연산을 하나의 순서로 나열해 결과를 설명할 수 있다는 뜻이다.

정확한 조건은 모든 순차 일관 실행에서 데이터 경쟁이 없는 것(data-race-free, DRF)이다. 이 조건에 따른 보장을 SC-for-DRF라고 부른다.

경쟁이 있는 프로그램까지 같은 제약을 두면 컴파일러와 CPU의 최적화가 제한된다. 그래도 각 스레드의 프로그램 순서, 읽기·쓰기 제약, 인과성 규칙은 적용된다.

### Q. 서로 다른 모니터로도 순서가 보장될까?
서로 다른 모니터의 해제와 획득만으로는 happens-before가 성립하지 않는다. [[synchronized와 Lock#어떤 호출이 같은 모니터를 사용하는가|Counter a와 b의 모니터 비교]]에서 `a.increment()`와 `b.increment()`는 동시에 실행될 수 있다.

같은 데이터의 복합 갱신을 상호 배제로 보호하려면 양쪽 모두 같은 락을 얻는다. `volatile` 쓰기와 읽기, 스레드 시작 등으로 별도 순서가 생길 수는 있다.

### Q. 같은 락을 잡으면 왜 일반 필드의 변경도 보이는가?
같은 모니터를 해제한 동작과 뒤이어 획득한 동작 사이에 happens-before가 성립한다. 이 관계는 전이되므로 락 해제 전의 쓰기와 다음 획득 뒤의 읽기도 이어진다.

예를 들어 A가 락 안에서 `count`를 1, 2로 차례로 바꾸고 락을 푼다. 다른 쓰기가 없다면 다음에 같은 락을 얻은 B는 `count`를 읽어 마지막 값 2를 얻는다. 중간값 1까지 관찰할 필요는 없다.

### Q. 이중 검사 락에서 `volatile`이 필요한 읽기는 어느 쪽인가?
이중 검사 락(double-checked locking)에서 첫 `instance` 읽기는 잠금 밖에 있다. 두 번째 검사를 잠금 안에 두더라도 첫 읽기에서 일반 필드인 `instance`의 참조를 발견한 스레드는 생성자가 쓴 일반 필드까지 관찰한다는 보장이 없다.

```text
작성자  생성자에서 필드 초기화
   ↓    instance에 참조 쓰기
   ↓      (volatile)
독자    instance에서 참조 읽기
   ↓    초기화한 필드 읽기
```

`instance`를 `volatile`로 두면 가운데 두 동작이 연결되어 생성자 실행 중 쓰인 값도 공개된다. 생성 중 `this`를 다른 경로로 먼저 공개하는 경우는 이 쓰기가 보호하지 않는다.

### Q. `ConcurrentHashMap`에 값 객체를 넣으면 어느 쓰기까지 공개되는가?
`put(k, config)` 전에 초기화한 `config`의 값은 그 매핑을 읽은 스레드에 보인다. Java SE 25의 [[ConcurrentHashMap]]에서는 한 키의 갱신과 그 값을 돌려준 `get()` 사이에 happens-before가 성립한다. `null`을 받았다면 이 조건에 해당하지 않는다.

`put()` 뒤에 같은 객체의 필드를 다시 수정하면 별도 동기화가 필요하다. 여러 키를 한 시점의 상태로 읽어야 한다면 불변 스냅샷으로 묶거나 별도의 잠금으로 보호한다.

### Q. volatile로 데이터 경쟁을 없애면 여러 단계의 업무 연산도 안전한가?
`volatile int count`라도 `count++`의 읽기와 쓰기 사이에 다른 스레드가 끼어들면 갱신을 잃을 수 있다. SC-for-DRF는 복합 연산의 원자성까지 제공하지 않는다.

데이터 경쟁(data race)은 같은 변수에 대한 충돌 접근이 happens-before로 정렬되지 않은 상태다. 경쟁 상태(race condition)는 실행 순서 때문에 업무 결과가 달라지는 더 넓은 문제다.

### Q. `VarHandle`의 acquire·release와 volatile은 순서 보장이 같은가?
`getAcquire()`가 같은 변수의 `setRelease()`로 쓴 값을 읽으면, 쓰기 전의 접근이 읽기 뒤의 접근에 앞서도록 보장된다. `getVolatile()`·`setVolatile()`에는 volatile 접근들 사이의 전체 순서 보장도 있다.

`VarHandle`에서는 호출한 메서드가 접근 모드를 정한다. 예를 들어 `get()`은 `volatile`로 선언한 필드도 일반 읽기로 접근한다.

### Q. 두 volatile 필드에 설정값을 각각 저장하면 일관된 설정 스냅샷인가?
필드를 개별 `volatile`로 읽으면 이전 설정과 새 설정의 값이 섞일 수 있다. 불변 설정 객체를 `volatile` 참조 `current`로 한 번에 교체해도, 독자가 필드마다 `current`를 다시 읽으면 같은 문제가 생긴다.

설정 값은 `(최대 시도 횟수, 대기 시간 ms)` 순이다. 독자가 시도 횟수를 읽은 직후 `current`를 `(2, 100)`에서 `(3, 200)`으로 교체해 보자.

| 독자의 두 번째 읽기 | 얻은 설정 |
|---|---|
| `current`를 다시 읽어 대기 시간 조회 | `(2, 200)` |
| 앞에서 보관한 `snapshot`으로 대기 시간 조회 | `(2, 100)` |

한 번의 처리에 같은 설정을 쓰려면 `snapshot = current`로 참조를 한 번 확보하고, 그 객체에서 두 값을 모두 읽는다. 가변 필드를 유지하는 경우에는 조회와 갱신 양쪽을 같은 락으로 보호할 수 있다.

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
