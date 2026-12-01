---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "forkjoin", "parallelism", "concurrency", "work-stealing"]
updated: 2026-12-01
---

# Fork-Join 프레임워크

## 핵심 정의
1이 10,002개 있는 배열을 두 구간으로 나누면 각 구간의 합은 5,001이다. 한 구간을 다른 워커가 실행할 수 있게 맡기고(**fork**), 현재 워커는 나머지를 계산한 뒤 맡긴 결과를 기다려 합친다(**join**).

Java 7의 `ForkJoinPool`은 이런 [[분할 정복 알고리즘#반열린 구간과 종료 조건|겹치지 않는 하위 문제]]를 처리한다. 일을 끝낸 워커가 다른 워커의 대기열에서 작업을 가져오는 방식을 작업 훔치기(work stealing)라고 한다. 실제로 어떤 워커가 두 구간을 맡을지는 스케줄링에 달려 있다.

## 동작 원리 / 구조

핵심 구성 요소:
- **RecursiveTask\<V\>**: 결과값을 반환하는 작업. `compute()`를 오버라이드.
- **RecursiveAction**: 결과값이 없는 작업(부수 효과만 수행).
- **각 워커 스레드의 이중 종단 큐(deque)**: OpenJDK 25의 기본 LIFO 모드에서 소유 워커는 새 작업을 넣은 `top` 쪽에서 꺼내고, 다른 워커는 반대쪽 `base`의 오래된 작업을 훔친다. `asyncMode`는 로컬 처리도 FIFO로 바꾸는 별도 모드다. 소유자와 다른 워커가 서로 반대쪽에서 꺼내면 같은 쪽을 두고 경쟁하는 상황을 줄일 수 있다.

JShell에 아래 블록을 넣으면 두 구간의 합인 `10002`를 출력한다.

```java
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 10_000;
    private final long[] arr;
    private final int start, end;

    SumTask(long[] arr, int start, int end) {
        this.arr = arr; this.start = start; this.end = end;
    }

    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) {
            long sum = 0;
            for (int i = start; i < end; i++) sum += arr[i];
            return sum;
        }
        int mid = start + (end - start) / 2;
        SumTask left = new SumTask(arr, start, mid);
        SumTask right = new SumTask(arr, mid, end);
        left.fork();                 // 왼쪽을 스케줄링; 같은 워커가 실행할 수도 있음
        long rightResult = right.compute(); // 오른쪽은 현재 스레드가 직접 계산
        long leftResult = left.join();       // 왼쪽 결과 대기
        return leftResult + rightResult;
    }
}

long[] data = new long[10_002];
java.util.Arrays.fill(data, 1L);
long total = ForkJoinPool.commonPool().invoke(new SumTask(data, 0, data.length));
System.out.println(total);
```

원소가 모두 `1`인 배열을 받은 루트 작업은 `[0, 10002)`를 가운데 인덱스 `5001`에서 나눈다.

1. `left.fork()`로 `[0, 5001)`의 계산을 예약한다. 이쪽의 합은 `5001`이다.
2. 루트가 `right.compute()`로 `[5001, 10002)`를 직접 계산한다. 이쪽도 `5001`이다.
3. `left.join()`으로 왼쪽 결과를 받아 오른쪽 결과와 더한 `10002`를 반환한다.

같은 임계값으로 길이만 바꾸면 직접 더하는 **말단 구간**의 수가 달라진다.

| 배열 길이 | 말단 구간별 원소 수 | 직접 합산하는 구간 수 |
|---:|---|---:|
| 10,000 | 10,000 | 1 |
| 10,002 | 5,001 · 5,001 | 2 |
| 20,002 | 5,000 · 5,001 · 5,000 · 5,001 | 4 |

구간 네 개를 만들었다고 워커 네 개가 동시에 실행된다는 보장은 없다. 작은 구간으로 더 나누면 다른 워커가 가져갈 기회와 작업 생성·큐 처리 비용이 함께 늘어난다.

`fork()` 후 바로 `join()`하지 않고 오른쪽을 먼저 `compute()`하는 패턴이 중요하다. 한쪽을 직접 계산하면 불필요한 큐 연산을 줄인다. 양쪽을 fork해도 join 중 워커가 작업을 도울 수 있으므로 병렬성이 절반으로 줄어드는 것은 아니다.

왼쪽 작업의 합 `5001`은 다른 워커가 큐에서 훔쳐 계산할 수도 있고, 훔칠 워커가 없으면 같은 워커가 `join()`을 처리하면서 계산할 수도 있다. 두 경우 모두 최종 합은 `10002`다. 훔치기는 유휴 워커에게 일을 나눌 기회를 제공하며, 분할·큐 관리 비용을 회수할 만큼 빨라지는지는 작업량과 워커 수에 달려 있다.

## 실무 관점
- CPU 바운드(computation-heavy)이고 재귀적으로 분할 가능한 작업(정렬, 이미지 처리, 대용량 배열 연산, 재귀 알고리즘)에 적합하다. I/O 바운드 작업에는 적합하지 않다. 블로킹 I/O가 워커 스레드를 점유하면 공용 풀 전체의 병렬성이 떨어지기 때문이다.
- OpenJDK의 일반적인 병렬 스트림은 `ForkJoinPool.commonPool()`을 활용하므로, 내부에서 오래 블로킹하면 같은 풀을 쓰는 다른 병렬 스트림과 `CompletableFuture` 비동기 단계도 지연될 수 있다. 커스텀 `ForkJoinPool`의 작업 안에서 스트림의 종단 연산을 실행하는 방법은 Oracle JDK 27에서 별도 풀을 사용하는 것을 확인했다. 다만 Stream API가 실행기 선택을 명시적으로 받거나 특정 풀을 보장하는 계약은 아니므로 사용 JDK에서 검증한다. 명확한 실행기 소유·취소 계약이 필요하면 작업을 실행기에 직접 제출하는 방식도 고려한다.
- OpenJDK 25 공용 풀의 기본 목표 병렬성은 JVM이 인식한 프로세서 수에서 1을 뺀 값이며, 최소 1과 구현 상한을 적용한다. 실제 워커 수는 작업과 블로킹 상태에 따라 달라진다. Java SE 25에서 실행 중 목표를 바꾸려면 `setParallelism(int)`을 사용한다. 아래처럼 공용 풀의 값을 JVM 시작 시 고정하면 이후 메서드 호출은 `UnsupportedOperationException`을 던진다.

  ```text
  -Djava.util.concurrent.ForkJoinPool.common.parallelism=2
  ```

  이 풀을 공유하는 다른 작업에도 변경이 적용된다.
- 임계값(threshold)을 너무 작게 잡으면 작업 분할/객체 생성 오버헤드가 실제 계산 비용을 초과해 순차 처리보다 느려질 수 있다. 반대로 너무 크게 잡으면 병렬성을 충분히 활용하지 못한다. 벤치마크로 조정해야 하는 값이다.
- `ManagedBlocker` 인터페이스를 이용하면 Fork-Join 작업 내부에서 불가피하게 블로킹이 필요할 때 풀이 일시적으로 추가 스레드를 보충하도록 알려줄 수 있다. 이를 쓰지 않고 그냥 블로킹하면 풀의 유효 병렬성이 그만큼 줄어든다. 별도 풀에서 `maximumPoolSize`에 도달해 보충할 수 없으면 기본 정책은 `RejectedExecutionException`을 던진다. `saturate` 조건자가 `true`를 반환하도록 하면 예외 없이 블로킹할 수 있지만 실행 가능한 워커가 더 줄 수 있다.
- `awaitQuiescence()`를 풀 외부에서 호출하면 대기하는 동안 호출 스레드가 큐의 작업을 직접 수행할 수 있다. 작업을 특정 워커에서만 실행해야 한다면 이 관측 메서드를 단순한 대기 호출로 취급하지 않는다.

## 심화 Q&A

### Q. 작업 훔치기(work-stealing)가 일반 스레드 풀의 공유 큐 방식보다 확장성이 좋은 이유는?
분할한 하위 작업을 각 워커의 큐에서 주로 처리할 수 있다면, 작업 훔치기는 하나의 공유 큐에 요청이 몰려 생기는 경합을 줄인다. 일이 남지 않은 워커는 다른 큐의 대기 작업을 가져가며, 공유 큐의 비용은 큐 구현과 제출·소비 패턴에 따라 달라진다. 실제 확장성은 작업 크기·분할·외부 제출량과 공유 데이터 경합을 함께 측정해야 한다.

### Q. 한쪽을 fork한 뒤 다른 쪽을 compute하는 것과 바로 join하는 것은 어떻게 다른가?
`left.fork(); right.compute(); left.join();`은 왼쪽을 다른 워커가 가져갈 기회를 주고 현재 워커도 오른쪽 계산을 진행한다. 반면 `left.fork(); left.join(); right.compute();`는 왼쪽이 끝난 뒤 오른쪽을 시작하므로 이 두 분기의 실행이 겹치지 않는다. `join()` 중 워커가 작업을 도울 수 있어도 아직 시작하지 않은 오른쪽 분기까지 병렬화해 주지는 않는다. 양쪽을 먼저 fork하고 join하는 방식도 병렬 실행이 가능하지만 큐 연산이 늘 수 있다. 여러 작업을 join할 때는 보통 마지막에 fork한 작업부터 join하거나 `invokeAll()`을 사용한다.

### Q. `ForkJoinPool.commonPool()`을 여러 기능(병렬 스트림, CompletableFuture, 직접 제출한 작업)이 공유할 때 어떤 장애 패턴이 나타나는가?
공용 풀은 애플리케이션 전체에서 하나만 존재하므로, 한 곳에서 제출한 작업이 오래 걸리거나 블로킹되면 풀의 제한된 워커 스레드가 모두 그 작업에 묶여 다른 병렬 스트림이나 `CompletableFuture.supplyAsync()` 콜백이 실행되지 못하고 대기하는 현상이 생긴다. 이는 스레드 풀이 부족해서가 아니라 하나의 공유 자원을 여러 용도가 암묵적으로 나눠 쓰다가 서로를 굶기는(starvation) 전형적인 사례로, 원인 파악이 어려운 간헐적 지연 장애로 나타나는 경우가 많다.

일반 호출 스레드에서 시작한 객체 배열의 `Arrays.parallelSort()`는 공용 풀을 사용할 수 있다. OpenJDK 25·27에서는 별도 풀의 워커 안에서 시작하면 그 풀의 워커도 정렬에 참여할 수 있다. API에 실행기를 지정하는 인자는 없다.

### Q. `RecursiveTask`와 `RecursiveAction`을 넘어 일반 `Runnable`/`Callable`을 `ForkJoinPool`에 제출하면 작업 훔치기의 이점을 그대로 받는가?
`Runnable`/`Callable`로 제출한 작업도 풀의 워커들이 분산 처리하므로, 재귀 분할을 하지 않는다는 이유만으로 작업 훔치기의 이점이 사라지지는 않는다. 공식 API는 외부에서 많은 작은 작업을 제출하는 경우도 활용 대상으로 설명한다. 제출한 Runnable 안에서 하위 `ForkJoinTask`를 fork/join하는 것도 가능하다. 실제 이득은 제출 API의 타입보다 작업 크기·블로킹 여부·분할과 경합에 달려 있으며, join하지 않는 이벤트형 작업에는 asyncMode도 검토한다.

### Q. Fork-Join 기반 병렬 스트림이 항상 순차 스트림보다 빠르지 않은 이유는?
병렬화에는 작업 분할, 스레드 간 조율, 결과 병합에 드는 고정 오버헤드가 있다. 데이터 크기가 작거나, 요소당 처리 비용이 매우 낮거나(단순 덧셈 등), 소스 자료구조가 분할하기 어려운 구조(예: `LinkedList`처럼 크기 파악과 분할이 비싼 컬렉션)라면 병렬화 오버헤드가 이득을 초과해 순차 스트림보다 느려진다. 병렬 스트림은 대용량 데이터 + 계산 비용이 큰 연산 + 분할이 쉬운 자료구조(배열, `ArrayList`) 조합에서 이득을 기대하기 쉬우며 실제 병목과 오버헤드를 측정해야 한다.

### Q. 실행 중인 RecursiveTask에 cancel(true)를 호출하면 작업이 즉시 멈추는가?
A. Java SE 25의 ForkJoinTask 기본 취소 구현은 `mayInterruptIfRunning` 값을 사용하지 않으므로, 이를 그대로 사용하는 RecursiveTask의 `compute()`를 인터럽트하지 않는다. 취소가 수락되어 `isDone()`·`isCancelled()`가 true이고 `join()`이 CancellationException을 던져도 작업 본문은 계속 실행 중일 수 있다. 취소 상태를 자원 정리 완료 신호로 사용하면 실행 중인 작업과 자원 해제가 충돌할 수 있다. 계산 루프가 취소 상태나 별도 종료 신호를 확인하고 정리한 뒤 완료를 알리도록 설계한다.

이 계약을 모든 ForkJoinTask 구현에 일반화하지는 않는다. Java SE 25의 `ForkJoinTask.adaptInterruptible(...)`로 만든 작업은 `cancel(true)`에서 실행 스레드의 인터럽트를 시도한다. Callable 오버로드는 Java 19, Runnable 오버로드는 Java 22부터 제공된다. 이 경우에도 인터럽트는 협력적 취소이므로 실제 종료·정리 완료와 취소 요청을 구분한다.

## 관련 개념
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [CompletableFuture](CompletableFuture.md)
- [가상 스레드](가상%20스레드.md)
- [Stream API](../컬렉션과%20스트림/Stream%20API.md)

## 참고 자료

- [Java SE 25 ForkJoinPool](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html) — work-stealing, `awaitQuiescence`의 호출자 작업 지원, `ManagedBlocker`와 보충 상한, `asyncMode`, `setParallelism` 제약.
- [Java SE 25 Arrays](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html) — 객체 배열 병렬 정렬의 공용 풀 사용과 실행기 인자 범위.
- [Java SE 25 ForkJoinTask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinTask.html) — fork/join 도움 실행, `invokeAll`·의존 관계, 기본 `cancel`과 인터럽트 가능한 어댑터의 계약·도입 버전.
- [Java SE 25 RecursiveTask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/RecursiveTask.html) — 분할 예제와 compute 계약.
- [Java SE 27 ForkJoinTask](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ForkJoinTask.html) — fork·join 의존 관계, 안쪽 작업부터 join하는 순서.
- [Java SE 27 Stream 패키지](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/package-summary.html) — 병렬 스트림의 실행·스레드 선택 계약; 특정 ForkJoinPool 선택은 API 보장과 구분.
- [OpenJDK jdk-25-ga ForkJoinPool](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java) — 공용 풀의 기본 목표 병렬성·구현 상한과 WorkQueue의 top push/pop, base steal/poll 및 FIFO 로컬 poll.
