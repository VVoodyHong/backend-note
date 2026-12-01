---
category: "메시지 큐/Kafka"
tags: ["messaging", "kafka", "kafka-connect", "cdc", "데이터-파이프라인"]
updated: 2026-12-01
---

# Kafka Connect

## 핵심 정의
Kafka Connect는 Kafka와 외부 저장소 사이에서 데이터를 옮기는 통합 프레임워크다. 방향은 **Kafka를 기준으로** 이름 붙인다. DB 변경을 토픽으로 가져오면 소스 커넥터(source connector), 토픽의 레코드를 검색 인덱스나 파일로 내보내면 싱크 커넥터(sink connector)다.

연동 방식은 커넥터 플러그인과 설정으로 정의한다. 분산 모드에서는 여러 워커(worker) 프로세스가 실제 전송 단위인 태스크(task)를 나누어 실행하고, 워커 구성이 바뀌면 다시 배정한다.

## 동작 원리 / 구조

### 소스/싱크 흐름
```mermaid
flowchart TD
    accTitle: DB 변경 로그가 Kafka를 거쳐 검색 인덱스에 반영되는 경로
    accDescr: 소스 태스크가 DB 변경 로그를 읽어 토픽에 발행한다. 싱크 태스크는 토픽에서 레코드를 읽고 검색 인덱스에 저장한다.
    DB["DB 변경 로그"] --> Source["소스 태스크"]
    Source -->|발행| K["Kafka 토픽"]
    K -->|소비| Sink["싱크 태스크"]
    Sink --> Store["검색 인덱스에 저장"]
```

예를 들어 같은 DB 변경 레코드를 Elasticsearch와 S3에 보내려면 두 sink 커넥터가 각각 원본 토픽을 읽는다. Streams 앱을 별도로 추가하면 같은 입력을 가공해 출력 토픽을 만들 수 있다.

### 구성 요소
- **Worker**: Connect 클러스터를 구성하는 JVM 프로세스. 분산 모드에서는 워커들이 그룹 코디네이터를 통해 커넥터/태스크를 나눠 실행한다.
- **Connector**: 커넥터 생명주기와 작업 분할을 관리하고 태스크 설정을 생성하는 플러그인 단위. 레코드 이동의 주된 실행 단위는 Task다.
- **Task**: 커넥터가 나눈 실제 작업 단위. 병렬 처리의 기본 단위이며, `tasks.max`로 최대 태스크 수를 제한한다.
- **Converter**: 메시지를 Kafka에 쓰거나 읽을 때 직렬화/역직렬화 형식(JSON, Avro, Protobuf 등)을 지정한다. 스키마 레지스트리(schema registry)와 조합해 스키마 진화(schema evolution)를 관리하는 경우가 많다. Avro/Protobuf Converter와 Schema Registry는 별도 공급자의 플러그인·서비스이며 Apache Kafka에 모두 내장된 것은 아니다.
- **SMT(Single Message Transform)**: 커넥터를 거치는 개별 메시지를 필드 추출, 마스킹, 라우팅 등으로 가볍게 변형하는 인라인 처리 단계.

### 오프셋 관리
- **소스 커넥터**: 외부 시스템에서 어디까지 읽었는지(예: DB의 마지막 timestamp/PK, 파일의 마지막 오프셋)를 분산 모드에서는 `offset.storage.topic`으로 지정한 내부 토픽(예: `connect-offsets`)에 기록하고, 단독 모드에서는 로컬 오프셋 파일을 사용한다.
- **싱크 커넥터**: 일반 Kafka 컨슈머와 동일하게 `__consumer_offsets`에 커밋한다.
- 커넥터 설정, 상태(status)도 분산 모드에서 `config.storage.topic`, `status.storage.topic`으로 지정한 내부 토픽에 저장되어, 워커가 죽어도 다른 워커가 이어받을 수 있다.

### 배포 모드
| 모드 | 특징 | 적합한 상황 |
|---|---|---|
| Standalone | 단일 프로세스, 소스 오프셋을 로컬 파일에 저장 | 개발·테스트, 자동 장애 전환이 필요 없는 단일 워커 작업 |
| Distributed | 여러 워커가 클러스터 구성, REST API로 커넥터 관리, 자동 태스크 재분배 | 운영 환경 |

### CDC(Change Data Capture) 패턴
가장 흔한 사용 사례는 Debezium 같은 CDC 커넥터로 DB의 트랜잭션 로그(binlog, WAL)를 읽어 변경분을 Kafka 토픽으로 스트리밍하는 것이다. 테이블을 반복 조회하는 부하를 줄이고 삭제(delete)까지 캡처할 수 있어, [[트랜잭셔널 아웃박스]] 패턴의 구현 수단으로도 자주 쓰인다(아웃박스 테이블을 CDC로 읽어 이벤트 발행).

### 상태 확인과 내부 토픽의 운영 경계

Kafka 4.3에서 커넥터 인스턴스와 실제 데이터를 처리하는 태스크의 상태는 별도다. REST 접속 성공이나 connector의 RUNNING만으로 정상 적재를 판단하지 않는다. `GET /connectors/{name}/status`에서 모든 태스크 상태·오류를 보고 처리량·소스 위치·싱크 반영도 확인한다. 재시작 API의 `includeTasks` 기본값은 false이므로 커넥터만 재시작하고 실패한 태스크까지 재시작했다고 오해하지 않는다.

분산 모드의 내부 토픽은 임시 캐시가 아니다. `config.storage.topic`은 단일 파티션·복제·컴팩션을 사용하고, offset/status 토픽도 복제·컴팩션을 적용하되 여러 파티션을 사용할 수 있다. 개발용 설정을 복사할 때 클러스터 식별자와 내부 토픽 소유 범위를 함께 확인한다. 단순 장애 복구 목적으로 내부 토픽을 삭제하면 커넥터 설정이나 재개 위치를 잃을 수 있다. 오프셋을 의도적으로 수정할 때는 커넥터를 STOPPED로 전환하고 대상 커넥터의 지원 범위를 확인해 REST 오프셋 관리 API를 사용한다.

Kafka 4.4.0의 분산 워커에서 파일 소스 커넥터가 `A\nB\n`을 읽어 위치 4를 저장했다. REST 명령을 보낸 뒤 `/status`를 읽으면서, `PATCH /offsets`에 같은 위치 4를 보낼 때 상태별 응답을 비교했다.

| `/status`로 확인한 상태 | 오프셋 API 응답 |
|---|---|
| `PAUSED`, 태스크도 일시 정지 | HTTP 400 |
| `STOPPED`, 태스크 목록이 비어 있음 | HTTP 200 |

`PUT /stop` 응답 뒤 상태가 바뀔 때까지 기다린다. 변경 뒤 `PUT /resume`을 보내고, 커넥터와 태스크가 각각 `RUNNING`인지 확인한다. 파일 소스의 위치 4는 파일 바이트 위치이며 출력 Kafka 레코드의 오프셋은 별도로 확인한다.

Kafka 4.4의 분산 워커는 기본적으로 내부 토픽을 자동 생성한다. 다음 워커 설정으로 자동 생성을 끄면 config·offset·status 토픽과 별도로 지정한 소스 커넥터의 오프셋 토픽을 시작 전에 준비해야 한다. 이름 오타도 시작 단계에서 드러난다. 일반 소스 출력 토픽 자동 생성은 `topic.creation.enable`이 제어한다.

```properties
internal.topics.automatic.creation.enable=false
```

워커에 공통으로 지정하는 키는 `offset.storage.topic`, 소스 커넥터별로 지정하는 키는 `offsets.storage.topic`이다. 4.4 분산 모드에서 커넥터가 별도 프로듀서 클러스터를 사용하면 해당 커넥터의 개별 토픽도 그 대상 클러스터에 놓인다. 커넥터 배포·이전 후 예상 오프셋에서 재개하려면 토픽 이름뿐 아니라 대상 클러스터와 저장된 오프셋을 확인한다.

### CDC의 after가 항상 완전한 행은 아니다

게시글 본문은 그대로 두고 우선순위만 바꿨다. PostgreSQL 19에서 16,384바이트 본문을 TOAST로 외부 저장하고, 같은 두 테이블에서 `REPLICA IDENTITY`만 바꿨다. Debezium 3.3.2.Final을 Kafka Connect 4.1.0 워커에서 실행해 받은 **UPDATE 이벤트의 본문**은 다음과 같다.

| 테이블 설정 | 변경 전 `before` | 변경 후 `after` |
|---|---|---|
| DEFAULT | 이전 행 없음 | 미전달 표시 |
| FULL | 본문 16,384바이트 | 같은 본문 16,384바이트 |

DEFAULT의 미전달 표시는 기본 문자열 `__debezium_unavailable_value`다. 싱크가 이것을 실제 새 값으로 UPSERT하면 저장해 둔 본문을 잃는다. 전송된 값, 실제 SQL NULL, 미전달을 구분해야 한다.

DB가 보낸 원본과 커넥터 출력도 다르다. `pgoutput`의 새 행에는 두 설정 모두 ‘변하지 않은 TOAST’ 표시만 있었다. FULL은 **이전 행**에 실제 본문을 실어 커넥터가 새 행의 값까지 복원할 수 있었다. 그만큼 로그·전송량이 늘 수 있다. DEFAULT에서 이전 상태와 합치려면 최초 상태와 이벤트 순서가 필요하다. 현재 DB를 다시 조회하면 그 사이의 새 변경을 읽을 수 있다.

## 실무 관점
- 표준 CDC·파일 적재·검색 색인이라면 먼저 대상 시스템에 쓸 커넥터(예: Debezium)가 있는지 확인한다.
- `tasks.max`를 늘려도 실제 병렬도는 소스 시스템의 특성(예: 테이블 파티션 수, 파일 개수)이나 대상 토픽 파티션 수에 의해 제한될 수 있다. 커넥터별 태스크 분할 로직을 확인한다. 예를 들어 Debezium MySQL 커넥터는 단일 태스크로 binlog를 읽으므로 `tasks.max` 증설만으로 병렬화되지 않는다.
- 싱크 커넥터는 일반 컨슈머와 같은 순서·전달 보장 특성을 가진다. 멱등한 쓰기(upsert)를 지원하지 않는 외부 시스템에 at-least-once로 쓰면 중복이 발생할 수 있으므로, 대상 시스템의 유니크 키 제약이나 커넥터의 exactly-once 지원 여부(예: 일부 커넥터의 트랜잭션 지원)를 확인한다.
- SMT는 가볍게 값 변환/필터링하는 용도로만 쓰고, 복잡한 비즈니스 로직을 SMT 체인으로 구현하면 디버깅과 테스트가 어려워진다. 복잡한 변환이 필요하면 [[Kafka Streams]]나 별도 컨슈머/프로듀서 애플리케이션으로 분리하는 것이 낫다.
- 기본 `errors.tolerance=none`에서는 허용되지 않은 변환 오류로 태스크가 실패할 수 있다. `errors.tolerance=all`은 프레임워크가 처리 가능한 레코드 오류를 건너뛰는 정책이며 모든 커넥터 장애를 무시하지 않는다. 표준 DLQ는 싱크 커넥터에 적용된다. 소스에도 동일하게 적용된다고 가정하지 말고 누락 허용 여부·DLQ 적재·경보를 함께 설계한다.
- 스키마 레지스트리를 쓰는 경우 스키마 호환성 모드(backward/forward/full)를 사전에 정해두지 않으면, 소스 스키마 변경이 싱크 쪽 컨슈머/커넥터를 예고 없이 깨뜨릴 수 있다.

## 심화 Q&A

### Q. PostgreSQL CDC에서 변경 이벤트가 드문데 WAL이 크게 늘어나는 이유는?
A. PostgreSQL 18에서 WAL은 클러스터 전체가 공유하고 논리 슬롯은 특정 DB에 연결된다. 같은 인스턴스의 다른 DB에 쓰기가 집중되고 캡처 대상 DB는 조용하면 슬롯의 확인 지점이 오래 머무를 수 있다. Debezium 3.3은 `heartbeat.interval.ms`와 `heartbeat.action.query`로 캡처 대상 DB의 heartbeat 테이블을 주기적으로 갱신할 수 있다. `pgoutput`에서 제한된 publication을 쓰면 해당 테이블을 publication에 포함한다.

슬롯의 `confirmed_flush_lsn`은 소비자가 확인한 위치이고 `restart_lsn`은 다시 읽기 위해 보존해야 할 가장 오래된 WAL 위치다. PostgreSQL 19에서 한 세션은 INSERT 뒤 커밋을 미루고, 다른 세션은 별개 행을 세 번 갱신·커밋했다. 각 갱신 뒤 체크포인트를 실행하고 `pgoutput` 슬롯의 변경을 읽자, 이 실행에서 확인 위치는 51,560바이트 전진했지만 보존 시작 위치는 그대로였다. 첫 세션까지 커밋하고 후속 변경을 소비하자 보존 시작 위치도 전진했다.

`max_slot_wal_keep_size`의 기본값 `-1`에는 슬롯별 보존 한도가 없다. 한도를 두면 체크포인트에서 필요한 WAL이 제거될 수 있다. `pg_wal` 여유와 슬롯의 `wal_status`·`invalidation_reason`을 확인한다. `safe_wal_size`는 한도가 없을 때도, 이미 슬롯이 유실됐을 때도 NULL이다. 무효화 후 새 스냅샷으로 복원 가능한 범위는 [[트랜잭셔널 아웃박스#Q. CDC 기반 아웃박스에서 Debezium이 일정 시간 다운됐다가 복구되면 어떤 일이 생기는가?|아웃박스 원본 행의 보존 여부]]에 달려 있다.

### Q. CDC 기반 소스 커넥터가 DB 폴링 방식보다 유리한 이유는 구체적으로 무엇인가?
첫 조회에서 주문 42는 `NEW`였다. 다음 조회 전까지 이 주문이 `PAID`로 바뀌고, 다시 `CANCELLED`로 바뀐 뒤 삭제됐다. 세 변경은 각각 커밋됐다.

| 변경을 읽는 경로 | 두 조회 사이에서 복구할 수 있는 정보 |
|---|---|
| 현재 행을 주기적으로 조회 | 다음 조회에서 행이 없다. 없어지기 전의 두 상태는 알 수 없다. |
| 미리 시작한 PostgreSQL 19 논리 디코딩 | 발행 대상 테이블에 대해 `UPDATE(PAID) → UPDATE(CANCELLED) → DELETE`가 순서대로 나온다. |

삭제나 과거 상태 전이가 필요하면 어떤 변경을 수집할지 먼저 정한다. 논리 디코딩은 원본의 한 변경 스트림을 읽는다. 캡처를 시작하기 전에 이미 사라진 행이나 서로 다른 출력 파티션의 처리 완료 순서는 이 기록만으로 복원할 수 없다. CDC를 운영할 때는 초기 스냅샷 부하와 재개에 필요한 로그 보존량도 잡는다.

### Q. 분산 모드에서 워커가 죽으면 그 워커가 실행 중이던 태스크는 어떻게 되는가?
A. Connect 클러스터도 컨슈머 그룹과 유사한 리밸런스 메커니즘을 사용한다. 워커 장애가 감지되면 그룹 코디네이터가 나머지 워커들에게 해당 워커가 담당하던 커넥터/태스크를 재분배한다. 소스 태스크는 저장된 소스 오프셋을 각 커넥터의 복구 규칙에 따라 해석하고, 싱크 태스크는 마지막 커밋된 컨슈머 오프셋부터 처리한다. 예를 들어 Debezium 3.3의 기본 `snapshot.mode=initial`에서 초기 스냅샷의 완료가 오프셋에 기록되기 전에 장애·리밸런스가 발생하면, 마지막으로 읽은 행 다음부터 잇지 않고 새 스냅샷을 시작한다. 초기 스냅샷 이후 로그 스트리밍의 재개도 필요한 로그·스키마 이력 보존이 전제다.

### Q. 하나의 소스 레코드가 중복 적재되는 상황은 왜 발생하고 어떻게 줄이는가?
A. 소스 커넥터가 외부 데이터를 읽어 Kafka에 쓴 뒤, 오프셋을 커밋하기 전에 워커가 죽으면 재시작 시 같은 구간을 다시 읽어 중복 레코드가 생길 수 있다. at-least-once 경로에서는 다운스트림 멱등성(유니크 키, upsert)이 필요하다. Kafka 3.3에서 추가된 소스 EOS는 분산 모드, 지원 커넥터, 워커의 `exactly.once.source.support=enabled`가 필요하다. 소스 오프셋과 Kafka 출력을 같은 트랜잭션으로 기록하고 이전 태스크를 fencing하지만 외부 DB 쓰기까지 포함하지 않는다. 기존 클러스터는 모든 워커를 `preparing`으로 전환한 뒤 `enabled`로 올리는 절차가 필요하다.

### Q. Kafka Connect와 자체 구현 프로듀서/컨슈머 중 무엇을 선택해야 하는가?
A. 검증된 커넥터가 있고 레코드별 변환을 SMT로 끝낼 수 있으면 Connect를 쓴다. 복잡한 업무 규칙, 자체 배치나 재시도 정책이 필요하면 별도 애플리케이션이나 Streams에서 처리한다. 커넥터가 없는 시스템에서는 직접 연동할지 Connect 플러그인을 개발할지 정한다.

### Q. 스키마가 변경되면 이미 운영 중인 싱크 커넥터에 어떤 영향이 있는가?
A. Converter가 스키마 레지스트리를 사용하는 경우, 호환성 모드에 따라 결과가 다르다. BACKWARD는 새 리더 스키마가 이전 스키마의 데이터를 읽을 수 있다는 방향이다. Avro의 기본값 있는 필드 추가·필드 제거는 backward 호환일 수 있지만, 기존 컨슈머가 새 데이터를 읽는 forward 호환까지 뜻하지 않는다. 형식별 규칙과 컨슈머 배포 순서, 대상 DB 스키마를 함께 검증해야 한다. 비호환 스키마는 Registry 등록 단계에서 거부되거나 소비 시 오류가 날 수 있다. 스키마 변경 전에 호환성 검사를 CI에 포함시키는 것이 일반적인 방어책이다.

## 관련 개념
- [VACUUM과 오토바큠](../../데이터베이스/운영/VACUUM과%20오토바큠.md)
- [Kafka Streams](Kafka%20Streams.md)
- [Kafka 아키텍처](Kafka%20아키텍처.md)
- [트랜잭셔널 아웃박스](../이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md)
- [오프셋 관리와 정확히 한 번 처리](오프셋%20관리와%20정확히%20한%20번%20처리.md)

## 참고 자료

- [PostgreSQL 19 Logical Decoding Concepts](https://www.postgresql.org/docs/19/logicaldecoding-explanation.html) · [논리 복제 메시지 형식](https://www.postgresql.org/docs/19/protocol-logicalrep-message-formats.html) — WAL에서 만든 변경 스트림과 `pgoutput`의 UPDATE·DELETE 표현.
- [Apache Kafka Connect User Guide](https://kafka.apache.org/44/kafka-connect/user-guide/) — Kafka 4.4 워커·내부 토픽·오류 처리·소스 EOS와 REST API의 일시정지·중지·오프셋 변경 조건.
- [Connect Worker Configs](https://kafka.apache.org/43/generated/connect_config.html) — Kafka 4.3, exactly.once.source.support 기본값과 전환.
- [Kafka 4.4 Connect Configs](https://kafka.apache.org/44/configuration/kafka-connect-configs/) — 내부·소스 출력 토픽 자동 생성 설정과 워커·커넥터별 오프셋 토픽 범위.
- [Kafka 4.4 Upgrade Guide](https://kafka.apache.org/44/getting-started/upgrade/) — 내부 토픽 자동 생성 비활성화와 사전 생성 요구.
- [Debezium MySQL Connector](https://debezium.io/documentation/reference/stable/connectors/mysql.html) — stable 문서: 스냅샷·binlog·단일 태스크 범위.
- [Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) — Confluent Schema Registry, Avro 호환성 방향과 형식별 차이.
- [Debezium 3.3 PostgreSQL Connector](https://debezium.io/documentation/reference/3.3/connectors/postgresql.html) — TOAST와 placeholder, 초기 스냅샷 재시작, WAL 진행과 저빈도 DB의 heartbeat·publication.
- [Debezium 3.3 MySQL snapshots](https://debezium.io/documentation/reference/3.3/connectors/mysql.html#mysql-snapshots) — 초기 스냅샷 완료 전 중단·재시작과 로그 재개 조건.
- [PostgreSQL 19 Replication Slots](https://www.postgresql.org/docs/19/view-pg-replication-slots.html) — 소비 확인과 WAL 보존 위치, `wal_status`·`safe_wal_size` 및 무효화 사유.
- [PostgreSQL 18 Replication Settings](https://www.postgresql.org/docs/18/runtime-config-replication.html#GUC-MAX-SLOT-WAL-KEEP-SIZE) — 체크포인트 기준 슬롯 WAL 보존 한도와 기본값.
- [InitialSnapshotter — v3.3.2.Final](https://github.com/debezium/debezium/blob/v3.3.2.Final/debezium-core/src/main/java/io/debezium/snapshot/mode/InitialSnapshotter.java) — offset이 있어도 snapshotInProgress이면 데이터 스냅샷을 수행하는 판단.
