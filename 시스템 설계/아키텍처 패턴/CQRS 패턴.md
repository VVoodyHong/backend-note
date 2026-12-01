---
category: "시스템 설계/아키텍처 패턴"
tags: ["system-design", "cqrs", "event-sourcing", "ddd", "read-model", "spring"]
aliases: ["CQRS", "Command Query Responsibility Segregation"]
updated: 2026-12-01
---

# CQRS 패턴

## 핵심 정의
CQRS(Command Query Responsibility Segregation)는 변경 요청을 처리하는 명령(command) 모델과 화면이나 API에 데이터를 제공하는 조회(query) 모델을 분리하는 방식이다. 쓰기 모델은 업무 규칙을 확인하고 상태를 바꾼다. 읽기 모델(read model, projection)은 조회 조건에 맞게 데이터를 구성한다. 같은 DB 안에서 모델을 나누거나 별도 저장소에 읽기 모델을 구축할 수 있다.

[[이벤트 소싱]]은 상태가 어떻게 바뀌었는지를 이벤트로 저장한다. CQRS에서 현재 주문을 일반 테이블에 저장하고 목록만 별도 모델로 구성할 수도 있다.

## 동작 원리 / 구조

주문 42를 생성하고 주문 목록을 여는 과정을 따라가 보자. 아래는 쓰기 모델을 커밋한 뒤 이벤트를 전달해 별도 읽기 DB를 갱신하는 경우다. 릴레이(relay)는 저장된 이벤트를 브로커로 보내고, 프로젝터(projector)는 받은 이벤트로 목록을 갱신한다.

```mermaid
flowchart TD
    accTitle: 주문 생성과 목록 조회 경로
    accDescr: 쓰기 트랜잭션이 주문과 아웃박스를 함께 저장한다. 릴레이가 보낸 이벤트를 프로젝터가 반영하면 목록 조회에서 주문이 보인다.
    Cmd["주문 42 생성 요청"] --> Save["한 트랜잭션으로 저장"]
    subgraph WriteDB["쓰기 DB"]
        State[("주문 42")]
        Outbox[("발행할 이벤트")]
    end
    Save --> State
    Save --> Outbox
    Outbox --> Relay["릴레이"]
    Relay --> Broker["메시지 브로커"]
    Broker --> Projector["프로젝터"]
    Projector --> ReadDB[("목록용 읽기 DB")]
    Query["주문 목록 조회"] --> ReadDB
```

| 비동기 갱신 예시 | 쓰기 DB | 목록용 읽기 DB |
|---|---|---|
| 주문 42 생성 커밋 | 주문 42와 발행할 이벤트가 함께 저장됨 | 아직 주문 42 없음 |
| 릴레이가 이벤트 전달 | 주문 42 저장됨 | 프로젝터가 처리하기 전에는 주문 42 없음 |
| 프로젝터가 반영 완료 | 주문 42 저장됨 | 주문 42 조회 가능 |

### 단계별 구현 수준

1. **논리적 분리만**: 같은 DB, 같은 테이블이지만 쓰기 서비스 클래스와 읽기 서비스 클래스(또는 커맨드 DTO와 쿼리 DTO)를 명시적으로 분리한다. 복잡한 인프라 없이도 코드 레벨의 책임 분리 이점을 얻는다.
2. **모델 분리**: 같은 DB 안에 쓰기용 정규화 테이블과 읽기용 비정규화 뷰/구체화 뷰(materialized view)를 별도로 둔다.
3. **저장소 분리**: 쓰기는 RDBMS(트랜잭션, 정합성 중심), 읽기는 다른 종류의 저장소(Elasticsearch, Redis, 비정규화된 조회 전용 RDBMS 등)로 분리하고, 도메인 이벤트를 매개로 비동기 동기화한다. [[읽기와 쓰기 분리]]의 복제(replication) 기반 분리와는 달리, CQRS는 스키마 자체가 다를 수 있다는 점이 핵심 차이다.

### Spring 기반 예시(같은 DB에서 동기 프로젝션)

각 public 클래스는 별도 파일에 두며 도메인 DTO·리포지토리는 프로젝트 타입이다. Spring Framework 7.1.0에서 기본 동기 이벤트 멀티캐스터(multicaster), `@EnableTransactionManagement`, 동일한 트랜잭션 매니저와 DB를 전제로 두 모델을 한 트랜잭션에서 갱신한다. `MANDATORY`인 프로젝터는 기존 트랜잭션이 없으면 실패한다. 기본 예외 전파에서 프로젝터의 저장 실패가 런타임 예외로 전달되면 쓰기 모델도 롤백된다. 이벤트에 필요한 주문 ID는 `save()`가 반환할 때 확보돼 있다고 가정한다.

```java
// Command 측
@Service
public class OrderCommandService {
    private final OrderRepository orderRepository; // 정규화된 쓰기 모델
    private final ApplicationEventPublisher events;
    public OrderCommandService(
            OrderRepository orderRepository,
            ApplicationEventPublisher events) {
        this.orderRepository = orderRepository;
        this.events = events;
    }

    @Transactional
    public void createOrder(CreateOrderCommand cmd) {
        Order saved = orderRepository.save(Order.create(cmd));
        events.publishEvent(new OrderCreatedEvent(saved.getId(), saved.getItems()));
    }
}

// Query 측 - 별도의 비정규화된 조회 전용 모델
@Service
public class OrderQueryService {
    private final OrderSummaryReadRepository readRepository; // 조회 전용, JOIN 없는 평탄화된 뷰

    public OrderQueryService(OrderSummaryReadRepository readRepository) {
        this.readRepository = readRepository;
    }
    public OrderSummaryView getOrderSummary(String orderId) {
        return readRepository.findByOrderId(orderId);
    }
}

// Projection 갱신 - 이벤트 구독
@Component
public class OrderProjector {
    private final OrderSummaryReadRepository readRepository;

    public OrderProjector(OrderSummaryReadRepository readRepository) {
        this.readRepository = readRepository;
    }
    @EventListener
    @Transactional(propagation = Propagation.MANDATORY)
    public void on(OrderCreatedEvent event) {
        readRepository.save(OrderSummaryView.from(event));
    }
}
```

위 코드는 주문 42와 목록 행을 한 트랜잭션에서 커밋한다. 목록을 나중에 갱신하는 구조로 옮기면 주문이 확정된 직후에도 조회 모델에는 42가 없을 수 있다.

- 단순 `@Async` 리스너는 주문 커밋 전에 실행될 수 있고, 프로세스 종료로 작업을 잃을 수도 있다.
- 커밋 뒤 같은 프로세스에서 후속 DB 쓰기를 하려면 `@TransactionalEventListener`의 기본 단계인 `AFTER_COMMIT`에서 리스너가 별도 트랜잭션에서 저장하도록 구성한다. 예를 들어 `REQUIRES_NEW` 메서드에 위임할 수 있다. 예제의 `MANDATORY`를 그대로 둔 리스너에 애너테이션만 바꾸면 Spring Framework 7.1.0은 등록 시 이 조합을 거부한다.
- 주문 커밋 직후 프로세스가 멈춰도 전달을 이어 가려면 아웃박스와 재시도·중복 처리를 설계한다. Java에서 CQRS와 이벤트 소싱을 함께 지원하는 도구로는 Axon Framework 5.0이 있다.

## 실무 관점

### 프로젝터의 중복·순서·재구축 계약

[[트랜잭셔널 아웃박스]]는 쓰기 상태와 발행할 이벤트의 원자적 기록을 해결하지만, 읽기 모델이 정확히 한 번 갱신되는 것까지 보장하지 않는다. 아래는 중복 전달과 순서 변경을 견디기 위한 설계 기준이다.

- 이벤트 ID의 처리 기록과 읽기 모델 갱신을 같은 트랜잭션에 넣는다. 처리 기록만 먼저 확정하면 재전달을 무시하면서 실제 갱신이 빠질 수 있고, 갱신만 먼저 확정하면 중복 가산될 수 있다.
- 집계 루트(aggregate)별 버전을 사용하되 이벤트 의미를 구분한다. 완전한 최신 상태를 담은 이벤트는 더 오래된 버전을 무시하는 정책을 쓸 수 있지만, 수량 증감 같은 델타(delta) 이벤트에서 버전이 건너뛰면 재시도·누락 복구가 필요하다. 전역 순서는 대부분의 프로젝션에 불필요하다.
- 삭제 이벤트와 백필이 경합하면 삭제한 데이터가 되살아날 수 있다. 삭제 버전이나 삭제 표식(tombstone), 일관된 스냅샷과 이후 변경의 경계를 정의하고 새 모델을 검증한 뒤 전환한다.

주문 42의 목록 수량이 2개, 반영 버전이 5라면 다음 델타 이벤트를 버전별로 판단한다. `v6`은 수량 1개 추가, `v7`은 2개 추가라고 하자.

| 먼저 받은 이벤트 | 현재 버전 | 목록 변경 | 이유 |
|---|---:|---|---|
| v7 | 5 | 보류 · 수량 2 유지 | 선행 v6이 빠져 있다. |
| v6 | 5 | 수량 3, 버전 6 | 직전 버전이 맞는다. |
| 재전달된 v7 | 6 | 수량 5, 버전 7 | 이제 선행 변경을 반영했다. |
| 같은 v7 재전달 | 7 | 수량 5 유지 | 이미 처리한 이벤트다. |

주문 42와 43이 모두 v5일 수 있으므로 **주문 ID와 직전 버전을 함께** 검사한다. PostgreSQL 19에서 주문 42의 v6 이벤트(수량 +1)를 처리하는 조건부 갱신 예다. 콜론으로 시작하는 이름은 애플리케이션이 바인딩할 값이다.

```sql
UPDATE order_summary
SET quantity = quantity + :delta, version = :event_version
WHERE order_id = :order_id
  AND version = :event_version - 1
RETURNING version;
```

`READ COMMITTED`에서 다른 갱신이 먼저 커밋되면 기다리던 문장이 조건을 다시 평가한다. 결과가 0행이면 대상 주문, 저장된 버전, 처리한 이벤트 ID를 확인한다. 선행 이벤트가 누락됐다면 이벤트 ID 선점도 함께 롤백해야 재전달 때 다시 처리할 수 있다. 완전한 최신 상태를 담은 이벤트라면 중간 델타를 기다리지 않고 더 큰 버전을 적용하는 설계도 가능하다.

소비 오프셋만으로 읽기 모델 갱신의 원자성을 보장할 수 없다. 저장소가 중복 기록과 상태 갱신을 한 트랜잭션으로 지원하지 않으면 두 효과를 함께 보장할 수 있는 원자적 쓰기 경계를 먼저 정한다.

### 주문 목록을 별도로 운영할 때 확인할 것

주문 상세는 한 건의 상태를 보지만 검색 화면은 여러 주문을 고객·기간·결제 상태로 묶어 보여 준다. 조회용 모델을 따로 만들면 이 질의를 단순화할 수 있다. 조회 요구가 같은 테이블·인덱스로 충족된다면 분리했을 때의 이득도 작다.

- **생성 직후의 화면**은 방금 접수한 주문을 어떻게 보여 줄지 정한다. 목록에 아직 반영되지 않았을 때 사용자가 다시 주문하는 상황까지 생각한다.
- **운영 지표**에는 이벤트 발행부터 읽기 모델 반영까지 걸린 시간과 실패한 이벤트를 남긴다. 지연이 작아도 잘못된 값이 저장될 수 있으므로 같은 버전의 수량과 금액도 대조한다.
- **읽기 모델을 교체할 때**는 새 스키마에 데이터를 채우고 그동안의 변경을 따라잡은 뒤 조회 경로를 전환한다. 현재 상태에서 읽기 모델을 만들 수 있으면 스냅샷과 이후 변경으로 재구축할 수 있다. 전체 이벤트 이력이 필요한지는 읽기 모델의 목적에 달려 있다.

## 심화 Q&A

### Q. CQRS를 적용했는데 사용자가 "방금 등록한 데이터가 목록에 안 보인다"고 문의한다. 어떻게 대응하는가?
먼저 주문 생성 응답이 성공했을 때 읽기 모델도 함께 커밋되는 구조인지 확인한다. 같은 DB에서 두 모델을 한 트랜잭션으로 갱신한다면 복제본 조회나 캐시 등 실제 읽기 경로를 살핀다.

비동기 프로젝션이라면 다음 화면이 무엇을 보장해야 하는지에 따라 선택한다.

- **방금 생성한 주문만 보여준다.** 생성 응답에 확정된 주문을 담아 화면에 표시하거나 그 주문에 한해 쓰기 모델을 조회한다. 낙관적 UI라면 처리 중과 확정을 구분한다.
- **목록에 반영된 뒤 보여준다.** 생성 응답에 주문 버전을 담고, 읽기 모델의 해당 주문 버전이 그 값에 도달할 때까지 제한 시간 안에서 기다린다. 기한이 지나면 갱신 중임을 표시한다.

### Q. CQRS와 단순한 읽기 replica(read replica) 분리는 어떻게 다른가?
읽기 replica는 [[읽기와 쓰기 분리]]에서 다루듯 같은 스키마를 물리적으로 복제해 읽기 트래픽을 분산하는 것으로, 데이터 모델 자체는 쓰기와 동일하다. CQRS는 스키마 자체가 다를 수 있다는 점이 핵심이다. 읽기 모델은 여러 테이블을 미리 조인/집계해 비정규화한 형태, 혹은 아예 다른 종류의 저장소(검색 엔진, 캐시)일 수 있다. 즉 replica는 "같은 모델의 복사본"이고 CQRS는 "다른 목적에 맞춘 별도 모델"이다.

### Q. 이벤트 소싱 없이도 CQRS를 구현할 수 있는가? 그 경우 read model은 어떻게 갱신하는가?
가능하다. 쓰기 모델이 상태를 갱신할 때 [[트랜잭셔널 아웃박스]] 패턴으로 변경 이벤트를 신뢰성 있게 발행하고, 이를 구독하는 프로젝터가 읽기 모델을 갱신하는 방식이 일반적이다. 혹은 CDC(Change Data Capture)로 쓰기 DB의 변경 로그를 직접 읽어 읽기 모델에 반영할 수도 있다. 이벤트 소싱처럼 이벤트가 "유일한 진실"일 필요는 없고, 현재 상태를 저장하는 쓰기 DB가 여전히 source of truth이며 이벤트는 단지 read model 동기화 신호 역할만 한다.

### Q. 읽기 모델을 여러 개(예: 목록용, 검색용, 통계용) 두면 어떤 문제가 생기는가?
주문 42의 쓰기 버전이 8이고 목록은 v8, 검색은 v7까지 반영했다면, 한 사용자가 본 두 화면에서 서로 다른 상태가 보일 수 있다. 목록 프로젝터의 지연만 감시하면 검색 지연을 놓친다. 모델별 진행 위치와 실패 이벤트를 기록하고, 사용자가 어떤 화면에서 어떤 버전을 봤는지 추적한다. 각 모델의 독립된 조회·복구 요구가 그 유지 비용을 정당화하는지도 살핀다.

### Q. read model이 write model과 어긋났다는 것을 어떻게 감지하고 복구하는가?
읽기 모델이 늦는지, 이미 처리한 버전의 *내용*이 틀렸는지 구분한다. 전자는 이벤트 발행에서 반영까지의 지연으로 보고, 후자는 같은 버전의 핵심 필드를 쓰기 모델과 대조한다.

재구축할 때는 별도 읽기 모델에 스냅샷과 그 이후의 이벤트를 적용한다. 이벤트를 보관하지 않는 설계라면 쓰기 DB의 일관된 스냅샷과 이후 변경을 추적하는 백필 경계가 필요하다. 새 모델을 대조한 뒤 조회 경로를 바꾸면 재구축 중에도 기존 목록을 제공할 수 있다.

예를 들어 PostgreSQL 19에서 백필이 주문 42의 v7을 읽은 직후, 라이브 프로젝터가 v8 삭제를 처리했다고 하자. 같은 v7 백필을 나중에 적용하고 주문이 다시 보이는지 비교했다.

| v8을 반영한 방식 | 뒤늦은 v7 백필 결과 |
|---|---|
| 읽기 모델의 행을 물리적으로 삭제 | 충돌할 행이 없어 v7이 새로 삽입된다. 주문이 다시 보인다. |
| 행에 삭제 표식과 버전 8을 보존 | 기존 버전보다 클 때만 갱신하므로 v7은 건너뛴다. 주문은 숨겨진다. |

두 경우 모두 같은 조건부 `INSERT … ON CONFLICT DO UPDATE`를 썼다. 삭제 표식을 치우려면 그 버전보다 오래된 백필이나 재전달이 도착할 수 있는 기간을 먼저 정한다.

### Q. 명령(Command)과 쿼리(Query)를 물리적으로 다른 마이크로서비스로 분리하는 것이 항상 옳은가?
아니다. 서비스를 분리하면 네트워크 홉이 늘고 배포/운영 단위가 늘어나 복잡도가 커진다. 읽기와 쓰기의 트래픽 규모나 확장 요구가 비슷한 수준이라면 굳이 서비스를 나눌 이유가 없고, 같은 서비스 안에서 커맨드 핸들러와 쿼리 핸들러 클래스만 분리하는 논리적 CQRS로 충분한 경우가 많다. 서비스 분리는 읽기 트래픽이 쓰기 트래픽보다 압도적으로 많아 독립적으로 스케일링해야 하거나, 읽기 모델의 저장 기술 자체가 달라야 할 때(예: 검색엔진 필요) 정당화된다.

## 관련 개념

- [이벤트 소싱](../../메시지%20큐/이벤트%20기반%20아키텍처/이벤트%20소싱.md)
- [트랜잭셔널 아웃박스](../../메시지%20큐/이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md) — 주문 커밋은 끝났는데 조회 모델을 갱신할 이벤트가 발행되지 않는 구간을 다룬다.
- [읽기와 쓰기 분리](../../데이터베이스/운영/읽기와%20쓰기%20분리.md) — 같은 데이터의 복제본이 늦는 경우와 별도 조회 모델의 갱신이 늦는 경우를 비교한다.
- [SAGA 패턴](../../메시지%20큐/이벤트%20기반%20아키텍처/SAGA%20패턴.md)

## 참고 자료

- [Azure CQRS Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) — 공유 DB/분리 DB 모델·장단점·이벤트 소싱 독립성; 분리 저장소·outbox·멱등 소비자 설계.
- [Spring Data Commons 4.2.0 CrudRepository](https://raw.githubusercontent.com/spring-projects/spring-data-commons/4.2.0/src/main/java/org/springframework/data/repository/CrudRepository.java) — `save()`가 반환한 인스턴스를 이후 처리에 사용하는 계약.
- [Spring ApplicationContext Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html) — Framework 7.1.0의 기본 동기 이벤트 전달과 발행자 트랜잭션 문맥.
- [Spring Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — Framework 7.1.0의 트랜잭션 완료 단계별 이벤트 처리.
- [Axon Framework 5.0](https://docs.axoniq.io/axon-framework-reference/5.0/) — CQRS·이벤트 소싱 지원 범위.
- [AWS Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — outbox 전달의 중복·순서 주의사항.
- [PostgreSQL 19 Transaction Isolation](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-READ-COMMITTED) — `READ COMMITTED`에서 동시 갱신 후 `WHERE` 조건 재판정.
- [PostgreSQL 19 INSERT](https://www.postgresql.org/docs/19/sql-insert.html) — 충돌 시 조건부 갱신과 `RETURNING`에 포함되는 행.
