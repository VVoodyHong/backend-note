---
category: "네트워크/애플리케이션 프로토콜"
tags: ["network", "rest", "graphql", "grpc", "api-design"]
updated: 2026-12-01
---

# REST와 GraphQL과 gRPC 비교

## 핵심 정의
REST, GraphQL, gRPC는 클라이언트가 원하는 동작과 응답을 표현하는 방식이 다르다. REST(Representational State Transfer)는 URI로 리소스(resource)를 식별하고 HTTP 메서드로 그 리소스에 대한 동작을 표현한다. GraphQL은 클라이언트가 쿼리 언어로 응답에서 필요한 필드를 지정한다. gRPC는 Protocol Buffers(protobuf)로 요청·응답 타입과 호출할 원격 메서드를 정의한다.

아래 주문 목록 예시는 필요한 데이터가 같을 때 각각 어떤 경로, 쿼리, 원격 메서드로 요청하는지 보여 준다. 클라이언트가 필요한 응답 형태와 서버가 공유할 수 있는 계약을 기준으로 방식을 고른다.

## 동작 원리 / 구조

### 핵심 비교표
| 기준 | REST | GraphQL | gRPC |
|---|---|---|---|
| 계약 | URI와 메서드 | 스키마와 쿼리 | RPC 정의 |
| 전송 예 | HTTP | 보통 HTTP | HTTP/2 |
| 표현 예 | JSON, XML | JSON | Protobuf |
| 스키마 | OpenAPI 등 | 타입 내장 | 코드 생성 |
| 캐시 | GET, ETag | 조회용 GET 등 | 앱 캐시 |
| 스트림 | SSE 등 | 구독 | 세 가지 방식 |
| 웹 호출 | Fetch | Fetch | gRPC-Web |

gRPC의 RPC와 메시지 타입은 보통 `.proto` 파일에 정의한다.

조회 비용은 세 방식 모두 응답 뒤의 구현에 달려 있다. REST의 API 조합·ORM 조회, GraphQL 필드 리졸버, gRPC 서버의 반복 RPC나 내부 조회는 모두 N+1을 만들 수 있다. GraphQL은 클라이언트가 필요한 필드를 지정하며, gRPC는 계약에서 응답 메시지의 필드를 정의한다.

### 같은 요구사항을 세 방식으로 처리하는 예
화면에는 주문 목록과 각 주문의 고객 이름만 필요하다고 가정한다.

- **REST**는 `GET /orders`로 목록을 받고 고객 이름이 빠져 있으면 `/customers/{id}`를 조회한다. 서버가 `GET /orders?include=customer`를 지원하면 이름까지 한 번에 만든 응답을 받을 수 있다.
- **GraphQL**은 `{ orders { id, customer { name } } }`을 보낸다. 서버의 리졸버가 고객 이름을 가져오며, 여러 주문의 조회를 `@BatchMapping`이나 DataLoader로 묶을 수 있다.
- **gRPC**는 `OrderService.ListOrders`를 호출한다. 서버는 계약에 정한 이름 필드를 응답에 채운다. 다른 정보가 필요하면 메시지나 RPC의 계약을 확장한다.

### 아키텍처 조합 패턴
```mermaid
flowchart TD
    accTitle: 외부 API와 내부 서비스가 서로 다른 통신 방식을 쓰는 예
    accDescr: 웹과 모바일은 GraphQL BFF를, 파트너는 공개 REST API를 호출한다. 두 진입점 모두 필요한 내부 주문 서비스와는 gRPC로 통신할 수 있다.
    Clients["웹 · 모바일"] -->|"GraphQL"| BFF["BFF"]
    Partner["파트너"] -->|"REST"| API["공개 API"]
    BFF -->|"gRPC"| Order["주문"]
    BFF -->|"gRPC"| User["사용자"]
    API -->|"gRPC"| Order
```
실무에서는 세 방식을 배타적으로 택일하기보다, 프론트엔드 대응은 GraphQL(BFF, Backend For Frontend), 내부 서비스 간은 gRPC, 외부 파트너/불특정 다수 대상 공개 API는 REST로 계층을 나눠 함께 쓰는 경우가 흔하다.

REST는 본래 HTTP에만 한정된 규격이 아닌 아키텍처 스타일이며 uniform interface·stateless·cache 등 제약을 포함한다. 표는 흔한 HTTP API 구현을 비교한다. GraphQL 핵심 명세는 JSON·HTTP·WebSocket이나 단일 URL을 강제하지 않고, 전송 바인딩과 subscription 배포 방식은 별도다. 어느 방식에서도 데이터베이스 N+1과 인가를 따로 설계해야 한다.

## 실무 관점
- **불특정 다수가 소비하는 공개 API**는 REST가 여전히 기본 선택이다. HTTP 캐싱, 브라우저/툴 생태계(Postman, curl, OpenAPI/Swagger), 진입 장벽 낮은 문서화가 강점이며, 파트너사 입장에서도 학습 비용이 가장 낮다.
- **다양한 클라이언트(웹/모바일/워치 등)가 서로 다른 데이터 형태를 요구할 때** GraphQL이 오버페칭/언더페칭 문제를 줄여준다. 다만 서버가 임의 조합의 쿼리를 받아들이므로 쿼리 복잡도 공격(resource exhaustion)에 대비해 깊이 제한(depth limit), 복잡도 계산(cost analysis), 타임아웃을 반드시 걸어야 한다.
- **내부 마이크로서비스 간 고성능 통신**은 gRPC가 유리하다. 다만 팀 전체가 protobuf 스키마 관리 프로세스(버전 정책, 코드 생성 파이프라인)에 익숙해야 이점을 제대로 살릴 수 있다.
- **캐싱 전략이 아키텍처 선택에 큰 영향을 준다.** REST의 GET + `Cache-Control`/`ETag`는 CDN/브라우저 캐시를 그대로 활용할 수 있지만, GraphQL을 POST 단일 엔드포인트로 제공하면 일반적인 HTTP 캐시 활용이 어려워지고, 영속 쿼리(persisted query) + GET 조합이나 클라이언트 라이브러리(Apollo Client 등)의 정규화 캐시로 보완해야 한다. gRPC는 HTTP 캐시 개념 자체가 거의 적용되지 않아 애플리케이션 레벨 캐싱(Redis 등)에 의존한다.
- **버전 관리 철학이 다르다.** REST는 URI(`/v2/orders`)나 헤더로 버전을 명시하는 것이 일반적이고, GraphQL은 스키마에 필드를 추가하고 기존 필드는 deprecate만 하는 점진적 진화(evolutionary schema)를 지향하며, gRPC는 protobuf의 필드 번호·타입·presence·JSON 표현과 애플리케이션 의미까지 고려해 호환 가능한 변경을 선택한다.

### GraphQL의 부분 실패와 null 전파

GraphQL은 실행 중 일부 필드가 실패해도 `data`와 `errors`를 함께 반환할 수 있다. 실패한 위치가 nullable이면 해당 위치가 `null`이 되고, `Non-Null`이면 가장 가까운 nullable 부모까지 오류가 전파된다. 루트까지 모두 Non-Null인 경로라면 `data` 전체가 `null`이 될 수 있다. 따라서 필드에 `!`를 붙이는 것은 값의 보장뿐 아니라 장애가 다른 데이터에 미치는 범위도 바꾼다.

앞의 주문 목록에 42번과 43번이 있고, 두 번째 주문의 고객 이름 조회만 실패했다고 하자. `Customer.name: String!`은 네 경우 모두 같다. 같은 오류라도 **어느 위치가 null을 허용하는지**에 따라 화면에 남는 데이터가 달라진다.

| `orders` 타입 | `customer` 타입 | 결과 |
|---|---|---|
| `[Order!]!` | `Customer` | 43번 고객만 null |
| `[Order]!` | `Customer!` | 43번 주문만 null |
| `[Order!]` | `Customer!` | orders 필드가 null |
| `[Order!]!` | `Customer!` | data 전체가 null |

네 응답의 `errors[0].path`는 모두 `["orders", 1, "customer", "name"]`이다. 목록 인덱스는 0부터 시작하고 오류 경로는 원래 실패 위치를 가리킨다. 요청에서 필드에 별칭을 사용했다면 경로에도 별칭이 들어간다. 파싱·검증처럼 실행 전에 실패한 요청은 응답에 `data`가 없다.

GraphQL over HTTP 작업 초안은 `application/graphql-response+json` 응답에서 HTTP 상태와 별개로 본문의 `data`·`errors`를 해석하도록 한다. 기존 서버의 `application/json` 응답은 처리 방식이 다를 수 있고, 프록시가 만든 오류 응답도 JSON일 수 있다. 게이트웨이에서 HTTP 실패를 집계하고, 클라이언트에서는 실제 응답 미디어 타입과 GraphQL 결과를 보고 요청 오류·부분 성공·실행 실패를 나눈다.

GraphQL.js 17.1.0은 호스트의 취소 신호를 실행기에 전달하고 resolver의 `info.getAbortSignal()`에서 읽을 수 있게 한다. 실행 요청이 취소돼도 신호를 따르지 않는 하위 Promise나 I/O는 계속될 수 있다. 하위 HTTP 클라이언트·쿼리 작업에 취소를 전달하고 실제 작업의 종료도 확인한다.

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

### Q. GraphQL이 오버페칭/언더페칭을 해결하면서 새로 떠안게 되는 트레이드오프는 무엇인가?
클라이언트가 쿼리 형태를 자유롭게 구성할 수 있다는 것은, 서버가 어떤 조합의 쿼리가 들어올지 사전에 통제하기 어렵다는 뜻이다. 그 결과 (1) 중첩된 필드마다 리졸버(resolver)가 개별 실행되면서 N+1 쿼리 문제가 구조적으로 발생하기 쉽고, (2) 악의적이거나 비효율적인 깊은 중첩 쿼리 하나가 백엔드에 과도한 부하를 줄 수 있어 깊이/복잡도 제한이 필수이며, (3) 응답 형태가 요청마다 달라 HTTP 캐싱이나 CDN 캐싱을 REST만큼 단순하게 적용하기 어렵다. 즉 클라이언트의 유연성을 얻는 대가로 서버 쪽 방어 로직과 캐싱 전략의 복잡도가 늘어난다.

### Q. REST의 GET 캐싱 이점을 GraphQL/gRPC에서는 어떻게 대체하는가?
조회 연산은 구현이 GET을 지원하면 HTTP 캐시를 활용할 수 있다. 영속 쿼리(persisted query)는 긴 쿼리 본문을 서버가 해석할 식별자로 줄이는 선택지다. 같은 쿼리라도 변수·권한에 따라 결과가 달라진다. 공유 캐시는 공개 응답에만 쓰고, 변수와 응답 형식이 캐시 키에 반영되는지 확인한다. GraphQL over HTTP 작업 초안은 GET으로 mutation을 실행하지 않도록 규정한다. gRPC는 서버나 클라이언트의 애플리케이션 캐시로 반복 조회를 줄일 수 있다.

### Q. 대용량 파일 업로드나 실시간 스트리밍이 필요할 때 세 방식은 어떻게 다르게 대응하는가?
REST에서는 `multipart/form-data`로 파일을 올리고, 서버 푸시나 양방향 대화가 필요하면 SSE나 WebSocket을 함께 쓴다.

GraphQL 명세는 파일 업로드 방식을 정하지 않는다. multipart 확장이나 별도 HTTP 엔드포인트를 쓸 수 있다. 구독은 원천 이벤트마다 선택 집합을 실행해 응답 스트림을 만든다. September 2026 명세는 전송과 재전달 방식을 구현에 맡기므로 WebSocket이나 SSE를 쓸 수 있다.

gRPC는 클라이언트 스트리밍으로 파일을 나눠 보내고, 양방향 스트리밍으로 양쪽이 메시지를 주고받을 수 있다.

주문 조회 한 번에서 주문 번호를 먼저 보내고 상세 금액 계산 결과를 나중에 보낼 때는 프래그먼트를 늦추는 `@defer`가 해당된다. 주문 목록에서 첫 두 항목을 먼저 보내고 남은 항목을 이어 보낼 때는 `@stream`이 해당된다. 둘 다 한 번의 조회 결과를 나눠 전달한다.

GraphQL.js 17.1.0에서 이 지시어는 실험 기능이다. 2026년 9월 명세에 포함되지 않았고, 스키마에 추가해 `experimentalExecuteIncrementally()`로 실행해야 한다. 초기 결과와 후속 조각을 전송 규약에 맞게 보내는 일은 서버가 맡는다. 해당 지시어를 활성화한 구독 연산은 이 구현에서 검증 오류가 된다.

### Q. BFF(Backend For Frontend) 패턴에서 GraphQL과 gRPC를 함께 쓰는 이유는 무엇인가?
프론트엔드(웹/모바일)는 화면마다 필요한 데이터 형태가 자주 바뀌므로 GraphQL로 유연하게 대응하고, BFF 뒤편의 내부 서비스들은 스키마가 안정적이고 성능이 중요한 서비스 간 호출이므로 gRPC로 통신하는 계층 분리가 합리적이다. 이렇게 하면 프론트엔드 요구사항 변화가 내부 서비스의 API 계약까지 직접 흔들지 않고 BFF 레벨에서 흡수되며, 내부 통신은 gRPC의 성능/타입 안정성 이점을 그대로 누릴 수 있다.

### Q. GraphQL 주문 목록에서 페이지 크기와 쿼리 비용을 왜 따로 제한하는가?
주문 10건을 반환해도 각 주문의 항목 20개를 함께 요청하면 응답에는 항목이 최대 200개 포함된다. 페이지 크기 제한은 한 목록의 폭을 정한다. 서버는 하위 목록과 필드의 예상 비용도 계산해 요청 전체의 작업량을 제한한다.

운영에서는 허용할 목록 크기·중첩 깊이·필드 비용을 실제 처리 시간과 함께 조정한다. 첫 요청 전 검증 외에도 resolver가 실행 예산을 소진했을 때 하위 작업을 종료할 수 있어야 한다. 클라이언트가 고정된 서비스라면 사전 등록한 문서만 허용하는 방식도 선택할 수 있다.

### Q. REST API에서도 GraphQL이나 gRPC처럼 스키마 계약을 강제할 수 있는가?
OpenAPI로 REST 요청·응답을 정의하고 입력 검증, 코드 생성, 계약 테스트에 연결할 수 있다. OpenAPI 3.1.1의 Schema Object는 JSON Schema 2020-12를 기반으로 한다. 런타임에서 요청을 받는 쪽이 그 스키마를 실제로 검사하는지 확인한다.

gRPC와 GraphQL은 스키마를 코드나 실행 계층에 연결해 구조가 어긋나는 문제를 줄인다. 업무 규칙과 독립적으로 배포된 클라이언트·서버의 호환성은 별도로 확인한다.

## 관련 개념
- [gRPC](gRPC.md)
- [WebSocket](WebSocket.md) — GraphQL 구독을 브라우저에 연결할 때 연산의 의미와 메시지를 운반하는 연결의 수명을 구분한다.
- [MSA와 모놀리식 비교](../../시스템%20설계/아키텍처%20패턴/MSA와%20모놀리식%20비교.md)
- [API Gateway](../../시스템%20설계/아키텍처%20패턴/API%20Gateway.md) — 공개 REST API와 GraphQL 진입점 앞에서 공통 라우팅·인증을 어느 계층이 맡을지 비교한다.

## 참고 자료

- [GraphQL Specification, September 2026](https://spec.graphql.org/September2026/) — §6.2.3 구독의 전송 독립성, §6.4.4 오류 전파, §7.1 요청 오류와 응답 경로.
- [GraphQL Security](https://graphql.org/learn/security/) — 신뢰할 문서, 목록 크기와 중첩 깊이, 쿼리 비용을 기준으로 한 수요 제어.
- [GraphQL.js Defer and Stream](https://www.graphql-js.org/docs/defer-stream/) — GraphQL.js 17.1.0의 실험 지시어·선택적 실행·응답 조각과 전송 계약.
- [GraphQL.js Abort Signals](https://www.graphql-js.org/docs/abort-signals/) — GraphQL.js 17.1.0 실행기와 resolver의 취소 신호, 하위 작업이 신호를 따르는 조건.
- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) — 4가지 RPC 방식·기본 protobuf.
- [Protocol Buffers proto3 guide](https://protobuf.dev/programming-guides/proto3/#updating) — wire-safe 변경과 reserved.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — 캐싱·메서드와 리소스.
- [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) — OpenAPI 3.1.1 Schema Object와 도구를 통한 계약 검증.
- [graphql-js v16.11.0 execute 소스](https://raw.githubusercontent.com/graphql/graphql-js/v16.11.0/src/execution/execute.ts) — graphql-js 16.11.0 메모리 내 실행기의 오류 전파·응답 경로 처리; HTTP 바인딩과 구분.
- [GraphQL over HTTP 작업 초안](https://http-spec.graphql.org/draft/) — §4.3 조회용 GET과 mutation 차단, §5.1·§5.4 응답 미디어 타입과 결과 해석.
- [Boot 4.1.1 GraphQL MVC 라우터](https://github.com/spring-projects/spring-boot/blob/v4.1.1/module/spring-boot-graphql/src/main/java/org/springframework/boot/graphql/autoconfigure/servlet/GraphQlWebMvcAutoConfiguration.java) · [4.2.0 라우터](https://github.com/spring-projects/spring-boot/blob/v4.2.0/module/spring-boot-graphql/src/main/java/org/springframework/boot/graphql/autoconfigure/servlet/GraphQlWebMvcAutoConfiguration.java) — 허용 메서드 선택과 매칭되지 않은 POST·GET의 응답.
- [Spring Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes#graphql-http-methods) — GraphQL HTTP 메서드 설정과 기본 POST.
- [RFC 9111 §3·§4.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.1) — 공유 캐시의 저장 조건과 Vary에 의한 응답 선택.
