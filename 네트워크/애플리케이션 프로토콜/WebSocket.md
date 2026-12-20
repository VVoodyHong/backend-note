---
category: "네트워크/애플리케이션 프로토콜"
tags: ["network", "websocket", "실시간통신", "stomp", "rfc6455"]
aliases: ["RFC 6455", "웹소켓"]
updated: 2026-12-20
---

# WebSocket

## 핵심 정의
WebSocket(RFC 6455)은 클라이언트와 서버가 한 전송 경로에서 서로 독립적으로 메시지를 보내는 전이중(full-duplex) 프로토콜이다. 채팅 서버는 연결이 열린 뒤 클라이언트의 추가 요청을 기다리지 않고 새 메시지를 보낼 수 있다. 협업 편집처럼 양쪽이 모두 입력할 때도 유용하다. 서버에서 알림만 보낸다면 [[#Q. 알림을 보낼 때 WebSocket과 SSE 중 무엇을 고를까?|단방향 이벤트 전송(SSE)]]과 비교한다.

연결을 여는 방법은 HTTP 버전에 따라 다르다. 브라우저와 프록시, 프록시와 서버 사이에서 각각 [[#핸드셰이크(handshake)|연결 전체를 전환했는지 스트림 하나를 열었는지]] 확인한다.

## 동작 원리 / 구조

### 핸드셰이크(handshake)

브라우저에서 `https://server.example.com`의 페이지가 `wss://server.example.com/chat`으로 연결한다. TLS 연결 안에서 HTTP/1.1로 보낸 요청의 예다. `Sec-WebSocket-Key`는 명세의 예시로, 실제 클라이언트는 연결마다 새 무작위 16바이트를 Base64로 인코딩해 넣는다.

```http
GET /chat HTTP/1.1
Host: server.example.com
Origin: https://server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

서버는 요청의 `Sec-WebSocket-Key` 문자열 뒤에 고정 GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`을 붙인다. SHA-1 해시 결과를 Base64로 인코딩하면 다음 응답의 `Sec-WebSocket-Accept` 값이 된다.

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

클라이언트는 `101` 상태와 `Upgrade`, `Connection`, `Sec-WebSocket-Accept` 헤더를 확인한다. 검증을 마치면 같은 TCP 연결에서 서버도 먼저 메시지를 보낼 수 있다.

```mermaid
sequenceDiagram
    accTitle: HTTP/1.1 업그레이드 뒤 서버가 먼저 알림을 보내는 경우
    accDescr: 클라이언트가 채팅 경로의 업그레이드를 요청하고 서버가 101을 돌려준다. 같은 TCP 연결에서 서버가 별도 HTTP 요청 없이 먼저 알림을 보내고, 클라이언트가 채팅 메시지를 보낸다.
    participant C as 클라이언트
    participant S as 서버
    C->>S: GET /chat, WebSocket 업그레이드 요청
    S-->>C: 101 Switching Protocols
    Note over C,S: 같은 TCP 연결에서 WebSocket 메시지 전송 시작
    S-->>C: 서버 알림 (별도 요청 없이 전송)
    C->>S: 채팅 메시지
```

같은 `/chat`도 프록시 앞뒤의 HTTP 버전이 다르면 여는 방법이 달라진다. HTTP/2·HTTP/3에서는 서버가 `SETTINGS_ENABLE_CONNECT_PROTOCOL`로 확장 CONNECT 지원을 먼저 알린다. 클라이언트는 이때 `:protocol` 값을 `websocket`으로 지정한다.

| 단계 | HTTP/1.1 | HTTP/2·HTTP/3 |
|---|---|---|
| 요청 | `GET /chat`과 `Upgrade: websocket` | 확장 CONNECT |
| 성공 | `101`과 올바른 `Sec-WebSocket-Accept` | 2xx 응답. Key/Accept 교환 생략 |
| 전송 | 전환한 TCP 연결 | 해당 CONNECT 스트림 |

HTTP/2·HTTP/3에서는 같은 연결의 다른 스트림으로 HTTP 요청을 계속 보낼 수 있다. 프록시의 어느 구간에서 읽은 응답인지 확인한다.

### 프레임 구조
WebSocket 프레임은 헤더와 실제 전송할 데이터(페이로드)로 나뉜다. 헤더에는 메시지의 마지막 조각인지 표시하는 `FIN`, 데이터·제어 프레임의 종류를 나타내는 opcode, 마스킹 여부와 페이로드 길이 등이 들어간다.

클라이언트에서 서버로 보내는 프레임은 중간 프록시의 캐시 오염을 막기 위해 마스킹한다. 마스킹은 전송 내용을 숨겨 주지 않으므로 기밀성이 필요하면 `wss`를 사용한다.

메시지 하나는 여러 프레임에 걸쳐 보낼 수 있다. 로컬 `ws` 8.23.2 서버가 `CAT`과 `OK` 사이에 Ping을 넣고, Chrome 159의 Pong을 받은 뒤 `OK`를 보냈다.

```text
서버 → 브라우저  텍스트 CAT, FIN=0
서버 → 브라우저  Ping P1
서버 ← 브라우저  Pong P1
서버 → 브라우저  연속 OK, FIN=1
브라우저 JS      message 한 건: CATOK
```

WebSocket 데이터 프레임의 `FIN=1`은 **메시지 하나의 끝**을 표시한다. TCP의 FIN은 한 방향의 송신을 끝낸다. `CAT`과 `OK`를 각각 `FIN=1`인 텍스트 프레임으로 보내자 브라우저에서 `message`가 두 번 발생했다. [[TCP 신뢰성 보장 메커니즘#바이트 순서 보장과 메시지 경계|같은 두 문자열 앞에 길이를 각각 붙이는 예]]에서는 앱이 TCP 위에서 메시지 경계를 직접 정한다.

Ping은 데이터 메시지 중간에도 처리할 수 있는 단일 제어 프레임이다. 브라우저는 Pong을 보냈지만 JavaScript의 `message`에는 데이터 메시지만 전달했다.

조각 하나가 UTF-8 문자 중간에서 끝날 수도 있다. `ws` 8.23.2의 서버가 텍스트 프레임으로 `ED 95`를 보내고 연속 프레임으로 `9C`를 보내 메시지를 끝냈다. 같은 버전의 클라이언트에서 `message`는 **한 번** 발생했고 내용은 `한`이었다. UTF-8 유효성은 완성된 텍스트 메시지 전체에 적용된다. [[TCP 신뢰성 보장 메커니즘#한글 한 글자가 두 번에 걸쳐 도착한다면|TCP에서 각 조각을 곧바로 문자열로 바꾼 결과]]와 비교해 보자.

배포로 연결을 닫는 서버가 Close 프레임에 `1001`을 담으면 클라이언트의 종료 이벤트에 그 코드가 나타난다. [[#연결 종료와 업무 확인 메시지|코드를 생략한 경우와 Close 프레임을 받지 못한 경우]]에는 브라우저가 서로 다른 값을 보고한다.

### 보내기 호출과 서버 도착을 구분하기

Chrome 159.0.8154.58에서 로컬 `ws` 8.23.2 서버로 같은 4바이트 `ABCD`를 네 번 보내려 했다. 새 연결을 만들자마자, `open` 이벤트에서, `close()` 호출 직후, `close` 이벤트에서 차례로 `send()`를 실행했다.

첫 호출은 `InvalidStateError`를 던졌다. 각 호출 직후 `bufferedAmount`의 변화량과 서버 수신 기록을 대조했다.

| 호출 시 상태 | 변화량 | 서버 수신 |
|---|---:|---|
| `CONNECTING` | 0바이트 | 없음 |
| `OPEN` | +4바이트 | `ABCD` 한 건 |
| `CLOSING` | +4바이트 | 없음 |
| `CLOSED` | +4바이트 | 없음 |

종료가 시작된 뒤 호출은 예외 없이 끝났고 카운터도 늘었다. 서버가 받은 것은 연결이 열린 상태에서 보낸 한 건이다. 보내기 전에는 `readyState`가 `OPEN`인지 본다. 서버 수신까지 확인해야 한다면 [[#연결 종료와 업무 확인 메시지|앱의 확인 메시지]]를 따로 받는다.

### Spring에서의 구현 계층
같은 채팅에서 **어떤 경로로 연결하는가**와 **열린 연결에서 어떤 규칙으로 메시지를 주고받는가**를 나눠 본다.

- WebSocket 메시지를 직접 처리하려면 `WebSocketHandler`로 연결과 메시지 이벤트를 받는다. 프레임 파싱은 서버 구현이 담당한다. WebSocket을 지원하지 않는 경로에서는 SockJS의 롱폴링 같은 대체 전송을 검토한다.
- 목적지별 전송·구독이 필요하면 STOMP(Simple Text Oriented Messaging Protocol)를 쓸 수 있다. 아래 Spring 예에서 `/app/orders`는 클라이언트가 컨트롤러에 메시지를 보내는 목적지다. `/topic/orders`는 브로커가 발행한 메시지를 받기 위해 구독하는 목적지다.

Spring Framework 7.1.0의 내장 단순 브로커(simple broker)에 메시지 채널을 통해 세션 A·B의 연결과 구독을 등록했다. 두 세션은 `/queue/orders`와 `/topic/orders`를 함께 구독했다. 각 목적지에 메시지 한 건을 발행하자 두 경우 모두 A와 B에게 전달됐다. 외부 브로커에서는 그 제품의 목적지별 배달 규칙을 확인한다.

## 실무 관점

### STOMP 메시지를 보낼 때마다 인증 헤더가 필요할까?

HTTP 연결을 열 때 인증했다면 Spring은 그 요청의 사용자 정보를 WebSocket 세션에 연결한다. STOMP 연결 단계에서 토큰을 검증하는 방식도 있다. STOMP 1.2의 첫 프레임은 `CONNECT`와 `STOMP` 두 가지 명령을 지원한다.

다음 코드는 `WebSocketMessageBrokerConfigurer.configureClientInboundChannel`에 등록하는 `ChannelInterceptor`의 메서드다. 예제의 `authenticate`는 인증 정보가 없거나 검증에 실패하면 예외를 던지고, 성공하면 확인한 사용자를 반환하는 애플리케이션 함수다. Spring Security의 메시지 인가보다 이 인터셉터가 먼저 실행되도록 등록한다.

```java
@Override
public Message<?> preSend(Message<?> message, MessageChannel channel) {
    var headers = MessageHeaderAccessor.getAccessor(
        message, StompHeaderAccessor.class);
    if (headers == null) return message;

    var command = headers.getCommand();
    if (command == StompCommand.CONNECT || command == StompCommand.STOMP) {
        var token = headers.getFirstNativeHeader("Authorization");
        headers.setUser(authenticate(token));
    }
    return message;
}
```

Spring Framework 7.1.1에서 첫 프레임에만 시험용 헤더를 넣고 인증 함수가 `Mina`를 반환하게 했다. `CONNECT`와 `STOMP`로 각각 새 세션을 열자 같은 순서가 관찰됐다.

```text
첫 프레임 → 인증 1회 → CONNECTED
첫 SEND   → Principal은 Mina
다음 SEND → Principal은 Mina
```

두 `SEND` 모두 인증 헤더 없이 `/app/orders`로 보냈다. `@MessageMapping("/orders")` 메서드에서 두 번 다 사용자 `Mina`를 확인했다. `configureMessageBroker`에서 `setApplicationDestinationPrefixes("/app")`을 설정해 Spring이 `/app`을 떼고 메서드를 찾았다. 이 설정을 빼면 같은 메서드는 `/orders`로 보낼 때만 호출됐다.

같은 세션에서 사용자 정보가 이어지므로 [[#연결 뒤에도 인증 수명과 메시지 권한을 확인한다|세션 만료와 목적지별 권한]]은 따로 검사한다. STOMP 인증까지 기다린다면 미인증 연결의 수와 대기 시간도 제한한다.

요청의 `Origin`은 연결을 시작한 페이지의 출처다. Spring WebSocket은 기본적으로 같은 출처의 브라우저 요청만 허용한다. 인증 쿠키를 보내는 경우에도 서버가 허용할 출처를 확인한다. WebSocket 핸드셰이크에는 `fetch`와 같은 CORS 사전 요청이 없다. 출처 검사를 생략하면 다른 사이트에서 사용자의 인증된 세션으로 연결을 여는 CSWSH(Cross-Site WebSocket Hijacking) 위험이 있다.

### 같은 방의 구독자가 다른 서버에 연결됐다면

구독자 A는 서버 1, B는 서버 2에 연결돼 있다. 두 사람이 같은 방을 구독해도 서버 1의 메모리에 등록된 세션에만 전송하면 B는 받지 못한다. `configureMessageBroker`에 다음처럼 외부 STOMP 브로커로의 전달을 설정할 수 있다.

```java
registry.setApplicationDestinationPrefixes("/app");
registry.enableStompBrokerRelay("/topic", "/queue")
        .setRelayHost("rabbitmq-host")
        .setRelayPort(61613);
```

두 서버가 같은 RabbitMQ의 STOMP 플러그인에 연결해 `/topic`과 `/queue`의 구독·메시지를 중계한다. 위 코드는 목적지와 접속 주소만 보여 준다. `61613`은 기본 TCP 포트다. 실제 연결에는 브로커의 TLS 설정과 릴레이의 시스템·클라이언트용 인증 정보를 맞춘다.

Redis Pub/Sub으로 서버 간 이벤트를 보내고 각 서버가 자기 세션에 전달하는 설계도 가능하다.

### 열린 연결에서 서버 응답을 확인하는 법

유휴 연결도 소켓과 버퍼, 세션 메모리를 사용한다. 프록시가 유휴 연결을 정리하는 시간과 실제 응답을 확인하는 주기를 구분한다.

NGINX 1.30.8·1.30.9의 HTTP/1.1 Upgrade 경로에서 `proxy_read_timeout`을 400ms로 설정했다. 로컬 ws 8.23.2로 양쪽을 관찰했다. 데이터가 있는 경우 100ms 간격으로 보냈다.

| 보내는 데이터 | 상대편에서 확인한 것 | 프록시를 지난 연결 |
| --- | --- | --- |
| 양쪽 모두 없음 | 수신 없음 | 약 400ms에 종료 · 클라이언트 1006 |
| 클라이언트만 `hb` 텍스트 송신 | 서버가 읽고 응답하지 않음 | 1.2초 뒤에도 열림 |
| 서버가 Ping 송신 | 클라이언트가 Pong 응답 | 1.2초 뒤에도 열림 |
| 클라이언트가 Ping 송신 | 서버가 Pong 응답 | 1.2초 뒤에도 열림 |

클라이언트가 텍스트만 보내도 연결은 유지됐다. 송신을 멈추자 프록시 타임아웃으로 종료됐다. 이 Upgrade 경로에서는 양쪽 이벤트가 같은 릴레이 함수를 거쳐 업스트림 읽기 타이머를 다시 예약할 수 있다. [[리버스 프록시#바이트가 올 때마다 읽기 제한이 새로 시작될까?|타이머가 갱신되는 조건]]과 **서버가 응답하는지**를 구분한다.

브라우저의 JavaScript WebSocket API에는 Ping·Pong 제어 프레임이 노출되지 않는다. 서버 쪽에서는 Ping에 대한 Pong을 확인할 수 있고, 브라우저 코드가 직접 확인해야 하면 앱 메시지에 대한 응답과 마감 시간을 따로 정한다.

### 연결 뒤에도 인증 수명과 메시지 권한을 확인한다

- **연결** — 서버에서 인증 만료 시각과 사용자를 세션에 연결한다. 로그아웃이나 계정 정지 때 해당 사용자가 연결된 서버에 회수 이벤트가 도착해야 한다. Ping/Pong이 성공해도 사용자 인증은 만료될 수 있다.
- **송신** — 사용자에게 각 메시지의 작업·대상 리소스에 대한 권한이 있는지 확인한다. 클라이언트가 보낸 계정 ID나 채팅방 ID, STOMP 목적지만으로 권한을 판단하지 않는다.
- **수신** — 채팅방을 떠난 사용자에게는 이미 등록된 구독을 통한 서버 푸시도 중단한다. 권한 회수 뒤 기존 연결로 메시지를 주고받을 수 없는지와 새로 접속할 수 있는지를 각각 확인한다.

### 연결 종료와 업무 확인 메시지

브라우저에서 주문 42의 상태 변경을 한 번 요청했다. 여기서 `ACK order-42`는 주문 서버가 보내는 **앱의 확인 메시지**다. Chrome 159.0.8154.112와 Node의 `ws` 8.23.2에서 서버가 메시지를 읽은 뒤 보내는 응답과 연결 종료 방식만 바꿨다.

| 서버가 한 일 | 업무 확인 | 코드 · `wasClean` |
|---|---|---|
| `ACK order-42` 뒤 `close(1000)` | 받음 | `1000` · `true` |
| `close(1000)` | 없음 | `1000` · `true` |
| `close()`로 코드 생략 | 없음 | `1005` · `true` |
| 종료 프레임 없이 연결 중단 | 없음 | `1006` · `false` |

서버는 네 번 모두 주문 42 메시지를 읽었다. `wasClean`은 연결의 정상 종료 여부만 알려 준다. 업무 확인을 못 받았다면 주문 상태를 조회한다. 다시 보내도 되는지는 [[멱등성 키 설계#어느 구간의 응답을 잃었을까?|어느 구간의 응답을 잃었는지]]와 같은 작업 키를 지원하는지에 달려 있다.

`1005`는 Close 프레임에 코드가 없었다는 뜻이고 `1006`은 Close 프레임을 받지 못했다는 뜻이다. 둘 다 프레임에 넣을 수 없는 예약값이다. `1006`이라면 프록시와 서버의 종료 로그를 대조해 연결이 끊긴 시점을 찾는다.

#### HTTP 연결을 닫은 뒤에도 남는 WebSocket

Node.js 26.5.0과 `ws` 8.23.2에서 일반 HTTP 요청 하나를 응답 대기 상태로 두고, 같은 서버에 WebSocket 연결도 열었다. 서버에 `server.close()`를 요청한 뒤 `closeAllConnections()`를 호출했다.

```text
HTTP 요청       ECONNRESET
WebSocket      order-42 왕복
종료 콜백       아직 대기 중
```

서버가 WebSocket에 종료 코드 `1001`을 보내고 연결을 닫은 뒤에야 `server.close()`의 콜백이 실행됐다. 배포 중에는 일반 HTTP 연결과 업그레이드된 연결의 종료를 각각 확인한다.

## 심화 Q&A

### Q. WebSocket은 왜 HTTP로 연결을 시작하는가?
기존 웹 서비스의 주소·포트와 인증 경로를 활용할 수 있다. HTTP/1.1의 101 이후에는 그 연결로 WebSocket 메시지를 주고받는다. HTTP/2·3은 한 스트림만 쓰므로 다른 스트림에서는 HTTP 요청도 보낼 수 있다.

### Q. 알림을 보낼 때 WebSocket과 SSE 중 무엇을 고를까?
서버가 알림·피드·작업 진행률을 보내고 클라이언트의 입력은 별도 요청으로 받아도 되면 SSE(Server-Sent Events)를 쓸 수 있다. SSE는 HTTP의 `text/event-stream` 응답으로 이벤트를 보낸다. 같은 연결에서 양쪽이 수시로 대화하는 서비스에는 WebSocket이 적합하다.

SSE의 `: keep-alive`는 브라우저가 건너뛰는 주석 줄이다. WebSocket의 Ping/Pong은 프로토콜의 제어 프레임이다. 서버에서 이벤트를 쓴 뒤에도 브라우저까지 늦게 도착하면 [[HTTP 호출 타임아웃과 재시도 예산#서버가 쓴 시각과 클라이언트가 읽은 시각|각 구간의 이벤트 수신 시각]]과 [[Nginx 리버스 프록시 설정#Q. 응답 버퍼링을 끄면 누가 더 기다릴까?|프록시의 버퍼링 설정별 첫 수신 시각]]을 비교한다.

#### 마지막 이벤트의 빈 줄이 오기 전에 연결이 끊긴다면

SSE의 `EventSource`는 재연결할 때 마지막 이벤트 ID가 있으면 `Last-Event-ID`에 넣는다. Chrome 159.0.8154.112의 `/stream` 첫 응답에서 아래 줄까지 보낸 뒤 연결을 닫았다. 마지막 `data` 줄은 줄바꿈 한 번으로 끝나며 그 뒤에 빈 줄이 없다.

```text
: keep-alive
id: 41
data: READY

id: 42
data: PENDING
```

| 서버가 보낸 응답 | 브라우저가 전달한 이벤트 | 다음 요청 |
|---|---|---|
| 위의 첫 응답 | `READY` 한 건 | `Last-Event-ID: 41` |
| 내용 없이 빈 `id:`와 빈 줄 | 없음. 저장한 ID를 지움 | 헤더 없이 연결 |
| `204 No Content` | 없음 | 재연결 종료 |

서버에서 42번의 바이트를 보낸 상태라도 마지막 빈 줄까지 도착해야 브라우저 이벤트가 완성된다. 누락된 이벤트를 복구하려면 서버가 재연결 헤더의 ID 이후부터 다시 보낼 수 있어야 한다. 보관 기간을 지난 경우에는 전체 상태를 다시 조회하는 경로가 필요하다.

### Q. WebSocket과 롱폴링(long polling)의 근본적 차이는 무엇인가?
롱폴링은 서버가 데이터가 생길 때까지 HTTP 응답을 보류하고, 응답을 받은 클라이언트가 다음 요청을 보낸다. [[HTTP Keep-Alive와 커넥션 풀링#HTTP/1.1 연결을 풀에 반환할 수 있는 조건|기존 연결을 재사용]]해도 HTTP 요청은 매번 새로 보낸다. WebSocket은 처음에 연결을 열고 이후 같은 연결에서 양방향으로 메시지를 보낼 수 있다.

### Q. 스티키 세션만으로 서버가 다른 채팅 참여자에게도 전달되는가?
서버 1이 받은 메시지를 서버 2의 B에게 보내려면 [[#같은 방의 구독자가 다른 서버에 연결됐다면|서버 간 전달 경로]]가 따로 필요하다. 스티키 세션은 B의 SockJS 후속 요청을 같은 서버로 보낼 때 쓴다. 재접속할 때는 [[수평 확장과 무상태성#Q. 세션만 공유해도 끊긴 게임을 이어 갈 수 있을까?|로그인한 사람과 방의 진행 상태]]도 각각 복구한다.

### Q. 서버 재시작 직후 WebSocket 재접속이 한꺼번에 몰리는 이유는?
재접속을 시도하는 시점은 앱이 정한다. 브라우저 `WebSocket`은 자동으로 재연결하지 않는다. 서버 재시작으로 끊긴 연결 1,000개를 모두 정확히 1초 뒤에 복구하려 하면 첫 재접속 1,000건이 한꺼번에 몰린다. 앱의 `close` 처리기에서 재시도 간격을 늘리고 각 시도의 지연을 무작위로 분산한다.

#### STOMP의 수신 간격과 연결 종료 시각

불필요한 재접속이 반복된다면 WebSocket Pong과 STOMP `heart-beat`를 구분한다. STOMP 헤더의 두 숫자는 각각 **자신이 보낼 수 있는 최소 간격**과 **상대에게 받고 싶은 간격**이다. 단위는 밀리초다.

```text
CONNECT
heart-beat:10000,10000

CONNECTED
heart-beat:0,20000
```

- **클라이언트 → 서버** — 클라이언트의 송신 값 10초와 서버의 수신 값 20초 중 큰 값인 20초로 정한다. 그 안에 보낼 데이터가 없으면 줄바꿈을 보낸다.
- **서버 → 클라이언트** — 서버의 송신 값이 0이라 이 방향의 heartbeat를 협상하지 않는다.

**수신 간격이 곧 연결을 끊는 시각일까?** Spring Framework 7.1.1의 `DefaultStompSession`에서 서버의 송신 값만 바꿨다. 클라이언트는 10초마다 받기를 원한다. 이때 서버가 제시한 간격과 클라이언트가 등록한 읽기 정지 감지 시간을 비교했다.

| 서버 송신 값(ms) | 협상한 간격 | 감지 시간 |
|---:|---:|---:|
| 0 | 없음 | 등록 안 함 |
| 5,000 | 10초 | 30초 |
| 15,000 | 15초 | 45초 |

이 구현은 수신 방향의 협상값에 3을 곱해 감지 시간을 정했다. 3배는 이 클라이언트가 둔 여유다. STOMP의 협상 규칙과 실제로 연결을 끊기까지의 시간을 구분한다.

### Q. 양방향 통신에 WebSocket과 gRPC 스트리밍 중 무엇을 쓸까?
브라우저에서 채팅처럼 양쪽이 수시로 메시지를 보내면 WebSocket으로 연결하고 메시지 형식과 확인 응답을 정한다. 서비스끼리 요청·응답 타입과 호출 기한을 공유하려면 [[gRPC#4가지 통신 방식|양방향 스트리밍 RPC]]를 검토한다. 브라우저를 지원할 때는 [[gRPC#Q. 브라우저는 gRPC-Web에서 마지막 호출 상태를 어떻게 읽는가?|gRPC-Web의 전송 방식]]과 필요한 스트리밍 기능이 맞는지 확인한다.

## 관련 개념
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](../HTTP와%20HTTPS/HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [L4와 L7 로드밸런싱](../DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [Redis Pub-Sub와 Streams](../../캐시/Redis/Redis%20Pub-Sub와%20Streams.md) — 채팅 서버가 Redis에 다시 연결하면 구독이 끊긴 동안의 메시지도 받을 수 있을까?
- [gRPC](gRPC.md)

## 참고 자료

### 연결 수립과 프레임

- [RFC 6455 WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html) — §1.2의 독립적인 양방향 전송, §4의 핸드셰이크, §5.3–5.6의 마스킹·메시지 분할·제어 프레임·텍스트의 UTF-8 유효성, §7.1.5·§7.4의 종료 코드.
- [RFC 8441: WebSockets over HTTP/2](https://www.rfc-editor.org/rfc/rfc8441.html) — §4–5의 확장 CONNECT와 HTTP/2 스트림에서의 연결 수립.
- [RFC 9220: WebSockets with HTTP/3](https://www.rfc-editor.org/rfc/rfc9220.html) — §3에서 HTTP/3에 적용한 확장 CONNECT.
- [WHATWG WebSockets](https://websockets.spec.whatwg.org/) — 브라우저 연결 종료 이벤트와 JavaScript에 노출되지 않는 Ping/Pong 제어 프레임. [send](https://websockets.spec.whatwg.org/#dom-websocket-send)와 [bufferedAmount](https://websockets.spec.whatwg.org/#dom-websocket-bufferedamount)는 브라우저의 전송 조건과 버퍼 카운터를 정의한다.

### Spring 인증과 구독 전달

- [Spring Framework WebSocket API](https://docs.spring.io/spring-framework/reference/web/websocket/server.html) — 서버의 핸들러 등록과 요청 출처(`Origin`) 제한.
- [Spring Framework Enable STOMP](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/enable.html) — 컨트롤러와 브로커로 나뉘는 경로, 7.1.0 예에서 쓴 단순 브로커의 목적지 접두사.
- [Spring Framework STOMP Token Authentication](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/authentication-token-based.html) — 인증용 `ChannelInterceptor` 등록 순서와 세션 내 사용자 전파.
- [Spring Framework 7.1.1 StompSubProtocolHandler](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-websocket/src/main/java/org/springframework/web/socket/messaging/StompSubProtocolHandler.java#L288-L307) — `CONNECT`와 `STOMP` 처리, 세션에 연결하는 사용자 정보.
- [Spring STOMP 확장](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/configuration-performance.html) — 서버 여러 대에 걸쳐 메시지를 전달할 때 단순 브로커가 갖는 한계.
- [Spring Framework 외부 브로커](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/handle-broker-relay.html) · [릴레이 연결](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/handle-broker-relay-configure.html) — 목적지 접두사와 외부 브로커에 대한 시스템·클라이언트 연결.
- [RabbitMQ STOMP Plugin](https://www.rabbitmq.com/docs/stomp) — STOMP 수신 포트와 TLS 설정.

### 연결 유지와 종료

- [NGINX WebSocket 프록시](https://nginx.org/en/docs/http/websocket.html) · [NGINX 1.30.8 Upgrade 릴레이](https://github.com/nginx/nginx/blob/release-1.30.8/src/http/ngx_http_upstream.c#L3655-L3875) · [1.30.9 릴레이](https://raw.githubusercontent.com/nginx/nginx/release-1.30.9/src/http/ngx_http_upstream.c) — Ping을 이용한 연결 유지, `ngx_http_upstream_process_upgraded`의 양방향 이벤트와 타이머 처리.
- [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) — 연결 인증 수명·로그아웃 시 종료·메시지별 인가 설계.
- [Node.js HTTP 서버 종료](https://nodejs.org/api/http.html#servercloseallconnections) — `closeAllConnections()`가 닫는 연결과 WebSocket 등 업그레이드된 연결의 범위.
- [ws 8.23.2 연결 종료](https://github.com/websockets/ws/blob/8.23.2/doc/ws.md#websocketclosecode-reason) — 서버 종료 핸드셰이크와 연결 강제 종료 API.
- [WHATWG HTML §9.2](https://html.spec.whatwg.org/multipage/server-sent-events.html) — EventSource 재연결·`Last-Event-ID` 초기화 및 `204` 처리.
- [STOMP 1.2 §Heart-beating](https://stomp.github.io/stomp-specification-1.2.html#Heart-beating) — `CONNECT`·`CONNECTED`의 방향별 간격 협상과 유휴 시 줄바꿈 전송.
- [Spring 7.1.1 DefaultStompSession](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-messaging/src/main/java/org/springframework/messaging/simp/stomp/DefaultStompSession.java) — `initHeartbeatTasks()`가 읽기·쓰기 정지 감지 간격을 정하는 방식과 쓰기 시점의 줄바꿈.
