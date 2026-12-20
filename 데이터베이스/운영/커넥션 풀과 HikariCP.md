---
category: "데이터베이스/운영"
tags: ["database", "connection-pool", "hikaricp", "spring-boot", "jdbc"]
aliases: ["HikariCP", "Connection Pool"]
updated: 2026-12-20
---

# 커넥션 풀과 HikariCP

## 핵심 정의

커넥션 풀(connection pool)은 이미 열어 둔 데이터베이스 연결을 재사용한다. 앱은 필요한 순간에 풀에서 연결을 빌려 SQL을 실행하고, 사용을 마치면 연결을 반납한다. 기존 연결을 재사용하면 TCP 연결, 인증, 세션 초기화를 요청마다 반복할 필요가 줄어든다.

자바 애플리케이션은 JDBC API로 DB 연결을 얻고 SQL을 실행한다. HikariCP는 이 연결의 대여·반납과 수명을 관리하는 풀이다. Spring Boot 4.2의 JDBC·JPA starter는 HikariCP를 가져오며, 자동 구성은 클래스패스에 HikariCP가 있으면 이를 우선한다.

## 동작 원리 / 구조

### 요청-반납 흐름

```mermaid
---
config:
  sequence:
    width: 52
    messageMargin: 20
    mirrorActors: false
---
sequenceDiagram
    accTitle: 풀이 연결을 빌려주거나 제한 시간 안에 확보하지 못한 경우
    accDescr: 연결을 얻은 스레드는 SQL을 실행하고 close로 풀에 반납한다. 풀이 찬 채 connectionTimeout이 지나면 스레드는 예외를 받고 그 요청의 SQL은 DB에 도달하지 않는다.
    participant A as 스레드
    participant P as 풀
    participant D as DB
    A->>P: getConnection()
    alt 기한 안에 연결 확보
        P-->>A: 연결 프록시
        A->>D: SQL 실행
        A->>P: close()로 반납
    else 연결 없이 기한 경과
        P-->>A: 대여 실패 예외
    end
```

대기 시간을 잴 때는 `getConnection()`을 호출한 시점과 실제로 연결을 받은 시점을 구분한다. HikariCP가 `connectionTimeout`까지 연결을 확보하지 못하면 `SQLTransientConnectionException`을 던진다. 이 요청의 SQL은 실행되지 않는다. [[#Q. 풀이 모두 active인데 DB에서는 실행 중인 SQL이 0개일 수 있는가?|DB가 한가해도 앞선 요청이 연결을 반납하지 않으면]] 대여 단계에서 지연된다.

앱이 `Connection.close()`를 호출하면 HikariCP의 프록시가 연결을 풀에 돌려보낸다. 보통 물리 연결은 재사용하고, 수명이 지났거나 오류로 폐기 대상이 되면 닫는다. JDBC를 직접 사용한다면 `try-with-resources`로 연결과 문장을 닫는다. Spring이나 JPA가 빌린 연결은 프레임워크의 반납 시점을 확인한다.

#### 트랜잭션 중 첫 SQL까지 연결 대여를 미루는 경우

Spring Boot 4.2.0과 HikariCP 7.1.0에서 H2의 `SELECT 1`을 한 번 실행해 풀을 준비했다. 그 뒤 `DataSourceTransactionManager`로 트랜잭션을 시작했다. SQL을 실행하지 않은 경우와 `SELECT 1` 한 번을 실행한 경우, 풀에서 대여 중인 연결 수를 확인했다.

| 데이터소스 구성 | SQL 없는 트랜잭션 | 첫 SQL 실행 전 → 후 |
|---|---:|---:|
| Boot 자동 구성 | 1 | 1 → 1 |
| Boot 자동 구성 + 지연 획득 | 0 | 0 → 1 |
| 직접 선언한 빈 + 지연 획득 설정 | 1 | 1 → 1 |

자동 구성에서 `spring.datasource.connection-fetch=lazy`를 설정하면 Boot가 풀 앞에 `LazyConnectionDataSourceProxy`를 둔다. `dataSource` 빈을 직접 등록하면 Boot가 풀을 자동으로 구성하지 않는다. 이 경우에는 같은 설정을 넣어도 프록시가 붙지 않았다. 세 구성 모두 트랜잭션 종료 뒤 대여 중인 연결은 0개였다. 앱에서 연결을 빌리지 않고 있어도 풀은 유휴 연결을 유지할 수 있다.

### 핵심 파라미터

HikariCP 7.1.0에서 JDBC 주소만 지정하고 설정을 검증했을 때의 기본값이다. 시간 설정은 밀리초(ms) 단위로 입력한다. 아래 표에는 읽기 쉽게 초·분으로 환산했다.

| HikariCP 설정 | 기본값과 의미 |
|---|---|
| `maximumPoolSize` | 10개, 유휴·대여 연결의 합계 상한 |
| `minimumIdle` | 최대 크기와 같음, 유지할 유휴 연결 수 |
| `connectionTimeout` | 30초, 대여 대기 기한 |
| `idleTimeout` | 10분, 여유 유휴 연결의 만료 기준 |
| `maxLifetime` | 30분, 물리 연결 수명 |
| `leakDetectionThreshold` | 0, 반납 지연 기록 끔 |

`minimumIdle`을 생략하면 `maximumPoolSize`와 같은 값으로 고정 크기 풀이 된다. `idleTimeout`은 최소 유휴 수가 최대 크기보다 작을 때만 적용된다. SQL 실행 제한은 [[#Q. 연결 대기를 3초로 제한하면 SQL도 3초 안에 끝날까?|연결을 빌리는 기한]]과 따로 설정한다. 수명이 지난 연결은 사용 중이 아닐 때 폐기한다. 누수 감지 값이 0이면 반납 지연을 기록하지 않는다.

HikariCP 위키는 풀 크기의 초기값으로 `connections = ((core_count * 2) + effective_spindle_count)`를 제시한다. PostgreSQL에서 유래한 경험식이다. 실제 크기는 DB가 동시에 처리할 수 있는 작업 수를 부하 테스트로 측정해 조정한다.

여러 앱 인스턴스가 DB를 공유하면 관리·배치·다른 서비스의 연결 몫을 먼저 빼고 남은 연결 예산을 배분한다. [[#Q. Pod가 늘 때 DB 연결 한도를 넘지 않으려면?|배포 중 동시에 살아 있는 Pod]]도 합산한다.

### 고정 크기 풀을 권장하는 이유

유휴 연결을 미리 유지하면 갑자기 요청이 늘어도 새 연결을 여는 지연을 줄일 수 있다. HikariCP가 `minimumIdle`을 생략해 최대 크기와 같게 두도록 권하는 이유다. 고정 크기여도 기동·교체·장애 복구 중에는 연결을 만들고 검사하는 시간이 든다.

### 연결 재사용과 세션 상태

물리 연결을 다시 빌리면 그 연결에 묶인 DB 세션도 이어진다. HikariCP가 상태를 복원하는지는 변경 방법과 복원할 기본값을 함께 본다.

HikariCP 7.0.2·7.1.0과 PostgreSQL 19에서 풀 크기가 1이고 기본 격리 수준이 `READ COMMITTED`인 경우다. 두 방식은 각각 `READ COMMITTED`로 시작하는 풀에 적용하고, 첫 대여자가 자동 커밋 상태에서 설정한 뒤 연결을 반납한다. 다음 대여의 `pg_backend_pid()`가 이전과 같은지 확인한다.

| 첫 대여자의 변경 | 같은 연결을 다시 빌리면 |
|---|---|
| JDBC 메서드로 변경 | `read committed`로 복원 |
| SQL로 세션 격리 수준을 `SERIALIZABLE`로 변경 | `serializable` 유지 |

첫 대여자는 아래 두 방법 중 **하나만** 실행한다. JDBC 메서드로 격리 수준을 바꾸면 풀이 그 변경을 추적한다.

```java
connection.setTransactionIsolation(
    Connection.TRANSACTION_SERIALIZABLE);
```

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION
    ISOLATION LEVEL SERIALIZABLE;
```

SQL로 설정한 `application_name` 같은 세션 변수와 임시 테이블도 적용 범위와 정리 시점을 별도로 관리한다.

HikariCP 7.1.0에서 자동 커밋을 끈 채 위 SQL을 실행하고 커밋 없이 반납한 경우에는 롤백되어, 다음 대여자의 격리 수준은 `read committed`였다.

#### 초기화 SQL은 매번 연결을 빌릴 때 실행될까?

`connectionInitSql`은 풀에 넣을 **새 물리 연결**을 만들 때 실행한다. HikariCP 7.1.0과 H2 2.5.252에서 `PUBLIC`과 `OTHER` 스키마를 준비하고 최대 연결 수를 1로 뒀다. 매번 새 풀에서 `connectionInitSql`에 `SET SCHEMA PUBLIC`을 지정했다.

첫 대여자는 SQL `SET SCHEMA OTHER` 또는 JDBC `setSchema("OTHER")`로 바꿨다. 다음 대여에서 `SESSION_ID()`가 같은지 확인하고 `CURRENT_SCHEMA`를 읽었다.

| 변경 방법 | 풀 `schema` 미지정 | 풀 `schema=PUBLIC` |
|---|---|---|
| SQL | `OTHER` | `OTHER` |
| JDBC | `OTHER` | `PUBLIC` |

JDBC로 변경해도 풀에 복원할 `schema`가 없으면 `OTHER`가 다음 대여자에게 남았다. 물리 연결을 교체해 세션 ID가 바뀌자 네 경우 모두 `PUBLIC`으로 시작했다. 스키마를 요청마다 바꾼다면 같은 세션을 다시 빌렸을 때의 값까지 시험한다.

#### 반납 뒤에도 이전 요청의 애플리케이션 이름이 보이는 경우

HikariCP 7.1.0과 PostgreSQL 19에서 풀 크기는 1이고 기본 `application_name`은 `orders-intake`다. 첫 대여자가 자동 커밋을 끄고 주문 42를 처리하면서 이 이름을 `orders-42`로 바꿨다. 트랜잭션을 끝내고 연결을 반납한 뒤 같은 `pg_backend_pid()`의 세션을 다시 빌려 이름을 확인했다.

| 첫 대여자의 변경과 종료 | 다음 대여자가 읽은 이름 |
|---|---|
| `SET SESSION` 뒤 커밋 | `orders-42` |
| `SET SESSION` 뒤 롤백 | `orders-intake` |
| `SET LOCAL` 뒤 커밋 | `orders-intake` |
| `SET SESSION` → `SET LOCAL` → 커밋 | `order-batch` |

네 경우 모두 트랜잭션 안에서는 `orders-42`였다. 마지막 행에서는 `SET SESSION`으로 `order-batch`를 지정한 뒤 `SET LOCAL`로 `orders-42`를 지정했다. `SET LOCAL`은 트랜잭션이 끝날 때까지만 유효해 다음 대여자에게 세션 값 `order-batch`가 남았다.

요청마다 이름을 바꿀 때는 트랜잭션 안에서 임시로 설정하고 다음 대여자에게도 예상한 이름이 보이는지 확인한다.

#### PgBouncer에서 DB 세션이 바뀔 때 준비된 문장

PgBouncer의 트랜잭션 풀링에서는 커밋 뒤 같은 클라이언트가 다른 PostgreSQL 세션을 받을 수 있다. PgBouncer 1.26.1과 PostgreSQL 19.0에서 클라이언트 A가 SQL `PREPARE`와 프로토콜의 명명된 `Parse` 두 방식으로 주문 42를 조회했다. 첫 트랜잭션은 두 방식 모두 성공했다. 커밋 뒤 다른 클라이언트가 기존 세션을 점유하자 A의 다음 트랜잭션을 맡은 서버 프로세스의 ID(PID)가 달라졌다.

아래는 `max_prepared_statements`만 바꿔 새 세션에서 실행한 결과다. 오류 번호는 SQLSTATE다.

| 설정값 | SQL `EXECUTE` | 명명된 `Bind` |
|---|---|---|
| `200` | 오류 `26000` | 주문 42 반환 |
| `0` | 오류 `26000` | 오류 `26000` |

SQL `PREPARE`는 문장을 준비한 DB 세션에 속한다. PgBouncer는 추적이 켜져 있으면 **프로토콜에서 등록한 문장**을 새 DB 세션에서도 실행할 수 있게 준비한다. `0`은 그 추적을 끈다. 이 기능은 1.21부터 지원하며 기본값은 1.24부터 `200`이다. 위 예는 `psql`에서 두 전달 방식을 비교했다. 앱에서 오류를 조사할 때는 드라이버가 실제로 어떤 방식을 사용했는지와 DB 세션이 바뀌었는지를 함께 확인한다.

## 실무 관점

- **연결 수명**을 제한하는 장비가 있으면 그보다 짧은 `maxLifetime`으로 교체를 준비한다. 사용 중인 연결은 이 시간이 지나도 즉시 중단하지 않으므로 장기 쿼리의 네트워크 제한은 따로 본다.
- **유휴 연결**을 끊는 방화벽이나 MySQL `wait_timeout`도 확인한다. 끊긴 연결을 재사용하면 `Communications link failure`가 발생할 수 있다. `keepaliveTime`은 유휴 연결만 확인하며 HikariCP 7.1.0의 기본값은 120,000ms다. `maxLifetime`이 0이 아니면 그보다 짧게 정한다.
- **풀 고갈**(pool exhaustion)은 빌려 간 연결이 모두 묶여 새 요청이 연결을 얻지 못하는 상황이다. 예를 들어 트랜잭션 안에서 외부 API 응답을 기다리며 연결을 쥐고 있으면 새 요청은 `connectionTimeout`까지 기다리다 실패할 수 있다. 기본 JDBC 트랜잭션 매니저는 시작할 때 연결을 빌리지만, [[다중 데이터소스와 라우팅#읽기/쓰기 분리를 지연 커넥션 획득으로 처리|지연 연결 프록시]]를 사용하면 업무 SQL 전에는 연결을 점유하지 않을 수 있다.
- **가상 스레드 사용 시 풀의 CPU 측정**: HikariCP 7.1.0은 풀의 `ConcurrentBag`에서 가상 스레드가 반복적으로 실행을 양보(yield)하는 경로를 수정했다. 가상 스레드 전환 후 연결 대기와 애플리케이션 CPU 사용률이 함께 늘면 풀 라이브러리 버전, 활성 연결 수, DB 부하를 함께 확인한다. 가상 스레드가 늘어도 동시에 빌릴 수 있는 실제 연결 수는 `maximumPoolSize`의 제한을 받는다.
- **풀의 점유와 대기**를 함께 본다. `hikaricp.connections.active`는 대여 중인 연결, `hikaricp.connections.pending`은 기다리는 요청 수다. 대기자가 1에서 0으로 줄면 같은 시간에 `hikaricp.connections.timeout`이 늘었는지 본다. [[#Q. 풀이 모두 active인데 DB에서는 실행 중인 SQL이 0개일 수 있는가?|연결 하나를 두고 두 요청이 경합한 예]]에서는 새 요청이 대여에 실패했다.
- **여러 풀의 연결 상한은 같은 DB끼리 합산한다.** 원본 풀과 복제본 풀이 서로 다른 서버를 향한다면 각 서버의 연결 한도와 따로 비교한다.

## 심화 Q&A

### Q. 풀이 모두 active인데 DB에서는 실행 중인 SQL이 0개일 수 있는가?

DB에서 SQL을 실행하지 않아도 연결을 빌려 두면 풀은 그 연결을 **active**로 센다. HikariCP 7.1.0에서 유일한 연결을 A가 빌려 조회한 뒤 보유하자 B는 대여를 기다렸다. 풀은 `active 1, idle 0, pending 1`을 가리켰고 PostgreSQL 19에서 A의 세션은 다음 명령을 기다리는 `idle`이었다.

A가 자동 커밋을 끄고 조회한 뒤 커밋하지 않자 DB 상태는 `idle in transaction`으로 바뀌고 풀의 active는 여전히 1이었다. A가 롤백하고 연결을 반납한 다음에야 B의 SQL이 실행됐다. 응답이 느릴 때는 **대여 대기 시간과 SQL 실행 시간**을 각각 확인한다.

같은 풀 크기로 별도 실행에서 대여 기한을 1초로 두었다. A의 DB 세션은 `idle`이고 A는 B의 대여가 끝날 때까지 연결을 보유했다. HikariCP 7.1.0·PostgreSQL 19.0에서 `active`와 `pending`은 풀 MXBean, 누적 타임아웃은 Micrometer 1.18.0의 `hikaricp.connections.timeout`으로 확인했다.

| 시점 | 대여 / 대기 | 타임아웃 누적 |
|---|---:|---:|
| B 대기 중 | 1 / 1 | 0 |
| B 대여 실패 | 1 / 0 | 1 |
| A 반납 뒤 | 0 / 0 | 1 |

B는 `SQLTransientConnectionException`을 받았고 업무 SQL을 실행하지 못했다. `pending`이 0으로 줄어든 이유는 B의 대여 실패였으며, A가 반납한 뒤에도 타임아웃 누적값은 1로 남았다.

### Q. `minimumIdle`을 낮추면 무엇이 달라질까?
`maximumPoolSize`보다 작게 두면 한산할 때 유휴 연결이 줄어 DB의 연결 슬롯과 메모리를 아낄 수 있다. 요청이 급증하면 [[#고정 크기 풀을 권장하는 이유|새 연결을 여는 시간]]이 대여 지연에 더해질 수 있다.

### Q. 연결 대기를 3초로 제한하면 SQL도 3초 안에 끝날까?
`connectionTimeout=3000`은 연결을 빌리는 단계만 제한한다. **빌리는 동안 트랜잭션의 기한도 줄어들까?**

Spring JDBC 7.1.1의 `DataSourceTransactionManager`와 `TransactionTemplate`으로 1초 제한을 걸었다. A가 HikariCP 7.1.0 풀의 유일한 연결을 빌린 동안 B가 `JdbcTemplate`으로 H2 2.5.252에 `SELECT 1`을 요청했다. B가 풀에서 기다린 지 1.2초 뒤 A가 반납했다.

- 풀을 직접 쓰면 물리 연결을 빌린 뒤부터 1초를 센다. B는 `1`을 받았다.
- [[#트랜잭션 중 첫 SQL까지 연결 대여를 미루는 경우|지연 획득]]에서는 기본 연결 속성을 미리 확인해 뒀다. B가 프록시를 받은 뒤부터 1초를 세므로 첫 문장을 만들려고 물리 연결을 기다리는 동안 기한이 지났다. 대여에는 성공했지만 [[트랜잭션 전파와 격리#JDBC 트랜잭션 제한을 확인하는 시점|SQL 실행 전 남은 시간을 확인]]할 때 `TransactionTimedOutException`이 났다.

A가 0.25초 뒤 반납하면 두 경로 모두 `1`을 받았다. 재시도할 때는 대여와 SQL 실행을 합쳐도 호출자에게 남은 시간 안에 끝날지 본다.

### Q. 커넥션 풀 크기를 늘리면 항상 처리량이 좋아지는가?
DB 처리 능력을 넘겨 동시에 실행하면 CPU 문맥 전환과 잠금 경합이 늘어 처리량이 떨어질 수 있다. 앱 스레드 수만큼 풀을 늘리기 전에 연결 수를 바꿔 가며 처리량과 대여 지연을 함께 비교한다.

### Q. 읽기 전용 트랜잭션은 복제본 풀을 쓸까?
`@Transactional(readOnly = true)`를 지정해도 어느 풀에서 빌릴지는 라우터가 읽기 전용 표시를 언제 확인하느냐에 달려 있다. [[읽기와 쓰기 분리#Spring `AbstractRoutingDataSource` 예시|같은 조회가 원본의 80과 복제본의 100으로 갈린 예]]

### Q. Pod가 늘 때 DB 연결 한도를 넘지 않으려면?
같은 DB를 향하는 풀의 `maximumPoolSize`를 **동시에 연결을 보유할 수 있는 Pod 수**만큼 합한다. Pod 수를 자동 조절하는 HorizontalPodAutoscaler(HPA)의 `maxReplicas` 외에도 [[배포 전략 Blue-Green Canary Rolling|롤링 배포]]로 추가된 Pod와 종료 중인 Pod가 겹칠 수 있다.

Pod 수의 변동 폭이 크다면 PgBouncer로 DB 쪽 연결 수를 제한할 수 있다. 이때는 [[#PgBouncer에서 DB 세션이 바뀔 때 준비된 문장|서버 연결이 달라질 때의 세션 상태]]도 확인한다.

다른 서비스와 관리·배치 연결 몫을 빼고 이 서비스에 200개가 남았다고 하자. 각 Pod에는 같은 쓰기 DB에 **직접 연결하는** 풀이 하나씩 있고 `maximumPoolSize=16`이다.

| 운용 시점 | 연결을 보유할 수 있는 Pod 수 | 풀 설정상 상한 |
|---|---:|---:|
| HPA가 12개까지 확장 | 12 | 192 |
| `maxSurge=2`를 소진한 배포 구간 | 14 | 224 |
| 그때 종료 중인 Pod 1개도 아직 연결 보유 | 15 | 240 |

최대 15개 Pod가 겹칠 때 200개를 넘지 않으려면 `200 ÷ 15`의 소수점을 버려 Pod당 최대 13개로 잡는다. 모든 풀이 가득 차면 195개다. 실제 최대 겹침과 업무에 필요한 동시 연결 수를 함께 측정해, 풀 크기나 배포 정책을 결정한다.

### Q. 커넥션 누수(leak)와 풀 고갈은 어떻게 구분해서 진단하는가?
빌릴 연결이 하나도 없으면 풀 고갈이고, 작업이 끝나도 연결을 반납하지 않으면 누수다. 정상 작업도 오래 걸리면 풀을 고갈시킬 수 있다.

HikariCP 7.1.0과 H2 2.5.252에서 연결 한 개로 두 타이머를 비교했다. 누수 경고 기준(`leakDetectionThreshold`)은 2초, 대여 대기 기한(`connectionTimeout`)은 0.5초다. 시각은 A가 빌린 뒤의 경과 시간이다.

| 경과 | 대여자와 풀의 동작 |
|---|---|
| 0초 | A가 연결을 빌려 보유 |
| 약 2초 | 풀이 A의 대여 위치와 함께 누수 의심 경고 기록 |
| 2.2초 | B가 대여 요청 |
| 약 2.7초 | B는 시간 초과, A는 같은 연결에서 `SELECT 1` 성공 |
| A 반납 직후 | 풀에 `unleaked` 기록, B의 재시도 성공 |

**경고 뒤에도 연결은 A의 몫이었다.** 두 설정 모두 A의 SQL을 취소하지 않는다. 대여 위치부터 따라가 장기 작업이 뒤늦게 끝났는지, 예외가 난 경로에서 `close()`가 누락됐는지 확인한다.

### Q. DB가 한가한데 모든 요청이 풀에서 대기하는 경우도 있는가?
각 요청이 연결 하나를 보유한 채 두 번째 연결을 기다리면 가능하다. 예를 들어 같은 풀에서 바깥 트랜잭션을 유지한 채 `REQUIRES_NEW`가 새 연결을 요구하면, 모든 연결이 바깥 작업에 묶여 안쪽 작업이 진행하지 못할 수 있다. [[트랜잭션 전파와 격리#REQUIRES_NEW의 일시 중단은 DB 잠금 해제가 아니다|연결을 얻은 뒤 DB 잠금을 기다리는 경우]]와는 관측 지점이 다르다.

HikariCP 7.0.2와 7.1.0에서 작업 두 개가 바깥 연결을 하나씩 쥔 채, 각각 두 번째 연결을 빌려 `SELECT 1`을 실행하도록 했다. 대여 제한은 1초이고, 두 작업 모두 안쪽 대여 시도를 끝낼 때까지 바깥 연결을 반납하지 않았다.

| 풀 크기 | 두 번째 연결을 기다리는 작업 | 안쪽 SQL 결과 |
|---:|---|---|
| 2 | 둘 다 대기 | DB에 도달한 쿼리 0건. 두 대여 모두 시간초과 |
| 3 | 첫 작업이 남은 연결을 쓰는 동안 다른 한 작업만 대기 | 첫 작업이 안쪽 연결을 반납해 둘 다 성공 |

최대 `T`개 작업이 각각 최대 `C`개 연결을 동시에 쓴다고 하자. 모두 `C − 1`개씩 쥐어도 하나를 더 빌릴 수 있는 하한은 `T × (C − 1) + 1`이다. 여기서는 `2 × (2 − 1) + 1 = 3`이다. 처리량이 가장 높은 풀 크기는 별도로 측정한다.

## 관련 개념
- [읽기와 쓰기 분리](읽기와%20쓰기%20분리.md)
- [슬로우 쿼리 분석과 튜닝](슬로우%20쿼리%20분석과%20튜닝.md)
- [트랜잭션 격리 수준](../트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md)

## 참고 자료

### 연결 대여와 크기 설정

- [Spring Boot 4.2 지원 커넥션 풀](https://docs.spring.io/spring-boot/reference/data/sql.html#data.sql.datasource.connection-pool) · [지연 연결 획득](https://docs.spring.io/spring-boot/reference/data/sql.html#data.sql.datasource.lazy-connection) — JDBC·JPA starter의 HikariCP 의존성과 자동 구성 프록시의 대여 시점.
- [HikariCP 7.1.0 README](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/README.md#frequently-used) — 파라미터 기본값·close·keepalive·maxLifetime.
- [HikariCP Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) — 경험식, pool-locking을 피하는 최소 수량과 DB 처리량을 위한 풀 산정.
- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment) — v1.37 롤링 배포의 `maxSurge`와 종료 유예 중 추가 Pod.
- [Spring Framework 7.1.0 LazyConnectionDataSourceProxy](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/LazyConnectionDataSourceProxy.java#L38-L49) — 첫 `Statement`까지 물리 연결 대여를 미루는 조건.

### 세션 상태와 재사용

- [HikariCP FAQ](https://github.com/brettwooldridge/HikariCP/wiki/FAQ) — SQL로 바꾼 세션 격리 수준이 다음 대여자에게 남는 원인.
- HikariCP `ProxyConnection` [7.0.2](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.0.2/src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java#L448-L453) · [7.1.0](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java#L448-L453) · [반납 시 상태 복원](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java#L240-L258) — JDBC setter로 변경한 격리 수준의 추적과 반납 시 복원.
- [PostgreSQL 19 SET](https://www.postgresql.org/docs/19/sql-set.html) — `SET SESSION`과 `SET LOCAL`의 적용 범위, 커밋·롤백 뒤 복원되는 값.
- [HikariCP 7.1.0 PoolBase](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/PoolBase.java#L227-L246) · [새 연결 초기화](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/PoolBase.java#L442-L449) · [H2 SET SCHEMA](https://h2database.com/html/commands.html#set_schema) — 물리 연결 생성 시 `connectionInitSql` 실행, 반납 시 스키마 복원 조건과 세션 범위.
- [PgBouncer 준비 문장 설정](https://www.pgbouncer.org/config.html#max_prepared_statements) · [1.24 변경 이력](https://www.pgbouncer.org/changelog.html#pgbouncer-124x) · [PostgreSQL 19 PREPARE](https://www.postgresql.org/docs/19/sql-prepare.html) — 명명된 프로토콜 문장 추적, 기본값 변경, SQL 준비 문장의 세션 범위.

### 점유·대기와 누수

- [HikariCP 7.1.0 Pool MXBean](https://raw.githubusercontent.com/brettwooldridge/HikariCP/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/HikariPoolMXBean.java) — 대여 중인 연결과 대여 대기 스레드 지표.
- [HikariCP 7.1.0 대여 실패 처리](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/HikariPool.java#L700-L715) — 대여 타임아웃 집계와 `SQLTransientConnectionException` 생성.
- [HikariCP 7.1.0 Changes](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/CHANGES#L3-L6) — ConcurrentBag의 가상 스레드 yield 반복 수정.
- [HikariCP 7.1.0 ProxyLeakTask](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/ProxyLeakTask.java) — 대여 시점의 스택, `run()`의 경고와 `cancel()`의 반환 로그.

### Spring의 트랜잭션 기한

- Spring JDBC 7.1.1 [트랜잭션 시작](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java#L252-L295) · [지연 획득](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/LazyConnectionDataSourceProxy.java#L60-L74) — 연결을 받는 시점과 기한이 시작되는 순서.
- Spring Framework 7.1.1 [JdbcTemplate](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-jdbc/src/main/java/org/springframework/jdbc/core/JdbcTemplate.java#L393-L402) · [남은 시간 적용](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceUtils.java#L348-L361) · [기한 만료 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/ResourceHolderSupport.java#L127-L145) — 문장 생성과 SQL 실행 사이의 기한 확인.
