---
category: "메시지 큐/Kafka"
tags: ["messaging", "kafka", "kafka-connect", "cdc", "데이터-파이프라인"]
aliases: ["Source Connector", "Sink Connector"]
updated: 2026-12-20
---

# Kafka Connect

## 핵심 정의
Kafka Connect는 Kafka와 외부 저장소 사이에서 데이터를 옮기는 통합 프레임워크다. 방향은 **Kafka를 기준으로** 이름 붙인다. DB 변경을 토픽으로 가져오면 소스 커넥터(source connector), 토픽의 레코드를 검색 인덱스나 파일로 내보내면 싱크 커넥터(sink connector)다.

전송할 데이터를 나누는 일은 커넥터 플러그인이 맡는다. 데이터를 옮기는 실행 단위를 태스크(task)라고 한다.

## 동작 원리 / 구조

### 소스/싱크 흐름
```mermaid
---
config:
  flowchart:
    rankSpacing: 30
---
flowchart TD
    accTitle: DB 변경 로그가 Kafka를 거쳐 검색 인덱스에 반영되는 경로
    accDescr: 소스 태스크가 DB 변경 로그를 읽어 Kafka 토픽에 발행한다. 싱크 태스크는 토픽에서 레코드를 읽고 검색 인덱스에 저장한다.
    DB["DB 변경 로그"] -->|소스 태스크가 발행| K["Kafka 토픽"]
    K -->|싱크 태스크가 읽어 저장| Store["검색 인덱스"]
```

같은 변경을 Elasticsearch와 S3에 보내려면 싱크 커넥터 두 개가 각각 원본 토픽을 읽는다. [[Kafka Streams#주문 시각의 가격으로 조인하기|주문마다 당시 가격을 붙인 결과]]를 새 토픽에 남기려면 Kafka Streams 앱을 추가할 수 있다.

### 구성 요소
- **워커**(worker)는 커넥터와 태스크를 실행하는 자바 가상 머신(JVM) 프로세스다. 분산 모드에서는 여러 워커가 태스크를 나눠 맡는다.
- **커넥터**(connector)는 태스크별 설정을 만든다. `tasks.max`는 생성할 태스크 수의 상한이다.
- **컨버터**(Converter)는 Connect가 다루는 값과 Kafka에 저장할 바이트 사이를 변환한다. 형식은 JSON, Avro, Protobuf 등을 쓴다. Avro·Protobuf 컨버터와 스키마 레지스트리(schema registry)를 조합한다면 필요한 플러그인과 서비스를 별도로 준비한다.
- **단일 메시지 변환**(Single Message Transform, SMT)은 레코드 하나에서 필드를 추출하거나 값을 가리고 전송 대상을 바꾼다.

### 오프셋 관리
- **소스 커넥터**는 DB의 변경 로그나 파일에서 다시 읽을 위치를 기록한다. 단독 모드에서는 로컬 오프셋 파일을 쓴다. 분산 모드에서는 워커의 내부 토픽을 기본으로 쓰되, [[#워커와 소스 커넥터가 위치를 저장할 토픽|커넥터별 저장 토픽]]을 따로 지정할 수도 있다.
- **싱크 커넥터**는 일반 Kafka 소비자처럼 입력 토픽의 다음 읽기 위치를 `__consumer_offsets`에 커밋한다.
- 분산 모드에서는 커넥터 설정과 상태도 각각 `config.storage.topic`과 `status.storage.topic`이 가리키는 내부 토픽에 저장한다.

### 배포 모드
| 모드 | 특징 | 적합한 상황 |
|---|---|---|
| Standalone | 단일 프로세스, 소스 오프셋을 로컬 파일에 저장 | 개발·테스트, 자동 장애 전환이 필요 없는 단일 워커 작업 |
| Distributed | 여러 워커가 클러스터 구성, REST API로 커넥터 관리, 자동 태스크 재분배 | 운영 환경 |

### CDC(Change Data Capture) 패턴
변경 데이터 캡처(CDC) 커넥터인 Debezium은 MySQL의 바이너리 로그(binlog)나 PostgreSQL의 선행 기록 로그(WAL)를 읽어 변경분을 Kafka로 보낸다. 테이블을 반복 조회하는 부하를 줄이고 삭제도 포착할 수 있다. [[트랜잭셔널 아웃박스#CDC에 적용할 때의 스키마 차이|아웃박스 행을 이벤트로 변환하는 예]]

Debezium 3.3 MySQL 커넥터에는 `binlog_format=ROW`와 `binlog_row_image=FULL`이 필요하다. [[WAL과 트랜잭션 로그#^mysql-binlog-row-images|MySQL의 MINIMAL과 FULL 비교]]는 원본 binlog의 열 범위를 보여 준다. [[#CDC의 after가 항상 완전한 행은 아니다|PostgreSQL의 REPLICA IDENTITY 예]]에서는 논리 디코딩 결과와 커넥터 출력을 비교한다.

### 상태 확인과 내부 토픽의 운영 경계

Kafka 4.4에서 커넥터와 태스크의 상태는 따로 확인한다. `GET /connectors/{name}/status`로 커넥터가 `RUNNING`이어도 실패한 태스크가 있는지 본다. 재시작 API는 `includeTasks=false`가 기본이어서 커넥터만 재시작할 수 있다. 복구 뒤 각 태스크의 상태와 처리량, 소스 위치와 싱크의 결과를 확인한다.

분산 모드의 `config.storage.topic`은 단일 파티션으로 구성한다. 오프셋·상태 토픽은 여러 파티션을 쓸 수 있다. 세 토픽 모두 복제하고 컴팩션을 적용한다. 운영 클러스터를 구분할 때 그룹 ID와 내부 토픽의 소유 범위를 함께 확인한다. 내부 토픽을 삭제하면 설정이나 재개 위치를 잃을 수 있다. 재개 위치를 조정할 때는 해당 커넥터의 지원 범위와 REST 오프셋 API의 상태 조건을 확인한다.

#### 일시 정지한 커넥터의 오프셋을 바꿀 수 있는가?

Kafka 4.4.0 분산 워커에서 파일 소스 커넥터가 `A\nB\n`을 읽어 위치 4를 저장했다. 커넥터를 일시 정지하거나 중지한 뒤 `PATCH /offsets`에 같은 위치 4를 보냈다. 아래 REST 경로 앞에는 `/connectors/{name}`이 붙는다.

| `/status`로 확인한 상태 | 오프셋 API 응답 |
|---|---|
| `PAUSED`, 태스크도 일시 정지 | HTTP 400 |
| `STOPPED`, 태스크 목록이 비어 있음 | HTTP 200 |

`PUT /stop` 응답 뒤 상태가 바뀔 때까지 기다린다. 변경 뒤 `PUT /resume`을 보내고, 커넥터와 태스크가 각각 `RUNNING`인지 확인한다. 파일 소스의 위치와 출력 Kafka 레코드의 오프셋은 별개다.

#### 같은 위치에서 재개했는데 한 줄을 다시 읽는 경우

같은 4.4.0 파일 소스 예제에서 첫 줄 `A`를 UTF-8의 `가`로만 바꿨다. 두 파일 모두 저장된 위치는 4였고, `STOPPED`에서 그 위치를 다시 보내자 HTTP 200이었다. 이때 출력 토픽에는 초기 적재한 두 건이 그대로 있었다. 재개한 뒤 두 파일에 `C\n`을 추가했다.

| 첫 적재에 쓴 파일 | 파일 크기 | 재개 뒤 새로 발행된 값 |
|---|---:|---|
| `A\nB\n` | 4바이트 | `C` |
| `가\nB\n` | 6바이트 | `B`, `C` |

이 파일 소스는 줄바꿈까지 포함한 Java `char` 수를 기록하지만 재개할 때는 같은 수만큼 **바이트**를 건너뛴다. 두 파일 모두 처음에 `char` 네 개다. UTF-8에서 `가`는 3바이트다. `C\n`을 추가한 결과에서 `0A`는 줄바꿈이고 `│` 오른쪽이 재개할 때 읽는 부분이다.

```text
41 0A 42 0A │ 43 0A
EA B0 80 0A │ 42 0A 43 0A
```

첫 파일은 `C`(`43`)부터 읽었다. 둘째 파일은 첫 줄만 지나 `B`(`42`)를 한 번 더 읽었다.

**마지막 줄바꿈을 빼면 어떨까?** `FileStreamSourceTask`에 `A\nB`를 넣자 첫 `poll()`은 완성된 첫 줄 `A`만 반환하고 위치 2를 기록했다. `\nC\n`을 추가하고 위치 2에서 재개하자 `B`, `C`가 나왔다.

첫 줄을 `가`로 바꾼 `가\nB`도 위치 2를 저장했다. 여기서 두 바이트를 건너뛰면 `가`의 마지막 바이트 `80`부터 읽는다. 같은 방식으로 재개하자 `B`, `C` 앞에 깨진 문자를 나타내는 `U+FFFD`가 한 줄 더 나왔다.

#### 워커와 소스 커넥터가 위치를 저장할 토픽

Kafka 4.4의 분산 워커는 기본적으로 내부 토픽을 자동 생성한다. 다음 워커 설정으로 자동 생성을 끄면 config·offset·status 토픽과 별도로 지정한 소스 커넥터의 오프셋 토픽을 시작 전에 준비해야 한다. 이름 오타도 시작 단계에서 드러난다. 일반 소스 출력 토픽 자동 생성은 `topic.creation.enable`이 제어한다.

```properties
internal.topics.automatic.creation.enable=false
```

오프셋 토픽을 워커 공통으로 지정할 때는 `offset.storage.topic`을 쓴다. 소스 커넥터별로 지정할 때는 **복수형**인 `offsets.storage.topic`을 쓴다.

4.4 분산 모드에서 소스 커넥터가 별도 클러스터로 레코드를 보낸다면 커넥터 전용 토픽도 그 클러스터에 둔다. 배포나 이전 뒤에는 토픽 이름과 대상 클러스터, 저장된 오프셋을 함께 확인해야 예상 위치에서 재개할 수 있다.

### 읽을 수 없는 레코드 뒤의 주문은 어디까지 처리될까?

Kafka 4.4.0 브로커 한 대에 Connect 분산 워커를 연결했다. `FileStreamSinkConnector` 세 개가 같은 `orders` 파티션을 처음부터 읽었다. 커넥터마다 **새 이름과 빈 출력 파일**을 썼다. 위치 0에는 JSON으로 읽을 수 없는 `BROKEN`, 위치 1에는 정상 JSON 문자열 `"order:42"`를 넣었다. 값은 스키마 없는 `JsonConverter`로 읽었다.

세 번째 싱크에만 실패한 레코드를 격리할 토픽(Dead Letter Queue, DLQ)을 지정했다.

| 오류 처리 | 태스크와 출력 파일 | 다음 읽기 위치 · DLQ |
|---|---|---|
| 기본 `none` | `FAILED` · 출력 없음 | 커밋 없음 · DLQ 미설정 |
| `all` | `RUNNING` · `order:42` | 2 · DLQ 미설정 |
| `all` + `orders-dlq` | `RUNNING` · `order:42` | 2 · `BROKEN` 1건 격리 |

다음 읽기 위치는 `GET /connectors/{name}/offsets`에서 확인했다. 마지막 싱크는 다음 설정으로 원본 위치와 실패 단계를 헤더에 남겼다.

```properties
errors.tolerance=all
errors.deadletterqueue.topic.name=orders-dlq
errors.deadletterqueue.topic.replication.factor=1
errors.deadletterqueue.context.headers.enable=true
```

격리한 레코드에는 원본 값 `BROKEN`, 원본 위치 0, 실패 단계 `VALUE_CONVERTER`가 들어 있었다. `RUNNING`과 소비 위치만 보면 두 `all` 구성이 같다. 두 번째 싱크는 위치 2를 커밋한 뒤 중지했다가 재개해도 파일에 `order:42`가 한 줄만 남았다. **이름만 바꾼 새 싱크**로 처음부터 읽자 같은 파일에 두 줄이 됐다. 이 싱크는 기존 파일 끝에 내용을 덧붙인다.

### CDC의 after가 항상 완전한 행은 아니다

게시글 본문은 그대로 두고 우선순위만 바꿨다. PostgreSQL 19에서 16,384바이트 본문을 [[실행 계획 읽는 법#결과를 텍스트로 만드는 비용|TOAST로 행 밖에 저장]]했다. 두 테이블은 복제할 때 **변경 전 행을 식별할 정보**를 정하는 `REPLICA IDENTITY`만 다르다. Debezium 3.3.2.Final을 Kafka Connect 4.1.0 워커에서 실행해 받은 **UPDATE 이벤트의 본문**은 다음과 같다.

| 테이블 설정 | 변경 전 `before` | 변경 후 `after` |
|---|---|---|
| DEFAULT | 이전 행 없음 | 미전달 표시 |
| FULL | 본문 16,384바이트 | 같은 본문 16,384바이트 |

DEFAULT의 미전달 표시는 기본 문자열 `__debezium_unavailable_value`다. 싱크가 이것을 실제 새 값으로 UPSERT하면 저장해 둔 본문을 잃는다. 전송된 값, 실제 SQL NULL, 미전달을 구분해야 한다.

DB가 보낸 원본과 커넥터 출력도 다르다. `pgoutput`의 새 행에는 두 설정 모두 ‘변하지 않은 TOAST’ 표시만 있었다. FULL은 **이전 행**에 실제 본문을 실어 커넥터가 새 행의 값까지 복원할 수 있었다. 그만큼 로그·전송량이 늘 수 있다. DEFAULT에서 이전 상태와 합치려면 최초 상태와 이벤트 순서가 필요하다. 현재 DB를 다시 조회하면 그 사이의 새 변경을 읽을 수 있다.

## 실무 관점
- 연동할 시스템에서 필요한 방향의 커넥터를 지원하는지 확인한다. DB 변경을 읽는 소스와 DB에 쓰는 싱크는 별개다.
- 태스크 분할 방식과 파티션 수를 함께 본다. Debezium 3.3의 MySQL 소스는 한 태스크가 binlog를 읽는다. `tasks.max`만 높여도 병렬로 읽지 못한다.
- 싱크가 외부 시스템에 저장한 뒤 소비 위치를 커밋하기 전에 멈추면 같은 레코드를 다시 쓸 수 있다. 주문 42를 한 번만 생성해야 한다면 대상 저장소의 유일성 제약이나 중복 처리 방식, 커넥터의 트랜잭션 범위를 확인한다.
- `errors.tolerance=all`은 프레임워크가 처리할 수 있는 레코드 오류에 적용한다. 싱크의 [[#읽을 수 없는 레코드 뒤의 주문은 어디까지 처리될까?|변환 실패 실험]]처럼, 계속 소비하는 설정에서는 건너뛴 레코드의 DLQ 적재와 경보를 확인한다. Connect의 `errors.deadletterqueue.topic.name`은 싱크 커넥터 설정이다.
- 스키마를 배포하기 전에 [[#Q. 스키마가 변경되면 이미 운영 중인 싱크 커넥터에 어떤 영향이 있는가?|어느 쪽이 먼저 바뀌는지]] 정한다. 새 싱크가 기존 기록을 읽는 방향은 `BACKWARD`, 기존 싱크가 새 기록을 읽는 방향은 `FORWARD`다. 두 경우가 모두 필요하면 `FULL`로 검사한다.

## 심화 Q&A

### Q. 변경이 드문 DB에서 왜 WAL이 쌓일까?
PostgreSQL 19에서 한 인스턴스의 여러 DB는 같은 WAL을 쓰지만 논리 복제 슬롯은 한 DB의 변경만 보낸다. 다른 DB에 쓰기가 몰려도 캡처 대상 DB가 조용하면 소비자가 수신을 확인한 위치(`confirmed_flush_lsn`)가 오래 머무를 수 있다.

Debezium 3.3에서는 `heartbeat.interval.ms`와 `heartbeat.action.query`로 캡처 대상 DB의 테이블을 주기적으로 갱신해 확인 위치를 전진시킬 수 있다. `pgoutput`에서 게시 대상(publication)을 제한한다면 이 테이블도 포함한다.

**수신 확인 위치가 전진해도** 다시 읽기 위해 WAL을 보존해야 하는 시작 위치(`restart_lsn`)는 그대로일 수 있다. PostgreSQL 19에서 두 세션을 비교했다.

1. A는 `INSERT` 뒤 커밋을 미뤘다. B는 다른 행을 세 번 갱신하고 매번 커밋했다.
2. B의 커밋마다 체크포인트를 실행하고 `pgoutput` 슬롯에서 변경을 읽었다. 수신 확인 위치는 한 실행에서 51,560바이트, 다른 실행에서 23,608바이트 전진했다. 두 경우 모두 보존 시작 위치는 그대로였다.
3. A까지 커밋하고 후속 변경을 읽자 보존 시작 위치도 전진했다.

`max_slot_wal_keep_size`의 기본값 `-1`에는 슬롯별 보존 한도가 없다. 한도를 두면 체크포인트에서 필요한 WAL이 제거될 수 있다. `pg_wal` 여유와 슬롯의 `wal_status`·`invalidation_reason`을 확인한다. `safe_wal_size`는 한도가 없을 때도, 이미 슬롯이 유실됐을 때도 NULL이다. 슬롯이 무효화됐다면 [[#Q. 워커가 멈추면 태스크는 어디서 재개될까?|저장한 위치에서 재개할 수 있는 조건]]을 확인한다.

### Q. 폴링이 놓친 변경을 CDC로 볼 수 있을까?
현재 행만 조회하면 놓치는 **중간 상태와 삭제**를 변경 로그에서 읽을 수 있다. 발행 대상 테이블의 주문 42는 첫 조회에서 `NEW`였다. 다음 조회 전까지 이 주문이 `PAID`로 바뀌고, 다시 `CANCELLED`로 바뀐 뒤 삭제됐다. 세 변경은 각각 커밋됐다.

| 변경을 읽는 경로 | 두 조회 사이의 기록 |
|---|---|
| 현재 행을 주기적으로 조회 | 다음 조회에서 행이 없다. 없어지기 전의 두 상태는 알 수 없다. |
| 미리 시작한 PostgreSQL 19 논리 디코딩 | `UPDATE(PAID) → UPDATE(CANCELLED) → DELETE` 순으로 남는다. |

이 결과는 원본의 한 변경 스트림에서 본 순서다. 캡처 전에 사라진 행이나 서로 다른 출력 파티션의 처리 완료 순서까지 복원할 수는 없다. 초기 스냅샷의 부하와 재개에 필요한 로그 보존량도 확인한다.

### Q. 워커가 멈추면 태스크는 어디서 재개될까?
소스 태스크는 커넥터의 복구 규칙에 따라 저장한 위치를 해석하고, 싱크 태스크는 그룹의 마지막 커밋 위치가 유효하면 거기서 다시 읽는다. 분산 모드에서는 Connect가 장애를 감지한 뒤 남은 워커에 커넥터와 태스크를 재분배한다. [[#읽을 수 없는 레코드 뒤의 주문은 어디까지 처리될까?|새 이름으로 시작할 때와의 차이]]

Debezium 3.3에서 초기 스냅샷 완료를 기록하기 전에 멈췄다면 `snapshot.mode=initial`에서 스냅샷을 다시 시작한다. 완료를 기록한 뒤 스트리밍을 재개하려면 해당 오프셋의 원본 로그가 필요하다. MySQL은 로그의 행 이미지를 해석할 내부 스키마 이력도 필요하다. [[트랜잭셔널 아웃박스#Q. Debezium 재시작 후 어디서 이어 읽을까?|원본 로그 유실 뒤 재스냅샷으로 읽을 수 있는 아웃박스 행]]도 확인한다.

### Q. 하나의 소스 레코드가 중복 적재되는 상황은 왜 발생하고 어떻게 줄이는가?
소스가 Kafka에 쓰고 재개 위치를 저장하기 전에 멈추면 같은 구간을 다시 읽을 수 있다. 주문 키 `42`만으로 중복을 걸러 내면 결제 다음에 온 취소까지 빠진다. [[멱등성과 메시지 순서 보장#Q. 멱등 키를 어느 범위(scope)로 잡아야 하는지 판단 기준은?|주문 안에서 서로 다른 이벤트를 구분]]한다.

Kafka 3.3에 도입된 소스의 정확히 한 번 처리(exactly-once semantics, EOS)는 Kafka 출력과 소스 오프셋을 같은 트랜잭션으로 기록하고 이전 태스크의 쓰기를 차단한다. 외부 DB에 쓰는 단계는 이 경계 밖이다. 이 기능은 EOS를 지원하는 커넥터를 분산 모드에서 쓸 때 동작한다. 기존 클러스터에서는 먼저 모든 워커의 `exactly.once.source.support`를 `preparing`으로 바꾼 뒤 `enabled`로 올린다.

### Q. Connect 대신 직접 연동할 때는?
복잡한 업무 규칙이나 자체 배치·재시도 정책이 필요하면 별도 애플리케이션이나 Streams에서 처리한다. 검증된 커넥터가 있고 레코드별 변환을 SMT로 끝낼 수 있으면 Connect를 쓴다. 커넥터가 없는 시스템에서는 직접 연동할지 Connect 플러그인을 개발할지 정한다.

### Q. 스키마가 변경되면 이미 운영 중인 싱크 커넥터에 어떤 영향이 있는가?
기존 싱크가 **이전 읽기 스키마로 새 데이터**를 읽을 수 있어야 한다. 스키마 레지스트리의 `BACKWARD`가 검사하는 방향은 반대다.

Apache Avro Java 1.12.2에서 주문 `Order`의 v1은 정수 `id`와 기본값이 없는 문자열 `status`를 요구한다. v2는 `status`를 없앴다. 두 버전으로 주문 42를 직렬화하고 읽기 스키마를 바꿔 보았다.

| 쓴 쪽 → 읽는 쪽 | 싱크가 받은 값 |
|---|---|
| v1 → v2 | `id=42`. `PAID`는 무시 |
| v2 → v1 | `status`가 없어 읽기 실패 |
| v2 → 기본값을 둔 v1 | `id=42`, `status=NEW` |

첫 행은 `BACKWARD`, 둘째 행은 `FORWARD` 방향이다. 마지막 행의 `NEW`는 읽는 쪽에서 채운 값이다. 주문이 실제로 그 상태였다는 근거가 없다. 배포 전에 필요한 방향의 호환성, 기존 싱크가 기대하는 필드, 대상 DB에 쓸 값까지 검증한다.

호환성 검사를 통과한 뒤에도 기존 행을 싱크에 채울 방법을 확인한다. PostgreSQL 19의 주문 42는 열을 추가하자 원본에서 `NEW`로 읽혔고, `pgoutput`의 행 변경은 명시적으로 UPDATE했을 때 나왔다. [[데이터베이스 마이그레이션 도구#열 기본값 추가와 CDC 백필|주문 42의 원본 조회와 변경 메시지]]

## 관련 개념
- [VACUUM과 오토바큠](../../데이터베이스/운영/VACUUM과%20오토바큠.md) — PostgreSQL 복제 슬롯이 오래된 행의 정리를 막는 조건과 변경 로그를 남기는 조건은 다르다.
- [Kafka Streams](Kafka%20Streams.md)
- [Kafka 아키텍처](Kafka%20아키텍처.md)
- [트랜잭셔널 아웃박스](../이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md)
- [오프셋 관리와 정확히 한 번 처리](오프셋%20관리와%20정확히%20한%20번%20처리.md)

## 참고 자료

### 워커·오프셋과 내부 토픽

- [Apache Kafka Connect User Guide](https://kafka.apache.org/44/kafka-connect/user-guide/) · [REST API](https://kafka.apache.org/44/kafka-connect/user-guide/#rest-api) · [오류 보고](https://kafka.apache.org/44/kafka-connect/user-guide/#error-reporting-in-connect) — Kafka 4.4 워커·내부 토픽·소스 EOS, 상태 조회·재시작·오프셋 변경 조건과 싱크 DLQ.
- [Kafka 4.4.0 파일 소스 재개](https://github.com/apache/kafka/blob/4.4.0/connect/file/src/main/java/org/apache/kafka/connect/file/FileStreamSourceTask.java#L93-L116) · [파일 위치 증가](https://github.com/apache/kafka/blob/4.4.0/connect/file/src/main/java/org/apache/kafka/connect/file/FileStreamSourceTask.java#L191-L214) — 바이트 건너뛰기, 줄 경계 탐색과 문자 단위 위치 계산.
- [Kafka 4.4.0 FileStreamSinkTask](https://github.com/apache/kafka/blob/4.4.0/connect/file/src/main/java/org/apache/kafka/connect/file/FileStreamSinkTask.java#L62-L76) — 파일을 열 때 기존 출력 뒤에 이어 쓰는 옵션.
- [Kafka 4.4 Connect Configs](https://kafka.apache.org/44/configuration/kafka-connect-configs/) — `exactly.once.source.support` 전환, 내부·소스 출력 토픽 자동 생성 설정과 오프셋 토픽 범위.
- [Kafka 4.4 Upgrade Guide](https://kafka.apache.org/44/getting-started/upgrade/#notable-changes-in-440) — 내부 토픽 자동 생성 비활성화와 사전 생성 요구.

### 변경 캡처와 WAL 보존

- [PostgreSQL 19 Logical Decoding Concepts](https://www.postgresql.org/docs/19/logicaldecoding-explanation.html) · [논리 복제 메시지 형식](https://www.postgresql.org/docs/19/protocol-logicalrep-message-formats.html) — WAL에서 만든 변경 스트림과 `pgoutput`의 UPDATE·DELETE 표현.
- [Debezium 3.3 PostgreSQL Connector](https://debezium.io/documentation/reference/3.3/connectors/postgresql.html#postgresql-snapshots) · [TOAST 열](https://debezium.io/documentation/reference/3.3/connectors/postgresql.html#postgresql-toasted-values) · [WAL 보존](https://debezium.io/documentation/reference/3.3/connectors/postgresql.html#postgresql-wal-disk-space) — 초기 스냅샷 재시작, 변경되지 않은 열의 대체 값, 변경이 드문 DB의 heartbeat와 publication.
- [PostgreSQL 19 Replication Slots](https://www.postgresql.org/docs/19/view-pg-replication-slots.html) — 소비 확인과 WAL 보존 위치, `wal_status`·`safe_wal_size` 및 무효화 사유.
- [PostgreSQL 19 Replication Settings](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-MAX-SLOT-WAL-KEEP-SIZE) — 체크포인트 기준 슬롯 WAL 보존 한도와 기본값.

### MySQL 수집과 스냅샷 재개

- [Debezium 3.3 MySQL `tasks.max`](https://debezium.io/documentation/reference/3.3/connectors/mysql.html#mysql-property-tasks-max) — binlog를 읽는 단일 태스크와 설정의 한계.
- [Debezium 3.3 MySQL: Enabling the binlog](https://debezium.io/documentation/reference/3.3/connectors/mysql.html#enable-mysql-binlog) — binlog 활성화와 ROW·FULL 설정.
- [Debezium 3.3 MySQL snapshots](https://debezium.io/documentation/reference/3.3/connectors/mysql.html#mysql-snapshots) — 초기 스냅샷 완료 전 중단·재시작과 로그 재개 조건.
- [Debezium 3.3.2.Final InitialSnapshotter](https://github.com/debezium/debezium/blob/v3.3.2.Final/debezium-core/src/main/java/io/debezium/snapshot/mode/InitialSnapshotter.java#L32-L35) — 오프셋이 있어도 `snapshotInProgress`가 참이면 데이터 스냅샷을 시작하는 조건.

### Avro 스키마 변경

- [Apache Avro 1.12 명세](https://avro.apache.org/docs/1.12.0/specification/#schema-resolution) · [Java 1.12.2 호환성 검사](https://github.com/apache/avro/blob/release-1.12.2/lang/java/avro/src/main/java/org/apache/avro/SchemaCompatibility.java#L402-L418) — 쓰기 스키마에 없는 필드와 읽기 기본값.
- [Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) — Confluent Schema Registry, Avro 호환성 방향과 형식별 차이.
