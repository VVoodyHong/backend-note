---
category: "네트워크/네트워크 기초"
tags: ["network", "osi", "tcp-ip", "프로토콜"]
aliases: ["OSI 모델", "TCP/IP 모델", "Open Systems Interconnection"]
updated: 2026-12-20
---

# OSI 7계층과 TCP-IP 4계층

## 핵심 정의
OSI(Open Systems Interconnection) 7계층은 네트워크 통신을 물리 계층부터 응용 계층까지 일곱 단계로 나눈 참조 모델(reference model)이다. ISO/IEC 7498-1과 ITU-T X.200으로 표준화했으며, 각 계층은 위 계층에 서비스를 제공한다. 장애가 물리 연결, 주소와 라우팅, 애플리케이션 중 어디에 있는지 좁힐 때 이 구분을 쓴다.

TCP/IP 4계층은 인터넷 프로토콜을 네트워크 인터페이스(링크), 인터넷, 전송, 응용으로 묶어 설명한다. 아래 HTTPS 예제에서는 각 계층이 앞 단계의 데이터에 어떤 정보를 덧붙이는지 본다.

## 동작 원리 / 구조

### 계층 대응표

이 표는 웹 요청에서 비슷한 역할을 찾는 예다. RFC 1122 §1.1.3은 인터넷의 응용 계층이 주로 OSI의 응용·표현 기능을 함께 맡는다고 설명한다. [[#Q. TCP 연결이 바뀌면 서버가 이전 조회를 잊을까?|대화 상태를 유지하는 위치]]는 사용하는 프로토콜과 앱에 따라 달라진다.

| OSI 계층 | 이 계층이 다루는 것과 예 | TCP/IP 계층 |
|---|---|---|
| 7 응용 | 요청과 응답의 의미. HTTP·DNS | 응용 |
| 6 표현 | 데이터 표현과 인코딩. JPEG·ASCII | 응용 |
| 5 세션 | 대화 상태의 수립·유지·종료 | 이 예에서는 응용 |
| 4 전송 | 종단 사이의 데이터 전달. TCP·UDP | 전송 |
| 3 네트워크 | IP 주소와 다음 홉. IP·라우터 | 인터넷 |
| 2 데이터링크 | 같은 링크의 프레임과 MAC 주소. Ethernet | 네트워크 인터페이스 |
| 1 물리 | 케이블 등의 매체에서 비트 신호 전송 | 네트워크 인터페이스 |

네트워크 카드(NIC)는 물리 신호와 링크 프레임을 함께 다룬다. 장비나 프로토콜 하나가 여러 계층의 역할을 맡을 수 있다.

TCP는 순서 있는 바이트 스트림과 흐름 제어를 제공한다. UDP는 데이터그램을 전달하며 순서나 전달 성공을 보장하지 않는다. 아래 HTTPS 예제는 TCP 위에 TLS를 올린 경우다. [[HTTP 1.1과 HTTP 2 HTTP 3 비교|HTTP/3]]에서는 UDP 위에서 동작하는 QUIC이 스트림 전달을 맡는다.

### 데이터 캡슐화(encapsulation) 흐름

보내는 쪽에서 각 계층이 위 계층의 데이터를 받아 자기 계층에 필요한 정보로 감싸는 과정을 **캡슐화**(encapsulation)라고 한다.

클라이언트가 Ethernet으로 HTTPS 요청을 보낸다. TCP는 암호화한 요청이 담긴 TLS 레코드의 바이트를 세그먼트(segment) 단위로 나눠 보낸다. 세그먼트 하나에는 레코드의 일부나 여러 레코드의 바이트가 들어갈 수 있다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 23
---
flowchart TB
    accTitle: HTTPS 요청이 Ethernet 프레임에 담기는 순서
    accDescr: TLS 레코드 바이트에 TCP 헤더를 더해 세그먼트를 만들고, IPv4 헤더로 감싸 패킷을 만든다. Ethernet 헤더와 트레일러가 붙으면 프레임이 되고 물리 링크로 비트를 보낸다.
    A["암호화한 HTTP 요청<br/>TLS 레코드 바이트"] -->|TCP 헤더| B["TCP 세그먼트"]
    B -->|IPv4 헤더| C["IPv4 패킷"]
    C -->|헤더 · 트레일러| D["Ethernet 프레임<br/>물리 링크로 비트 전달"]
```

클라이언트와 서버 사이에 라우터가 한 대 있다. 라우터에서 **어느 목적지 주소가 바뀔까?** 두 링크 모두 Ethernet이다. 목적지 MAC 주소는 **지금 이 링크에서 프레임을 받을 장비**를 가리킨다. 주소를 바꾸는 NAT나 연결을 따로 맺는 프록시는 없다.

| 관측 위치 | Ethernet 목적지 | IP 목적지 | TCP 목적지 포트 |
|---|---|---|---:|
| 클라이언트 → 라우터 | 같은 링크에 있는 라우터의 MAC | 서버 IP | 443 |
| 라우터 → 서버 | 다음 링크에 있는 서버의 MAC | 같은 서버 IP | 443 |

라우터는 다음 링크에 맞는 프레임을 새로 만들고 IPv4 TTL을 줄인다(예: 64 → 63). 이 TTL은 패킷을 계속 전달할 수 있는 범위에 관여한다. 도메인 주소를 몇 초 동안 재사용할지는 [[DNS 조회 과정#TTL과 캐시|DNS 레코드의 TTL]]이 정한다. 이 예에서 IP 목적지와 TCP 포트는 그대로다. 프록시가 연결을 종단하거나 NAT가 주소를 변환하는 경로에서는 관측 결과가 달라진다.

전송 프로토콜로 UDP를 쓸 때는 응용 데이터에 UDP 헤더를 붙여 데이터그램을 만든다.

### 자바 애플리케이션 관점 예시

Java 25에서 `connect()`로 로컬 TCP 연결을 열고 `CAT`을 쓴 뒤 `shutdownOutput()`으로 송신 방향만 닫았다. 서버는 세 바이트를 읽고 입력의 끝(EOF)을 확인한 뒤에도 응답을 보류했다. 클라이언트는 `setSoTimeout(100)`을 설정해 첫 읽기에서 100ms 뒤 시간 초과를 받았다.

아래 두 값은 클라이언트 `Socket`의 `isConnected()`와 `isClosed()`다.

| 클라이언트에서 본 시점 | 연결된 적 있음 | 닫힘 |
|---|---|---|
| 연결 전 | 거짓 | 거짓 |
| 연결 수립 직후 | 참 | 거짓 |
| 첫 읽기 100ms 시간 초과 | 참 | 거짓 |
| 두 번째 읽기에서 문자 `3` 수신 | 참 | 거짓 |
| `close()` 이후 | 참 | 참 |

첫 읽기에서 `SocketTimeoutException`이 발생했어도 이 소켓은 열려 있었다. 서버가 응답을 쓰자 두 번째 읽기로 한 바이트를 받았다. 반면 `close()` 뒤에는 `isConnected()`가 여전히 `true`여도 입력 스트림을 다시 얻으려 하자 `SocketException`이 발생했다. `isConnected()`는 과거의 연결 성공을 알려 준다.

`available()`이 0이면 **응답이 끝났을까?** 같은 요청에서 서버가 ASCII 문자 `3`을 보낸 뒤 송신 방향을 닫게 했다. 인자 없는 `read()`는 바이트를 정수로 돌려주므로 이 문자를 읽으면 `51`이 나온다. JDK 25와 27에서 아래 두 시점 모두 `isConnected()`는 참, `isClosed()`는 거짓이었다.

| 클라이언트의 관찰 시점 | `available()` | 다음 `read()` |
|---|---:|---|
| 첫 읽기 시간 초과 직후 | 0 | `51` (문자 `3`) |
| `3`과 EOF를 읽은 뒤 | 0 | 다시 `-1` |

`available()`은 기다리지 않고 읽을 수 있는 바이트 수의 추정값이다. **지금 읽을 데이터가 없음**과 **상대의 송신이 끝남**을 이 값만으로 구별할 수 없다. 여기서는 서버가 이미 EOF를 읽고 응답을 미뤘다. [[3-way handshake와 4-way handshake#`flush()`까지 했는데 양쪽이 기다린다면|서버가 아직 EOF를 기다리는 경우]]에도 클라이언트의 첫 읽기는 같은 100ms 뒤 시간 초과가 됐다.

## 실무 관점
- 작은 `ping`의 성공은 그 ICMP 요청과 응답이 오갔다는 뜻이다. 실제 서비스가 쓰는 주소 계열·목적지·프로토콜로 확인한다.
- 큰 요청에서만 실패한다면 응답부터 구분한다. 413을 받으면 [[리버스 프록시#업로드를 거부한 곳이 프록시일까, 앱일까?|프록시와 앱 중 어디서 본문 크기를 제한했는지]] 확인한다. TCP 연결은 열리는데 전송이 멈추면 [[#Q. VXLAN을 쓰면 MTU가 얼마나 줄어들까?|패킷을 조각내지 않고 보낼 수 있는 최대 크기(경로 MTU)]]도 확인한다.
- 연결 수만 비슷한데 한 서버가 대부분의 요청을 처리한다면 [[L4와 L7 로드밸런싱#둘 다 라운드로빈이면 요청 수도 비슷해질까?|연결마다 고른 대상과 요청마다 고른 대상]]을 비교한다.
- 패킷을 어디서 관찰했는지 확인한다. 위 라우터의 앞뒤에서 Ethernet 목적지는 달랐다. TLS로 보호한 HTTP 경로는 요청을 해석하는 프록시나 앱의 로그에서 확인한다.

## 심화 Q&A

### Q. 응답이 늦을 때 계층을 나누면 어디까지 확인할 수 있는가?
[[#자바 애플리케이션 관점 예시|첫 읽기에서 시간이 초과된 예]]에서는 서버가 `CAT`을 읽었다. 연결 수립과 요청 방향의 전달은 상대 앱까지 확인됐다. 이제 서버가 언제 응답을 쓰기 시작했는지, 그 바이트가 클라이언트까지 도착했는지, 어떤 읽기 제한이 먼저 끝났는지를 확인한다.

### Q. TCP 연결이 바뀌면 서버가 이전 조회를 잊을까?
서버가 쿠키의 세션 ID로 이전 기록을 찾으면 새 연결에서도 대화를 이어 갈 수 있다. 응답 본문을 어떤 형식으로 읽을지는 `Content-Type`으로 알 수 있다.

로컬 HTTP/1.1 서버가 세션마다 주문 42의 조회 횟수를 센다. 요청마다 TCP 연결을 새로 열었다. 세 응답의 헤더는 모두 `Content-Type: application/json`이었다.

| 요청 | 서버가 찾은 기록 | 본문의 `views` |
|---|---|---:|
| 첫 조회 | 새 세션 생성 | 1 |
| 첫 응답에서 받은 쿠키를 보냄 | 같은 세션 | 2 |
| 쿠키 없이 다시 조회 | 새 세션 생성 | 1 |

**대화 상태**는 [[세션 기반 인증과 토큰 기반 인증 비교#주문 조회에서 서버는 무엇을 확인하는가?|세션 ID로 찾은 서버 기록]]에 있고, **표현 형식**은 세 번 모두 JSON이다. 이 예에서는 앱이 두 역할을 모두 맡았다.

### Q. 같은 IP와 포트로 들어온 요청을 경로별로 나누려면?
같은 IP와 포트로 들어온 `/orders`와 `/images`를 서로 다른 서비스로 보내야 한다면 HTTP 경로를 읽는 L7 장비가 필요하다. 하나의 TCP 연결을 특정 백엔드에 전달하면 충분하다면 L4에서도 처리할 수 있다.

L7에서 HTTPS 요청 경로를 읽으려면 해당 구간의 TLS를 종단해야 한다. [[L4와 L7 로드밸런싱#요청 흐름 비교|한 연결에서 경로만 바꾼 예]]처럼 실제 요청별 목적지를 확인한다.

### Q. 스위치와 라우터는 어떤 헤더로 다음 경로를 고르는가?
일반적인 L2 스위치는 MAC 주소와 VLAN으로 전달할 포트를 고른다. 라우터는 목적지 IP로 다음 홉을 찾고 그 링크의 프레임을 새로 만든다. 위 예제에서 **Ethernet 목적지만 바뀌고 IP 목적지는 같았던** 이유다.

장비에 따라 접근 제어 목록(ACL)이나 서비스 품질(QoS) 정책을 적용하려고 IP 주소나 포트까지 읽는다. L3 스위치가 라우팅을 맡기도 한다.

같은 비용의 다음 홉이 여러 개라면 ECMP(Equal-Cost Multipath)에서 TCP·UDP 포트를 포함한 흐름 해시로 그중 하나를 고를 수 있다. 이 경우에는 포트를 읽어 경로를 고른다. [[NAT와 방화벽 기초|포트 주소 변환]]을 수행하는 장비라면 패킷의 주소나 포트 값도 바꾼다.

### Q. VXLAN을 쓰면 MTU가 얼마나 줄어들까?
컨테이너 오버레이에서 VXLAN은 안쪽 Ethernet 프레임을 바깥 IP·UDP·VXLAN 헤더로 감싼다. 바깥 링크가 **IP 패킷 1,500바이트**까지 허용한다고 하자. IP 옵션·확장 헤더와 VLAN 태그가 없을 때 안쪽 IP 패킷의 최대 크기를 계산해 보자.

```text
공통 30B  UDP 8 + VXLAN 8 + L2 14
IPv4      1500 − 20 − 30 = 1450B
IPv6      1500 − 40 − 30 = 1430B
```

`L2 14`는 안쪽 Ethernet 헤더의 크기다. **바깥 IP MTU** 1,500에는 바깥 Ethernet 헤더가 빠져 있으므로 다시 빼지 않는다. 태그나 터널이 더 붙으면 실제 경로에 맞춰 다시 계산한다.

IPv6 라우터는 경로에서 패킷을 단편화하지 않는다. 다음 링크의 MTU를 초과하면 ICMPv6 Packet Too Big을 보내 송신 쪽에서 크기를 낮추도록 한다. 이 통지가 전달되지 않으면 작은 HTTP 요청이나 연결 수립은 통과하지만 큰 본문에서만 통신이 멈출 수 있다. 오버레이 인터페이스 설정과 실제 경로, 필요한 ICMPv6 메시지가 전달되는지 확인한다. IP 패킷을 직접 감싸는 경우는 [[VPN 기초#큰 요청에서만 멈출 때 터널 MTU 계산|WireGuard에서 추가되는 바이트]]와 비교한다.

### Q. 커넥션 풀에서 연결을 꺼내면 어느 단계가 생략되는가?
TCP 기반 HTTPS 연결을 재사용하면 **그 구간**의 TCP 연결 수립과 TLS 핸드셰이크를 건너뛴다. Apache HttpClient 같은 응용 계층의 커넥션 풀에서는 [[HTTP Keep-Alive와 커넥션 풀링#HTTP/1.1 연결을 풀에 반환할 수 있는 조건|이전 응답을 어디까지 읽었는지]]도 재사용 여부에 영향을 준다. [[HTTP Keep-Alive와 커넥션 풀링#연결이 어느 구간에서 재사용됐는가?|프록시 앞뒤의 포트를 비교한 예]]에서 클라이언트는 새로 연결했고 프록시만 기존 연결을 썼다.

## 관련 개념
- [3-way handshake와 4-way handshake](3-way%20handshake와%204-way%20handshake.md)
- [TCP 신뢰성 보장 메커니즘](../TCP와%20UDP/TCP%20신뢰성%20보장%20메커니즘.md)
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)

## 참고 자료

### 계층과 캡슐화

- [ITU-T X.200](https://www.itu.int/rec/T-REC-X.200-199407-I/en) — OSI 참조 모델의 계층 구분과 각 계층이 제공하는 서비스.
- [RFC 1122 §1.1.3](https://www.rfc-editor.org/rfc/rfc1122.html#page-8) — 인터넷 계층 모델과 응용 계층에서 다루는 기능.
- [RFC 9846 §5.1](https://www.rfc-editor.org/rfc/rfc9846.html#section-5.1) · [RFC 9293 §2.2](https://www.rfc-editor.org/rfc/rfc9293.html#section-2.2) · [RFC 894](https://www.rfc-editor.org/rfc/rfc894.html) — TLS 레코드, TCP 바이트 스트림의 세그먼트화, IPv4 패킷의 Ethernet 캡슐화.
- [RFC 768: UDP](https://www.rfc-editor.org/rfc/rfc768.html) — UDP 데이터그램과 전달·중복 방지 보장의 범위.
- [RFC 9114 §1.2](https://www.rfc-editor.org/rfc/rfc9114.html#section-1.2) — HTTP/3의 QUIC 스트림.

### 소켓과 HTTP 요청

- [Java 25 InputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html#available()) · [read()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html#read()) — 대기 없이 읽을 수 있는 바이트 수의 추정, 한 바이트의 정숫값과 EOF 구분.
- [Java 25 Socket](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/Socket.html#setSoTimeout(int)) — 연결 후 입력 스트림의 읽기 제한과 [닫은 소켓의 isConnected()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/Socket.html#isConnected()).
- [RFC 9110 §3.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.3) · [§8.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.3) · [RFC 6265 §3](https://www.rfc-editor.org/rfc/rfc6265.html#section-3) — 연결과 HTTP 요청의 관계, 미디어 타입에 따른 표현 해석, 응답에서 받은 쿠키를 다음 요청에 전달하는 흐름.

### 다음 홉과 경로 MTU

- [RFC 1812 §5.3.1](https://www.rfc-editor.org/rfc/rfc1812.html#section-5.3.1) — IPv4 라우터가 패킷을 전달할 때 줄이는 TTL.
- [RFC 6438 §2](https://www.rfc-editor.org/rfc/rfc6438.html#section-2) — ECMP에서 여러 경로 중 하나를 고를 때 IP 주소·포트를 포함한 해시를 사용하는 경우.
- [RFC 7348: VXLAN](https://www.rfc-editor.org/rfc/rfc7348.html) — §5 그림 1의 외부 Ethernet·IPv4·UDP·VXLAN 헤더 배치.
- [RFC 8200 §4.5](https://www.rfc-editor.org/rfc/rfc8200.html#section-4.5) — IPv6 송신 노드의 단편화.
- [RFC 8201: IPv6 Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc8201.html) — Packet Too Big 기반 경로 MTU 결정과 통지 누락에 따른 통신 정체.
