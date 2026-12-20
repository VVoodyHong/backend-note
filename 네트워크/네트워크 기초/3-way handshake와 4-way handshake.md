---
category: "네트워크/네트워크 기초"
tags: ["network", "tcp", "handshake", "연결관리"]
aliases: ["TCP Handshake"]
updated: 2026-12-20
---

# 3-way handshake와 4-way handshake

## 핵심 정의
TCP의 3단계 핸드셰이크(3-way handshake)는 연결을 열면서 양쪽이 상대의 첫 데이터가 어느 순번(sequence number)으로 시작할지 확인하는 절차다. 각자 SYN으로 자신의 초기 순번을 알리고 상대에게 확인 응답(ACK)을 보낸다.

정상 종료에서는 양쪽이 각자 보낼 데이터가 끝났을 때 FIN을 보낸다. 한 방향의 FIN을 ACK로 확인한 뒤에도 [[#Q. 왜 연결 종료는 4단계인데 연결 수립은 3단계로 끝나는가?|다른 방향으로 데이터를 보낼 수 있다]]. 양쪽 FIN과 대응하는 ACK를 각각 보내는 대표 흐름이 4단계 핸드셰이크(4-way handshake)다. FIN과 ACK를 묶거나 동시에 종료하면 실제 세그먼트 순서나 수가 달라진다.

## 동작 원리 / 구조

### 3-way handshake (연결 수립)

클라이언트의 초기 순번(ISN, Initial Sequence Number)은 `x = 999`, 서버는 `y = 4999`라고 하자. 양쪽 SYN에는 데이터가 없다. SYN도 순번 하나를 쓰므로 상대는 **다음에 받을 번호**로 확인한다.

```mermaid
sequenceDiagram
    accTitle: TCP 연결 수립 때 순번과 확인 번호가 바뀌는 과정
    accDescr: 클라이언트가 순번 999로 연결을 요청한다. 서버는 순번 4999와 확인 번호 1000을 보낸다. 이를 받은 클라이언트가 확인 번호 5000으로 응답하고 서버가 그 응답을 받으면 양쪽 모두 연결된 상태다.
    participant C as 클라이언트
    participant S as 서버
    Note over S: LISTEN
    C->>S: SYN · seq 999
    Note over C: SYN_SENT
    Note over S: SYN_RCVD
    S-->>C: SYN-ACK · seq 4999 · ack 1000
    Note over C: ESTABLISHED
    C->>S: ACK · seq 1000 · ack 5000
    Note over S: ESTABLISHED
```

SYN(Synchronize)을 보낼 때는 순번(`seq`)에 자신의 초기값을 넣는다. 상대의 SYN을 확인할 때는 확인 번호(`ack`)에 상대의 순번에 1을 더한 값을 넣는다.

- **서버가 보내는 확인 번호**는 `x + 1 = 1000`이다. 이 SYN-ACK를 처리하면 클라이언트가 `ESTABLISHED`가 된다.
- **클라이언트가 보내는 확인 번호**는 `y + 1 = 5000`이다. 서버는 이 마지막 ACK를 처리해야 같은 상태가 된다.

두 확인 번호가 각각 클라이언트와 서버의 첫 데이터 순번이다. [[TCP 신뢰성 보장 메커니즘#순번과 확인 응답|클라이언트가 이어서 100바이트를 보냈을 때]] 서버의 ACK가 어디까지 올라가는지 확인한다.

Linux의 TCP 서버는 핸드셰이크를 마쳐 `accept()`를 기다리는 연결과 아직 성립하지 않은 연결 요청을 따로 관리한다. `listen(backlog)`는 완료된 연결의 대기열을 제한하며 `net.core.somaxconn`이 그 상한을 정한다. 완료 전 요청의 한도에는 `tcp_max_syn_backlog`가 관여한다.

서버 앱이 `listen()`까지만 실행해도 클라이언트의 `connect()`가 성공할 수 있다. [[TCP 신뢰성 보장 메커니즘#바이트 순서 보장과 메시지 경계|accept() 전에 도착한 세 바이트]]의 예에서 서버는 연결을 받은 뒤에야 바이트를 읽었고, 앱 응답은 메시지 완성 뒤에 보냈다. Java `ServerSocket`이나 Netty·Tomcat에서 backlog를 바꿀 때도 `listen`의 값과 OS 상한을 함께 본다.

### 4-way handshake (연결 종료)

클라이언트 A가 `CAT`을 보낸 뒤 송신만 닫는다. 서버 B는 입력이 끝났음을 확인하고, 받은 바이트 수를 뜻하는 문자 `3`을 응답한다. 각자 FIN에 쓰는 순번을 `m`과 `n`으로 표시했다. 아래 번호 1~4는 두 FIN과 이를 확인하는 ACK만 센다.

```mermaid
---
config:
  sequence:
    messageMargin: 20
    noteMargin: 5
    mirrorActors: false
---
sequenceDiagram
    accTitle: 한쪽의 FIN 뒤에도 반대 방향 데이터가 가능한 TCP 종료
    accDescr: A가 송신을 닫자 B는 FIN을 확인한 뒤 문자 3으로 답한다. B도 FIN을 보내면 A가 마지막 ACK를 보내고 TIME_WAIT에서 기다린다. 이 ACK를 받은 B는 CLOSED가 된다.
    participant A as A · 먼저 종료
    participant B as B · 상대
    A->>B: 1. FIN (seq=m)
    Note over A: FIN_WAIT_1
    B->>A: 2. ACK (ack=m+1)
    Note over A,B: A FIN_WAIT_2 · B CLOSE_WAIT
    B->>A: 길이 응답 · 문자 3
    A-->>B: 데이터 ACK
    B->>A: 3. FIN (seq=n)
    Note over B: LAST_ACK
    A->>B: 4. ACK (ack=n+1)
    Note over A,B: A TIME_WAIT · B CLOSED
```

1. 연결 종료를 먼저 시작하는 쪽(active closer)이 FIN을 보내고 FIN_WAIT_1 상태로 전환한다.
2. B(passive closer)는 A의 FIN을 확인하는 ACK를 보내고 CLOSE_WAIT가 된다. A가 송신만 닫았다면 B는 A에게 계속 데이터를 보낼 수 있다(half-close).
3. B는 응답을 다 보낸 뒤 자신의 FIN을 보내고 LAST_ACK 상태가 된다.
4. A가 B의 FIN에 마지막 ACK를 보내면 A는 TIME_WAIT, 그 ACK를 받은 B는 CLOSED가 된다. A는 B가 마지막 ACK를 받지 못해 FIN을 다시 보내도 응답할 수 있다.

#### `CAT` 세 바이트를 전송하면 FIN의 순번은 얼마일까?

앞에서 구한 순번 1000과 5000부터 센다. `CAT`과 `3`은 ASCII로 각각 세 바이트와 한 바이트다.

```text
A → B   C      A      T      FIN
       1000   1001   1002   1003
B가 다음에 기대하는 순번은 1004

B → A   3      FIN
       5000   5001
A가 다음에 기대하는 순번은 5002
```

`3`은 응답 본문 한 바이트다. FIN도 각 방향에서 순번 하나를 쓰므로 위 그림의 `m`은 1003, `n`은 5001이다. 데이터 없는 ACK 자체는 순번을 소비하지 않는다.

B가 이미 송신을 마쳤다면 A의 FIN을 확인하는 ACK와 B 자신의 FIN이 같은 세그먼트에 실릴 수 있다. 같은 종료 절차가 패킷 세 개로 보이는 경우다.

TIME_WAIT의 명세상 대기 시간은 최대 세그먼트 수명(MSL)의 두 배다. Linux v6.17의 `TCP_TIMEWAIT_LEN`은 60초다. 이름이 비슷한 `net.ipv4.tcp_fin_timeout`은 애플리케이션의 참조가 사라진 소켓이 **FIN_WAIT_2에서 상대 FIN을 기다리는 시간**을 제어한다.

같은 서버 포트도 출발지 IP·포트와 목적지 IP·포트의 조합(4-tuple)이 다르면 별개 연결이다. 서버에 TIME_WAIT가 많을 때는 해당 상태가 쓰는 메모리와 서버가 외부로 새 연결을 열 때 쓰는 임시 포트를 구분한다.

### 상대가 받은 EOF와 연결 리셋

TCP의 정상 종료는 FIN을 교환한다. 연결을 중단(abort)할 때는 RST로 상대에게 알린다. 애플리케이션에서 `close()`를 호출할 때 어느 경로를 밟았는지는 소켓 설정과 상태에 따라 달라질 수 있다.

macOS 26.7.3의 루프백 TCP에서 서버가 `CAT` 세 바이트를 모두 읽은 뒤 수락한 소켓을 닫았다. 응답을 보내지 않았고, 종료 직전의 `SO_LINGER` 설정만 달리했다.

| 서버의 종료 설정 | 클라이언트에서 `recv(1)` |
|---|---|
| 기본 설정 | 0바이트 · EOF |
| `SO_LINGER` 활성화, 대기 0초 | `ECONNRESET` 오류 |

둘 다 서버 앱이 이미 요청을 읽었다. 클라이언트가 본 EOF나 리셋은 전송 연결의 상태다. 업무 처리가 완료됐는지는 응답이나 서비스의 처리 기록에서 확인한다.

## 실무 관점
- **어느 쪽에 TIME_WAIT가 남는가** — 로컬 TCP 연결에서 첫 FIN을 보내는 쪽만 바꿔 종료했다. 양쪽이 순서대로 FIN을 교환한 뒤 기존 연결의 로컬 주소·포트를 `netstat`에서 확인한 결과다.

  | 첫 FIN | TIME_WAIT로 보인 로컬 포트 |
  |---|---|
  | 클라이언트가 보냄 | 클라이언트의 임시 포트 |
  | 서버가 보냄 | 수락한 연결의 서버 측 포트 |

  두 경우 모두 같은 서버의 listen 포트는 다른 임시 포트에서 온 새 연결을 받았다. 송신 측이 같은 목적지로 연결을 자주 열고 닫는다면, 임시 포트와 목적지별 4-tuple 사용량부터 본다. 연결 재사용이 가능한지도 확인한다.

  `SO_REUSEADDR`는 같은 TCP 연결을 재사용하게 하는 옵션이 아니다. Linux의 `tcp_tw_reuse`를 검토할 때는 송신 연결과 배포 커널의 재사용 조건을 확인한다.
- **연결 수립 대기열** — Linux에서 SYN을 주고받은 뒤 마지막 ACK를 기다리는 요청과, 연결을 마치고 앱이 `accept()`하기를 기다리는 소켓을 구분한다. SYN cookies·TCP Fast Open 등 사용 중인 커널 기능도 확인한다.
- **연결 종료 대기** — 상대가 송신을 끝낸 뒤 이쪽이 응답을 쓰는 동안에는 `CLOSE_WAIT`가 정상적으로 나타날 수 있다. 응답을 끝낸 연결까지 계속 쌓이면 예외 처리, 풀 반납, 파일 디스크립터를 복제한 곳을 확인한다.
- **커넥션 풀** — 유휴 연결을 꺼낸 직후 첫 요청에서만 오류가 나면 서버가 먼저 연결을 닫았는지 확인한다. 서버의 Keep-Alive 제한과 풀의 유휴 연결 정리 시점을 대조한다.
- **로드밸런서 헬스 체크** — TCP 연결이 열려도 요청을 읽을 워커가 없을 수 있다. 업무 경로가 응답할 수 있는지 확인하려면 [[OSI 7계층과 TCP-IP 4계층#자바 애플리케이션 관점 예시|연결 성공 뒤 응답이 늦어진 경우]]처럼 연결과 응답을 나누어 측정한다.

## 심화 Q&A

### Q. 왜 연결 종료는 4단계인데 연결 수립은 3단계로 끝나는가?
수립할 때 서버는 상대 SYN의 확인과 자기 SYN을 한 세그먼트에 담을 수 있다. 종료할 때 상대의 FIN은 **상대가 더 보낼 데이터가 없다**는 신호다. 내가 보낼 응답은 아직 남아 있을 수 있다.

예를 들어 B가 EOF까지 읽은 바이트 수를 응답한다고 하자. A는 `CAT`을 쓰고 송신 방향만 닫는다. B는 세 바이트와 EOF를 읽은 뒤 `3`을 같은 연결로 보낸다. A는 송신을 닫은 상태로 `3`을 읽는다.

- [[I O 멀티플렉싱 select poll epoll#kqueue에서 EOF 통지와 남은 바이트를 함께 읽기|kqueue로 종료를 감지한 예]]에서는 EOF 통지가 왔을 때 남아 있는 바이트도 확인한다.
- [[TCP 신뢰성 보장 메커니즘#바이트 순서 보장과 메시지 경계|길이로 메시지를 구분하는 예]]에서는 EOF가 와도 선언한 길이를 채운 메시지만 전달한다.

#### `flush()`까지 했는데 양쪽이 기다린다면

B가 EOF를 받아야 응답하는 위 프로토콜에서 A가 송신을 계속 열어 두면 어떻게 될까? JDK 25와 27의 로컬 TCP 연결에서 A는 `BufferedOutputStream`에 `CAT`을 쓰고 `flush()`를 호출했다.

```text
A는 응답 대기    B는 CAT을 읽고 EOF 대기
100ms 뒤 A의 읽기 시간 초과
A가 송신만 종료  B가 EOF를 읽고 3 전송
A가 3 수신
```

`flush()`는 [[소켓 프로그래밍 기초#버퍼에 남은 데이터도 `shutdownOutput()`이 전송할까?|출력 버퍼의 바이트]]를 소켓에 넘겼다. A가 `shutdownOutput()`을 호출해야 B의 `read()`가 `-1`을 반환했다. 요청마다 같은 연결을 계속 쓸 프로토콜이라면 길이나 구분자로 요청의 끝을 정한다.

#### TCP 프록시를 거치면 같은 응답을 받을까?

위 `CAT` 요청을 NGINX 1.30.8의 TCP 프록시를 거쳐 보냈다. 두 경우 모두 백엔드는 `CAT`과 EOF를 읽었다. 백엔드는 읽은 바이트 수 `3`을 응답으로 쓰도록 구성했다. 클라이언트에서 확인한 값은 프록시의 반쪽 종료 설정에 따라 달랐다.

| NGINX 설정 | 클라이언트가 받은 값 |
|---|---|
| 기본 `proxy_half_close off` | 바로 EOF |
| `proxy_half_close on` | `3`, 이어서 EOF |

TCP 프록시 양쪽에는 별도 연결이 있다. 한 방향의 종료를 그대로 전달하고 반대 방향까지 열어 둘지는 프록시 정책으로 결정된다. EOF를 요청의 끝으로 삼는 서비스는 직접 연결과 프록시를 포함한 경로에서 응답까지 확인한다.

### Q. 마지막 ACK를 보냈는데 왜 TIME_WAIT에서 기다리는가?
마지막 ACK가 유실되면 상대가 FIN을 다시 보낼 수 있다. TIME_WAIT 동안 로컬은 그 FIN에 다시 ACK할 수 있다. 이 대기 구간은 같은 출발지·목적지 IP 및 포트 조합의 새 연결에 이전 연결의 지연 패킷이 섞이는 것도 막는다.

같은 주소와 포트를 재사용해도 안전한지는 대기 시간과 커널의 연결 재사용 조건에 달려 있다. `tcp_tw_reuse`를 검토하기 전에 [[#실무 관점|먼저 FIN을 보낸 쪽의 포트]]를 확인한다.

### Q. SYN cookies가 `accept()` 대기열 포화도 해결하는가?
이미 성립한 연결이 기다리는 `accept()` 대기열에는 효과가 없다. 이 대기열이 차면 앱이 연결을 받아 가는 속도를 확인한다.

Linux의 SYN cookies는 **마지막 ACK를 기다리는 단계**의 대기열이 넘칠 때 요청별로 저장할 상태를 줄인다. SYN에 응답해도 마지막 ACK가 오지 않는 요청이 쌓이는 SYN Flood에 대비한다. 유효한 ACK가 오면 연결 상태를 복원한다.

### Q. close() 뒤에도 왜 CLOSE_WAIT가 남을까?
소켓을 참조하는 다른 파일 디스크립터가 남아 송신이 끝나지 않았다면, 상대의 FIN을 받고도 `CLOSE_WAIT`에 머물 수 있다. macOS의 로컬 TCP에서 클라이언트가 `CAT`을 보내고 송신을 끝냈다. 서버는 `CAT`과 EOF를 읽었다. 서버 쪽 소켓의 파일 디스크립터는 `dup()`으로 복제해 뒀다.

| 서버에서 한 일 | 클라이언트에서 본 결과 |
|---|---|
| 원본만 `close()` | 아직 EOF가 오지 않음 |
| 복제본으로 `3`을 보냄 | `3` 수신 |
| 복제본도 `close()` | EOF 수신 |

첫 행에서 `netstat`에 서버는 `CLOSE_WAIT`, 클라이언트는 `FIN_WAIT_2`로 보였다. **원본을 닫아도 복제본이 같은 소켓을 참조**했다.

같은 실험에서 원본을 닫기 전에 서버가 `shutdown(SHUT_WR)`로 송신을 끝내자 복제본을 열어 둔 상태에서도 클라이언트에 EOF가 왔다. 장시간 남는 연결을 조사할 때는 풀에 반납만 했는지, 복제한 디스크립터가 있는지, 송신 종료까지 요청했는지 확인한다.

### Q. 서버가 먼저 연결을 닫으면 리스닝 포트가 소진되는가?
같은 리스닝 포트로 계속 연결을 받을 수 있다. 서버가 Keep-Alive 제한 시간에 먼저 FIN을 보내 `TIME_WAIT`가 남아도 각 연결은 상대 주소와 포트까지 포함해 구별한다. 동시에 닫으면 양쪽에 `TIME_WAIT`가 남을 수도 있다.

그 서버가 프록시나 HTTP 클라이언트로 새 연결을 열 때는 임시 포트 범위가 제약될 수 있다. 목적지별 주소·포트 조합과 연결 재사용률, 연결 상태에 쓰는 메모리, 프록시 양쪽의 유휴 제한을 확인한다.

### Q. HTTP Keep-Alive와 TCP handshake는 어떤 관계가 있는가?
기존 연결로 두 번째 HTTP 요청을 보내면 TCP 연결 수립과 TLS 협상 비용을 한 번 더 치르지 않는다. 서버가 그 연결을 닫았다면 다음 요청을 위한 새 연결을 열어야 한다. 첫 응답을 어디까지 읽어야 연결을 다시 쓸 수 있는지는 [[HTTP Keep-Alive와 커넥션 풀링#HTTP/1.1 연결을 풀에 반환할 수 있는 조건|HTTP/1.1의 본문 경계와 연결 반납]]에서 확인한다.

## 관련 개념
- [OSI 7계층과 TCP-IP 4계층](OSI%207계층과%20TCP-IP%204계층.md)
- [TCP 신뢰성 보장 메커니즘](../TCP와%20UDP/TCP%20신뢰성%20보장%20메커니즘.md)
- [HTTP Keep-Alive와 커넥션 풀링](../네트워크%20운영/HTTP%20Keep-Alive와%20커넥션%20풀링.md)

## 참고 자료

- [NGINX TCP 프록시의 반쪽 종료](https://nginx.org/en/docs/stream/ngx_stream_proxy_module.html#proxy_half_close) — 앞뒤 연결에서 두 전송 방향의 종료를 독립적으로 처리하는 설정.
- [Java 25 BufferedOutputStream.flush](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedOutputStream.html#flush()) · [Socket.shutdownOutput](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/Socket.html#shutdownOutput()) — 버퍼에 있는 바이트를 넘기는 동작과 TCP 송신 종료.
- [RFC 9293: TCP](https://www.rfc-editor.org/rfc/rfc9293.html) — §3.4의 순번 계산과 §3.5–3.6의 연결 수립·종료·동시 종료와 TIME-WAIT 의미.
- [Apple `setsockopt(2)`](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/setsockopt.2.html) — 닫을 때 남은 송신 데이터와 `SO_LINGER` 옵션.
- [Linux listen(2)](https://man7.org/linux/man-pages/man2/listen.2.html) — 완료 연결의 수락 대기열, `somaxconn`, 미완료 요청의 별도 한도.
- [Python `socket.dup`](https://docs.python.org/3.9/library/socket.html#socket.socket.dup) · [`socket.shutdown`](https://docs.python.org/3/library/socket.html#socket.socket.shutdown) · [Linux close(2)](https://man7.org/linux/man-pages/man2/close.2.html) — 같은 소켓의 디스크립터 복제, 송신 종료와 마지막 참조 해제.
- [Linux IP sysctl](https://docs.kernel.org/networking/ip-sysctl.html) — tcp_tw_reuse의 안전 조건, tcp_fin_timeout, SYN cookies와 연결 대기열.
- [Linux v6.17 tcp.h](https://github.com/torvalds/linux/blob/v6.17/include/net/tcp.h) — TCP_TIMEWAIT_LEN 60초 구현 범위.
