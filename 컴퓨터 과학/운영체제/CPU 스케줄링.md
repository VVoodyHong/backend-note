---
category: "컴퓨터 과학/운영체제"
tags: ["computer-science", "운영체제", "cpu스케줄링", "프로세스", "성능"]
aliases: ["CPU Scheduling"]
updated: 2026-12-01
---

# CPU 스케줄링

## 핵심 정의
CPU 스케줄링(CPU scheduling)은 실행 준비가 된 여러 프로세스/스레드 중 어떤 것에게 CPU를 할당할지 결정하는 운영체제의 정책과 메커니즘이다. 목표는 CPU 활용률, 처리량(throughput), 응답 시간(response time), 대기 시간(waiting time), 공정성(fairness) 등 서로 상충하는 지표를 상황에 맞게 균형 있게 최적화하는 것이다.

스케줄링은 크게 선점형(preemptive, 실행 중인 프로세스를 강제로 중단시킬 수 있음)과 비선점형(non-preemptive, 스스로 CPU를 반납할 때까지 기다림)으로 나뉘며, 현대 범용 OS(Linux, Windows)는 대부분 선점형 스케줄링을 사용한다.

## 동작 원리 / 구조

### 주요 스케줄링 알고리즘

A와 B가 시각 0에 같은 준비 큐에 A, B 순서로 들어간다고 하자. 단일 CPU에서 A의 실행량은 8ms, B는 2ms다. I/O 대기와 전환 비용은 계산에서 뺀 예다.

- **FCFS** — B는 8ms에 처음 실행된다. 순서는 `A [0, 8) → B [8, 10)`이다.
- **Round Robin(2ms)** — B는 2ms에 처음 실행된다. 순서는 `A [0, 2) → B [2, 4) → A [4, 10)`이다.

Round Robin에서 B는 더 빨리 시작하지만 A는 2ms 늦게 끝난다. 실제 시스템에서는 전환 비용도 든다. 이 계산의 B는 이미 **OS가 CPU에 배치할 수 있는 실행 흐름**이다. Java 실행기의 작업 큐에만 있는 B는 아직 워커가 가져가지 않았으므로 OS 준비 큐에서 CPU를 기다리는 스레드로 셀 수 없다. [[ExecutorService와 스레드 풀]]

| 알고리즘 | 다음 작업을 고르는 기준 |
|---|---|
| FCFS | 준비 큐에 먼저 도착한 작업 |
| SJF | 다음 CPU 실행 구간이 가장 짧은 작업 |
| 라운드 로빈(RR) | 할당 시간을 다 쓴 작업은 뒤로 보내고 큐 맨 앞 작업 선택 |
| 우선순위 | 실행 가능한 작업 중 우선순위가 가장 높은 작업 |
| 다단계 피드백 큐(MLFQ) | CPU 사용 이력에 따라 큐를 옮기며 상위 큐부터 선택 |
| 기존 Linux CFS | 가상 실행 시간이 가장 작은 작업 |

도착 순서대로 처리하는 FCFS(First-Come, First-Served)에서 긴 작업 뒤에 짧은 작업이 줄 서는 현상을 호위 효과(convoy effect)라 한다. SJF(Shortest Job First)는 동시에 도착한 작업의 실행 길이를 이미 안다면 평균 대기 시간을 최소화한다. 실제로는 길이를 예측해야 하고 짧은 작업이 계속 도착하면 긴 작업은 밀릴 수 있다. RR의 할당 시간이 매우 길면 FCFS에 가까워지고, 너무 짧으면 전환 비용이 커진다.

우선순위가 낮아 계속 밀릴 때는 대기할수록 우선순위를 높이는 에이징(aging)이 도움이 된다. 높은 우선순위 작업이 낮은 우선순위의 락 소유자를 기다리는 **우선순위 역전**에는 소유자의 우선순위를 잠시 올리는 우선순위 상속이 쓰인다. MLFQ에서 작업을 어느 큐로 올리고 내릴지는 구현 정책에 따라 달라진다.

### Linux CFS와 EEVDF

기존 CFS(Completely Fair Scheduler)는 실행 가능한 작업을 가상 실행 시간 순서의 레드-블랙 트리로 관리해 가장 왼쪽의 작업을 골랐다. Linux 6.6부터 fair class에 EEVDF(Earliest Eligible Virtual Deadline First) 기반 선택이 도입되었고 이후 세부 정책이 발전하고 있다. EEVDF는 CPU 몫을 덜 받은 eligible task 중 virtual deadline이 빠른 task를 선택해 공정성과 지연을 함께 다룬다. nice 가중치·per-CPU runqueue·bandwidth 제어 개념은 계속 쓰이며 CFS 설명을 최신 task 선택 규칙과 혼동하지 않는다. Linux에는 fair 외에도 FIFO/RR/DEADLINE 등 정책이 있어 nice만으로 모든 task의 실행 순서를 설명할 수 없다.

아래는 같은 CPU의 fair 실행 큐에 작업 A·B·C가 있다고 놓고 두 선택 규칙을 비교하는 예시다. 수치는 규칙을 설명하기 위한 가상 시간 단위다.

| 실행 가능 작업 | 가상 실행 시간 `vruntime` | 공정한 CPU 몫과의 차이 `lag` | 가상 마감 `virtual deadline` |
|---|---:|---:|---:|
| A | 7 | +1 | 15 |
| B | 8 | 0 | 12 |
| C | 9 | -1 | 11 |

- 이전 CFS는 `vruntime`이 가장 작은 **A**를 먼저 고른다.
- EEVDF는 `lag`가 0 이상인 **A와 B**만 후보로 삼는다. 이 중 가상 마감이 빠른 **B**를 고른다. C의 가상 마감 11은 전체에서 가장 빠르지만 C는 이미 자기 몫보다 더 실행됐다.

nice 값(−20~19)이 낮을수록 가중치가 커져 같은 실행 시간 동안 `vruntime`이 천천히 증가한다. 같은 스케줄링 그룹에서 한 CPU를 계속 놓고 경쟁하는 작업 둘을 생각해 보자. nice가 10인 작업과 11인 작업의 장기 CPU 몫은 대략 55%와 45%다. 이 비율은 두 작업이 실제로 실행된 시간을 합산해 비교한다.

### 스케줄링 지표
위의 A·B는 모두 0ms에 도착하고 I/O가 없다. **응답 시간**은 처음 실행되기까지, **반환 시간**(turnaround)은 완료될 때까지다. **대기 시간**은 준비 큐에서 보낸 시간을 모두 합한다.

| 정책·작업 | 응답 | 대기 | 반환 |
|---|---:|---:|---:|
| FCFS · A | 0ms | 0ms | 8ms |
| FCFS · B | 8ms | 8ms | 10ms |
| Round Robin · A | 0ms | 2ms | 10ms |
| Round Robin · B | 2ms | 2ms | 4ms |

Round Robin의 A는 곧바로 시작했지만 B가 실행된 2~4ms에는 큐에서 기다렸다. 그래서 응답 시간과 대기 시간이 다르다. I/O가 있는 모델에서는 반환 시간에서 CPU 실행 시간과 I/O 등으로 막혀 있던 시간을 빼야 준비 큐 대기 시간이 나온다.

## 실무 관점
- 애플리케이션 개발자가 OS 스케줄러 알고리즘을 직접 바꿀 일은 거의 없지만, **스레드 우선순위 설정, 컨테이너 CPU 쿼터(cgroup) 설정, 스레드 풀 크기**를 통해 사실상 스케줄링에 영향을 준다.
- 컨테이너 환경(쿠버네티스)에서 resources.limits.cpu을 너무 낮게 잡으면 CFS bandwidth controller에 의해 스로틀링(throttling)되어, CPU 사용률 그래프상으로는 여유가 있어 보여도 애플리케이션 레이턴시가 튀는 현상이 발생한다. 이는 실무에서 흔히 겪는 "CPU는 안 바쁜데 응답이 느린" 장애의 대표 원인 중 하나다.
- HotSpot JDK 25는 지원되는 Linux 컨테이너에서 기본적으로 컨테이너 자원 정보를 읽는다. `-XX:ActiveProcessorCount`를 설정하면 `Runtime`이 보고하는 프로세서 수와 GC·공통 풀·가상 스레드 스케줄러가 기본 크기를 정할 때 사용하는 CPU 수가 바뀐다. 실행기에 명시한 병렬성은 그 설정을 따른다. 실제로 어느 CPU에서 얼마 동안 실행 가능한지는 cgroup의 `cpuset`과 `cpu.max`를 확인한다. [[가상 스레드]]
- 우선순위 역전(priority inversion) 사례: 낮은 우선순위 스레드가 락을 잡고 있는데 높은 우선순위 스레드가 그 락을 기다리는 동안 중간 우선순위 스레드가 락 소유자의 실행을 지연시키는 상황. 우선순위 상속(priority inheritance)은 락 소유자에게 대기자의 높은 우선순위를 일시적으로 전달해 이 지연을 줄인다. 대기 시간에 따라 실행 우선순위를 올려 기아를 완화하는 에이징과 목적·적용 대상이 다르며, 상속을 지원하는 락과 스케줄링 구성이 필요하다.

## 심화 Q&A

### Q. Round Robin에서 타임 슬라이스(time quantum)를 어떻게 정해야 하는가?
너무 작으면 컨텍스트 스위칭 오버헤드가 지배적이 되어 처리량이 떨어지고, 너무 크면 응답 시간이 나빠져 사실상 FCFS와 비슷해진다. 작업 길이 분포·응답 목표·전환 비용을 함께 측정해 결정한다. 모든 OS에 공통인 고정 비율 가이드는 없다.

### Q. SJF가 이론적으로 평균 대기 시간이 최적인데 왜 범용 OS는 그대로 쓰지 않는가?
SJF는 각 프로세스의 향후 실행 시간(burst time)을 미리 알아야 하는데 이는 일반적으로 예측 불가능하다(과거 실행 패턴으로 추정하는 근사 방식은 있지만 정확도가 낮다). 또한 짧은 작업이 계속 들어오면 긴 작업이 무한정 밀리는 기아 문제가 발생해 공정성이 깨진다.

### Q. Linux CFS는 "우선순위 스케줄링"과 어떻게 다른가?
고정 우선순위 정책에서는 더 높은 우선순위 작업이 계속 준비돼 있으면 낮은 우선순위 작업이 CPU를 얻지 못할 수 있다. CFS에서 같은 그룹에 속한 두 일반 작업이 계속 CPU를 요구하면 nice 가중치에 비례해 실행 시간을 나눈다. 그룹의 CPU 쿼터가 바닥났거나 더 높은 스케줄링 클래스가 CPU를 점유한 동안에는 두 작업 모두 기다릴 수 있다.

### Q. 멀티코어 환경에서 스케줄링은 단일 큐 방식보다 왜 코어별 큐(per-CPU run queue)를 선호하는가?
단일 큐를 모든 코어가 공유하면 큐 접근 시 락 경합(lock contention)이 심해지고, 프로세스가 매번 다른 코어로 옮겨 다니며 CPU 캐시 지역성이 깨진다. 코어별 큐를 두고 필요할 때만 로드 밸런싱(work stealing 등)으로 작업을 옮기면 캐시 친화성과 확장성을 동시에 얻을 수 있다. Linux CFS도 코어별 red-black tree를 두는 구조다.

### Q. 컨테이너의 CPU 쿼터 스로틀링과 OS 레벨 스케줄링 지연은 어떻게 구분해서 진단하는가?
A. 지연 구간에서 cgroup v2 `cpu.stat`의 `nr_throttled`·`throttled_usec` 증가량을 확인한다. 실제 코어가 남아 있어도 CPU 쿼터가 바닥나면 스로틀링될 수 있다. Linux 7.3의 cgroup v2 문서에서 `cpu.stat`의 대역폭 통계는 그 cgroup 자체의 한도에 해당하고, `cpu.stat.local`의 `throttled_usec`는 그 cgroup의 실행 큐가 겪은 제한 시간에 상위 한도의 영향도 포함할 수 있다. 상위 cgroup의 `cpu.stat`도 함께 확인한다. cgroup v1은 시간 카운터가 `throttled_time`이다.

`cpu.pressure`의 `some`은 적어도 일부 작업이 CPU 실행을 기다린 시간의 비율을 보여주는 압력 지표(Pressure Stall Information, PSI)다. `total`의 차분은 짧은 급증을 찾는 데도 쓸 수 있다. 이 값만으로 쿼터 소진과 CPU 경합을 구분하지는 못하므로 대역폭 카운터와 함께 읽는다.

### Q. 우선순위 역전을 애플리케이션 레벨(예: Java 락)에서는 어떻게 완화하는가?
OS 레벨의 우선순위 상속과 달리 JVM 레벨 락(`synchronized`, `ReentrantLock`)은 기본적으로 우선순위 상속을 지원하지 않는다. 실무에서는 스레드 우선순위 자체를 세밀하게 나누지 않고 동일하게 두거나, 락을 잡는 임계 구역을 최소화해 역전이 발생할 여지 자체를 줄이는 방식으로 대응한다.

### Q. CPU limit가 1이면 항상 코어 하나에서만 실행되는가?
A. CPU 대역폭 한도와 CPU 배치 제한은 다르다. 예를 들어 `cpu.max = 100000 100000`은 주기당 합산 CPU 시간 예산을 뜻한다. cpuset이 여러 CPU를 허용하면 여러 스레드가 병렬로 예산을 빠르게 소비하고, 남은 주기에는 스로틀링될 수 있다. 순간 병렬도와 평균 CPU 한도를 혼동하지 않는다. 상위 cgroup의 예산 소진도 하위 작업을 멈출 수 있다.

EEVDF의 가상 마감 시각(virtual deadline)은 실시간 완료 보장이나 `SCHED_DEADLINE` 정책과 다르다. fair class 안에서 실행 대상을 고르는 기준이며, 자격(lag ≥ 0)이 있는 작업 중 마감 시각이 빠른 작업을 고른다.

## 관련 개념
- [프로세스와 스레드](프로세스와%20스레드.md)
- [교착상태](교착상태.md)

## 참고 자료

- [Linux 7.3 cgroup v2 CPU 인터페이스](https://docs.kernel.org/7.3/admin-guide/cgroup-v2.html#cpu-interface-files) — cpu.stat의 자체 한도·cpu.stat.local의 실행 큐 시간·cpu.pressure.
- [Linux 7.3 Pressure Stall Information](https://docs.kernel.org/7.3/accounting/psi.html) — some과 total·cgroup별 CPU 압력.

- [HotSpot JDK 25 java 명령](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html) — Linux 컨테이너 지원과 `ActiveProcessorCount`의 VM 내 크기 계산.
- [Linux EEVDF](https://docs.kernel.org/scheduler/sched-eevdf.html) — Linux 6.6부터 fair scheduler의 EEVDF 전환.
- [Linux CFS](https://docs.kernel.org/scheduler/sched-design-CFS.html) — 이전 vruntime 기반 선택 구조.
- [Linux Scheduler Nice Design](https://docs.kernel.org/scheduler/sched-nice-design.html) — nice 차이 한 단계와 CPU 시간 배분 예시.
- [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html) — cpu.max·cpu.stat·throttled_usec.
- [Linux sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html) — 정책·nice·실시간 스케줄링.
- [OSTEP CPU Scheduling](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf) — SJF 전제·response/turnaround·RR.
- [Linux CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html) — 다중 CPU에서 합산 쿼터 소비·계층적 throttle; 파일명 예시는 v1이고 본문의 cpu.max는 v2.
- [Linux RT-mutex 문서](https://docs.kernel.org/locking/rt-mutex.html) — 락 소유자의 우선순위 상속과 해제 후 복원.
- [OSTEP MLFQ §8.3](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf) — 우선순위 상향을 통한 기아 완화.
