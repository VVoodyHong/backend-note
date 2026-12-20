---
category: "Java/동시성과 멀티스레딩"
tags: ["java", "forkjoin", "parallelism", "concurrency", "work-stealing"]
aliases: ["ForkJoinPool", "작업 훔치기"]
updated: 2026-12-20
---

# Fork-Join 프레임워크

## 핵심 정의
1이 10,002개 있는 배열을 두 구간으로 나누면 각 구간의 합은 5,001이다. 한 구간을 다른 작업 스레드(워커)가 실행할 수 있게 맡기고(**fork**), 현재 워커는 [[#Q. `fork()` 직후 `join()`하면 두 구간이 동시에 실행되는가?|나머지를 계산한 뒤]] 맡긴 결과를 기다려 합친다(**join**).

Java 7의 `ForkJoinPool`은 이런 [[분할 정복 알고리즘#반열린 구간과 종료 조건|겹치지 않는 하위 문제]]를 처리한다. 일을 끝낸 워커가 다른 워커의 대기열에서 작업을 가져오는 방식을 작업 훔치기(work stealing)라고 한다. 실제로 어떤 워커가 두 구간을 맡을지는 스케줄링에 달려 있다.

## 동작 원리 / 구조

`SumTask`는 구간의 길이가 10,000 이하이면 직접 더하고, 그보다 길면 나눈다. JShell에 아래 블록을 넣으면 두 구간을 합친 `10002`를 출력한다.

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
        left.fork();                       // 왼쪽 계산 예약
        long rightResult = right.compute(); // 여기서 오른쪽 계산
        long leftResult = left.join();       // 왼쪽 결과 대기
        return leftResult + rightResult;
    }
}

long[] data = new long[10_002];
java.util.Arrays.fill(data, 1L);
var root = new SumTask(data, 0, data.length);
System.out.println(ForkJoinPool.commonPool().invoke(root));
```

원소가 모두 `1`인 배열을 받은 루트 작업은 `[0, 10002)`를 가운데 인덱스 `5001`에서 나눈다.

1. `left.fork()`로 `[0, 5001)`의 계산을 예약한다. 이쪽의 합은 `5001`이다.
2. 루트가 `right.compute()`로 `[5001, 10002)`를 직접 계산한다. 이쪽도 `5001`이다.
3. `left.join()`으로 왼쪽 결과를 받아 오른쪽 결과와 더한 `10002`를 반환한다.

입력을 바꿀 때는 `data`와 `root`를 모두 새로 만든다. 계산이 끝난 뒤 배열만 바꾸고 기존 `root.join()`을 호출하면 이미 계산한 `10002`를 돌려준다.

길이 10,002인 새 배열에서 `fill` 대신 `data[0] = Long.MAX_VALUE;`와 `data[5001] = 1;`만 실행한다. 나머지 원소는 0이다. 왼쪽 합은 `Long.MAX_VALUE`, 오른쪽 합은 1이다. 두 구간의 합은 각각 `long`에 들어가지만 최종 합은 범위를 넘어 `-9223372036854775808`(`Long.MIN_VALUE`)이 출력된다.

계산 도중 범위를 넘는 순간 실패하려면 두 덧셈을 모두 바꾼다.

- 반복문 본문은 `sum = Math.addExact(sum, arr[i]);`로 바꾼다.
- 마지막 합산은 `return Math.addExact(leftResult, rightResult);`로 바꾼다.

수정한 `SumTask`를 다시 선언하고 같은 입력으로 새 작업을 실행하면 마지막 합산에서 `ArithmeticException`이 나고 합계는 출력되지 않는다.

이번에는 길이 20,001인 배열을 다시 `1`로 채운다. 왼쪽은 길이가 10,000이라 바로 더하고, 오른쪽은 10,001이라 한 번 더 나눈다. 아래는 실행 순서와 무관하게 인덱스 순서로 그린 **말단 구간**이다.

```text
[0, 20001)           20,001개
├─ [0, 10000)        10,000개
└─ [10000, 20001)    10,001개
   ├─ [10000, 15000)  5,000개
   └─ [15000, 20001)  5,001개
```

| 배열 길이 | 말단 구간별 원소 수 | 직접 합산하는 구간 수 |
|---:|---|---:|
| 10,000 | 10,000 | 1 |
| 10,002 | 5,001 · 5,001 | 2 |
| 20,001 | 10,000 · 5,000 · 5,001 | 3 |
| 20,002 | 5,000 · 5,001 · 5,000 · 5,001 | 4 |

구간 네 개를 만들었다고 워커 네 개가 동시에 실행된다는 보장은 없다. 작은 구간으로 더 나누면 다른 워커가 가져갈 기회와 작업 생성·큐 처리 비용이 함께 늘어난다.

`fork()` 후 바로 `join()`하지 않고 오른쪽을 먼저 `compute()`하는 패턴이 중요하다. 한쪽을 직접 계산하면 불필요한 큐 연산을 줄인다. 양쪽을 fork해도 join 중 워커가 작업을 도울 수 있으므로 병렬성이 절반으로 줄어드는 것은 아니다.

처음의 **길이 10,002인 배열**로 돌아가자. 왼쪽 합 `5001`은 다른 워커가 작업을 훔쳐 계산하거나, 아무도 가져가지 않으면 원래 워커가 `join()` 중에 계산한다. 어느 쪽이든 최종 합은 `10002`다. 작업 분산의 이득이 분할·큐 관리 비용보다 큰지는 작업량과 워커 수에 달려 있다.

`SumTask`처럼 결과를 반환하는 작업은 `RecursiveTask<V>`를 상속해 `compute()`를 구현한다. 반환값이 없는 작업에는 `RecursiveAction`을 쓴다.

OpenJDK 25에서 워커마다 양쪽 끝에서 작업을 꺼낼 수 있는 덱(deque)이 있다. 소유 워커는 `top` 쪽에 새 작업을 넣고, 다른 워커는 `base` 쪽에서 오래된 작업을 훔친다. 기본 모드에서는 양쪽이 꺼내는 끝이 달라 경합을 줄일 수 있다.

워커가 하나인 풀에서 A, B를 차례로 `fork()`한 부모 작업이 `join()` 없이 끝났다. 남은 두 작업 중 어느 쪽이 먼저 실행될까? JBR 25와 Oracle JDK 27에서 실행 순서는 같았다.

- 기본 모드에서는 `top` 쪽에서 나중에 넣은 작업부터 꺼내 **B → A** 순으로 실행했다(후입선출, LIFO).
- `asyncMode=true`에서는 `base` 쪽에서 먼저 넣은 작업부터 꺼내 **A → B** 순으로 실행했다(선입선출, FIFO).

## 실무 관점
- CPU 사용이 많은 정렬·이미지 처리·배열 연산처럼 재귀적으로 나누기 쉬운 작업에 적합하다. 반대로 워커가 입출력(I/O)을 기다리며 막히면 공용 풀에서 다른 작업을 동시에 처리할 여력이 줄어든다.
- OpenJDK의 병렬 스트림은 대개 공용 풀(`ForkJoinPool.commonPool()`)을 쓴다. Oracle JDK 27에서 별도 풀 안에서 종단 연산을 시작하자 [[Stream API#병렬 스트림|호출 스레드가 속한 풀]]을 썼다. Stream API는 특정 실행기를 보장하지 않는다.
- OpenJDK 25 공용 풀의 기본 목표 병렬성은 JVM이 인식한 프로세서 수에서 1을 뺀 값이며, 최소 1과 구현 상한을 적용한다. 실제 워커 수는 작업과 블로킹 상태에 따라 달라진다. Java SE 25에서 실행 중 목표를 바꾸려면 `setParallelism(int)`을 사용한다. 이 변경은 공용 풀을 공유하는 다른 작업에도 적용된다.

  시작할 때 목표를 고정한 경우도 비교해 보자. 새 터미널에서 JShell을 다음과 같이 시작한다. `-R`은 코드 조각을 실행하는 JVM에 옵션을 전달한다.

  ```bash
  jshell -R-Djava.util.concurrent.ForkJoinPool.common.parallelism=2
  ```

  JDK 27에서 `ForkJoinPool.commonPool().getParallelism()`은 `2`였다. 이 상태에서 `ForkJoinPool.commonPool().setParallelism(3)`을 호출하자 `UnsupportedOperationException`이 발생했다.

- `SumTask`에 1로 채운 길이 20,001의 배열을 넘기고 `THRESHOLD`만 바꿔 보자. 10,000이면 위의 세 구간, 10,001이면 두 구간, 20,001이면 한 구간에서 직접 더한다. 합은 모두 20,001이다. 같은 풀에서 매번 새 루트로 실행해 구간을 더 나눈 만큼 실행 시간이 줄었는지 비교한다.
- `awaitQuiescence()`를 풀 외부에서 호출하면 대기하는 동안 호출 스레드가 큐의 작업을 직접 수행할 수 있다. 작업을 특정 워커에서만 실행해야 한다면 이 관측 메서드를 단순한 대기 호출로 취급하지 않는다.

### 블로킹을 알린 워커의 보충

`ForkJoinPool.managedBlock()`에 `ManagedBlocker`를 넘기면 풀은 워커가 대기하기 전에 실행 가능한 워커를 보충할지 판단한다. 일반 블로킹 호출이 워커를 점유하면 다른 작업에 쓸 병렬성이 줄 수 있다. 보충하려는데 `maximumPoolSize`에 막히면 기본 정책은 `RejectedExecutionException`을 던진다. `saturate` 조건자가 `true`를 반환하면 실행 가능한 워커가 줄어도 대기를 허용한다.

JBR 25와 Oracle JDK 27에서 목표 병렬성과 최대 워커 수를 모두 1로 두었다. 유일한 워커는 닫힌 래치에서 대기하며, `saturate`는 기본 정책을 썼다. 대기하지 않는 워커를 몇 개 유지할지 정하는 `minimumRunnable`만 바꾸었다.

| 유지할 워커 수 | 유일한 워커에서 일어난 일 |
|---:|---|
| 1 | 워커를 보충할 수 없어 `block()`을 호출하기 전에 예외 발생 |
| 0 | `block()`에서 대기. 래치를 열자 작업 완료 |

두 경우 모두 **제출은 성공했다**. 첫 행의 `RejectedExecutionException`은 워커가 블로킹을 알리고 보충을 요청하는 과정에서 발생했다. 둘째 행은 풀 밖에서 래치를 열었다. 래치를 열 작업까지 같은 풀에 제출했다면 실행할 워커가 없어 진행이 멈출 수 있다. [[Semaphore와 CountDownLatch와 CyclicBarrier#초기화 세 건의 완료와 성공 확인하기|래치를 여는 작업과 기다리는 작업의 관계]]도 함께 확인한다.

## 심화 Q&A

### Q. 작업 훔치기(work-stealing)는 언제 큐 경합을 줄이는가?
각 워커가 주로 자기 큐의 하위 작업을 처리하면 공유 큐 한 곳에 몰리던 경합이 줄어든다. 일이 떨어진 워커는 다른 큐에서 대기 중인 작업을 가져온다. 공유 큐의 비용은 큐 구현과 제출·소비 패턴에 달려 있다. 워커 수를 늘릴 때 작업 크기와 분할 방식, 외부 제출량, 공유 데이터 경합을 함께 측정한다.

### Q. `fork()` 직후 `join()`하면 두 구간이 동시에 실행되는가?
`left.fork()` 직후 `left.join()`부터 하면 왼쪽이 끝나야 `right.compute()`를 시작한다. 두 구간을 겹치려면 왼쪽을 맡긴 다음 오른쪽을 먼저 계산한다. 워커가 `join()` 중 일부 작업을 도와도 아직 시작하지 않은 오른쪽까지 처리해 주지는 않는다.

양쪽을 먼저 `fork()`해도 병렬 실행은 가능하나 작업을 큐에 넣고 꺼내는 비용이 더 든다. 여러 작업을 합칠 때는 마지막에 맡긴 작업부터 `join()`하거나 `invokeAll()`을 검토한다.

### Q. 병렬 스트림의 지연이 왜 `supplyAsync()`에도 나타나는가?
공용 풀의 워커를 병렬 스트림이 모두 점유하면 실행기를 지정하지 않은 `CompletableFuture.supplyAsync()`도 시작을 기다릴 수 있다. [[CompletableFuture#Q. 짧은 계산도 공통 풀에서 밀릴 수 있을까?|JDK에 따른 기본 실행기 선택]]과 지연 시점에 워커가 처리하던 일을 확인한다.

일반 호출 스레드에서 시작한 객체 배열의 `Arrays.parallelSort()`는 공용 풀에 분할 작업을 보낼 수 있다. OpenJDK 25·27은 별도 풀에서 호출해도 공용 풀의 목표 병렬성을 읽는다. 이 값이 1이면 호출한 스레드에서 순차 정렬한다.

목표 병렬성이 4인 별도 풀에서 `Integer` 원소 65,536개를 담은 같은 배열을 정렬했다. 공용 풀의 목표가 1일 때는 별도 풀의 워커 한 개, 4일 때는 별도 풀의 워커 네 개에서 비교 함수가 실행됐다. `Arrays.parallelSort()`에는 실행기를 지정하는 인자가 없다.

### Q. `Runnable`도 `ForkJoinPool`에서 작업 훔치기를 활용하는가?
`Runnable`·`Callable`로 제출한 작업도 워커가 나눠 처리한다. 외부에서 작은 작업을 많이 제출하거나 `Runnable` 내부에서 하위 `ForkJoinTask`를 나눌 때도 활용할 수 있다.

실제 이득은 작업의 크기·블로킹 여부·분할 비용·경합에 달려 있다. `join()`하지 않는 이벤트형 작업에는 `asyncMode`도 검토한다.

### Q. Fork-Join 기반 병렬 스트림이 항상 순차 스트림보다 빠르지 않은 이유는?
병렬화에는 작업 분할, 스레드 간 조율, 결과 병합 비용이 든다. 데이터가 적거나 요소당 연산이 단순하면 이 비용 때문에 순차 스트림이 빠를 수 있다.

OpenJDK 25·27에서 `0`부터 `4095`까지 담은 두 목록의 첫 `trySplit()`을 비교했다. `LinkedList.size()`는 저장된 크기를 읽으며, 비용 차이는 분할할 때 생긴다.

| 목록 | 분리된 원소 수 | 남은 원소 수 |
|---|---:|---:|
| `ArrayList` | 2,048 | 2,048 |
| `LinkedList` | 1,024 | 3,072 |

`ArrayList`는 인덱스 범위를 나눴다. `LinkedList`는 앞 노드 1,024개를 따라가며 참조를 배열에 복사했다. 두 목록의 합은 순차·병렬 모두 8,386,560이었다. 분할과 복사 비용의 영향은 입력 크기와 원소당 계산량에 따라 달라진다.

### Q. `cancel(true)`가 계산도 멈출까?
`RecursiveTask.compute()`는 취소가 성공해도 계속 실행될 수 있다. Java SE 25의 `ForkJoinTask` 기본 구현은 `mayInterruptIfRunning`을 무시한다. `isDone()`과 `isCancelled()`가 모두 `true`이고 `join()`이 `CancellationException`을 던져도 본문이 끝났다는 뜻은 아니다.

이때 자원을 바로 해제하면 실행 중인 작업과 충돌한다. 계산 루프가 취소 상태나 별도 종료 신호를 확인하고, 자원 정리를 마친 뒤 완료를 알리게 한다.

Java SE 25의 `ForkJoinTask.adaptInterruptible(...)`로 만든 작업은 `cancel(true)`에서 실행 스레드의 인터럽트를 시도한다. `Callable` 오버로드는 Java 19, `Runnable` 오버로드는 Java 22부터 제공된다. 이 경우에도 인터럽트에 응답하고 정리를 마치는 일은 작업의 몫이다.

## 관련 개념
- [ExecutorService와 스레드 풀](ExecutorService와%20스레드%20풀.md)
- [CompletableFuture](CompletableFuture.md)
- [가상 스레드](가상%20스레드.md)
- [Stream API](../컬렉션과%20스트림/Stream%20API.md)

## 참고 자료

### 하위 작업의 분할과 합류

- [Java SE 25 RecursiveTask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/RecursiveTask.html) — 분할 예제와 compute 계약.
- [Java SE 25 Math.addExact](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html#addExact(long,long)) — `long` 덧셈의 범위 초과 검사.
- [Java SE 25 ForkJoinTask](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinTask.html) — fork/join 도움 실행, `invokeAll`·의존 관계, 기본 `cancel`과 인터럽트 가능한 어댑터의 계약·도입 버전.
- [Java SE 27 ForkJoinTask](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/ForkJoinTask.html) — fork·join 의존 관계, 안쪽 작업부터 join하는 순서.
- [Java SE 25 ForkJoinPool](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html) — work-stealing, `awaitQuiescence`의 호출자 작업 지원, `ManagedBlocker`와 보충 상한, `asyncMode`, `setParallelism` 제약.

### 공용 풀과 병렬 스트림

- [JDK 25 jshell](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jshell.html) — 코드 실행 JVM에 옵션을 전달하는 `-R`.
- [OpenJDK jdk-25-ga ForkJoinPool](https://raw.githubusercontent.com/openjdk/jdk/jdk-25-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java) — 공용 풀의 기본 목표 병렬성·구현 상한과 WorkQueue의 top push/pop, base steal/poll 및 FIFO 로컬 poll.
- [Java SE 25 Arrays](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html) — 객체 배열 병렬 정렬의 공용 풀 사용과 실행기 인자 범위.
- [OpenJDK 25 Arrays.parallelSort](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/Arrays.java#L794-L806)와 [OpenJDK 27 구현](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/util/Arrays.java#L794-L806) — 객체 배열 분할에 적용하는 공용 풀의 목표 병렬성.
- [Java SE 27 Stream 패키지](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/stream/package-summary.html) — 병렬 스트림의 스레드 선택 범위. 특정 `ForkJoinPool`을 쓰는지는 구현에 달려 있다.
- [OpenJDK jdk-25-ga LinkedList](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/util/LinkedList.java#L1190-L1239) — 크기 필드와 분할 시 노드를 따라 참조를 배열에 복사하는 구현.
