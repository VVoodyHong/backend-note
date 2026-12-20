---
category: "네트워크/HTTP와 HTTPS"
tags: ["network", "http", "rest", "상태코드", "api-design"]
aliases: ["HTTP Status Code", "RFC 9110"]
updated: 2026-12-20
---

# HTTP 메서드와 상태 코드

## 핵심 정의
`GET /orders/123`은 주문 123을 조회해 달라는 요청이고 `404 Not Found`는 주문을 찾지 못했을 때 받을 수 있는 응답이다. HTTP 메서드(method)는 클라이언트가 원하는 동작을, 상태 코드(status code)는 서버가 알리는 처리 상황이나 결과를 나타낸다.

상태 코드의 첫 자리로 정보(1xx), 성공(2xx), 리다이렉션(3xx), 클라이언트 오류(4xx), 서버 오류(5xx)를 구별한다.

## 동작 원리 / 구조

### 메서드 속성 표

**안전성**(safety)은 상태 변경을 요청하지 않는지, **멱등성**(idempotence)은 같은 요청을 여러 번 해도 의도한 효과가 한 번과 같은지로 판단한다. 응답을 저장해 다음 요청에 쓸 수 있는지는 별도로 본다.

| 메서드 | 안전 | 멱등 | 응답의 캐시 가능성 |
|---|---|---|---|
| [[#Q. HEAD와 GET의 차이를 캐싱/모니터링 관점에서 어떻게 활용하는가?\|GET·HEAD]] | 예 | 예 | 가능 |
| QUERY | 예 | 예 | 본문을 구분하는 캐시 필요 |
| OPTIONS | 예 | 예 | 불가 |
| PUT·DELETE | 아니요 | 예 | 불가 |
| POST·PATCH | 아니요 | 보장 없음 | 명시적 조건 충족 시 가능 |

캐시에 저장하려면 캐시 구현과 응답 지시어가 모두 허용해야 한다. POST·PATCH의 응답은 명시적인 신선도 정보와 요청 URI와 같은 `Content-Location`을 갖추면 후속 GET·HEAD에 재사용할 수 있다. 다음 POST·PATCH를 저장된 응답으로 대신 처리할 수는 없다.

상품을 조회할 때 서버가 접근 로그를 남겨도 클라이언트는 상태 변경을 요청하지 않았으므로 GET은 안전하다. 반대로 `GET /delete?id=1`로 삭제를 요청하게 만들면 미리 읽기를 하는 클라이언트도 삭제를 일으킬 수 있다.

응답이 달라지면 멱등성도 깨질까? 주문 123이 하나 있고, 없는 주문을 삭제하려 하면 404를 반환하는 API에 `DELETE /orders/123`을 두 번 보냈다.

```text
처음   주문 123 있음
1회    204 → 주문 없음
2회    404 → 주문 없음
```

두 응답은 달라도 주문은 첫 삭제 뒤와 같은 상태다. DELETE는 멱등하지만 변경을 요청하므로 안전하지는 않다. PATCH는 [[#Q. PATCH가 멱등하지 않을 수 있다고 했는데, 언제 멱등하고 언제 아닌가?|배열의 항목을 교체할 때와 추가할 때]] 멱등성이 달라진다.

### 본문이 필요한 조회와 QUERY

GET 본문에는 일반적으로 정의된 의미가 없다. 필터가 길거나 복잡하면 RFC 10008의 `QUERY`로 조회할 수 있다. 조건은 본문에, 본문 형식은 `Content-Type`에 담는다. 대상 리소스가 어떤 형식을 지원하는지는 `Accept-Query` 응답 헤더로 알릴 수 있다. RFC 10008은 `Content-Type`이 빠졌거나 본문 형식과 다르면 요청을 실패시키도록 정한다.

Spring Framework 7.1은 `RequestMethod.QUERY` 매핑을 지원한다. 클라이언트와 프록시가 메서드와 본문을 모두 전달하는지 확인한다. 브라우저에서 다른 출처의 API를 호출한다면 CORS 사전 요청(preflight)도 허용해야 한다. QUERY를 캐시할 때는 조건이 섞이지 않도록 URI와 요청 본문, 관련 메타데이터를 키에 반영한다.

**QUERY를 전달한 프록시가 응답도 저장할까?** 로컬 NGINX 1.30.9에서 `proxy_cache`를 켰다. 원본은 성공 응답에 `Cache-Control: max-age=60`을 붙였다. `QUERY /orders`에는 `Content-Type: application/json`과 `{"status":"paid"}`를 보내고, 두 번째 요청에서만 값을 `pending`으로 바꿨다. 모두 200을 받았다.

| 요청 | 프록시의 캐시 상태 | 원본 호출 수 |
|---|---|---:|
| `GET /health` 두 번 | MISS → HIT | 1 |
| `QUERY /orders` 세 번 | 모두 비어 있음 | 3 |

원본에는 세 조건이 모두 도착했고 차례로 `paid`, `pending`, `paid`를 반환했다. 첫 조건을 반복해도 원본 호출을 줄이지 못했다. 이 버전에서 `proxy_cache_methods QUERY`를 지정하면 설정 검사 단계에서 거절됐다.

### 상태 코드 흐름 예시

앞의 삭제 예와 별개로 주문 123이 존재하는 상태에서 시작한다. 첫 GET에서 서버가 응답의 표현을 식별할 태그(`ETag`)를 보낸다. 두 번째 GET의 `If-None-Match`에 이 태그를 넣었더니 서버는 304를 보냈다. 브라우저가 저장한 본문을 재사용하면 [[#Q. 서버가 304를 보냈는데 호출 코드가 200을 읽을 수 있는가?|호출 코드에는 200으로 보일 수 있다]].

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    accTitle: 주문 123의 처음 조회와 조건부 조회
    accDescr: 클라이언트가 주문 123을 조회하면 서버는 200과 본문, ETag v3를 보낸다. 표현이 그대로일 때 클라이언트가 같은 태그를 If-None-Match로 보내면 서버는 304를 본문 없이 돌려준다.
    participant C as 클라이언트
    participant S as 서버
    C->>S: GET /orders/123
    S-->>C: 200 · 본문과 ETag "v3"
    C->>S: 같은 GET · If-None-Match "v3"
    S-->>C: 304 · 본문 없음
```

같은 API의 생성·수정·삭제에서는 요청을 이행하지 못한 이유에 따라 다음처럼 응답할 수 있다.

| 요청 | 이 예의 조건 | 응답 |
|---|---|---|
| `POST /orders` | 재고 부족 | `409 Conflict` |
| `PUT /orders/123` | 자격 증명 만료 | `401 Unauthorized` |
| `DELETE /orders/999` | 주문 없음 | `404 Not Found` |

### 자주 혼동되는 상태 코드
- **401**은 요청에 유효한 인증 정보가 없을 때 쓴다. 응답에 `WWW-Authenticate`로 적용 가능한 인증 방식을 제시해야 한다. **403**은 서버가 요청을 이해했지만 이행을 거절한 경우다. 403만 보고 인증이 성공했다고 판단할 수 없다.
- **302와 307**은 모두 임시 이동이다. 자동으로 따라갈 때 302에서는 POST를 GET으로 바꿀 수 있고, 307에서는 메서드를 유지해야 한다. [[#Q. 리다이렉션 뒤 POST 본문도 다시 전송되는가?|본문을 다시 보내지 못하는 클라이언트]]의 동작도 확인한다.
- **201 Created**는 리소스를 만들었다는 뜻이다. [[#202 응답과 비동기 작업 완료는 다른 상태다|접수한 뒤 처리하는 202]]와 구분한다. `Location`이 상대 주소라면 [[RESTful API 설계 원칙#Q. 생성 응답에서 201 Created와 Location 헤더를 언제 사용하는가?|생성 요청의 끝 슬래시에 따라 달라진 주소]]처럼 요청 대상 URI를 기준으로 해석한다.
- **421 Misdirected Request**는 대상 URI를 처리할 수 없는 서버나 연결에 요청이 도착했다는 신호다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교#서로 다른 호스트 이름이 한 HTTP/2 연결을 쓸 때|기존 연결에서 421을 받고 새 연결로 다시 조회한 예]]에서 요청 대상과 TLS 연결을 열 때 알린 서버 이름(SNI)을 비교한다.
- **422**는 콘텐츠 형식과 문법은 이해했지만 담긴 지시를 처리할 수 없는 경우다. 400은 더 넓은 요청 오류에 사용할 수 있다.

### JSON 요청의 미디어 타입과 압축 형식

`Content-Type: application/json`은 압축 등을 해제한 뒤 읽을 표현이 JSON임을 뜻한다. `Content-Encoding: gzip`은 본문이 gzip으로 압축되어 있음을 나타낸다. 서버가 지원하지 않는 코딩 때문에 요청을 거절한다면 RFC 9110은 415와 응답 `Accept-Encoding`으로 수용할 코딩을 알리도록 권고한다.

Spring MVC 7.1.0·Tomcat 11.0.27·Jackson 3.1.8의 루프백에 같은 주문 JSON `{"id":42}`를 보냈다. 두 요청 모두 `Content-Type: application/json`이며 별도의 압축 해제기는 두지 않았다.

| 전송 본문 | 응답 | 컨트롤러 메서드 호출 |
|---|---|---|
| 일반 JSON | 200 | 1회 |
| gzip 압축 · `Content-Encoding: gzip` | 400 | 0회 |

압축 요청의 경로 매핑은 성공했다. 그 뒤 JSON 변환기가 압축된 첫 바이트에서 실패해 `HttpMessageNotReadableException`이 발생했다. 이 400에는 `Accept-Encoding`이 없었다. 장애를 추적할 때는 프록시나 서버가 어느 단계에서 압축을 해제하고, 애플리케이션이 실제로 어떤 바이트를 받았는지 확인한다.

## 실무 관점

Spring MVC와 WebFlux에서는 `@GetMapping`, `@PostMapping` 등으로 메서드를 지정하고 `ResponseEntity<T>`로 상태와 헤더를 정할 수 있다. 예외에 기본 상태를 지정할 때는 `@ResponseStatus`도 쓴다.

### 실패한 요청을 다시 보낼 때

- **입력을 고쳐야 하는가?** 요청 형식이나 내용 때문에 400·422를 받았다면 같은 입력을 그대로 보내도 문제가 남는다.
- **같은 작업이 두 번 적용될 수 있는가?** 주문 생성 POST는 최초 요청이 적용되지 않았다고 확인하거나, [[#Q. 주문 생성 POST의 응답을 놓쳤다면 어떻게 중복을 막는가?|같은 주문의 중복 생성을 막는 계약]]이 있을 때 자동 재시도를 고려한다.
- **기다릴 시간이 남았는가?** 요청이 너무 잦아 429를 받거나 일시적 과부하로 503을 받았다면 `Retry-After`가 있는지 본다. [[HTTP 호출 타임아웃과 재시도 예산#Retry-After와 남은 시간|기다린 뒤 다음 시도에 쓸 시간]]이 부족하거나 재시도 횟수를 소진했으면 멈춘다. 이 헤더로 앞선 요청의 적용 여부를 알 수는 없다.

### 100 Continue와 최종 응답

파일을 올리는 HTTP/1.1 클라이언트는 `Expect: 100-continue`를 헤더에 보내고, 본문을 전송하기 전에 서버가 보낸 응답을 볼 수 있다. `100 Continue`를 받으면 본문을 이어 보낸 뒤 최종 상태 코드를 기다린다. 헤더만 보고 거부할 수 있으면 상대가 먼저 최종 오류를 보낼 수 있다.

NGINX 1.30.8에서 요청 본문 버퍼링을 켰다. 클라이언트는 헤더를 먼저 보내고 `100`을 받은 경우에만 4바이트 본문을 보냈다.

| 요청 경로의 조건 | 받은 상태 순서 | 본문이 앱에 도달했나? |
|---|---|---|
| 정상 저장 | 100 → 201 | 4바이트 도착 |
| 저장 서비스 일시 실패 | 100 → 503 | 4바이트 도착 |
| 프록시 크기 제한 3바이트 | 413 | 본문 전송 없음 |

위의 두 `100`은 프록시가 보냈다. 원본 앱은 본문을 전달받고 최종 상태를 정했다. 프록시의 중간 응답은 다음 전송 단계로 넘어가도 된다는 신호다. 업로드 성공은 최종 응답으로 판단하며, HTTP 클라이언트가 `100`을 기다리는 시간은 구현에 따라 다르다.

#### 같은 413을 받아도 본문을 이미 보냈을 수 있다

curl 8.7.1로 로컬 HTTP/1.1 서버에 같은 4바이트 `ABCD`와 `Expect: 100-continue`를 보냈다. 서버는 헤더를 받은 뒤 600ms를 기다렸다가 중간 응답 없이 `413`을 보냈다. curl의 `--expect100-timeout`만 바꿨다.

| 중간 응답을 기다리는 시간 | 413 전에 서버가 받은 본문 |
|---|---|
| 0.2초 | `ABCD` · 4바이트 |
| 1초 | 0바이트 |

짧게 기다린 curl은 100을 받기 전에 본문을 보냈다. 본문 전송 여부는 송신량으로, [[리버스 프록시#업로드를 거부한 곳이 프록시일까, 앱일까?|413을 반환한 서버]]는 프록시와 앱의 기록으로 확인한다.

### 103 Early Hints 뒤에 오는 최종 응답

`103`은 클라이언트가 최종 응답을 기다리는 동안 필요한 리소스를 알아볼 수 있게 보내는 중간 응답이다. 예를 들어 주문 화면의 서버는 `Link: </portal.css>; rel=preload; as=style`을 먼저 보내고 주문 데이터 조회가 끝난 뒤 최종 상태를 보낼 수 있다.

로컬 NGINX 1.30.8 뒤의 원본에서 같은 `Link`를 담은 103을 보낸 뒤, 조회 결과를 200 또는 503으로 반환했다. 프록시의 103 전달 조건만 바꿔 클라이언트가 받은 상태 줄을 읽었다.

| 프록시 설정 | 주문 화면 성공 | 주문 화면 조회 실패 |
|---|---|---|
| `early_hints 0` | 200 | 503 |
| `early_hints 1` | 103 → 200 | 103 → 503 |

주문 화면의 성공과 실패는 마지막 상태로 판단한다. 위 표에서는 HTTP/1.1 클라이언트가 중간 상태를 전달받았는지 확인했다.

Chrome 159.0.8154.58에서는 새 프로필로 같은 HTML을 열었다. 로컬 서버가 900ms 뒤 최종 `200`을 보내도록 두고, `/portal.css` 요청이 도착한 순서를 세 번씩 기록했다.

| 브라우저 연결 | `103` 전송 | 서버에서 본 순서 |
|---|---|---|
| HTTP/1.1 | 예 | `103` → `200` → CSS 요청 |
| HTTP/2 | 예 | `103` → CSS 요청 → `200` |
| HTTP/2 | 아니요 | `200` → CSS 요청 |

이 Chrome에서 `103`의 preload 힌트는 HTTP/2에서 CSS 요청을 앞당겼다. 프록시가 상태 줄을 전달하는지와 브라우저가 실제로 리소스를 먼저 요청하는지를 각각 확인한다.

### 425 Too Early와 TLS 조기 데이터

`425 Too Early`는 서버가 재생될 수 있는 요청을 처리하지 않겠다는 응답이다. 서버의 과부하나 아직 끝나지 않은 작업을 나타내는 용도로 쓰지 않는다.

- **클라이언트** — TLS 조기 데이터(early data)로 요청을 보내고 425를 받았다면 RFC 8470 §4는 재시도를 요구한다. §5.2는 사용자 에이전트가 자동으로 재시도하길 권고하고, 이때 다시 조기 데이터로 보내는 것은 금지한다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교#Q. HTTP/3에서 0-RTT로 보낼 요청은 어떻게 고르는가?|HTTP/3 주문 조회]]에서는 호출 코드가 425를 받아 직접 다시 보냈다.
- **프록시** — 클라이언트와의 TLS 핸드셰이크가 끝나기 전에 요청을 넘긴다면 `Early-Data: 1`을 붙인다. 이 헤더가 이미 있는 요청을 전달할 때는 헤더를 유지하고, 해당 요청에 425를 받으면 앞단에도 425를 전달한다.
- **원본 서버** — 프록시와 맺은 TLS 연결은 이미 준비됐어도 앞선 구간에서 조기 데이터를 썼을 수 있다. `Early-Data: 1`이 있는 요청을 안전하게 처리할 수 없다면 425로 거부한다.

### 202 응답과 비동기 작업 완료는 다른 상태다

`202 Accepted`는 서버가 요청을 접수했고 처리는 아직 끝나지 않았다는 뜻이다. 나중에 실행이 실패해도 이미 보낸 202를 500으로 바꿔 전달할 수 없다. [[에러 응답 표준화#Q. 202 이후 작업이 실패하면 어떻게 알릴까?|파일 변환 예제]]에서는 202와 함께 받은 상태 URI를 조회해 최종 결과를 확인한다.

서버는 응답에 작업 식별자와 상태 확인 방법을 담고, 접수 실패와 접수 후 실행 실패를 나눠 집계한다. 202만으로는 작업이 영속 저장됐는지, 한 번만 실행될지 알 수 없다. 같은 접수를 재시도해도 새 작업이 만들어지지 않게 멱등성을 설계한다.

### 조건부 조회와 조건부 쓰기는 결과가 다르다

엔터티 태그(Entity Tag, ETag)는 캐시 재검증과 갱신 유실(lost update) 방지에 쓰인다. `If-Match`에 태그를 쓰면 강한 비교(strong comparison)를 하므로 약한 ETag와 일치할 수 없다. 조건에 실패하면 일반적으로 `412 Precondition Failed`가 돌아온다.

`If-Match: *`는 현재 표현이 존재하기만 하면 된다. 특정 버전에서만 수정하려면 강한 태그를 보낸다. [[RESTful API 설계 원칙#두 요청 모두 검사 시점에는 버전이 맞았다면?|두 요청이 모두 HTTP 검사를 통과한 경우]]에는 저장 시점의 버전도 확인한다.

RFC 9110에서 `If-None-Match`는 약한 비교(weak comparison)를 한다. 현재 표현의 ETag가 `"v3"`이고 조건 없는 조회는 200이라고 하자. 약한 태그 `W/"v3"`를 **어느 헤더에 넣느냐**에 따라 RFC가 정한 GET 응답이 달라진다.

| GET에 보낸 헤더 | 결과 |
|---|---|
| `If-None-Match: W/"v3"` | 약한 비교에서 일치해 304 |
| `If-Match: W/"v3"` | 강한 비교에서 불일치해 412 |

실제로는 **어느 코드가 조건을 검사했는지** 확인한다. Spring Framework 7.1.1의 `ServletWebRequest.checkNotModified()`에 표의 두 GET을 전달했다. `If-None-Match`에서는 304로 끝났지만 `If-Match`에서는 다음 처리를 계속했다. 같은 약한 태그를 `If-Match`로 보낸 **PUT**은 412로 끝났다.

7.1.0과 7.1.1에서 이 메서드는 GET·HEAD의 `If-Match` 검사를 건너뛴다. GET에 값이 다른 `If-Match: "v2"`를 보내도 다음 처리가 이어졌다. GET에 이 조건을 지원하는 API라면 최종 응답까지 확인한다.

서버는 인증·대상 존재 등 요청의 일반 검사를 먼저 한다. 조건이 없어도 GET이 404라면 `If-None-Match: *`를 붙여도 그대로 404다. 쓰기 요청에서 `If-None-Match` 조건이 실패하면 412를 반환한다. 예를 들어 새 대상을 만들려는 PUT에 `If-None-Match: *`를 붙였는데 이미 표현이 있으면 412다.

ETag를 검사하는 위치에 따라 같은 304에도 백엔드 조회가 실행될 수 있다. [[DispatcherServlet 요청 처리 흐름#같은 304에서도 주문을 조회했는가?|Spring MVC의 주문 조회 횟수]]를 비교한다.

#### 날짜 조건과 ETag 조건을 같이 보낸 경우

주문 42가 2026년 7월 1일 UTC `09:00:10`에 바뀌었고 현재 ETag는 `"v3"`다. Spring Framework 7.1.1의 `ServletWebRequest.checkNotModified()`에 요청마다 날짜 조건 하나를 넣고 ETag 조건을 추가해 비교했다.

표에는 시각만 줄여 썼다. 실제 GET에는 다음처럼 날짜 전체를 보냈다.

```http
If-Modified-Since: Wed, 01 Jul 2026 09:00:20 GMT
```

| 요청의 날짜 조건 | 함께 보내는 ETag 조건 | 처리 결과 |
|---|---|---|
| GET · `If-Modified-Since`, `09:00:20` | 없음 | 304 |
| 같은 GET | `If-None-Match: "v2"` | 정상 조회 계속 |
| PUT · `If-Unmodified-Since`, `09:00:00` | 없음 | 412 |
| 같은 PUT | `If-Match: "v3"` | 정상 쓰기 처리 계속 |

날짜 조건에 `09:00:20`이나 `09:00:00`만 보내면 유효한 HTTP 날짜로 해석되지 않아 첫째·셋째 행 모두 처리가 계속됐다.

날짜가 올바르더라도 RFC 9110 §13.2.2에 따라 GET·HEAD에 `If-None-Match`가 있으면 `If-Modified-Since`를, PUT의 `If-Match`가 있으면 `If-Unmodified-Since`를 건너뛴다. 위 GET의 `"v2"`는 현재 태그와 달라 새 표현을 읽고, PUT의 `"v3"`는 현재 태그와 일치해 쓰기 처리가 이어진다.

### 쓰기 요청 뒤 HTTP 캐시 무효화

RFC 9111 §4.4에 따라 HTTP 캐시는 자신을 통과한 PUT·POST·DELETE 등 안전하지 않은 메서드에 2xx나 3xx 응답을 받으면 대상 URI의 저장 응답을 무효화한다. 무효화는 저장 응답을 지우거나, 다음에 사용하기 전에 반드시 재검증하도록 표시하는 동작이다.

예를 들어 `GET /orders/123`의 응답 `200`, ETag `"v3"`를 저장한 캐시가 같은 주소의 `PUT`에서 `204`를 받으면 이 사본을 다시 쓰기 전에 제거하거나 재검증해야 한다. 다른 캐시나 `/orders` 목록까지 함께 바뀐다는 보장은 없다. 같은 출처의 `Location`·`Content-Location`이 가리키는 URI는 추가로 무효화할 수 있다.

**실제 프록시도 PUT 뒤에 이 사본을 버릴까?** 로컬 NGINX 1.30.9에서 `proxy_cache`를 켜고 캐시 대상 메서드는 기본값인 GET·HEAD로 뒀다. 원본은 시험용 주문의 버전만 본문에 넣어 `Cache-Control: public, max-age=60`으로 응답했다.

```text
GET   MISS → 원본 v3
PUT   204  → 원본 v4로 변경
GET   HIT  → 캐시 v3
```

같은 프록시를 지났지만 마지막 GET은 원본에 도착하지 않았다. 이 구성에서 PUT은 캐시 처리 경로를 건너뛰었고 앞의 GET 사본이 남았다. 캐시를 끄고 같은 순서로 실행하자 마지막 GET은 v4를 읽었다. 쓰기 직후 최신 조회가 필요하면 해당 경로의 캐시 사용 여부와 실제 무효화 결과를 함께 확인한다.

### 대용량 다운로드의 재개와 If-Range

파일의 앞부분을 받다가 연결이 끊기면 `Range`에 다음 바이트 위치를, `If-Range`에 기존 응답의 강한 ETag를 넣어 GET을 보낼 수 있다. `206 Partial Content`가 오면 `Content-Range`의 시작 위치와 표현이 저장한 조각과 맞을 때만 이어 쓴다.

압축 방식을 바꾸면 같은 파일도 바이트 위치가 달라질 수 있다. [[CDN 동작 원리#압축 표현의 ETag와 이어받기|자동 압축 해제 뒤 이어받기 결과]]에서 읽은 바이트와 ETag가 가리키는 표현을 비교한다.

서버는 일반 전제조건을 먼저 평가한다. GET이 `Range` 없이 `200`으로 응답하게 될 때만 범위를 적용할 수 있다. `If-None-Match`가 일치해 `304`가 되는 요청에서는 범위를 무시한다. RFC 9110에서 범위 처리를 정의한 메서드는 GET이므로 HEAD의 `Range`도 무시한다.

검증자가 달라졌거나 서버가 범위를 무시해 `200 OK`로 전체 표현을 보내면 기존 조각을 교체한다. `416 Range Not Satisfiable`의 `Content-Range: bytes */10`은 현재 표현의 전체 길이가 10바이트라는 뜻이다. 416을 다운로드 완료로 처리하기 전에 표현의 전체 길이와 로컬 상태를 확인한다.

NGINX 1.30.8에서 `0123456789`를 내려받아 강한 ETag를 얻었다. 같은 파일에 `GET`과 `Range: bytes=3-5`를 보내면서 조건만 바꿨다.

| 이번 요청의 조건 | 상태와 본문 |
|---|---|
| `If-Range`에 현재의 강한 ETag | 206 · `345` |
| 같은 태그를 약한 `If-Range`로 보냄 | 200 · `0123456789` 전체 |
| `If-None-Match`가 현재 태그에 일치 | 304 · 본문 없음 |
| 파일이 `abcdefghij`로 바뀌고 ETag도 변경됨 · 이전 `If-Range` | 200 · `abcdefghij` 전체 |

첫 행의 `Content-Range`는 `bytes 3-5/10`이다. 세 번째 행은 범위를 처리하기 전에 304로 결정됐다. 마지막 행에서는 **ETag까지 바뀌었다.**

NGINX의 같은 길이 캐시 응답에서 `bytes=99-`는 416과 `Content-Range: bytes */10`을 받았다. HEAD에 범위를 보냈을 때 이 구성은 206 헤더를 반환했지만 본문 없이 끝났다. 이어받기는 GET의 상태·범위와 실제 수신 바이트로 확인한다. 프록시가 캐시를 채우는 방식은 [[리버스 프록시#캐시를 채우는 업스트림 메서드를 확인한다]]를 참고한다.

#### 같은 크기로 파일을 교체하면 이전 조각을 이어 써도 될까?

NGINX 1.30.9는 정적 파일의 수정 시각과 길이로 ETag를 만든다. `0123456789`에서 `012`를 저장한 뒤 같은 경로의 파일을 `abcdefghij`로 교체했다. 이전 ETag를 `If-Range`에 넣고 `Range: bytes=3-`로 요청했다.

| 수정 시각 | 응답 | 저장한 결과 |
|---|---|---|
| 그대로 | 206 · `defghij` | `012defghij` |
| 1초 뒤 | 200 · 전체 | `abcdefghij` |

첫 행은 내용이 바뀌어도 태그가 같았다. `206`을 보고 그대로 이어 쓰면 두 버전이 섞인다. 이어받기를 제공할 때는 같은 길이의 파일을 교체해도 ETag가 바뀌는지 확인한다.

#### 부분 응답의 다이제스트는 어느 바이트를 검사할까?

RFC 9530의 `Content-Digest`는 이번 HTTP 메시지가 보낸 본문에, `Repr-Digest`는 선택한 표현 전체에 해시를 적용한다. 위와 같은 파일 `0123456789`를 별도의 로컬 HTTP 서버에서 압축 없이 내려주고 두 필드의 SHA-256을 대조했다.

세 응답 모두 `Repr-Digest`의 입력은 전체 10바이트였다. `Content-Digest`는 실제로 받은 본문에 따라 입력 길이가 달라졌다.

| 요청과 응답 | 읽은 본문 | 본문 해시 입력 |
|---|---|---|
| 전체 GET · 200 | `0123456789` | 10바이트 |
| 범위 GET · 206 | `345` | 3바이트 |
| HEAD · 200 | 없음 | 0바이트 |

206 응답에서는 받은 `345`만 해시해 본문을 확인하고, 기존 조각과 합친 파일은 표현 전체의 다이제스트로 검증했다. HEAD는 `Content-Length: 10`을 받았어도 실제 본문이 비어 있으므로 본문 다이제스트의 입력은 0바이트였다. 이어받기 시 같은 표현을 고르는 조건과, 신뢰할 수 있는 다이제스트로 수신 바이트를 검증하는 조건을 각각 확인한다.

## 심화 Q&A

### Q. PATCH가 멱등하지 않을 수 있다고 했는데, 언제 멱등하고 언제 아닌가?
같은 JSON Patch 형식에서도 연산에 따라 다르다. 주문의 `items`가 처음에 `["책"]`이고 다른 변경이나 버전 검사는 없다고 하자. 각 행은 이 초기 상태에서 시작해 값이 `"펜"`인 연산을 두 번 적용한 결과다.

| 연산과 경로 | 한 번 적용 | 두 번 적용 |
|---|---|---|
| `replace` · `/items/0` | 펜 | 펜 |
| `add` · `/items/-` | 책, 펜 | 책, 펜, 펜 |

첫 번째는 첫 상품을 지정한 값으로 교체한다. 두 번째는 매번 배열 끝에 상품을 추가한다. PATCH를 재시도하기 전에는 연산과 업무 효과를 확인한다. PUT은 대상의 상태를 요청에 담은 표현으로 교체한다. 일부만 바꿀 때는 [[RESTful API 설계 원칙#PATCH의 누락·null·배열 의미|PATCH 문서 형식별로 배열과 생략한 필드가 어떻게 처리되는지]]를 확인한다.

### Q. 주문 생성 POST의 응답을 놓쳤다면 어떻게 중복을 막는가?
멱등성 키를 지원하는 API라면 처음과 같은 `Idempotency-Key`를 보낸다. 첫 시도의 결과까지 저장됐다면 서버는 **같은 작업인지** 확인한 뒤 그 결과를 돌려줄 수 있다.

같은 키에 다른 금액을 보내면 거절하는 API도 JSON 필드의 순서만 달라졌을 때는 같은 요청으로 볼 수 있다. [[멱등성 키 설계#같은 결제를 다른 JSON 바이트로 재전송한 경우|본문 바이트와 업무 입력을 비교한 예]]처럼 계약에 따라 판단 기준이 다르다.

주문과 결과 기록을 함께 커밋하면 [[멱등성 키 설계#키 생성 주체와 검증|한 번 호출한 POST가 두 번 도착해도]] 기존 결과를 찾을 수 있다. [[멱등성 키 설계#Q. Redis를 복구했는데 완료 키가 없다면?|복구한 Redis에 완료 키가 없을 때]]도 캐시만 보고 주문을 다시 만들지 않는다.

### Q. 서버가 304를 보냈는데 호출 코드가 200을 읽을 수 있는가?
**브라우저와 호출 코드 중 누가 조건 헤더를 넣었는지**에 따라 달라진다. 브라우저가 재검증했다면 원본의 `304 Not Modified`를 캐시에 반영하고 호출 코드에는 저장된 `200`과 본문을 돌려줄 수 있다.

- `fetch(url, { cache: "no-cache" })`는 저장된 응답이 있으면 다시 검증한다.
- 기본 캐시 모드에서 호출 코드가 `If-None-Match`를 직접 넣으면 HTTP 캐시를 우회한다. 서버가 `304`를 보내면 호출 코드가 빈 본문을 받으므로 직접 보관한 사본이 필요하다.
- `no-store`는 HTTP 캐시에서 읽거나 쓰지 않는다. `reload`는 기존 항목을 읽지 않고 새 응답을 캐시에 반영한다.

#### 같은 본문을 써도 캐시의 재검증 정책은 바뀔까?

Chrome 159.0.8154.58의 캐시에 사본이 없는 URL 두 개를 준비했다. 각 URL에 기본 옵션의 `fetch`를 세 번 연달아 보냈다. 첫 응답은 `200`, 주문 123의 JSON, ETag `"v3"`, `Cache-Control: no-cache`였다. 두 번째 요청은 브라우저가 같은 ETag로 재검증했고, 원본은 본문 없이 `304`를 반환했다.

| 두 번째 응답의 `Cache-Control` | 세 번째 조회의 원본 로그 |
|---|---|
| `max-age=180` | 요청 없음. 브라우저가 갱신한 캐시 사용 |
| 헤더 생략 | 같은 ETag로 재검증해 다시 304 |

JavaScript는 두 경로 모두 매번 `200`과 같은 주문 본문을 읽었다. 첫 경로에서는 두 번째 조회부터 저장된 `Cache-Control`이 바뀌었다. 이름이 같은 헤더를 새 값으로 바꾸는 것과 헤더를 보내지 않는 것은 효과가 다르다. 캐시를 진단할 때는 **원본의 상태·헤더**와 **호출 코드가 읽은 상태·헤더**를 각각 확인한다.

### Q. 리다이렉션 뒤 POST 본문도 다시 전송되는가?
307·308을 따라가면 POST 메서드가 유지된다. **요청 본문을 다시 읽을 수 없다면** 클라이언트가 이동을 중단할 수도 있다. curl 8.7.1에서 `--location --data 'id=42'`로 본문이 `id=42`인 `POST`를 보냈다. 서버가 `Location: /receipt`로 응답한 뒤 같은 호스트에서 받은 요청을 확인했다.

| 처음 응답 | `/receipt`가 받은 요청 |
|---|---|
| 301 또는 302 | `GET`, 본문 없음 |
| 303 | `GET`, 본문 없음 |
| 307 또는 308 | `POST`, 본문 `id=42` |

301·308은 영구 이동, 302·307은 임시 이동이다. 301·302 뒤에는 클라이언트가 POST를 GET으로 바꿀 수 있다. 생성 결과를 **다른 URI에서 조회**하게 할 때는 303이 그 의도를 표현한다. 자동 추적 여부와 전달할 인증 정보는 따로 정한다.

Go 1.27.5의 `http.Client`로 `POST` 본문 `id=42`를 보냈다. 도착 서버는 200을 반환한다. 클라이언트가 5바이트 본문을 새로 읽는 함수 `Request.GetBody`를 갖고 있는지 바꿔 봤다.

| 이동 응답 | `GetBody` | `/receipt` 수신 | 최종 상태 |
|---|---|---|---|
| 307 | 있음 | POST와 본문 | 200 |
| 307 | 없음 | 요청 없음 | 307 |
| 308 | 없음 | 요청 없음 | 308 |
| 303 | 없음 | GET만 | 200 |

최종 상태가 307·308로 남은 두 실행에서 `Do`는 오류를 반환하지 않았다. 파일이나 스트림에서 읽은 본문을 재전송해야 한다면 **최종 응답 상태와 도착 서버의 수신 기록**도 확인한다. 303은 본문 없이 GET으로 이어져 `GetBody`가 필요 없었다.

### Q. 하위 서비스가 4xx를 보냈다면 호출자에게도 4xx를 줄까?
하위 서비스가 4xx를 보냈어도 **어느 쪽이 잘못된 입력을 보냈는지**에 따라 달라진다. 호출자가 준 값·인증 정보·권한·대상이 문제라면 4xx를 쓴다. 우리 서비스가 잘못된 요청이나 자격 증명을 보내 처리에 실패했다면 5xx를 쓴다.

| 관찰한 상황 | 상태 |
|---|---|
| 게이트웨이가 주문 서버로부터 형식이 잘못된 응답을 받음 | 게이트웨이의 502 |
| 주문 서버가 일시적 과부하로 처리를 거절함 | 주문 서버가 503을 반환할 수 있음 |
| 게이트웨이가 기한 안에 주문 서버 응답을 받지 못함 | 게이트웨이의 504 |

504는 게이트웨이가 기다린 결과를 알려 준다. 주문이 저장됐는지는 [[리버스 프록시#Q. 클라이언트는 504를 받았는데 주문 서버에는 성공 기록이 남을 수 있는가?|504 응답과 주문 저장 시점]]처럼 업무 상태에서 확인한다.

### Q. HEAD와 GET의 차이를 캐싱/모니터링 관점에서 어떻게 활용하는가?
HEAD로 본문 전송 없이 GET의 캐시 정보를 확인할 수 있다. 하지만 동적 응답은 HEAD에도 GET에 가까운 계산 비용이 들 수 있다. 헬스체크에는 실제로 검사하려는 범위에 맞춘 경로를 쓴다.

RFC 9110 §9.3.2는 대응하는 GET과 같은 헤더를 권고하지만 본문을 생성해야만 알 수 있는 헤더는 생략할 수 있다. `Content-Length`가 있다면 GET이 전송했을 바이트 수다. 헤더가 없다고 크기가 0이라는 뜻은 아니다.

같은 연결에서 HEAD·304·204의 바이트 수와 다음 GET을 비교한 결과는 [[HTTP Keep-Alive와 커넥션 풀링#본문이 없는 응답은 어디에서 끝나는가?|본문이 끝나는 위치]]에서 확인한다.

RFC 9111 §4.3.5에 따르면 캐시는 `HEAD`의 200 응답으로 기존 GET 응답의 메타데이터를 갱신할 수 있다. 이때 받은 `ETag`·`Last-Modified`가 저장된 값과 일치하고, HEAD에 `Content-Length`가 있다면 길이도 같아야 한다.

캐시에는 주문 123의 `ETag: "v3"`가 있는데 HEAD에서 `"v4"`가 왔다면 기존 GET 응답은 오래된 응답(stale)으로 취급한다.

## 관련 개념
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [TLS Handshake 과정](TLS%20Handshake%20과정.md)

## 참고 자료

### 메서드와 요청 형식

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html) — 메서드(§9.2–9.3), 날짜(§5.6.7), 표현의 형식·코딩·길이(§8.3–8.4·8.6·12.5.3), `Expect`(§10.1.1·15.2.1), `Retry-After`(§10.2.3), 전제조건·범위·상태 코드(§13–15).
- [RFC 5789 §2](https://www.rfc-editor.org/rfc/rfc5789.html#section-2) — PATCH의 조건부 캐시 재사용과 변경 원자성.
- [RFC 6902 §4](https://www.rfc-editor.org/rfc/rfc6902.html#section-4) — 배열 끝에 추가하는 `add`와 기존 값의 `replace`.
- [RFC 10008 §2–4](https://www.rfc-editor.org/rfc/rfc10008.html#section-2) — QUERY의 안전성·멱등성, 캐시 키, 지원 형식과 CORS.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#http-query-support) — MVC의 QUERY 메서드 매핑.
- [NGINX 1.30.9 업스트림 처리](https://raw.githubusercontent.com/nginx/nginx/release-1.30.9/src/http/ngx_http_upstream.c) — `ngx_http_upstream_cache()`에서 캐시 대상이 아닌 메서드를 처리하는 분기.
- [NGINX 캐시 대상 메서드](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_methods) — 전달이 가능한 메서드와 프록시가 캐시에 넣는 메서드의 범위.
- [Spring MVC Request Mapping](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html) — `@GetMapping`·`@PostMapping`에 대응하는 요청 메서드 선택.
- [Spring 7.1.0 JSON 읽기](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/http/converter/AbstractJacksonHttpMessageConverter.java#L343-L369) · [기본 예외 변환기](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/support/DefaultHandlerExceptionResolver.java#L638-L651) — JSON 읽기 실패의 예외와 400 처리.

### 중간 응답과 재시도

- [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) — 429와 Retry-After.
- [curl `--expect100-timeout`](https://curl.se/docs/manpage.html#--expect100-timeout) — 중간 응답의 대기 시간과 기한 뒤의 본문 전송.
- [RFC 8297 §2](https://www.rfc-editor.org/rfc/rfc8297.html#section-2) · [NGINX Early Hints](https://nginx.org/en/docs/http/ngx_http_core_module.html#early_hints) — 중간 응답의 리소스 힌트와 프록시 전달 조건.
- [Chromium Early Hints](https://chromium.googlesource.com/chromium/src/+/5c8c8bf7bcc9863ae4863b78bce7fd427f592a2d/docs/early-hints.md) — 브라우저가 힌트를 적용하는 요청 범위와 HTTP 버전.
- [RFC 8470 §4–6](https://www.rfc-editor.org/rfc/rfc8470.html) — TLS 조기 데이터의 425 응답·early data 없는 재시도·Early-Data 홉 전파.

### 조건부 요청과 부분 응답

- ServletWebRequest [7.1.0](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/ServletWebRequest.java#L205-L231) · [7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/web/context/request/ServletWebRequest.java) — `checkNotModified`의 전제조건 검사 순서와 GET·HEAD의 `If-Match` 처리 범위.
- [RFC 9111: HTTP Caching §4.3–4.4](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.3) · [§3.2](https://www.rfc-editor.org/rfc/rfc9111.html#section-3.2) — 304의 저장 헤더 갱신, HEAD로 저장된 GET을 갱신하는 조건, 쓰기 응답 뒤 캐시 무효화 범위.
- [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/#http-network-or-cache-fetch) — §4.6의 HTTP 캐시 모드, 수동 전제조건 헤더와 304 재검증 결과.
- [NGINX 1.30.9의 ETag 생성](https://raw.githubusercontent.com/nginx/nginx/release-1.30.9/src/http/ngx_http_core_module.c) — `ngx_http_set_etag()`가 응답의 최종 수정 시각과 콘텐츠 길이를 사용하는 부분.
- [NGINX 1.30.8 범위 응답 필터](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/modules/ngx_http_range_filter_module.c#L146-L251) — 응답 헤더에서 범위를 적용하는 조건과 206·416 분기.
- [RFC 9530 부록 B.1–B.3](https://www.rfc-editor.org/rfc/rfc9530.html#appendix-B.3) — 전체 응답, HEAD, 부분 응답의 본문과 표현 다이제스트.

### 리다이렉션과 본문 재전송

- [curl `--location`](https://curl.se/docs/manpage.html#-L) — 리다이렉션을 따라갈 때 POST 본문과 메서드를 처리하는 기본 동작.
- [Go 1.27.5 HTTP Client.Do](https://pkg.go.dev/net/http@go1.27.5#Client.Do) — 리다이렉션의 메서드 선택과 307·308의 본문 재생 조건.
