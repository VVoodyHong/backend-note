---
category: "인프라와 운영/운영 심화"
tags: ["operations", "nginx", "리버스프록시", "인프라", "웹서버"]
updated: 2026-12-01
---

# Nginx 리버스 프록시 설정

## 핵심 정의
Nginx는 웹 서버나 리버스 프록시(reverse proxy)로 동작한다. 이벤트 기반(event-driven) 워커는 입출력 준비 신호를 받아 여러 연결의 작업을 진행한다. Apache의 동시성 모델은 MPM(Multi-Processing Module)에 따라 다르며 event MPM도 유휴 연결을 비동기로 다룬다.

이 노트는 요청을 어떤 백엔드로 보내고 캐싱·호출 제한을 어디서 적용하는지 다룬다. 헤더와 타임아웃 계약은 [[리버스 프록시]]에서 다룬다.

## 동작 원리 / 구조

### 워커 프로세스 모델
Nginx는 하나의 마스터 프로세스(master process)가 설정 읽기, 워커 프로세스 관리, 시그널 처리를 담당하고, 실제 요청 처리는 여러 워커 프로세스(worker process)가 나눠 맡는다. 각 워커는 단일 스레드에서 `epoll`(Linux)/`kqueue`(BSD) 같은 OS의 I/O 준비 상태 기반 멀티플렉싱을 이용해 수천~수만 개의 커넥션을 논블로킹(non-blocking) 방식으로 동시에 처리한다.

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

`worker_processes auto;`로 CPU 코어 수만큼 워커를 띄우는 것이 일반적이며, 워커당 최대 커넥션 수는 `worker_connections`로 제한한다. 이 모델 덕분에 커넥션이 늘어나도 컨텍스트 스위칭 비용이 프로세스/스레드 모델보다 훨씬 낮다.

### upstream과 로드밸런싱 알고리즘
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

    location /v1/ {
        proxy_pass http://backend_pool;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_next_upstream error timeout http_502 http_503;
        proxy_next_upstream_tries 2;
        proxy_next_upstream_timeout 5s;
        proxy_connect_timeout 3s;
        proxy_read_timeout 30s;
    }
}
```
> nginx 1.25.1(NGINX Plus R30)부터 `listen ... http2;`처럼 `listen` 지시어에 `http2` 파라미터를 붙이는 문법은 deprecated되었고, 위 예시처럼 `listen 443 ssl;`과 `http2 on;`을 분리해서 쓰는 것이 현재 권장 문법이다.

| 선택 기준 | 어느 서버로 보내는가 |
|---|---|
| 기본 라운드로빈 | `weight`에 비례해 차례로 분배한다. |
| `least_conn` | 가중치 대비 활성 연결이 가장 적은 서버. 동률이면 가중 라운드로빈으로 고른다. |
| `ip_hash` | 클라이언트 IP의 해시로 서버를 선택한다. |
| `sticky cookie` | 프록시가 발급한 쿠키로 이전 서버를 찾는다. OSS 1.29.6부터 지원한다. |
| `hash` | 요청 URI 등 지정한 키로 나눈다. `consistent` 옵션은 서버 변경 시 키 재배치를 줄인다. |

예를 들어 쿠키 이름을 지정하는 설정은 `sticky cookie srv_id;`이고, URI를 키로 하는 일관 해시는 `hash $request_uri consistent;`이다.

`proxy_next_upstream`은 지정한 실패 조건에서 다음 업스트림을 시도한다. 예제의 `proxy_next_upstream_tries 2`는 처음 고른 서버까지 합쳐 최대 두 번이다. [[서비스 메시#재시도 횟수와 503의 발생 지점을 함께 읽는다|Istio의 재시도 횟수]]는 최초 요청을 제외한다. 클라이언트에 응답을 보내기 시작하면 업스트림을 바꿀 수 없다. `POST`·`LOCK`·`PATCH` 요청을 이미 업스트림에 보냈다면 `non_idempotent`를 명시하지 않는 한 재시도하지 않는다.

`proxy_next_upstream_timeout 5s`는 다음 시도를 시작할 수 있는 시간 범위다. NGINX 1.30.8에서 이 값을 400ms로 줄여 GET을 보내자, 첫 업스트림에서 즉시 502가 온 경우 백업은 약 0.7초 뒤 200을 반환했다. 첫 502가 약 0.56초 뒤에 온 경우에는 백업을 호출하지 않았다. `proxy_read_timeout`의 [[리버스 프록시#느린 응답이 항상 504가 되지는 않는다|응답 읽기 간격]]과 [[HTTP 호출 타임아웃과 재시도 예산|호출자의 전체 시간 예산]]은 각각 별도로 관리한다.

NGINX OSS의 `max_fails`와 `fail_timeout`은 실제 요청의 실패를 세는 수동 헬스체크(passive health check)다. 정기적으로 상태를 점검하려면 NGINX Plus의 `health_check`를 쓰거나 Kubernetes readiness처럼 업스트림 목록을 결정하는 계층에서 상태를 확인한다. Kubernetes의 컨트롤러 선택과 지원 범위는 [[Kubernetes 핵심 오브젝트#외부 HTTP 라우팅을 맡는 오브젝트와 컨트롤러]]에서 다룬다.

### 캐싱(proxy_cache)
```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=1g inactive=60m;

location /v1/products/ {
    proxy_pass http://backend_pool;
    proxy_cache api_cache;
    proxy_cache_valid 200 5m;
    proxy_cache_key "$scheme$host$request_uri";
    proxy_cache_use_stale error timeout updating;
    add_header X-Cache-Status $upstream_cache_status;
}
```
NGINX 1.30.8에서 `proxy_cache_valid 200 5m`은 원본 응답이 캐시 시간을 정하지 않았을 때 적용한다. `X-Accel-Expires`가 캐시 시간을 지정하며, `0`이면 저장하지 않는다. 이 헤더가 없으면 `Cache-Control` 또는 `Expires`가 적용될 수 있다. 기본 `proxy_cache_convert_head on`은 캐싱을 위해 `HEAD`를 원본에 `GET`으로 보내므로 예제는 두 메서드가 키를 공유한다. 이 변환을 끄면 캐시 키에 요청 메서드를 포함한다.

`proxy_cache_use_stale`는 지정한 실패 조건에서 만료된(stale) 캐시 응답을 허용한다. NGINX 1.30.8의 단일 업스트림 경로에서는 연결 종료·타임아웃과 업스트림이 정상적으로 전송한 HTTP `503`이 다른 분기로 처리된다. 예제의 `error timeout`만으로 `503`을 캐시로 대체할 수 없으며, `503`에도 허용하려면 `http_503`을 지정한다. 지시어로 허용한 조건은 원본의 `stale-if-error` 기간보다 우선하므로 보관·제공 기간도 따로 확인한다.

`proxy_cache_revalidate on`은 만료 항목을 `If-None-Match`나 `If-Modified-Since`로 재검증한다. 원본의 `304 Not Modified`는 캐시 본문을 다시 사용할 수 있게 하며 `REVALIDATED`로 관측된다. `proxy_cache_background_update on`은 갱신 중 만료 응답 사용을 허용한 경로에서 이전 캐시를 먼저 보내고 뒤에서 갱신한다. `X-Cache-Status`로 `STALE`, `UPDATING`, `REVALIDATED` 등을 구분하면 원본 오류와 갱신 흐름을 진단할 수 있다.

위 예시는 모든 사용자에게 같은 응답을 주는 공개 상품 경로를 전제로 한다. 키에 쿠키나 사용자 식별 정보가 없으므로 인증 상태·테넌트·가격 정책에 따라 본문이 달라지는 경로에는 그대로 적용하지 않는다. 공용 경로와 개인화 경로를 나누거나 공용 캐시를 끈다.

NGINX에서 `proxy_cache_bypass`는 기존 캐시에서 읽는 것을 건너뛰고, `proxy_no_cache`는 원본에서 받은 응답을 캐시에 저장하지 않게 한다. 한 경로에서 로그인 사용자만 공용 캐시에서 제외하려면 읽기와 저장 양쪽에 조건을 둔다. 기본 헤더 처리가 활성화되어 있으면 `Set-Cookie`가 있는 응답과 `Vary: *` 응답은 캐시하지 않는다. 이미 저장된 개인화 응답이나 쿠키를 발급하지 않는 개인화 응답도 고려해 캐시 경계를 요청 단계에서 확인한다.

NGINX 1.30.8에서 `proxy_cache_lock on`은 새 캐시 키를 채우는 요청이 나가는 동안 같은 키의 요청을 대기시킨다. `proxy_cache_lock_timeout`이 만료된 대기 요청은 원본으로 전달되며 그 응답은 저장하지 않는다. `proxy_cache_lock_age`가 지나도록 기존 채우기가 끝나지 않으면 저장할 수 있는 추가 요청을 허용한다. 둘의 기본값은 각각 `5s`다. `proxy_cache_bypass`만 쓴 요청은 저장 조건을 만족할 경우 기존 키를 갱신할 수 있으므로 저장까지 제외하는 경로에는 `proxy_no_cache`도 적용한다.

### 레이트 리밋(limit_req/limit_conn)
```nginx
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=20r/s;
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

location /v1/ {
    proxy_pass http://backend_pool;
    limit_req zone=api_limit burst=40 nodelay;
    limit_conn conn_limit 10;
}
```
위 예의 `rate=20r/s`는 같은 키(IP)의 장기 허용률이다. `burst=40 nodelay`에서는 여유가 있을 때 초과 요청을 기다리지 않고 전달하지만, 사용한 초과분의 자리는 rate에 따라 회복된다. 순간적으로 처리한 직후의 다음 묶음에도 새로 40개 자리가 생기는 것은 아니다. 같은 키의 요청도 10개 연결이 모두 사용 중이면 `limit_conn`으로 제한될 수 있다. 이 제한은 전체 헤더를 읽고 처리 중인 연결을 세고, HTTP/2·HTTP/3에서는 동시에 처리 중인 요청을 각각 센다.

`delay=N`을 사용하면 초과 요청의 앞 N개는 지연 없이 보내고 이후 `burst` 범위의 초과 요청은 대기시킨다. NGINX 1.30.8의 `limit_req_dry_run on`에서는 같은 기준으로 지연·거부 대상을 집계하되 실제 요청은 제한하지 않는다. `$limit_req_status`의 `DELAYED_DRY_RUN`·`REJECTED_DRY_RUN`으로 적용 전 영향을 확인할 수 있다.

위 예제의 `limit_req_zone`, `limit_conn_zone`, `proxy_cache_path`는 `http`에 둔다. `limit_req`와 `limit_conn`은 앞서 작성한 `location /v1/`에 합친다. 같은 `server`에 `location /v1/products/`를 추가하면 상품 요청은 더 긴 접두사인 그 블록에서 처리한다. 상품에도 같은 호출 제한을 적용하려면 두 지시어를 상품 블록에도 둔다. 적용 전 실제 인증서·캐시 디렉터리·HTTP/2 빌드 지원을 확인한 뒤 `nginx -t`로 설정을 검사한다.

### 요청 버퍼링과 응답 버퍼링을 구분한다

`proxy_buffering`은 upstream **응답**을, `proxy_request_buffering`은 클라이언트 **요청 본문**을 버퍼링한다. 후자는 NGINX 1.7.11부터 제공되며 기본 `on`에서는 본문을 모두 읽은 뒤 upstream에 보낸다. `off`는 업로드를 받는 즉시 전달할 수 있지만 본문 전송을 시작한 요청은 다른 upstream으로 넘길 수 없다. 요청 재전송이 가능한지를 `proxy_next_upstream` 설정만으로 판단하면 안 된다. 클라이언트가 HTTP/1.1의 청크 전송(chunked transfer encoding)으로 보낸 본문은 업스트림 프로토콜이 HTTP/1.0이면 `off`로 설정해도 버퍼링된다. 점진적으로 전달하려면 업스트림에 HTTP/1.1 또는 HTTP/2를 사용한다.

HTTP 응답의 트레일러(trailer)는 본문 뒤에 오는 필드다. NGINX 1.27.2부터 `proxy_pass_trailers on`으로 upstream 응답의 트레일러를 전달할 수 있으며 기본값은 `off`다. HTTP/1.1 upstream에 트레일러 수신을 알리려면 `proxy_set_header Connection "te"`와 `proxy_set_header TE "trailers"`를 설정한다. 이 두 헤더는 upstream 연결에 적용된다. 진단할 때는 처음 받은 헤더와 응답 본문을 끝까지 읽은 뒤 받은 트레일러를 구분한다.

큰 업로드에서 요청 버퍼링을 끄면 프록시 저장 부담은 줄 수 있어도 느린 클라이언트와 중간 업로드 실패가 backend 자원 점유로 이어진다. 반대로 응답 버퍼링을 켜도 메모리·임시 파일의 한도가 있으므로 무한히 backend를 분리하지는 못한다. 업로드와 다운로드의 크기·속도·취소 상황을 나누어 측정한다.

NGINX 1.30.8에서는 원본 응답의 `X-Accel-Buffering: yes|no`가 `proxy_buffering` 설정을 바꿀 수 있다. NGINX가 그 헤더를 클라이언트에게 기본적으로 숨기는 것과 내부에서 처리하는지는 별개다. location 설정으로 버퍼링을 고정하려면 `proxy_ignore_headers X-Accel-Buffering`을 사용한다. 업스트림 응답을 읽는 속도를 제한하는 `proxy_limit_rate`는 응답 버퍼링이 실제로 켜져 있을 때만 적용된다.

## 실무 관점
### 두 경로가 같은 백엔드 연결을 재사용할까?

클라이언트와 NGINX 사이의 연결, NGINX와 백엔드 사이의 연결은 수명이 다르다. NGINX 1.30.8에서 워커 하나와 HTTP/1.1 백엔드 한 대를 두고, 세 요청을 각각 새 클라이언트 연결로 보냈다. 백엔드는 연결을 열어 두고 세 요청에 모두 200을 반환한다.

```text
요청 순서               /a/ → /b/ → /a/
기본 설정               ①  → ②  → ①
upstream에 keepalive 32  ①  → ①  → ①
```

번호는 백엔드에서 관측한 TCP 연결이다. NGINX 1.29.7부터 기본값인 `keepalive 32 local`은 유휴 연결을 같은 `location`에서 재사용한다. 두 경로가 서로 다른 `location`이어서 첫 번째 구성에서는 연결이 두 개였다. 같은 upstream에 `keepalive 32`를 명시하면 경로 사이에도 재사용할 수 있다. 32는 워커당 보관할 **유휴 연결** 수다.

위 설정 예제는 구버전과도 동작하도록 업스트림 HTTP/1.1과 `Connection` 헤더 제거를 명시한다. 연결 하나의 최대 요청 수는 `keepalive_requests`, 유휴 상태의 최대 보관 시간은 upstream의 `keepalive_timeout`이 정한다.

### 워커와 요청 경로에서 확인할 항목

- **연결 수와 파일 디스크립터**. `worker_connections`에는 클라이언트와 업스트림 연결이 모두 들어간다. 예를 들어 프록시 요청 하나가 새 클라이언트 연결과 새 업스트림 연결을 하나씩 점유하면 연결 슬롯 두 개를 사용한다. 유휴 keep-alive도 열린 동안 슬롯을 차지한다. 워커 프로세스의 열린 파일 한도도 별도로 확인한다.
- **정적 파일 서빙과 sendfile**. `sendfile on; tcp_nopush on;`으로 정적 파일을 전송할 때 애플리케이션 버퍼 복사를 줄일 수 있다. TLS 연결에서도 이 효과를 내려면 kTLS를 지원하는 운영체제·빌드·TLS 구성이 필요하다.
- `location`이 결정되어야 버퍼링·요청 제한·헤더 설정도 결정된다. 여러 접두사가 겹치면 아래의 [[#Q. 접두사가 겹치면 어느 location을 선택하는가?|location 선택 예제]]로 실제 적용 위치를 확인한다.
- 응답에 NGINX 버전이 표시되는 범위는 `server_tokens`로 제어한다. 큰 업로드에서는 본문 크기 제한과 임시 파일 사용량을, 느린 다운로드에서는 프록시 버퍼와 업스트림 연결 점유 시간을 확인한다.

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

| 주문 경로에서 받은 응답 | 기본 상속 | 같은 경로에 `add_header_inherit merge` 적용 |
|---|---|---|
| 주문 있음 · 200 | X-Route | X-Route, X-Request-ID |
| 주문 없음 · 404 | 둘 다 없음 | X-Request-ID |

기본 규칙에서는 주문 경로가 자체 헤더를 정의하는 순간 상위 헤더 목록을 물려받지 않는다. `merge`는 두 목록을 합친다. 그다음 각 헤더에 상태 코드 조건을 적용하므로 404에는 `always`를 붙인 요청 ID만 남는다.

## 심화 Q&A

### Q. Nginx의 이벤트 기반 워커 모델이 Apache의 prefork/worker MPM보다 대량 동시 커넥션에 유리한 이유는 무엇인가?
A. Apache의 prefork MPM은 커넥션 하나당 프로세스를, worker MPM은 스레드를 사용하므로, 동시 커넥션 수가 늘어나면 프로세스 생성/컨텍스트 스위칭 오버헤드와 메모리 사용량이 선형적으로 증가한다. Apache event MPM은 이 문제를 완화한다. 특히 prefork/worker에서 유휴 상태로 오래 열려 있는 커넥션(Keep-Alive, 롱폴링)이 많으면 자원 낭비가 커진다. Nginx는 단일 워커가 `epoll` 기반 이벤트 루프로 수천 개 커넥션의 I/O 준비 상태를 논블로킹으로 감시하다가, 실제로 읽고 쓸 데이터가 준비된 커넥션만 처리하므로 커넥션 수 증가에 따른 오버헤드가 훨씬 완만하게 늘어난다. C10K(동시 커넥션 1만 개) 문제에 대한 대표적인 해법으로 꼽히는 이유다.

### Q. `proxy_pass`에 업스트림 URL을 슬래시(`/`)로 끝맺느냐 아니냐에 따라 요청 경로가 어떻게 달라지는가?
`location /api/`에 들어온 `GET /api/users`를 가정한다. 이 예에는 정규식 location, rewrite 또는 변수를 사용하지 않는다.

같은 `location`에 아래 두 설정 중 하나만 넣는다. 바뀐 글자는 업스트림 이름 뒤의 슬래시 하나다.

```nginx
proxy_pass http://backend/;
proxy_pass http://backend;
```

| 같은 `/api/users` 요청 | 업스트림이 받는 경로 |
|---|---|
| 첫째 설정 · URI가 `/` | `/users` · 일치한 `/api/`를 `/`로 교체 |
| 둘째 설정 · URI 생략 | `/api/users` · 기존 요청 경로를 전달 |

라우팅은 됐는데 업스트림이 404를 반환한다면, 백엔드가 등록한 경로와 실제로 받은 경로를 비교한다.

### Q. `limit_req`의 `burst`와 `nodelay` 조합이 없을 때와 있을 때 클라이언트가 체감하는 지연은 어떻게 다른가?
A. `burst`만 있고 `nodelay`가 없으면, 설정된 `rate`를 초과한 요청은 즉시 거부되지 않고 burst 큐에 쌓인 뒤 rate에 맞춰 순차적으로 지연 처리된다(누출 버킷의 기본 동작). 이는 순간 트래픽 스파이크에서 요청이 실패하는 대신 느려지는 방향으로 흡수되지만, 사용자 입장에서는 응답이 늦어지는 지연으로 나타난다. `nodelay`를 추가하면 burst 한도 내의 요청은 지연 없이 즉시 처리하고, burst까지 초과한 요청만 기본적으로 503으로 거부하며 limit_req_status로 429 등 정책에 맞는 코드를 선택할 수 있다. 즉 "느리게 다 받아줄지" 대 "빠르게 처리하되 한도 초과분은 바로 끊을지"의 트레이드오프이며, 실시간성이 중요한 API는 보통 `nodelay`를 함께 켠다.

### Q. Nginx 오픈소스 버전만으로 업스트림 서버의 능동적 헬스체크를 구현할 수 없다면, 어떤 대안으로 이를 보완하는가?
A. NGINX OSS는 실제 프록시 요청에서 발생한 실패를 관찰한다. 여러 서버가 있는 upstream에서는 `max_fails`와 `fail_timeout`에 따라 실패한 서버를 한동안 선택 대상에서 제외할 수 있다. 서버가 하나뿐이면 두 설정을 무시한다. NGINX 1.30.8에서 단일 서버에 `max_fails=1`, `fail_timeout=60s`를 지정했다. 백엔드가 꺼져 있을 때는 502였고, 백엔드를 띄운 뒤 바로 보낸 요청은 60초를 기다리지 않고 200을 받았다.

트래픽이 없을 때도 주기적으로 상태를 확인해야 하면 NGINX Plus의 `health_check` 또는 외부 로드밸런서·오케스트레이터의 상태 검사를 사용한다. Kubernetes에서는 readiness 결과가 NGINX가 실제로 사용하는 엔드포인트 목록에 반영되는지도 확인한다.

### Q. `proxy_buffering`을 끄면 어떤 상황에서 도움이 되고, 어떤 상황에서 오히려 위험한가?
서버 전송 이벤트(Server-Sent Events, SSE)처럼 첫 이벤트를 바로 보여 주려는 경로에서는 `proxy_buffering off`를 검토한다. NGINX가 받은 데이터를 클라이언트로 보내면서 다음 데이터를 읽는다. 클라이언트가 느리면 업스트림 연결도 오래 열릴 수 있다. 동기 서버는 워커 스레드 점유 시간, 비동기 서버는 열린 연결과 전송 대기량을 확인한다.

일반 응답에서 버퍼링을 켜면 NGINX가 메모리와 임시 파일을 사용해 업스트림 응답을 먼저 읽을 수 있다. 버퍼를 얼마나 쓸 수 있는지와 클라이언트의 전송 속도에 따라 업스트림 해제 시점은 달라진다. 같은 서버에서도 이벤트 스트림과 일반 조회의 `location`에 다른 설정을 둘 수 있다.

### Q. 접두사가 겹치면 어느 location을 선택하는가?
같은 단계의 `location`에서는 정확 일치가 우선이다. 정확 일치가 없으면 **가장 긴 접두사**를 찾는다. 그 접두사에 `^~`가 붙어 있으면 정규식 검사를 건너뛴다. 없으면 정규식을 선언 순서대로 검사한다. 어느 정규식도 맞지 않으면 기억해 둔 접두사를 선택한다.

NGINX 1.30.8에 아래 네 블록을 두고 각각 자기 이름을 응답하게 했다. 같은 `.json`으로 끝나는 마지막 두 요청을 비교해 보자.

| 요청 | 응답 | 선택한 이유 |
|---|---|---|
| `/health` | health | 정확 일치 |
| `/api/v1/x` | v1 | 더 긴 접두사와 일치하고 정규식은 불일치 |
| `/api/a.json` | api | 가장 긴 접두사에 `^~`가 있어 정규식 생략 |
| `/api/v1/a.json` | json | 가장 긴 접두사에 `^~`가 없어 정규식도 검사 |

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

마지막 요청은 `/api/v1/` 블록에만 `^~`를 추가해 다시 보내면 응답이 **v1**으로 바뀐다. 짧은 `/api/` 블록에 붙은 `^~`는 이 요청의 정규식 검사를 막지 않는다.

## 관련 개념
- [리버스 프록시](../../네트워크/DNS와%20로드밸런싱/리버스%20프록시.md)
- [L4와 L7 로드밸런싱](../../네트워크/DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [컨테이너 네트워킹](../컨테이너/컨테이너%20네트워킹.md)

## 참고 자료

- [NGINX Proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — 1.30.8의 버퍼링, 속도 제어, 재시도, 캐시 잠금·재검증·stale, HEAD 변환, 업스트림 HTTP와 트레일러 전달.
- [NGINX 1.30.8 업스트림 처리](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/ngx_http_upstream.c) — 상태 코드·연결 실패의 stale 처리, 다음 시도의 시간·메서드 검사.
- [NGINX Upstream module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) — 가중치 기반 `least_conn`, 1.29.6 OSS 쿠키 어피니티와 1.29.7 업스트림 keep-alive의 `local`, 연결별 요청 수와 유휴 시간 제한.
- [NGINX Core module](https://nginx.org/en/docs/http/ngx_http_core_module.html) — location·server_tokens·sendfile.
- [NGINX 응답 헤더 모듈](https://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header_inherit) — 상태 코드별 `always`와 1.29.3부터의 헤더 상속 방식.
- [NGINX 이벤트 워커 설정](https://nginx.org/en/docs/ngx_core_module.html#worker_connections) — NGINX 1.30.8의 워커당 전체 연결과 열린 파일 한도.
- [NGINX HTTP/2 module](https://nginx.org/en/docs/http/ngx_http_v2_module.html) — 1.25.1부터 지원하는 `http2 on` 지시어.
- [NGINX HTTP SSL module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_conf_command) — TLS에서 kTLS 설정을 적용하는 방식.
- [NGINX Limit connections](https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html) — HTTP/2·3 request counting.
- [NGINX Limit requests](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — 1.30.8의 burst, `delay`/`nodelay`, dry-run과 상태 변수.
- [NGINX Health checks](https://nginx.org/en/docs/http/ngx_http_upstream_hc_module.html) — 상용 모듈.
- [Apache event MPM](https://httpd.apache.org/docs/2.4/mod/event.html) — 2.4·keepalive 비동기 처리.
- [NGINX HTTP upstream server](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#server) — 실패 횟수·시간 범위와 upstream 서버 한 대일 때의 예외.
