---
category: "컴퓨터 과학/운영체제"
tags: ["computer-science", "운영체제", "cpu스케줄링", "프로세스", "성능"]
aliases: ["CPU Scheduling"]
updated: 2026-12-20
---

# CPU 스케줄링

## 핵심 정의
CPU 스케줄링(CPU scheduling)은 실행 준비가 된 작업 중 누구에게 CPU를 주고 언제 다음 작업으로 넘길지 정하는 운영체제의 역할이다. 긴 작업을 잠시 멈춰 짧은 작업에 기회를 주면 짧은 작업의 첫 응답은 빨라지지만 긴 작업의 완료는 늦어질 수 있다.

실행 중인 작업을 운영체제가 멈춰 다른 작업에 CPU를 줄 수 있으면 **선점형**(preemptive)이다. **비선점형**(non-preemptive)에서는 작업이 끝나거나 입출력(I/O) 대기 등으로 스스로 CPU를 내놓을 때까지 기다린다.

## 동작 원리 / 구조

### 주요 스케줄링 알고리즘

시각 0에 A와 B가 이 순서로 단일 CPU의 준비 큐에 들어온다. A의 실행량은 8ms, B는 2ms다. I/O 대기와 전환 비용은 뺀다. **선착순**(First-Come, First-Served, FCFS)으로 실행할 때와 **라운드 로빈**(Round Robin, RR)으로 2ms씩 번갈아 실행할 때를 비교한다.

```text
실행 순서 (ms)
FCFS  A [0, 8) → B [8, 10)
RR    A [0, 2) → B [2, 4)
               → A [4, 10)
```

B는 FCFS에서 8ms에, RR에서 2ms에 처음 실행된다. RR에서 B가 끝난 4ms부터는 A만 남는다. A가 2ms씩 세 번 연달아 선택되므로 그림에는 `[4, 10)`으로 합쳐 표시했다. A의 완료는 8ms에서 10ms로 늦어진다. [[#Q. RR의 할당 시간을 절반으로 줄이면 B도 두 배 빨리 끝날까?|1ms씩 번갈아 실행하면]] B의 첫 응답과 완료 시각 중 어느 쪽이 바뀔까?

이 계산의 B는 이미 **OS가 CPU에 배치할 수 있는 실행 흐름**이다. [[ExecutorService와 스레드 풀#동작 원리 / 구조|Java 실행기의 워커와 대기 큐를 나눈 예]]에서는 큐에 들어간 B를 먼저 워커가 가져가야 한다.

| 알고리즘 | 다음 작업을 고르는 기준 |
|---|---|
| FCFS | 준비 큐에 먼저 도착한 작업 |
| SJF | 다음 CPU 실행 구간이 가장 짧은 작업 |
| 라운드 로빈(RR) | 할당 시간을 다 쓴 작업은 뒤로 보내고 큐 맨 앞 작업 선택 |
| 우선순위 | 실행 가능한 작업 중 우선순위가 가장 높은 작업 |
| 다단계 피드백 큐(MLFQ) | CPU 사용 이력에 따라 큐를 옮기며 상위 큐부터 선택 |
| 기존 Linux CFS | 가상 실행 시간이 가장 작은 작업 |

FCFS에서 긴 작업 뒤에 짧은 작업이 줄 서는 현상을 호위 효과(convoy effect)라 한다. SJF(Shortest Job First)는 동시에 도착한 작업의 실행 길이를 이미 안다면 평균 대기 시간을 최소화한다. [[#Q. B가 늦게 도착해도 SJF의 평균 대기 시간이 가장 짧을까?|더 짧은 작업이 뒤늦게 도착하면]] 선점할 수 있는지도 중요하다.

첫 예에서 SJF는 B를 먼저 실행하므로 B는 기다리지 않고 A만 2ms 기다린다. 평균 대기 시간은 FCFS의 4ms에서 SJF의 1ms로 줄어든다.

우선순위가 낮아 계속 밀릴 때는 대기할수록 우선순위를 높이는 에이징(aging)이 도움이 된다. MLFQ에서 작업을 어느 큐로 올리고 내릴지는 구현 정책에 따라 달라진다.

### 스케줄링 지표
첫 예제의 A·B는 모두 0ms에 도착하고 I/O가 없다. **응답 시간**은 처음 실행되기까지, **반환 시간**(turnaround)은 완료될 때까지다. **대기 시간**은 준비 큐에서 보낸 시간을 모두 합한다.

| 정책·작업 | 응답 | 대기 | 반환 |
|---|---:|---:|---:|
| FCFS · A | 0ms | 0ms | 8ms |
| FCFS · B | 8ms | 8ms | 10ms |
| Round Robin · A | 0ms | 2ms | 10ms |
| Round Robin · B | 2ms | 2ms | 4ms |

Round Robin의 A는 곧바로 시작했지만 B가 실행된 2~4ms에는 큐에서 기다렸다. 그래서 응답 시간과 대기 시간이 다르다.

이번에는 A가 첫 2ms를 실행한 뒤 I/O를 3ms 기다리게 한다. A의 총 CPU 사용량은 여전히 8ms다.

```text
구간(ms)   0~2   2~4   4~5   5~11
CPU         A     B    유휴     A
A의 상태    실행   I/O   I/O    실행
```

A는 B가 실행 중일 때도 준비 큐에 없었다. 반환 시간은 10ms에서 11ms로 늘었지만 준비 큐 대기는 `11 − 8 − 3 = 0ms`로 줄었다. 반환 시간에서 CPU 시간만 빼면 I/O 대기까지 준비 큐 대기로 잘못 센다.

### Linux CFS와 EEVDF

기존 CFS(Completely Fair Scheduler)는 실행 가능한 작업을 가상 실행 시간(`vruntime`) 순서의 레드-블랙 트리로 관리했다. 가장 왼쪽에 있는 작업의 가상 실행 시간이 가장 짧다.

Linux 6.6부터 fair class는 EEVDF(Earliest Eligible Virtual Deadline First) 방식으로 작업을 고르기 시작했다. CPU 시간을 자기 몫 이하로 받은 작업(`lag ≥ 0`) 중 가상 마감(virtual deadline)이 가장 빠른 작업을 선택한다.

한 CPU에서 A·B·C 세 작업만 경쟁하고, 가중치를 모두 1로 놓자. 이때 기준 가상 시간은 세 `vruntime`의 평균인 `(7 + 8 + 9) / 3 = 8`이다. 각 작업이 공정한 몫보다 얼마나 덜 실행됐는지 나타내는 `lag`는 이 예에서 `8 − vruntime`으로 구한다.

각 작업의 가상 마감은 이미 표와 같이 정해져 있다고 하자. 다음 작업을 고를 때 어느 열부터 봐야 할까?

| 작업 | `vruntime` | `lag` | 가상 마감 |
|---|---:|---:|---:|
| A | 7 | +1 | 15 |
| B | 8 | 0 | 12 |
| C | 9 | -1 | 11 |

- 이전 CFS는 `vruntime`이 가장 작은 **A**를 먼저 고른다.
- EEVDF는 `lag`가 0 이상인 **A와 B**만 후보로 삼는다. 이 중 가상 마감이 빠른 **B**를 고른다. C의 가상 마감 11은 전체에서 가장 빠르지만 C는 이미 자기 몫보다 더 실행됐다.

가상 마감은 fair class 안에서 다음 실행 대상을 고르는 기준이다. 실제 시각의 완료를 보장하는지 따질 때는 `SCHED_DEADLINE` 같은 별도 정책의 계약을 본다. fair class는 nice 가중치, CPU별 실행 큐(per-CPU runqueue), CPU 대역폭 제어도 사용한다.

nice 값(−20~19)이 낮을수록 가중치가 커져 같은 실행 시간 동안 `vruntime`이 천천히 증가한다. 같은 스케줄링 그룹에서 한 CPU를 계속 놓고 경쟁하는 작업 둘을 생각해 보자. nice가 10인 작업과 11인 작업의 장기 CPU 몫은 대략 55%와 45%다. 이 비율은 두 작업이 실제로 실행된 시간을 합산해 비교한다.

## 실무 관점
- **실행할 수 있는 작업 수**는 애플리케이션의 스레드 풀 크기와 블로킹 대기에 영향을 받는다. 요청이 풀 안에서 워커를 기다리는지, 워커가 CPU를 기다리는지 먼저 구분한다.
- **허용된 CPU 시간**을 짧은 구간에 다 쓰면 다음 주기까지 실행이 제한될 수 있다. 이를 스로틀링(throttling)이라 한다. Kubernetes의 `resources.limits.cpu`를 설정한 서비스라면 노드 전체 CPU 사용률과 함께 [[#Q. CPU를 기다린 이유가 쿼터 제한인지 어떻게 확인할까?|같은 구간의 cgroup 실행 제한 횟수와 시간]]을 본다.

### JVM이 보는 CPU 수를 바꾸면 실행 한도도 바뀔까?

HotSpot JDK 25는 지원되는 Linux 컨테이너에서 기본적으로 컨테이너의 자원 정보를 읽는다. `-XX:ActiveProcessorCount`로 덮어쓰는 값은 JVM이 GC와 실행기의 기본 크기 계산 등에 쓰는 CPU 수다.

같은 macOS 호스트에서 JBR 25.0.3과 Oracle JDK 27.0.1.1을 이 옵션만 바꿔 실행했다. 두 JDK에서 `Runtime.getRuntime().availableProcessors()`는 지정한 값과 같았다. 풀의 **목표 병렬성**도 같은 숫자일까?

| 지정한 CPU 수 | 1개 | 2개 | 4개 |
|---|---:|---:|---:|
| 공통 풀 | 1 | 1 | 3 |
| 가상 스레드 스케줄러 | 1 | 2 | 4 |
| 직접 만든 풀 | 5 | 5 | 5 |

공통 풀은 `ForkJoinPool.getCommonPoolParallelism()`, 가상 스레드 스케줄러는 `VirtualThreadSchedulerMXBean`의 `getParallelism()`으로 읽었다. `new ForkJoinPool(5)`로 만든 풀은 명시한 값을 유지했다.

[[Stream API#병렬 스트림|공통 풀의 목표가 1일 때도 콜백 둘이 겹친 예]]에서는 워커 한 명과 호출 스레드가 함께 일했다.

어느 값도 커널이 배정한 CPU 시간을 말해 주지는 않는다. Linux 컨테이너에서 허용된 CPU 목록은 `cpuset`, 주기별 시간 한도는 [[#Q. CPU limit가 1이면 항상 코어 하나에서만 실행되는가?|cpu.max와 상위 그룹 설정]]에서 확인한다.

### 중간 우선순위 작업이 높은 우선순위 작업을 오래 기다리게 할 때

CPU 하나에서 고정 우선순위가 `H > M > L`인 선점형 정책을 가정한다. 시각 1ms에 높은 우선순위 H가 L의 락을 기다리기 시작하고 M도 실행 준비가 된다. L은 락을 풀기까지 CPU 시간 2ms, M은 일을 끝내기까지 4ms가 남았다. 전환과 락 요청에 걸리는 시간은 계산에서 뺀다.

```text
실행 순서 (ms)
상속 없음  M [1, 5) → L [5, 7)
           → H가 7ms에 재개
상속 적용  L [1, 3)
           → H가 3ms에 재개
```

첫 경우에는 M이 L보다 먼저 실행돼 L의 락 해제가 늦어진다. 그만큼 H도 기다리는 현상이 **우선순위 역전**(Priority Inversion)이다. 우선순위 상속(Priority Inheritance)을 지원하는 락에서는 L이 H의 우선순위를 받아 M보다 먼저 실행한다. L이 락을 풀면 일시적으로 높아진 우선순위가 해제된다.

## 심화 Q&A

### Q. RR의 할당 시간을 절반으로 줄이면 B도 두 배 빨리 끝날까?
할당 시간을 2ms에서 1ms로 줄이면 B는 1ms에 시작하지만 **완료는 여전히 4ms**다. 필요한 CPU 시간은 A가 8ms, B가 2ms이고 [[#주요 스케줄링 알고리즘|둘 다 시각 0에 도착한다]]. A와 B가 1ms씩 번갈아 실행해 B가 `[1, 2)`와 `[3, 4)` 구간에 CPU를 쓴다.

이 계산은 전환 비용을 뺐다. 할당 시간이 너무 짧으면 전환에 쓰는 시간이 늘고, 할당 시간이 A의 실행량인 8ms 이상이면 앞의 FCFS와 실행 순서가 같다. 첫 응답과 처리량을 함께 재며 할당 시간을 정한다.

### Q. B가 늦게 도착해도 SJF의 평균 대기 시간이 가장 짧을까?
비선점 SJF(Shortest Job First)에서는 A를 실행하다 더 짧은 B가 도착해도 A부터 끝낸다. 이때는 잠시 A를 멈추고 B부터 끝내는 편이 평균 대기 시간을 줄일 수 있다.

첫 예처럼 필요한 CPU 시간은 A가 8ms, B가 2ms다. B의 도착만 3ms로 늦춘다. 선점형 STCF(Shortest Time-to-Completion First)는 남은 실행 시간이 가장 짧은 작업을 고른다.

```text
실행 순서 (ms)
SJF   A [0, 8) → B [8, 10)
STCF  A [0, 3) → B [3, 5)
               → A [5, 10)
```

SJF에서 B만 5ms 기다려 **평균 2.5ms**, STCF에서 A만 2ms 기다려 **평균 1ms**다. 실제 시스템은 다음 CPU 실행 길이를 미리 알기 어렵고 짧은 작업이 계속 도착하면 긴 작업이 밀릴 수 있어 공정성도 고려한다.

### Q. Linux CFS는 "우선순위 스케줄링"과 어떻게 다른가?
CFS에서 같은 그룹의 일반 작업 둘이 CPU 하나를 계속 요구하면 nice 가중치에 비례해 실행 시간을 나눈다. 고정 우선순위 정책에서는 높은 우선순위 작업이 계속 준비돼 있으면 낮은 쪽이 CPU를 얻지 못할 수 있다.

공정한 몫은 해당 그룹에 주어진 시간 안에서 나눈다. 그룹의 CPU 쿼터가 바닥나거나 더 높은 스케줄링 클래스가 CPU를 점유하면 두 작업 모두 기다릴 수 있다.

### Q. CPU마다 실행 큐를 나누면 어떤 이점과 비용이 있을까?
여러 CPU가 한 큐에 접근할 때 생기는 락 경합을 줄이고, 같은 CPU에서 다시 실행하면 캐시에 남은 데이터도 활용할 수 있다. 한 큐에만 일이 남으면 쉬는 CPU로 작업을 옮기는 비용이 든다.

### Q. CPU를 기다린 이유가 쿼터 제한인지 어떻게 확인할까?
지연이 생긴 구간에서 **CPU 제한 횟수와 시간이 얼마나 늘었는지** 확인한다. 호스트에 유휴 CPU가 있어도 cgroup의 쿼터가 먼저 소진될 수 있다.

1. Linux 7.3의 cgroup v2에서 `cpu.stat`의 `nr_throttled`와 `throttled_usec`로 이 그룹의 한도 때문에 실행을 제한한 횟수와 시간을 본다. `throttled_usec`의 단위는 마이크로초다. v1의 `throttled_time`은 나노초 단위다.
2. `cpu.stat.local`의 `throttled_usec`는 이 그룹의 실행 큐가 겪은 제한 시간이다. 상위 한도의 영향도 포함될 수 있으므로 상위 cgroup의 `cpu.stat`도 함께 확인한다.

제한 시간은 **CPU별 실행 큐에서 누적**된다. 두 CPU에서 동시에 50ms씩 제한되면 합계는 100ms다. 이 수치로 요청 한 건이 얼마나 늦어졌는지 알 수는 없다.

Linux 7.3.9의 가상 CPU 두 개에서 `cpu.max = 20000 100000`인 그룹에 계산을 계속하는 작업 두 개를 넣었다. 이 그룹은 100ms마다 CPU 시간 20ms를 쓸 수 있다. 약 0.54초 사이에 `cpu.stat`의 `throttled_usec`는 151,628에서 1,235,370으로 늘었다. 증가량은 1,083,742µs로 약 1.08초다.

`cpu.pressure`의 `some` 행은 한 작업이라도 CPU 실행을 기다린 시간을 집계한다. `avg10` 등은 해당 시간의 비율(%)이고, `total`은 누적 마이크로초다. 이 압력 지표(Pressure Stall Information, PSI)만으로 쿼터 소진과 CPU 경합을 구분하지는 못하므로 대역폭 카운터와 함께 읽는다.

### Q. Java 락에서도 우선순위 상속을 기대할 수 있을까?
Java의 `synchronized`와 `ReentrantLock`의 계약에서 [[#중간 우선순위 작업이 높은 우선순위 작업을 오래 기다리게 할 때|OS 락의 우선순위 상속]]을 전제로 삼을 수 없다. 애플리케이션에서는 스레드 우선순위를 같은 수준으로 두거나 락 안에서 공유 상태를 바꾸는 작업만 수행해 대기 시간을 줄일 수 있다.

### Q. CPU limit가 1이면 항상 코어 하나에서만 실행되는가?
CPU 한 개 분량의 시간을 여러 CPU에서 나눠 쓸 수 있다. cgroup v2의 `cpu.max = 100000 100000`에서 앞 숫자는 허용 시간, 뒤 숫자는 주기다. 단위가 마이크로초이므로 100ms 주기마다 합산 CPU 시간 100ms를 쓸 수 있다.

```text
구간(ms)   [0, 50)  [50, 100)
스레드 A   CPU 1      제한
스레드 B   CPU 2      제한
```

두 스레드가 서로 다른 CPU에서 동시에 계속 실행하면 50ms 만에 `50 + 50 = 100ms`를 쓴다. 표는 추가로 쓸 수 있는 예산이 없다고 가정했다. 나머지 50ms 동안 이 그룹의 두 스레드는 제한되지만 CPU 1과 2는 다른 그룹의 작업을 실행할 수 있다.

Linux 7.3.9의 격리 환경에서 CPU 0·1·2를 쓰는 부모의 자식 cgroup에 위 `cpu.max`를 적용했다. `cpuset.cpus`를 비워 두자 실제 허용 목록인 `cpuset.cpus.effective`에 부모에게서 받은 `0-2`가 보였다.

`cpuset.cpus`에 `1-2`를 지정하니 허용 목록도 `1-2`가 됐다. 실행할 수 있는 CPU는 줄었지만 `cpu.max`는 두 경우 모두 `100000 100000`이었다. 합산 시간에 적용될 제한은 상위 그룹까지 확인한다.

## 관련 개념
- [프로세스와 스레드](프로세스와%20스레드.md)
- [교착상태](교착상태.md) — 락 해제가 늦어지는 우선순위 역전과 서로의 락을 기다리는 교착상태를 구분한다.

## 참고 자료

### 스케줄링 정책과 대기 시간

- [OSTEP CPU Scheduling](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf) — SJF와 STCF, 응답·반환 시간, Round Robin과 다른 작업의 실행에 겹치는 I/O 대기.
- [OSTEP MLFQ §8.3](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf#page=6) — 우선순위 상향을 통한 기아 완화.
- [Linux sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html) — 정책·nice·실시간 스케줄링.
- [Linux CFS](https://docs.kernel.org/scheduler/sched-design-CFS.html) — 이전 vruntime 기반 선택 구조.
- [Linux EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html) — Linux 6.6부터 fair scheduler의 EEVDF 전환.
- [Linux 7.3 fair.c의 가상 시간 계산](https://github.com/torvalds/linux/blob/v7.3/kernel/sched/fair.c#L554-L584) — `vruntime`의 가중 평균과 작업별 `lag`.
- [Linux Scheduler Nice Design](https://docs.kernel.org/scheduler/sched-nice-design.html) — nice 차이 한 단계와 CPU 시간 배분 예시.
- [Linux RT-mutex 문서](https://docs.kernel.org/locking/rt-mutex.html) — 락 소유자의 우선순위 상속과 해제 후 복원.

### JVM에 보이는 CPU와 컨테이너 한도

- [HotSpot JDK 25 java 명령](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html#advanced-runtime-options-for-java) — Linux 컨테이너 지원과 `ActiveProcessorCount`의 VM 내 크기 계산.
- [Java SE 25 Runtime](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Runtime.html#availableProcessors()) · [ForkJoinPool](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.html#getCommonPoolParallelism()) · [VirtualThreadSchedulerMXBean](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.management/jdk/management/VirtualThreadSchedulerMXBean.html) — VM이 보는 CPU 수와 실행기별 목표 병렬성.
- [Kubernetes 컨테이너의 CPU 제한](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#requests-and-limits) — Linux 컨테이너의 CPU 시간 한도와 스로틀링.
- [Linux cgroup v2 CPU](https://docs.kernel.org/admin-guide/cgroup-v2.html#cpu-interface-files) · [cpuset](https://docs.kernel.org/admin-guide/cgroup-v2.html#cpuset-interface-files) — CPU 시간 한도와 `throttled_usec`, `cpuset.cpus`로 요청한 CPU와 실제로 허용된 `cpuset.cpus.effective`의 차이.
- [Linux CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html) — 다중 CPU의 합산 쿼터 소비와 계층별 제한. 문서의 파일명은 v1이며 본문의 `cpu.max`는 v2다.

### CPU 제한 시간과 대기 시간 측정

- [Linux 7.3 cgroup v2 CPU 인터페이스](https://docs.kernel.org/7.3/admin-guide/cgroup-v2.html#cpu-interface-files) — 그룹 자체 한도에 따른 제한 시간(`cpu.stat`)과 실행 큐가 겪은 제한 시간(`cpu.stat.local`), CPU 대기 지표(`cpu.pressure`).
- [Linux 7.3 fair.c](https://github.com/torvalds/linux/blob/v7.3/kernel/sched/fair.c#L7297-L7310) · [core.c](https://github.com/torvalds/linux/blob/v7.3/kernel/sched/core.c#L10409-L10426) — 제한 해제 시 실행 큐별 시간 합산과 마이크로초 변환.
- [Linux 7.3 Pressure Stall Information](https://docs.kernel.org/7.3/accounting/psi.html) — `some`의 비율과 `total`의 마이크로초 단위, cgroup별 CPU 압력.
