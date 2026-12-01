---
category: "데이터베이스/운영"
tags: ["database", "connection-pool", "hikaricp", "spring-boot", "jdbc"]
aliases: ["HikariCP", "Connection Pool"]
updated: 2026-12-01
---

# 커넥션 풀과 HikariCP

## 핵심 정의

커넥션 풀(connection pool)은 데이터베이스 연결(connection)을 미리 여러 개 만들어 두고 재사용하는 기법이다. TCP 연결 수립, 인증, 세션 초기화를 매 요청마다 반복하면 지연시간과 DB 서버 부하가 크게 늘어나므로, 애플리케이션은 요청이 올 때마다 풀에서 연결을 빌려 쓰고 반납한다. HikariCP는 Spring Boot의 JDBC/JPA starter 구성에서 우선 선택하는 경량 JDBC 풀 라이브러리로, 바이트코드 수준 최적화와 락(lock) 경합 최소화를 통해 낮은 오버헤드를 목표로 설계되었다.

## 동작 원리 / 구조

### 요청-반납 흐름

```mermaid
sequenceDiagram
    accTitle: 풀이 연결을 빌려주거나 제한 시간 안에 확보하지 못한 경우
    accDescr: 연결을 얻은 스레드는 SQL을 실행하고 close로 풀에 반납한다. 풀이 찬 채 connectionTimeout이 지나면 스레드는 예외를 받고 그 요청의 SQL은 DB에 도달하지 않는다.
    participant A as 애플리케이션 스레드
    participant P as HikariPool
    participant D as Database
    A->>P: getConnection()
    alt 유휴 연결 또는 제한 시간 안에 확보한 연결
        P-->>A: 연결 프록시 반환
        A->>D: SQL 실행
        A->>P: close(), 연결 반납
    else 풀이 가득 찬 채 connectionTimeout 경과
        P-->>A: SQLTransientConnectionException
        Note over A,D: 연결을 얻지 못해 DB에는 SQL이 도달하지 않음
    end
```

대기 시간을 잴 때는 `getConnection()`을 호출한 시점과 실제로 연결을 받은 시점을 구분한다. 그 사이에는 SQL이 아직 시작되지 않았다. 연결을 받은 뒤 오래 점유하는 요청이 많아도 다음 요청은 이 앞 단계에서 기다린다.

정상적인 `Connection.close()`는 실제 TCP 연결을 유지하고 풀에 반납한다. 다만 만료·오류 등으로 폐기 대상이면 물리 연결도 닫힐 수 있다. HikariCP가 프록시로 감싼 커넥션 객체가 `close()` 호출을 가로채 풀에 반납하는 형태로 동작한다. 직접 JDBC 연결을 빌린 코드에서는 `try-with-resources`로 커넥션/스테이트먼트를 닫아야 하며(Spring/JPA가 관리하는 연결은 프레임워크 생명주기를 따른다), 닫지 않으면 풀 고갈(pool exhaustion)로 이어진다.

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

`minimumIdle`을 생략하면 `maximumPoolSize`와 같은 값으로 고정 크기 풀이 된다. `idleTimeout`은 최소 유휴 수가 최대 크기보다 작을 때만 적용된다. `connectionTimeout`은 `getConnection()`의 대기 시간이며 SQL 실행 제한은 드라이버나 쿼리에서 별도로 설정한다. 수명이 지난 연결은 사용 중이 아닐 때 폐기한다. 누수 감지 값이 0이면 반납 지연을 기록하지 않는다.

HikariCP 위키는 풀 크기의 초기값으로 `connections = ((core_count * 2) + effective_spindle_count)`를 제시한다. PostgreSQL에서 유래한 경험식이다. 실제 크기는 DB가 동시에 처리할 수 있는 작업 수를 부하 테스트로 측정해 조정한다.

여러 앱 인스턴스가 DB를 공유하면 관리·배치·다른 서비스의 연결 몫을 먼저 빼고 남은 연결 예산을 배분한다. 배포 중 구·신 인스턴스가 겹치는 순간도 합산한다.

### 고정 크기 풀을 권장하는 이유

HikariCP는 공식적으로 `minimumIdle`을 별도로 줄이지 않고 `maximumPoolSize`와 같게 두는 고정 크기(fixed-size) 풀을 권장한다. 풀 크기가 가변적이면 트래픽 급증 시 새 연결을 그때그때 생성해야 하는데, 연결 생성 자체가 무겁고 지연이 크기 때문에 스파이크 상황에서 응답 지연이 오히려 커진다. 고정 크기 풀도 기동·연결 교체·장애 복구 중에는 생성과 유효성 검사 비용이 발생한다. 모든 연결이 항상 준비되어 있거나 대기만 발생한다고 보장하지 않는다.

### 연결 재사용과 세션 상태

풀은 TCP 연결과 연결에 묶인 DB 세션을 재사용한다. HikariCP는 JDBC API 호출로 감지한 격리 수준 등의 상태를 반납할 때 복원한다. 같은 설정을 SQL로 바꾸면 상태가 다음 대여자에게 남을 수 있다.

HikariCP 7.0.2·7.1.0과 PostgreSQL 19에서 풀 크기가 1이고 기본 격리 수준이 `READ COMMITTED`인 경우다. 연결을 반납하기 전후로 `pg_backend_pid()`가 같을 때 두 변경 방식의 결과를 비교한다.

| 첫 대여자의 변경 | 같은 연결을 다시 빌리면 |
|---|---|
| JDBC 메서드로 변경 | `read committed`로 복원 |
| SQL로 세션 격리 수준을 `SERIALIZABLE`로 변경 | `serializable` 유지 |

첫 대여자가 실행한 두 변경은 다음과 같다. 같은 물리 세션을 다시 빌릴 때 JDBC 메서드로 알린 변경이 풀의 복원 대상이 된다.

```java
connection.setTransactionIsolation(
    Connection.TRANSACTION_SERIALIZABLE);
```

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION
    ISOLATION LEVEL SERIALIZABLE;
```

SQL로 바꾼 `application_name` 같은 세션 변수와 임시 테이블은 적용 범위와 정리 시점을 별도로 관리한다.

## 실무 관점

- **최대 수명과 유휴 타임아웃을 구분**: 방화벽, 로드밸런서, DB `wait_timeout`(MySQL) 등이 유휴 연결을 강제로 끊는 경우, HikariCP가 이를 모르고 죽은 연결을 반환하면 애플리케이션에서 `Communications link failure` 같은 오류가 발생한다. `maxLifetime`을 인프라 타임아웃보다 짧게 설정해 최대 연결 수명 제한 전에 교체하도록 한다. 유휴 타임아웃은 유휴 연결에만 ping하는 `keepaliveTime`도 함께 조정한다(HikariCP 7.1.0 기본값 120,000ms, 0이 아닌 `maxLifetime`보다 작게 설정). 사용 중 연결은 maxLifetime이 지나도 즉시 중단하지 않으므로 장기 쿼리의 네트워크 제한을 대신 해결하지 않는다.
- **풀 고갈(pool exhaustion) 장애 패턴**: 물리 연결을 이미 빌린 트랜잭션에서 외부 API 응답을 기다리면, 그동안 연결도 점유한다. 풀의 연결이 모두 묶이면 새 대여 요청은 `connectionTimeout`까지 기다린 뒤 실패할 수 있다. 기본 JDBC 트랜잭션 매니저는 시작할 때 연결을 빌리지만, [[다중 데이터소스와 라우팅#읽기/쓰기 분리를 지연 커넥션 획득으로 처리|지연 연결 프록시]]를 사용하면 업무 SQL 전에는 연결을 점유하지 않을 수 있다. 트랜잭션 경계와 실제 대여·반납 시점을 함께 확인한다.
- **leakDetectionThreshold는 회수 타이머가 아니다**: HikariCP 7.0.2는 임계 시간을 넘긴 연결의 대여 시점 스택을 기록할 뿐 연결을 강제 반환하거나 실행 중 SQL을 취소하지 않는다. 정상적인 장기 작업도 경고를 만들 수 있고, 이후 반납하면 `unleaked` 로그가 남는다. 이 설정만으로 풀 고갈이 복구된다고 기대하지 말고 대여 위치·점유 시간·DB의 실행 쿼리와 락 대기를 함께 확인한다. 쿼리 실행 제한은 드라이버·DB의 별도 timeout으로 설계한다.
- **가상 스레드 사용 시 풀의 CPU 측정**: HikariCP 7.1.0은 풀의 `ConcurrentBag`에서 가상 스레드가 반복적으로 실행을 양보(yield)하는 경로를 수정했다. 가상 스레드 전환 후 연결 대기와 애플리케이션 CPU 사용률이 함께 늘면 풀 라이브러리 버전, 활성 연결 수, DB 부하를 함께 확인한다. 가상 스레드가 늘어도 동시에 빌릴 수 있는 실제 연결 수는 `maximumPoolSize`의 제한을 받는다.
- **풀의 점유와 대기**. `hikaricp.connections.active`는 대여 중인 연결, `hikaricp.connections.pending`은 대여를 기다리는 요청을 센다. 대기 기한이 끝난 횟수는 `hikaricp.connections.timeout`으로 확인한다.
- **다중 데이터소스 환경**: 읽기/쓰기 분리나 멀티 테넌트 구조에서 데이터소스별로 풀을 분리해서 만들면, 각 풀의 `maximumPoolSize` 합이 DB의 `max_connections`를 넘지 않도록 전체 설계를 해야 한다.

## 심화 Q&A

### Q. 풀이 모두 active인데 DB에서는 실행 중인 SQL이 0개일 수 있는가?

HikariCP 7.1.0에서 최대 연결을 하나로 두고 A가 연결을 빌려 조회한 뒤 그대로 보유했다. B는 같은 풀에서 대여를 기다렸다. 이때 풀은 **active 1, idle 0, pending 1**이었지만 PostgreSQL 19에서 A의 세션은 `idle`이었다. DB가 다음 명령을 기다려도 A가 연결을 반납하기 전에는 B가 빌릴 수 없다.

A가 자동 커밋을 끄고 조회한 뒤 커밋하지 않자 DB 상태는 `idle in transaction`으로 바뀌고 풀의 active는 여전히 1이었다. A가 롤백하고 연결을 반납한 다음에야 B의 SQL이 실행됐다. 응답이 느릴 때는 **대여 대기 시간과 SQL 실행 시간**을 각각 확인한다.

### Q. `minimumIdle`을 `maximumPoolSize`보다 작게 설정하면 어떤 트레이드오프가 생기는가?
A. 평소 유휴 연결 수를 줄여 DB 측 리소스(메모리, 연결 슬롯)를 절약할 수 있지만, 트래픽이 급증하는 순간 부족한 연결을 새로 생성해야 하므로 그 시점의 응답 지연이 늘어난다. HikariCP 자체가 고정 크기 풀을 권장하는 이유이며, 유휴 연결 비용보다 스파이크 대응이 더 중요한 서비스라면 굳이 `minimumIdle`을 줄이지 않는다.

### Q. `connectionTimeout`을 짧게 잡으면(예: 3초) 어떤 효과와 부작용이 있는가?
A. 풀이 고갈된 상황에서 요청을 오래 붙잡지 않고 빠르게 실패시켜, 상위 계층(서킷 브레이커, 재시도)이 빨리 반응하게 만들 수 있다. 반대로 일시적인 DB 지연(예: 짧은 GC 정지, 네트워크 지터)에도 정상 요청까지 조기에 실패 처리될 위험이 커지므로, 상위 계층에 재시도/타임아웃 정책이 갖춰져 있는지 함께 점검해야 한다.

### Q. 커넥션 풀 크기를 늘리면 항상 처리량이 좋아지는가?
A. 아니다. HikariCP 위키가 인용하는 사례처럼 과도하게 큰 풀은 DB 서버의 CPU 컨텍스트 스위칭, 락 경합을 늘려 오히려 처리량을 떨어뜨릴 수 있다. DB가 동시에 효율적으로 처리 가능한 활성 트랜잭션 수는 CPU 코어 수 등 물리적 자원에 의해 제한되므로, 풀 크기는 애플리케이션 스레드 수가 아니라 DB의 처리 능력에 맞춰야 한다.

### Q. `@Transactional(readOnly = true)`와 커넥션 풀은 어떤 관계가 있는가?
A. `readOnly = true` 자체가 별도의 풀을 쓰게 만들지는 않지만, 이 힌트를 드라이버/DB가 받아 제품별 읽기 전용 최적화나 라우팅 판단에 활용할 수 있다. [[읽기와 쓰기 분리]] 구조에서는 이 어노테이션을 `AbstractRoutingDataSource`의 라우팅 판단 근거로 삼아 서로 다른 HikariCP 풀(쓰기용/읽기용)로 연결을 분배하는 패턴이 흔하다.

### Q. 컨테이너 환경(Kubernetes)에서 파드(pod)를 수평 확장하면 커넥션 풀 설정을 어떻게 조정해야 하는가?
A. Pod마다 독립적인 풀이 있다면 같은 DB를 향하는 풀의 `maximumPoolSize`를 모두 합한다. HPA의 `maxReplicas`로 계산한 값은 정상 운영의 상한 추정치다. [[배포 전략 Blue-Green Canary Rolling|롤링 배포]] 중에는 `maxSurge`로 생긴 Pod와 종료 유예 중 아직 연결을 반환하지 않은 Pod가 겹칠 수 있다.

관리자·배치·다른 서비스의 연결 몫을 먼저 빼고, 배포 중 겹치는 풀까지 남은 DB 연결 예산에 맞춘다. Pod 수의 변동 폭이 크다면 PgBouncer 같은 외부 풀러에서 DB 쪽 연결 수를 제한하는 구성도 검토할 수 있다.

### Q. 커넥션 누수(leak)와 풀 고갈은 어떻게 구분해서 진단하는가?
A. 풀 고갈은 빌릴 수 있는 연결이 소진된 상태로, 정상 트래픽 폭증·느린 작업·누수 모두 원인이 될 수 있다. 일시적 부하 때문이면 트래픽이 줄 때 `active`도 감소하는 경향이 있지만 누수는 트래픽이 줄어도 `active`(또는 사용 중 연결 수)가 계속 높은 수준에 머무는 패턴으로 나타난다. `leakDetectionThreshold`로 확보한 스택 트레이스나, 애플리케이션 코드에서 예외 발생 시 `close()`가 누락된 경로가 있는지를 함께 확인한다.

### Q. DB가 한가한데 모든 요청이 풀에서 대기하는 경우도 있는가?
A. 각 요청이 연결 하나를 보유한 채 두 번째 연결을 기다리면 가능하다. 예를 들어 같은 풀에서 바깥 트랜잭션을 유지한 채 `REQUIRES_NEW`가 새 연결을 요구하면, 모든 연결이 바깥 작업에 묶여 안쪽 작업이 진행하지 못할 수 있다. [[트랜잭션 전파와 격리#REQUIRES_NEW의 일시 중단은 DB 잠금 해제가 아니다|연결을 얻은 뒤 DB 잠금을 기다리는 경우]]와는 관측 지점이 다르다.

HikariCP 7.0.2와 7.1.0에서 작업 두 개가 바깥 연결을 하나씩 쥔 채, 각각 두 번째 연결을 빌려 `SELECT 1`을 실행하도록 했다. 대여 제한은 1초이고, 두 작업 모두 안쪽 대여 시도를 끝낼 때까지 바깥 연결을 반납하지 않았다.

| 풀 크기 | 두 번째 연결을 기다리는 작업 | 안쪽 SQL 결과 |
|---:|---|---|
| 2 | 둘 다 대기 | DB에 도달한 쿼리 0건. 두 대여 모두 시간초과 |
| 3 | 첫 작업이 남은 연결을 쓰는 동안 다른 한 작업만 대기 | 첫 작업이 안쪽 연결을 반납해 둘 다 성공 |

이 예의 최소 연결 수는 `2 × (2 − 1) + 1 = 3`이다. HikariCP의 `T × (C − 1) + 1`은 최대 T개 작업이 각각 최대 C개 연결을 보유할 때 모든 작업이 두 번째 연결을 기다리며 동시에 막히는 상황을 피할 수 있는 하한이다. DB 처리량을 최대로 만드는 풀 크기는 별도로 측정한다.

## 관련 개념
- [읽기와 쓰기 분리](읽기와%20쓰기%20분리.md)
- [리플리케이션](../복제와%20분산/리플리케이션.md)
- [트랜잭션 격리 수준](../트랜잭션과%20동시성%20제어/트랜잭션%20격리%20수준.md)

## 참고 자료

- [HikariCP 7.1.0 README](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/README.md) — 파라미터 기본값·close·keepalive·maxLifetime.
- [HikariCP Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) — 경험식, pool-locking을 피하는 최소 수량과 DB 처리량을 위한 풀 산정.
- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment) — v1.37 롤링 배포의 `maxSurge`와 종료 유예 중 추가 Pod.
- [Spring Framework 7.0.9 LazyConnectionDataSourceProxy](https://docs.spring.io/spring-framework/docs/7.0.9/javadoc-api/org/springframework/jdbc/datasource/LazyConnectionDataSourceProxy.html) — Spring 트랜잭션과 read-only 연결.
- [HikariCP FAQ](https://github.com/brettwooldridge/HikariCP/wiki/FAQ) — SQL로 바꾼 세션 격리 수준이 다음 대여자에게 남는 원인.
- [HikariCP 7.1.0 Pool MXBean](https://raw.githubusercontent.com/brettwooldridge/HikariCP/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/HikariPoolMXBean.java) — 대여 중인 연결과 대여 대기 스레드 지표.
- [HikariCP 7.1.0 ProxyConnection](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java) — JDBC setter 호출로 변경한 상태를 반납 때 복원.
- [HikariCP 7.0.2 ProxyLeakTask](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.0.2/src/main/java/com/zaxxer/hikari/pool/ProxyLeakTask.java) — 생성 시 스택 확보, `run()`의 경고, `cancel()`의 반환 로그; 강제 회수·SQL 취소 기능 없음.
- [HikariCP 7.1.0 Changes](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-7.1.0/CHANGES#L2-L5) — ConcurrentBag의 가상 스레드 yield 반복 수정.
