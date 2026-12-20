---
category: "Spring/배치와 스케줄링"
tags: ["spring", "spring-batch", "batch-processing", "job", "chunk", "transaction"]
aliases: ["Spring Batch", "스프링 배치"]
updated: 2026-12-20
---

# Spring Batch 아키텍처

## 핵심 정의
Spring Batch는 일괄 처리(batch processing)를 전체 작업인 `Job`과 처리 단계인 `Step`으로 구성한다. 청크(chunk) 단계에서는 `ItemReader`가 읽고 `ItemProcessor`가 가공한 항목을 `ItemWriter`가 묶어 쓴다. 청크 경계는 커밋 시점과 재시작(restart)·스킵(skip)·재시도(retry)의 범위를 이해하는 기준이다.

예를 들어 2건씩 저장하는 작업에서 ID 3과 4의 SQL을 실행한 직후 두 번째 청크가 실패할 수 있다. 그 청크를 롤백하면 앞서 커밋한 1과 2가 남는다. 같은 잡의 [[#Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?|첫 실패와 재시작 기록]]에서 다음 입력이 무엇인지 볼 수 있다.

## 동작 원리 / 구조

Spring Batch 5.2의 `JobLauncher.run(job, parameters)`는 `JobRepository`에서 잡 인스턴스와 기존 실행을 확인한 뒤 잡을 실행한다. 아래는 그 잡의 청크 Step이 실패 없이 처리될 때의 흐름이다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 23
    nodeSpacing: 12
---
flowchart TD
    accTitle: 청크 안의 마지막 항목과 입력 종료 처리
    accDescr: Reader가 청크 한도까지 또는 null이 나올 때까지 읽는다. 읽은 항목이 있으면 가공 결과를 Writer에 보내고, 첫 읽기가 null이면 Writer를 건너뛴다. 상태 기록과 커밋 뒤 null을 읽은 경우 Step을 마치고, 아직 null을 읽지 않았으면 다음 청크로 돌아간다.
    R["읽기<br/>한도 또는 null까지"] -->|항목 있음| W["Writer에<br/>가공 결과 전달"]
    R -->|첫 값 null| T["상태 기록·커밋"]
    W --> T
    T -->|null 전| R
    T -->|null 확인| S["Step 완료"]
```

청크 크기가 2일 때 `1, 2, null`을 읽으면 Writer는 `[1, 2]`를 한 번 받는다. 다음 청크 첫 읽기에서 `null`로 입력 끝을 확인하므로 Writer 호출은 생략된다. 반면 같은 두 건을 Processor에서 모두 필터링하면 첫 청크는 입력을 두 건 읽었으므로 Writer에 빈 출력 청크 `[]`를 넘긴다. Writer 호출 수와 트랜잭션 커밋 수가 다를 수 있다.

### 마지막 읽기에서 커밋 수가 달라질 때

Spring Batch 6.1.1에서 청크 크기는 2로 고정하고 `ListItemReader`의 입력을 한 건씩 늘렸다. 입력이 정확히 두 건이라면 두 건을 한 번에 처리한 뒤 커밋도 한 번만 할까?

- **기존 기록**과 **새 기록**은 `StepExecution.getCommitCount()`로 읽었다. `StepBuilder`의 기존 구성은 `chunk(2, tx)`, 새 구성은 `chunk(2).transactionManager(tx)`다.
- **실제 호출**은 DB 없이 `ResourcelessTransactionManager.doCommit()`을 호출한 횟수다. 두 구성에서 같았다.

| 읽은 항목 | 기존 기록 | 새 기록 | 실제 호출 |
|---|---:|---:|---:|
| 없음 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |
| 1, 2 | 2 | 1 | 2 |
| 1, 2, 3 | 2 | 2 | 2 |

두 건이면 다음 청크가 `null`만 읽는다. 새 `ChunkOrientedStep`은 **입력이 비어 있으면 카운터를 올리기 전에 돌아간다.** 세 건이면 마지막 청크가 `3, null`을 읽어 두 구성 모두 두 번째 커밋을 기록한다.

입력 두 건을 모두 필터링해도 첫 청크는 두 건을 읽었다. Writer는 `[]`를 한 번 받았고 커밋 수는 입력 `1, 2`인 행과 같았다.

### 실행과 저장을 맡는 구성 요소

- **JobRepository** — JDBC 구현은 실행 메타데이터를 `BATCH_*` 테이블에 저장한다. 잡 이름과 식별 파라미터가 `JobInstance`를 정하고, 각 실행의 `JobExecution`에 실행 중·실패·완료 같은 상태가 남는다. 5.2에는 MongoDB 저장소와 메타데이터를 보존하지 않는 ResourcelessJobRepository도 있다. 후자는 재시작·공유 동시 실행에 적합하지 않다.
- **JobLauncher**: `Job`과 `JobParameters`를 받아 실행을 시작한다. Spring Batch 5의 표준 구현은 `TaskExecutorJobLauncher`(과거 `SimpleJobLauncher`)이며, 내부 `TaskExecutor` 설정에 따라 동기/비동기 실행 여부가 갈린다.
- **Chunk 지향 처리(Batch 5)**: Step의 청크 트랜잭션 안에서 read/process/write를 수행하고 커밋한다. Reader가 별도 커넥션이나 트랜잭션을 사용하는 구현이면 자원 참여 방식은 따로 확인한다. 크기는 읽은 항목 기준이며 Processor가 null로 필터링하면 쓰기 수는 줄어든다. 이전 커밋은 유지되지만 실패 청크의 외부 비트랜잭션 부수 효과까지 롤백되지는 않는다.
- **Tasklet**: execute를 호출해 FINISHED가 반환될 때까지 반복할 수 있다. 파일 이동·정리처럼 청크 항목 모델이 불필요한 작업에 적합하며 반드시 한 번만 실행되는 것은 아니다.

#### Batch 5에서 6으로 옮길 때

Spring Boot 3.x의 Spring Batch 5는 Spring Framework 6과 Java 17을 기반으로 한다. `JobBuilderFactory`·`StepBuilderFactory`는 5.0에서 기본 빈 제공이 중단되고 사용 중단 예정으로 표시됐다. 5.2에서는 두 타입이 제거됐다.

Batch 6에서는 [[#마지막 읽기에서 커밋 수가 달라질 때|청크 빌더와 실행 기록]] 외에 두 가지를 확인한다.

- **재시작할 기록이 어디에 남는가?** 기본 `DefaultBatchConfiguration`은 `ResourcelessJobRepository`를 사용한다. `@EnableBatchProcessing`과 저장소 구성이 분리됐다. 저장소에 맞춰 `@EnableJdbcJobRepository`나 `@EnableMongoJobRepository`를 지정한다.
- **어떤 빈으로 조회하고 실행하는가?** `JobRepository`가 `JobExplorer`를, `JobOperator`가 `JobLauncher`를 확장한다.

### 영수증 4건 중 2건만 저장된 이유

영수증 ID `1, 2, 3, 4`를 두 건씩 읽는다. 2번은 의도적으로 제외하고, 3번은 처리 오류로 건너뛴다. 처리 오류는 한 건까지만 허용한다. 빈 테이블에서 시작하면 정상 항목인 **1번과 4번**이 남는다.

Spring Batch 5.2.6의 잡 구성 코드다. 잡을 만드는 메서드에 JDBC `JobRepository`를 `repo`로, 같은 데이터소스를 쓰는 `PlatformTransactionManager`와 `JdbcTemplate`을 각각 `tx`와 `jdbc`로 받는다. 배치 메타데이터 테이블 외에 `receipt(id int primary key)`를 준비했다.

```java
var ids = List.of(1, 2, 3, 4);
var step = new StepBuilder("importStep", repo)
    .<Integer, Integer>chunk(2, tx)
    .reader(new ListItemReader<>(ids))
    .processor(id -> {
        if (id == 2) return null;
        if (id == 3 || id == 5) throw new IllegalArgumentException();
        return id;
    })
    .writer(chunk -> {
        for (int id : chunk) jdbc.update("insert into receipt values (?)", id);
    })
    .faultTolerant()
    .skip(IllegalArgumentException.class)
    .skipLimit(1)
    .build();

var job = new JobBuilder("importJob", repo)
    .incrementer(new RunIdIncrementer())
    .start(step)
    .build();
```

H2 2.5.252에서 동기 `JobLauncher`의 `run(job, params)`를 호출했다. 첫 입력은 그대로 두고 두 번째 실행에서만 4를 5로 바꾸면 결과가 어떻게 될까?

각 실행 전에 **영수증 테이블은 비우고 배치 메타데이터는 유지**한다. 새 입력에 맞게 리더와 잡을 다시 만든다. 아래 코드에서 `runId`는 첫 실행에 `1L`, 두 번째 실행에 `2L`이다. `run()`에 직접 인자를 넘길 때는 등록한 `RunIdIncrementer`가 값을 올려 주지 않는다.

```java
var params = new JobParametersBuilder()
    .addLong("run.id", runId)
    .toJobParameters();
var execution = launcher.run(job, params);
```

| 입력 | 잡 상태 | 저장한 ID |
|---|---|---|
| 1, 2, 3, 4 | `COMPLETED` | 1, 4 |
| 1, 2, 3, 5 | `FAILED` | 1 |

3번과 5번에서 모두 오류가 나면 같은 청크에서 두 번째 오류가 스킵 한도를 넘는다. 이전 청크에서 커밋한 1번은 남는다.

#### 성공했는데 영수증이 한 건도 없다면

아래 두 행은 **각각 별도의 저장소에서 첫 실행만 마친 상태**로 시작한다. 입력 1~4로 `run.id=1`을 완료한 뒤 영수증 테이블만 비우고 같은 입력을 `run.id=2`로 처리했다. 두 경우 모두 새 잡 인스턴스에서 Step 하나가 완료됐다.

| 새 잡 인스턴스에 쓴 리더 | 읽은 수 | 저장한 ID |
|---|---:|---|
| 첫 실행의 리더 재사용 | 0 | 없음 |
| 같은 입력으로 리더를 다시 생성 | 4 | 1, 4 |

`ListItemReader`는 첫 실행에서 읽은 항목을 내부 목록에서 꺼냈다. 이때는 Step이 실행됐어도 `readCount`가 0이다.

앞 표에서 입력 1, 2, 3, 5로 실패한 기록까지 남겨 뒀다면 `run.id=2`는 이미 사용한 값이다. Batch 5.2.6에서 이 값을 다시 넘기자 실패한 두 번째 인스턴스에 새 실행이 추가됐다.

#### 이미 완료한 잡에 같은 인자를 넘기면

이번에는 영수증 1·4만 읽는 단일 Step을 사용했다. 각 버전에서 JDBC 저장소에 첫 실행 기록을 남기고, 새 리더를 준비한 뒤 `TaskExecutorJobLauncher.run()`을 같은 인자로 다시 호출했다.

| 첫 실행과 같은 인자 | Batch 5.2.6 | Batch 6.1.1 |
|---|---|---|
| `run.id=1` | 시작 거부 | 시작 거부 |
| 빈 `JobParameters` | `NOOP` | 시작 거부 |

시작을 거부한 세 경우에는 `JobInstanceAlreadyCompleteException`이 발생했다. 5.2.6에서 식별 파라미터가 비어 있으면 새 실행이 생겼지만, 이미 완료된 Step은 건너뛰었다. 잡 상태는 `COMPLETED`, 종료 코드는 `NOOP`, Step 실행 수는 **0개**였다. 앞에서 본 리더 재사용 사례와 구분할 수 있다.

## 실무 관점

### 새 인스턴스와 실패한 인스턴스의 재시작

- **청크와 Tasklet 선택** — 항목별 처리 결과와 재시작 위치가 필요하면 청크를 사용한다. 파일 하나를 압축하거나 이동하는 작업은 Tasklet으로 구성할 수 있다.
- **실행 인자** — 식별값을 바꾸면 새 인스턴스가 된다. 저장한 읽기 위치에서 이어 가려면 같은 인스턴스를 가리켜야 한다. 다음은 새 식별값을 계산하는 `incrementer`가 등록된 경우다.

  | 실행 API | incrementer를 등록했을 때의 인자 |
  |---|---|
  | Batch 5의 `JobLauncher.run` | 호출자가 준 값 |
  | Batch 6의 `JobOperator.start` | 전달값 대신 다음 인스턴스의 값을 계산 |
  | Batch 6의 launcher·operator `run` | 호출자가 준 값 |

  Batch 6 행은 6.0.5·6.1.0의 `TaskExecutorJobLauncher`와 그 구현을 상속하는 operator에서 확인한 동작이다.

### 재시작이 성공했는데 영수증 1·2번이 사라진다면

잡을 두 단계로 나눈다. `init`은 이번 파일 전용 작업 테이블을 비운다. `receipt`는 파일 리더(`FlatFileItemReader`)로 영수증 1~5번을 읽어 두 건씩 그 테이블에 쓴다.

```text
첫 실행
  init → 작업 테이블 비움
  receipt
    1·2 저장 → 읽기 위치 2 커밋
    3·4 저장 중 실패 → 롤백

다음 실행
  init → 완료한 단계도 반복할까?
  receipt → 1번부터? 3번부터?
```

Spring Batch 5.2.6·6.1.1과 H2 2.5.252의 JDBC 저장소에서 파일 내용과 순서를 고정했다. 첫 실행은 `run.id=1`로 시작했고, 두 번째 청크의 INSERT 직후에만 오류를 냈다. 다음 실행은 세 경우 모두 `COMPLETED`로 끝났다.

| 다음 실행 | 초기화 | 읽은 ID | 남은 ID |
|---|---|---|---|
| 같은 인스턴스, 기본값 | 생략 | 3~5 | 1~5 |
| 같은 인스턴스, 초기화 반복 | 2건 삭제 | 3~5 | 3~5 |
| 새 인스턴스, 기본값 | 2건 삭제 | 1~5 | 1~5 |

둘째 행에서는 `init`에만 `allowStartIfComplete(true)`를 지정했다. **작업 테이블은 비웠지만 읽기 위치는 2로 남았다.** 셋째 행에서는 식별값을 `run.id=2`로 바꿔 리더도 처음부터 시작했다.

재시작 전에는 각 단계가 보존해야 하는 데이터와 [[#Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?|리더가 복원할 위치]]를 맞춘다. upsert나 유일 제약은 중복 쓰기에 대응할 수 있지만 이미 건너뛴 1·2번을 복구해 주지 않는다.

### 버전 전환과 운영에서 확인할 항목

- **체크포인트와 실행 인자** — Batch 6.0.5·6.1.0의 `restart(JobExecution)`는 그 실행에 저장된 인자로 같은 인스턴스를 재시작한다. `run()`에서 식별 파라미터는 유지하고 식별에 쓰지 않는 파일명만 바꾸면 새 파일에 이전 읽기 위치를 적용할 수 있다. 체크포인트와 함께 써야 하는 입력은 고정하거나 식별값으로 관리한다.
- **재시작 지연** — Batch 6.0.4의 JDBC 저장소는 같은 `JobInstance`의 과거 실행과 Step을 모두 읽었다. 6.0.6·6.1부터 마지막 실행만 확인한다. 지연을 분석할 때 메타데이터 조회 시간과 실제 Step 실행 시간을 나눠 본다.
- **JDBC 저장소 구성** — 6.1에서 DAO를 직접 만들면 생성자에 `JdbcClient`를 전달해야 한다. 저장소 애노테이션이나 표준 팩토리를 쓰면 팩토리가 DAO를 만든다.
- **Batch 5에서 실패한 실행** — 파라미터 직렬화 형식이 달라 Batch 5에서 시작한 실패 인스턴스를 Batch 6으로 재시작할 수 없다. 전환 전에 기존 버전에서 재시작해 완료하거나, 업무 데이터의 잔여 처리를 결정한 뒤 포기(abandon)한다. 메타데이터의 포기 상태가 이미 커밋된 업무 데이터를 되돌리는 것은 아니다.
- **스케줄링 연동** — 잡을 시작할 시각은 `@Scheduled`, Quartz, Kubernetes CronJob 같은 스케줄러에서 정한다. 예약한 코드가 `JobLauncher`를 호출한다. [[Spring Scheduling#예약 메서드가 반환할 때 배치 상태|같은 영수증 잡의 동기·비동기 실행]]에서는 런처 반환과 잡 종료의 간격을 확인한다.
- **데이터소스별 트랜잭션 경계** — Spring Batch 5는 `chunk(size, transactionManager)`에 매니저를 넘긴다. 여러 데이터소스를 쓰면 이 값이 청크를 커밋할 매니저를 정한다. 관련 구성은 [[다중 데이터소스와 라우팅]]에서 확인한다.
- **모니터링** — `JobExecutionListener`와 `StepExecutionListener`에서 잡·단계별 상태와 읽기·쓰기·제외 건수를 기록한다. [[#Q. 재시도한 항목은 몇 번 실패해야 스킵 한도에 잡힐까?|영수증별 처리 결과]]에서 처리 오류로 건너뛴 항목과 조건에 맞지 않아 제외한 항목을 구분한다.

## 심화 Q&A

### Q. 청크 실패 후 같은 잡을 다시 실행하면 어디에서 이어지는가?

같은 파일에서 읽기 위치를 저장한 리더라면 마지막으로 커밋한 청크의 다음 항목부터 읽는다. Spring Batch 5.2.6·6.1.1과 H2 2.5.252에서 `FlatFileItemReader`로 영수증 1~5번을 읽고 두 건씩 저장했다. 리더 이름은 `receiptReader`이며 처리 오류를 건너뛰지 않는다.

Writer가 3·4번을 INSERT한 뒤 예외를 던졌다. 같은 파일과 식별 파라미터로 재시작하면 Processor가 다음에 받을 ID는 무엇일까?

| 실행 | Processor를 거친 ID | 종료 뒤 DB에 남은 ID |
|---|---|---|
| 첫 실행 실패 | 1, 2, 3, 4 | 1, 2 |
| 위치를 저장하고 재시작 | 3, 4, 5 | 1, 2, 3, 4, 5 |
| 위치 저장을 끄고 재시작 | 1, 2 | 1, 2 |

- **위치 저장을 켜면** 첫 실패 뒤 `ExecutionContext`에 `receiptReader.read.count = 2`가 남았다. 같은 `JobInstance`의 새 `JobExecution`이 앞의 두 건을 건너뛰었다.
- **처음부터** `saveState(false)`를 지정하면 첫 실패 뒤에도 읽기 위치가 없었다. 처음 두 건을 다시 읽었고 1번을 넣다가 기본 키 중복으로 실패했다.

#### 영수증 5건을 처리했는데 읽기 위치가 6인 이유

둘째 행의 재시작에서 `StepExecution.getReadCount()`는 3이다. 이 실행에서 읽은 영수증은 3·4·5번이다. 반면 파일 리더의 마지막 `read.count`는 6이다.

```text
저장한 위치       2
영수증 세 건      3 → 4 → 5
파일 끝 확인      6 → null 반환
```

이 리더는 실제 읽기를 시도하기 전에 위치를 한 칸 올린다. 마지막에 파일 끝을 확인한 호출까지 포함되므로 처리 건수와 저장 위치를 구분한다.

#### 중복 쓰기를 허용하면 누락도 막을 수 있을까?

같은 방식으로 두 번째 청크를 실패시키고 이번에는 ID가 겹치면 갱신하는 Writer를 썼다. 매번 1·2번이 DB에 있고 저장된 위치는 2다. 파일명과 식별값을 유지하고 **재시작 직전에 파일 내용만** 바꿨다.

```text
바꾼 입력     건너뜀 │ 다시 읽음
앞에 9 추가    9 1   │ 2 3 4 5
앞에서 1 삭제  2 3   │ 4 5
뒤에 9 추가    1 2   │ 3 4 5 9
```

세 작업 모두 `COMPLETED`로 끝났다. 하지만 앞에 9번을 넣으면 9번을 읽지 못하고, 1번을 지우면 DB에 아직 없는 3번을 건너뛴다. 끝에 붙인 9번만 정상적으로 읽혔다.

이 리더는 앞에서 두 항목을 건너뛴다. **ID 2를 검색해 그다음 줄을 찾는 기능은 없다.** 재시작에 쓸 원본과 순서를 고정하고, 내용이 바뀌면 별도 입력으로 처리할지 정한다.

### Q. 청크 도중 정지를 요청하면?

이 예에서는 정지 요청을 받은 뒤에도 진행 중인 청크의 3·4번을 커밋하고 멈췄다. `stop()`이 `true`를 반환했을 때는 아직 정지 중이었다.

같은 영수증 잡에서 Writer가 3·4번을 INSERT한 뒤 정상 반환하기 직전에 워커를 기다리게 했다. Batch 5.2.6과 H2 2.5.252에서 다른 스레드가 실행 ID로 `JobOperator.stop(...)`을 호출했다. 읽기 위치 저장은 켜 두었다.

| 관측 시점 | 저장소 상태 | 다른 연결에서 읽은 ID |
|---|---|---|
| `stop(...)`이 `true` 반환 | `STOPPING` | 1, 2 |
| Writer 정상 반환 뒤 잡 종료 | `STOPPED` | 1, 2, 3, 4 |
| 같은 인스턴스 재시작 완료 | `COMPLETED` | 1, 2, 3, 4, 5 |

두 번째 청크의 커밋과 함께 `receiptReader.read.count`가 4로 저장돼, 재시작에서는 5번만 처리했다. 정지를 요청한 쪽은 실행 ID로 최종 상태를 확인한다.

### Q. 재시도한 항목은 몇 번 실패해야 스킵 한도에 잡힐까?
Batch 5.2.6의 이 Processor에서는 `retryLimit(2)`로 허용한 두 번의 시도가 모두 실패하면 한 항목을 스킵한다. 기본 예제부터 살펴보자.

[[#영수증 4건 중 2건만 저장된 이유|영수증 1~4를 처리한 잡]]에서 `skipLimit(1)`을 넘지 않았는지 보려면 의도적인 필터링과 오류로 건너뛴 항목을 나눠 센다.

| 입력 | StepExecution에 남은 결과 |
|---|---|
| `1, 4` | Writer가 두 항목 저장 (`writeCount=2`) |
| `2` | Processor가 의도적으로 제외 (`filterCount=1`) |
| `3` | 처리 오류로 제외 (`processSkipCount=1`) |

`readCount=4`와 `writeCount=2`의 차이는 두 건이지만 스킵은 한 건이다. 같은 입력으로 `.skipLimit(1)` 뒤에 아래 두 줄을 넣고 3번에서 예외가 나는 횟수를 바꿨다.

```java
.retry(IllegalArgumentException.class)
.retryLimit(2)
```

| 3번 처리 결과 | 스킵 수 | 저장한 ID |
|---|---:|---|
| 실패 → 성공 | 0 | 1, 3, 4 |
| 실패 → 실패 | 1 | 1, 4 |

두 실행 모두 Processor에 들어온 순서는 `1, 2, 3, 3, 4`였다. 재시도는 일시적 오류를 다시 처리하고, 스킵은 허용 범위에서 결함 항목을 제외한다. Reader의 스킵은 기본적으로 롤백 없이 다음 항목을 읽는다. Writer에서는 롤백 후 어느 항목이 실패했는지 식별하는 단계도 생길 수 있다.

### Q. 완료된 Step에서 건너뛴 항목이 있을 때만 검토 Step을 실행하려면?
잡의 분기 조건 `on(...)`은 직전 Step의 `ExitStatus`에 담긴 종료 코드와 비교한다. 성공 상태와 스킵 수를 확인한 `StepExecutionListener.afterStep()`에서 검토용 코드를 반환할 수 있다.

Batch 5.2.6·H2 2.5.252에서 앞의 영수증 1~4를 읽는 `step`에 리스너를 등록하고 별도 검토 Step인 `review`를 준비했다. 앞 예제의 잡을 아래와 같이 바꿔 일반 완료와 검토가 필요한 완료를 모두 처리했다.

```java
var job = new JobBuilder("importJob", repo)
    .start(step).on("COMPLETED WITH SKIPS").to(review)
    .from(step).on("COMPLETED").end()
    .end().build();
```

매번 새 저장소에서 시작하고 스킵 1건을 확인한 리스너의 반환값만 바꿨다.

| `afterStep()` 반환 | 가져오기 Step 종료 코드 | 검토 실행 |
|---|---|---:|
| `null` | `COMPLETED` | 0회 |
| 검토용 `ExitStatus` | `COMPLETED WITH SKIPS` | 1회 |

두 실행 모두 가져오기 Step과 잡의 `BatchStatus`는 `COMPLETED`였고, 영수증 테이블에는 1과 4만 남았다. 그런데 일반 완료 경로인 `.from(step).on("COMPLETED").end()` 한 줄을 빼면 첫 행의 잡은 `FAILED`가 된다. 가져오기 Step은 성공했지만 종료 코드에 맞는 다음 경로가 없었다. 이때도 이미 커밋한 1과 4는 남았다.

### Q. 워커에게 읽을 범위를 줄까, 읽은 항목을 보낼까?
영수증 ID를 서로 겹치지 않는 범위로 나눌 수 있고 읽기가 느리다면 원격 파티셔닝을 검토한다. 매니저가 각 워커에 처리 범위 같은 실행 정보를 주면 워커는 해당 범위를 직접 읽고 처리한다. 입력을 순서대로 한 곳에서만 읽을 수 있고 가공이 느리다면 원격 청킹을 검토한다. 매니저가 읽은 항목 자체를 워커에 보내므로 항목 크기와 메시지 전송 비용을 함께 본다.

### Q. `@StepScope` 리더가 있는데 파일이 열리지 않은 이유는?
Step에 전달된 프록시가 `ItemStream`을 노출해야 Step이 파일을 열 수 있다. `@StepScope`와 `@JobScope`는 해당 실행에서 대상 빈을 만들어 `jobParameters` 같은 값을 그때 해석한다. 이를 지연 바인딩(late binding)이라고 한다. 멀티스레드·파티션 작업에서는 스코프의 실행 문맥이 워커에 전달되는지 확인한다.

같은 `@StepScope` 파일 리더로 ID 1·2를 읽으며 `@Bean` 메서드의 반환 타입만 바꿨다. Step에 주입하는 타입은 둘 다 `ItemReader<Integer>`였다. Batch 5.2.6·Framework 6.2.19·H2 2.5.252에서 확인했다.

- **`ItemReader` 반환** — 프록시가 `ItemStream`을 노출하지 않아 Step은 `open()`을 호출하지 않았다. 첫 읽기가 `ReaderNotOpenException`으로 실패했고 DB에는 0행이 남았다.
- **`FlatFileItemReader` 반환** — 프록시가 `ItemStream`을 노출해 Step이 파일을 열었다. 잡은 `COMPLETED`였고 DB에는 1·2가, `ExecutionContext`에는 읽기 위치가 저장됐다.

Step은 전달받은 프록시의 `ItemStream` 타입을 보고 `open()`·`update()`·`close()`의 호출 대상으로 등록한다. 스코프 빈의 `@Bean` 반환 타입에 파일 리더의 구현 타입을 쓰면 이 계약이 드러난다.

### Q. 두 파드가 시작한 잡을 같은 인스턴스로 보는 조건은?
같은 JDBC `JobRepository`를 공유하고 같은 Job 이름과 식별 파라미터로 실행하면 두 요청은 같은 `JobInstance`를 가리킨다. 저장소는 인스턴스의 유니크 제약과 기존 실행 상태, 생성 메서드의 트랜잭션으로 동시 시작을 조정한다. Batch 5.2의 `create*` 메서드는 기본 격리 수준이 `SERIALIZABLE`이다.

실패한 인스턴스를 재시작하면 같은 `JobInstance`에 새 `JobExecution`이 생긴다. 두 실행이 서로 다른 저장소를 쓰거나 매번 현재 시각을 식별 파라미터로 넣으면 이 저장소에서 같은 인스턴스로 조정되지 않는다. 결제 요청처럼 외부로 보내는 작업의 중복은 업무 식별자로 따로 관리한다.

## 관련 개념
- [Spring Scheduling](Spring%20Scheduling.md)
- [Transactional 동작 원리](../데이터%20접근과%20트랜잭션/Transactional%20동작%20원리.md)
- [다중 데이터소스와 라우팅](../데이터%20접근%20심화/다중%20데이터소스와%20라우팅.md)
- [Spring Retry와 재시도 전략](../인프라%20연동/Spring%20Retry와%20재시도%20전략.md) — 청크가 재실행될 때 그 안의 외부 호출에도 재시도가 설정돼 있다면 실제 시도 수를 계산한다.

## 참고 자료

영수증 잡의 코드는 Spring Batch 5.2.6, 완료한 잡의 재호출과 파일 체크포인트 비교는 5.2.6·6.1.1, 빌더별 커밋 횟수는 6.1.1 기준이다.

실행·재시작 인자는 6.0.5·6.1.0에서 비교한다. 재시작할 때의 조회 변경은 6.0.6·6.1, JDBC DAO 전환은 6.1부터 다룬다.

### 청크 처리와 커밋·건너뛰기

- [Chunk Processing 5.2](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing.html) — read/process/write와 읽기 개수 기준 청크 커밋.
- [SimpleChunkProcessor 5.2.6](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/step/item/SimpleChunkProcessor.java) — 빈 입력 청크와 필터링 후 빈 출력 청크의 Writer 호출 분기.
- [Batch 6.1.1 StepBuilder](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.1/spring-batch-core/src/main/java/org/springframework/batch/core/step/builder/StepBuilder.java) · [TaskletStep](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.1/spring-batch-core/src/main/java/org/springframework/batch/core/step/tasklet/TaskletStep.java) · [ChunkOrientedStep](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.1/spring-batch-core/src/main/java/org/springframework/batch/core/step/item/ChunkOrientedStep.java) — 빌더별 청크 처리 경로와 빈 입력 시 커밋 횟수 집계.
- [Configuring Skip Logic 5.2](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing/configuring-skip.html) — 읽기·처리·쓰기의 스킵 합계와 한도 초과 시 실패.
- [StepExecution 5.2.6 소스](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/StepExecution.java) — filter·read·write·처리 단계별 skip 집계.
- [FaultTolerantStepBuilder 5.2.6](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/step/builder/FaultTolerantStepBuilder.java#L585-L602) · [FaultTolerantChunkProcessor](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/step/item/FaultTolerantChunkProcessor.java) — 재시도 한도를 시도 횟수로 전달하고 처리 실패 시 스킵을 결정하는 경로.
- [Batch 5.2 롤백](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing/controlling-rollback.html) — reader buffering과 skip 예외.

### 잡 실행과 중단·재시작 판단

- [조건부 Step 흐름 5.2](https://docs.spring.io/spring-batch/reference/5.2/step/controlling-flow.html) · [JobFlowExecutor 5.2.6](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/job/flow/JobFlowExecutor.java) · [SimpleFlow 5.2.6](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/job/flow/support/SimpleFlow.java#L215-L234) — 분기 조건에 사용하는 Step 종료 코드와 일치하는 전이가 없는 경우.
- [SimpleJobOperator 5.2.6 소스](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/SimpleJobOperator.java) — `stop` 요청이 실행을 `STOPPING`으로 표시하는 경로.
- [TaskExecutorJobLauncher 5.2.6](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/TaskExecutorJobLauncher.java) — 동기 기본 실행기와 비동기 위임 후 반환.
- [Batch 5.2.6 저장소](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/repository/support/SimpleJobRepository.java#L122-L163) · [Step 실행 판단](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/job/SimpleStepHandler.java#L213-L226) · [잡 종료 코드](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/job/AbstractJob.java#L340-L350) — 기존 잡 인스턴스의 실행 이력 확인, 식별 파라미터가 비어 있는 두 번째 실행과 `NOOP`.
- [Batch 5.2.6의 재시작 문맥](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-core/src/main/java/org/springframework/batch/core/job/SimpleStepHandler.java#L130-L145) · [6.1.1의 문맥 복원](https://github.com/spring-projects/spring-batch/blob/v6.1.1/spring-batch-core/src/main/java/org/springframework/batch/core/job/SimpleStepHandler.java#L108-L123)과 [완료 단계 재실행 조건](https://github.com/spring-projects/spring-batch/blob/v6.1.1/spring-batch-core/src/main/java/org/springframework/batch/core/job/SimpleStepHandler.java#L191-L200) — 실패한 단계에서 복원할 상태와 완료한 단계의 실행 여부.
- [TaskExecutorJobLauncher 6.1.1](https://github.com/spring-projects/spring-batch/blob/v6.1.1/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/TaskExecutorJobLauncher.java#L128-L144) — 마지막 실행이 완료됐다면 새 실행을 거부하는 조건.
- [Step 재시작 설정 — Batch 5.2](https://docs.spring.io/spring-batch/reference/5.2/step/chunk-oriented-processing/restart.html) — 완료 Step 건너뛰기와 allowStartIfComplete.

### 리더의 상태 저장과 위치 복구

- [ListItemReader 5.2.6 소스](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-infrastructure/src/main/java/org/springframework/batch/item/support/ListItemReader.java) — 일반 목록을 복사하고 `read()`할 때마다 첫 항목을 제거하는 동작.
- [항목 수 기반 Reader 5.2.6 소스](https://raw.githubusercontent.com/spring-projects/spring-batch/v5.2.6/spring-batch-infrastructure/src/main/java/org/springframework/batch/item/support/AbstractItemCountingItemStreamItemReader.java) — `ExecutionContext`에 읽기 위치를 남기고 다시 여는 조건.
- [Batch 5.2.6 스코프와 ItemStream](https://github.com/spring-projects/spring-batch/blob/v5.2.6/spring-batch-docs/modules/ROOT/pages/step/late-binding.adoc#L384-L392) — 스코프 빈의 선언 반환 타입과 리더 생명주기 콜백.
- Batch 6.1.1의 [읽기 위치 저장](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.1/spring-batch-infrastructure/src/main/java/org/springframework/batch/infrastructure/item/support/AbstractItemCountingItemStreamItemReader.java)과 [파일 위치 복구](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.1/spring-batch-infrastructure/src/main/java/org/springframework/batch/infrastructure/item/file/FlatFileItemReader.java) — `read.count` 복구와 `jumpToItem()`에서 건너뛰는 레코드.

### 저장소와 버전별 API 변경

- [Configuring a JobRepository 5.2](https://docs.spring.io/spring-batch/reference/5.2/job/configuring-repository.html) — JobRepository 메타데이터 트랜잭션과 create 격리 수준.
- [Batch 5.2 변경](https://docs.spring.io/spring-batch/reference/5.2/whatsnew.html) — Mongo와 Resourceless 저장소.
- [Batch 5 migration](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-5.0-Migration-Guide) — 빌더 factory 폐기와 API 전환.
- [Batch 6.0 변경](https://docs.spring.io/spring-batch/reference/6.0/whatsnew.html) — 저장소 구성·운영 인터페이스·새 청크 모델.
- [Batch 6.1 변경](https://docs.spring.io/spring-batch/reference/whatsnew.html) — 재시작 시 마지막 실행 조회, JDBC DAO 생성자 변경, 6.0.6 백포트 범위.

### Batch 6 실행·재시작 인자

- [Batch 6.0 Migration Guide](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide) — JobParametersIncrementer 변경과 v5 실패 인스턴스의 재시작 제한. start/run 세부 동작은 고정 소스 기준.
- [SimpleJobOperator 6.0.5](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.0.5/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/SimpleJobOperator.java) — start의 incrementer 분기와 TaskExecutorJobOperator의 호출 경로.
- [TaskExecutorJobLauncher 6.0.5](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.0.5/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/TaskExecutorJobLauncher.java) — run의 전달 파라미터 사용.
- [SimpleJobOperator 6.1.0](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.0/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/SimpleJobOperator.java) — incrementer가 있는 start와 저장된 인자를 사용하는 restart.
- [TaskExecutorJobLauncher 6.1.0](https://raw.githubusercontent.com/spring-projects/spring-batch/v6.1.0/spring-batch-core/src/main/java/org/springframework/batch/core/launch/support/TaskExecutorJobLauncher.java) — 기존 인스턴스를 찾은 뒤 전달 인자와 저장된 컨텍스트로 새 실행 생성.
