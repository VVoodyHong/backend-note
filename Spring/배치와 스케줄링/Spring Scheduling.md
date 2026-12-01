---
category: "Spring/배치와 스케줄링"
tags: ["spring", "spring-scheduling", "taskscheduler", "virtual-thread", "distributed-lock", "배치"]
updated: 2026-12-01
---

# Spring Scheduling

## 핵심 정의
Spring Scheduling은 집계, 만료 데이터 정리, 외부 폴링처럼 시각에 따라 실행할 일을 애플리케이션 내부에 등록하는 기능이다. `@EnableScheduling`으로 활성화하고 `@Scheduled`로 실행 기준을 선언하면 `TaskScheduler`가 일정을 처리한다. 별도 외부 스케줄러 없이 실행할 수 있다.

`fixedRate`는 정해진 주기로 실행을 예약하고, `fixedDelay`는 이전 실행이 끝난 뒤부터 지연을 센다. cron 표현식은 달력상의 시각을 표현한다. 작업이 예상보다 오래 걸릴 때 다음 시점이 어떻게 밀리는지 알려면 어떤 기준으로 등록했는지부터 확인한다.

## 동작 원리 / 구조

```mermaid
flowchart TD
    accTitle: 예약 메서드 탐색과 실제 실행
    accDescr: 작업 빈을 초기화할 때 스프링이 Scheduled 메서드를 찾아 트리거로 등록한다. 예약된 시점에 TaskScheduler가 작업을 실행한다.
    Bean["스케줄 작업 빈 초기화"] --> Scan["@Scheduled 메서드 탐색"]
    Scan --> Trigger["트리거와 작업 등록"]
    Trigger --> Execute["TaskScheduler가 실행"]
```

- `ScheduledAnnotationBeanPostProcessor`가 빈 초기화 시점에 `@Scheduled` 메서드를 스캔해 `TaskScheduler`에 등록한다.
- **fixedRate**: 초기 기준 시각과 주기의 배수에 맞춰 실행을 예약한다. ThreadPoolTaskScheduler의 동일 주기 작업은 풀 크기가 여러 개여도 자체 실행이 겹치지 않는다. 늦어진 실행은 종료 후 따라잡으려 할 수 있다. SimpleAsyncTaskScheduler·Async 위임·별도 중복 등록은 중첩 조건이 다르다.
- **fixedDelay**: 이전 작업 완료 뒤 설정한 지연을 둔다. 단일 등록의 직접 실행을 순차화하지만 Async로 실제 작업을 분리하거나 여러 인스턴스에 등록한 경우의 중첩까지 막지는 않는다.
- **cron**: Spring은 초 필드를 포함한 6필드 표현식을 사용하므로 일반 Unix의 5필드 표현식을 그대로 복사하지 않는다. 요일은 0·7=일요일이며 Quartz의 1=일요일과도 다르다. `MON-FRI`처럼 이름을 쓰면 혼동을 줄일 수 있다.
- Boot 4.1.1에서 가상 스레드가 비활성화된 자동 구성 `ThreadPoolTaskScheduler`는 기본 풀 크기가 1이다. 여러 동기 작업이 서로 대기할 수 있으므로 실행 시간과 `spring.task.scheduling.pool.size`를 함께 확인한다. 사용자 정의 스케줄러나 가상 스레드 자동 구성을 사용하면 같은 기본값을 전제하지 않는다.
- Framework 6.1의 `SimpleAsyncTaskScheduler`는 Java 21 이상의 가상 스레드(virtual thread)에 맞춰 설계됐다. Spring Boot에서 `spring.threads.virtual.enabled=true`로 켜면 자동 구성된 스케줄러가 실행마다 새 가상 스레드를 띄운다.
- `fixedDelay`는 단일 스케줄러 스레드가 작업을 직접 실행한다. Framework 7.0.9는 이 실행 경로와 `fixedRate`·cron·단발 예약의 트리거 실행기를 분리한다. 따라서 고정 지연 작업이 오래 걸린다고 모든 예약이 멈추는 것은 아니다.
- Framework 6.2부터 스케줄 작업에는 `ThreadPoolTaskScheduler`, 일반 실행 작업에는 `ThreadPoolTaskExecutor`에서 `setVirtualThreads()`를 설정할 수 있다. Boot 자동 구성에서 이 옵션을 노출하지 않는 경우에는 해당 빈을 직접 정의한다.

같은 동기 작업이 매번 3초 걸리고 첫 실행을 0초에 시작한다고 가정한다. 다른 작업으로 인한 지연이 없을 때 간격 10초는 다음처럼 적용된다.

| 선언 | 첫 실행 | 두 번째 시작 | 세 번째 시작 |
|---|---|---|---|
| `fixedRate = 10_000` | 0~3초 | 10초 | 20초 |
| `fixedDelay = 10_000` | 0~3초 | 13초 | 26초 |

```java
@Scheduled(cron = "0 0 * * * *", zone = "Asia/Seoul")
public void hourlyJob() {
    log.info("hourly job started");
}

@Bean
public TaskScheduler taskScheduler() {
    ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
    scheduler.setPoolSize(5);
    scheduler.setThreadNamePrefix("scheduled-task-");
    scheduler.setErrorHandler(t -> log.error("scheduled task failed", t));
    return scheduler;
}
```

위 cron은 서울 시각 매시 0분 0초에 해당한다. 예를 들어 09:40에 애플리케이션을 시작하면 다음 예약은 10:00이며, 실제 시작은 스케줄러에 사용 가능한 스레드가 있을 때다.

### 오래 걸린 cron 실행 뒤의 다음 예약

서버 시간대로 매 10초(`*/10 * * * * *`) 실행하는 작업이 00:00:00에 시작해 00:00:26에 끝났다. 동기 작업을 `ThreadPoolTaskScheduler`로 실행한 예다.

| 트리거 | 다음 예약 | 실제 시작 가능 시각 |
|---|---|---|
| 일반 cron | 00:00:30 | 00:00:30부터 |
| 고정 실행 cron | 00:00:10 | 00:00:26부터 |

첫 행은 `@Scheduled(cron = …)`의 일반 트리거다. 둘째 행은 `CronTrigger.forFixedExecution(…)`을 `TaskScheduler.schedule(task, trigger)`로 직접 등록했다. Framework 7.0.9·7.1.0에서 확인한 결과다.

### 리액티브 작업은 메서드 호출과 구독 시점이 다르다

Framework 6.1부터 리액티브 `@Scheduled`는 예약 선언마다 메서드를 한 번 호출해 Publisher를 얻고, 해당 트리거가 실행될 때 그 Publisher에 다시 구독한다. 같은 메서드에 `@Scheduled`를 여러 번 선언하면 각 예약이 독립적으로 이 과정을 거친다. 실행마다 읽어야 하는 시간·토큰·조회 결과는 구독 시점에 얻는다.

```java
@Scheduled(fixedDelay = 10_000)
public Mono<Void> refresh() {
    return Mono.defer(() -> refreshService.refreshNow());
}
```

`Mono.defer`의 함수는 구독마다 실행된다. 작업의 완료·오류를 스케줄러가 관찰할 수 있도록 Publisher를 반환한다. 리액티브 `fixedDelay`는 완료 후 지연을 지키기 위해 구독이 끝날 때까지 기다린다. 끝나지 않는 Publisher는 다음 실행도 막는다. `fixedRate`의 예약 실행은 구독을 시작하고 돌아올 수 있어, 단일 스레드 스케줄러에 한 번 등록한 작업도 앞선 구독이 진행 중일 때 다시 구독할 수 있다. `CompletableFuture`처럼 지연 구독을 지원하지 않는 반환 타입은 리액티브 Scheduled 대상으로 지원되지 않는다.

`ScheduledTask.cancel(false)`는 이후 예약 실행을 취소한다. 이미 시작된 구독은 그대로 진행할 수 있다. 빈 제거 또는 컨텍스트 종료 시 스프링은 추적하던 활성 구독에도 취소를 전달한다.

## 실무 관점
- **누가 완료를 알리는가** — `SimpleAsyncTaskScheduler`의 단발 예약 메서드 `schedule(Runnable, Instant)`가 반환하는 `ScheduledFuture`는 Framework 7.0.9에서 실행 스레드로 작업을 전달하면 완료된다. `get()`이 돌아와도 본문은 실행 중일 수 있다. 이미 전달한 작업은 이 Future의 취소로 중단되지 않을 수 있으므로 업무의 완료·실패를 따로 추적한다. `ThreadPoolTaskScheduler`에서 같은 방식으로 예약한 작업의 Future는 본문 완료까지 기다린다.
- 인스턴스를 여러 대(스케일 아웃) 운영하는 환경에서 `@Scheduled`를 그대로 쓰면 **각 인스턴스가 독립적으로 같은 작업을 실행**하므로 중복 처리가 발생할 수 있다. 배치가 멱등하지 않다면 데이터 중복 처리로 이어지므로, ShedLock/Quartz JDBC 클러스터링/Kubernetes CronJob 같은 중복 억제와 멱등 처리가 필요하다. 락 만료·스케줄러 장애로 중복/누락이 가능하므로 exactly-once로 가정하지 않는다.
- 기본 단일 스레드 스케줄러 풀 크기를 그대로 방치하면, 스케줄 작업 하나가 예상보다 오래 걸릴 때(외부 API 응답 지연 등) 다른 모든 스케줄 작업이 함께 밀리는 장애가 흔하다. 운영 전 반드시 풀 크기와 각 작업의 예상 실행 시간을 점검해야 한다.
- `ThreadPoolTaskScheduler`에 `fixedRate`로 등록한 `Runnable`이 첫 실행에서 예외를 던지면, 기본 처리기는 예외를 기록하고 다음 회차를 실행한다. Framework 7.1.0에서 같은 작업의 `ErrorHandler`가 예외를 다시 던지도록 바꾸자 실행 횟수는 1에서 멈췄고 `ScheduledFuture.get()`은 `ExecutionException`을 던졌다. 리액티브 `@Scheduled`의 `onError`는 별도 경로로 WARN 로그에 기록되며 다음 구독이 이어진다.
- **예약 시각과 처리 위치** — `@Scheduled`는 작업을 시작할 시각을 정한다. 다섯 건 중 두 건을 저장하고 배포로 프로세스가 종료되면, 다음 예약이 세 번째 항목부터 시작할지는 작업의 상태 저장 방식에 달려 있다. [[Spring Batch 아키텍처#Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?|같은 잡을 두 번 실행한 결과]]에서 인스턴스 ID와 체크포인트가 어떻게 이어지는지 확인할 수 있다. Kubernetes CronJob이나 Airflow로 기동 시각을 옮겨도 업무의 중복 처리 여부는 별도로 확인한다.
- **배포 설정으로 cron 비활성화** — `@Scheduled(cron = "${jobs.cleanup.cron:-}")`처럼 기본값을 `-`로 두면 프로퍼티가 없을 때 해당 cron을 등록하지 않는다. `Scheduled.CRON_DISABLED`는 Framework 5.1부터 지원한다. 등록 여부는 컨텍스트를 초기화할 때 결정되므로 실행 중 프로퍼티를 변경하려면 예약을 다시 등록하는 경계가 필요하다.
- cron의 `zone`을 생략하면 스케줄러가 사용하는 시간대를 따른다. 기본 구성에서는 시스템 기본 시간대의 영향을 받지만 사용자 정의 Clock을 사용하는 경우도 있으므로 `zone`을 명시하고 배포 환경을 확인한다. 일광 절약 시간(DST) 전환이 있는 시간대는 존재하지 않거나 반복되는 지역 시각을 `CronExpression.next`로 점검한다. 업무 날짜별 실행 완료 기록과 멱등 키로 누락·중복을 별도로 관리한다.

## 심화 Q&A

### Q. `fixedRate`로 등록한 작업이 실행 시간보다 주기가 짧을 때 실제로는 어떻게 동작하는가?
A. ThreadPoolTaskScheduler는 ScheduledThreadPoolExecutor를 사용하므로 하나의 고정 주기 등록에서 동기 Runnable 실행끼리는 중첩되지 않는다. 실행 시간이 길면 다음 실행이 늦어지고 밀린 실행을 바로 수행할 수 있다. 리액티브 반환, 비동기 실행기로 위임, 별도 등록에서는 위임된 작업의 수명에 따라 겹칠 수 있다.

### Q. 여러 인스턴스로 스케일 아웃된 환경에서 특정 스케줄 작업만 한 인스턴스에서 실행되도록 보장하는 방법은?
A. 대표적으로 ShedLock 같은 라이브러리로 DB/Redis 기반 분산 락을 걸어 락을 선점한 인스턴스만 실행하게 하거나, Quartz를 JDBC JobStore로 클러스터링해 Quartz 자체의 트리거 획득(acquire) 메커니즘에 위임하는 방법이 있다. Kubernetes 환경이라면 애플리케이션 스케줄링 자체를 걷어내고 `CronJob` 리소스로 별도 파드를 주기 실행시키는 방식도 널리 쓰인다.

### Q. 가상 스레드 정렬 스케줄러(`SimpleAsyncTaskScheduler`)를 쓸 때 `fixedDelay` 작업을 피해야 하는 이유는 무엇인가?
A. Framework 7.0.9에서는 고정 지연 작업들이 전용 단일 스레드를 공유하므로 느린 작업이 다른 고정 지연 작업을 지연시킨다. fixedRate·cron의 트리거 실행기는 별도다. 고정 지연이 업무 요구라면 실행 의미를 바꾸려고 fixedRate로 교체하기보다, ThreadPoolTaskScheduler 등 적합한 실행 모델을 선택한다. 가상 스레드 사용 자체가 작업 간 격리를 보장하지는 않는다.

### Q. `@Async`와 `@Scheduled`를 함께 쓰면 어떤 효과가 있는가?
A. `@Async` 프록시를 거치면 본문을 해당 `TaskExecutor`에 제출한다. 워커로 전달되는 구성에서는 스케줄러가 본문 완료 전에 돌아오므로 `fixedDelay`도 실제 업무 완료 후 지연을 보장하지 않는다. 반면 포화 시 `CallerRunsPolicy`나 동기 실행기는 스케줄러 스레드에서 본문을 실행할 수 있다. 제출 거부·대기·작업 중첩을 실행기 정책과 함께 확인하며, 실제 완료가 기준인 작업은 중간 비동기 위임을 피하거나 완료를 별도로 관리한다. 실행 위치와 트랜잭션의 관계는 [[Spring Event와 비동기 처리]]를 참고한다.

### Q. cron 표현식 대신 fixedRate/fixedDelay를 쓰는 것이 유리한 경우는 언제인가?
A. 일정한 주기로 실행을 예약하려면 `fixedRate`, 외부 큐 폴링처럼 한 번의 작업이 끝난 뒤 일정 시간 쉬려면 `fixedDelay`를 쓴다. 정산이나 일 배치처럼 매일 정해진 달력 시각에 맞추려면 cron을 쓴다.

### Q. 스케줄 작업 안에서 데이터베이스 커넥션 풀 고갈이 다른 요청 처리에 영향을 주는 상황은 왜 생기는가?
A. 스케줄 작업이 애플리케이션과 동일한 커넥션 풀(예: HikariCP)을 공유하는데, 대량의 데이터를 처리하는 배치성 스케줄 작업이 커넥션을 오래 점유하면 일반 API 요청이 커넥션을 확보하지 못해 대기하거나 타임아웃될 수 있다. 스케줄 작업 전용 데이터소스/커넥션 풀을 분리하거나, 배치 처리를 청크 단위로 나눠 커넥션 점유 시간을 짧게 유지하는 것이 완화책이다.

## 관련 개념
- [Spring Event와 비동기 처리](../인프라%20연동/Spring%20Event와%20비동기%20처리.md)
- [내장 WAS](../Spring%20Boot%20내부%20동작/내장%20WAS.md)
- [Actuator와 헬스체크](../Spring%20Boot%20내부%20동작/Actuator와%20헬스체크.md)
- [오토스케일링](../../인프라와%20운영/오케스트레이션/오토스케일링.md) — 시각마다 실행되는 잡이 파드 수 변화 뒤 몇 번 기동할지 판단할 때 읽는다.

## 참고 자료

적용 범위: Framework 6.1–7.1, JDK 25 ScheduledThreadPoolExecutor, Boot 4.1.1 스케줄러 구성. 리액티브 구독과 취소는 Framework 7.0.9·7.1.0 기준.

- [Spring Scheduling — Framework 7.0.9](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.0.9/framework-docs/modules/ROOT/pages/integration/scheduling.adoc) — 스케줄러·비동기·리액티브·가상 스레드와 실행기 정책.
- [ScheduledThreadPoolExecutor](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ScheduledThreadPoolExecutor.html) — 동일 주기 작업의 중첩 금지.
- [ExecutorConfigurationSupport 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/concurrent/ExecutorConfigurationSupport.html) — 6.2에 추가된 `setVirtualThreads`.
- [CronTrigger 7.1.0 API](https://docs.spring.io/spring-framework/docs/7.1.0/javadoc-api/org/springframework/scheduling/support/CronTrigger.html) — 일반 생성자의 완료 기준과 고정 실행의 이전 예약 기준.
- [Scheduled 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/annotation/Scheduled.html) — 반복 선언, `CRON_DISABLED` 도입, 리액티브 재구독·fixedDelay 완료 대기·zone 기본값.
- [ScheduledAnnotationBeanPostProcessor 7.1.0 소스](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/annotation/ScheduledAnnotationBeanPostProcessor.java) — 선언별 작업과 빈 제거·컨텍스트 종료 시 활성 구독 취소.
- [ScheduledAnnotationReactiveSupport 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/annotation/ScheduledAnnotationReactiveSupport.java) — 재구독 실행과 fixedDelay의 완료 대기.
- [ScheduledTask 7.1.0](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-context/src/main/java/org/springframework/scheduling/config/ScheduledTask.java) — 예약 Future를 취소하는 `cancel(false)`.
- [CronExpression 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/support/CronExpression.html) — cron 6필드·요일 번호와 next API.
- [Task Execution and Scheduling — Boot 4.1.1](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.1.1/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/features/task-execution-and-scheduling.adoc) — 스케줄러 자동 구성과 가상 스레드.
- [SimpleAsyncTaskScheduler 7.0.9 소스](https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-context/src/main/java/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.java) — triggerExecutor/fixedDelayExecutor 분리와 작업 전달 경계.
- [SimpleAsyncTaskScheduler 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.html) — fixed-delay 실행 방식과 반환 Future의 작업 전달 완료 의미.
- [ThreadPoolTaskScheduler 7.0.9 API](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.html) — 스케줄러 스레드의 실행과 반환 Future의 본문 완료 의미.
