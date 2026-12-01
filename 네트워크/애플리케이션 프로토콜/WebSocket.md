---
category: "네트워크/애플리케이션 프로토콜"
tags: ["network", "websocket", "실시간통신", "stomp", "rfc6455"]
updated: 2026-12-01
---

# WebSocket

## 핵심 정의
WebSocket(RFC 6455)은 클라이언트와 서버가 한 전송 경로에서 서로 독립적으로 메시지를 보내는 전이중(full-duplex) 프로토콜이다. 예를 들어 채팅 연결을 연 뒤 서버는 새 메시지가 생기면 클라이언트의 추가 요청을 기다리지 않고 전달할 수 있다. 알림이나 협업 편집에도 이 방식이 쓰인다.

HTTP/1.1에서는 TCP 연결을 WebSocket으로 업그레이드한다. HTTP/2·HTTP/3에서는 양쪽이 지원을 확인한 뒤 해당 HTTP 스트림을 사용한다. 프록시를 통과한다면 어느 홉에서 어떤 방식으로 연결을 여는지 확인한다.

## 동작 원리 / 구조

### 핸드셰이크(handshake)

HTTP/1.1에서 클라이언트가 보내는 요청이다. 아래 키와 도메인은 헤더 값을 비교하기 위한 예시다.

```http
GET /chat HTTP/1.1
Host: server.example.com
Origin: https://example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

서버가 위 키로 계산한 응답은 다음과 같다. `101` 응답 뒤부터 양쪽은 WebSocket 메시지를 주고받는다.

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```
```mermaid
sequenceDiagram
    accTitle: HTTP/1.1 업그레이드 뒤 서버가 먼저 알림을 보내는 경우
    accDescr: 클라이언트가 채팅 경로의 업그레이드를 요청하고 서버가 101을 돌려준다. 그때부터 같은 TCP 연결에서 채팅 메시지와 서버 알림을 주고받으며 알림마다 새 HTTP 요청을 만들 필요가 없다.
    participant C as 클라이언트
    participant S as 서버
    C->>S: GET /chat, WebSocket 업그레이드 요청
    S-->>C: 101 Switching Protocols
    Note over C,S: 같은 TCP 연결에서 WebSocket 메시지 전송 시작
    C->>S: 채팅 메시지
    S-->>C: 서버 알림 (별도 요청 없이 전송)
```
- 클라이언트는 HTTP GET 요청에 `Host`, `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Version: 13`, `Sec-WebSocket-Key`(무작위 16바이트를 base64로 인코딩한 값)를 담아 보낸다. 브라우저 클라이언트는 `Origin`도 포함한다. 위 HTTP 블록의 키는 명세의 예제이며 실제 연결마다 새 무작위 값을 사용한다.
- 서버는 `Sec-WebSocket-Key`에 고정 GUID(`258EAFA5-E914-47DA-95CA-C5AB0DC85B11`)를 붙여 SHA-1 해시 후 base64 인코딩한 값을 `Sec-WebSocket-Accept`로 응답한다. 성공 응답에는 `101` 상태와 `Upgrade: websocket`, `Connection: Upgrade`가 필요하다. 클라이언트는 이 헤더들과 Accept 값을 검증하므로 상태 코드만 101이라고 연결이 성립하지 않는다.
프록시가 있다면 사용자 쪽과 백엔드 쪽 홉의 HTTP 버전이 다를 수 있다. 같은 `/chat`이 열릴 때 어느 홉의 응답을 관측하고 있는지 먼저 확인한다.

| 확인할 지점 | HTTP/1.1 | HTTP/2·HTTP/3 |
|---|---|---|
| 연결 요청 | `GET /chat`과 `Upgrade: websocket` | 서버의 확장 CONNECT 지원 광고 후 `:protocol = websocket`으로 CONNECT |
| 성공 응답 | `101`과 올바른 `Sec-WebSocket-Accept` | 성공 상태(예: `200`), Key/Accept 교환 생략 |
| 이후 데이터 경로 | 업그레이드된 TCP 연결 | 해당 CONNECT 스트림. 다른 스트림은 계속 HTTP에 사용 가능 |

### 프레임 구조
WebSocket은 핸드셰이크 이후 데이터를 프레임(frame) 단위로 주고받는다. 각 프레임은 FIN 비트, opcode(텍스트/바이너리/ping/pong/close 구분), 마스킹 여부, 페이로드 길이, 페이로드로 구성된다. 클라이언트→서버 프레임은 반드시 마스킹(masking)되어야 하며, 이는 프록시 캐시 오염 공격을 막기 위한 규정이다. ping/pong 프레임으로 연결 생존 여부를 확인(heartbeat)한다.

메시지 하나는 여러 프레임에 걸쳐 보낼 수 있다. 서버가 `CAT`을 아직 끝나지 않은 텍스트 프레임으로 보내고, Ping을 보낸 다음 `OK`를 마지막 연속 프레임으로 보내면 수신 애플리케이션은 완성된 메시지 `CATOK`를 받는다. Ping은 그 사이에 처리할 수 있으며 자체를 여러 프레임으로 나누지 않는다. 브라우저 JavaScript의 `message` 이벤트에는 Ping과 각 조각이 따로 올라오지 않는다.

배포로 떠나는 서버가 보낸 Close 프레임에 `1001`이 있으면, 그 프레임을 받은 클라이언트는 종료 이벤트에 `1001`을 표시한다. Close 프레임을 받기 전에 전송 연결이 끊기면 클라이언트가 `1006`으로 비정상 종료를 표시한다. `1006`은 Close 프레임에 넣을 수 없는 예약값이다. `1006`을 기록했다면 프록시와 서버의 연결 종료 로그를 대조해 끊긴 시점을 찾는다.

### Spring에서의 구현 계층
- **Raw WebSocket**: `WebSocketHandler`를 구현해 메시지·연결 이벤트를 처리. 와이어 프레임 파싱은 서버 구현이 담당.
- **STOMP(Simple Text Oriented Messaging Protocol)**: WebSocket 위에 얹는 서브 프로토콜로 `/topic`(발행-구독), `/queue`(1:1), `/app`(서버 라우팅) 같은 목적지(destination) 기반 메시징을 제공. `@EnableWebSocketMessageBroker` + `@MessageMapping`으로 구현.
- **SockJS**: WebSocket을 지원하지 않거나 프록시가 Upgrade 헤더를 제거하는 환경을 위한 폴백(long-polling 등). 현재는 대부분의 브라우저/모바일 클라이언트가 WebSocket을 기본 지원하므로, 특정 기업망 프록시 대응이 필요한 경우가 아니면 생략하는 추세다.

HTTP/2·HTTP/3에서 서버의 지원 여부를 알리는 설정은 `SETTINGS_ENABLE_CONNECT_PROTOCOL`이다. 어느 전송 방식을 쓰더라도 클라이언트 마스킹은 전송 내용을 숨겨 주지 않으므로 기밀성이 필요하면 `wss`를 사용한다. STOMP의 목적지 의미는 브로커와 Spring 설정에 따라 정한다.

## 실무 관점
- **가능하면 HTTP handshake에서 인증하고, STOMP CONNECT 인증을 쓴다면 미인증 연결의 시간·수를 제한한다.** `@MessageMapping` 레벨의 Spring Security 검증은 연결이 이미 열린 뒤에 동작하므로, 미인증 클라이언트가 연결을 붙잡고 자원을 소비할 수 있다. HTTP 업그레이드 요청 단계(`HandshakeInterceptor`)에서 토큰을 검증해 거부하거나, STOMP를 쓴다면 `ChannelInterceptor`로 `CONNECT` 프레임의 인증 헤더를 검사해 `accessor.setUser(...)`를 채워야 이후 메시지에서 `Principal`이 정상적으로 전파된다.
  ```java
  @Override
  public void configureClientInboundChannel(ChannelRegistration registration) {
      registration.interceptors(new ChannelInterceptor() {
          @Override
          public Message<?> preSend(Message<?> message, MessageChannel channel) {
              StompHeaderAccessor accessor =
                  MessageHeaderAccessor.getAccessor(message, StompHeaderAccessor.class);
              if (accessor != null && StompCommand.CONNECT.equals(accessor.getCommand())) {
                  // Authorization 헤더 검증 후 accessor.setUser(authentication) 설정
              }
              return message;
          }
      });
  }
  ```
- **서로 다른 서버에 붙은 구독자** — 구독자 A는 서버 1, B는 서버 2에 연결돼 있고 두 사람 모두 같은 방을 구독한다고 하자. 서버 1이 자기 메모리의 세션에만 전송하면 B는 메시지를 받지 못한다. sticky session은 재연결이나 SockJS의 후속 요청을 같은 서버로 보낼 때 쓰며, 두 서버에 메시지를 전달하는 기능은 따로 필요하다.

  Spring에서 외부 STOMP 브로커(RabbitMQ)를 쓰는 설정은 다음과 같다.

  ```java
  registry.enableStompBrokerRelay("/topic", "/queue")
          .setRelayHost("rabbitmq-host")
          .setRelayPort(61613);
  ```

  브로커가 각 서버의 구독자에게 메시지를 전달한다. Redis Pub/Sub으로 인스턴스 사이에 이벤트를 보내고 각 서버가 자기 세션에 전달하는 설계도 가능하다.
- **Origin 검증을 생략하면 CSWSH(Cross-Site WebSocket Hijacking)에 노출된다.** WebSocket 핸드셰이크는 fetch와 같은 CORS preflight/응답 허용 절차가 적용되지 않고 쿠키 정책이 허용하면 인증 쿠키가 전송되므로, 서버가 `Origin` 헤더를 검사하지 않으면 악성 사이트가 사용자의 인증된 세션으로 WebSocket 연결을 열 수 있다.
- **커넥션 수는 곧 자원이다.** 연결마다 파일 디스크립터와 메모리(버퍼, 세션 객체)를 점유하므로, 유휴 연결을 정리하는 idle timeout, ping/pong 기반 좀비 연결 감지, 클라이언트 재연결 시 지수 백오프(exponential backoff)를 반드시 설계해야 한다. 방치하면 파일 디스크립터 고갈로 신규 연결이 전부 실패하는 장애로 이어진다.
- 일부 기업 프록시/로드밸런서는 WebSocket Upgrade를 지원하지 않거나 유휴 연결을 짧은 타임아웃으로 강제 종료하므로, 배포 환경의 L7 로드밸런서/프록시 타임아웃 설정을 WebSocket keepalive 주기와 맞춰야 한다.

### 연결 뒤에도 인증 수명과 메시지 권한을 확인한다

핸드셰이크 인증 성공은 연결이 유지되는 동안의 모든 작업을 허용한다는 뜻이 아니다. 세션 만료·로그아웃·계정 정지 뒤에도 이미 열린 연결이 자동으로 닫힌다고 가정하지 않는다. 서버에서 인증 만료 시각을 연결과 함께 관리하고, 로그아웃이나 권한 회수 때 해당 사용자의 연결·구독을 찾을 수 있도록 한다. 다중 인스턴스에서는 연결이 있는 서버까지 회수 이벤트가 전달되는지 확인한다. 검증 주기는 서비스가 허용하는 권한 회수 지연에 맞추며, ping/pong 성공은 인증이 유효하다는 증거가 아니다.

각 메시지의 작업·대상 리소스에 대해 인가(authorization)를 수행한다. 연결 시 확인한 사용자 ID만 믿고 메시지의 계정 ID·채팅방 ID·STOMP 목적지를 그대로 사용하면 다른 사용자의 구독이나 작업이 허용될 수 있다. 구독 후 권한이 바뀌는 경우에는 이미 등록된 구독과 서버 푸시도 중단해야 한다. 만료·로그아웃 이후 기존 연결의 송신과 수신이 모두 차단되는지를 재접속 시험과 분리해 확인한다.

## 심화 Q&A

### Q. WebSocket은 왜 HTTP로 연결을 시작하는가?
HTTP 요청으로 시작하면 기존 웹 서비스의 주소와 포트, 인증 경로를 활용하기 쉽다. HTTP/1.1은 업그레이드가 성공한 뒤 연결 전체를 WebSocket에 사용한다. HTTP/2·3은 해당 스트림에서 WebSocket을 열어 같은 연결의 다른 스트림과 공존할 수 있다. 리버스 프록시가 앞뒤 구간을 따로 종단하면 각 홉이 어떤 방식으로 연결을 받아 전달하는지 확인한다.

### Q. WebSocket과 SSE(Server-Sent Events)의 차이는 무엇이고 언제 SSE를 선택하는가?
SSE는 HTTP의 `text/event-stream` 응답으로 서버가 클라이언트에 이벤트를 보낸다. 알림·피드·작업 진행률에 쓰고, 클라이언트 입력은 별도 요청으로 보낸다. 양방향 대화가 주된 기능이면 WebSocket이 적합하다.

`EventSource`는 재연결할 때 마지막 이벤트 ID가 있으면 `Last-Event-ID`에 넣는다. 빈 `id:`를 받으면 저장한 ID를 지워 다음 요청에서 헤더를 생략한다. `204 No Content`를 받으면 자동 재연결을 멈춘다.

누락된 이벤트를 다시 받으려면 서버가 ID 이후의 이벤트를 보관·전송해야 한다. 보관 기간을 지난 경우에는 전체 상태를 다시 조회하는 경로가 필요하다.

### Q. WebSocket과 롱폴링(long polling)의 근본적 차이는 무엇인가?
롱폴링은 여전히 매 응답마다 새 HTTP 요청-응답 사이클을 반복한다(서버가 데이터를 줄 때까지 연결을 붙잡고 있다가 응답 후 클라이언트가 즉시 재요청). WebSocket은 한 번 연결을 맺으면 그 연결 위에서 매번 HTTP 헤더를 보내지 않고 WebSocket 프레임 헤더와 함께 메시지를 주고받으므로, 메시지 빈도가 높을수록 오버헤드 차이가 커진다. 다만 롱폴링은 순수 HTTP이므로 인프라 호환성 문제가 거의 없다는 장점이 있다.

### Q. 다중 서버 인스턴스 환경에서 STOMP 메시지 브로커 릴레이를 쓰지 않고 sticky session만으로 확장하면 어떤 문제가 생기는가?
sticky session은 특정 클라이언트를 항상 같은 서버로 라우팅해 세션 문제는 피하지만, 서버 A에 연결된 클라이언트에게 서버 B에서 발생한 이벤트를 전달할 방법이 없다. 예를 들어 사용자 A(서버1 연결)가 보낸 채팅을 사용자 B(서버2 연결)에게 브로드캐스트해야 하는 경우, 인스턴스 간 메시지 전파 체계(RabbitMQ 릴레이, Redis Pub/Sub, Kafka 등)가 없으면 서버2에 연결된 클라이언트는 메시지를 받지 못한다. sticky session은 연결 재수립이나 SockJS 다중 HTTP 요청의 서버 고정 문제를, 메시지 브로커는 인스턴스 간 전파 문제를 해결하는 것으로 서로 대체재가 아니다.

### Q. 프론트엔드 개발 시 WebSocket 재연결 로직을 잘못 설계하면 어떤 장애 패턴이 나타나는가?
서버가 재시작한 순간 연결 1,000개가 함께 끊겼다고 하자. 모든 브라우저가 정확히 1초 뒤에 다시 연결하면 첫 재접속 1,000건도 같은 시각에 몰린다. 브라우저 `WebSocket`은 자동 재연결하지 않으므로 앱의 `close` 처리기에서 재시도 간격을 늘리고, 각 시도의 지연을 무작위로 분산한다.

연결 유지 확인도 계층별로 구분한다. 프로토콜 Ping/Pong은 브라우저가 처리하며 JavaScript `message` 이벤트로 전달되지 않는다. 앱 코드가 실제로 주문 알림을 처리할 수 있는지 확인하려면 별도 애플리케이션 메시지와 응답을 정의한다.

### Q. gRPC의 스트리밍 RPC와 WebSocket은 둘 다 지속 연결·양방향 통신을 지원하는데 언제 무엇을 선택하는가?
gRPC 스트리밍은 강타입 스키마(protobuf)와 서비스 간 RPC 의미론에 최적화돼 있어 내부 마이크로서비스 간 통신에 적합하고, WebSocket은 브라우저를 포함한 임의의 클라이언트와의 실시간 상호작용에 적합하다. 브라우저는 gRPC를 네이티브로 호출할 수 없어(gRPC-Web 프록시 필요) 웹 클라이언트 대상 실시간 기능은 WebSocket이 기본 선택지가 된다. 자세한 비교는 [[REST와 GraphQL과 gRPC 비교]] 참고.

## 관련 개념
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](../HTTP와%20HTTPS/HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [L4와 L7 로드밸런싱](../DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [Spring WebFlux와 리액티브 스트림](../../Spring/웹%20심화/Spring%20WebFlux와%20리액티브%20스트림.md)
- [gRPC](gRPC.md)

## 참고 자료

- [RFC 6455 WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html) — §4의 핸드셰이크, §5.3–5.5의 마스킹·메시지 분할·제어 프레임, §7.1.5·§7.4의 종료 코드.
- [RFC 8441: WebSockets over HTTP/2](https://www.rfc-editor.org/rfc/rfc8441.html) — extended CONNECT.
- [RFC 9220: WebSockets with HTTP/3](https://www.rfc-editor.org/rfc/rfc9220.html) — HTTP/3 extended CONNECT.
- [Spring Framework STOMP Token Authentication](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/authentication-token-based.html) — 7.0 계열 ChannelInterceptor 인증 순서.
- [Spring Framework WebSocket API](https://docs.spring.io/spring-framework/reference/web/websocket/server.html) — origin·handler 메시지 모델.
- [Spring Framework 외부 브로커](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/handle-broker-relay.html) — Spring의 외부 STOMP 브로커 릴레이.
- [성능·확장 안내](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/configuration-performance.html) — simple broker의 다중 인스턴스 한계·성능과 확장.
- [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html) — 연결 인증 수명·로그아웃 시 종료·메시지별 인가 설계.
- [WHATWG WebSockets](https://websockets.spec.whatwg.org/) — 브라우저 연결 종료 이벤트와 JavaScript에 노출되지 않는 Ping/Pong 제어 프레임.
- [WHATWG HTML §9.2](https://html.spec.whatwg.org/multipage/server-sent-events.html) — EventSource 재연결·`Last-Event-ID` 초기화 및 `204` 처리.
