---
category: "시스템 설계/아키텍처 패턴"
tags: ["system-design", "cqrs", "event-sourcing", "domain-driven-design", "read-model", "spring"]
aliases: ["CQRS", "Command Query Responsibility Segregation"]
updated: 2026-12-20
---

# CQRS 패턴

## 핵심 정의
CQRS(Command Query Responsibility Segregation)는 데이터를 바꾸는 명령(command)과 데이터를 읽는 조회(query)에 각각 알맞은 모델을 두는 방식이다. 예를 들어 주문 42에 상품을 추가할 때는 **상품별 수량과 주문 상태**로 추가가 가능한지 판단한다. 주문 목록에는 **주문 번호와 총수량**만 있으면 된다.

두 모델은 같은 DB의 현재 주문을 바탕으로 만들 수도 있고, 변경이 일어날 때마다 조회용 목록을 미리 갱신할 수도 있다. 주문과 목록을 [[#목록을 저장하다 실패하면 주문 42도 사라질까?|같은 트랜잭션에서 저장하는지]]에 따라 목록 쓰기에 실패했을 때 남는 기록이 달라진다.

## 동작 원리 / 구조

주문 42와 발행할 이벤트를 한 트랜잭션에 저장한다. 릴레이(relay)가 발행 대기 테이블(아웃박스)에서 이벤트를 읽어 메시지 브로커에 보낸다. 프로젝터(projector)는 이 이벤트를 받아 별도 DB의 주문 목록을 갱신한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 27
    nodeSpacing: 18
---
flowchart TD
    accTitle: 주문 생성과 목록 조회 경로
    accDescr: 쓰기 트랜잭션이 주문 42와 아웃박스 이벤트를 함께 저장한다. 릴레이가 이벤트를 브로커로 보내고 프로젝터가 읽기 DB에 반영하면, 목록 조회에서 주문 42가 보인다.
    Cmd["주문 42 생성"] -->|한 트랜잭션| WriteDB[("쓰기 DB<br/>주문 + 아웃박스")]
    WriteDB -->|릴레이 발행| Broker["메시지 브로커"]
    Broker -->|프로젝터 반영| ReadDB[("목록용 읽기 DB")]
    Query["주문 목록 조회"] --> ReadDB
```

| 비동기 갱신 예시 | 쓰기 DB | 목록용 읽기 DB |
|---|---|---|
| 주문 42 생성 커밋 | 주문 42와 발행할 이벤트가 함께 저장됨 | 아직 주문 42 없음 |
| 릴레이가 이벤트 전달 | 주문 42 저장됨 | 프로젝터가 처리하기 전에는 주문 42 없음 |
| 프로젝터가 반영 완료 | 주문 42 저장됨 | 주문 42 조회 가능 |

### 단계별 구현 수준

주문 모델에서 목록에 필요한 값만 뽑아 만든 결과를 프로젝션(projection)이라고 한다. **총수량을 언제 계산할지**에 따라 같은 목록도 다르게 구현할 수 있다.

1. **같은 테이블을 읽는다.** 주문 변경 로직은 상품별 수량을 저장하고, 조회 전용 쿼리는 주문별로 합산해 목록 모델을 만든다.
2. **같은 DB에 결과를 저장한다.** 목록 테이블을 주문과 함께 갱신하거나, 쿼리 결과를 저장하는 구체화 뷰(materialized view)를 주기적으로 갱신한다. 같은 DB 안에서도 갱신 시점에 따라 목록이 늦을 수 있다.
3. **조회 저장소를 따로 둔다.** 위 그림처럼 주문 이벤트를 전달해 검색 인덱스나 별도 DB의 목록을 바꾼다. 조회 부하를 독립적으로 처리할 수 있고, 전달 지연과 누락에 대비해야 한다.

#### 같은 DB의 구체화 뷰를 갱신할 때

PostgreSQL 19.0에서 **갱신 방식마다 뷰를 새로 준비했다.** 주문 41만 있을 때 구체화 뷰 `order_list`를 만들고 뷰의 `order_id`에 `UNIQUE` 인덱스를 뒀다. 원본에 주문 42를 추가해 커밋하면 원본은 두 건, 뷰는 한 건이다.

세션 A가 `REFRESH MATERIALIZED VIEW`를 실행한 뒤 커밋을 보류했다. 세션 B에서 `READ COMMITTED`로 뷰의 주문 ID와 `COUNT(*)`를 조회했다.

| 갱신 방식 | 갱신 커밋 전 조회 | 갱신 커밋 뒤 |
|---|---|---|
| 일반 갱신 | 조회가 잠금 대기 | 대기하던 조회가 주문 41·42, 2행 반환 |
| `CONCURRENTLY` | 주문 41, 1행 반환 | 새 조회가 주문 41·42, 2행 반환 |

일반 갱신 중에는 `AccessExclusiveLock` 때문에 조회가 대기했다. `pg_locks`와 `pg_blocking_pids()`로 확인했다. `CONCURRENTLY`의 `ExclusiveLock`은 일반 조회의 `AccessShareLock`과 공존할 수 있다. 이 옵션은 이미 채운 뷰에만 쓴다. `order_id`처럼 열 이름만 쓰고 모든 행을 포함하는 `UNIQUE` 인덱스도 필요하다.

### Spring 기반 예시(같은 DB에서 동기 프로젝션)

주문 42에 상품 두 종류가 한 개씩 있다. 이번에는 주문과 목록을 같은 트랜잭션에서 저장한다. 정상적으로 커밋하면 목록에서 주문 42와 총수량 2를 읽을 수 있어야 한다.

Spring Framework 7.1.1의 `@EnableTransactionManagement`와 기본 동기 이벤트 전달을 사용한다. 세 빈은 같은 트랜잭션 매니저와 DB를 쓰고 각 클래스는 별도 파일에 둔다. 주문·이벤트·목록 타입과 두 저장소는 프로젝트에서 제공한다.

**1. 주문을 저장하고 이벤트를 발행한다.** 서비스 빈의 `createOrder`를 호출하면 `save()`가 반환한 주문에서 ID와 상품 목록을 꺼내 이벤트에 담는다.

```java
@Service
public class OrderCommandService {
    private final OrderRepository orderRepository;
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
        var event = new OrderCreatedEvent(saved.getId(), saved.getItems());
        events.publishEvent(event);
    }
}
```

**2. 주문 트랜잭션에서 목록을 갱신한다.** `publishEvent`가 돌아오기 전에 리스너가 실행된다. `OrderSummaryView.from`은 두 상품의 수량을 더한다. `MANDATORY`는 참여할 트랜잭션이 없으면 호출을 거절한다.

```java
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

**3. 커밋 뒤 목록에서 읽는다.** `getOrderSummary("42")`는 목록에 저장한 총수량 2를 읽는다. 상품별 수량을 다시 합산할 필요가 없다. 새 DB에서 두 번째 상품의 수량만 2로 바꿔 실행하자 상품은 여전히 두 종류였지만 목록의 총수량은 `1 + 2 = 3`이었다.

```java
@Service
public class OrderQueryService {
    private final OrderSummaryReadRepository readRepository;

    public OrderQueryService(OrderSummaryReadRepository readRepository) {
        this.readRepository = readRepository;
    }
    public OrderSummaryView getOrderSummary(String orderId) {
        return readRepository.findByOrderId(orderId);
    }
}
```

#### 목록을 저장하다 실패하면 주문 42도 사라질까?

주문 생성 이벤트를 받은 리스너가 같은 DB의 목록 테이블에 주문 42를 추가한 직후 `IllegalStateException`을 던졌다. Spring Framework 7.1.1의 `DataSourceTransactionManager`와 H2 2.5.252에서 호출이 끝난 뒤 두 테이블을 읽었다. 예외가 없을 때는 두 방식 모두 양쪽에 42가 남았다.

| 리스너가 실패한 시점 | 주문 | 목록 | 주문 생성 호출 |
|---|---|---|---|
| 주문과 같은 트랜잭션 안 | 없음 | 없음 | 예외 전파 |
| 주문 커밋 후 별도 트랜잭션 안 | 42 | 없음 | 정상 반환 |

두 번째 행은 `@TransactionalEventListener`의 기본 단계인 `AFTER_COMMIT`과 `REQUIRES_NEW`를 함께 썼다. 주문은 이미 커밋됐다. 목록 쓰기만 롤백되고, 스프링은 완료 콜백에서 예외를 로그에 남겼다. 이 경우 **목록 갱신만 복구**해야 한다. 위 코드에서 `MANDATORY`를 유지한 채 리스너 애너테이션만 바꾸면 등록 단계에서 실패한다.

단순히 `@Async`로 넘기면 주문 커밋 전에 실행될 수도 있다. [[Spring Event와 비동기 처리#제출이 거부된 주문은 DB에 남을까?|실행기가 작업을 거절하는 시점]]도 확인한다. 주문 커밋 직후 프로세스가 멈춰도 갱신을 이어 가려면 아웃박스와 재시도·중복 처리를 설계한다.

## 실무 관점

### 프로젝터의 중복·순서·재구축 계약

[[트랜잭셔널 아웃박스#주문과 함께 커밋할 아웃박스 행|주문과 이벤트를 함께 기록]]해도 같은 이벤트가 프로젝터에 두 번 도착할 수 있다. 아래는 중복 전달과 순서 변경을 견디기 위한 설계 기준이다.

- [[#Q. 검색이 처음 받은 이벤트를 왜 중복으로 건너뛸까?|프로젝터별 이벤트 처리 기록]]과 읽기 모델 갱신을 같은 트랜잭션에 넣는다. 처리 기록만 먼저 확정하면 재전달을 무시하면서 실제 갱신이 빠질 수 있고, 갱신만 먼저 확정하면 중복 가산될 수 있다.
- 주문마다 버전 순서를 확인한다. 전체 상태를 담은 최신 이벤트를 반영했다면 이전 버전을 무시할 수 있다. 수량의 변화분만 담은 델타(delta) 이벤트라면 건너뛴 버전부터 복구한다.
- 과거 데이터로 새 모델을 채우는 백필(backfill) 중에는 삭제된 행이 되살아날 수 있다. [[#Q. 읽기 모델이 늦는 경우와 내용이 틀린 경우를 어떻게 구별할까?|삭제 버전을 남기는 경우]]와 비교한다.

주문 42의 목록 수량은 2개, 반영 버전은 5다. 여기서는 **버전마다 델타 이벤트가 한 건씩** 오고, 나중 버전을 보류해도 앞선 이벤트를 받을 수 있다. `v6`은 수량 1개 추가, `v7`은 2개 추가라고 하자.

| 도착 순서 | 처리 전 | 처리 후 | 판정 |
|---|---|---|---|
| ① v7 | v5 · 2개 | v5 · 2개 | v6 누락으로 보류 |
| ② v6 | v5 · 2개 | v6 · 3개 | 1개 추가 |
| ③ v7 | v6 · 3개 | v7 · 5개 | 2개 추가 |
| ④ v7 | v7 · 5개 | v7 · 5개 | 중복으로 무시 |

주문 42와 43이 모두 v5일 수 있으므로 **주문 ID와 직전 버전을 함께** 검사한다. PostgreSQL 19에서 주문 42의 v6 이벤트(수량 +1)를 처리하는 조건부 갱신 예다. 콜론으로 시작하는 이름은 애플리케이션이 바인딩할 값이다.

```sql
UPDATE order_summary
SET quantity = quantity + :delta, version = :event_version
WHERE order_id = :order_id
  AND version = :event_version - 1
RETURNING version;
```

`READ COMMITTED`에서 다른 갱신이 먼저 커밋되면 기다리던 문장이 조건을 다시 평가한다. 결과가 0행이면 대상 주문과 현재 버전, 처리한 이벤트 ID를 확인한다. 표의 ①과 ④에 이 SQL만 적용하면 모두 0행이다. ①은 나중에 다시 처리해야 하고 ④는 이미 처리했다.

위 순서에서 **첫 v7을 처리했다고 기록**하면 어떻게 될까? PostgreSQL 19.0에서 v7의 이벤트 ID를 선점하고 갱신이 0행인데도 커밋하자 이후 v7은 모두 중복으로 걸러졌다. 목록은 v6의 수량 3에서 멈췄다. 첫 v7의 ID 선점까지 함께 롤백하자 재전달 때 표처럼 수량 5에 도달했다.

소비 오프셋만으로 목록 반영 여부를 알 수는 없다. 처리 기록과 목록 갱신을 함께 확정할 수 있는지 저장소에서 확인한다.

### 주문 목록을 별도로 운영할 때 확인할 것

주문 상세는 한 건의 상태를 보지만 검색 화면은 여러 주문을 고객·기간·결제 상태로 묶어 보여 준다. 조회용 모델을 따로 만들면 이 질의를 단순화할 수 있다. 조회 요구가 같은 테이블·인덱스로 충족된다면 분리했을 때의 이득도 작다.

- **생성 직후의 화면**에서는 [[#Q. 방금 생성한 주문 42가 목록에 없다면 어디부터 볼까?|목록에 보이지 않는 주문]]을 사용자가 다시 접수하지 않도록 처리 중과 확정 상태를 구분한다.
- **반영 지연**은 주문 커밋부터 발행까지, 발행부터 목록 갱신까지 나눠 잰다. 갱신을 마친 건만 재면 발행을 기다리는 주문이나 처리에 실패한 이벤트가 빠진다. 미반영 주문의 최장 대기 시간과 처리 실패 건수도 확인한다.
- **읽기 모델을 교체할 때**는 새 모델이 변경을 따라잡았는지, [[#Q. 읽기 모델이 늦는 경우와 내용이 틀린 경우를 어떻게 구별할까?|같은 버전에서 수량과 삭제 여부도 일치하는지]] 확인한 뒤 전환한다. 현재 상태로 재구축할 수 있다면 스냅샷과 그 이후의 변경만 있으면 된다.

## 심화 Q&A

### Q. 방금 생성한 주문 42가 목록에 없다면 어디부터 볼까?
먼저 **주문 자체가 저장됐는지** 확인한다. [[HTTP 메서드와 상태 코드#202 응답과 비동기 작업 완료는 다른 상태다|202로 생성 요청만 접수]]했다면 작업이 아직 대기 중일 수 있다.

주문과 목록을 함께 커밋했다면 조회에 사용한 복제본이나 캐시를 확인한다. 비동기 프로젝션이라면 주문 42의 이벤트가 발행됐는지, 목록 프로젝터가 받아서 반영했는지 차례로 본다.

**처리 기록이 있어도 목록을 대조한다.** 앞의 [[#프로젝터의 중복·순서·재구축 계약|수량 변경 예제]]에서는 v7의 처리 기록만 남긴 탓에 같은 이벤트가 다시 와도 목록은 v6에 머물렀다.

목록에 아직 반영되지 않았다면 화면에서 보장할 범위를 정한다.

- **방금 생성한 주문만 보여준다.** 생성 응답에 확정된 주문을 담아 화면에 표시하거나 그 주문에 한해 쓰기 모델을 조회한다. 낙관적 UI라면 처리 중과 확정을 구분한다.
- **목록에 반영된 뒤 보여준다.** 생성 응답에 주문 버전을 담고, 읽기 모델의 해당 주문 버전이 그 값에 도달할 때까지 제한 시간 안에서 기다린다. 기한이 지나면 갱신 중임을 표시한다.

### Q. 읽기 복제본을 두면 CQRS가 되는가?
같은 상품 행을 다른 서버의 읽기 복제본(read replica)에서 조회해도 **조회 모델**은 그대로다. 한 서버에서도 주문 변경은 상품별로 처리하고 조회는 [[#단계별 구현 수준|주문별 총수량을 보여 주는 모델]]로 분리하면 CQRS를 적용할 수 있다.

둘을 함께 쓰면 주문 42의 목록 갱신이 먼저 끝나도 [[읽기와 쓰기 분리#복제 위치 대기와 실제 읽기 경계|복제본에 그 변경이 반영될 때]]까지 총수량이 다를 수 있다.

### Q. 이벤트 소싱 없이도 CQRS의 읽기 모델을 갱신할 수 있을까?
현재 주문을 원본으로 삼으면 된다. 앞 예제처럼 같은 트랜잭션에서 목록을 갱신하거나, 아웃박스나 변경 데이터 캡처(Change Data Capture, CDC) 등으로 변경분을 따로 전달한다. [[이벤트 소싱]]은 변경 이력을 원본으로 삼는다. Axon Framework 5.0은 두 패턴을 지원한다.

### Q. 검색이 처음 받은 이벤트를 왜 중복으로 건너뛸까?
여러 프로젝터가 한 테이블에 이벤트 ID만 기록하면 목록에 반영한 이벤트를 검색도 처리했다고 오인할 수 있다.

PostgreSQL 19.0에서 주문 42의 목록과 검색을 v7로 두고 v8 이벤트 `E8`을 목록 → 검색 → 목록 순으로 전달했다. `INSERT … ON CONFLICT DO NOTHING RETURNING`으로 처리 기록을 추가한 경우에만 같은 트랜잭션에서 각자 모델을 갱신한다.

| 처리 기록의 기본 키 | 목록 첫 수신 | 검색 첫 수신 | 목록 재수신 |
|---|---|---|---|
| 이벤트 ID | v8 | **v7 유지** | 건너뜀 |
| 프로젝터와 이벤트 ID | v8 | v8 | 건너뜀 |

`(목록, E8)`과 `(검색, E8)`을 구별하면 두 모델 모두 한 번씩 반영한다. 검색이 v7에 머물렀다면 전달 지연 외에 처리 기록의 키도 확인한다.

### Q. 읽기 모델이 늦는 경우와 내용이 틀린 경우를 어떻게 구별할까?
먼저 주문 42의 버전을 대조한다. 둘 다 v8이라도 수량과 금액, 삭제 여부까지 비교한다. 지연이 0이어도 값은 틀릴 수 있다.

이번에는 주문 42의 v8이 **삭제**를 뜻한다고 하자. PostgreSQL 19에서 백필이 v7을 읽고, 실시간 프로젝터가 삭제를 반영한 뒤에야 그 v7을 쓰면 어떻게 될까?

| v8을 반영한 방식 | 뒤늦은 v7 백필 결과 |
|---|---|
| 읽기 모델의 행을 물리적으로 삭제 | 충돌할 행이 없어 v7이 새로 삽입된다. 주문이 다시 보인다. |
| 행에 삭제 표식과 버전 8을 보존 | 기존 버전보다 클 때만 갱신하므로 v7은 건너뛴다. 주문은 숨겨진다. |

두 경우 모두 같은 조건부 `INSERT … ON CONFLICT DO UPDATE`를 썼다. 삭제 표식을 치우려면 그 버전보다 오래된 백필이나 재전달이 도착할 수 있는 기간을 먼저 정한다.

#### 백필이 0행을 반영해도 생길 수 있는 잠금 대기

같은 주문 42의 v8 삭제 표식을 남겨 둔 상태에서 v7 백필을 다시 실행하고 트랜잭션을 열어 두었다. PostgreSQL 19.0에서 `DO UPDATE … WHERE` 조건이 거짓이어서 v7은 0행을 반영했다. 두 번째 연결은 자동 커밋을 켜고 `SET lock_timeout = '150ms'`를 실행했다.

```text
연결 1 · v7 백필 트랜잭션 유지
연결 2 · 일반 SELECT → v8 삭제 표식
연결 2 · 같은 행 UPDATE → 55P03

연결 1 · v7 백필 커밋
연결 2 · UPDATE 재시도 → v9 기록
```

충돌한 행의 잠금을 얻은 뒤 버전 조건을 판단한 결과다. 기본값 `lock_timeout = 0`이면 이 설정으로 잠금 대기를 중단하지 않는다. 백필을 여러 건씩 묶을 때는 수정 행 수와 함께 트랜잭션 유지 시간과 실시간 갱신의 잠금 대기를 확인한다.

### Q. 명령과 조회를 별도 서비스로 분리해야 할까?
한 애플리케이션에서도 주문 등록과 조회의 모델을 나눌 수 있다. 검색 인덱스를 따로 둬도 마찬가지다.

목록 조회가 등록 요청의 자원을 빼앗는다면 먼저 스레드나 DB 연결을 격리해 본다. 배포와 용량도 따로 조절해야 한다면 서비스 분리를 검토한다. 새로 생긴 네트워크 호출 비용과 목록 누락 시 복구 책임도 고려한다.

## 관련 개념

- [이벤트 소싱](../../메시지%20큐/이벤트%20기반%20아키텍처/이벤트%20소싱.md)
- [트랜잭셔널 아웃박스](../../메시지%20큐/이벤트%20기반%20아키텍처/트랜잭셔널%20아웃박스.md) — 주문 커밋은 끝났는데 조회 모델을 갱신할 이벤트가 발행되지 않는 구간을 다룬다.
- [읽기와 쓰기 분리](../../데이터베이스/운영/읽기와%20쓰기%20분리.md) — 같은 데이터의 복제본이 늦는 경우와 별도 조회 모델의 갱신이 늦는 경우를 비교한다.
- [멱등성과 메시지 순서 보장](../../메시지%20큐/메시징%20기본%20개념/멱등성과%20메시지%20순서%20보장.md) — 조회 모델을 다시 만들 때 이전 처리 이력을 그대로 써도 될까?

## 참고 자료

### 읽기 모델과 커밋 경계

- [Azure CQRS Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) — 공유 DB와 분리 DB 모델의 장단점, 이벤트 소싱과의 관계.
- [Axon Framework 5.0](https://docs.axoniq.io/axon-framework-reference/5.0/) — CQRS·이벤트 소싱 지원 범위.
- [Spring Data Commons 4.2.0 CrudRepository](https://raw.githubusercontent.com/spring-projects/spring-data-commons/4.2.0/src/main/java/org/springframework/data/repository/CrudRepository.java) — `save()`가 반환한 인스턴스를 이후 처리에 사용하는 계약.
- [Spring ApplicationContext Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html) · [Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) — Framework 7.1.1의 동기 이벤트 전달과 트랜잭션 단계.
- [7.1.1 리스너 등록 제약](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/annotation/RestrictedTransactionalEventListenerFactory.java) · [커밋 후 리스너 호출](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/event/TransactionalApplicationListenerSynchronization.java) · [완료 콜백 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-tx/src/main/java/org/springframework/transaction/support/TransactionSynchronizationUtils.java) — `REQUIRES_NEW`·`NOT_SUPPORTED` 전파 조건과 커밋 뒤 `afterCompletion`에서의 예외 기록.

### 중복 처리와 갱신 순서

- [AWS Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — 업무 변경과 함께 저장한 이벤트를 전달할 때의 중복과 순서.
- [Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html) — 소비자와 메시지 ID 조합으로 처리 기록을 구분하는 방법.
- [PostgreSQL 19 Transaction Isolation](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-READ-COMMITTED) — `READ COMMITTED`에서 동시 갱신 후 `WHERE` 조건 재판정.
- [PostgreSQL 19 INSERT](https://www.postgresql.org/docs/19/sql-insert.html) — 조건부 UPSERT의 충돌 행 잠금과 `RETURNING`에 포함되는 행.
- [PostgreSQL 19 lock_timeout](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-LOCK-TIMEOUT) · [오류 코드](https://www.postgresql.org/docs/19/errcodes-appendix.html) — 잠금 획득별 대기 제한과 `55P03`.
- [PostgreSQL 19 REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/19/sql-refreshmaterializedview.html) · [테이블 수준 잠금](https://www.postgresql.org/docs/19/explicit-locking.html#LOCKING-TABLES) — `CONCURRENTLY`의 인덱스 전제와 두 갱신 방식의 조회 잠금 차이.
