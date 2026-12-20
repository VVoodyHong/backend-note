---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "volatile", "jmm", "visibility", "concurrency"]
updated: 2026-12-20
---

# volatile과 가시성

## 핵심 정의
한 스레드가 `volatile` 변수에 값을 쓰면 다른 스레드가 그 변수를 이후에 읽을 때 그 쓰기가 보인다. 예를 들어 작업 스레드는 `running`이 `true`인 동안 반복한다. 다른 스레드가 `false`를 쓰면 작업 스레드는 [[#Q. `volatile` 종료 플래그가 대기 중인 스레드도 깨우는가?|다음 조건 검사에서 종료 신호를 본다]].

[[Java Memory Model과 happens-before#핵심 정의|준비 신호를 보내기 전에 저장한 값 42까지 보이는 이유]]는 자바 메모리 모델(JMM)의 happens-before 규칙으로 설명한다.

가시성과 여러 동작의 원자성은 구분해야 한다. `volatile`로 선언한 `count`를 한 번 읽거나 쓰는 동작은 원자적이다. `count++`는 읽기, 계산, 쓰기로 나뉜다. 두 스레드가 모두 0을 읽고 1을 쓰면 증가를 두 번 요청해도 최종값은 1이다.

## 동작 원리 / 구조

아래 `running` 예시에서 작업 스레드가 중단 신호를 확인하는 순서다.

| 동작한 스레드 | 그 시점에 관찰할 수 있는 일 |
|---|---|
| 작업 스레드 | `true`를 읽고 한 회차를 시작한다. |
| 중단 요청 스레드 | `requestStop()`이 `false`를 쓴다. 진행 중인 회차는 계속될 수 있다. |
| 작업 스레드 | 다음 조건 검사에서 `false`를 읽고 루프를 끝낸다. |

동기화 없이 공유 변수를 읽을 때는 JIT 컴파일러가 값을 레지스터에 유지하거나 명령을 재배치할 수 있다. 다른 스레드의 쓰기를 언제 관찰하는지는 JMM의 동기화 관계로 판단한다. `volatile`은 다음을 강제한다.

1. **쓰기와 읽기**: volatile 접근은 동기화 순서에 참여하고, 쓰기는 같은 변수의 이후 읽기에 happens-before를 만든다.
2. **주변 상태 공개**: 쓰기 이전 일반 필드 변경도 그 쓰기 이후 읽기를 거친 코드에 보이도록 제약한다.
3. **구현**: JIT 컴파일러와 CPU는 이 계약을 만족하는 배리어·캐시 일관성 연산을 사용한다. 모든 앞뒤 명령 재정렬을 일률적으로 금지하는 것은 아니다.

예를 들어 `Worker` 클래스에 다음 필드와 메서드를 둔다. 스레드 B가 `loop()`에서 실행 조건을 검사하고, 스레드 A가 같은 객체의 `requestStop()`으로 종료를 요청한다.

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

`main`에서 `loop()`를 직접 부르면 다음 줄의 종료 요청까지 도달하지 못한다. `throws InterruptedException`을 선언한 `main`에서 다음처럼 실행한다. 종료 요청이 먼저 도착하면 반복문은 한 번도 돌지 않을 수 있다.

```java
var worker = new Worker();
var thread = new Thread(worker::loop);
thread.start();
worker.requestStop();
thread.join();
System.out.println(thread.getState()); // TERMINATED
```

`작업 수행` 위치가 빈 큐의 `take()`에서 막힌 상태라면 `requestStop()`만으로 그 대기를 깨우지는 않는다. 큐에서 돌아와야 다음 조건 검사를 한다. 대기 자체를 중단해야 할 때의 `InterruptedException` 처리는 [[인터럽트와 작업 취소#인터럽트를 처리하는 위치]]에서 이어진다.

`running`에서 `volatile`을 빼면 쓰기와 읽기 사이에 다른 동기화가 없는 이 코드에선 종료 신호가 관찰된다는 보장이 없다. 컴파일러가 반복문의 읽기를 밖으로 옮길 수도 있어, 테스트에서 루프가 종료됐더라도 같은 결과가 계속 보장되지는 않는다.

별도 예로 한 객체에 다음 필드와 메서드를 둔다. 증가 연산은 `volatile` 읽기와 쓰기 사이에 덧셈을 수행한다.

```java
private volatile int count = 0;
void increment() { count++; } // read-modify-write, 원자적이지 않음
```

두 스레드 A와 B가 같은 객체의 `increment()`를 한 번씩 실행한다. 어느 쪽도 아직 값을 바꾸지 않은 시점에 B까지 0을 읽을 수 있다.

```text
A가 먼저 쓰기까지 마치면
  A 읽기 0 → A 쓰기 1
  B 읽기 1 → B 쓰기 2   최종값 2

둘 다 쓰기 전에 읽으면
  A 읽기 0 → B 읽기 0
  A 쓰기 1 → B 쓰기 1   최종값 1
```

`volatile`은 각 읽기와 쓰기의 가시성과 순서를 보장한다. 읽은 뒤 값을 더해 쓸 때까지의 세 단계에는 다른 스레드가 끼어들 수 있다.

## 실무 관점
- 플래그성 변수(종료 신호, 상태 전환 신호)처럼 "단순 읽기/쓰기"만 하는 경우에 `volatile`이 적합하다. 값 증가, 조건부 갱신처럼 read-modify-write가 필요하면 `AtomicInteger` 등 원자적 클래스나 락을 써야 한다.
- 이중 검사 잠금(double-checked locking)에서는 첫 검사를 잠금 밖에서 한다. 아래는 `Singleton` 클래스 안에 둘 코드다. `instance`를 `volatile`로 선언하면 먼저 객체를 만든 스레드와 그 참조를 읽은 스레드 사이에 [[Java Memory Model과 happens-before#Q. 이중 검사 락에서 `volatile`이 필요한 읽기는 어느 쪽인가?|생성자가 쓴 값을 공개하는 순서]]가 생긴다.
  ```java
  private static volatile Singleton instance;
  private Singleton() {}
  static Singleton getInstance() {
      if (instance == null) {
          synchronized (Singleton.class) {
              if (instance == null) {
                  instance = new Singleton();
              }
          }
      }
      return instance;
  }
  ```
- 공유 카운터가 느리다면 [[캐시 지역성#Q. 카운터가 느리면 무엇부터 구분할까?|여러 코어가 같은 변수와 같은 캐시 라인 중 무엇을 공유하는지]] 확인한다. CPU와 JIT에 따라 메모리 배리어 비용이 달라도 스레드 사이에 값을 전달하는 경로는 유지한다.
- JLS 25 §17.7은 일반 `long`·`double` 접근을 두 개의 32비트 접근으로 나눌 수 있게 한다. `volatile long`·`volatile double`의 단일 읽기와 쓰기에는 원자성이 보장된다. 이 값의 증가처럼 읽고 수정하고 다시 쓰는 연산은 별도로 보호한다.
- 배열 필드를 `volatile`로 선언하면 참조를 교체할 때 그전에 쓴 원소도 공개할 수 있다. [[#Q. volatile 배열을 한 번 대입한 뒤 원소만 바꾸면 다른 스레드에 공개되는가?|이미 공개한 배열의 칸만 바꾸는 코드]]라면 원소 단위의 동기화가 필요하다. 참조 배열에는 `AtomicReferenceArray`가 있다.

## 심화 Q&A

### Q. `volatile`인 `ready`를 읽으면 어디까지 보이는가?
스레드 B가 `volatile` 변수 `ready`에서 A가 쓴 `true`를 읽으면 A가 `ready = true` **전에 초기화한 데이터**의 가시성도 보장된다. `volatile` 쓰기와 읽기가 두 스레드의 프로그램 순서를 이어 준다. 신호를 보낸 뒤 추가로 바꾼 필드까지 이 신호로 공개되지는 않는다. [[Java Memory Model과 happens-before#동작 원리 / 구조|42를 쓰고 읽는 네 단계]]를 따라가면 경계가 보인다.

### Q. `volatile`과 `synchronized`의 비용은 어떻게 비교하는가?
`synchronized`는 상호 배제를 위해 락 소유권과 경합 시 대기를 관리한다. `volatile`은 락을 얻지 않지만 재정렬 제약과 캐시 일관성 트래픽 비용이 있다.

실제 명령과 배리어는 CPU와 JIT에 따라 달라지고 락이 최적화로 제거될 수도 있다. 먼저 필요한 원자성 범위를 정하고 같은 조건에서 비용을 측정한다.

### Q. `volatile` 종료 플래그가 대기 중인 스레드도 깨우는가?
`volatile` 플래그를 바꿔도 `sleep()`이나 `wait()` 중인 스레드가 깨어나지는 않는다. 계산 루프는 반복할 때마다 플래그를 읽고 반응할 수 있지만, 대기 중에는 다음 검사로 넘어가지 못한다.

이 두 대기는 `interrupt()`를 보내면 `InterruptedException`으로 끝날 수 있다. 블로킹 I/O에서는 [[인터럽트와 작업 취소#취소 신호가 자원에 미치는 영향|중단 신호를 받은 뒤 채널과 셀렉터가 계속 열려 있는지]]도 확인한다.

### Q. `volatile` 참조로 공개한 필드는 언제 보일까?
완성한 객체의 참조를 `volatile` 필드에 쓰고 다른 스레드가 그 참조를 읽으면 대입 전에 초기화한 일반 필드 값도 보인다. 같은 객체를 다른 경로로 얻은 독자에게는 이 읽기·쓰기 쌍의 보장이 적용되지 않는다.

공개 뒤 필드를 수정한다면 별도 동기화가 필요할 수 있다. 불변 객체를 교체하더라도 [[Java Memory Model과 happens-before#Q. 두 volatile 필드에 설정값을 각각 저장하면 일관된 설정 스냅샷인가?|같은 처리 중 참조를 두 번 읽으면 이전 설정과 새 설정이 섞일 수 있다]].

### Q. CPU 캐시 일관성만으로 `volatile`을 생략할 수 있는가?
하드웨어의 캐시 일관성 프로토콜과 별개로, Java 코드는 JMM의 순서·가시성 계약을 따른다. `volatile` 쓰기는 동기화 순서상 같은 변수의 뒤따르는 읽기에 happens-before를 형성한다. JVM은 관찰 결과가 이 계약에 맞도록 컴파일러 최적화와 CPU 명령 배치를 조정한다. 실제 메모리 접근 경로는 CPU와 JVM 구현에 따라 달라진다.

### Q. volatile 배열을 한 번 대입한 뒤 원소만 바꾸면 다른 스레드에 공개되는가?
공개한 뒤의 `array[0] = value`는 일반 쓰기다. 배열을 채운 뒤 `volatile` 참조에 대입하고 소비자가 그 참조를 읽으면 대입 이전의 원소 초기화가 함께 공개된다.

원소를 계속 갱신하려면 원자적 배열이나 같은 락을 쓴다. 여러 원소를 묶은 스냅샷이 필요하면 배열을 복사해 새 참조를 공개한다.

### Q. CAS는 객체의 필드 값도 비교할까?
`AtomicReference.compareAndSet()`은 현재 참조와 기대 참조가 `==`일 때만 새 참조를 쓴다. 이 비교와 갱신을 한 번에 수행하는 원자적 연산이 CAS(compare-and-set)다. 필드 값이 같은 별도 객체를 기대값으로 넘기면 실패한다. 다른 스레드가 참조를 `A → B → A`로 바꿔도 처음 읽은 `A`를 쓴 비교는 성공할 수 있다(ABA 문제).

`AtomicStampedReference`에서 참조와 정수 버전을 함께 비교해도 버전을 정하는 쪽은 호출자다. `(A, 0) → (B, 1) → (A, 2)`로 갱신하면 처음 읽은 `(A, 0)`을 기대하는 CAS는 실패한다. 두 차례 모두 버전 0을 다시 쓰면 같은 CAS가 성공한다. [[StampedLock과 낙관적 읽기#Q. 같은 값을 다시 써도 검증이 실패할까?|쓰기 락 획득을 검증하는 stamp]]와는 용도가 다르다.

### Q. `sleep()`을 쓰면 종료 플래그가 보일까?
일반 `boolean` 필드는 충분히 기다린 뒤에도 새 값이 보인다는 보장이 없다. `sleep()`과 `yield()`에는 동기화 효과가 없다(JLS 25 §17.3). 종료 요청은 `volatile` 플래그나 인터럽트로 전달한다.

## 관련 개념
- [synchronized와 Lock](synchronized와%20Lock.md)
- [인터럽트와 작업 취소](인터럽트와%20작업%20취소.md) — 종료 플래그만으로 끝나지 않는 `take()` 대기를 인터럽트로 깨운다.
- [데드락과 경쟁 상태](데드락과%20경쟁%20상태.md)
- [Java Memory Model과 happens-before](Java%20Memory%20Model과%20happens-before.md)

## 참고 자료

- [JLS 25 §17.4·17.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html) — 동기화 순서·가시성·long/double 단일 접근 원자성과 배열 참조·원소의 구분.
- [Java SE 25 Thread](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html) — interrupt와 블로킹 API별 반응.
- [Java SE 25 AtomicReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html) — `compareAndSet`의 참조 동일성 비교.
- [Java SE 25 AtomicStampedReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicStampedReference.html) — 참조와 버전 값을 함께 비교하는 원자적 갱신.
- [JLS 25 §8.8.10](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.8.10) — `private` 생성자로 다른 클래스의 직접 인스턴스화를 제한하는 방식.
