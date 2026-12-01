---
category: "네트워크/네트워크 기초"
tags: ["network", "tcp", "handshake", "연결관리"]
updated: 2026-12-01
---

# 3-way handshake와 4-way handshake

## 핵심 정의
TCP의 3단계 핸드셰이크(3-way handshake)는 데이터를 보내기 전에 연결을 여는 절차다. 클라이언트가 SYN으로 초기 순번(sequence number)을 알리면 서버는 SYN-ACK로 이를 확인하고 자신의 초기 순번을 보낸다. 마지막 ACK가 서버의 순번을 확인한다.

정상 종료에서는 양쪽이 각자 보낼 데이터가 끝났을 때 FIN을 보낸다. 한 방향의 FIN을 ACK로 확인한 뒤에도 다른 방향으로 데이터를 보낼 수 있다. 양쪽 FIN과 대응하는 ACK를 각각 보내는 대표 흐름이 4단계 핸드셰이크(4-way handshake)다. FIN과 ACK를 묶거나 동시에 종료하면 실제 세그먼트 순서나 수가 달라진다.

## 동작 원리 / 구조

### 3-way handshake (연결 수립)

```mermaid
sequenceDiagram
    accTitle: TCP 연결을 양쪽이 수립했다고 판단하는 시점
    accDescr: 클라이언트가 SYN을 보내고 서버가 SYN-ACK로 양쪽 순번을 확인한다. 클라이언트는 이를 받은 뒤 연결 상태가 되고 서버는 마지막 ACK를 받은 뒤 연결 상태가 된다.
    participant C as Client
    participant S as Server
    Note over C,S: 서버는 사전에 listen 상태로 대기
    C->>S: 1. SYN (seq=x)
    Note over S: SYN 수신, SYN_RCVD 상태
    S->>C: 2. SYN-ACK (seq=y, ack=x+1)
    Note over C: SYN-ACK 수신, ESTABLISHED 상태
    C->>S: 3. ACK (ack=y+1)
    Note over S: ACK 수신, ESTABLISHED 상태
```

1. 클라이언트가 임의의 초기 시퀀스 번호(ISN, Initial Sequence Number) `x`와 함께 SYN(Synchronize) 플래그를 보낸다.
2. 서버가 자신의 ISN `y`를 담은 SYN과, 클라이언트 SYN을 잘 받았다는 ACK(`x+1`)를 함께 실어 SYN-ACK로 응답한다.
3. 클라이언트가 서버의 SYN을 확인했다는 ACK(`y+1`)를 보내면 양쪽 모두 ESTABLISHED 상태가 되고 데이터 전송이 가능해진다.

Linux의 TCP 서버는 핸드셰이크를 마쳐 `accept()`를 기다리는 연결과 아직 성립하지 않은 연결 요청을 따로 관리한다. `listen(backlog)`는 완료된 연결의 대기열을 제한하며 `net.core.somaxconn`이 그 상한을 정한다. 완료 전 요청의 한도에는 `tcp_max_syn_backlog`가 관여한다.

서버 앱이 `listen()`까지만 실행해도 클라이언트의 `connect()`가 성공할 수 있다. 서버는 나중에 `accept()`한 뒤 먼저 도착한 바이트를 읽는다. 업무 요청까지 처리됐는지는 앱 응답으로 확인한다. Java `ServerSocket`이나 Netty·Tomcat에서 backlog를 바꿀 때도 `listen`의 값과 OS 상한을 함께 본다.

### 4-way handshake (연결 종료)

```mermaid
sequenceDiagram
    accTitle: 한쪽의 FIN 뒤에도 반대 방향 데이터가 가능한 TCP 종료
    accDescr: A의 FIN을 B가 확인해도 B는 남은 데이터를 A로 보낼 수 있다. B도 FIN을 보내고 A가 마지막 ACK를 전송한 뒤 A는 TIME_WAIT에서 기다린다.
    participant A as Active Closer
    participant B as Peer
    A->>B: 1. FIN (seq=m)
    Note over A: FIN_WAIT_1
    B->>A: 2. ACK (ack=m+1)
    Note over A: FIN_WAIT_2
    Note over B: CLOSE_WAIT (A가 보내는 쪽은 종료)
    opt B의 남은 데이터가 있는 경우
        B->>A: B에서 A로만 데이터 전송
        A-->>B: 수신 데이터에 ACK
    end
    B->>A: 3. FIN (남은 전송이 끝난 후 seq=n)
    Note over B: LAST_ACK
    A->>B: 4. ACK (ack=n+1)
    Note over A: TIME_WAIT (일정 시간 대기 후 CLOSED)
    Note over B: ACK 수신 즉시 CLOSED
```

1. 연결 종료를 먼저 시작하는 쪽(active closer)이 FIN을 보내고 FIN_WAIT_1 상태로 전환한다.
2. 상대방(passive closer)이 FIN을 받았다는 ACK를 보내고 CLOSE_WAIT 상태가 된다. 이 시점에는 상대방→나 방향의 데이터 전송은 아직 가능하다(half-close).
3. 상대방도 보낼 데이터를 다 보낸 뒤 자신의 FIN을 보내고 LAST_ACK 상태가 된다.
4. A가 B의 FIN에 마지막 ACK를 보내면 A는 TIME_WAIT, 그 ACK를 받은 B는 CLOSED가 된다. A는 B가 마지막 ACK를 받지 못해 FIN을 다시 보내도 응답할 수 있다.

B가 이미 송신을 마쳤다면 A의 FIN을 확인하는 ACK와 B 자신의 FIN이 같은 세그먼트에 실릴 수 있다. 같은 종료 절차가 패킷 세 개로 보이는 경우다.

TIME_WAIT의 명세상 대기 시간은 최대 세그먼트 수명(MSL)의 두 배다. Linux v6.17의 `TCP_TIMEWAIT_LEN`은 60초다. 이름이 비슷한 `net.ipv4.tcp_fin_timeout`은 애플리케이션의 참조가 사라진 소켓이 **FIN_WAIT_2에서 상대 FIN을 기다리는 시간**을 제어한다.

수신 서버의 TIME_WAIT가 많다고 같은 listen 포트가 곧바로 고갈되는 것은 아니다. 연결은 4-tuple로 구분되며 outbound 연결의 임시 포트 부족과 TIME_WAIT 상태의 메모리 비용을 구분해야 한다. SYN 큐/accept 큐 설명은 Linux의 일반적인 구현이며 SYN cookies·TCP Fast Open 등의 예외가 있다.

## 실무 관점
- **어느 쪽에 TIME_WAIT가 남는가** — 로컬 TCP 연결에서 첫 FIN을 보내는 쪽만 바꿔 종료했다. 양쪽이 순서대로 FIN을 교환한 뒤 기존 연결의 로컬 주소·포트를 `netstat`에서 확인한 결과다.

  | 첫 FIN | TIME_WAIT로 보인 로컬 포트 |
  |---|---|
  | 클라이언트가 보냄 | 클라이언트의 임시 포트 |
  | 서버가 보냄 | 수락한 연결의 서버 측 포트 |

  두 경우 모두 같은 서버의 listen 포트는 다른 임시 포트에서 온 새 연결을 받았다. 송신 측이 같은 목적지로 연결을 자주 열고 닫는다면, 임시 포트와 목적지별 4-tuple 사용량부터 본다. 연결 재사용이 가능한지도 확인한다.

  `SO_REUSEADDR`는 같은 TCP 연결을 재사용하게 하는 옵션이 아니다. Linux의 `tcp_tw_reuse`를 검토할 때는 송신 연결과 배포 커널의 재사용 조건을 확인한다.
- **연결 수립 대기열** — SYN 수신 뒤 연결 수립이 완료되지 않은 요청이 쌓이면 정상 연결도 지연될 수 있다. 수립 전 대기열과 애플리케이션이 수락할 연결의 대기열을 구분해 관찰한다. SYN cookies 등 커널 방어 기능은 배포 환경의 설정과 함께 확인한다.
- **CLOSE_WAIT 누적은 애플리케이션 버그일 확률이 높다**: CLOSE_WAIT는 상대가 FIN을 보냈는데 내 애플리케이션이 소켓을 close()하지 않은 상태다. 커넥션 풀 반환 누락, 예외 발생 시 소켓 미해제 같은 리소스 누수(resource leak)가 원인인 경우가 많다. `netstat -an | grep CLOSE_WAIT`로 지속적으로 늘어나는지 모니터링해서 애플리케이션 코드의 try-with-resources/finally 처리를 점검한다.
- **커넥션 풀과 handshake 비용**: DB 커넥션(HikariCP 등)이나 HTTP 클라이언트 커넥션 풀을 쓰는 근본 이유 중 하나가 매 요청마다 3-way handshake(및 TLS handshake까지 있다면 그 비용)를 반복하지 않기 위함이다. Keep-Alive 설정과 풀의 idle timeout을 서버 측 타임아웃보다 짧게 맞추지 않으면, 이미 서버가 4-way handshake로 닫아버린 소켓을 클라이언트가 재사용하려다 오류가 나는 경우가 흔하다.
- **로드밸런서 헬스체크**: L4 헬스체크는 3-way handshake 성공 여부만으로 서버 생존을 판단하는 경우가 많아, 애플리케이션이 실제로는 응답 불가 상태(예: 스레드 풀 고갈)여도 TCP 레벨에서는 정상으로 오인될 수 있다. 이 때문에 L7 헬스체크(HTTP 200 확인)를 병행하는 것이 일반적이다.

## 심화 Q&A

### Q. 왜 연결 종료는 4단계인데 연결 수립은 3단계로 끝나는가?
수립할 때 서버는 상대 SYN의 확인과 자기 SYN을 한 세그먼트에 담을 수 있다. 종료할 때 상대의 FIN은 **상대가 더 보낼 데이터가 없다**는 신호다. 내가 보낼 응답은 아직 남아 있을 수 있다.

예를 들어 A가 TCP 연결에 `CAT` 세 바이트를 쓰고 송신 방향만 닫았다. B는 세 바이트를 읽은 뒤 EOF를 관찰하고 그 길이인 `3`을 같은 연결로 보냈다. A는 이미 송신을 닫았지만 `3`을 읽을 수 있었다. B도 보낼 데이터가 없었다면 A의 FIN에 대한 ACK와 B 자신의 FIN이 같은 세그먼트에 실릴 수 있다.

### Q. TIME_WAIT는 왜 존재하며 없애면 안 되는 이유는 무엇인가?
A. 마지막 ACK가 유실되면 상대가 FIN을 다시 보낼 수 있다. TIME_WAIT 동안 로컬은 그 FIN에 다시 ACK할 수 있다. 이 대기 구간은 같은 출발지·목적지 IP 및 포트 조합의 새 연결에 이전 연결의 지연 패킷이 섞이는 것도 막는다.

TIME_WAIT가 많이 보이면 먼저 연결 생성률과 실제 포트·메모리 사용량을 확인한다. 풀로 연결 생성률을 줄일 수 있다. `tcp_tw_reuse`를 쓰려면 커널이 요구하는 연결 재사용 조건을 확인한다.

### Q. SYN Flood 공격이 3-way handshake의 어떤 특성을 악용하는가?
A. 서버는 SYN을 받으면 클라이언트의 ACK를 기다리는 동안 연결 상태 정보(SYN 큐 엔트리)를 메모리에 유지해야 한다. 공격자가 출발지 IP를 위조(spoofing)해 다량의 SYN만 보내고 ACK를 절대 보내지 않으면, 서버의 SYN 큐가 반쯤 열린 연결(half-open connection)로 가득 차 정상 클라이언트의 SYN을 받아줄 자리가 없어진다. SYN cookies는 이 상태 정보를 서버 메모리에 저장하지 않고 SYN-ACK의 시퀀스 번호 자체에 시간·연결 정보 기반 검증값 형태로 인코딩해서, 정상적인 ACK가 돌아왔을 때만 그 정보로부터 연결 상태를 재구성하는 방식으로 메모리 고갈을 방지한다.

### Q. 애플리케이션에서 소켓을 close()했는데도 CLOSE_WAIT가 계속 보인다면 무엇을 의심해야 하는가?
A. CLOSE_WAIT는 peer의 FIN 이후 로컬 송신 방향이 아직 종료되지 않았다는 뜻이다. 애플리케이션의 close가 풀 반환에 그쳤거나, dup/fork 등으로 같은 소켓을 참조하는 다른 파일 디스크립터가 남았거나, 실제로 다른 연결을 관찰하는 경우도 있다. 지속 누적 시 ss로 소유 프로세스·연결을 특정하고 예외 경로, 반납/물리 종료 구분, 참조 수를 확인한다.

### Q. 클라이언트와 서버 중 누가 먼저 연결을 끊는지에 따라 실무에서 달라지는 점이 있는가?
A. `TIME_WAIT`는 보통 먼저 FIN을 보낸 쪽에 남고, 동시 종료에서는 양쪽에 남을 수 있다. 서버가 Keep-Alive 타임아웃으로 먼저 닫으면 서버에 이 상태가 남지만, 수신한 연결마다 서버의 리스닝 포트가 하나씩 소진되지는 않는다. 같은 서버가 프록시나 HTTP 클라이언트로 여는 송신 연결은 임시 포트 범위가 제약될 수 있다. 연결 재사용률, 목적지별 4-tuple, 상태 메모리, 프록시 양쪽의 유휴 제한을 함께 확인한다.

### Q. HTTP Keep-Alive와 TCP handshake는 어떤 관계가 있는가?
A. HTTP/1.1에서 두 요청을 순서대로 보낸다고 하자. 첫 응답을 끝까지 읽고 같은 TCP 연결을 재사용할 수 있으면 두 번째 요청에는 새 TCP·TLS 핸드셰이크가 필요 없다. 첫 응답 뒤 연결이 닫히면 새 연결을 열어야 한다. 연결을 끝내는 TCP 세그먼트 수는 FIN과 ACK를 묶어 보내는지 등에 따라 달라진다.

유휴 연결을 서버가 먼저 닫는 상황에서 클라이언트가 관찰하는 결과는 [[HTTP Keep-Alive와 커넥션 풀링]]에서 다룬다.

## 관련 개념
- [OSI 7계층과 TCP-IP 4계층](OSI%207계층과%20TCP-IP%204계층.md)
- [TCP 신뢰성 보장 메커니즘](../TCP와%20UDP/TCP%20신뢰성%20보장%20메커니즘.md)
- [HTTP Keep-Alive와 커넥션 풀링](../네트워크%20운영/HTTP%20Keep-Alive와%20커넥션%20풀링.md)

## 참고 자료

- [RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293.html) — §3.5–3.6의 연결 수립·종료·동시 종료와 TIME-WAIT 의미.
- [Linux listen(2)](https://man7.org/linux/man-pages/man2/listen.2.html) — 완료 연결의 수락 대기열, `somaxconn`, 미완료 요청의 별도 한도.
- [Linux IP sysctl](https://docs.kernel.org/networking/ip-sysctl.html) — tcp_tw_reuse의 안전 조건, tcp_fin_timeout, SYN cookies와 연결 대기열.
- [Linux v6.17 tcp.h](https://github.com/torvalds/linux/blob/v6.17/include/net/tcp.h) — TCP_TIMEWAIT_LEN 60초 구현 범위.
