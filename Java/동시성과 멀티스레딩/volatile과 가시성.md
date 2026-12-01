---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "volatile", "jmm", "visibility", "concurrency"]
updated: 2026-12-01
---

# volatile과 가시성

## 핵심 정의
`volatile`은 한 스레드의 쓰기를 같은 변수를 이후에 읽는 다른 스레드에 보이게 하는 데 쓴다. 예를 들어 데이터를 저장한 뒤 `volatile` 완료 플래그를 `true`로 바꾸면, 다른 스레드는 그 `true` 값을 관찰한 뒤 먼저 저장한 데이터도 볼 수 있다.

가시성(visibility)과 명령어 순서는 자바 메모리 모델(Java Memory Model, JMM)의 happens-before 규칙을 따른다. JVM과 CPU는 정해진 관찰 결과를 만족하도록 구현한다. 단일 읽기와 쓰기는 원자적이지만, `count++`는 읽기·계산·쓰기가 이어지는 복합 연산이다.

두 스레드가 `count++`의 첫 단계에서 같은 값을 읽으면 한쪽 갱신이 사라지는 경쟁 상태(race condition)가 생길 수 있다.

## 동작 원리 / 구조

아래 `running` 예시에서 작업 스레드가 중단 신호를 확인하는 순서다.

| 동작한 스레드 | 그 시점에 관찰할 수 있는 일 |
|---|---|
| 작업 스레드 | `true`를 읽고 한 회차를 시작한다. |
| 중단 요청 스레드 | `requestStop()`이 `false`를 쓴다. 진행 중인 회차는 계속될 수 있다. |
| 작업 스레드 | 다음 조건 검사에서 `false`를 읽고 루프를 끝낸다. |

동기화 없이 공유 변수를 읽을 때는 JIT가 값을 레지스터에 유지하거나 명령을 재배치할 수 있다. 다른 스레드의 쓰기를 언제 관찰하는지는 JMM의 동기화 관계로 판단한다. `volatile`은 다음을 강제한다.

1. **쓰기와 읽기**: volatile 접근은 동기화 순서에 참여하고, 쓰기는 같은 변수의 이후 읽기에 happens-before를 만든다.
2. **주변 상태 공개**: 쓰기 이전 일반 필드 변경도 그 쓰기 이후 읽기를 거친 코드에 보이도록 제약한다.
3. **구현**: JIT과 CPU는 이 계약을 만족하는 배리어·캐시 일관성 연산을 사용한다. 모든 앞뒤 명령 재정렬을 일률적으로 금지하는 것은 아니다.

```java
private volatile boolean running = true;

// Thread A
void requestStop() { running = false; }

// Thread B
void loop() {
    while (running) {
        // 작업 수행
    }
}
```

`작업 수행` 위치가 빈 큐의 `take()`에서 막힌 상태라면 `requestStop()`만으로 그 대기를 깨우지는 않는다. 큐에서 돌아와야 다음 조건 검사를 한다. 대기 자체를 중단해야 할 때의 `InterruptedException` 처리는 [[인터럽트와 작업 취소#인터럽트를 처리하는 위치]]에서 이어진다.

`running`에서 `volatile`을 빼면 쓰기와 읽기 사이에 다른 동기화가 없는 이 코드에선 종료 신호가 관찰된다는 보장이 없다. 컴파일러가 반복문의 읽기를 밖으로 옮길 수도 있어, 테스트에서 루프가 종료됐더라도 같은 결과가 계속 보장되지는 않는다.

반면 다음은 여전히 안전하지 않다.

```java
private volatile int count = 0;
void increment() { count++; } // read-modify-write, 원자적이지 않음
```

두 스레드가 모두 `count`에서 `0`을 읽고 각자 `1`을 쓰면, 두 번 증가시켜도 최종값은 `1`이다. 한 스레드가 `1`을 쓴 뒤 다른 스레드가 읽으면 `2`가 된다. `volatile`은 각 읽기와 쓰기에 가시성·순서 보장을 제공하지만, 그 사이의 덧셈까지 한 연산으로 묶지는 않는다.

## 실무 관점
- 플래그성 변수(종료 신호, 상태 전환 신호)처럼 "단순 읽기/쓰기"만 하는 경우에 `volatile`이 적합하다. 값 증가, 조건부 갱신처럼 read-modify-write가 필요하면 `AtomicInteger` 등 원자적 클래스나 락을 써야 한다.
- 더블 체크 락킹(double-checked locking) 패턴에서 인스턴스 필드에 `volatile`을 빼먹으면, 생성자가 완전히 끝나기 전에 참조가 다른 스레드에 보여 초기화되지 않은 객체를 사용하는 미묘한 버그가 생긴다.
  ```java
  private volatile static Singleton instance;
  static Singleton getInstance() {
      if (instance == null) {
          synchronized (Singleton.class) {
              if (instance == null) {
                  instance = new Singleton(); // volatile 없으면 재정렬로 부분 초기화 객체 노출 가능
              }
          }
      }
      return instance;
  }
  ```
- `volatile` 접근을 구현하는 명령과 메모리 배리어(memory barrier) 비용은 CPU·JIT·읽기/쓰기 종류에 따라 다르다. 캐시 라인(cache line) 경합이 심한 환경에서는 처리량에 눈에 띄는 영향을 줄 수 있어, 정말 여러 스레드가 공유해야 하는 변수에만 선택적으로 적용한다.
- JLS 25 §17.7은 일반 `long`·`double` 접근을 두 개의 32비트 접근으로 나눌 수 있게 한다. `volatile long`·`volatile double`의 단일 읽기와 쓰기에는 원자성이 보장된다. 이 값의 증가처럼 읽고 수정하고 다시 쓰는 연산은 별도로 보호한다.
- `volatile` 배열 필드는 참조 교체를 통한 공개를 보장하지만, 공개 후 요소를 수정하는 연산을 volatile 접근으로 바꾸지는 않는다. 요소 단위 가시성이 필요하면 `AtomicReferenceArray` 같은 클래스를 고려한다.

## 심화 Q&A

### Q. `volatile`이 happens-before 관계를 만든다는 것이 실제로 어떤 순서 보장을 의미하는가?
동기화 순서상 뒤따르는 같은 `volatile` 변수의 읽기에 쓰기가 happens-before한다. 전이성에 의해 발행 스레드가 그 전에 수행한 일반 필드 쓰기도 구독 스레드의 읽기 이후 작업에 happens-before한다. 예를 들어 일반 필드를 한 번 초기화한 후 `ready = true`를 쓰고, 다른 스레드가 `ready`에서 `true`를 읽으면 초기화된 값을 사용할 수 있다. 이 성질 때문에 `volatile` 플래그 하나로 그 이전에 준비해둔 다른 상태를 안전하게 다른 스레드에 공개(safe publication)할 수 있다.

### Q. `volatile`과 `synchronized`가 둘 다 가시성을 보장하는데 비용은 어떻게 비교하는가?
`synchronized`는 가시성뿐 아니라 상호 배제까지 제공하므로 락 소유권과 경합 시 대기를 다룬다. `volatile` 접근은 락 소유권을 관리하지 않지만 재정렬 제약과 캐시 일관성 트래픽 비용이 있다. 실제 명령·배리어는 CPU와 JIT에 따라 달라지고 락 자체가 최적화로 제거될 수도 있어 항상 어느 쪽이 더 빠르다고 단정하지 않는다. 우선 필요한 원자성 범위를 선택한 뒤 같은 조건에서 비용을 측정한다.

### Q. `volatile` boolean 플래그로 스레드를 멈추는 패턴이 `Thread.interrupt()`보다 나은 경우와 나쁜 경우는?
`volatile` 플래그는 블로킹 없는 루프(polling loop)에서 협조적으로 종료 신호를 줄 때 직관적이고 가볍다. 하지만 스레드가 `sleep()`, `wait()`, I/O 등으로 블로킹되어 있으면 플래그를 아무리 바꿔도 다음 루프 검사 시점까지 반응하지 않는다. 이런 경우엔 `interrupt()`를 사용해 `InterruptedException`을 던지게 하거나 블로킹 API 자체가 인터럽트에 반응하도록 설계해야 종료 요청에 반응할 수 있다. 모든 블로킹 IO가 인터럽트를 지원하거나 즉시 종료된다고 가정하지 않는다.

### Q. `volatile` 필드를 가진 객체의 참조를 다른 스레드에 넘겼다고 해서 그 객체 내부의 모든 필드가 안전하게 보이는가?
완성한 객체의 참조를 `volatile` 필드에 쓰고 다른 스레드가 그 참조를 읽으면, 대입 전에 초기화한 필드 값도 공개된다. 같은 `volatile` 변수의 쓰기와 읽기가 그 앞의 쓰기까지 이어 준다. 참조 공개 뒤 내부 필드를 다시 바꾸는 작업에는 별도의 `volatile`이나 락 등 동기화가 필요할 수 있다.

### Q. CPU 캐시 일관성 프로토콜(MESI 등)이 있는데 왜 애플리케이션 코드에서 `volatile`이 따로 필요한가?
A. 하드웨어의 캐시 일관성 프로토콜과 별개로, Java 코드는 JMM의 순서·가시성 계약을 따른다. `volatile` 쓰기는 동기화 순서상 같은 변수의 뒤따르는 읽기에 happens-before를 형성한다. JVM은 관찰 결과가 이 계약에 맞도록 컴파일러 최적화와 CPU 명령 배치를 조정한다. 실제 메모리 접근 경로는 CPU와 JVM 구현에 따라 달라진다.

### Q. volatile 배열을 한 번 대입한 뒤 원소만 바꾸면 다른 스레드에 공개되는가?
A. 배열을 채운 뒤 volatile 참조에 대입하고, 소비자가 그 참조를 읽으면 대입 이전의 원소 초기화는 함께 공개된다. 그러나 이후의 `array[0] = value`는 일반 쓰기다. 초기 공개와 후속 변경을 구분하고, 원소를 계속 갱신하려면 원자적 배열이나 동일 락을 사용한다. 여러 원소를 묶은 스냅샷이 필요하면 배열을 복사해 새 참조를 공개한다.

### Q. `AtomicReference.compareAndSet`은 어떤 상태를 비교하는가?
A. 현재 참조와 기대 참조를 `==`로 비교한다. 필드 값이 같은 별도 객체를 기대값으로 넘기면 실패한다. 다른 스레드가 참조를 `A → B → A`로 바꾸면 처음 읽은 `A`를 사용한 비교는 성공할 수 있다(ABA 문제).

`AtomicStampedReference`에서 참조와 정수 버전을 함께 비교해도 버전을 정하는 쪽은 호출자다. `(A, 0) → (B, 1) → (A, 2)`로 갱신하면 처음 읽은 `(A, 0)`을 기대하는 CAS는 실패한다. 두 차례 모두 버전 0을 다시 쓰면 같은 CAS가 성공한다. [[StampedLock과 낙관적 읽기#Q. 낙관적 읽기가 다른 스레드를 전혀 블로킹하지 않는데도 데이터 일관성이 깨지지 않는 이유는?|쓰기 락 획득을 검증하는 stamp]]와는 용도가 다르다.

### Q. 루프 안에 sleep을 넣으면 일반 boolean 종료 플래그도 결국 보이는가?
A. JLS 25 §17.3은 `sleep()`과 `yield()`에 동기화 효과가 없다고 명시한다. CPU를 양보하거나 시간을 충분히 기다려도 happens-before를 대신하지 못한다. volatile 또는 인터럽트 등 명시적인 종료 프로토콜을 사용한다.

## 관련 개념
- [synchronized와 Lock](synchronized와%20Lock.md)
- [ThreadLocal](ThreadLocal.md)
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)
- [Java Memory Model과 happens-before](Java%20Memory%20Model과%20happens-before.md)

## 참고 자료

- [JLS 25 §17.4·17.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html) — 동기화 순서·가시성·long/double 단일 접근 원자성과 배열 참조·원소의 구분.
- [Java SE 25 Thread](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html) — interrupt와 블로킹 API별 반응.
- [Java SE 25 AtomicReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html) — `compareAndSet`의 참조 동일성 비교.
- [Java SE 25 AtomicStampedReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicStampedReference.html) — 참조와 버전 값을 함께 비교하는 원자적 갱신.
