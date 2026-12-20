---
category: "네트워크/애플리케이션 프로토콜"
tags: ["network", "rest", "graphql", "grpc", "api-design"]
updated: 2026-12-20
---

# REST와 GraphQL과 gRPC 비교

## 핵심 정의
같은 주문 화면을 만들 때도 HTTP 기반 REST API에서는 **어떤 리소스**를 조회할지, GraphQL에서는 **어떤 필드**를 받을지, gRPC에서는 **어떤 원격 메서드**를 호출할지 정한다.

REST(Representational State Transfer)는 일관된 인터페이스, 무상태성, 캐시 등의 제약을 두는 아키텍처 스타일이다. 여기서는 URI와 HTTP 메서드를 쓰는 구현을 다룬다. GraphQL은 스키마와 쿼리 실행 규칙을 정하되 HTTP나 특정 URL을 강제하지 않는다. 원격 호출(RPC) 방식인 gRPC는 기본으로 Protocol Buffers를 쓴다. `.proto` 파일에 서비스와 요청·응답 메시지 타입을 선언한다.

## 동작 원리 / 구조

### 핵심 비교표
| 기준 | REST | GraphQL | gRPC |
|---|---|---|---|
| 계약 | URI와 메서드 | 스키마와 쿼리 | RPC 정의 |
| 전송 예 | HTTP | 보통 HTTP | HTTP/2 |
| 표현 예 | JSON, XML | JSON | Protobuf |
| 스키마 예 | OpenAPI | GraphQL 타입 | `.proto` |
| 캐시 | GET, ETag | [[#같은 GraphQL 연산을 GET과 POST로 보내면?\|조회용 GET]] 등 | 앱 캐시 |
| 스트림 | [[WebSocket#Q. 알림을 보낼 때 WebSocket과 SSE 중 무엇을 고를까?\|SSE]] 등 | 구독 | 세 가지 방식 |
| 웹 호출 | Fetch | Fetch | gRPC-Web |

gRPC의 [[gRPC#4가지 통신 방식|세 스트리밍 방식]]은 서버, 클라이언트 또는 양쪽 모두 여러 메시지를 보내는 경우다. 브라우저용 gRPC-Web의 지원 범위는 별도로 확인한다.

### 같은 요구사항을 세 방식으로 처리하는 예

주문 42와 43은 모두 고객 1번 Mina의 주문이다. 화면에 주문 번호와 고객 이름을 표시하려고 아래 세 경로를 각각 호출했다.

- REST API는 `GET /orders?include=customer`로 고객도 포함해 달라고 요청한다. 이 쿼리 매개변수는 예제 API가 정한 옵션이다.
- GraphQL은 `{ orders { id customer { name } } }`으로 두 필드를 선택한다.
- gRPC는 목록 조회용 `OrderService.ListOrders`를 호출한다. [[gRPC#개발 흐름|43번 주문이 없는 단건 조회 예제]]와 달리 여기서는 두 주문에 각각 `id`와 `customer_name`이 있다.

각 경로에서 요청은 한 건이다. 서버도 고객을 한 번만 조회했을까? 로컬 HTTP 서버와 GraphQL-core 3.2.14, Python gRPC 1.80.1에서 메모리 저장소 조회 함수에 전달한 고객 번호를 기록했다.

세 방식 모두 주문마다 고객을 읽도록 구현하자 화면은 `42 · Mina`, `43 · Mina`였고 고객 번호 1을 두 번 조회했다. 이처럼 **외부 요청 수와 저장소 조회 수는 따로 센다.** 주문 목록을 한 번 읽고 주문 N건마다 고객을 다시 읽는 N+1 문제는 어느 방식에서든 생길 수 있다.

GraphQL 쿼리는 그대로 두고, 서버가 고객 번호를 먼저 모아 같은 번호를 한 번만 조회하도록 바꿨다. GraphQL.js 17.1.0에서 두 번째 주문의 고객까지 바꿔 비교했다. 이 조회 함수는 한 번에 한 고객만 읽는다.

| 주문 42, 43의 고객 번호 | 주문마다 조회 | 중복 제거 뒤 조회 |
|---|---|---|
| 1, 1 | 1 → 1 | 1 |
| 1, 2 | 1 → 2 | 1 → 2 |

고객이 다르면 중복을 없애도 두 번 읽는다. 서로 다른 번호도 한 번에 읽으려면 [[#리졸버가 두 번 실행돼도 조회는 한 번일 수 있다|여러 키를 한꺼번에 받는 조회 함수]]가 필요하다.

### 같은 주문 필드를 두 번 적으면 몇 번 조회할까?

GraphQL은 필드 값을 구하는 함수를 **리졸버**(resolver)라고 부른다. 같은 객체에서 응답 이름이 같고 서로 호환되는 필드 선택을 모아 실행한다. GraphQL.js 17.1.0에서 `order(id: ID!): Order`를 선언하고 주문 42의 금액을 5,000으로 두었다.

```graphql
{
  order(id: "42") { id }
  order(id: "42") { total }
}
```

| 위 쿼리에서 바꾼 것 | 응답 | `order` 실행 횟수 |
|---|---|---:|
| 그대로 조회 | `order` 하나에 `id`와 `total` | 1 |
| `summary`, `bill` 별칭을 각각 붙임 | 응답 필드 두 개 | 2 |
| 별칭 없이 둘째 `id` 인자를 `43`으로 변경 | 실행 전 검증 오류 | 0 |

두 번째 경우에는 `summary: order(id: "42") { id }`와 `bill: order(id: "42") { total }`을 요청했다. 같은 주문을 읽어도 응답의 `data`에 생기는 키가 다르다.

```json
{
  "summary": { "id": "42" },
  "bill": { "total": 5000 }
}
```

#### 리졸버가 두 번 실행돼도 조회는 한 번일 수 있다

둘째 행의 `summary`와 `bill`은 각각 `order` 리졸버를 호출한다. 리졸버가 받은 `id`는 두 번 모두 문자열 `"42"`였다. 이 예에서는 주문 번호를 숫자 키 `42`로 바꾸고 DataLoader 2.2.3의 설정에 따라 조회 함수가 받은 키를 비교했다.

| 구성 | 조회 함수 호출 · 받은 키 |
| --- | --- |
| 로더 없이 직접 조회 | 2번 · 각각 `[42]` |
| 묶어서 조회, `cache: false` | 1번 · `[42, 42]` |
| 요청마다 만든 기본 DataLoader | 1번 · `[42]` |

배칭(batching)은 여러 로드 요청을 한 번의 조회에 묶고, 기본 캐시는 같은 키를 다시 조회하지 않도록 그 요청 안에서 값을 재사용한다. 주문 금액을 5,000에서 6,000으로 바꾼 뒤 새 로더로 다음 요청을 실행하자 조회 함수가 다시 호출돼 6,000을 반환했다. 응답을 읽을 권한과 조회 결과의 수명은 요청마다 확인한다.

### 주문 목록의 기본값은 어디에서 채워질까?

GraphQL.js 17.1.0에서 주문 42·43번을 반환하는 리졸버가 받은 `first` 값을 확인했다. 스키마는 주문을 기본 2건 조회하도록 선언한다.

```graphql
type Query {
  orders(first: Int = 2): [Order!]!
}
type Order { id: ID! }
```

같은 주문 쿼리에서 변수 정의와 변수 JSON만 바꿨다. 쿼리의 `$limit`은 스키마의 `first` 인자로 전달된다.

```graphql
query Orders($limit: Int = 1) {
  orders(first: $limit) { id }
}
```

| 변수 정의 | 변수 JSON | 리졸버가 받은 `first` |
|---|---|---:|
| `$limit: Int` | `{}` | 2 |
| `$limit: Int = 1` | `{}` | 1 |
| `$limit: Int = 1` | `{"limit":null}` | null |
| `$limit: Int = 1` | `{"limit":2}` | 2 |

변수가 생략되면 쿼리에 선언된 기본값부터 적용한다. 그 값도 없으면 인자의 기본값을 사용한다. `Int`에 `null`을 명시하면 요청이 준 값이므로 기본값을 채우지 않는다. 이 리졸버는 `2`일 때 42·43번, `1`일 때 42번을 반환했다. `null`에는 빈 목록을 반환하도록 정했다.

이번에는 변수 정의를 `$limit: Int! = 1`로 바꾸고 `{}`와 `{"limit":null}`을 각각 보냈다. `!`는 `null`을 허용하지 않지만 변수에 기본값을 줄 수 있다.

<details>
<summary>어느 요청이 리졸버까지 갈까?</summary>
<p><strong>변수를 생략한 <code>{}</code>만 통과했다.</strong> 리졸버는 변수의 기본값 1을 받았다. <code>{"limit":null}</code>은 리졸버 호출 전에 실패했다.</p>
</details>

변수의 기본값까지 뺀 `$limit: Int!`에서는 생략도 실패했다. 인자 `first`의 기본값 2를 적용할 단계까지 가지 못했다.

[[#GraphQL의 부분 실패와 null 전파|응답 필드에 붙은 느낌표]]는 조회 실패가 어디까지 전파되는지 정한다.

### 아키텍처 조합 패턴

웹과 모바일의 화면에 필요한 데이터를 모으는 백엔드(BFF, Backend for Frontend)가 GraphQL 쿼리를 받는다. 파트너는 공개 REST API를 호출한다.

```mermaid
flowchart TD
    accTitle: 외부 API와 내부 서비스가 서로 다른 통신 방식을 쓰는 예
    accDescr: 웹과 모바일은 GraphQL로 BFF를, 파트너는 REST로 공개 API를 호출한다. 두 진입점 모두 gRPC로 주문 서비스를 호출하고, BFF는 사용자 서비스도 호출한다.
    Clients["웹 · 모바일"] -->|"GraphQL"| BFF["BFF"]
    Partner["파트너"] -->|"REST"| API["공개 API"]
    BFF -->|"gRPC"| Order["주문"]
    BFF -->|"gRPC"| User["사용자"]
    API -->|"gRPC"| Order
```
두 진입점은 같은 주문 서비스의 gRPC 계약을 사용한다. BFF는 사용자 서비스도 호출해 화면에 필요한 정보를 조합한다.

## 실무 관점

- **외부 클라이언트는 어떤 도구를 쓸 수 있는가?** 파트너가 HTTP 클라이언트로 호출하고 공개 응답을 CDN에 저장한다면 REST의 GET과 `Cache-Control`·`ETag`를 활용할 수 있다. gRPC라면 계약 변경에 맞춰 각 언어의 코드를 생성하고 배포할 수 있는지 확인한다.
- **화면에 따라 필드 조합이 달라지는가?** GraphQL은 화면에 필요한 필드를 고를 수 있다. 서버는 [[#Q. GraphQL 주문 목록에서 페이지 크기와 쿼리 비용을 왜 따로 제한하는가?|여러 단계의 목록을 포함한 조회 비용]]과 필드별 접근 권한을 확인한다.
- **기존 호출자가 새 응답을 읽을 수 있는가?** HTTP API는 [[API 버저닝 전략#버저닝 방식 비교|버전별 응답을 고르는 기준]]을 정한다. GraphQL은 새 필드를 추가한 뒤 기존 필드를 쓰는 클라이언트가 남았는지 확인한다. gRPC는 [[gRPC#바이너리 호환성과 JSON 중계 경로는 따로 검증한다|필드 번호와 JSON 변환 경로]]를 함께 확인한다.

### GraphQL의 부분 실패와 null 전파

GraphQL은 실행 중 일부 필드가 실패해도 `data`와 `errors`를 함께 반환할 수 있다. 실패한 위치가 nullable이면 해당 위치가 `null`이 되고, `Non-Null`이면 가장 가까운 nullable 부모까지 오류가 전파된다. 루트까지 모두 Non-Null인 경로라면 `data` 전체가 `null`이 될 수 있다. 따라서 필드에 `!`를 붙이는 것은 값의 보장뿐 아니라 장애가 다른 데이터에 미치는 범위도 바꾼다.

GraphQL.js 17.1.0에서 42번과 43번 주문의 `id`와 `customer { name }`을 조회했다. 43번의 이름 조회만 실패하도록 두고, 스키마의 목록·고객 타입을 바꿨다. `Customer.name: String!`은 네 경우 모두 같다.

아래는 `customer: Customer!`이고 `orders: [Order]!`인 경우다. 고객 필드는 `null`이 될 수 없으므로 오류가 주문까지 올라간다. 대괄호 바깥 `!`는 목록 자체에만 적용된다. 목록 안의 주문은 `null`을 허용하므로 오류는 43번 주문에서 멈춘다.

```text
name       String!     조회 실패
  ↓
customer   Customer!   오류 전파
  ↓
orders[1]  Order       null로 결정

orders: [42번 주문, null]
```

같은 조회라도 타입 조합에 따라 `null`이 되는 위치가 달라진다.

| `orders` 타입 | `customer` 타입 | 결과 |
|---|---|---|
| `[Order!]!` | `Customer` | 43번 주문의 고객만 null |
| `[Order]!` | `Customer!` | 43번 주문만 null |
| `[Order!]` | `Customer!` | orders 필드가 null |
| `[Order!]!` | `Customer!` | data 전체가 null |

네 응답의 `errors[0].path`는 모두 `["orders", 1, "customer", "name"]`이다. 목록 인덱스는 0부터 시작하고 오류 경로는 원래 실패한 위치를 가리킨다. 필드에 별칭을 썼다면 경로에도 별칭이 들어간다.

GraphQL over HTTP의 첫 정식판(September 2026)은 2026년 11월 12일 공개됐다. `application/graphql-response+json` 응답을 받은 클라이언트는 `data`와 `errors`로 실행 결과를 해석한다.

- 쿼리 파싱·검증처럼 **실행 전에** 실패하면 `data`가 없다.
- 43번 주문의 고객 이름처럼 **실행 도중** 실패하면 `data`와 `errors`가 함께 올 수 있다.

프록시가 2xx를 모두 성공으로 집계하면 43번 주문의 이름 조회 실패는 드러나지 않는다. 앱에서는 `errors`가 있는 응답을 따로 세고, 프록시가 직접 오류를 보냈다면 응답의 미디어 타입도 확인한다.

GraphQL.js 17.1.0은 호스트의 취소 신호를 실행기에 전달하고 resolver의 `info.getAbortSignal()`에서 읽을 수 있게 한다. 실행 요청이 취소돼도 신호를 따르지 않는 하위 Promise나 I/O는 계속될 수 있다. 하위 HTTP 클라이언트·쿼리 작업에 취소를 전달하고 실제 작업의 종료도 확인한다.

#### 부분 응답을 294로 보내면 캐시는 어떻게 처리할까?

정식판 §5.4는 `data`와 `errors`가 함께 있으면 `294`를 권고한다. `data: null`도 이에 포함된다. 같은 판의 §5.4.1 실행 오류 예제에는 `200`도 나온다. 294는 IANA에 미할당된 2xx 코드다. 이 상태를 모르는 HTTP 클라이언트는 200과 같은 의미로 처리한다. 캐시가 200과 같은 시간 동안 응답을 저장할지도 따로 확인해야 한다.

NGINX 1.30.9에서 경로마다 빈 캐시로 시작해 같은 공개 GET을 두 번 보냈다. 첫 응답이 `294`인 경로에서는 42번·43번 주문이 모두 있지만 43번의 `customer`가 `null`이고 `errors`에 이름 조회 실패가 들어 있다. **첫 응답 직후 원본을 복구해** 다시 조회하면 온전한 목록과 `200`을 주게 했다.

모든 경로에서 첫 조회는 `MISS`였다. 기본 실험 설정은 `proxy_cache_valid 200 60s`다. 아래의 ‘294 추가’는 `proxy_cache_valid 200 294 60s`를 뜻한다. 원본의 `Cache-Control`은 마지막 두 행에만 있다.

| 첫 응답과 저장 조건 | 둘째 GET |
|---|---|
| 200 · 기본 설정 | HIT · 200 |
| 294 · 기본 설정 | MISS · 200 |
| 294 · 294 추가 | HIT · 294 |
| 294 · 294 추가, 원본 `no-store` | MISS · 200 |
| 294 · 기본 설정, 원본 `public, max-age=60` | HIT · 294 |

적중한 응답에는 원본의 상태도 남았다. 셋째와 마지막 행에서는 **원본이 복구돼도 다음 사용자가 같은 오류를 받았다.** 마지막 두 행에서는 원본의 `Cache-Control`이 프록시의 시간 설정보다 우선했다.

### Mutation의 실행 순서와 실패 결과

GraphQL은 mutation의 최상위 필드를 순서대로 실행한다. GraphQL.js 17.1.0에서 `reserve`는 주문 42의 예약 `R1`을 메모리 저장소에 기록했다. `sendReceipt`는 `R1`을 읽고 발송 오류를 던졌다. 뒤에 둔 `recordAttempt`는 실행되면 호출 기록을 남기고 `true`를 반환한다.

```graphql
mutation {
  reserve(order: "42")
  sendReceipt(order: "42")
  recordAttempt(order: "42")
}
```

| `sendReceipt` 타입 | 응답의 `data` | 마지막 필드 실행 |
|---|---|---|
| `Boolean` | 발송 결과만 null | 실행함 |
| `Boolean!` | 전체 null | 실행하지 않음 |

첫 행은 `reserve`에 `R1`, `recordAttempt`에 `true`가 남았다. 둘째 행에서는 오류가 루트까지 전파돼 다음 필드를 실행하지 않았다. 두 경우 모두 오류 경로는 `["sendReceipt"]`였다.

`data`가 `null`이어도 **저장소에는 첫 필드가 기록한 예약이 남았다.** 예약과 발송할 이벤트를 함께 기록해야 한다면 [[트랜잭셔널 아웃박스|업무 변경과 발행 기록의 커밋 경계]]를 설계한다.

### 같은 GraphQL 연산을 GET과 POST로 보내면?

Boot 4.2.0의 Servlet 서버에서 초기값 7을 읽거나 9로 바꾸는 요청을 보냈다. 응답은 `application/graphql-response+json`을 요청했고 POST 본문의 타입은 `application/json`이었다. 기본 설정에서 GET 조회는 405, POST 조회는 200과 값 7이었다.

GET 조회를 추가하면서 기존 POST도 유지하려면 두 메서드를 모두 적는다.

```properties
spring.graphql.http.methods=GET,POST
```

| 이 구성에서 실행한 연산 | GET | POST |
|---|---|---|
| `value` 조회 | 200, 값 7 | 200, 값 7 |
| `setValue`로 9 저장 | 405, 값 7 유지 | 200, 값 9 |

Boot 4.1.1에서는 같은 설정으로 GET 조회를 보내도 405가 돌아왔다. 응답의 `Allow` 값은 `POST`였다.

Boot 4.2.0에서 허용 목록을 GET 하나로 바꾸면 기존 POST가 빠진다. 예제의 JSON POST를 다시 보내자 MVC 라우터가 매칭되지 않은 POST를 처리하는 경로에서 415를 반환했다. GET 변수는 URL에 들어가므로 주소나 접근 로그에 남길 수 있는 값인지도 확인한다.

## 심화 Q&A

### Q. GraphQL에서 화면에 필요한 필드만 요청하면 DB 조회도 줄어드는가?
화면이 받을 필드를 줄여도 서버의 리졸버가 같은 고객을 주문마다 조회할 수 있다. [[#리졸버가 두 번 실행돼도 조회는 한 번일 수 있다|요청별 DataLoader의 배칭과 키 캐시]]를 구분해 호출 수를 확인한다. 필드 조합별 비용과 캐시 범위, 각 필드에 필요한 권한도 확인한다.

### Q. GraphQL과 gRPC에서 반복 조회를 어디에 캐시할까?
GraphQL 조회는 [[#같은 GraphQL 연산을 GET과 POST로 보내면?|서버가 GET을 지원하면]] HTTP 캐시를 쓸 수 있다. gRPC는 서버나 클라이언트의 애플리케이션 캐시로 반복 조회를 줄일 수 있다.

GraphQL over HTTP 명세에서 POST는 필수이고 GET으로는 mutation을 실행할 수 없다. 영속 쿼리(persisted query)는 긴 쿼리를 서버가 해석할 식별자로 줄인다. 같은 식별자를 써도 변수나 권한이 다르면 결과가 달라질 수 있다.

공유 캐시에는 공개 응답을 저장하고, 변수와 응답 형식을 캐시 키에 반영한다. [[페이지네이션 전략#커서가 맞는데 첫 페이지가 반복된다면?|커서를 바꿔도 첫 페이지가 반복된 사례]]처럼 다음 조회가 서버에 도달했는지 확인한다.

### Q. 세 방식은 파일과 실시간 메시지를 어떻게 보낼까?
REST에서는 `multipart/form-data`로 파일을 올리고, 서버 푸시나 양방향 대화가 필요하면 SSE나 WebSocket을 함께 쓴다.

GraphQL 명세는 파일 업로드 방식을 정하지 않는다. multipart 확장이나 별도 HTTP 엔드포인트를 쓸 수 있다. 구독은 원천 이벤트마다 선택 집합을 실행해 응답 스트림을 만든다. September 2026 명세는 전송과 재전달 방식을 구현에 맡기므로 WebSocket이나 SSE를 쓸 수 있다.

gRPC는 클라이언트 스트리밍으로 파일을 나눠 보내고, 양방향 스트리밍으로 양쪽이 메시지를 주고받을 수 있다.

#### 첫 목록이 비어 있어도 후속 결과가 올 수 있을까?

새 이벤트를 구독하지 않아도 **하나의 조회 결과**를 여러 조각으로 받을 수 있다. Node.js 26.5.0에서 GraphQL.js 17.1.0의 실험적 지시어를 실행했다.

- 주문의 금액 필드를 포함한 프래그먼트에 `@defer`를 붙였다. 주문 번호 `"42"`를 먼저 받고 금액 `5000`을 나중에 받았다.
- 목록을 주문 번호만 반환하는 `orders: [ID!]!`로 선언했다. `{ orders @stream(initialCount: 2) }`를 실행하자 첫 목록은 `["42", "43"]`, 후속 항목은 `["44", "45"]`였다.
- `@stream`에서 초기 개수를 생략하면 기본값은 0이다. 첫 목록은 `[]`였지만 `hasNext: true`가 표시됐고 네 건 모두 나중에 도착했다.

두 지시어는 2026년 9월 명세에 포함되지 않았다. 이 구현에서는 스키마에 추가하고 `experimentalExecuteIncrementally()`로 실행한다. 초기 결과와 후속 조각을 전송 규약에 맞게 보내는 일은 서버가 맡는다. 구독 연산에서 이 지시어를 활성화하면 검증 오류가 난다.

### Q. 화면별 BFF가 GraphQL 요청을 내부 gRPC에 연결하는 이유는?
BFF는 화면마다 필요한 필드 조합을 내부 RPC에 연결한다. 목록 화면이 `id`만 요청하면 기존 `ListOrders` 응답에서 고객 이름을 빼고 보낼 수 있다. 주문 서비스의 이름 조회 비용까지 줄이려면 내부 계약과 조회 구현도 바꿔야 한다.

### Q. GraphQL 주문 목록에서 페이지 크기와 쿼리 비용을 왜 따로 제한하는가?
주문 10건을 반환해도 각 주문의 항목 20개를 함께 요청하면 응답에는 항목이 최대 200개 포함된다. 페이지 크기 제한은 한 목록의 폭을 정한다. 서버는 하위 목록과 필드의 예상 비용도 계산해 요청 전체의 작업량을 제한한다.

운영에서는 허용할 목록 크기·중첩 깊이·필드 비용을 실제 처리 시간과 함께 조정한다. 첫 요청 전 검증 외에도 resolver가 실행 예산을 소진했을 때 하위 작업을 종료할 수 있어야 한다. 클라이언트가 고정된 서비스라면 사전 등록한 문서만 허용하는 방식도 선택할 수 있다.

### Q. REST에서도 스키마 계약을 강제할 수 있을까?
OpenAPI로 REST 요청·응답을 정의하고 입력 검증, 코드 생성, 계약 테스트에 연결할 수 있다. OpenAPI 3.1.1의 Schema Object는 JSON Schema 2020-12를 기반으로 한다. 런타임에서 요청을 받는 쪽이 그 스키마를 실제로 검사하는지 확인한다.

gRPC와 GraphQL은 스키마를 코드나 실행 계층에 연결해 구조가 어긋나는 문제를 줄인다. 업무 규칙과 독립적으로 배포된 클라이언트·서버의 호환성은 별도로 확인한다.

## 관련 개념
- [gRPC](gRPC.md)
- [WebSocket](WebSocket.md) — GraphQL 구독을 브라우저에 연결할 때 연산의 의미와 메시지를 운반하는 연결의 수명을 구분한다.
- [MSA와 모놀리식 비교](../../시스템%20설계/아키텍처%20패턴/MSA와%20모놀리식%20비교.md)
- [API Gateway](../../시스템%20설계/아키텍처%20패턴/API%20Gateway.md) — 공개 REST API와 GraphQL 진입점 앞에서 공통 라우팅·인증을 어느 계층이 맡을지 비교한다.

## 참고 자료

### API 계약과 데이터 형식

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — 메서드와 리소스 및 §15에서 인식하지 못한 상태를 처리하는 규칙.
- [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) — `Schema Object`가 기반으로 하는 JSON Schema Draft 2020-12.
- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) — 네 가지 호출 방식과 기본 메시지 형식인 Protocol Buffers.
- [Protocol Buffers proto3 guide](https://protobuf.dev/programming-guides/proto3/#updating) — 바이너리 형식과 호환되는 변경과 삭제한 필드 번호의 예약.

### GraphQL 실행과 오류 전파

- [GraphQL Specification, September 2026](https://spec.graphql.org/September2026/) — 별칭과 필드 병합(§2.8·6.3.2), ID와 목록 타입(§3.5.5·3.12.1), 기본값(§6.1.2·6.4.1), 구독과 전송(§6.2.3), 순차 실행(§6.3.4), 오류 전파와 응답 경로(§6.4.4·7.1.4).
- [GraphQL Execution](https://graphql.org/learn/execution/) — 응답 필드에 대한 리졸버 실행과 하위 필드 처리.
- [DataLoader 2.2.3](https://github.com/graphql/dataloader/blob/v2.2.3/README.md#caching-per-request) — 요청별 인스턴스, 키 캐시와 배칭의 범위.
- [GraphQL.js 17.1.0 Executor](https://raw.githubusercontent.com/graphql/graphql-js/v17.1.0/src/execution/Executor.ts) — mutation의 직렬 실행, 필드 오류의 경로와 `Non-Null` 전파.
- [GraphQL.js Abort Signals](https://www.graphql-js.org/docs/abort-signals/) — GraphQL.js 17.1.0 실행기와 resolver의 취소 신호, 하위 작업이 신호를 따르는 조건.
- [GraphQL.js Defer and Stream](https://www.graphql-js.org/docs/defer-stream/) — GraphQL.js 17.1.0의 실험 지시어·선택적 실행·응답 조각과 전송 계약.
- [GraphQL Security](https://graphql.org/learn/security/) — 신뢰할 문서, 목록 크기와 중첩 깊이, 쿼리 비용을 기준으로 한 수요 제어.

### HTTP 요청과 캐시

- [GraphQL over HTTP, September 2026](https://http-spec.graphql.org/September2026/) — 첫 정식판의 §4.3 GET과 mutation 차단, §5.1·5.4의 응답 미디어 타입과 상태, §6.1의 부분 성공.
- [Boot 4.1.1 GraphQL MVC 라우터](https://github.com/spring-projects/spring-boot/blob/v4.1.1/module/spring-boot-graphql/src/main/java/org/springframework/boot/graphql/autoconfigure/servlet/GraphQlWebMvcAutoConfiguration.java) · [4.2.0 라우터](https://github.com/spring-projects/spring-boot/blob/v4.2.0/module/spring-boot-graphql/src/main/java/org/springframework/boot/graphql/autoconfigure/servlet/GraphQlWebMvcAutoConfiguration.java) — 허용 메서드 선택과 매칭되지 않은 POST·GET의 응답.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#graphql-http-methods) — GraphQL HTTP 메서드 설정과 기본 POST.
- [IANA HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml) · [NGINX proxy_cache_valid](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_valid) — 294 미할당 상태와 응답 상태·헤더에 따른 캐시 시간.
- [RFC 9111 §3·§4.1·§5.2.2.5](https://www.rfc-editor.org/rfc/rfc9111.html#section-3) — 공유 캐시의 저장 조건, `Vary`에 의한 응답 선택, `no-store` 응답의 저장 금지.
