---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "volatile", "jmm", "visibility", "concurrency"]
updated: 2026-12-01
---

# volatile과 가시성

## 핵심 정의
`volatile`은 같은 변수의 쓰기와 이후 읽기 사이에 가시성·순서를 보장하는 키워드다. CPU 캐시를 우회해 매번 DRAM에 접근하거나 물리적으로 즉시 전파하라는 명령은 아니다. 자바 메모리 모델(Java Memory Model, JMM) 관점에서는 `volatile` 쓰기가 happens-before 관계를 형성해 가시성(visibility)과 명령어 재정렬(instruction reordering)에 제약을 주고, 단일 volatile 읽기·쓰기의 원자성(atomicity)은 보장하지만 `++` 같은 복합 연산은 원자적으로 만들지 않는다.

즉 `volatile`은 "값을 최신으로 보이게" 하는 도구이지 "동시에 하나만 접근하게" 하는 도구가 아니다. 이 차이를 혼동하면 여전히 경쟁 상태(race condition)가 발생한다.

## 동작 원리 / 구조

```mermaid
sequenceDiagram
    participant T1 as Thread A
    participant MM as volatile 동기화 순서
    participant T2 as Thread B
    T1->>MM: flag = true (volatile write)
    Note over MM: happens-before 관계 성립
    T2->>MM: flag 읽기 (volatile read)
    MM-->>T2: true (해당 쓰기 이후 읽기, 재쓰기 없음)
```

동기화 없이 공유 변수를 읽을 때는 JIT가 값을 레지스터에 유지하거나 명령을 재배치할 수 있다. 다른 스레드의 쓰기를 언제 관찰하는지는 JMM의 동기화 관계로 판단한다. `volatile`은 다음을 강제한다.

1. **쓰기와 읽기**: volatile 접근은 동기화 순서에 참여하고, 쓰기는 같은 변수의 이후 읽기에 happens-before를 만든다.
2. **주변 상태 공개**: 쓰기 이전 일반 필드 변경도 그 쓰기 이후 읽기를 거친 코드에 보이도록 제약한다.
3. **구현**: JIT과 CPU는 이 계약을 만족하는 배리어·캐시 일관성 연산을 사용한다. 모든 앞뒤 명령 재정렬을 일률적으로 금지하는 것은 아니다.

```java
private volatile boolean running = true;

// Thread A
void stop() { running = false; }

// Thread B
void loop() {
    while (running) {
        // 작업 수행
    }
}
```

이 예시에서 `running`이 `volatile`이 아니면 JIT 컴파일러가 `while (running)`을 `while (true)`로 최적화해버려(값이 바뀌지 않는다고 가정) Thread B가 영원히 루프를 빠져나오지 못하는 실제 장애가 발생할 수 있다.

반면 다음은 여전히 안전하지 않다.

```java
private volatile int count = 0;
void increment() { count++; } // read-modify-write, 원자적이지 않음
```

`count++`은 "읽기 → 증가 → 쓰기" 세 단계로 이루어지므로 두 스레드가 동시에 실행하면 값 손실(lost update)이 발생한다. `volatile`은 가시성만 보장할 뿐 복합 연산의 원자성은 보장하지 않기 때문이다.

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
아니다. `volatile`은 해당 필드 자체의 읽기/쓰기에만 happens-before를 적용한다. 다만 객체 참조가 담긴 필드가 `volatile`이고, 그 객체가 완전히 생성된 이후(생성자 종료 후)에 그 참조를 `volatile` 필드에 대입했다면, 대입 시점의 happens-before 규칙 덕분에 그 객체의 필드들(대입 이전에 쓰인 것들)까지 함께 안전하게 공개된다. 하지만 참조를 넘긴 이후 그 객체의 내부 필드를 다시 변경한다면, 그 필드가 별도로 `volatile`이거나 다른 동기화 수단으로 보호되지 않는 한 가시성이 보장되지 않는다.

### Q. CPU 캐시 일관성 프로토콜(MESI 등)이 있는데 왜 애플리케이션 코드에서 `volatile`이 따로 필요한가?
A. 하드웨어의 캐시 일관성 프로토콜과 별개로, Java 코드는 JMM의 순서·가시성 계약을 따른다. `volatile` 쓰기는 동기화 순서상 같은 변수의 뒤따르는 읽기에 happens-before를 형성한다. JVM은 관찰 결과가 이 계약에 맞도록 컴파일러 최적화와 CPU 명령 배치를 조정한다. 실제 메모리 접근 경로는 CPU와 JVM 구현에 따라 달라진다.

### Q. volatile 배열을 한 번 대입한 뒤 원소만 바꾸면 다른 스레드에 공개되는가?
A. 배열을 채운 뒤 volatile 참조에 대입하고, 소비자가 그 참조를 읽으면 대입 이전의 원소 초기화는 함께 공개된다. 그러나 이후의 `array[0] = value`는 일반 쓰기다. 초기 공개와 후속 변경을 구분하고, 원소를 계속 갱신하려면 원자적 배열이나 동일 락을 사용한다. 여러 원소를 묶은 스냅샷이 필요하면 배열을 복사해 새 참조를 공개한다.

### Q. `AtomicReference.compareAndSet`은 어떤 상태를 비교하는가?
A. 현재 참조와 기대 참조를 `==`로 비교한다. 필드 값이 같은 별도 객체를 기대값으로 넘기면 실패한다. 다른 스레드가 참조를 `A → B → A`로 바꾸면 처음 읽은 `A`를 사용한 비교는 성공할 수 있다(ABA 문제). 중간 갱신 여부까지 확인해야 하면 갱신마다 버전 값을 바꾸는 규칙을 두고 `AtomicStampedReference`로 참조와 버전을 함께 비교한다.

### Q. 루프 안에 sleep을 넣으면 일반 boolean 종료 플래그도 결국 보이는가?
A. JLS 25 §17.3은 `sleep()`과 `yield()`에 동기화 효과가 없다고 명시한다. CPU를 양보하거나 시간을 충분히 기다려도 happens-before를 대신하지 못한다. volatile 또는 인터럽트 등 명시적인 종료 프로토콜을 사용한다.

## 관련 개념
- [[synchronized와 Lock]]
- [[ThreadLocal]]
- [[데드락과 경쟁 상태]]
- [[Java Memory Model과 happens-before]]

## 참고 자료

- [JLS 25 §17.4·17.7](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html) — 동기화 순서·가시성·long/double 단일 접근 원자성과 배열 참조·원소의 구분.
- [Java SE 25 Thread](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html) — interrupt와 블로킹 API별 반응.
- [Java SE 25 AtomicReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicReference.html) — `compareAndSet`의 참조 동일성 비교.
- [Java SE 25 AtomicStampedReference](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/atomic/AtomicStampedReference.html) — 참조와 버전 값을 함께 비교하는 원자적 갱신.
