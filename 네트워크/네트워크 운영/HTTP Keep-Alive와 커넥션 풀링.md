---
category: "네트워크/네트워크 운영"
tags: ["network", "http", "keepalive", "connection-pool"]
aliases: ["Persistent Connection"]
updated: 2026-12-20
---

# HTTP Keep-Alive와 커넥션 풀링

## 핵심 정의
HTTP 지속 연결(persistent connection, Keep-Alive)은 이미 맺은 연결로 다음 요청도 보내는 방식이다. HTTP/1.1에서는 기본으로 연결을 유지하고, 현재 메시지 이후에 닫는다는 신호로 `Connection: close`를 보낸다.

커넥션 풀링(connection pooling)은 클라이언트가 여러 요청에 쓸 연결을 모아 관리하는 방법이다. 요청 대상과 연결 상태를 확인해 쓸 수 있는 연결을 빌리거나 필요하면 새로 만든다.

## 동작 원리 / 구조

### 연결 재사용 흐름

한 클라이언트가 같은 서버에 HTTP/1.1 요청 세 건을 차례로 보낸다. 처음에만 TCP 연결 `C1`을 열고, HTTPS라면 이때 TLS도 협상한다. 그림에서는 각 응답의 본문을 끝까지 읽고 **풀에 반납한 뒤**에 다음 요청을 시작한다. [[#본문을 다 읽은 순간에 연결도 반납됐을까?|반납 전에 다음 요청을 시작하면]] 같은 서버로 새 연결을 열 수도 있다.

```mermaid
---
config:
  sequence:
    messageMargin: 17
    noteMargin: 5
    boxMargin: 5
    mirrorActors: false
---
sequenceDiagram
    accTitle: HTTP/1.1 요청 세 개가 한 연결을 재사용하는 조건
    accDescr: 처음에 연결 C1을 연다. 세 요청 모두 C1에서 응답 본문을 다 읽은 뒤 연결을 반납한다. 이후 추가 요청 없이 유휴 제한에 도달하면 서버가 FIN을 보낸다.
    participant C as 클라이언트
    participant S as 서버
    C->>S: 새 연결 C1 수립
    loop 요청 1·2·3을 차례로
        C->>S: C1으로 요청
        S-->>C: 응답
        Note over C: 본문을 다 읽고 C1 반납
    end
    S-->>C: 유휴 제한에 도달하면 FIN
```

- HTTPS 요청마다 연결을 새로 열면 [[3-way handshake와 4-way handshake|TCP 연결 수립]]과 TLS 협상을 반복한다. [[TLS Handshake 과정#다음 연결이 사용할 세션 티켓|TLS 세션 재개]]는 새 연결의 협상 부담을 줄일 수 있다. 지속 연결은 이미 연결된 TCP와 TLS 상태를 다음 요청에 그대로 쓴다.
- HTTP/1.1에서 요청을 파이프라이닝(pipelining)하면 서버는 요청 순서대로 응답한다. 앞 응답이 늦으면 뒤 응답도 기다린다. HTTP/2는 한 연결의 독립된 스트림에서 여러 응답을 함께 전달한다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교#HOL 블로킹의 위치 차이|앞선 응답이 늦을 때의 차이]]와 [[#HTTP/2 연결의 스트림 자리가 다 찬 경우|스트림 한도 때문에 생기는 대기]]를 구별한다.

### HTTP/1.1 연결을 풀에 반환할 수 있는 조건

같은 연결에서 다음 메시지의 시작을 알려면 앞선 메시지의 끝을 알아야 한다. RFC 9112 §9.3에 따라 HTTP/1.1 클라이언트는 재사용 전에 응답 본문 전체를 읽어야 한다. 서버도 요청 본문을 끝까지 읽거나 응답 뒤 연결을 닫는다. 본문이 있는 200 응답의 끝을 어떻게 구별하는지 비교해 보자.

| 응답의 본문 경계 | 다음 요청 |
|---|---|
| `Content-Length`만 있고 끝까지 읽음 | 같은 연결 사용 가능 |
| 서버가 닫을 때까지 읽어야 끝을 알 수 있음 | 다음 연결을 새로 열어야 함 |
| 길이는 있지만 `Connection: close`도 있음 | 다음 연결을 새로 열어야 함 |

본문의 끝을 연결 종료로만 구분하는 HTTPS 응답에서는 [[TLS Handshake 과정#TCP가 닫히면 TLS 데이터도 끝난 것일까?|유효한 TLS 종료 알림]]도 확인한다.

Reactor Netty 1.4.0의 HTTP/1.1 풀에서 같은 서버로 연결을 하나만 열 수 있게 했다. 다운로드한 `ABCD`를 모두 읽자 다음 `GET /ping`도 같은 연결을 썼다. `AB`까지만 받고 시간 초과로 구독을 취소하자 새 연결을 썼다. 서버가 기록한 상대 포트로 구별했다.

[[HTTP 호출 타임아웃과 재시도 예산#200을 받은 뒤 다운로드가 시간 초과로 끝나는 경우|200을 받고도 본문을 다 읽지 못한 경우]]라도 [[#Q. 다운로드 하나를 취소하면 그 TCP 연결도 끝나는가?|HTTP/2에서 스트림만 취소한 실행]]에서는 같은 연결을 계속 썼다.

### HTTP/2 연결의 스트림 자리가 다 찬 경우

HTTP/2의 `SETTINGS_MAX_CONCURRENT_STREAMS`는 **한 연결에서 상대가 동시에 열 수 있는 스트림 수**를 알린다. Go 1.27.5의 로컬 서버에서 이 값을 1로 두고, 같은 클라이언트가 `GET /orders/42`의 응답을 기다리는 동안 `GET /orders/43`을 보냈다.

기본 전송 설정과 `StrictMaxConcurrentRequests: true`를 비교했다. 표의 ‘제한 적용’은 이 설정을 켠 경우다.

| 전송 설정 | 주문 43이 원본에 도달한 때와 연결 |
|---|---|
| 기본 | 42 완료 전 · 새 연결 |
| 제한 적용 | 42 완료 뒤 · 같은 연결 |
| 제한 + 마감 250ms | 마감 도달 · 원본에 요청 없음 |

마지막 경우에는 첫 요청을 250ms가 지난 뒤에 끝냈다. 서버의 스트림 한도는 같았고, 두 번째 요청이 새 연결을 쓸지 기다릴지는 전송기의 설정이 정했다. 연결 수를 확인할 때는 **열린 연결 수와 연결 안에서 진행 중인 스트림 수**를 함께 본다. 원본 로그에 없는 요청은 호출자의 대기 지표에서도 찾아본다.

### 본문이 없는 응답은 어디에서 끝나는가?

4바이트 파일을 제공하는 로컬 HTTP/1.1 서버에 JDK 25.0.3의 `HttpClient`로 네 요청을 순서대로 보냈다.

| 요청과 상태 | Content-Length | 읽은 본문 |
|---|---:|---:|
| 파일 HEAD → 200 | 4 | 0바이트 |
| 같은 파일 조건부 GET → 304 | 4 | 0바이트 |
| 다른 항목 DELETE → 204 | 생략 | 0바이트 |
| 파일 GET → 200 | 4 | 4바이트 |

처음 세 응답은 헤더 뒤 빈 줄에서 끝나고, 서버는 네 요청을 같은 TCP 연결에서 받았다. 이 예의 HEAD와 304에 표시된 4는 GET 200에서 받을 파일의 길이다. 204에는 `Content-Length`를 보내지 않는다. [[MockMvc#HEAD 응답에 본문이 기록됐는데 실제로도 전송될까?|MockMvc와 실제 서버의 HEAD 결과]]를 비교하면 테스트 객체에 본문이 남아도 클라이언트가 0바이트를 읽는 경우를 볼 수 있다.

### 서버/클라이언트 측 파라미터
| 계층 | 설정 항목 | 의미 |
|---|---|---|
| 서버(WAS) | Idle Timeout | 요청 없이 유지할 수 있는 최대 시간, 넘으면 서버가 먼저 커넥션을 닫음 |
| 서버(WAS) | Max Keep-Alive Requests | 한 연결에서 처리할 요청 수의 상한 |
| 클라이언트/풀 | Max Connections (per route/host) | 호스트당 동시에 유지할 최대 커넥션 수 |
| 클라이언트/풀 | Max Idle Time | 풀에서 유휴 상태로 보관할 최대 시간 |
| 클라이언트/풀 | Pending Acquire Timeout | 풀에 여유 커넥션이 없을 때 대기하는 최대 시간 |

### Java/Spring 생태계 예시
Reactor Netty 1.3.8과 1.4.0의 `HttpClient.create()`는 호스트·포트별로 전역 풀을 쓴다. 연결 상한을 따로 지정하지 않으면 500과 JVM이 보는 프로세서 수의 두 배 중 큰 값을 쓴다. 대기열 상한은 연결 상한의 두 배다. 두 버전 모두 `-XX:ActiveProcessorCount=8`로 실행하면 1.3.8 가이드의 예처럼 연결 500개·대기 1,000개였다. 300으로 바꾸면 연결 600개·대기 1,200개였다.

직접 만드는 `ConnectionProvider.builder()`의 연결 상한 기본값에는 전역 풀의 500개 하한을 적용하지 않는다. 프로세서가 8개일 때는 연결 16개였다. 아래는 Reactor Netty의 `HttpClient`를 Spring `WebClient`에 연결하는 코드다. 풀 하나의 연결 상한을 100개로 두고, 대기열에 들어간 요청은 연결 획득을 최대 10초 기다리게 한다.

```java
ConnectionProvider provider = ConnectionProvider.builder("custom-pool")
    .maxConnections(100)
    .maxIdleTime(Duration.ofSeconds(20))
    .maxLifeTime(Duration.ofMinutes(5))
    .pendingAcquireTimeout(Duration.ofSeconds(10))
    .build();

HttpClient httpClient = HttpClient.create(provider);
WebClient webClient = WebClient.builder()
    .clientConnector(new ReactorClientHttpConnector(httpClient))
    .build();
```

대기열까지 가득 차면 [[#풀 수명과 요청 timeout을 구분한다|대기열에 들어가기 전 실패한 요청]]처럼 10초를 기다리지 않는다. 반납한 연결의 유휴 한도는 20초, 생성 후 수명은 5분이다. 두 값은 풀에서 연결을 계속 쓸지 판단하는 데 쓰인다. [[#본문을 읽는 중에 연결 수명이 지나면|본문 전송 도중 수명이 끝난 예]]에서 진행 중인 요청의 결과를 확인할 수 있다.

응답 본문을 소비하거나 해제해 연결과 버퍼를 반환한다. 백그라운드에서 만료를 검사하려면 `evictInBackground`를 설정하고, 직접 만든 `ConnectionProvider`는 앱 종료 시 `dispose()`로 정리한다. Apache HttpClient 5에서는 `PoolingHttpClientConnectionManager`가 풀을 관리한다.

#### 본문을 다 읽은 순간에 연결도 반납됐을까?

Spring WebClient 7.1.1과 Reactor Netty 1.4.1에서 매번 빈 풀로 시작해 같은 서버에 HTTP/1.1 GET 두 건을 보냈다. 첫 응답의 `bodyToMono(String.class)`가 값을 주자마자 `flatMap`에서 다음 요청을 시작하거나, 풀의 반납 알림(`ConnectionObserver.State.RELEASED`)까지 기다렸다.

| 연결 상한 | 다음 요청 시작 | 클라이언트 포트 |
|---:|---|---|
| 위 설정의 100개 | 본문을 받자마자 | 다름 |
| 100개 | 반납 알림 뒤 | 같음 |
| 1개 | 본문을 받자마자 | 같음 |

첫째와 셋째 행에서는 두 번째 요청을 시작한 뒤에야 첫 연결이 반납됐다. 상한이 100개일 때는 새 연결을 열었고 1개일 때는 기존 연결이 돌아오기를 기다려 다시 빌렸다. 본문을 다 읽으면 **재사용할 수 있지만** 바로 다음 요청이 그 연결을 얻는다는 보장은 없다.

## 실무 관점

### 연결이 어느 구간에서 재사용됐는가?

연결 생성과 종료가 잦으면 `TIME_WAIT` 상태가 많아져 임시 포트가 부족할 수 있다. [[카오스 엔지니어링과 부하 테스트#첫 연결의 지연이 HTTP 지표에 들어가는가?|같은 주문을 새 연결과 재사용 연결에서 조회한 예]]에서는 부하 도구가 협상과 HTTP 요청을 따로 집계했다.

프록시를 거치면 구간마다 연결을 구분한다. [[L4와 L7 로드밸런싱#둘 다 라운드로빈이면 요청 수도 비슷해질까?|NGINX 1.30.9가 HTTP/1.1 요청 여섯 건을 분산한 실험]]에서 네 번째와 여섯 번째 요청이 같은 백엔드 B로 갔다. 양쪽 서버가 기록한 상대 포트를 비교했다.

| 요청 | 프록시가 본 클라이언트 포트 | B가 본 프록시 포트 |
|---|---:|---:|
| 네 번째 | 60455 | 60457 |
| 여섯 번째 | 60458 | 60457 |

여섯 번째 요청은 새 클라이언트 연결로 들어왔지만 프록시는 B에 열어 둔 연결을 다시 썼다. 프록시의 [[Nginx 리버스 프록시 설정#두 경로가 같은 백엔드 연결을 재사용할까?|경로별 재사용 조건]]과 [[Nginx 리버스 프록시 설정#유휴 연결 수와 활성 연결 수|유휴 연결 보관량과 실행 중 연결 한도]]도 구분한다.

### Tomcat의 연결당 요청 수에 도달하면

Boot 4.2.1과 Tomcat 11.0.30에서 다음 요청은 최대 30초 기다리고, 연결 하나로는 최대 두 요청만 받도록 했다.

```properties
server.tomcat.keep-alive-timeout=30s
server.tomcat.max-keep-alive-requests=2
```

JDK 25.0.3의 `HttpClient`로 HTTP/1.1 `GET /ping`을 네 번 연달아 보내고 각 200 응답의 본문을 다 읽었다. 서버가 관찰한 상대 포트로 연결을 구분했다.

| 요청 순서 | 연결 | 응답의 `Connection` |
|---|---|---|
| 1 → 2 | 같은 연결 A | 생략 → `close` |
| 3 → 4 | 새 연결 B | 생략 → `close` |

둘째 줄을 지워 기본 한도 100으로 돌아가자 네 요청이 같은 연결을 썼고 `Connection: close`가 오지 않았다. 한도가 2일 때 Tomcat은 각 연결의 두 번째 요청까지 처리하고 종료를 알렸다. 본문을 다 읽어도 `close`가 붙은 연결은 다음 요청에 사용하지 않는다.

### 풀 수명과 요청 timeout을 구분한다

Reactor Netty에서는 연결을 기다리는 시간, 연결의 수명, 응답을 읽는 간격을 각각 제한한다.

- `pendingAcquireTimeout`은 풀에서 연결을 얻기 위해 대기하는 시간을 제한한다.
- `maxIdleTime`과 `maxLifeTime`은 [[#본문을 읽는 중에 연결 수명이 지나면|다음 요청에 연결을 재사용할 수 있는지]] 판단할 때 쓴다.
- Reactor Netty 1.3.8의 `responseTimeout`은 요청 전송 뒤 **네트워크 읽기 사이의 최대 간격**이다. 데이터가 계속 도착하면 전체 응답을 받는 데 더 오래 걸릴 수 있다.

이름이 비슷한 [[API Gateway#라우트별 타임아웃의 단위를 확인한다|Spring Cloud Gateway의 라우트별 응답 제한]]은 하위 응답 헤더가 올 때까지 적용된다. 본문 수신과 재시도까지 포함한 [[HTTP 호출 타임아웃과 재시도 예산#제한을 거는 위치|전체 기한]]은 따로 정한다.

Reactor Netty 1.3.8과 1.4.0의 HTTP/1.1 풀에서 연결 상한과 대기열 상한을 각각 1로 두었다고 하자. 첫 요청이 연결을 점유하고 두 번째 요청이 대기열에 들어간 직후, 세 번째 요청이 도착한다.

| 요청 | 연결을 얻는 단계의 결과 |
|---|---|
| 두 번째 | 대기열에 들어간 뒤 `pendingAcquireTimeout`이 지나면 실패 |
| 세 번째 | `pendingAcquireMaxCount`에 도달해 대기열에 들어가기 전에 실패 |

첫 요청이 헤더를 받은 뒤에도 응답 본문이 끝나지 않으면 연결을 계속 점유할 수 있다. [[WebClient와 RestTemplate#응답 헤더가 왔는데 다음 요청은 왜 연결을 기다릴까?|본문 소비·해제와 연결 대기]]

두 실패 모두 서버로 HTTP 요청을 보내기 전에 일어난다. 서버가 보낸 오류 상태와 구별하려면 호출 측의 풀 획득 오류와 서버에 도달한 요청 수를 함께 확인한다.

### 본문을 읽는 중에 연결 수명이 지나면

Spring WebClient 7.1.0과 Reactor Netty 1.4.0의 HTTP/1.1 풀에서 `GET /file`의 앞부분 `AB`를 받고 800ms 뒤에 서버가 `CD`를 보내게 했다. 풀마다 아래 제한을 하나씩 설정했고, 두 풀 모두 20ms 간격으로 백그라운드 정리를 켰다. 본문을 다 읽자마자 `GET /ping`을 보내 서버에서 두 요청의 클라이언트 포트를 비교했다.

| 풀의 300ms 제한 | 첫 응답 | 바로 보낸 `/ping` |
|---|---|---|
| `maxLifeTime` | 200, `ABCD` | 포트가 다른 새 연결 |
| `maxIdleTime` | 200, `ABCD` | 같은 포트의 기존 연결 |

연결이 생성된 뒤 지난 시간은 수명 판단에 포함된다. 풀의 유휴 시간은 반납 이후부터 센다. 유휴 제한만 둔 풀에서 `/ping` 응답 뒤 650ms 더 기다리면 다음 요청은 새 연결로 갔다. 이 설정에서 다음 연결의 재사용 여부와 진행 중 본문의 완료 여부는 각각 확인할 수 있다.

### 해석한 주소가 바뀌면 풀의 연결도 사라질까?

JBR 25.0.3과 Oracle JDK 27.0.1.1에서 `HttpClient` 하나로 같은 주문 URI를 네 번 호출했다. 프록시 없이 HTTP/1.1을 쓰고 매번 전체 응답을 읽은 뒤 다음 요청을 보냈다.

같은 포트에 IPv4·IPv6 루프백 서버를 하나씩 두었다. **요청마다 테스트 리졸버가 고른 주소를 쓰도록** 실험용 JVM의 보안 속성 `networkaddress.cache.ttl`을 0초로 설정했다. 서버가 기록한 상대 포트로 연결을 구분했다.

| 요청 순서 | 해석한 주소 | 쓴 TCP 연결 |
|---|---|---|
| 1 | IPv4 | ① 새 연결 |
| 2 | IPv4 | ① 재사용 |
| 3 | IPv6 | ② 새 연결 |
| 4 | IPv4 | ① 재사용 |

이 구성의 풀은 목적지 주소와 포트로 연결을 찾는다. 세 번째 조회에서 새 IPv6 연결을 열어도 이전 IPv4 연결 ①은 풀에 남아 네 번째에 다시 쓰였다.

새 JVM에서 성공한 이름 조회의 캐시 기간만 60초로 바꿔 같은 네 요청을 1초 안에 보냈다. 리졸버는 **첫 요청에서만** 호출됐고 네 건 모두 같은 IPv4 연결로 갔다. 장애 조치에서는 [[DNS 조회 과정#Q. DNS가 바뀌어도 Java가 이전 DB에 연결하는 이유는?|JVM 이름 결과가 갱신되는 조건]]과 풀에서 실제로 꺼낸 연결을 따로 확인한다.

### Go HTTP/1.1 연결의 반환과 재시도

Go 1.27.4와 1.27.5의 `net/http.Transport`는 재사용 가능한 HTTP/1 연결에서 `Response.Body.Close()`가 호출되면 남은 본문을 비동기로 읽을 수 있다. 자동 읽기를 시도할지는 응답의 전체 길이로 먼저 판단한다. 시도한 뒤에는 남은 본문이 256 KiB 이내이고 50ms 안에 끝나야 한다. Go 1.26.11에서는 같은 응답을 끝까지 읽기 전에 닫았을 때 연결을 재사용하지 않았다.

**남은 본문이 1바이트로 같아도 결과가 다르다.** Go 1.27.5의 로컬 HTTP/1.1 연결에서 파일의 마지막 한 바이트만 남기고 `Close()`를 호출했다. 100ms 뒤 `GET /ping`이 사용한 연결을 `httptrace.GotConnInfo.Reused`와 서버에 기록된 상대 포트로 확인했다.

| 전체 본문 | 길이 표시 | 마지막 바이트 전송 | 다음 연결 |
|---:|---|---|---|
| 262,144바이트 | 길이 명시 | 즉시 | 재사용 |
| 262,145바이트 | 길이 명시 | 즉시 | 새 연결 |
| 262,145바이트 | 청크로 전송 | 즉시 | 재사용 |
| 262,144바이트 | 길이 명시 | 200ms 뒤 | 새 연결 |

전체 `Content-Length`가 256 KiB(262,144바이트)를 넘은 둘째 행은 자동 읽기를 시도하지 않았다. 셋째 행은 전송기가 전체 길이를 미리 몰라서 남은 1바이트를 읽어 연결을 돌려놓았다. 마지막 행은 50ms 안에 본문이 끝나지 않았다.

**청크 전송이면 남은 양은 상관없을까?** 같은 Go 1.27.5에서 이번에는 본문을 한 바이트도 읽지 않고 닫았다. 서버가 바로 전송해도 남은 양이 262,144바이트일 때는 다음 요청이 연결을 재사용했고 262,145바이트일 때는 새 연결을 열었다.

#### POST를 한 번 보냈는데 서버가 두 번 받을 수 있을까?

Go 1.27.5의 HTTP/1.1 전송기는 이미 성공한 연결에서 응답을 받기 전에 연결이 끊기면 GET처럼 멱등하다고 판단한 요청을 다시 보낼 수 있다. 본문도 있었다면 `Request.GetBody`로 다시 읽을 수 있어야 한다.

`net.Pipe`로 만든 메모리 연결에서 GET에 성공한 뒤 같은 연결로 `POST /orders`를 한 번 호출했다. 서버는 첫 POST의 본문 `id=42`를 다 읽고 응답 없이 연결을 닫았다. 다시 도착한 요청에는 200을 보냈다.

| `Idempotency-Key` 설정 | 본문 재생 | 서버의 POST 수 |
|---|---|---:|
| 없음 | 가능 | 1 |
| `"abc-123"` | 불가 | 1 |
| `"abc-123"` | 가능 | 2 |
| 빈 슬라이스 | 가능 | 2 |

셋째 행은 첫 POST부터 **새 연결**로 보내면 한 번만 도착했다. 마지막 행에서는 헤더 맵에 `[]string{}`를 넣었다. 전송기는 재시도했지만 서버에는 키가 한 번도 도착하지 않았다. 같은 키를 전달한 [[멱등성 키 설계#키 생성 주체와 검증|결제 API 실험]]에서는 POST가 두 번 도착해도 승인 기록은 한 건만 남았다.

HTTP/2에서 서버가 어느 스트림까지 처리했을 수 있는지 명시하면 재시도의 전제가 달라진다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교#Q. GOAWAY 뒤에 POST를 다시 보내도 될까?|GOAWAY 이후 같은 POST 본문을 다시 보내는 예]]를 비교한다.

### idle timeout과 연결 최대 수명의 차이

AWS ALB의 두 설정은 시간을 재는 시작점이 다르다.

- `idle_timeout.timeout_seconds`는 연결에서 **데이터가 오가지 않은 시간**을 제한한다. [[gRPC#서비스 상태와 연결 상태|gRPC가 연결 상태를 확인하는 HTTP/2 PING]]을 보내도 ALB의 유휴 시간은 초기화되지 않는다. 장기 스트림에서는 어떤 메시지가 데이터로 인정되는지 확인한다.
- `client_keep_alive.seconds`는 **클라이언트 연결을 생성한 시점**부터 잰다. 트래픽이 계속돼도 다시 시작하지 않는다. 값을 변경해도 기존 연결에는 처음 부여한 수명이 남는다.

클라이언트 연결 수명이 끝나면 ALB는 요청 하나를 더 받아 응답하면서 HTTP/1.x에는 `Connection: close`, HTTP/2에는 `GOAWAY`로 정상 종료를 알린다. 수명을 줄이면 새 경로로 전환하기 쉬워지지만 연결을 여는 비용도 늘어난다.

## 심화 Q&A

### Q. 풀이 서버보다 연결을 오래 보관하면?
서버가 닫는 중인 연결을 빌리면 첫 쓰기나 읽기가 실패할 수 있다. 서버는 유휴 연결을 30초 뒤에 닫고 클라이언트 풀은 60초까지 빌려준다고 하자. 서버가 보낸 FIN을 클라이언트가 이미 처리했다면 그 연결은 풀에서 빠지고 새 연결을 연다.

양쪽 모두 연결을 닫지 않아도 중간 장비의 상태가 먼저 사라질 수 있다. 예를 들어 AWS NAT Gateway를 지나는 연결에서 [[NAT와 방화벽 기초#AWS NAT의 유휴 종료와 포트 할당 실패를 나눠 본다|360초간 트래픽이 없었다면]] 다시 쓸 때 게이트웨이가 RST로 응답한다.

연결 오류만으로는 이미 전송한 요청의 처리 여부를 알 수 없다. [[#POST를 한 번 보냈는데 서버가 두 번 받을 수 있을까?|클라이언트가 자동으로 다시 보내는 조건]]과 서버의 중복 처리 방지 계약을 함께 확인한다.

### Q. 다운로드 하나를 취소하면 그 TCP 연결도 끝나는가?

Reactor Netty 1.4.0에서 다운로드를 취소하자 HTTP/1.1은 새 연결을 열었고 HTTP/2는 기존 연결을 계속 썼다. 클라이언트의 연결 상한은 1이다. 서버가 `/export`로 `AB`만 보내고 나머지 본문을 보류한 동안과 다운로드를 취소한 뒤에 각각 `/ping`을 호출했다.

| 클라이언트가 한 일 | HTTP/1.1 순차 재사용 | HTTP/2 멀티플렉싱 |
|---|---|---|
| 다운로드 중 `/ping` | 풀에서 450ms 대기 후 실패. 서버 도착 0건 | 같은 TCP 연결의 다른 스트림에서 성공 |
| 다운로드 취소 뒤 `/ping` | 새 TCP 연결에서 성공 | 기존 TCP 연결에서 성공 |

두 경우 모두 서버의 다운로드 Publisher가 취소 신호를 받았다. HTTP/2는 개별 스트림을 `RST_STREAM`으로 종료할 수 있어 정상인 다른 스트림까지 닫을 필요가 없다. 실험은 평문 HTTP/2(H2C)를 직접 선택했고, 서버의 스트림 채널과 원격 포트로 같은 TCP 연결인지 확인했다.

HTTP/1.1 열은 파이프라이닝을 쓰지 않은 풀의 결과다. HTTP/1.1 파이프라이닝은 응답 전 다음 요청을 보낼 수 있지만 응답 순서를 지켜야 한다. 한 TCP 연결에서 패킷을 잃었을 때 여러 HTTP/2 스트림이 함께 지연되는 이유는 [[HTTP 1.1과 HTTP 2 HTTP 3 비교#HOL 블로킹의 위치 차이|유실 구간과 스트림별 전달]]에서 다룬다.

### Q. 커넥션 풀 크기를 과도하게 크게 잡으면 어떤 부작용이 생기는가?
연결을 열어 두면 대상 서버의 파일 디스크립터와 버퍼를 사용한다. Tomcat NIO/NIO2에서는 유휴 연결을 비동기로 기다리므로 연결 수와 요청 처리 스레드 수는 별도로 본다.

앱 인스턴스 12개가 같은 서버 한 대를 호출한다. 인스턴스별 풀의 연결 상한이 80개라면 동시에 요구할 수 있는 연결은 최대 `12 × 80 = 960개`다.

서버의 연결 예산이 600개이고 다른 호출자가 120개를 쓴다고 하자.

```text
앱에 남은 연결  600 − 120 = 480
한 풀의 몫     480 ÷ 12 = 40
```

균등하게 배분해도 한 풀의 몫은 기존 상한의 절반이다. 40개는 여유분을 남기기 전의 계산값이다. 실제 연결 수, 풀이 가득 찬 시간과 대기 지연을 확인하고 인스턴스가 늘어날 때도 다시 계산한다.

### Q. 풀에서 대여할 때 연결을 검사해도 다음 요청이 실패할 수 있는가?

대여 전 검사는 이미 드러난 종료만 걸러낸다. 로컬 HTTP/1.1에서 첫 GET의 200 응답과 본문을 모두 읽고 소켓을 검사했다. 읽을 데이터나 EOF가 없었다. **검사 직후** 서버가 그 연결을 닫도록 한 뒤 두 번째 GET을 보냈다.

| 관찰 위치 | 이 실행에서 본 결과 |
|---|---|
| 클라이언트 쓰기 | 요청 바이트 쓰기가 정상 반환 |
| 클라이언트 읽기 | 응답 상태 줄 없이 EOF |
| 서버가 읽은 요청 | 첫 번째 GET 한 건 |

서버에 두 번째 요청이 도착했는지는 클라이언트의 쓰기 결과만으로 알 수 없다.

### Q. 프록시 앞뒤의 유휴 연결을 같은 시간 동안 유지해야 하는가?
프록시 앞뒤는 별도 TCP 연결이다. 구간마다 풀의 유휴 한도를 상대 서버와 중간 장비의 유휴 제한보다 짧게 두면 이미 닫힌 연결을 다시 빌릴 가능성이 줄어든다.

앞의 [[#연결이 어느 구간에서 재사용됐는가?|백엔드 연결만 재사용한 예]]와 반대 상황을 보자. 로컬 NGINX 1.30.9에서 `keepalive_timeout`을 `server`에 4초, `upstream`에 1초로 설정했다. 같은 클라이언트가 매번 HTTP/1.1 `GET /ping`의 본문 `OK`를 다 읽고 다음 요청까지 기다렸다.

| 직전 응답 뒤 | 앞쪽 연결 | 뒤쪽 연결 |
|---|---|---|
| 첫 요청 | A | B |
| 0.25초 | A | B |
| 1.4초 | A | C |

세 번째 요청에서 프록시가 본 상대 포트는 그대로였고 백엔드가 본 포트만 달라졌다. 이미 회수한 B 대신 C를 열어 세 요청 모두 200으로 끝났다.

### Q. FIFO와 LIFO는 다음 요청에 어떤 연결을 빌려주는가?
FIFO는 가장 오래 쉰 연결을, LIFO는 가장 최근에 반환한 연결을 고른다. Reactor Netty 1.4.1의 HTTP/1.1 풀에서 연결 상한을 2로 두었다. 두 응답을 동시에 대기시킨 다음 A부터 끝내고 B까지 반납했다. 이후 `GET /ping`을 세 번 보내며 매번 본문을 다 읽고 연결을 반납했다.

| 풀에서 빌리는 기준 | 서버가 본 연결 순서 |
|---|---|
| `fifo()` · 가장 오래 쉰 연결부터 | A → B → A |
| `lifo()` · 방금 반환한 연결부터 | B → B → B |

서버의 원격 포트로 두 연결을 구별했다. FIFO에서는 첫 요청을 마친 A보다 B가 오래 쉬었으므로 둘째 요청은 B로 간다. LIFO에서는 B가 매번 가장 최근에 반환돼 A가 계속 쉰다. 유휴 시간 제한과 만료 검사를 함께 설정하면 이런 연결을 정리할 수 있다.

## 관련 개념
- [리버스 프록시](../DNS와%20로드밸런싱/리버스%20프록시.md)
- [TCP 신뢰성 보장 메커니즘](../TCP와%20UDP/TCP%20신뢰성%20보장%20메커니즘.md)
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](../HTTP와%20HTTPS/HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [3-way handshake와 4-way handshake](../네트워크%20기초/3-way%20handshake와%204-way%20handshake.md)

## 참고 자료

### 응답 경계와 연결 재사용

- [RFC 9112 §6·§9.3](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3) — 메시지 길이 결정과 전체 응답 소비, §9.3.2의 파이프라이닝 응답 순서.
- [RFC 9112 §9.5](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.5) — 유휴 연결을 양쪽에서 비동기적으로 닫을 수 있는 시점.
- [RFC 9113 §5.1.2](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.1.2) · [Go 1.27.5 HTTP2Config](https://pkg.go.dev/net/http@go1.27.5#HTTP2Config) — 연결당 활성 스트림 한도와 전송기의 대기·새 연결 선택.
- [RFC 9110 §8.6](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.6) — HEAD와 304에서 표시할 수 있는 길이와 204의 헤더 제약.
- [RFC 9000: QUIC](https://www.rfc-editor.org/rfc/rfc9000.html) — §2.2에서 QUIC이 바이트 순서를 보장하는 단위.

### Reactor Netty 풀과 타임아웃

- [Reactor Netty 1.3.8 HTTP Client](https://projectreactor.io/docs/netty/1.3.8/reference/http-client.html) — 연결 500개·대기 1,000개인 예와 직접 만든 풀의 차이, 만료 검사와 타임아웃.
- [Reactor Netty 1.4.0 HTTP Client 가이드](https://raw.githubusercontent.com/reactor/reactor-netty/v1.4.0/docs/modules/ROOT/pages/http-client.adoc) — 연결 반납·획득과 백그라운드 만료 검사.
- [Reactor Netty 1.3.8 HttpClient](https://raw.githubusercontent.com/reactor/reactor-netty/v1.3.8/reactor-netty-http/src/main/java/reactor/netty/http/client/HttpClient.java) — `responseTimeout`의 읽기 간격과 타이머 설치·제거 시점.
- [Reactor Netty 1.4.0 ConnectionProvider](https://github.com/reactor/reactor-netty/blob/v1.4.0/reactor-netty-core/src/main/java/reactor/netty/resources/ConnectionProvider.java) — 풀 하나의 연결 상한, 획득 대기열 길이와 제한 시간.
- Reactor Netty 1.3.8 [ConnectionProvider](https://raw.githubusercontent.com/reactor/reactor-netty/v1.3.8/reactor-netty-core/src/main/java/reactor/netty/resources/ConnectionProvider.java) · [TcpResources](https://raw.githubusercontent.com/reactor/reactor-netty/v1.3.8/reactor-netty-core/src/main/java/reactor/netty/tcp/TcpResources.java) · [PooledConnectionProvider](https://raw.githubusercontent.com/reactor/reactor-netty/v1.3.8/reactor-netty-core/src/main/java/reactor/netty/resources/PooledConnectionProvider.java) — 프로세서 수에 따른 기본값, 전역 풀의 하한과 대기열 상한.
- Reactor Netty 1.4.0 [TcpResources](https://raw.githubusercontent.com/reactor/reactor-netty/v1.4.0/reactor-netty-core/src/main/java/reactor/netty/tcp/TcpResources.java) · [PooledConnectionProvider](https://raw.githubusercontent.com/reactor/reactor-netty/v1.4.0/reactor-netty-core/src/main/java/reactor/netty/resources/PooledConnectionProvider.java) — `defaultMaxConnections`의 500개 하한과 `pendingAcquireMaxCount` 계산.
- [Reactor Netty 1.4.1 ConnectionObserver](https://raw.githubusercontent.com/reactor/reactor-netty/v1.4.1/reactor-netty-core/src/main/java/reactor/netty/ConnectionObserver.java) — 새 연결 수립, 기존 연결 획득, 닫지 않고 반납할 때의 알림.
- [Reactor Netty 1.4.1 ConnectionProvider](https://raw.githubusercontent.com/reactor/reactor-netty/v1.4.1/reactor-netty-core/src/main/java/reactor/netty/resources/ConnectionProvider.java) — `fifo()`·`lifo()`의 유휴 연결 선택 기준.

### 프록시와 서버의 연결 제한

- [NGINX upstream keepalive](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive) · [백엔드 연결](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive_timeout) · [클라이언트 연결](https://nginx.org/en/docs/http/ngx_http_core_module.html#keepalive_timeout) — 1.30.9에서 워커별 유휴 연결 보관과 두 구간의 유휴 시간 제한.
- [Tomcat 11.0.30 HTTP 커넥터 설정](https://raw.githubusercontent.com/apache/tomcat/11.0.30/webapps/docs/config/http.xml) — 다음 요청 대기, 연결당 요청 수, 최대 연결·스레드 수.
- [Boot 4.2.1 Tomcat 설정 연결](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.1/module/spring-boot-tomcat/src/main/java/org/springframework/boot/tomcat/autoconfigure/TomcatWebServerFactoryCustomizer.java) — 연결당 요청 수를 HTTP/1.x 처리기에 전달.
- [Tomcat 11.0.30 HTTP/1.1 처리](https://raw.githubusercontent.com/apache/tomcat/11.0.30/java/org/apache/coyote/http11/Http11Processor.java) — 연결당 요청 수 계산과 `Connection: close` 생성.
- [AWS ALB attributes](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html) — 유휴 시간과 클라이언트 연결 수명, 기존 연결에 유지되는 값과 HTTP/2 PING 처리.

### 주소 변경과 요청 재시도

- 주소 캐시 설정 [Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/doc-files/net-properties.html#address-cache-heading) · [Java SE 27](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/net/doc-files/net-properties.html#address-cache-heading) — 성공한 이름 조회를 캐시하는 보안 속성과 0초의 의미.
- [OpenJDK 25 HTTP/1.1 연결 풀](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.net.http/share/classes/jdk/internal/net/http/ConnectionPool.java#L93-L119) — 프록시 없는 일반 TCP 경로에서 목적지 소켓 주소를 키로 비교하는 구현.
- [Go 1.27 Release Notes](https://go.dev/doc/go1.27#nethttppkgnethttp) — HTTP/1 응답 본문을 닫은 뒤에도 남은 데이터를 읽을 수 있게 된 조건.
- Go HTTP 전송 소스 [1.27.4](https://github.com/golang/go/blob/go1.27.4/src/net/http/transport.go) · [1.27.5](https://raw.githubusercontent.com/golang/go/go1.27.5/src/net/http/transport.go) — `tryDrain`의 전체 길이 조건과 `maybeDrainBody`의 시간·크기 제한.
- [Go 1.27.5 `net/http.Transport`](https://pkg.go.dev/net/http@go1.27.5#Transport) — 재사용 연결의 자동 재시도와 `GetBody`, 멱등성 키 표시.
