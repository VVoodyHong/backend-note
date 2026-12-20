---
category: "컴퓨터 과학/네트워크 프로그래밍 기초"
tags: ["computer-science", "network", "io멀티플렉싱", "epoll", "논블로킹"]
aliases: ["I/O 멀티플렉싱", "I/O Multiplexing"]
updated: 2026-12-20
---

# I/O 멀티플렉싱 (select/poll/epoll)

## 핵심 정의
서버가 소켓 세 개를 열어 뒀다. 처음에는 첫 번째 소켓에서만 읽을 수 있었는데 그 데이터를 다 읽은 뒤 두 번째 소켓에만 데이터가 왔다. 첫 번째 소켓에서 기다리지 않고 두 번째를 어떻게 찾아낼까?

프로세스는 열어 둔 [[소켓 프로그래밍 기초|소켓]]을 파일 디스크립터(file descriptor, fd)라는 정수로 구분한다. **입출력 멀티플렉싱**(I/O multiplexing)은 스레드 하나가 여러 fd를 함께 감시해 [[#Q. 읽기 준비 통지와 읽기 완료는 어떻게 다를까?|읽기나 쓰기를 시도할 수 있는 대상]]을 찾는 방식이다. `select`, `poll`, Linux의 `epoll`은 감시할 대상을 등록하고 준비 결과를 받는 방법이 다르다.

## 동작 원리 / 구조

### select

```c
int select(int nfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```

- 읽기 준비를 감시할 fd 5·8·11을 `readfds`에 넣는다. `nfds`에는 가장 큰 fd에 1을 더한 **12**를 넘긴다. Linux glibc의 `fd_set`으로는 번호가 `FD_SETSIZE`(1,024) 이상인 fd를 표현할 수 없다.
- `select()`는 준비된 fd만 집합에 남긴다. `timeout`이 가리키는 대기 시간이 0이면 즉시 확인하고 `NULL`이면 시간 제한 없이 기다린다. 다음 호출에서는 원래 감시 집합을 복원하고 대기 시간도 다시 지정한다.

### poll

```c
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

- 같은 fd 5·8·11을 `pollfd` 배열에 넣는다. `nfds`에는 배열 항목 수인 **3**을 넘긴다. `poll()`은 `fd_set`의 번호 제한을 받지 않는다.
- 감시할 조건은 각 항목의 `events`에 남고, 준비 결과는 `revents`에 기록된다. 호출할 때마다 커널이 배열을 훑으므로 항목 수가 늘면 검사 비용도 늘어난다.

첫 호출에서는 5만 읽을 수 있다. 5의 데이터를 모두 읽고 나니 8에 새 데이터가 들어왔다. 대기 시간을 0으로 두고 같은 집합이나 배열을 다시 넘기면 어떻게 될까?

| 두 번째 호출 | 읽기 감시 대상 | 준비된 fd |
|---|---|---|
| `select` 집합 재사용 | 5 | 없음 |
| `select` 원본 복원 | 5, 8, 11 | 8 |
| `poll` 배열 재사용 | 5, 8, 11 | 8 |

첫 행에서 8의 데이터는 그대로 남아 있다. 첫 호출의 결과를 다음 호출의 입력으로 써서 감시 대상에서 8을 빠뜨린 것이다.

### epoll (Linux)

`epoll_ctl()`로 관심 있는 fd와 이벤트를 등록해 두면 `epoll_wait()` 때마다 전체 목록을 보내지 않아도 된다.

아래는 Linux에서 이미 연 `sockfd` 하나를 등록하는 호출 순서다. 관심 플래그를 `event`에 설정하고, 최대 `MAX_EVENTS`개를 받을 배열 `events`와 밀리초 단위의 `timeout`을 준비했다고 가정한다. 반환값과 `errno` 검사, `close()`는 생략했다.

```c
int epfd = epoll_create1(0);
epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &event);  // 한 번만 등록
int n = epoll_wait(epfd, events, MAX_EVENTS, timeout); // 준비된 것만 반환
```

fd 세 개를 계속 감시하고 `epoll_wait()`의 결과 배열 크기는 2로 둔다. 기본 모드에서 [[#준비된 파이프 세 개를 두 칸에 받으면|세 fd에 모두 읽을 데이터가 남아 있다]]고 하자.

| 시점 | `select`·`poll` | Linux `epoll` |
|---|---|---|
| 시작 | 감시 집합이나 배열 전달 | 세 fd의 관심 이벤트 등록 |
| 첫 결과 | 전달한 집합·배열에서 확인 | 최대 2건 반환 |
| 다음 대기 | 감시 범위 다시 전달 | 등록 유지, 반환 대상 순환 |

- Linux 구현은 등록 항목을 레드-블랙 트리(red-black tree)로 관리한다. 소켓의 수신 버퍼에 데이터가 들어오는 등 감시 조건을 충족하면 준비 목록(ready list)에 등록 항목이 올라간다.
- `epoll_wait()`의 타임아웃이 0이면 지금 준비된 항목만 보고 바로 돌아온다. Java 셀렉터에서 같은 의도에는 `selectNow()`를 쓴다. `select(0L)`은 준비될 때까지 기다릴 수 있다.

### Level-Triggered vs Edge-Triggered

Linux `epoll`의 기본 모드는 LT(Level-Triggered)다. 읽을 데이터가 있는 **상태**가 이어지면 같은 fd를 다시 알릴 수 있다. `select`와 `poll`도 이 방식이다. ET(Edge-Triggered, `EPOLLET`)는 준비 상태에 관련된 **변화**를 알리며, 여러 변화가 한 통지로 합쳐질 수 있다.

Linux 7.3.9에서 논블로킹 파이프에 `ABCD`를 한 번 쓰고 쓰기 끝을 열어 뒀다. 첫 통지 뒤 `AB`까지만 읽었다. 타임아웃 0으로 `epoll_wait()`를 한 번 더 호출하고, 그 결과와 관계없이 `read()`를 시도했다.

| 모드 | 두 번째 통지 수 | 읽은 값 |
|---|---:|---|
| LT | 1 | `CD` |
| ET | 0 | `CD` |

ET에서는 두 번째 통지가 **0건**이어도 `CD`가 남아 있었다. 두 모드 모두 `CD`까지 읽은 뒤 한 번 더 읽자 `EAGAIN`이 나왔다. 쓰기 끝은 열려 있지만 지금 읽을 데이터가 없어 기다려야 한다는 뜻이다.

ET에서 `AB`까지만 읽고 다른 연결에 차례를 넘긴다면 자체 준비 목록에 이 fd를 남긴다. 새 통지를 기다리지 않고 `CD`부터 이어 읽기 위해서다.

쓰기 준비 통지도 전송 완료를 뜻하지 않는다. 논블로킹 `write()`가 더 진행하지 못하면 쓰기 준비를 감시한다. [[소켓 프로그래밍 기초#소켓의 읽기·쓰기 결과와 파일 디스크립터|남은 바이트를 모두 쓴 뒤]]에도 LT에서 `EPOLLOUT`을 계속 감시하면 보낼 것이 없어도 반복해서 통지받을 수 있다.

연결을 여는 중이라면 준비 이벤트 뒤에 확인할 값도 다르다. [[소켓 프로그래밍 기초#Q. 논블로킹 연결에서 쓰기 가능하면 성공일까?|논블로킹 연결의 첫 SO_ERROR]]로 접속 결과를 판정한다.

#### 준비된 파이프 세 개를 두 칸에 받으면

Linux 7.3.9에서 파이프 A·B·C 세 개를 감시하고 각각 한 바이트씩 썼다. 쓰기 끝은 열어 둔 채 추가 쓰기는 하지 않았다. `epoll_wait()`의 결과 배열은 앞처럼 두 칸이고 타임아웃은 0이다.

<details>
<summary>첫 호출이 A와 B를 돌려줬다. 둘 다 읽지 않으면 두 번째에는 C만 나올까?</summary>
<p>기본 LT에서는 C와 함께 A도 다시 나왔다. 아래는 호출마다 통지받은 파이프의 이름이다. A와 B를 처음 통지받은 순서까지 고정되는 것은 아니다.</p>
<table>
<thead><tr><th>통지 후 동작</th><th>첫째</th><th>둘째</th><th>셋째</th></tr></thead>
<tbody>
<tr><td>LT · 모두 읽음</td><td>A, B</td><td>C</td><td>없음</td></tr>
<tr><td>LT · 읽지 않음</td><td>A, B</td><td>C, A</td><td>B, C</td></tr>
<tr><td>ET · 읽지 않음</td><td>A, B</td><td>C</td><td>없음</td></tr>
</tbody>
</table>
<p>LT에서 세 파이프가 계속 준비돼 있으면 두 칸씩 순환해 반환한다. ET에서는 처음 두 호출로 준비 통지를 모두 소비했다. 마지막 행의 세 번째 호출은 0건이지만 세 파이프에는 여전히 한 바이트씩 남았다.</p>
</details>

### Thundering Herd와 EPOLLEXCLUSIVE

여러 워커가 리스너 하나를 감시한다고 하자. 연결 한 건에 모두 깨어나도 먼저 `accept()`에 성공한 워커만 그 연결을 가져간다. 이처럼 여러 워커가 불필요하게 깨어나는 현상을 **thundering herd**라고 한다. Linux에서는 워커들이 같은 epoll 인스턴스에서 기다리는지부터 구분한다.

| 리스너 등록 | 연결 한 건의 통지 대상 |
|---|---|
| 한 인스턴스에 `EPOLLET` | 그 인스턴스의 대기자 한 명 |
| 여러 인스턴스에 일반 등록 | 여러 인스턴스가 받을 수 있음 |
| 여러 인스턴스에 `EPOLLEXCLUSIVE` | 하나 이상의 인스턴스 |

Linux 4.5부터 `EPOLLEXCLUSIVE`를 쓸 수 있다. 일반 등록이 섞여 있다면 일반 등록을 한 인스턴스들도 통지를 받는다. `EPOLLEXCLUSIVE`는 `EPOLL_CTL_ADD`에서만 설정하며 함께 쓸 수 있는 플래그가 제한된다. 각 워커에 별도 리스너를 두고 `SO_REUSEPORT`로 연결을 나누면 워커마다 감시하는 소켓 자체가 달라진다.

### 읽기 준비를 받은 뒤 남은 바이트와 EOF 확인하기

macOS 26.7.3에서 파이프에 `CAT`을 쓰고 읽기 준비(`POLLIN`)를 감시했다. 쓰기 끝을 닫기 전에는 `POLLIN`만 보였다. 닫은 뒤에는 쓰는 쪽이 닫혔다는 `POLLHUP`도 함께 왔다.

매번 `poll()` 뒤 최대 2바이트를 읽으면 세 번 중 언제 **스트림의 끝**(end of file, EOF)을 확인할까?

| 쓰기 끝을 닫은 뒤 | `poll()` 반환 이벤트 | `read()` 결과 |
|---|---|---|
| 첫째 | `POLLIN` + `POLLHUP` | `CA` 2바이트 |
| 둘째 | `POLLIN` + `POLLHUP` | `T` 1바이트 |
| 셋째 | `POLLIN` + `POLLHUP` | 0 · EOF |

세 번째 `read()`에서 2바이트를 요청하고 0을 받아 EOF를 확인했다. 이때도 `POLLIN`은 켜졌다. `poll()`은 세 번 모두 1을 반환했다. 이벤트 플래그는 두 개여도 준비 상태를 보고한 fd는 하나다.

Linux 7.3.9에서 같은 파이프를 기본 LT의 `epoll`로 감시하자 처음 두 번은 `EPOLLIN`과 `EPOLLHUP`이 함께 왔다. 세 번째에는 `EPOLLHUP`만 왔고 `read()`가 0을 반환했다. **첫 HUP에서 읽기를 멈추면** 남은 `CAT`을 잃는다.

스트림 소켓에서는 상대가 연결을 닫거나 쓰기 방향을 종료했다는 통지를 `EPOLLRDHUP`으로 받을 수도 있다.

UDP `recvfrom()`이 반환한 `0`은 길이 0인 데이터그램을 받은 결과일 수 있다. [[소켓 프로그래밍 기초#읽기 결과가 0인 세 경우|TCP·UDP·Java 소켓에서 읽기가 0을 반환하는 조건]]을 비교한다.

### kqueue에서 EOF 통지와 남은 바이트를 함께 읽기

macOS 26.7.3의 로컬 TCP 연결에서 송신자가 `CAT`을 보낸 뒤 송신 방향만 종료했다. 수신자는 읽기 필터 `EVFILT_READ`를 한 번만 통지하도록 `EV_ONESHOT`으로 등록하고 한 번에 최대 2바이트를 읽었다.

| 수신자의 동작 | 커널 통지 | 애플리케이션의 읽기 |
|---|---|---|
| 읽기 필터를 등록하고 대기 | `EV_EOF`, `data=3` | `CA` 두 바이트 |
| 등록을 갱신하지 않고 다시 확인 | 통지 없음 | 마지막 `T`가 버퍼에 남음 |
| `EV_ADD`로 읽기 필터 재등록 | `EV_EOF`, `data=1` | `T` 한 바이트. 다음 읽기는 0. |

`EV_EOF`는 이 방향의 입력 종료를 알린다. 남은 양은 통지의 `data`에 들어 있었다. 테스트에서는 마지막 바이트를 읽고 나서 반대 방향으로 보낸 응답 `3`도 송신자에게 도착했다. 이 예처럼 부분 처리 뒤 이어 읽으려면 준비 상태를 유지하거나 해당 필터를 다시 등록한다.

#### 등록을 새로 만들어야 다시 통지되는가?

같은 macOS의 파이프에 `CAT`을 쓰고 쓰기 쪽을 닫았다. 두 플래그 모두 첫 통지를 받아 `CA`까지 읽은 뒤에는 다음 통지가 없었다. 남은 `T`를 두고 `EV_ENABLE`을 보냈을 때 등록 상태가 드러났다.

| 첫 등록 | 통지 뒤 | 다시 받는 방법 |
|---|---|---|
| `EV_ONESHOT` | 삭제 | `EV_ENABLE`은 `ENOENT`. `EV_ADD`로 재등록 |
| `EV_DISPATCH` | 비활성 | `EV_ENABLE`로 활성화 |

두 경로 모두 등록을 복구한 뒤 추가 쓰기 없이 `data=1`을 통지받고 `T`를 읽었다. Linux의 `EPOLLONESHOT`도 항목을 비활성화하며 `EPOLL_CTL_MOD`로 다시 활성화한다.

## 실무 관점
- `select`와 `poll`은 Linux와 macOS 등에서 공통으로 쓸 수 있다. 관심 이벤트를 등록하는 방식에는 Linux의 `epoll`, macOS·BSD의 `kqueue`가 있다. [[#Q. LT에서도 한 번만 통지받도록 설정할 수 있는가?|한 번만 통지받도록 설정했다면]] 다음 읽기를 어느 단계에서 계속할지 정한다.
- Netty나 Tomcat의 이벤트 루프를 쓰면 호출자가 직접 `epoll_wait()`를 호출하지 않아도 된다. 지연을 분석할 때는 커널에서 준비 통지를 기다리는 시간과 통지 뒤 애플리케이션이 처리하는 시간을 구분한다. Java NIO에서는 [[Java NIO#Q. selectNow가 0을 반환해도 읽을 데이터가 남아 있을 수 있는가?|선택 집합에 키가 남은 파이프]]도 확인한다.
- Netty의 `EventLoop`에서 동기 DB 쿼리나 `Thread.sleep`을 기다리면 같은 스레드의 다른 연결도 지연된다. [[Spring WebFlux와 리액티브 스트림#실무 관점|WebFlux에서 블로킹 호출을 별도 실행기에 맡기는 예]]를 보자.
- 부분 쓰기에서는 실제 쓴 바이트 수만큼만 진행한다. 프레임워크의 LT/ET 설정, 연결별 처리량 제한, 재등록 조건을 확인한다.
- **Linux에서는 어느 호출이 실패했는지 먼저 본다.** `strace -e epoll_wait`로는 대기 호출만 보인다. 연결을 받는 `accept()`가 [[소켓 프로그래밍 기초#연결이 왔는데 새 fd를 받지 못한 경우|EMFILE로 실패했다면]] 서버 프로세스의 fd 한도를 본다. 셸의 `ulimit -n`은 그 셸에 적용된 값이다.
- 이미 받은 fd를 `epoll_ctl()`로 등록할 때 `ENOSPC`가 나면 실제 사용자 ID별 전체 등록 상한(`max_user_watches`)을 확인한다. `EPERM`이면 [[소켓 프로그래밍 기초#소켓의 읽기·쓰기 결과와 파일 디스크립터|일반 파일처럼 epoll이 지원하지 않는 대상]]인지 본다.

## 심화 Q&A

### Q. 소켓 하나가 읽기와 쓰기 모두 가능하면 반환값은 1인가, 2인가?
같은 fd를 읽기·쓰기 집합에 넣은 `select()`는 2, 배열 한 칸에 넣은 `poll()`은 1을 반환한다. 소켓에 `A` 1바이트가 도착했고 송신 버퍼에 여유가 있다.

| 호출 | 반환값 | 두 가지 준비 상태를 찾는 곳 |
|---|---:|---|
| `select()` | 2 | 읽기와 쓰기 집합에 각각 같은 fd가 남는다. |
| `poll()` | 1 | 한 배열 원소의 `revents`에 `POLLIN`과 `POLLOUT`이 모두 켜진다. |

`select()`는 결과 집합 전체의 설정 비트 수를, `poll()`은 `revents`가 0이 아닌 **배열 원소 수**를 센다. macOS 26.7.3에서 같은 fd를 두 칸에 넣어 읽기와 쓰기를 따로 감시하자 `poll()`도 2를 반환했다. `A`를 읽은 뒤에는 쓰기만 준비돼 1이었다.

Java의 `Selector.select()`는 준비 연산 집합이 갱신된 키를 센다. [[Java NIO#한 소켓에서 읽기와 쓰기가 모두 준비되면|한 키에 두 연산이 준비돼도 1을 반환한 예]]에서 확인할 수 있다.

### Q. 연결이 많아도 `epoll`의 이점이 작을 때는?
대기할 때마다 거의 모든 연결이 준비돼 있다면 결과를 꺼내 처리할 일도 그만큼 많다. `epoll`이 전체 감시 목록을 매번 전달하고 검사하는 일을 덜어 주는 효과는 유휴 연결이 많을 때 커진다. 실제 비용에는 준비 상태 재검사와 경합도 영향을 준다.

### Q. 워커 한 명에게 여러 연결을 맡기면 언제 유리한가?
연결마다 처리할 일이 짧다면 한 이벤트 루프가 소켓 A·B를 함께 맡아 다음에 쓸 바이트 위치를 다른 워커와 조정할 일을 줄일 수 있다.

A 처리에서 CPU를 50ms 쓰면 이미 준비된 B도 기다린다. 계산을 다른 워커에 넘기거나 연결을 여러 루프에 나누면 병렬 처리할 수 있지만 작업 전달 비용도 든다. [[Java NIO#Q. 서버에 `Selector`와 가상 스레드 중 무엇을 쓸까?|가상 스레드와 Selector에서 A·B를 기다리는 방법]]을 비교해 보자.

### Q. fd 4를 닫고 번호를 재사용했는데 이전 이벤트가 왜 올까?
`dup()`이나 `fork()`로 복제한 fd가 같은 열린 파일 설명(open file description)을 계속 가리키면 원래 fd를 닫아도 이벤트가 올 수 있다. Linux의 `epoll`은 **fd 번호와 열린 파일 설명의 조합**으로 등록을 구분한다.

Linux 7.3.9에서 논블로킹 유닉스 스트림 소켓의 fd 4를 등록하고 `dup()`으로 6을 얻었다. 4를 닫은 뒤 새 소켓도 4를 받아 같은 epoll에 등록했다. 두 등록을 구분하려고 `epoll_event.data`에 각각 101과 202를 넣었다.

```text
기존 소켓에 A 도착 → 통지 101
  fd 4 읽기 → EAGAIN
  fd 6 읽기 → A

새 소켓에 B 도착 → 통지 202
  fd 4 읽기 → B
```

기존 등록을 끝낼 때는 원래 fd가 아직 유효한 동안 `EPOLL_CTL_DEL`로 해제한다. 이미 `epoll_wait()`가 돌려준 묶음에는 해제된 항목이 남아 있을 수 있다. 이벤트를 처리할 때 fd 번호와 함께 어느 연결에 부여한 식별자인지도 확인한다.

### Q. 읽기 준비 통지와 읽기 완료는 어떻게 다를까?
`EPOLLIN`은 읽기를 시도할 준비 상태를 알려 준다. 실제 바이트 수는 이어서 호출한 `read()`로 확인한다.

같은 원리를 macOS 26.7.3의 `poll()`로 확인했다. 논블로킹 유닉스 스트림 소켓에 `OK`를 보냈고, 수신 소켓의 fd를 하나 더 복제했다. 두 경우 모두 원래 fd에 `POLLIN`이 도착했다.

| 통지를 받은 뒤 순서 | 원래 fd에서 읽은 결과 |
|---|---|
| 원래 fd에서 먼저 읽음 | `OK` |
| 복제 fd가 `OK`를 먼저 읽음 | `EAGAIN` |

io_uring에 읽기를 제출했다면 완료 항목에서 그 읽기의 바이트 수나 오류를 받는다. `poll` 연산처럼 준비 상태를 요청할 수도 있으므로, 완료 항목에서 읽어야 할 값은 제출한 연산으로 정한다. [[시스템 콜과 인터럽트#Q. io_uring에서 읽기 네 건을 제출하면 시스템 콜 횟수는 어떻게 달라지는가?|읽기 네 건을 묶어 제출해도]] 읽은 양은 요청마다 확인한다.

### Q. ET에서 한 소켓을 `EAGAIN`까지 계속 읽으면 공정한가?
데이터가 끊임없이 오면 연결 하나가 루프를 독점할 수 있다. 연결별 바이트·작업 예산을 정하고, 아직 처리할 fd를 자체 준비 목록에 남겨 순환한다. 일정량씩만 읽는 루프라면 다음 대기에서 다시 통지받는 LT가 더 단순하다. 통지 횟수와 연결별 대기 시간을 함께 측정한다.

### Q. LT에서도 한 번만 통지받도록 설정할 수 있는가?
기본 LT에 `EPOLLONESHOT`을 더하면 가능하다. 논블로킹 파이프에 `ABCD`를 한 번 쓰고 첫 통지에서 `AB`까지만 읽은 뒤 두 번째 `epoll_wait()`는 0건이었다. `epoll_ctl()`에 `EPOLL_CTL_MOD`를 넘겨 다시 활성화하자 추가 쓰기 없이 1건이 돌아왔고 `CD`를 읽었다. ET와 조합해도 같은 결과였다.

워커가 처리하는 동안 중복 통지를 막을 수 있지만, 부분 처리 뒤 연결을 계속 쓸 예정이라면 재활성화할 시점을 정해야 한다.

## 관련 개념
- [소켓 프로그래밍 기초](소켓%20프로그래밍%20기초.md)
- [Java NIO](../../Java/예외%20처리와%20IO/Java%20NIO.md)
- [Spring WebFlux와 리액티브 스트림](../../Spring/웹%20심화/Spring%20WebFlux와%20리액티브%20스트림.md)
- [시스템 콜과 인터럽트](../운영체제%20심화/시스템%20콜과%20인터럽트.md)
- [파일 시스템 기초](../운영체제%20심화/파일%20시스템%20기초.md) — `dup()`으로 복제한 두 fd는 읽은 위치와 어떤 플래그를 함께 쓸까?

## 참고 자료

- [Linux select(2)](https://man7.org/linux/man-pages/man2/select.2.html) — glibc FD_SETSIZE, 준비 상태 및 반환할 때 fd 집합에 남는 값.
- [Linux poll(2)](https://man7.org/linux/man-pages/man2/poll.2.html) · [Apple poll(2)](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/poll.2.html) — `revents`가 0이 아닌 배열 항목의 수, 이벤트 플래그와 남은 데이터 처리.
- [Linux man-pages 6.19 epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html) — LT/ET, 같은 인스턴스에서의 대기자 깨움, 준비 목록, per-UID 한도 및 fd 등록 키.
- [Linux man-pages 6.19 epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html) — `EPOLLRDHUP`·`EPOLLHUP`의 의미, `EPOLLONESHOT` 재등록, Linux 4.5+ `EPOLLEXCLUSIVE`의 이벤트 전달, 등록 시 `EPERM`과 `ENOSPC`.
- [Linux epoll_wait(2)](https://man7.org/linux/man-pages/man2/epoll_wait.2.html) — 대기 시간 0, 한 호출이 반환하는 이벤트 수의 상한과 이를 초과하는 준비 항목의 순환.
- [Apple kqueue(2)](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/kqueue.2.html) — 읽기 버퍼와 `EV_EOF`, `EV_ONESHOT`의 등록 제거.
- [Apple XNU `sys/event.h`](https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/sys/event.h#L144-L157) — `EV_ADD`, `EV_ENABLE`, `EV_DISPATCH`의 등록·활성화 상태.
- [Linux recv(2)](https://man7.org/linux/man-pages/man2/recv.2.html) — TCP의 EOF와 UDP에서 길이 0인 데이터그램의 수신 결과.
- [Linux io_uring_setup(2)](https://man7.org/linux/man-pages/man2/io_uring_setup.2.html) — 완료 통지 모델과 링 설정.
