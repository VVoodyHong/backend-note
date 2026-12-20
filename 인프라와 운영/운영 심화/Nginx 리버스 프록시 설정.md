---
category: "인프라와 운영/운영 심화"
tags: ["operations", "nginx", "리버스프록시", "인프라", "웹서버", "load-balancing", "retry"]
updated: 2026-12-20
---

# Nginx 리버스 프록시 설정

## 핵심 정의
NGINX를 리버스 프록시(reverse proxy)로 두면 클라이언트가 보낸 요청을 받아 백엔드로 전달하거나 저장해 둔 응답을 돌려준다. 상품 42를 연달아 조회하면 두 번 모두 200을 받아도 [[#같은 200이라도 백엔드는 몇 번 호출됐을까?|백엔드에는 첫 요청만 도착할 수 있다]].

NGINX가 요청을 전달할 백엔드를 업스트림(upstream)이라고 부른다. 업스트림 로그에 예상한 경로가 없다면 [[#Q. `proxy_pass` 끝의 슬래시 하나가 요청 경로를 바꿀까?|전달한 경로와 301 응답]]을, 같은 업로드가 두 번 보이면 [[#같은 업로드를 백업으로 다시 보낼 수 있을까?|본문을 다음 서버에 다시 보낸 조건]]을 확인한다.

## 동작 원리 / 구조

### 워커 프로세스 모델
NGINX의 마스터 프로세스는 설정을 읽고 워커와 시그널을 관리한다. 각 워커의 이벤트 루프는 Linux의 `epoll`이나 BSD 계열의 `kqueue`로 여러 연결의 읽기·쓰기 준비 상태를 확인한다.

```mermaid
graph TD
    accTitle: NGINX 마스터와 Linux 워커의 연결 처리
    accDescr: 마스터는 설정과 워커를 관리한다. Linux 워커는 epoll 이벤트 루프로 각자 맡은 여러 연결의 준비 상태를 확인한다.
    M["마스터<br/>설정 로드 · 워커 관리"]
    M --> W1["워커 1<br/>이벤트 루프"]
    M --> W2["워커 2<br/>이벤트 루프"]
    W1 --> A["자기 연결의<br/>읽기·쓰기 처리"]
    W2 --> B["자기 연결의<br/>읽기·쓰기 처리"]
```

`worker_processes auto;`는 워커 수를 자동으로 정한다. 워커 하나가 사용할 수 있는 연결 수는 `worker_connections`에 묶인다. 프록시 요청에서 이 한도가 가까워지면 [[#남은 연결 슬롯 하나로 새 요청을 처리할 수 있을까?|유휴 연결을 닫아 새 업스트림에 연결하는지]] 오류 로그로 구분할 수 있다.

### upstream과 로드밸런싱 알고리즘

클라이언트가 `https://api.example.com/v1/orders`로 요청하면 NGINX가 `backend_pool`에서 서버를 골라 같은 경로로 전달한다. 이 예에서는 클라이언트가 NGINX에 직접 연결하고 백엔드는 이 프록시에서만 요청을 받는다. 공개 호스트는 하나다.

아래 조각은 `http` 블록 안에 둔다. SSL과 HTTP/2 모듈이 필요하다. 서버 주소와 인증서 경로는 실행 환경에 맞게 바꾼다.

```nginx
upstream backend_pool {
    least_conn;
    server 10.0.0.11:8080 weight=3 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:8080 weight=1;
    server 10.0.0.13:8080 backup;
    keepalive 32;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/privkey.pem;

    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host api.example.com;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Forwarded "";
    proxy_set_header X-Forwarded-Host "";
    proxy_set_header X-Forwarded-Port "";
    proxy_set_header X-Forwarded-Ssl "";
    proxy_set_header X-Forwarded-Prefix "";

    location /v1/ {
        proxy_pass http://backend_pool;
        proxy_next_upstream error timeout http_502 http_503;
        proxy_next_upstream_tries 2;
        proxy_next_upstream_timeout 5s;
        proxy_connect_timeout 3s;
        proxy_read_timeout 30s;
    }
}
```

NGINX 1.25.1부터는 위처럼 `listen 443 ssl;`과 `http2 on;`을 분리해 쓴다. 클라이언트 쪽 HTTP/2와 백엔드 쪽 HTTP/1.1은 각각 설정한다.

`Host`는 앱이 받는 공개 호스트로 고정했다. 생략하면 기본값 `$proxy_host`가 이 구성에서 `backend_pool`이 된다. [[리버스 프록시#백엔드에 `/v1/`이 전달되는 조건|같은 업스트림을 쓴 Tomcat 예제]]에서는 이 이름의 밑줄 때문에 컨트롤러가 실행되기 전에 400이 나왔다.

| 선택 기준 | 어느 서버로 보내는가 |
|---|---|
| 기본 라운드로빈 | `weight`에 비례해 차례로 분배한다. |
| `least_conn` | 가중치 대비 활성 연결이 가장 적은 서버. 동률이면 가중 라운드로빈으로 고른다. |
| `ip_hash` | 클라이언트 IP의 해시로 서버를 선택한다. |
| `sticky cookie` | 프록시가 발급한 쿠키로 이전 서버를 찾는다. OSS 1.29.6부터 지원한다. |
| `hash` | 요청 URI 등 지정한 키로 나눈다. `consistent` 옵션은 서버 변경 시 키 재배치를 줄인다. |

쿠키로 서버를 고르려면 `sticky cookie srv_id;`를 쓴다. 이 쿠키가 남아 있어도 서버가 내려가면 [[수평 확장과 무상태성#라우팅 쿠키가 있으면 로그인도 유지될까?|새 서버에서 앱의 세션을 찾을 수 있는지]]에 따라 로그인 유지 여부가 달라진다.

URI로 캐시 서버를 고르는 설정은 `hash $request_uri consistent;`이다. 앞의 `backend_pool`에서 `least_conn;`만 이 설정이나 `ip_hash;`로 바꾸면 NGINX 1.30.9의 `nginx -t`가 실패한다. 두 방식 모두 `backup`과 함께 쓸 수 없다. 세 번째 서버 줄을 뺀 두 서버 구성에서는 검사를 통과했다.

[[L4와 L7 로드밸런싱#캐시 서버를 추가하면 어떤 키가 이동할까?|상품 키의 담당 서버를 증설 전후로 비교한 결과]]에서 `consistent`의 효과를 볼 수 있다.

#### 다음 서버로 넘기는 조건과 첫 서버를 제외하는 조건

`proxy_next_upstream`은 다음 서버를 시도할 실패 조건을 정한다. `proxy_next_upstream_tries 2`는 첫 시도를 포함해 최대 두 번이다. [[서비스 메시#재시도 횟수와 503의 발생 지점을 함께 읽는다|Istio의 재시도 횟수]]는 첫 시도를 제외한다.

클라이언트에 응답을 보내기 시작했다면 서버를 바꿀 수 없다. 업스트림에 이미 보낸 `POST`·`LOCK`·`PATCH`는 `non_idempotent`를 지정해야 재시도할 수 있다.

**백업이 있어도 첫 요청이 503으로 끝날 수 있다.** 위 설정의 두 일반 서버 A·B는 곧바로 503을, 백업 C는 200을 반환하게 했다. NGINX 1.30.9를 매번 새로 시작하고 로컬 HTTP로 첫 `GET /v1/orders`를 보냈다. `proxy_next_upstream_tries`만 바꿨다.

```text
한도 2   A 503 → B 503
         클라이언트는 503

한도 3   A 503 → B 503 → C 200
         클라이언트는 200
```

한도 2에서는 A와 B에 시도를 모두 써서 C까지 가지 못했다. 이미 한 서버가 제외된 상태라면 같은 한도 안에도 백업에 닿을 수 있다.

이제 일반 서버 한 대와 백업 한 대로 줄여 **다음 시도를 시작할 수 있는 시간**을 확인한다. NGINX 1.30.8에서 `proxy_next_upstream_timeout`을 `5s`에서 `400ms`로 바꾸고 GET을 보냈다.

- 첫 서버가 즉시 502를 반환하면 백업이 호출돼 약 700ms 뒤 200을 반환했다.
- 첫 502가 약 560ms 뒤에 오면 백업을 호출하지 않았다.

`proxy_read_timeout`의 [[리버스 프록시#느린 응답이 항상 504가 되지는 않는다|응답 읽기 간격]]과 [[HTTP 호출 타임아웃과 재시도 예산#연산자 순서와 예산|호출자의 전체 시간 예산]]은 별개다. NGINX와 WebClient가 각각 다음 데이터를 400ms 기다리도록 설정해도 [[리버스 프록시#바이트가 올 때마다 읽기 제한이 새로 시작될까?|NGINX가 이전 만료 시각을 유지]]하면 [[HTTP 호출 타임아웃과 재시도 예산#같은 400ms를 프록시에도 설정하면|호출자에게 시간이 남은 채 연결이 끊길 수 있다]].

NGINX OSS의 수동 헬스체크(passive health check)는 실제 요청의 실패를 센다. 한 요청을 다음 서버로 보내는 조건과 원래 서버를 이후 요청에서 제외하는 조건은 따로 적용한다.

NGINX 1.30.8에서 첫 서버에 `max_fails=1 fail_timeout=10s`를 두고, 404와 503을 모두 다음 업스트림 시도 조건에 넣었다. 같은 `GET /orders/42`를 두 번 보내고 `$upstream_status`를 확인했다. 두 경우 모두 백업 응답은 200이다.

| 첫 서버의 응답 | 첫 요청의 업스트림 로그 | 바로 다음 요청의 업스트림 로그 |
| --- | --- | --- |
| 404 | `404, 200` | `404, 200` |
| 503 | `503, 200` | `200` · 백업만 호출 |

503은 실패 횟수에도 포함돼 다음 요청부터 첫 서버가 일시 제외된다. 404는 재시도 조건에 넣어도 수동 헬스체크 실패로 세지 않는다.

#### 응답이 끊긴 뒤 다시 요청한 쪽은 누구일까?

두 서버의 기록을 합치니 `GET /orders/42/export`가 두 건이었다. NGINX가 백업을 시도했을까, 클라이언트가 처음부터 요청했을까?

NGINX 1.30.9에 일반 서버 한 대와 백업 한 대를 두고 HTTP/1.1로 연결했다. `proxy_next_upstream error timeout http_502 http_503;`과 `proxy_next_upstream_tries 2;`를 설정하고 `proxy_buffering off;`로 응답 버퍼링을 껐다. 클라이언트는 [[Spring WebFlux와 리액티브 스트림#부분 응답을 다시 요청하면 어느 줄을 받는가?|WebClient로 줄마다 읽는 예제]]의 `lines.retry(1)`을 썼다. 두 번째 요청에는 어느 서버든 `A\nB\n` 네 바이트를 전부 보냈다.

접근 로그 한 줄이 **NGINX가 받은 요청 한 건**이다. 왼쪽부터 클라이언트에 보낸 상태(`$status`), 업스트림별 상태(`$upstream_status`), 전송한 본문 바이트 수(`$body_bytes_sent`)다.

```text
응답 헤더를 보내기 전에 끊김
200 | 502, 200 | 4

200과 첫 줄(A와 줄바꿈)을 보낸 뒤 끊김
200 | 200      | 2
200 | 200      | 4
```

- **로그 한 줄** — 일반 서버가 응답 없이 닫자 NGINX가 502로 기록하고 백업에 같은 GET을 보냈다. 구독자는 A와 B를 받았다.
- **로그 두 줄** — 일반 서버가 `Content-Length: 4`를 선언하고 `A\n`까지만 보냈다. NGINX는 이미 응답을 전송해 백업으로 바꾸지 못했다. WebClient가 길이 부족을 감지해 새 GET을 보냈다. 두 건 모두 일반 서버에 도착했고 구독자는 A → A → B를 받았다.

두 번째 경우에서 첫 본문을 줄바꿈 없이 `A`로 줄이면 로그는 여전히 두 줄이다. 첫 줄의 전송량만 1바이트로 바뀌고, 구독자는 A와 B를 한 번씩 받았다.

### 업스트림 이름의 주소가 바뀌면 언제 전환할까?

NGINX OSS 1.27.3부터 `server`의 `resolve`로 업스트림 이름의 주소 변경을 추적할 수 있다. 아래 조각은 `http`에 둘 업스트림 예다. 로컬 DNS가 이 이름을 해석하도록 구성하고, 기존 `location`에서 `proxy_pass http://orders;`로 참조한다.

```nginx
upstream orders {
    zone orders 1m;
    resolver 127.0.0.1:5353 valid=1s;
    server orders.example.test:8080 resolve;
}
```

NGINX 1.30.8에서 같은 테스트 DNS의 응답 유효 시간(Time to Live, TTL)을 6초로 두고, 첫 요청이 주문 서버에 간 뒤 이름의 응답 주소를 IPv4에서 IPv6로 바꿨다. 약 2.8초 뒤 새 연결에서 응답을 확인했다.

| 리졸버의 유효 기간 | 약 2.8초 뒤 새 요청 | 이후 새 요청 |
|---|---|---|
| 응답 TTL 6초 | 이전 IPv4 | 약 7초 시점에 새 IPv6 |
| `valid=1s`로 덮어씀 | 새 IPv6 | 계속 새 IPv6 |

각 실행에서 워커 PID는 그대로였다. 이 설정은 다음 요청의 업스트림 선택이 갱신되는 경로다. 기존 연결의 처리와 리졸버에 기록된 TTL, 프록시가 사용하는 유효 기간을 따로 확인한다.

### 캐싱(proxy_cache)

공개 상품만 캐시하자. 먼저 `http` 블록 안에 캐시 위치와 공유 메모리 영역을 선언한다. 캐시 디렉터리는 워커가 쓸 수 있는 경로로 바꾼다.

```nginx
proxy_cache_path /var/cache/nginx
    levels=1:2 keys_zone=api_cache:10m
    max_size=1g inactive=60m;
```

다음 `location`은 앞의 `server` 안에서 `location /v1/`과 같은 깊이에 넣는다. 주문은 `/v1/`에서 처리하고 상품은 더 긴 접두사 `/v1/products/`에서 처리한다.

```nginx
location /v1/products/ {
    proxy_pass http://backend_pool;
    proxy_cache api_cache;
    proxy_cache_valid 200 5m;
    proxy_cache_key "$scheme$host$request_uri";
    proxy_cache_use_stale error timeout updating;
    add_header X-Cache-Status $upstream_cache_status;
}
```

두 `location` 모두 `server`의 요청 헤더 설정을 물려받는다. 상품 경로에 `proxy_set_header`를 하나라도 추가하면 [[리버스 프록시#전달 헤더는 최종 location의 상속 결과를 확인한다|상위의 헤더 목록]]을 상속하지 않는다. 여기서 `add_header`는 클라이언트에 보낼 **응답** 헤더를 추가한다.

#### 같은 200이라도 백엔드는 몇 번 호출됐을까?

`http` 블록에 다음 접근 로그 형식을 추가한다. 로그 경로는 NGINX가 쓸 수 있는 곳으로 바꾼다.

```nginx
log_format attempts '$status | $upstream_status | $upstream_cache_status';
access_log logs/access.log attempts;
```

로컬 NGINX 1.30.9에 HTTPS와 HTTP/2로 요청했다. 백엔드는 Boot 4.2.1과 Tomcat 11.0.30으로 실행했다. 주문은 [[#다음 서버로 넘기는 조건과 첫 서버를 제외하는 조건|세 번째 시도까지 허용한 구성]]이고, 상품은 빈 캐시로 시작해 원본이 별도 캐시 헤더 없이 200을 보냈다.

| GET 요청 | 클라이언트 | 업스트림 | 캐시 |
|---|---:|---|---|
| 주문 | 200 | 503, 503, 200 | `-` |
| 상품 42 첫 조회 | 200 | 200 | `MISS` |
| 상품 42 재조회 | 200 | `-` | `HIT` |

첫 행의 쉼표는 같은 그룹에서 시도한 순서를 보여 준다. 주문은 A와 B를 거쳐 백업 C가 응답했다. `/v1/products/42`는 첫 요청만 앱에 도착했다. 마지막 행은 캐시가 응답해 업스트림 상태 코드가 없다.

로그에는 NGINX가 직접 시도한 결과만 보인다. 뒤에 프록시가 한 겹 더 있다면 [[서비스 메시#프록시 로그에 두 번 찍힌 요청을 앱이 여섯 번 받은 이유|같은 두 번의 시도에서 앱의 수신 건수가 달라지는 경우]]도 있다.

#### 저장한 응답의 유효 기간과 재검증

- **얼마나 오래 신선한가?** 원본의 `X-Accel-Expires`가 우선하며 `0`이면 저장하지 않는다. 이 헤더가 없으면 `Cache-Control`이나 `Expires`를 본다. 원본이 유효 기간을 정하지 않은 위 200 응답에는 `proxy_cache_valid 200 5m`이 적용된다. [[REST와 GraphQL과 gRPC 비교#부분 응답을 294로 보내면 캐시는 어떻게 처리할까?|294 응답]]은 상태별 설정을 확인한다.
- **어떤 요청이 키를 공유하는가?** 기본 `proxy_cache_convert_head on`은 캐싱할 때 `HEAD`를 원본에 `GET`으로 보낸다. 이 변환을 끄면 키에 메서드도 포함한다.

`proxy_cache_use_stale`은 만료된 응답을 다시 쓸 조건을 정한다. 연결 오류와 원본이 보낸 HTTP 503은 구분한다. 지시어로 허용한 조건은 원본의 `stale-if-error` 기간보다 우선한다.

`proxy_cache_revalidate on`을 추가하면 `If-None-Match`나 `If-Modified-Since`로 만료 항목을 재검증한다. NGINX 1.30.8에서 원본 한 대를 두고 상품 42의 가격 `5000`과 태그 `"v1"`을 저장했다. 조건부 GET에는 `If-None-Match: "v1"`을 붙였다.

| 캐시 상태와 클라이언트 요청 | 원본 응답 | 클라이언트가 받은 응답 |
|---|---|---|
| 신선 · 조건부 GET | 호출 없음 | 304 · `HIT` |
| 만료 · 조건부 GET · 재검증 | 304 | 304 · `REVALIDATED` |
| 만료 · 일반 GET · 재검증 | 304 | 200과 저장 본문 · `REVALIDATED` |
| 만료 · 일반 GET · `error timeout updating` | 503 | 503 · `EXPIRED` |
| 바로 위 조건에 `http_503`도 포함 | 503 | 200과 저장 본문 · `STALE` |

클라이언트가 받은 304만으로 원본에 요청을 보냈는지 알 수 없다. 원본이 반환한 304도 클라이언트의 조건과 캐시 상태에 따라 200과 본문으로 바뀔 수 있다. 클라이언트 상태 코드, 원본 상태 코드, `$upstream_cache_status`를 대조한다. 요청이 갱신 결과를 기다리는지는 [[#만료 뒤 첫 요청이 갱신을 기다리는 경우|같은 항목의 동시 요청]]에서 확인한다.

#### 개인화 응답은 읽기와 저장을 함께 분리한다

예제의 키에는 쿠키나 사용자 식별 정보가 없다. 인증 상태·테넌트·가격 정책에 따라 본문이 달라진다면 공용 캐시를 끄거나 경로를 나눈다. 한 경로에서 로그인 사용자만 공용 캐시에서 제외하려면 두 조건을 함께 둔다.

- `proxy_cache_bypass`는 로그인 요청이 기존 공용 응답을 읽지 않게 한다.
- `proxy_no_cache`는 그 요청의 개인화 응답이 공용 캐시를 갱신하지 않게 한다.

기본 헤더 처리에서는 `Set-Cookie` 또는 `Vary: *`가 있는 응답을 저장하지 않는다. 기존 쿠키를 읽기만 하는 응답에는 두 헤더가 모두 없을 수 있다. 이미 공용 캐시에 들어간 개인화 응답도 따로 찾아 제거한다.

#### 첫 응답이 언어를 구분하지 않으면

NGINX 1.30.8의 빈 캐시에서 `GET /catalog`를 요청했다. 원본은 `Accept-Language: ko`면 `가격`, 요청 헤더가 없으면 `Price`를 보낸다. 응답은 모두 60초간 신선하며, 원본의 한국어 응답에는 항상 `Vary: Accept-Language`가 있다. 첫 영어 응답에만 이 헤더가 있는지 바꿨다.

| 요청 순서 | 영어 응답에도 `Vary` 포함 | 영어 응답에서 `Vary` 생략 |
|---|---|---|
| ① 언어 헤더 없음 | `Price` · `MISS` | `Price` · `MISS` |
| ② `ko` 첫 조회 | `가격` · `MISS` | `Price` · `HIT` |
| ③ `ko` 재조회 | `가격` · `HIT` | `Price` · `HIT` |
| ④ 언어 헤더 없음 | `Price` · `HIT` | `Price` · `HIT` |

기본 영어 응답도 `Vary`를 보낸 경우 원본에는 ①과 ②가 도착했다. `Vary`를 빠뜨리자 ②부터 앞서 저장한 영어 응답이 적용돼 원본에는 ①만 도착했다. 같은 URI의 응답이 요청 헤더에 따라 달라지면 기본 응답에도 같은 `Vary`를 보낸다.

### 캐시가 비었을 때 뒤 요청을 합치는 조건

NGINX 1.30.8의 빈 캐시에 `GET /popular` 요청 A를 보냈다. 원본이 A의 `v1` 응답을 보류한 동안 같은 키로 요청 B를 보냈다. 원본은 추가 요청에 `v2`부터 차례대로 응답했다.

| A·B의 캐시 잠금 조건 | 원본 요청 수 | B가 받은 응답 |
| --- | ---: | --- |
| 잠금 끔 | 2건 | `v2` · `MISS` |
| 잠금 켬 · 대기 중 A 완료 | 1건 | `v1` · `HIT` |
| 잠금 켬 · 대기 100ms 만료 | 2건 | `v2` · `MISS` |

잠금을 켠 경우에도 B가 받은 `v2` · `MISS`만으로는 그 응답이 저장됐는지 알 수 없다. 다음 두 설정에서 먼저 한도에 도달한 쪽에 따라 결과가 달라진다. 기본값은 각각 `5s`다.

- `proxy_cache_lock_timeout`은 **B가 대기하기 시작한 때**부터 잰다. 이 시간이 지나도 캐시가 비어 있으면 B도 원본에 가지만, B의 응답은 저장하지 않는다.
- `proxy_cache_lock_age`는 **A가 캐시를 채우기 시작한 때**부터 잰다. A가 이 시간 안에 끝나지 않으면 요청 하나를 더 보내 그 응답도 저장할 수 있다.

#### 먼저 시작한 요청이 나중에 끝나면 어떤 값이 남을까?

NGINX 1.30.9에서 빈 캐시와 `proxy_cache_lock on`으로 시작했다. A가 원본에 도착한 뒤 150ms에 B를 보냈다. 첫 실험은 B의 대기 한도만, 두 번째 실험은 A가 캐시를 채우는 시간 한도만 100ms로 줄였다. 나머지 한도는 2초로 뒀다.

| 조회 시점 | B 대기 100ms | A 처리 100ms |
|---|---|---|
| B의 응답 | v2 · MISS | v2 · MISS |
| B 완료 직후, A 처리 중 | v3 · MISS | v2 · HIT |
| A 완료 뒤 | v1 · HIT | v1 · HIT |

첫 실험에서는 B가 100ms를 기다린 뒤 원본을 조회했다. B의 응답이 저장되지 않아 다음 조회도 원본까지 갔다. 두 번째 실험에서는 B가 도착했을 때 이미 A의 처리 시간이 100ms를 넘었다. B가 저장한 v2를 다음 조회에서 읽었지만, 뒤늦게 끝난 A가 v1으로 덮었다. 캐시 잠금은 중복 조회를 줄여도 응답의 버전까지 비교해 주지는 않는다.

### 만료 뒤 첫 요청이 갱신을 기다리는 경우

NGINX 1.30.8에 공개 인기 목록 v1을 넣고, 원본 응답에 `max-age=2, stale-while-revalidate=15`를 지정했다. 만료 뒤 첫 GET이 원본 갱신을 시작하면 원본에서 v2의 응답을 보류했다. 그동안 별도의 연결로 같은 목록을 GET했다.

| 갱신 방식 | 먼저 요청한 클라이언트 | 갱신 도중에 온 클라이언트 |
|---|---|---|
| 백그라운드 갱신 끔 | 원본을 기다린 뒤 v2 · `EXPIRED` | 즉시 v1 · `UPDATING` |
| 백그라운드 갱신 켬 | 즉시 v1 · `STALE` | 즉시 v1 · `UPDATING` |

두 구성 모두 원본에는 갱신 요청 한 건만 도착했다. 원본이 v2를 보낸 뒤 새 요청은 v2 · `HIT`를 받았다. 이 예에서 헤더는 갱신 중 구값 제공을 허용하고, `proxy_cache_background_update on`은 갱신을 시작한 요청도 기다리지 않게 한다.

### 레이트 리밋(limit_req/limit_conn)

같은 IP의 장기 요청률과 동시 처리량을 나눠 제한한다. `http` 블록에서 두 영역을 선언한다.

```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=20r/s;
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;
```

다음 두 줄은 기존 `location /v1/` 안에 추가한다.

```nginx
limit_req zone=api_limit burst=40 nodelay;
limit_conn conn_limit 10;
```

NGINX 1.30.9에서 주문과 상품을 한 번씩 조회했다. `/v1/orders`의 `$limit_req_status`와 `$limit_conn_status`는 모두 `PASSED`였다. `/v1/products/42`는 캐시에 적중하지 않아도 두 값이 모두 비어 있었다. 같은 깊이의 다른 `location`에는 이 두 줄이 적용되지 않는다. 상품 경로에도 같은 두 줄을 넣자 `MISS`와 `HIT` 모두에서 두 값이 `PASSED`였다.

- `limit_req`의 장기 허용률은 IP당 초당 20건이다. `burst=40 nodelay`는 여유가 있는 만큼 초과 요청을 즉시 통과시킨다. 쓴 자리는 `rate`에 따라 회복된다.
- `limit_conn`은 IP당 동시 처리 한도를 10으로 둔다. 전체 헤더를 읽고 처리 중인 연결을 센다. HTTP/2·HTTP/3에서는 동시에 처리 중인 요청을 각각 센다.

NGINX 1.30.8에서 `limit_conn`만 적용하고 한도를 1로 낮췄다. HTTP/2 연결 하나에서 첫 응답이 끝나기 전에 둘째 요청을 보냈다.

```text
첫 응답 본문 전송 중
  둘째 요청 → 503 · REJECTED
첫 응답 전송 완료
  다시 요청 → 200 · PASSED
```

최초 요청과 두 후속 요청에 찍힌 `$connection`은 같다. 503은 NGINX에서 생성되어 업스트림에 도달하지 않았고, `$limit_conn_status`에 거부가 기록됐다.

`delay=N`을 사용하면 초과 요청의 앞 N개는 지연 없이 보내고 이후 `burst` 범위의 초과 요청은 대기시킨다. NGINX 1.30.8의 `limit_req_dry_run on`에서는 같은 기준으로 지연·거부 대상을 집계하되 실제 요청은 제한하지 않는다. `$limit_req_status`의 `DELAYED_DRY_RUN`·`REJECTED_DRY_RUN`으로 적용 전 영향을 확인할 수 있다.

상품 경로는 같은 단계의 다른 `location`을 쓴다. 상품에도 같은 제한을 적용하려면 `limit_req`와 `limit_conn`을 상품 블록에도 둔다. 적용 전 인증서·캐시 디렉터리·HTTP/2 빌드 지원을 확인하고 `nginx -t`로 설정을 검사한다.

### 요청 버퍼링과 응답 버퍼링을 구분한다

`proxy_buffering`은 업스트림 **응답**을, `proxy_request_buffering`은 클라이언트 **요청 본문**을 버퍼링한다. 요청 본문 지시어는 NGINX 1.7.11부터 제공되며, 기본 `on`에서는 본문을 모두 받은 뒤 업스트림으로 보낸다.

`off`는 업로드를 받으면서 전달할 수 있다. 이미 본문을 보내기 시작하면 다른 업스트림으로 넘길 수 없으므로 `proxy_next_upstream`과 함께 본문 전송 시점도 확인한다.

HTTP/1.1 클라이언트의 청크 전송(chunked transfer encoding)은 업스트림이 HTTP/1.0이면 `off`여도 버퍼링된다. 이 본문을 점진적으로 전달하려면 업스트림에 HTTP/1.1 또는 HTTP/2를 사용한다.

본문을 보내기 전에 프록시가 응답하는 경우는 [[HTTP 메서드와 상태 코드#100 Continue와 최종 응답|100 Continue의 업로드 예제]]에서 다룬다. NGINX 1.30.8에서 HTTP/1.1 클라이언트가 업로드 본문을 두 번에 나눠 보내고 중간에 멈춘다. 응답 버퍼링 설정은 그대로 두고 **업로드가 끝나기 전에 업스트림이 첫 바이트를 읽을 수 있는지** 확인하면 다음처럼 갈린다.

| 클라이언트의 본문 길이 전달 | 업스트림 HTTP | 요청 버퍼링 | 첫 바이트 |
| --- | --- | --- | --- |
| `chunked` | 1.0 | `off` | 업로드가 끝난 뒤 |
| `chunked` | 1.1 | `on` | 업로드가 끝난 뒤 |
| `chunked` | 1.1 | `off` | 업로드 중 |
| `Content-Length` | 1.0 | `off` | 업로드 중 |

마지막 두 행처럼 요청 본문이 먼저 도착해도 응답 본문을 읽는 시점은 업스트림의 응답과 `proxy_buffering` 설정에 따라 달라진다.

#### 같은 업로드를 백업으로 다시 보낼 수 있을까?

NGINX 1.30.8의 양쪽 연결에서 HTTP/1.1을 쓰고, `proxy_next_upstream http_502`와 최대 두 번의 업스트림 시도를 설정했다. 클라이언트는 길이 6바이트를 선언하고 본문을 `CAT`과 `DOG`로 나눠 보낸다. 첫 서버는 `CATDOG`를 모두 읽은 뒤 502를 반환하고, 백업은 같은 본문을 받으면 200을 반환한다.

세 번째 열은 `proxy_next_upstream`에 `non_idempotent`를 추가했는지 표시한다.

| 메서드 | 요청 버퍼링 | 옵션 | 업스트림 상태 → 최종 응답 |
| --- | --- | --- | --- |
| PUT | `on` | 생략 | 502, 200 → 200 |
| PUT | `off` | 생략 | 502 → 502 |
| POST | `on` | 생략 | 502 → 502 |
| POST | `on` | 명시 | 502, 200 → 200 |
| POST | `off` | 명시 | 502 → 502 |

`off`에서는 첫 서버가 업로드 중 `CAT`을 읽었고, 이후 502를 보내도 백업 호출은 없었다. `on`이어도 POST는 메서드 조건을 별도로 충족해야 한다. 두 업스트림에 본문이 도착했다는 로그만으로 각 서버의 업무 반영 여부를 알 수 없으므로, 쓰기 정책에는 [[멱등성 키 설계#Q. 결제 키가 같으면 모두 같은 요청인가?|서비스의 중복 처리 조건]]도 함께 확인한다.

#### 본문 뒤의 최종 처리 건수도 전달됐을까?

HTTP 응답의 트레일러(trailer)는 본문 뒤에 오는 필드다. NGINX 1.27.2부터 `proxy_pass_trailers on`으로 업스트림 응답의 트레일러를 전달할 수 있으며 기본값은 `off`다. HTTP/1.1 업스트림에 트레일러 수신을 알리려면 `proxy_set_header Connection "te"`와 `proxy_set_header TE "trailers"`를 설정한다.

NGINX 1.30.8에서 원본이 본문 `AB`와 최종 처리 건수 `X-Result-Count: 2`를 보내게 했다. 프록시의 전달 설정만 바꾸고 HTTP/1.1 클라이언트가 끝까지 읽은 바이트를 비교했다.

```text
처음 헤더는 둘 다 같음
  Trailer: X-Result-Count

본문 뒤
  off  트레일러 없음
  on   X-Result-Count: 2
```

처음 헤더의 `Trailer`는 뒤에 올 필드 이름을 알린다. 이 예처럼 선언이 같아도 실제 트레일러는 프록시 설정에 따라 달라질 수 있으므로, 최종 메타데이터가 필요한 클라이언트는 본문을 끝까지 읽은 뒤 확인한다.

#### 느린 클라이언트를 어느 쪽에서 기다릴까?

큰 업로드에서 요청 버퍼링을 끄면 프록시의 저장 부담이 줄어드는 대신 백엔드가 본문이 올 때까지 연결을 점유한다. 다운로드에서 응답 버퍼링을 켜도 메모리와 임시 파일을 다 쓰면 백엔드가 기다릴 수 있다. 두 방향의 크기·속도·취소 시점을 나누어 측정한다.

NGINX 1.30.8은 기본적으로 `X-Accel-Buffering` 헤더를 클라이언트에게 숨긴다. 그래도 원본이 이 헤더에 `yes`나 `no`를 보내면 NGINX는 응답 버퍼링을 켜거나 끌 수 있다.

`location`의 설정을 고정하려면 `proxy_ignore_headers X-Accel-Buffering`으로 그 헤더의 처리를 막는다. 업스트림 응답을 읽는 속도를 제한하는 `proxy_limit_rate`는 응답 버퍼링이 실제로 켜져 있을 때만 적용된다.

### 호출자가 먼저 닫은 뒤의 업스트림 연결

NGINX 1.30.8 앞에서 주문 POST를 보냈다. 테스트 백엔드가 `order-42` 본문을 다 읽은 뒤 호출자는 응답을 기다리지 않고 연결을 닫았다. 업스트림 응답은 아직 보내지 않은 상태에서 `proxy_ignore_client_abort`만 변경했다.

| 프록시 설정 | 백엔드에서 350ms 동안 본 연결 | 백엔드의 테스트 작업 |
|---|---|---|
| `off` · 기본값 | 연결 종료 감지 | 완료 |
| `on` | 관찰 동안 연결 유지 | 완료 |

이 백엔드는 연결이 끊겨도 작업을 이어가도록 만들었다. `off`에서 NGINX가 업스트림 연결을 닫더라도 작업을 중단하거나 이미 반영한 변경을 취소할지는 백엔드 코드가 결정한다. 호출자가 응답을 못 받아 다시 보낼 수 있다면 업무 처리 기준으로 [[멱등성 키 설계]]를 적용한다.

## 실무 관점
### 두 경로가 같은 백엔드 연결을 재사용할까?

클라이언트와 NGINX 사이의 연결, NGINX와 백엔드 사이의 연결은 수명이 다르다. NGINX 1.30.8에서 워커 하나와 HTTP/1.1 백엔드 한 대를 두고, 세 요청을 각각 새 클라이언트 연결로 보냈다. 백엔드는 연결을 열어 두고 세 요청에 모두 200을 반환한다.

```text
요청 순서     /a/ → /b/ → /a/
기본 설정      ①  → ②  → ①
keepalive 32   ①  → ①  → ①
```

번호는 백엔드에서 관측한 TCP 연결이다. NGINX 1.29.7부터 기본값인 `keepalive 32 local`은 유휴 연결을 같은 `location`에서 재사용한다. 두 경로가 서로 다른 `location`이어서 첫 번째 구성에서는 연결이 두 개였다. 같은 upstream에 `keepalive 32`를 명시하면 경로 사이에도 재사용할 수 있다. 32는 워커당 보관할 **유휴 연결** 수다.

위 설정 예제는 구버전과도 동작하도록 업스트림 HTTP/1.1과 `Connection` 헤더 제거를 명시한다. 연결 하나의 최대 요청 수는 `keepalive_requests`, 유휴 상태의 최대 보관 시간은 upstream의 `keepalive_timeout`이 정한다.

#### 유휴 연결 수와 활성 연결 수

같은 NGINX 버전에서 워커 하나와 HTTP/1.1 백엔드 한 대를 사용했다. `keepalive 1`을 둔 채 첫 응답을 열린 상태로 유지하고, 다른 클라이언트 연결에서 둘째 요청을 보냈다.

| 업스트림 설정 | 열린 응답과 둘째 요청 | 완료 후 남은 유휴 연결 |
|---|---|---:|
| `keepalive 1` | 백엔드 연결 2개. 둘째도 200 | 1개 |
| `max_conns=1`도 지정 | 백엔드 연결 1개. 둘째는 프록시에서 502 | 1개 |

둘째 줄의 두 번째 요청은 백엔드에 도착하지 않았다. 완료 뒤에는 두 경우 모두 남아 있던 연결을 다음 요청에서 재사용했다. 워커가 여럿이면 `keepalive`는 각 워커가 보관하는 유휴 연결을 센다. `max_conns`의 활성 연결 한도는 `zone`이 없으면 워커별, 공유 `zone`이 있으면 워커가 함께 사용한다.

### 클라이언트와 업스트림의 HTTP 버전은 따로 정한다

위 설정에서 `http2 on`은 클라이언트가 NGINX에 HTTP/2로 접속할 수 있게 한다. NGINX가 업스트림에 보낼 요청의 HTTP 버전은 `proxy_http_version`으로 정한다. NGINX 1.30.8에서 한 백엔드가 HTTP/1.1과 평문 HTTP/2를 모두 받게 하고, 백엔드에서 받은 버전을 확인했다.

| 클라이언트 → NGINX | 업스트림 설정값 | 백엔드가 받은 요청 |
|---|---|---|
| HTTP/2 | `1.1` | HTTP/1.1 |
| HTTP/1.1 | `2` | HTTP/2 |

클라이언트가 HTTP/2로 한 연결에서 여러 요청을 보내도, 업스트림에서는 이 설정에 따라 HTTP/1.1 연결을 쓸 수 있다. 업스트림 `proxy_http_version 2`는 1.29.4부터 지원하며 `ngx_http_v2_module`을 포함한 빌드가 필요하다.

### 워커와 요청 경로에서 확인할 항목

- **연결 수와 파일 디스크립터**. `worker_connections`에는 클라이언트와 업스트림 연결이 모두 들어간다. 예를 들어 프록시 요청 하나가 새 클라이언트 연결과 새 업스트림 연결을 하나씩 점유하면 연결 슬롯 두 개를 사용한다. 유휴 keep-alive도 열린 동안 슬롯을 차지한다. 워커 프로세스의 열린 파일 한도도 별도로 확인한다.
- **정적 파일 서빙과 sendfile**. `sendfile on; tcp_nopush on;`으로 정적 파일을 전송할 때 애플리케이션 버퍼 복사를 줄일 수 있다. TLS 연결에서도 이 효과를 내려면 kTLS를 지원하는 운영체제·빌드·TLS 구성이 필요하다.
- `location`이 결정되어야 버퍼링·요청 제한·헤더 설정도 결정된다. 여러 접두사가 겹치면 아래의 [[#Q. 접두사가 겹치면 어느 location을 선택하는가?|location 선택 예제]]로 실제 적용 위치를 확인한다.
- 응답에 NGINX 버전이 표시되는 범위는 `server_tokens`로 제어한다. 큰 업로드에서는 본문 크기 제한과 임시 파일 사용량을, 느린 다운로드에서는 프록시 버퍼와 업스트림 연결 점유 시간을 확인한다.

#### 남은 연결 슬롯 하나로 새 요청을 처리할 수 있을까?

NGINX 1.30.8에서 워커 하나에 `worker_connections 11`을 주고, 같은 `GET /orders/42`를 새 클라이언트 연결로 보냈다. 먼저 열어 둔 연결은 두 경우 모두 8개다. 유휴 사례는 응답이 끝난 클라이언트 연결 8개, 진행 중인 사례는 아직 응답을 받지 못한 프록시 요청 4개가 양쪽 연결을 하나씩 쓰고 있었다.

| 8개 연결의 상태 | 새 요청의 결과 | 오류 로그에 추가된 문구 |
|---|---|---|
| 클라이언트 쪽 유휴 | 가장 오래된 유휴 연결을 닫고 백엔드에서 200 | `reusing connections` |
| 양쪽 모두 처리 중 | 새 요청이 백엔드에 닿기 전에 프록시에서 500 | `while connecting to upstream` |

둘 다 로그에 `worker_connections are not enough`가 남았다. 진행 중이던 요청 네 건을 마무리한 뒤 같은 요청은 백엔드에 도착해 200을 받았다. 이 수치는 한 리스너를 둔 로컬 구성의 결과다. 운영에서는 클라이언트 연결 수만 세지 말고 업스트림 연결과 워커의 파일 디스크립터 한도도 함께 확인한다.

### 재적용 뒤 기존 응답은 끝까지 도착할까?

`nginx -s reload`는 마스터에 재적용을 요청한다. 마스터가 새 설정을 적용하면 새 워커를 시작하고, 이전 워커는 진행 중인 연결을 마무리한다. NGINX 1.30.8에서 응답 길이가 2바이트인 다운로드를 시작하고 서버가 `A`만 보낸 시점에 설정을 다시 읽게 했다. 직후 새로운 연결에서 다른 워커가 200을 반환한 것을 확인한 뒤 기존 다운로드를 계속 관찰했다.

| 이전 워커의 종료 설정 | 기존 다운로드 결과 |
|---|---|
| `worker_shutdown_timeout` 생략 | 서버의 `B`까지 수신해 본문 `AB` 완료 |
| `worker_shutdown_timeout 1s` | 약 1초 뒤 연결 종료 · 본문 `A`에서 끊김 |

두 다운로드 모두 이미 HTTP 200 헤더를 수신한 상태였다. 재적용 후 새 요청이 성공해도 장기 응답이 모두 마무리됐는지는 별도로 확인한다. 본문 길이, 스트림 종료 시각, 이전 워커의 종료 시각을 함께 보면 두 경로를 구분할 수 있다.

### 성공 응답과 오류 응답에 남는 요청 ID

오류 응답에서 요청 ID가 사라졌다면 상위 헤더를 물려받았는지와 해당 상태 코드에 헤더를 붙이는지를 차례로 본다. NGINX 1.30.8에서 주문 경로에만 라우트 이름을 붙인 예다.

```nginx
server {
    add_header X-Request-ID $request_id always;
    location /orders/ {
        add_header X-Route orders;
        # 주문 응답을 처리하는 설정은 생략
    }
}
```

`location /orders/`에 `add_header_inherit merge;` 한 줄을 추가하기 전후로 응답 헤더를 비교한다.

| 주문 응답 | 기본 상속 | `merge` 적용 |
|---|---|---|
| 주문 있음 · 200 | X-Route | X-Route, X-Request-ID |
| 주문 없음 · 404 | 둘 다 없음 | X-Request-ID |

기본 규칙에서는 주문 경로가 자체 헤더를 정의하는 순간 상위 헤더 목록을 물려받지 않는다. `merge`는 두 목록을 합친다. 그다음 각 헤더에 상태 코드 조건을 적용하므로 404에는 `always`를 붙인 요청 ID만 남는다.

## 심화 Q&A

### Q. 유휴 연결이 많을 때 NGINX와 Apache는 어떤 자원을 쓰는가?
NGINX는 유휴 연결마다 작업 스레드를 붙잡아 두지 않는다. Apache HTTP Server 2.4에서는 다중 처리 모듈(Multi-Processing Module, MPM)에 따라 달라진다.

`prefork`는 미리 만든 프로세스 풀에, `worker`는 자식 프로세스의 스레드 풀에 요청을 맡긴다. 유휴 keep-alive 연결을 기다리는 동안 그 작업 자원도 점유할 수 있다. `event`는 유휴 연결의 다음 요청을 별도 리스너에서 기다려 작업 스레드를 돌려준다.

NGINX는 한 워커의 이벤트 루프가 여러 열린 연결의 I/O 준비 상태를 살핀다. 연결 수가 늘면 열린 파일과 연결 버퍼도 늘어난다. 유휴 연결과 롱폴링처럼 아직 응답을 기다리는 요청은 관측에서 구분한다.

### Q. `proxy_pass` 끝의 슬래시 하나가 요청 경로를 바꿀까?
`location /api/`에서 업스트림 이름 뒤에 `/`를 붙이면 일치한 `/api/`가 `/`로 바뀐다. 정규식·rewrite·변수 없이 NGINX 1.30.9에서 다음 설정을 한 번에 하나씩 썼다. `backend`는 업스트림 그룹 이름이다.

```nginx
proxy_pass http://backend/;
# 두 번째 실행에서는 위 한 줄을 다음 줄로 교체
# proxy_pass http://backend;
```

`GET /api/users?limit=2`를 보냈다. 두 경우 모두 쿼리 문자열은 유지됐다.

| 설정 | 업스트림이 받은 대상 |
|---|---|
| URI가 `/` | `/users?limit=2` |
| URI 생략 | `/api/users?limit=2` |

이번에는 **요청 경로 끝**의 슬래시를 뺀 `GET /api?limit=2`를 보냈다. `/api`에 정확히 일치하는 별도 설정이 없어 두 경우 모두 NGINX가 `/api/?limit=2`로 이동하라는 301을 반환했다. 클라이언트가 이동하기 전까지 업스트림이 받은 요청은 0건이었다.

### Q. `nodelay`를 붙이면 초과 요청도 바로 통과할까?
`nodelay`를 붙이면 `burst` 한도 안의 초과 요청은 즉시 통과한다. 한도를 넘으면 `nodelay` 유무와 관계없이 기본 응답은 503이다.

기본 정책은 한도 안의 초과 요청을 `rate`에 맞춰 지연시킨다. `nodelay`로 즉시 통과시켜도 다음 요청을 받을 여유는 `rate`에 따라 회복된다. [[Rate Limiting 알고리즘#Q. 토큰 버킷과 리키 버킷은 언제 요청을 통과시킬까?|요청 네 건의 응답 시점 비교]]를 참고한다.

### Q. NGINX OSS에서 트래픽이 없을 때도 업스트림 상태를 확인하려면?
주기적으로 확인하려면 NGINX Plus의 `health_check` 또는 외부 로드밸런서·오케스트레이터의 상태 검사를 쓴다. Kubernetes에서는 [[Kubernetes 핵심 오브젝트#외부 HTTP 라우팅을 맡는 오브젝트와 컨트롤러|라우팅을 맡는 컨트롤러]]가 readiness 결과를 NGINX의 엔드포인트 목록에 반영하는지도 확인한다.

NGINX OSS는 실제 요청의 실패를 관찰한다. 서버가 하나뿐이면 `max_fails`와 `fail_timeout`을 무시한다. NGINX 1.30.8에서 단일 서버에 `max_fails=1 fail_timeout=60s`를 두자 서버가 꺼져 있을 때는 502였고, 서버를 켜고 바로 보낸 요청은 60초를 기다리지 않고 200을 받았다.

### Q. 응답 버퍼링을 끄면 누가 더 기다릴까?
`proxy_buffering off;`에서 클라이언트가 천천히 읽으면 업스트림도 전송을 마칠 때까지 연결을 오래 유지할 수 있다. 대신 클라이언트는 **서버 전송 이벤트**(Server-Sent Events, SSE)의 첫 이벤트를 더 일찍 읽을 수 있다.

로컬 서버가 첫 이벤트 `preparing`을 즉시 보낸 뒤 750ms 후 `ready`를 보냈다. NGINX 1.30.8과 1.30.9에서 클라이언트가 첫 데이터 줄과 뒤의 빈 줄까지 읽은 시각을 확인했다.

| 이 경로에서 실제 적용한 설정 | 첫 이벤트를 읽은 시각 |
|---|---|
| 기본 버퍼링 | 약 750ms 뒤. 두 이벤트가 함께 도착 |
| 기본 설정에 `Incremental: ?1` 응답 헤더 추가 | 약 750ms 뒤. 두 이벤트가 함께 도착 |
| `proxy_buffering off` | 요청 직후 |
| 원본의 `X-Accel-Buffering: no` 적용 | 요청 직후 |
| 원본 헤더를 NGINX에서 무시 | 약 750ms 뒤 |

응답 완료 시간은 전부 비슷했다. 마지막 세 경로에서도 클라이언트는 `Incremental: ?1`을 받았다. 첫 이벤트 수신을 앞당긴 조건은 실제로 버퍼링이 꺼진 두 경우였다.

일반 조회는 [[#느린 클라이언트를 어느 쪽에서 기다릴까?|버퍼와 임시 파일에 응답을 먼저 읽는 방식]]을 쓸 수 있다. 스트림과 일반 조회를 별도 `location`으로 나누고, 동기 서버에서는 워커 스레드 점유 시간, 비동기 서버에서는 열린 연결 수와 전송 대기량을 비교한다.

#### 점진적 전달을 요청하는 HTTP 헤더

RFC 10036의 `Incremental: ?1`은 중간 HTTP 서버에 본문이 도착하는 대로 전송을 시작해 달라는 요청이다. 요청과 응답 양쪽에서 점진적인 전달이 필요하면 각 메시지에 지정한다. 이를 이해하는 중간 서버는 전체 메시지를 기다리지 않고 전달하거나, 점진 전달을 거부할 때 오류 응답을 반환한다. 위 실험처럼 헤더가 전달돼도 버퍼링이 그대로인 경로에서는 클라이언트가 첫 이벤트를 읽은 시각을 확인한다.

### Q. 접두사가 겹치면 어느 location을 선택하는가?
같은 단계의 `location`에서는 정확 일치가 우선이다. 정확 일치가 없으면 **가장 긴 접두사**를 찾는다. 그 접두사에 `^~`가 붙어 있으면 정규식 검사를 건너뛴다. 없으면 정규식을 선언 순서대로 검사한다. 어느 정규식도 맞지 않으면 기억해 둔 접두사를 선택한다.

NGINX 1.30.8에 아래 네 블록을 두고 각각 자기 이름을 응답하게 했다. 같은 `.json`으로 끝나는 마지막 두 요청을 비교해 보자.

```nginx
location = /health {
    return 200 "health";
}
location ^~ /api/ {
    return 200 "api";
}
location /api/v1/ {
    return 200 "v1";
}
location ~ \.json$ {
    return 200 "json";
}
```

| 요청 | 응답 | 선택한 이유 |
|---|---|---|
| `/health` | health | 정확 일치 |
| `/api/v1/x` | v1 | 더 긴 접두사와 일치하고 정규식은 불일치 |
| `/api/a.json` | api | 가장 긴 접두사에 `^~`가 있어 정규식 생략 |
| `/api/v1/a.json` | json | 가장 긴 접두사에 `^~`가 없어 정규식도 검사 |

마지막 요청은 `/api/v1/` 블록에만 `^~`를 추가해 다시 보내면 응답이 **v1**으로 바뀐다. 짧은 `/api/` 블록에 붙은 `^~`는 이 요청의 정규식 검사를 막지 않는다.

## 관련 개념
- [리버스 프록시](../../네트워크/DNS와%20로드밸런싱/리버스%20프록시.md) — 클라이언트 쪽과 업스트림 쪽에서 헤더와 타임아웃이 각각 어떻게 적용되는지 구분한다.
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [컨테이너 네트워킹](../컨테이너/컨테이너%20네트워킹.md) — 컨테이너를 교체해 같은 이름이 새 주소로 바뀐 뒤에도 기존 연결이 어디로 향하는지 확인한다.

## 참고 자료

### 워커와 업스트림 선택

- [NGINX 이벤트 워커 설정](https://nginx.org/en/docs/ngx_core_module.html#worker_connections) — 워커당 전체 연결과 열린 파일 한도. [NGINX 1.30.8 연결 관리](https://raw.githubusercontent.com/nginx/nginx/release-1.30.8/src/core/ngx_connection.c) — 슬롯 부족 시 재사용 가능한 연결의 회수와 로그.
- [Apache prefork MPM](https://httpd.apache.org/docs/2.4/mod/prefork.html), [worker MPM](https://httpd.apache.org/docs/2.4/mod/worker.html), [event MPM](https://httpd.apache.org/docs/2.4/mod/event.html) — 2.4의 미리 만든 작업 풀과 event의 유휴 keep-alive 처리.
- [NGINX Upstream module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) — 가중치 기반 `least_conn`, 1.29.6 OSS 쿠키 어피니티와 1.29.7 업스트림 keep-alive의 `local`, 연결별 요청 수와 유휴 시간 제한. OSS 1.27.3부터의 `zone`·`resolve` 및 리졸버 TTL 설정도 확인할 수 있다.
- [NGINX Core module](https://nginx.org/en/docs/http/ngx_http_core_module.html) · [`proxy_pass`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass) — `location` 선택, `server_tokens`·`sendfile`, 1.30.9의 슬래시 리다이렉트와 업스트림 경로 치환.
- [NGINX Health checks](https://nginx.org/en/docs/http/ngx_http_upstream_hc_module.html) — NGINX Plus에서 실제 요청과 별개로 업스트림을 주기적으로 검사하는 `health_check`.
- [NGINX HTTP upstream server](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#server) · [재시도 한도](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream_tries) — 1.30.9의 백업 서버와 해시 방식의 조합 제약, 총 시도 수, 실패 집계와 단일 서버 예외, `max_conns` 활성 연결 한도와 공유 영역.

### 캐시 잠금과 재검증

- [NGINX 캐시 잠금 기간](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_lock_age) · [1.30.9 파일 캐시 소스](https://github.com/nginx/nginx/blob/release-1.30.9/src/http/ngx_http_file_cache.c) — 두 번째 채우기를 허용하는 시점과 완료된 임시 파일의 교체.
- [RFC 9111 §4.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.1) — `Vary`로 요청 헤더를 비교하는 규칙과 기본 응답에서 `Vary`가 빠졌을 때의 캐시 선택.
- [RFC 9111 §4.3](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.3) — 클라이언트와 공유 캐시 각 층의 조건 검사 및 원본 재검증.

### 요청 제한·버퍼링·재시도

- [NGINX Limit connections](https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html) — HTTP/2·3의 동시 요청 집계와 `$limit_conn_status`.
- [NGINX Limit requests](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — 1.30.8의 burst, `delay`/`nodelay`, dry-run과 상태 변수.
- [NGINX Proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — 1.30.8의 버퍼링, 속도 제어, 캐시 잠금·재검증·stale, HEAD 변환, 업스트림 HTTP와 트레일러 전달. [캐시 잠금 대기](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_lock_timeout) · [클라이언트 연결 종료](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ignore_client_abort) · [재시도 조건](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream) — 1.30.8·1.30.9에서 다음 서버를 시도하는 조건, 응답 전송 이후의 제한과 실패 횟수 집계.
- [NGINX 1.30.8 업스트림 처리](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/ngx_http_upstream.c) — 상태 코드·연결 실패의 stale 처리, 다음 시도의 시간·메서드 검사.
- [RFC 10036 §3](https://www.rfc-editor.org/rfc/rfc10036.html#section-3) — `Incremental`의 메시지별 요청, 지원하는 중간 서버의 전달 또는 거부.
- [RFC 9110 §6.5](https://www.rfc-editor.org/rfc/rfc9110.html#section-6.5) — 응답 본문 뒤의 트레일러와 처음 헤더의 필드 선언.

### 연결 설정과 재적용·로그

- [NGINX HTTP/2 module](https://nginx.org/en/docs/http/ngx_http_v2_module.html) — 1.25.1부터 지원하는 `http2 on` 지시어.
- [NGINX HTTP SSL module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_conf_command) — TLS에서 kTLS 설정을 적용하는 방식.
- [NGINX 설정 재적용](https://nginx.org/en/docs/control.html#reconfiguration) · [워커 종료 제한](https://nginx.org/en/docs/ngx_core_module.html#worker_shutdown_timeout) — 새 워커가 시작하고 이전 워커가 연결을 정리하는 과정.
- [NGINX 요청 헤더 설정](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header) · [접근 로그](https://nginx.org/en/docs/http/ngx_http_log_module.html#log_format) · [업스트림별 상태](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#var_upstream_status) · [본문 전송량](https://nginx.org/en/docs/http/ngx_http_core_module.html#var_body_bytes_sent) — 1.30.9의 기본 `Host`, 하위 경로의 헤더 상속, 시도별 상태와 요청별 전송량.
- [NGINX 응답 헤더 모듈](https://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header_inherit) — 상태 코드별 `always`와 1.29.3부터의 헤더 상속 방식.
