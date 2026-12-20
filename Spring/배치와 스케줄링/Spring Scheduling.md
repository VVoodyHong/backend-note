---
category: "Spring/배치와 스케줄링"
tags: ["spring", "spring-scheduling", "taskscheduler", "virtual-thread", "distributed-lock", "batch-processing"]
aliases: ["@Scheduled"]
updated: 2026-12-20
---

# Spring Scheduling

## 핵심 정의
Spring Scheduling은 집계, 만료 데이터 정리, 외부 폴링처럼 시각에 따라 실행할 일을 애플리케이션 내부에 등록하는 기능이다. `@EnableScheduling`으로 활성화하고 `@Scheduled`로 실행 기준을 선언하면 `TaskScheduler`가 일정을 처리한다. 별도 외부 스케줄러 없이 실행할 수 있다.

`fixedRate`는 정해진 주기로 실행을 예약하고, `fixedDelay`는 이전 실행이 끝난 뒤부터 지연을 센다. cron 표현식은 달력상의 시각을 표현한다. 50ms마다 실행할 작업이 250ms를 넘기면 다음 실행은 기다릴까? [[#한 번 등록한 고정 주기 작업이 겹치는 경우|같은 주기를 등록해도 스케줄러에 따라 실행이 겹칠 수 있다]].

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 예약 메서드 탐색과 실제 실행
    accDescr: 작업 빈을 초기화할 때 스프링이 Scheduled 메서드를 찾아 트리거로 등록한다. 예약된 시점에 TaskScheduler가 작업을 실행한다.
    Bean["스케줄 작업 빈 초기화"] --> Scan["@Scheduled 메서드 탐색"]
    Scan --> Trigger["트리거와 작업 등록"]
    Trigger --> Execute["TaskScheduler가 실행"]
```

`ScheduledAnnotationBeanPostProcessor`가 빈 초기화 시점에 `@Scheduled` 메서드를 찾아 등록한다. 같은 동기 작업이 매번 3초 걸리고 첫 실행을 0초에 시작한다고 가정하자. 다른 작업으로 인한 지연이 없다면 **시작 간격**을 10초로 지정할 때와 **종료 뒤 대기 시간**을 10초로 지정할 때 다음 예약이 달라진다.

| 선언 | 첫 실행 | 두 번째 시작 | 세 번째 시작 |
|---|---|---|---|
| `fixedRate = 10_000` | 0~3초 | 10초 | 20초 |
| `fixedDelay = 10_000` | 0~3초 | 13초 | 26초 |

등록한 메서드가 실제 작업을 `@Async`로 넘기면 그 작업이 끝나기 전에 메서드가 반환될 수 있다. 여러 인스턴스에 등록하면 인스턴스마다 독립적으로 실행된다.

### 시각 표현과 스케줄러 선택

- **cron** — Spring의 6필드는 초·분·시·일·월·요일 순이다. 매주 월요일 오전 9시는 `0 0 9 * * MON`이다. 일반 Unix 5필드 식에는 맨 앞의 초가 없다. 일요일은 Spring에서 0·7, Quartz에서 1이므로 `MON-FRI`처럼 이름을 쓰면 혼동을 줄일 수 있다.
- Boot 4.1.1에서 가상 스레드가 비활성화된 자동 구성 `ThreadPoolTaskScheduler`는 기본 풀 크기가 1이다. 여러 동기 작업이 서로 대기할 수 있으므로 실행 시간과 `spring.task.scheduling.pool.size`를 함께 확인한다. 사용자 정의 스케줄러나 가상 스레드 자동 구성을 사용하면 같은 기본값을 전제하지 않는다.
- Framework 6.1의 `SimpleAsyncTaskScheduler`는 Java 21 이상의 가상 스레드(virtual thread)에 맞춰 설계됐다. Boot 4.1.1에서 `spring.threads.virtual.enabled=true`이고 스케줄러 자동 구성이 적용되면 이 구현을 사용한다.
- Framework 7.0.9의 `SimpleAsyncTaskScheduler`는 `fixedDelay` 작업들을 단일 전용 스레드에서 직접 실행한다. `fixedRate`·cron·단발 예약은 별도 트리거 실행기를 쓴다. 따라서 고정 지연 작업이 오래 걸린다고 모든 예약이 멈추는 것은 아니다.
- Framework 6.2부터 스케줄 작업에는 `ThreadPoolTaskScheduler`, 일반 실행 작업에는 `ThreadPoolTaskExecutor`에서 `setVirtualThreads()`를 설정할 수 있다. Boot 자동 구성에서 이 옵션을 노출하지 않는 경우에는 해당 빈을 직접 정의한다.

### 한 번 등록한 고정 주기 작업이 겹치는 경우

Framework 7.1.0과 Java 25에서 같은 동기 `Runnable`을 50ms의 `fixedRate`로 한 번 등록했다. 첫 실행을 250ms 넘게 진행 중인 상태로 유지하고, 같은 예약의 두 번째 실행이 언제 시작하는지 비교했다.

| 스케줄러 | 두 번째 시작 |
|---|---|
| `ThreadPoolTaskScheduler`, 풀 크기 2 | 첫 실행 종료 뒤 |
| `SimpleAsyncTaskScheduler`, 가상 스레드 사용 | 첫 실행 종료 전 |

풀 방식은 스케줄러의 풀 스레드에서 본문을 실행한다. 두 번째 방식은 예약 시각마다 본문을 별도 실행 스레드에 전달하므로, 트리거가 하나여도 첫 본문이 끝나기 전에 다음 실행을 시작할 수 있다.

### 오래 걸린 cron 실행 뒤의 다음 예약

서울 시각 매시 정각에 작업을 실행한다. 작업 빈에 아래 메서드를 넣는다. 두 클래스의 `log`는 각 클래스에 선언한 로거다.

```java
@Scheduled(cron = "0 0 * * * *", zone = "Asia/Seoul")
public void hourlyJob() {
    log.info("hourly job started");
}
```

`@EnableScheduling`을 켠 설정 클래스에는 스케줄러를 등록한다.

```java
@Bean
public TaskScheduler taskScheduler() {
    ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
    scheduler.setPoolSize(5);
    scheduler.setThreadNamePrefix("scheduled-task-");
    scheduler.setErrorHandler(t -> log.error("scheduled task failed", t));
    return scheduler;
}
```

예를 들어 09:40에 애플리케이션을 시작하면 다음 예약은 10:00이며, 실제 시작은 스케줄러에 사용 가능한 스레드가 있을 때다.

이번에는 매 10초(`*/10 * * * * *`)인 동기 작업이 00:00:00에 시작해 00:00:26에 끝났다. 이후에는 1초씩 걸린다. 처음 일을 마친 뒤 **10초, 20초에 놓친 두 회차**는 어떻게 될까?

기본 `@Scheduled(cron = …)`이 쓰는 일반 트리거와 `CronTrigger.forFixedExecution(…)`을 `TaskScheduler.schedule(task, trigger)`로 직접 등록한 경우를 비교한다. Framework 7.1.1에서 다음 세 예약을 계산했다. UTC 00시 00분의 초만 표시했고, 작업을 마치면 바로 다음 일을 시작할 수 있다고 가정했다.

| 트리거 | 예약한 초 | 시작 가능한 초 |
|---|---|---|
| 일반 cron | 30 · 40 · 50 | 30 · 40 · 50 |
| 고정 실행 | 10 · 20 · 30 | 26 · 27 · 30 |

고정 실행은 이전 예약에서 10초씩 더하므로 10초와 20초 회차가 남아 있다. 두 회차를 26초와 27초에 처리하면 28초에 끝나 다음 예약인 30초까지 기다린다.

### 리액티브 작업은 메서드 호출과 구독 시점이 다르다

Framework 6.1부터 리액티브 `@Scheduled`는 예약 선언마다 메서드를 한 번 호출해 Publisher를 얻고, 해당 트리거가 실행될 때 그 Publisher에 다시 구독한다. 같은 메서드에 `@Scheduled`를 여러 번 선언하면 각 예약이 독립적으로 이 과정을 거친다. 실행마다 읽어야 하는 시간·토큰·조회 결과는 구독 시점에 얻는다.

```java
@Scheduled(fixedDelay = 10_000)
public Mono<Void> refresh() {
    return Mono.defer(() -> refreshService.refreshNow());
}
```

`Mono.defer`의 함수는 구독마다 실행된다. 스케줄러가 완료·오류를 관찰할 수 있도록 Publisher를 반환한다. `CompletableFuture`처럼 지연 구독을 지원하지 않는 반환 타입은 리액티브 `@Scheduled`에서 쓸 수 없다.

- `fixedDelay`는 구독이 끝날 때까지 기다린다. 끝나지 않는 Publisher는 다음 실행을 막는다.
- `fixedRate`는 구독을 시작하고 돌아올 수 있다. 스레드가 하나여도 앞선 구독이 진행 중일 때 다시 구독할 수 있다.

Framework 7.1.0과 Reactor 3.9.0에서 `refreshNow()`가 호출 즉시 예외를 던지도록 하고, 위 `refresh()`가 작업을 호출하는 위치만 바꿨다. 두 경우 모두 `refresh()` 자체는 한 번 호출됐다.

- **예약 메서드에서 바로 호출**하면 `Publisher`를 얻기 전에 예외가 발생했다. `BeanCreationException`으로 기동이 중단됐다.
- **`Mono.defer` 안에서 구독할 때 호출**하면 기동은 성공했다. 첫 구독에서 난 오류를 WARN으로 기록하고 다음 회차도 실행했다.

같은 `refresh()`를 `fixedRate = 10_000`으로 등록하고 `refreshNow()`가 끝나지 않는 `Mono<Void>`를 반환하게 했다. 첫 구독이 시작된 뒤 예약을 취소하고, 이어 컨텍스트를 닫았다. 다음 예약 시각과 `doFinally`의 호출 여부를 확인했다. Framework 7.0.9·Reactor 3.8.7과 Framework 7.1.0·Reactor 3.9.0에서 결과가 같았다.

예약 취소에는 `ScheduledTask.cancel(false)`를 사용했다.

| 동작 직후 | 다음 예약 | 첫 구독의 `doFinally` |
|---|---|---|
| 예약 취소 | 없음 | 미호출 · 구독 유지 |
| 이어서 컨텍스트 종료 | 없음 | `CANCEL` 1회 |

예약 취소는 다음 구독을 막는다. 빈이 소멸하거나 컨텍스트가 종료되면 스프링은 추적하던 활성 구독에도 취소를 전달한다.

## 실무 관점

### 단발 예약의 완료와 업무의 완료

Framework 7.1.1에서 `schedule(Runnable, Instant)`로 작업을 한 번 예약했다. 본문이 시작됐다는 신호를 받고, 본문을 끝내지 않은 채 반환된 `ScheduledFuture`를 확인했다.

| 작업을 실행하는 곳 | 본문 대기 중 `get()` | 본문이 끝난 뒤 |
|---|---|---|
| 별도 워커 | 이미 반환 | 완료 상태 |
| 스케줄러 풀 | 대기 | 반환 |

- `SimpleAsyncTaskScheduler`는 별도 워커에 **작업을 전달하면** Future를 완료한다. 이때 `cancel(true)`는 `false`를 반환했고 워커는 계속 실행됐다. 업무 성공·실패는 따로 기록한다.
- `ThreadPoolTaskScheduler`는 스케줄러 스레드가 **본문을 마칠 때까지** 기다린다. 본문이 멈춰 있는 동안 100ms로 제한한 `get()`은 `TimeoutException`을 던졌고 본문을 마치자 정상 반환했다.

### 반복 작업의 첫 실행이 실패하면

같은 `ThreadPoolTaskScheduler`에 고정 주기(`fixedRate`)로 등록한 `Runnable`이 첫 실행에서 예외를 던졌다. Framework 7.1.1에서 오류 처리기(`ErrorHandler`)만 바꿨다.

| 예외 처리 | 두 번째 실행 | 예약 Future |
|---|---|---|
| 기본값으로 기록 | 시작함 | 계속 진행 |
| 예외를 다시 던짐 | 시작하지 않음 | `get()`에서 예외 |

두 번째 행에서 `get()`이 던진 예외는 `ExecutionException`이다. 리액티브 작업은 [[#리액티브 작업은 메서드 호출과 구독 시점이 다르다|기동 중 Publisher 획득과 구독 중 오류]]를 나눠 확인한다.

### 배포와 시간대에 따른 중복·누락

- **여러 인스턴스의 중복 처리** — 세 인스턴스가 각자 매일 9시에 같은 집계 작업을 예약하면 같은 날짜의 집계를 세 번 시도할 수 있다. 실행 주체를 조정하더라도 락 만료나 장애로 중복·누락이 생길 수 있다. 집계 대상과 날짜를 키로 결과 저장을 멱등하게 만든다.
- **배포 설정으로 cron 비활성화** — `@Scheduled(cron = "${jobs.cleanup.cron:-}")`의 기본값은 `-`다. Framework 7.1.1에서 같은 메서드를 두고 `jobs.cleanup.cron`만 바꿔 컨텍스트를 초기화했다.

  | 설정값 | 등록 결과 |
  |---|---|
  | 프로퍼티 생략 또는 `-` | 예약 0개 |
  | 빈 문자열 또는 공백 한 칸 | 기동 실패 |
  | `0 0 9 * * MON` | 예약 1개 |

  이미 빈 문자열이 설정돼 있으면 기본값이 쓰이지 않아 `BeanCreationException`이 발생했다. 비활성화할 때는 Framework 5.1부터 지원하는 `Scheduled.CRON_DISABLED`의 값 `-`를 쓴다. 실행 중 값을 바꿀 때는 작업을 다시 등록해야 한다.
- **cron 시간대** — `zone`을 생략하면 스케줄러의 Clock이 사용하는 시간대를 따른다. 기본 Clock은 시스템 시간대의 영향을 받으므로 업무 시간대를 명시한다.

  Framework 7.1.0의 `CronTrigger`에 `Europe/Berlin`과 매일 02:30(`0 30 2 * * *`)을 지정했다. 2026년 3월 29일 현지 01:00에서 다음 예약을 구하니 존재하지 않는 29일 02:30을 건너뛰어 30일 02:30이었다. 10월 25일에는 첫 작업이 1초 만에 끝난 것으로 두자 같은 날의 현지 02:30이 한 번 더 예약됐다.

  ```text
  02:30 +02:00 → 00:30 UTC
  02:30 +01:00 → 01:30 UTC
  ```

  업무 날짜별 완료 기록으로 누락을 확인하고 멱등 키로 중복 처리를 막는다.

### 매월 1일과 월요일을 함께 넣으면 언제 실행할까?

2026년 5월 1일 00:00 UTC부터 6월 2일 전까지, 오전 9시의 후보를 계산했다. 두 식에 각각 매월 1일과 월요일을 지정했다. Spring Framework 7.1.0의 `CronExpression`과 Kubernetes v1.37.2 CronJob의 일정 파서를 사용했다.

| 일정 표현식 | 5월의 예정일 | 6월 1일 |
|---|---|---|
| Spring `0 0 9 1 * MON` | 없음 | 09:00 |
| CronJob `0 9 1 * MON` | 1·4·11·18·25일 | 09:00 |

5월 1일은 금요일이다. Spring은 이 식에서 날짜와 요일을 모두 만족하는 날을 골라 6월 1일이 첫 후보다. CronJob은 둘 중 하나를 만족하면 선택해 5월 1일과 나머지 월요일들도 후보에 넣었다. 6월 1일은 두 조건을 모두 만족하지만 각 파서는 예정 시각을 한 번 반환했다. 스케줄러를 바꿀 때는 같은 시작 시각에서 나오는 날짜 후보를 먼저 대조한다.

### 예약 메서드가 반환할 때 배치 상태

Batch 5.2.6에서 영수증 ID 1~5를 두 건씩 적재했다. Writer가 두 번째 청크의 3과 4를 INSERT한 뒤, 예외를 던지기 직전에 잠시 기다리게 했다. 호출자가 `JobLauncher.run()`에서 돌아오는 시점은 런처의 실행기에 따라 달랐다.

| 런처의 실행기 | Writer가 기다리는 동안 호출자에게 보인 상태 |
|---|---|
| 동기 | `run()`이 아직 반환하지 않았다. |
| 비동기 | `run()`이 반환했고, 실행 ID로 조회한 상태는 `STARTED`였다. |

그 시점에 Writer의 트랜잭션은 1~4를 읽었고, H2의 다른 연결에서는 첫 청크의 1과 2만 보였다. Writer를 재개해 두 번째 청크가 실패하자 두 구성 모두 잡은 `FAILED`였고 DB에는 1과 2가 남았다.

스케줄 메서드가 `run()`을 호출한 뒤 바로 반환하는 구성에서 `fixedDelay`는 그 메서드가 반환한 시점부터 센다. 비동기 런처를 사용하면 다음 예약까지의 지연을 세기 시작할 때도 배치가 실행 중일 수 있다. 잡의 종료는 `JobExplorer`에서 실행 ID로 확인한다. 영수증 잡을 [[Spring Batch 아키텍처#Q. 청크 도중 정지를 요청하면?|실행 중 정지시킨 경우]]에도 정지 요청이 반환된 시점과 잡이 끝난 시점은 달랐다.

다음 실행의 입력 위치는 [[Spring Batch 아키텍처#Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?|파일 리더의 체크포인트]]로 확인한다. Kubernetes CronJob이나 Airflow로 기동 시각을 옮겨도 업무 실행을 완료한 날짜와 재시작 위치를 관리한다. [[Kubernetes 핵심 오브젝트#CronJob의 일정은 업무 실행을 한 번으로 확정하지 않는다|CronJob이 복구 뒤 최근 일정 하나를 고르는 경우]]처럼, 놓친 회차를 보충해야 할 수도 있다.

## 심화 Q&A

### Q. 밀린 `fixedRate` 작업은 앞선 실행과 겹칠까?
동기 작업을 한 번 등록한 `ThreadPoolTaskScheduler`에서는 앞선 실행이 끝난 뒤 밀린 회차를 시작한다. [[#한 번 등록한 고정 주기 작업이 겹치는 경우|같은 작업을 실행마다 별도 스레드에 넘긴 경우]]에는 앞선 실행이 끝나기 전에 다음 작업이 시작됐다. 리액티브 반환, 비동기 실행기로 위임, 별도 등록에서는 업무 완료가 언제인지 따로 확인한다.

### Q. 락을 사용해도 같은 날짜의 집계가 두 번 실행될까?
ShedLock의 `lockAtMostFor`보다 작업이 오래 걸리면 같은 이름의 락이 만료돼 다른 인스턴스가 다시 시작할 수 있다. Quartz의 JDBC JobStore 클러스터에서는 트리거를 획득한 노드가 실행한다. Kubernetes CronJob으로 분리할 때도 집계 날짜와 대상을 기준으로 결과 저장을 멱등하게 만든다.

### Q. 가상 스레드를 켰는데 다른 `fixedDelay` 작업까지 늦어진다면?
집계와 정리를 같은 `SimpleAsyncTaskScheduler`에 `fixedDelay`로 등록했다면 집계가 끝나야 정리가 시작될 수 있다. 두 작업이 [[#시각 표현과 스케줄러 선택|고정 지연 전용 스레드]]를 공유하기 때문이다.

작업 종료 뒤부터 쉬어야 한다면 `fixedDelay`를 유지하고, 서로 독립적인 작업이 사용할 수 있도록 `ThreadPoolTaskScheduler`의 풀 크기를 조정하거나 스케줄러를 분리한다.

### Q. `@Async`에 맡긴 세 번째 작업이 두 번째보다 먼저 시작될까?
워커와 대기열이 모두 찼을 때 제출자가 직접 실행하면 가능하다. Framework 7.1.1에서 스케줄러 한 스레드가 `@Scheduled(fixedDelay = 30)`으로 다른 빈의 `@Async("worker")` 메서드를 호출했다. 실행기에는 워커 하나, 대기열 한 칸, 거부 정책 `CallerRunsPolicy`를 설정했다.

| 회차 | 본문 실행 위치 | 예약 메서드 반환 |
|---|---|---|
| 1 | 워커에서 실행 중 | 제출 직후 |
| 2 | 대기열에서 대기 | 제출 직후 |
| 3 | 스케줄러가 직접 실행 | 3번 종료 뒤 |

1번을 끝내지 않은 채로 3번까지 제출했다. 3번이 실행 중일 때 1번을 끝내자 그제야 워커가 2번을 꺼냈다. **제출 순서는 1 → 2 → 3, 본문 시작 순서는 1 → 3 → 2**였다.

다음 30ms는 예약 메서드가 반환할 때부터 센다. 3번을 실행하는 동안에는 다음 지연을 세기 시작하지도 않았다. 제출자가 바뀌면 [[Spring Event와 비동기 처리#제출이 거부된 주문은 DB에 남을까?|실행 스레드의 트랜잭션]]도 확인한다.

### Q. 매일 9시 정산과 종료 10초 뒤 폴링에는 무엇을 쓸까?
매일 오전 9시 정산에는 업무 시간대와 cron 식 `0 0 9 * * *`를 쓴다. 응답 처리까지 마친 뒤 10초를 쉬고 다시 조회하려면 동기 폴링에 `fixedDelay = 10_000`을 쓴다. 매 10초마다 시작하는 일정이 목적이면 `fixedRate = 10_000`을 쓴다.

### Q. 예약 작업이 시작되자 API가 DB 연결을 기다리는 이유는?
예약 작업과 API가 같은 풀을 쓰면 남은 연결이 없을 때 API도 기다린다. 풀 크기가 10이고 예약 작업이 8개를 빌렸다면 나머지 요청이 쓸 수 있는 연결은 2개다.

[[커넥션 풀과 HikariCP#Q. 풀이 모두 active인데 DB에서는 실행 중인 SQL이 0개일 수 있는가?|SQL 실행이 끝난 뒤에도 연결을 보유하는 구간]]을 찾는다. 청크를 줄여 반환 시점을 앞당기거나 동시 작업 수를 제한한다. 풀을 따로 두면 각 풀의 최대 연결 수를 더해 DB 한도와 비교한다.

## 관련 개념
- [Spring Event와 비동기 처리](../인프라%20연동/Spring%20Event와%20비동기%20처리.md)
- [Spring Batch 아키텍처](Spring%20Batch%20아키텍처.md) — 예약 메서드가 반환된 뒤에도 배치가 실행 중이라면 잡의 실행 기록에서 종료와 재시작 조건을 확인한다.
- [Actuator와 헬스체크](../Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)
- [오토스케일링](../../인프라와%20운영/오케스트레이션/오토스케일링.md) — 시각마다 실행되는 잡이 파드 수 변화 뒤 몇 번 기동할지 판단할 때 읽는다.

## 참고 자료

스케줄러 설정은 Spring Framework 6.1–7.1과 Boot 4.1.1, `ScheduledThreadPoolExecutor`는 JDK 25 기준이다. 리액티브 구독과 취소는 Framework 7.0.9·7.1.0, 트리거 계산과 반복 작업의 예외 처리는 7.1.1을 다룬다.

### 실행기 선택과 반복 주기

- [Spring Scheduling — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/integration/scheduling.adoc) — 스케줄러·비동기·리액티브·가상 스레드와 실행기 정책.
- [Scheduled 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/annotation/Scheduled.html) — 반복 선언, `CRON_DISABLED` 도입, 리액티브 재구독·fixedDelay 완료 대기·zone 기본값.
- [Task Execution and Scheduling — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/task-execution-and-scheduling.adoc) — 스케줄러 자동 구성과 가상 스레드.
- [ThreadPoolTaskExecutor 7.1.1](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java) · [JDK 25 CallerRunsPolicy](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.CallerRunsPolicy.html) — 워커·대기열 용량과 포화 시 호출자 스레드의 실행.
- [ScheduledThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ScheduledThreadPoolExecutor.html) — 동일 주기 작업의 중첩 금지.
- [SimpleAsyncTaskScheduler 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-context/src/main/java/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.java) — triggerExecutor/fixedDelayExecutor 분리와 작업 전달 경계.
- [고정 주기 실행기 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.java) · [가상 스레드 스케줄러 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.java) — 고정 주기 트리거에서 본문을 직접 실행하거나 별도 실행기로 위임하는 차이.
- [SimpleAsyncTaskScheduler 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.html) · [7.1.1 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.java#L67-L73) — fixed-delay 실행 방식과 단발 예약 Future의 작업 전달 완료 의미.
- [ThreadPoolTaskScheduler 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.html) · [7.1.1 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.java) — 단발 예약 Future의 본문 완료 의미와 고정 주기 작업의 오류 처리.

### cron 계산과 다중 인스턴스

- [CronTrigger 7.1.0 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/scheduling/support/CronTrigger.html) · [7.1.1 계산 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/scheduling/support/CronTrigger.java) — 일반 생성자의 완료 기준과 고정 실행의 이전 예약 기준.
- [CronExpression 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/support/CronExpression.html) · [7.1.0 일정 계산 소스](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/support/CronExpression.java#L240-L264) — 6필드 형식, 요일 번호, 각 필드 조건을 적용한 다음 시각.
- [Kubernetes v1.37.2 일정 파서](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/util/parsers/parsers.go#L57-L68) · [robfig/cron v3.0.1 날짜 비교](https://github.com/robfig/cron/blob/v3.0.1/spec.go#L177-L188) — 두 날짜 필드를 제한한 식에서 일 또는 요일 매칭.
- [ShedLock의 만료 조건](https://github.com/lukas-krecan/ShedLock#caveats) · [Quartz의 JDBC JobStore 클러스터링](https://www.quartz-scheduler.org/documentation/quartz-2.3.0/configuration/ConfigJDBCJobStoreClustering.html) — 스케줄 실행 주체를 정하는 방법과 중복 가능성.

### 구독·취소와 종료 처리

- [ScheduledAnnotationBeanPostProcessor 7.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-context/src/main/java/org/springframework/scheduling/annotation/ScheduledAnnotationBeanPostProcessor.java) — cron 비활성화 값과 빈 문자열의 처리 분기, 선언별 등록과 빈 소멸 시 구독 취소.
- [ScheduledAnnotationReactiveSupport 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/annotation/ScheduledAnnotationReactiveSupport.java) — Publisher 획득과 구독 오류 처리, 재구독 실행과 fixedDelay의 완료 대기.
- [ScheduledTask 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/spring-context/src/main/java/org/springframework/scheduling/config/ScheduledTask.java) · [7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/config/ScheduledTask.java) — 예약 Future의 취소와 다음 실행 조회.
- [ExecutorConfigurationSupport 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/concurrent/ExecutorConfigurationSupport.html) — 6.2에 추가된 `setVirtualThreads`.
