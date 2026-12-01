---
category: "Spring/배치와 스케줄링"
tags: ["spring", "spring-batch", "batch-processing", "job", "chunk"]
aliases: ["Spring Batch", "스프링 배치"]
updated: 2026-12-01
---

# Spring Batch 아키텍처

## 핵심 정의
Spring Batch는 일괄 처리(batch processing)를 전체 작업인 `Job`과 처리 단계인 `Step`으로 구성한다. 청크(chunk) 단계에서는 `ItemReader`가 읽고 `ItemProcessor`가 가공한 항목을 `ItemWriter`가 묶어 쓴다. 청크 경계는 커밋 시점과 재시작(restart)·스킵(skip)·재시도(retry)의 범위를 이해하는 기준이다.

Spring Boot 3.x의 Spring Batch 5는 Spring Framework 6과 Java 17을 기반으로 한다. `JobBuilderFactory`·`StepBuilderFactory`는 5.0에서 폐기 예정이 되고 기본 빈 제공이 중단됐으며 5.2에서 제거됐다. 빌더에 `JobRepository`와 필요한 트랜잭션 매니저를 명시적으로 전달한다.

## 동작 원리 / 구조

Spring Batch 5.2의 `JobLauncher.run(job, parameters)`는 `JobRepository`에서 잡 인스턴스와 기존 실행을 확인한 뒤 잡을 실행한다. 아래는 그 잡의 청크 Step이 실패 없이 처리될 때의 흐름이다.

```mermaid
flowchart TD
    accTitle: 청크 안의 마지막 항목과 입력 종료 처리
    accDescr: 항목이 남으면 가공 결과를 Writer에 보내고 청크 트랜잭션을 커밋한다. 마지막 read가 null이면 Step을 마친다. 아직 입력 끝을 만나지 않았으면 다음 청크를 읽는다.
    F["항목 읽기<br/>청크 한도 또는 null까지"] --> G{"읽은 항목이 있나?"}
    G -->|있음| H["가공한 결과를<br/>Writer에 전달"]
    G -->|처음부터 null| I["상태 기록·커밋"]
    H --> I
    I --> J{"입력 끝인 null을 읽었나?"}
    J -->|아니요| F
    J -->|예| K["Step 완료<br/>다음 단계 또는 종료"]
```

청크 크기가 2일 때 `1, 2, null`을 읽으면 Writer는 `[1, 2]`를 한 번 받는다. 다음 청크 첫 읽기에서 `null`로 입력 끝을 확인하므로 Writer 호출은 생략된다. 반면 같은 두 건을 Processor에서 모두 필터링하면 첫 청크는 입력을 두 건 읽었으므로 Writer에 빈 출력 청크 `[]`를 넘긴다. Writer 호출 수와 트랜잭션 커밋 수가 다를 수 있다.

- **JobRepository**: JDBC 구현은 실행 메타데이터를 BATCH_* 테이블에 저장한다. JobInstance 식별자는 잡 이름과 identifying JobParameters이며 실패/완료/실행 중 상태를 구분한다. Map 구현 제거가 JDBC만 가능하다는 뜻은 아니다. 5.2에는 MongoDB 저장소와 메타데이터를 보존하지 않는 ResourcelessJobRepository도 있다. 후자는 재시작·공유 동시 실행에 적합하지 않다.
- **JobLauncher**: `Job`과 `JobParameters`를 받아 실행을 시작한다. Spring Batch 5의 표준 구현은 `TaskExecutorJobLauncher`(과거 `SimpleJobLauncher`)이며, 내부 `TaskExecutor` 설정에 따라 동기/비동기 실행 여부가 갈린다.
- **Chunk 지향 처리(Batch 5)**: Step의 청크 트랜잭션 안에서 read/process/write를 수행하고 커밋한다. Reader가 별도 커넥션이나 트랜잭션을 사용하는 구현이면 자원 참여 방식은 따로 확인한다. 크기는 읽은 항목 기준이며 Processor가 null로 필터링하면 쓰기 수는 줄어든다. 이전 커밋은 유지되지만 실패 청크의 외부 비트랜잭션 부수 효과까지 롤백되지는 않는다.
- **Tasklet**: execute를 호출해 FINISHED가 반환될 때까지 반복할 수 있다. 파일 이동·정리처럼 청크 항목 모델이 불필요한 작업에 적합하며 반드시 한 번만 실행되는 것은 아니다.
- **Batch 6의 구성 변화** — 기본 Framework 구성은 별도 자원 없이 실행하는 저장소를 사용한다. `@EnableBatchProcessing`과 저장소별 애노테이션인 `@EnableJdbcJobRepository`, `@EnableMongoJobRepository`가 분리됐다. `JobRepository`는 `JobExplorer`를, `JobOperator`는 `JobLauncher`를 확장한다. 청크 구현과 빌더도 달라서 Batch 5 코드를 옮길 때는 6.0 예제의 빌더 계약을 확인한다.

```java
@Bean
public Job importJob(JobRepository jobRepository, Step importStep) {
    return new JobBuilder("importJob", jobRepository)
        .incrementer(new RunIdIncrementer())
        .start(importStep)
        .build();
}

@Bean
public Step importStep(JobRepository jobRepository,
                        PlatformTransactionManager transactionManager,
                        ItemReader<Member> reader,
                        ItemProcessor<Member, MemberEntity> processor,
                        ItemWriter<MemberEntity> writer) {
    return new StepBuilder("importStep", jobRepository)
        .<Member, MemberEntity>chunk(1000, transactionManager)
        .reader(reader)
        .processor(processor)
        .writer(writer)
        .faultTolerant()
        .skipLimit(10)
        .skip(DataFormatException.class)
        .build();
}
```

## 실무 관점
- **chunk vs tasklet 선택**: 수백만 건 단위의 읽기-가공-쓰기 파이프라인은 chunk 지향으로, 파일 압축/이동/알림 발송처럼 단일 동작은 tasklet으로 구현한다. tasklet을 chunk처럼 반복 로직으로 억지로 구현하면 재시작/스킵 정책의 이점을 못 살린다.
- **새 인스턴스와 재시작** — 같은 데이터를 또 써도 안전하도록 upsert나 유일 제약을 둔다. 새 식별값으로 실행하면 새 인스턴스가 되고, 실패한 체크포인트를 이어가려면 같은 인스턴스를 가리켜야 한다.

  | 실행 API | incrementer를 등록했을 때의 인자 |
  |---|---|
  | Batch 5의 `JobLauncher.run` | 호출자가 준 값 |
  | Batch 6의 `JobOperator.start` | 전달값 대신 다음 인스턴스의 값을 계산 |
  | Batch 6의 launcher·operator `run` | 호출자가 준 값 |

  Batch 6 행은 6.0.5·6.1.0의 `TaskExecutorJobLauncher`와 그 구현을 상속하는 operator에서 확인한 동작이다.
- **재시작과 처음부터 재처리를 구분한다**: Batch 5.2에서 완료된 Step은 실패 잡을 재시작할 때 기본적으로 건너뛴다. `allowStartIfComplete(true)`는 완료 Step도 다시 실행하므로, 입력 파일 삭제·작업 테이블 초기화 Step에 적용하면 재시작에 필요한 상태를 지울 수 있다. 식별값인 `run.id`를 바꿔 실행하면 새 인스턴스의 체크포인트에서 시작한다.
- **체크포인트와 실행 인자** — Batch 6.0.5·6.1.0의 `restart(JobExecution)`는 지정한 실행에 저장된 인자로 같은 인스턴스를 재시작한다. `run()`에 이전과 같은 identifying 값을 넘기면서 non-identifying 값만 바꾸면 새 실행에는 바뀐 값이 전달되고, Step은 이전 체크포인트를 이어갈 수 있다. 예를 들어 식별에 쓰이지 않는 입력 파일명을 바꾸면 새 파일에서 이전 읽기 위치를 사용할 수 있다. 체크포인트와 묶여야 하는 입력은 재시작 시 유지하거나 인스턴스 식별값으로 관리한다.
- **재시작이 느린 경우**: JDBC 저장소에서 Batch 6.0.4의 재시작은 같은 JobInstance의 과거 실행과 Step을 모두 읽었으므로 실패와 재시작이 누적될수록 메타데이터 조회 비용이 늘었다. Batch 6.0.6·6.1에서는 마지막 실행만 확인하도록 변경됐다. 재시작 지연을 분석할 때 메타데이터 조회 시간과 실제 Step 실행 시간을 나눠 본다. 6.1에서 JDBC 저장소 DAO를 직접 생성하는 코드는 새 필수 `JdbcClient` 생성자에 맞춰야 한다. 저장소 애너테이션이나 표준 팩토리로 구성하는 경우 팩토리가 DAO를 생성한다.
- **Batch 5 → 6 전환 전 실패 실행 정리**: 파라미터 직렬화 형식이 달라 Batch 5에서 시작한 실패 인스턴스를 Batch 6으로 재시작할 수 없다. 전환 전에 기존 버전에서 재시작해 완료하거나, 업무 데이터의 잔여 처리를 결정한 뒤 포기(abandon)한다. 메타데이터의 포기 상태가 이미 커밋된 업무 데이터를 되돌리는 것은 아니다.
- **확장 패턴**: 처리 로직 자체가 무거우면 원격 청킹(remote chunking, 매니저가 읽고 워커에 처리를 위임), 읽기 자체가 병목이면 파티셔닝(partitioning, 워커마다 독립적인 데이터 슬라이스를 읽고 처리)을 선택한다. 두 방식을 혼동해 적용하면 오히려 네트워크 비용만 늘어나는 역효과가 난다.
- **스케줄링 연동**: Spring Batch 자체는 스케줄링 기능이 없다. [[Spring Scheduling]]의 `@Scheduled`나 외부 스케줄러(Quartz, k8s CronJob)가 `JobLauncher`를 호출하는 트리거 역할을 한다.
- **데이터소스별 트랜잭션 경계** — Spring Batch 5는 `chunk(size, transactionManager)`에 매니저를 넘긴다. 여러 데이터소스를 쓰면 이 값이 청크를 커밋할 매니저를 정한다. 관련 구성은 [[다중 데이터소스와 라우팅]]에서 확인한다.
- **모니터링**: `JobExecutionListener`, `StepExecutionListener`로 시작/종료 훅을 걸어 Slack 알림, 메트릭 전송(read/write/skip count)을 붙이는 것이 실무 표준 구성이다.

## 심화 Q&A

### Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?

Spring Batch 5.2.6에서 파일의 ID 1~5를 두 건씩 H2에 넣었다. ID 3에서 한 번 예외를 던지게 했다. 같은 식별 파라미터로 같은 잡을 두 번 실행하고 저장된 행을 조회했다.

| 실행 | 잡 인스턴스 / 실행 ID | 상태 | DB의 ID |
|---|---|---|---|
| 첫 실행 | 1 / 1 | 실패 | 1, 2 |
| 재시작 | 1 / 2 | 완료 | 1, 2, 3, 4, 5 |

첫 청크의 커밋이 유지되고 파일 리더가 저장한 읽기 위치에서 재개했으므로 1과 2를 다시 넣지 않았다. 재시작 위치는 리더의 `ItemStream` 구현과 저장된 `ExecutionContext`에 달려 있다. 처리 사이에 입력 파일이나 정렬 기준이 바뀌면 같은 위치가 다른 항목을 가리킬 수 있다.

### Q. skip 정책과 retry 정책은 각각 언제 쓰고, 함께 쓰면 어떤 순서로 동작하는가?
A. retry는 일시적 실패, skip은 허용 가능한 결함 항목을 제외할 때 쓴다. 처리 단계·예외 분류에 따라 흐름이 다르다. Batch 5의 reader skip은 기본적으로 롤백 없이 다음 항목을 읽고, processor/writer는 재시도·롤백·실패 항목 식별을 거칠 수 있다. 모든 예외를 반드시 retry한 뒤 skip하는 하나의 순서로 일반화하지 않는다.

Spring Batch 5.2.6에서 청크 크기를 2로 두고 `1, 2, 3, 4`를 읽었다. Processor는 `2`에서 `null`을 반환하고 `3`에서 `IllegalArgumentException`을 던졌다. 이 예외를 건너뛰도록 지정하고 `skipLimit(1)`로 한 건까지 허용하자 Step은 `COMPLETED`였고 DB에는 `1, 4`만 남았다.

| 입력 | StepExecution에 남은 결과 |
|---|---|
| `1, 4` | Writer가 두 항목 저장 (`writeCount=2`) |
| `2` | Processor가 의도적으로 제외 (`filterCount=1`) |
| `3` | 처리 오류로 제외 (`processSkipCount=1`) |

`readCount=4`와 `writeCount=2`의 차이만 보면 처리 오류 건수를 두 배로 센다. 이 실행에서 오류로 제외한 항목은 `3` 하나다.

### Q. 원격 파티셔닝과 원격 청킹 중 무엇을 선택할지 판단 기준은?
A. 병목이 "읽기"에 있고 데이터를 독립적인 범위(날짜, ID 범위 등)로 나눌 수 있다면 파티셔닝이 유리하다. 각 워커가 자신의 슬라이스를 처음부터 끝까지 독립적으로 처리하므로 네트워크로 오가는 데이터가 메타데이터(파티션 경계)뿐이다. 반대로 병목이 "가공(processing)"에 있고 읽기는 순차적으로만 가능하다면 원격 청킹으로 매니저가 읽은 항목을 메시징 큐를 통해 워커들에게 분배해 처리시킨다. 원격 청킹은 네트워크로 실제 데이터 항목이 오가므로 데이터 크기가 크면 오버헤드가 커진다.
### Q. `@StepScope`, `@JobScope`가 지연 바인딩(late binding)을 가능하게 하는 이유는 무엇인가?
A. StepScope/JobScope 프록시는 실제 대상 생성을 실행 컨텍스트에 결합해 jobParameters 같은 값을 늦게 해석한다. 일반 singleton에서 해당 컨텍스트를 참조하면 첫 값이 계속 남는다고 단정할 수 없고 아예 표현식 해석에 실패할 수 있다. 멀티 스레드/파티션 작업에서는 스코프의 실행 컨텍스트 전파 제약을 확인한다.
### Q. 여러 인스턴스(파드)에서 동시에 같은 배치 애플리케이션을 띄우면 `JobRepository` 동시성 문제가 생기지 않는가?
A. 같은 JDBC `JobRepository`를 공유하고 같은 Job 이름과 식별 파라미터로 실행하면 두 요청은 같은 `JobInstance`를 가리킨다. 저장소는 인스턴스의 유니크 제약과 기존 실행 상태, 생성 메서드의 트랜잭션으로 동시 시작을 조정한다. Batch 5.2의 `create*` 메서드는 기본 격리 수준이 `SERIALIZABLE`이다.

실패한 인스턴스를 재시작하면 같은 `JobInstance`에 새 `JobExecution`이 생긴다. 두 실행이 서로 다른 저장소를 쓰거나 매번 현재 시각을 식별 파라미터로 넣으면 이 저장소에서 같은 인스턴스로 조정되지 않는다. 결제 요청처럼 외부로 보내는 작업의 중복은 업무 식별자로 따로 관리한다.

## 관련 개념
- [Spring Scheduling](Spring%20Scheduling.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [다중 데이터소스와 라우팅](../데이터%20접근%20심화/다중%20데이터소스와%20라우팅.md)
- [Spring Retry와 재시도 전략](../인프라%20연동/Spring%20Retry와%20재시도%20전략.md) — 청크가 재실행될 때 그 안의 외부 호출에도 재시도가 설정돼 있다면 실제 시도 수를 계산한다.

## 참고 자료

적용 범위: 코드와 청크 설명은 Spring Batch 5.2.6. 실행·재시작 인자와 체크포인트는 Batch 6.0.5·6.1.0, 재시작 조회 변경은 6.0.6·6.1, JDBC DAO 전환은 6.1 기준.

- [Chunk Processing 5.2](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing.html) — read/process/write와 읽기 개수 기준 청크 커밋.
- [StepExecution 5.2.6 소스](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/StepExecution.java) — filter·read·write·처리 단계별 skip 집계.
- [SimpleChunkProcessor 5.2.6](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/step/item/SimpleChunkProcessor.java) — 빈 입력 청크와 필터링 후 빈 출력 청크의 Writer 호출 분기.
- [Configuring a JobRepository 5.2](https://docs.spring.io/spring-batch/reference/5.2/job/configuring-repository.html) — JobRepository 메타데이터 트랜잭션과 create 격리 수준.
- [Step 재시작 설정 — Batch 5.2](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing/restart.html) — 완료 Step 건너뛰기와 allowStartIfComplete.
- [Batch 5.2 롤백](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing/controlling-rollback.html) — reader buffering과 skip 예외.
- [Batch 5.2 변경](https://docs.spring.io/spring-batch/reference/5.2/whatsnew.html) — Mongo와 Resourceless 저장소.
- [Batch 5 migration](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-5.0-Migration-Guide) — 빌더 factory 폐기와 API 전환.
- [Batch 6.0 변경](https://docs.spring.io/spring-batch/reference/6.0/whatsnew.html) — 저장소 구성·운영 인터페이스·새 청크 모델.
- [Batch 6.1 변경](https://docs.spring.io/spring-batch/reference/whatsnew.html) — 재시작 시 마지막 실행 조회, JDBC DAO 생성자 변경, 6.0.6 백포트 범위.
- [Batch 6.0 Migration Guide](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide) — JobParametersIncrementer 변경과 v5 실패 인스턴스의 재시작 제한. start/run 세부 동작은 고정 소스 기준.
- [SimpleJobOperator 6.0.5](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.0.5/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/SimpleJobOperator.java) — start의 incrementer 분기와 TaskExecutorJobOperator의 호출 경로.
- [TaskExecutorJobLauncher 6.0.5](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.0.5/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/TaskExecutorJobLauncher.java) — run의 전달 파라미터 사용.
- [SimpleJobOperator 6.1.0](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.0/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/SimpleJobOperator.java) — incrementer가 있는 start와 저장된 인자를 사용하는 restart.
- [TaskExecutorJobLauncher 6.1.0](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.0/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/TaskExecutorJobLauncher.java) — 기존 인스턴스를 찾은 뒤 전달 인자와 저장된 컨텍스트로 새 실행 생성.
