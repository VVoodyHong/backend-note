# 네트워크

브라우저가 `https://api.example.com/orders`에 새 TCP 연결로 접속한다면 이름 조회, 연결, 상대 확인, HTTP 요청이 차례로 이어진다. 어느 단계까지 성공했는지 알면 읽을 범위를 줄일 수 있다.

| 관찰한 현상 | 먼저 확인할 곳 |
|---|---|
| 서버 주소를 얻지 못함 | [DNS 조회 과정](DNS와%20로드밸런싱/DNS%20조회%20과정.md) |
| 주소는 있지만 TCP 연결 실패 | [3-way handshake와 4-way handshake](네트워크%20기초/3-way%20handshake와%204-way%20handshake.md) |
| 데이터가 계속 오는데 누적 ACK가 같은 번호에 머묾 | [[TCP 신뢰성 보장 메커니즘#SACK (Selective Acknowledgment)\|누적 ACK와 SACK가 각각 확인한 바이트]] |
| 연결 후 인증서 검증 실패 | [TLS Handshake 과정](HTTP와%20HTTPS/TLS%20Handshake%20과정.md), [PKI와 인증서 체계](네트워크%20보안/PKI와%20인증서%20체계.md) |
| 응답은 성공인데 오래된 값 | [[HTTP 메서드와 상태 코드#조건부 조회와 조건부 쓰기는 결과가 다르다\|HTTP 재검증]], [[CDN 동작 원리#만료 후에도 이전 응답이 제공되는 경우\|CDN의 이전 사본]] |
| 주소 변경 후에도 옛 서버에 요청 | [[DNS 조회 과정#TTL과 캐시\|DNS 캐시 TTL]], [[HTTP Keep-Alive와 커넥션 풀링#연결 재사용 흐름\|기존 연결 재사용]] |

## 추천 읽기 순서

1. **연결과 전송** — [OSI 7계층과 TCP-IP 4계층](네트워크%20기초/OSI%207계층과%20TCP-IP%204계층.md) → [3-way handshake와 4-way handshake](네트워크%20기초/3-way%20handshake와%204-way%20handshake.md) → [TCP 신뢰성 보장 메커니즘](TCP와%20UDP/TCP%20신뢰성%20보장%20메커니즘.md) → [흐름 제어와 혼잡 제어](TCP와%20UDP/흐름%20제어와%20혼잡%20제어.md).
2. **웹 요청** — [HTTP 메서드와 상태 코드](HTTP와%20HTTPS/HTTP%20메서드와%20상태%20코드.md)에서 요청의 의미를, [TLS Handshake 과정](HTTP와%20HTTPS/TLS%20Handshake%20과정.md)에서 HTTPS 연결 수립을 읽는다. 한 요청의 손실이 다른 요청까지 늦추는지는 [[HTTP 1.1과 HTTP 2 HTTP 3 비교#HOL 블로킹의 위치 차이|스트림별 대기 위치]]를 본다.
3. **요청을 전달하는 장비** — 캐시 응답 위치는 [[CDN 동작 원리#요청 흐름과 캐시 계층|엣지와 오리진]], 백엔드 선택은 [L4와 L7 로드밸런싱](DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)과 [리버스 프록시](DNS와%20로드밸런싱/리버스%20프록시.md), 주소 변환과 허용 규칙은 [NAT와 방화벽 기초](네트워크%20운영/NAT와%20방화벽%20기초.md)에서 확인한다.
4. **API 통신 방식** — [REST와 GraphQL과 gRPC 비교](애플리케이션%20프로토콜/REST와%20GraphQL과%20gRPC%20비교.md)에서 출발해 원격 메서드와 메시지 계약은 [gRPC](애플리케이션%20프로토콜/gRPC.md), 열린 연결에서 양방향 메시지를 주고받는 방식은 [WebSocket](애플리케이션%20프로토콜/WebSocket.md)으로 이어간다.
5. **접속 주체 확인** — [PKI와 인증서 체계](네트워크%20보안/PKI와%20인증서%20체계.md) → [mTLS와 상호 인증](네트워크%20보안/mTLS와%20상호%20인증.md)에서 서로의 신원을 확인하는 과정을 본다. 원격 네트워크로 터널을 여는 범위는 [VPN 기초](네트워크%20보안/VPN%20기초.md)에서 비교한다.

## 네트워크 기초

- [OSI 7계층과 TCP-IP 4계층](네트워크%20기초/OSI%207계층과%20TCP-IP%204계층.md)
- [3-way handshake와 4-way handshake](네트워크%20기초/3-way%20handshake와%204-way%20handshake.md)

## HTTP와 HTTPS

- [HTTP 메서드와 상태 코드](HTTP와%20HTTPS/HTTP%20메서드와%20상태%20코드.md)
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](HTTP와%20HTTPS/HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [TLS Handshake 과정](HTTP와%20HTTPS/TLS%20Handshake%20과정.md)

## TCP와 UDP

- [TCP 신뢰성 보장 메커니즘](TCP와%20UDP/TCP%20신뢰성%20보장%20메커니즘.md)
- [흐름 제어와 혼잡 제어](TCP와%20UDP/흐름%20제어와%20혼잡%20제어.md)

## DNS와 로드밸런싱

- [DNS 조회 과정](DNS와%20로드밸런싱/DNS%20조회%20과정.md)
- [L4와 L7 로드밸런싱](DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [리버스 프록시](DNS와%20로드밸런싱/리버스%20프록시.md)

## 애플리케이션 프로토콜

- [WebSocket](애플리케이션%20프로토콜/WebSocket.md)
- [gRPC](애플리케이션%20프로토콜/gRPC.md)
- [REST와 GraphQL과 gRPC 비교](애플리케이션%20프로토콜/REST와%20GraphQL과%20gRPC%20비교.md)

## 네트워크 운영

- [CDN 동작 원리](네트워크%20운영/CDN%20동작%20원리.md)
- [HTTP Keep-Alive와 커넥션 풀링](네트워크%20운영/HTTP%20Keep-Alive와%20커넥션%20풀링.md)
- [NAT와 방화벽 기초](네트워크%20운영/NAT와%20방화벽%20기초.md)

## 네트워크 보안

- [PKI와 인증서 체계](네트워크%20보안/PKI와%20인증서%20체계.md)
- [mTLS와 상호 인증](네트워크%20보안/mTLS와%20상호%20인증.md)
- [VPN 기초](네트워크%20보안/VPN%20기초.md)

## 다른 분야와 연결

- OS의 통신 API: [소켓 프로그래밍 기초](../컴퓨터%20과학/네트워크%20프로그래밍%20기초/소켓%20프로그래밍%20기초.md), [I O 멀티플렉싱 select poll epoll](../컴퓨터%20과학/네트워크%20프로그래밍%20기초/I%20O%20멀티플렉싱%20select%20poll%20epoll.md)
- 프록시와 클라우드 구현: [Nginx 리버스 프록시 설정](../인프라와%20운영/운영%20심화/Nginx%20리버스%20프록시%20설정.md), [VPC 구조](../인프라와%20운영/클라우드/VPC%20구조.md), [서비스 메시](../인프라와%20운영/운영%20심화/서비스%20메시.md)
- Spring HTTP 클라이언트와 인증: [WebClient와 RestTemplate](../Spring/웹%20심화/WebClient와%20RestTemplate.md), [Security Filter Chain](../Spring/Spring%20Security/Security%20Filter%20Chain.md), [JWT 인증](../Spring/Spring%20Security/JWT%20인증.md)
- API 설계와 암호화: [RESTful API 설계 원칙](../시스템%20설계/API%20설계%20원칙/RESTful%20API%20설계%20원칙.md), [대칭키와 비대칭키 암호화](../보안/암호화%20기초/대칭키와%20비대칭키%20암호화.md)
