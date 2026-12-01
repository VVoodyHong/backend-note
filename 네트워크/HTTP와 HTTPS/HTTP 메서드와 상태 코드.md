---
category: "네트워크/HTTP와 HTTPS"
tags: ["network", "http", "rest", "상태코드", "api-design"]
updated: 2026-12-01
---

# HTTP 메서드와 상태 코드

## 핵심 정의
HTTP 메서드(method)는 클라이언트가 리소스에 대해 어떤 동작을 요청하는지 표현한다. `GET`, `HEAD`, `OPTIONS`처럼 상태 변경을 요청하지 않는지, 같은 요청을 반복해도 효과가 같은지, 응답을 캐시에 저장할 수 있는지 등의 계약이 메서드마다 다르다.

HTTP 상태 코드(status code)는 서버가 그 요청을 처리한 결과다. 앞자리로 정보(1xx), 성공(2xx), 리다이렉션(3xx), 클라이언트 오류(4xx), 서버 오류(5xx)를 구별한다. REST(Representational State Transfer) API에서 메서드는 요청 의도를, 상태 코드는 처리 결과를 전달한다. 예를 들어 안전한 메서드라도 대상 리소스가 없으면 오류 응답을 받을 수 있다.

## 동작 원리 / 구조

### 메서드 속성 표

| 메서드 | 안전(Safe) | 멱등(Idempotent) | 캐시 가능 | 용도 |
|---|---|---|---|---|
| GET | O | O | O | 리소스 조회 |
| HEAD | O | O | O | 헤더만 조회 |
| QUERY | O | O | O(구현 지원 필요) | 본문으로 검색·조건 전달(RFC 10008) |
| OPTIONS | O | O | X | 지원 메서드 확인(CORS preflight) |
| PUT | X | O | X | 리소스 전체 교체(생성/수정) |
| DELETE | X | O | X | 리소스 삭제 |
| POST | X | X | 조건부(O 가능) | 리소스 생성, 비멱등 처리 |
| PATCH | X | X | 조건부 | 리소스 부분 수정 |

- 안전(safe): 클라이언트가 상태 변경을 요청하지 않는 읽기 중심 의미의 메서드. 로그·과금 기록 같은 부수 효과까지 금지하는 뜻은 아니다. GET·HEAD·OPTIONS·QUERY가 해당한다.
- 멱등(idempotent): 동일 요청을 여러 번 보내도 서버에서 요청한 효과가 한 번 보냈을 때와 같다. 응답 본문이나 상태 코드는 바뀔 수 있다. POST·PATCH는 메서드 차원에서 멱등성을 보장하지 않으며, 개별 연산의 계약으로 정할 수 있다.

### 본문이 필요한 조회와 QUERY

GET 본문에는 일반적으로 정의된 의미가 없다. 필터가 길거나 구조가 복잡한 조회는 RFC 10008의 `QUERY`로 본문에 조건과 `Content-Type`을 전달할 수 있다. 대상 리소스가 어떤 형식을 지원하는지는 `Accept-Query` 응답 헤더로 알릴 수 있다.

Spring Framework 7.1은 `RequestMethod.QUERY` 매핑을 지원한다. 사용하려면 클라이언트와 중간 프록시가 메서드와 본문을 전달하는지, 브라우저에서 다른 출처의 API를 부를 경우 CORS 사전 요청(preflight)이 허용되는지 확인한다. QUERY를 캐시한다면 URI에 더해 요청 본문과 관련 메타데이터도 캐시 키에 반영해야 서로 다른 조건이 섞이지 않는다.

### 상태 코드 흐름 예시

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /orders (재고 부족)
    S-->>C: 409 Conflict
    Note over C,S: 이미 존재하는 주문 123을 별도로 조회
    C->>S: GET /orders/123
    S-->>C: 200 OK, 본문과 ETag "v3"
    C->>S: GET /orders/123, If-None-Match "v3"
    S-->>C: 304 Not Modified, 응답 본문 없음
    C->>S: PUT /orders/123 (인증 만료)
    S-->>C: 401 Unauthorized
    C->>S: DELETE /orders/999 (존재하지 않음)
    S-->>C: 404 Not Found
```

### 자주 혼동되는 상태 코드
- 401 Unauthorized vs 403 Forbidden: 401은 인증(authentication) 자체가 안 된 상태(자격 증명 없음/무효), 403은 서버가 요청을 이해했으나 이행을 거부한 상태이며, 인증 성공을 전제로 하지 않는다. 401 응답은 적용 가능한 WWW-Authenticate challenge를 포함해야 한다.
- 302 Found vs 307 Temporary Redirect: 302를 자동으로 따라갈 때 클라이언트는 POST를 GET으로 바꿀 수 있다. 307/308을 자동으로 따라가면 요청 메서드를 유지해야 한다. 자동 이동 여부와 본문을 다시 전송할 수 있는지는 클라이언트에 달려 있다.
- 201 Created vs 200 OK: 리소스를 새로 생성했다면 201을 쓰고 Location 헤더로 생성된 리소스 URI를 반환하는 것이 관례.
- 422 Unprocessable Content: 콘텐츠 형식과 문법은 이해했지만 담긴 지시를 처리할 수 없는 경우다(RFC 9110 §15.5.21). 400은 더 넓은 요청 오류에 사용할 수 있다.

PATCH 응답도 명시적 freshness 정보와 요청 URI에 일치하는 Content-Location을 갖추면 후속 GET/HEAD에 재사용할 수 있다(RFC 5789 §2). 일반적인 캐시 구현 지원 여부는 별도다. 재시도는 HTTP 의미 외에도 전체 deadline·Retry-After·백오프·중복 실행 방지를 함께 고려한다.

## 실무 관점
- Spring MVC/WebFlux에서는 `@GetMapping`, `@PostMapping` 등으로 메서드를 명시하고, `ResponseEntity<T>`로 상태 코드를 직접 제어한다. `@ResponseStatus`로 예외별 기본 상태 코드를 매핑해두면 컨트롤러 코드가 깔끔해진다.
- PUT을 부분 수정에 잘못 사용하는 실수가 흔하다. PUT은 리소스 전체 표현을 교체하는 것이 원칙이므로, 일부 필드만 보내면 나머지 필드가 null로 덮어써지는 버그가 발생할 수 있다. 부분 수정은 PATCH를 쓴다.
- GET 요청에 캐시 무효화 없이 상태 변경 로직을 넣는 실수(예: `/delete?id=1`을 GET으로 노출)는 CDN/프록시가 GET을 캐시하거나 크롤러가 프리페치(prefetch)하면서 의도치 않은 삭제를 유발할 수 있다.
- GET·PUT·DELETE는 메서드의 의도된 효과가 멱등하다. POST의 자동 재시도는 같은 요청을 반복해도 효과가 같도록 애플리케이션을 설계했거나 원래 요청이 적용되지 않았음을 확인할 수 있는 경우에 한정한다. 결제·주문 API에서는 `Idempotency-Key` 헤더 패턴을 많이 쓴다.
- 상태 코드를 세분화하지 않고 모든 에러를 500으로 뭉뚱그리는 경우, 클라이언트가 일시적 제한·과부하(429/503)와 입력 오류(400/422)를 구분하기 어려워 장애 전파(cascading failure)로 이어질 수 있다.
- 상태 코드만으로 재시도를 허가하지 않는다. 429/503도 요청의 멱등성·실제 처리 여부·남은 deadline과 재시도 예산을 확인하고, 같은 잘못된 입력의 400/422는 입력을 고치기 전 반복하지 않는다. `Retry-After`는 기다릴 시점의 신호이며 중복 부작용의 안전성을 보장하지 않는다.
- `429 Too Many Requests`에 `Retry-After`를 포함해 클라이언트에 다음 요청까지의 대기 시간을 알릴 수 있다.

### 425 Too Early와 TLS 조기 데이터

RFC 8470의 425는 서버가 재생 공격(replay)의 위험이 있는 TLS 조기 데이터(early data)를 처리하지 않겠다는 의미다. 일반적인 과부하나 "아직 작업이 끝나지 않음"에 쓰는 상태 코드가 아니다. 조기 데이터로 보낸 요청이 425를 받으면 재시도할 수 있지만, 그 재시도를 다시 조기 데이터로 보내면 안 된다.

프록시는 이전 홉에서 조기 데이터로 받은 요청을 `Early-Data: 1`로 표시할 수 있다. 이 헤더가 표시된 요청은 현재 홉의 TLS handshake가 끝났다는 사실만으로 과거 홉의 재생 위험이 사라지지 않는다. 중간 프록시는 헤더를 제거하지 않아야 하며, 안전하게 처리할 수 없는 원본 서버는 425로 거부해야 한다. TLS 0-RTT를 도입할 때는 엣지 설정뿐 아니라 프록시와 원본의 처리 정책을 함께 검증한다.

### 202 응답과 비동기 작업 완료는 다른 상태다

`202 Accepted`는 처리를 수락했지만 아직 완료하지 않았다는 뜻이다. 실제 실행 단계에서 거절되거나 실패할 수 있으며, 먼저 보낸 202를 나중에 200이나 500으로 바꿔 전달하는 HTTP 기능은 없다. 따라서 클라이언트는 202를 결제·배치·파일 생성의 최종 성공으로 처리하지 않고, 작업 식별자와 상태 조회 경로 등 API가 정한 완료 확인 계약을 따른다.

서버는 현재 상태와 상태 확인 방법을 응답에 설명하고, 접수 실패와 접수 후 실행 실패를 운영 지표에서도 구분한다. 재시도할 때마다 새 작업을 만들지 않도록 접수 단계의 멱등성도 설계한다. 202 자체가 작업의 영속 저장·정확히 한 번 실행·최종 성공을 보장하는 것은 아니다.

### 조건부 조회와 조건부 쓰기는 결과가 다르다

엔터티 태그(Entity Tag, ETag)는 캐시 재검증과 갱신 유실(lost update) 방지에 쓰이지만 전제조건 실패가 모두 304는 아니다. `If-Match`는 강한 비교(strong comparison)를 사용하므로 약한 ETag로 일치시킬 수 없으며, 일반적인 실패 응답은 `412 Precondition Failed`다. `If-Match: *`는 특정 버전이 아니라 표현의 존재 여부만 요구한다. 동시 갱신과 원자적 검사 구현은 [[RESTful API 설계 원칙#조건부 쓰기로 갱신 유실 방지]]를 참고한다.

RFC 9110의 GET/HEAD에서는 `If-None-Match`의 전제조건이 실패하면 304를 반환한다. 쓰기 요청의 조건 실패는 412다. 예를 들어 `If-None-Match: *`로 PUT 생성하려는데 이미 표현이 있으면 412를 반환한다.

### 대용량 다운로드의 재개와 If-Range

파일 앞부분을 받다가 연결이 끊겼다면, 다음 바이트부터의 `Range`와 기존 응답의 강한 ETag를 담은 `If-Range`로 GET을 보낼 수 있다. 서버가 범위를 처리해 `206 Partial Content`를 반환하면 `Content-Range`의 시작 위치와 표현이 저장한 부분과 맞을 때 이어 쓴다. 다른 압축 방식으로 전달되는 표현은 바이트 위치가 달라질 수 있으므로 처음과 같은 표현을 요청한다.

서버는 일반 전제조건을 먼저 평가한다. GET이 `Range` 없이 `200`으로 응답하게 될 때만 범위를 적용할 수 있다. `If-None-Match`가 일치해 `304`가 되는 요청에서는 범위를 무시한다. RFC 9110에서 범위 처리를 정의한 메서드는 GET이므로 HEAD의 `Range`도 무시한다.

검증자가 달라졌거나 서버가 범위를 무시해 `200 OK`로 전체 표현을 보내면 기존 조각을 교체한다. `416 Range Not Satisfiable`의 `Content-Range: bytes */10`은 현재 표현의 전체 길이가 10바이트라는 뜻이다. 416을 다운로드 완료로 처리하기 전에 표현의 전체 길이와 로컬 상태를 확인한다.

## 심화 Q&A

### Q. PATCH가 멱등하지 않을 수 있다고 했는데, 언제 멱등하고 언제 아닌가?
PATCH 요청 본문이 "필드를 이 값으로 설정하라"(예: JSON Merge Patch)라면 여러 번 보내도 결과가 같으므로 멱등하다. 하지만 "카운터를 1 증가시켜라", "배열에 항목을 추가하라" 같은 상대적 연산을 표현하면 호출 횟수만큼 상태가 달라지므로 비멱등하다. PATCH는 메서드 정의상 멱등성을 요구하지 않으므로 패치 형식과 업무 의미로 판단한다. PUT·DELETE의 멱등성은 HTTP 메서드의 의미상 요구이며 이를 어기는 구현을 메서드 계약의 예외로 일반화하면 안 된다.

### Q. POST로 생성 요청을 두 번 보냈는데 네트워크 문제로 응답을 못 받아 재시도했다면 중복 생성을 어떻게 막는가?
클라이언트가 논리적 작업마다 고유하고 재시도에서는 동일한 `Idempotency-Key`를 헤더에 담아 보내고, 서버는 해당 키로 이미 처리된 요청인지 확인 후 처음 처리 결과를 그대로 반환한다. 키 선점과 결과 기록을 원자적으로 처리하고 동일 키의 다른 본문을 거부해야 한다. 키 보존 기간과 업무 트랜잭션의 연계를 정의하지 않으면 단순 Redis 응답 캐시만으로 동시 요청·프로세스 실패·TTL 만료 후 중복 실행을 막지 못한다.

### Q. 304 Not Modified는 왜 바디가 없는데도 유용한가?
클라이언트가 GET/HEAD에 `If-None-Match`(ETag 기반) 또는 `If-Modified-Since`를 보내면, 서버는 조건에 따라 본문 없이 304를 반환해 저장된 사본의 재사용을 허용한다. 대역폭을 줄이면서 재검증하는 메커니즘이다. `If-None-Match`가 있으면 `If-Modified-Since`는 무시하며, 상태 변경 메서드의 조건 실패에 304를 쓰지 않는다.

브라우저가 `fetch(url, { cache: 'no-cache' })`로 저장된 응답을 재검증하면 서버의 304를 캐시에 반영하고, 호출 코드에는 저장된 본문과 200을 반환할 수 있다. 기본 cache 모드에서 호출 코드가 `If-None-Match`를 직접 지정하면 HTTP 캐시를 우회한다. 이때 네트워크의 304가 빈 본문으로 드러나므로 호출 코드가 보관한 본문을 써야 한다. `no-store`는 새 응답을 HTTP 캐시에 쓰지 않고, `reload`는 기존 항목을 읽지 않고 새 응답을 캐시에 반영한다.

### Q. 리다이렉션 상태 코드 301/302/307/308의 차이는 실무에서 왜 중요한가?
301/308은 영구 이동, 302/307은 임시 이동을 의미한다. 동시에 301/302는 HTTP/1.0 시절부터 내려온 관행 때문에 브라우저가 리다이렉트 시 메서드를 GET으로 바꿔버릴 수 있다(RFC 9110도 "역사적 이유로 사용자 에이전트가 POST를 GET으로 바꿀 수 있다(MAY)"고 명시적으로 허용하는 예외로 규정해뒀을 뿐 스펙 위반은 아니며, 다만 원래 의도와 다르게 동작해 혼란을 준다는 점이 문제다), POST로 폼을 제출했는데 리다이렉트 후 GET으로 바뀌어 파라미터가 유실되는 문제가 생길 수 있다. 307/308은 메서드를 유지하는 리다이렉션이므로 기존 요청 의미를 보존해야 할 때 선택한다. 자동 리다이렉트의 허용 대상과 민감한 요청의 재전송 정책은 별도로 정한다.

### Q. 5xx와 4xx를 구분하는 기준이 애매한 경우는 어떻게 판단하는가?
원인이 클라이언트가 보낸 요청 자체의 문제(잘못된 파라미터, 인증 실패, 권한 없음, 존재하지 않는 리소스)면 4xx, 서버 내부 처리 실패(DB 연결 실패, 예상치 못한 예외, 다운스트림 서비스 장애)면 5xx다. 다운스트림 서비스가 4xx를 반환했다고 해서 내 서비스가 그대로 4xx를 전달해야 하는 것은 아니다. 하위 4xx가 호출자 입력 때문에 발생했는지 내 서비스의 잘못된 자격 증명/요청 때문에 발생했는지 구분한다. 502는 게이트웨이가 유효하지 않은 upstream 응답을 받은 경우, 503은 일시적 서비스 불가, 504는 upstream 응답 지연에 해당하며 하위 4xx를 일괄 변환하지 않는다.

### Q. HEAD와 GET의 차이를 캐싱/모니터링 관점에서 어떻게 활용하는가?
HEAD 응답에는 본문이 없다. RFC 9110 §9.3.2는 대응하는 GET과 같은 헤더를 권고하지만, 본문 생성 과정에서만 구할 수 있는 헤더는 생략할 수 있다. `Content-Length`를 보냈다면 대응하는 GET이 전송했을 바이트 수를 의미한다. 헤더가 없다고 크기가 0이라고 판단하면 안 된다. 동적 응답은 HEAD에도 GET에 가까운 계산 비용이 들 수 있으므로, 헬스체크에는 실제로 검사하려는 범위에 맞춘 경로를 사용한다.

## 관련 개념
- [[HTTP 1.1과 HTTP 2 HTTP 3 비교]]
- [[TLS Handshake 과정]]

## 참고 자료

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — §8.6·§9.2–3의 메서드 의미·HEAD·Content-Length, §10.2.3의 Retry-After, §13–15의 전제조건·Range 평가 순서·202·리다이렉션.
- [RFC 5789 §2](https://www.rfc-editor.org/rfc/rfc5789.html#section-2) — PATCH의 조건부 캐시 재사용과 변경 원자성.
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) — 캐시 재검증.
- [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/#http-network-or-cache-fetch) — HTTP 캐시 모드, 수동 전제조건 헤더와 304 재검증 결과.
- [Spring MVC Request Mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html) — 애노테이션을 통한 요청 메서드 매핑.
- [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) — 429와 Retry-After.
- [RFC 8470 §5·§6](https://www.rfc-editor.org/rfc/rfc8470.html) — TLS 조기 데이터의 425 응답·early data 없는 재시도·Early-Data 홉 전파.
- [RFC 10008 §2–4](https://www.rfc-editor.org/rfc/rfc10008.html#section-2) — QUERY의 안전성·멱등성, 캐시 키, 지원 형식과 CORS.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#http-query-support) — MVC의 QUERY 메서드 매핑.
