---
category: "Spring/웹 심화"
tags: ["spring", "http-client", "webclient", "timeout", "retry", "안정성"]
aliases: ["HTTP 타임아웃", "재시도 예산"]
updated: 2026-12-20
---

# HTTP 호출 타임아웃과 재시도 예산

## 핵심 정의
타임아웃(Timeout)은 특정 단계에서 기다릴 수 있는 시간이다. 연결 풀에서 빈 연결을 기다리는 시간, TCP 연결을 여는 시간, 응답을 읽는 시간은 각각 다른 단계다. 데드라인(Deadline)은 이 단계들과 재시도를 포함해 요청 전체가 끝나야 하는 시점이다.

재시도 예산(Retry Budget)은 추가 시도에 쓸 횟수·시간·부하의 한도다. 실패한 호출을 다시 보내기 전에 호출자에게 남은 시간과 같은 작업을 두 번 실행해도 안전한지 확인한다. 실패율이 높을 때 시도 횟수를 늘리면 상대 서비스가 처리할 부하도 증가한다.

서버 로그에는 503이 남았는데 클라이언트가 재시도하지 않았다. 이때는 [[#503이 먼저 도착했는데 재시도를 건너뛴 경우|응답 본문을 다 읽기 전에 제한 시간이 끝났는지]] 확인한다.

## 동작 원리 / 구조

### 제한을 거는 위치

| 구간 | 무엇을 기다리나? | 놓치기 쉬운 시간 |
|---|---|---|
| 풀 획득 | 빈 연결 | 새 TCP 연결을 열지 않아도 대기 가능 |
| DNS·TCP·TLS | 주소 해석·연결·보안 협상 | 단계마다 타이머가 시작되는 시점이 다름 |
| 응답 읽기 | 첫 응답이나 다음 데이터 | 조금씩 도착하면 전체 수신은 길어짐 |
| 시도별 제한 | 호출 한 번의 완료 | 재시도 때 타이머를 다시 시작할 수 있음 |
| 전체 제한 | 재시도·백오프를 포함한 완료 | 상위 요청 처리와 응답 직렬화에도 여유가 필요함 |

Reactor Netty 1.3.7의 `responseTimeout(Duration)`은 요청 전송 후 응답의 **네트워크 읽기 사이 간격**을 제한한다. 응답 전체 다운로드 시간이나 풀 획득 시간을 뜻하지 않는다. 해당 설정은 기본 미설정이며, TCP 연결 제한 기본 30초·풀 획득 대기 기본 45초와 구별한다. 기본값은 목표 지연 시간에 맞춰 조정한다.

`bodyToMono(...)`는 응답을 하나의 결과로 변환하므로 그 뒤의 `Mono.timeout(...)`으로 결과 대기를 제한할 수 있다. 반면 스트리밍 `Flux.timeout(...)`은 다음 항목 사이의 대기 제한이므로 스트림 전체 수명을 같은 방식으로 제한한다고 해석하면 안 된다.

풀의 `maxLifeTime`은 연결의 재사용에 관여한다. [[HTTP Keep-Alive와 커넥션 풀링#본문을 읽는 중에 연결 수명이 지나면|연결 최대 수명을 넘겨 완료한 다운로드]]에서 본문 수신과 다음 요청의 연결 선택을 따로 확인할 수 있다. HTTP/2는 연결을 이미 확보했어도 [[HTTP Keep-Alive와 커넥션 풀링#HTTP/2 연결의 스트림 자리가 다 찬 경우|활성 스트림 자리]]를 기다리다 마감에 도달할 수 있다.

### 연산자 순서와 예산

다음은 이미 구성된 `WebClient`로 멱등한 조회를 수행하는 예다. 숫자는 설명용이며, 상대 서버의 계약과 지연 분포에 맞춰 정한다.

```java
Mono<String> response = webClient.get()
    .uri("/inventory/{id}", productId)
    .retrieve()
    .bodyToMono(String.class)
    .timeout(Duration.ofMillis(700)) // 한 시도의 결과 대기
    .retryWhen(Retry.backoff(2, Duration.ofMillis(100))
        .maxBackoff(Duration.ofMillis(200))
        .jitter(0.5)
        .filter(error -> error instanceof WebClientResponseException ex
            && (ex.getStatusCode().value() == 502
                || ex.getStatusCode().value() == 503
                || ex.getStatusCode().value() == 504)))
    .timeout(Duration.ofMillis(1800)); // 재시도·백오프를 포함한 전체 대기
```

<details>
<summary>첫 시도가 700ms 제한에 걸리면 이 체인의 retryWhen은 몇 번 다시 시도할까?</summary>
<p><strong>재시도는 0회다.</strong> 시간 초과 오류는 502·503·504만 받는 재시도 필터를 통과하지 않는다. 첫 시도가 서버에 도착했는지는 별도로 확인한다.</p>
<p>503 응답을 <code>WebClientResponseException</code>으로 변환하는 단계까지 700ms 안에 끝나면 남은 시도 횟수와 전체 제한 안에서 백오프 후 다시 호출한다.</p>
</details>

Reactor Core 3.8.7의 가상 시간에서 응답을 모의했다. 시각을 고정하려고 위 코드의 지터를 껐다. 한 시도에 최대 700ms를 주고, 처음 두 시도는 각각 560ms 뒤에 503으로 끝냈다.

```text
구독 후 경과 시간
    0ms  첫 시도 시작
  560ms  503 → 100ms 대기
  660ms  두 번째 시도 시작
1,220ms  503 → 200ms 대기
1,420ms  세 번째 시도 시작
```

세 번째 시도에서 타이머를 새로 시작해도 전체 제한은 그대로다. 전체 1,800ms 중 **남은 시간은 380ms**다.

| 세 번째 시도 | 전체 제한 | 논리 요청 결과 |
|---|---|---|
| 300ms 뒤 결과 도착 | 1,800ms | 1,720ms에 성공 |
| 응답 없음 | 1,800ms | 1,800ms에 전체 제한 만료 |
| 응답 없음 | 없음 | 2,120ms에 시도 제한 만료 |

`Retry.backoff(2, ...)`는 최초 시도에 더해 최대 두 번 재시도한다. Framework 7.1.1과 Reactor Core 3.9.1에서 위 체인을 그대로 구독하고 로컬 서버가 매번 빠르게 오류 본문을 돌려주게 했다.

- 400은 서버 요청 1회 후 `WebClientResponseException.BadRequest`가 전달됐다.
- 503은 서버 요청 3회 후 `Exceptions.isRetryExhausted(error)`가 `true`인 오류가 전달됐다. 마지막 503 예외는 `error.getCause()`에 있었다.

재시도 조건을 넓힐 때는 같은 작업을 다시 보내도 되는지 판단한다. `Retry-After`가 있는 응답은 헤더와 남은 예산을 반영하는 정책을 별도로 구현한다.

전체 `timeout`을 `retryWhen` 앞에만 두면 재구독마다 제한 시간이 다시 시작한다. 논리 요청 전체를 제한하려면 재시도 연산자의 바깥쪽에 제한을 둔다. 타이머는 구독 시 시작하므로 서비스 진입부터 이미 소비한 시간을 포함하려면 남은 예산을 계산해 전달한다.

#### 503이 먼저 도착했는데 재시도를 건너뛴 경우

위 연산자 순서로 로컬 HTTP 서버를 호출했다. Spring Framework 7.1.1과 Reactor Core 3.9.1에서 첫 시도의 503 헤더를 두 번 모두 구독 후 3ms 안에 확인했다. 오류 본문은 두 바이트 `AB`다. 첫 바이트를 바로 보내고 마지막 바이트를 보내는 시점만 바꿨다. 두 번째 요청을 받으면 서버는 200으로 응답한다.

| 마지막 바이트 | 필터가 받은 오류 | 요청 수와 결과 |
|---|---|---|
| 바로 보냄 | 503 예외 | 2회 · 성공 |
| 1초 뒤 보냄 | 시간 초과 | 1회 · 실패 |

기본 `retrieve()`는 오류 본문을 읽어 `WebClientResponseException`을 만든다. 둘째 행에서는 그 예외를 만들기 전에 시도별 700ms 제한이 끝났다. 서버 로그에는 503이 남아도 클라이언트의 재시도 필터는 `TimeoutException`을 받았다.

### Retry-After와 남은 시간

`Retry-After`가 정수라면 **응답을 받은 때부터** 그만큼의 초를 기다린다. HTTP 날짜라면 그 시각까지 기다린다. 위 `Retry.backoff(...)`는 자체 백오프를 사용한다. 헤더를 적용하려면 읽은 값으로 재시도 지연을 계산해야 한다.

서버가 09:00:00 GMT에 503을 보내고, 시계가 맞춰진 클라이언트가 09:00:02에 받았다고 하자. 마감은 09:00:06.500이다. 재시도에는 최소 1초의 예산을 남기는 정책을 적용한다. 날짜 값은 `Sat, 12 Dec 2026 09:00:05 GMT`를 사용한다.

| `Retry-After` 형식 | 시도할 수 있는 시각 | 마감까지 남은 시간과 판단 |
|---|---|---|
| `5` (초) | 09:00:07 | 이미 마감 · 재시도 생략 |
| HTTP 날짜 | 09:00:05 | 1.5초 · 재시도 가능 |

대기한 뒤 다음 시도에 필요한 예산이 남지 않으면 이번 요청에서는 재시도를 생략한다. 업무를 나중에 실행할 수 있다면 별도 작업에 멱등성과 상태 조회를 둔다. 날짜 형식은 시계 차이를 고려하고, 파싱 실패나 너무 큰 값의 처리 정책도 정한다. 다른 출처의 브라우저 코드에서 이 값을 쓴다면 [[Rate Limiting 알고리즘#브라우저에서 Retry-After를 읽는 조건|429의 헤더 노출 조건]]을 확인한다.

### 200을 받은 뒤 다운로드가 시간 초과로 끝나는 경우

서버가 파일 전송을 시작했다는 기록을 DB에 커밋하고 본문 `ABCD`를 보내는 예다. Spring MVC 7.1.0과 Tomcat 11.0.27이 HTTP/1.1 청크 응답을 전송하고, WebClient와 Reactor Netty 1.4.0이 읽었다. 세 요청 모두 클라이언트가 상태 200과 첫 두 바이트 `AB`를 받았다. 클라이언트는 본문 버퍼 사이의 대기를 600ms로 제한했다.

| 서버가 `AB` 뒤에 한 일 | 클라이언트가 관찰한 종료 |
|---|---|
| 나머지 `CD`를 보내고 완료 | `ABCD` 수신, 정상 완료 |
| 전송을 멈추고 대기 | `AB` 수신, 600ms 뒤 시간 초과 |
| 파일 읽기 예외로 전송 종료 | `AB` 수신, 연결의 조기 종료 오류 |

둘째 요청은 클라이언트가 대기를 중단했다. 셋째 요청은 서버 연결이 먼저 끝나 Reactor Netty가 `PrematureCloseException`을 기록했다. 두 파일 모두 불완전하다.

세 요청 모두 전송 **전에 커밋한** 시작 기록이 1건 남았다. 응답 `Flux` 전체가 아직 열린 R2DBC 트랜잭션 안에 있다면, 서버에 전달된 취소가 그 트랜잭션을 롤백할 수 있다. [[Transactional 동작 원리#리액티브 반환과 취소|첫 SSE 이벤트를 받은 뒤의 DB 상태]]

상태 200은 응답 헤더에서 읽은 값이다. 클라이언트에서 파일 수신 완료를 기록할 때는 본문 스트림의 정상 완료까지 확인한다. 이후 요청이 같은 HTTP/1.1 연결을 사용했는지는 [[HTTP Keep-Alive와 커넥션 풀링#HTTP/1.1 연결을 풀에 반환할 수 있는 조건|연결 반납 조건]]으로 이어진다.

JDK 기본 `HttpClient`를 쓸 때는 [[try-with-resources#같은 지연 응답을 JDK 25와 27에서 읽으면|JDK 버전별 요청 시간 제한 범위]]를 확인한다. Reactor Netty 예제의 600ms 제한은 본문 읽기 사이에 적용한다. JDK 26부터 기본 클라이언트의 `HttpRequest.Builder.timeout(...)`은 실행 시작부터 본문 구독 완료까지의 시간을 잰다.

줄을 받는 즉시 처리하는 흐름이라면 재시도 전후에 전달된 줄도 확인한다. [[Spring WebFlux와 리액티브 스트림#부분 응답을 다시 요청하면 어느 줄을 받는가?|부분 응답을 한 번 재시도한 결과]]에서 요청 횟수가 같은 두 체인을 비교했다.

### 바이트가 오는데 줄을 기다리다 시간 초과가 난 경우

같은 `ABCD`를 한 바이트씩 약 220ms 간격으로 보냈다. 본문 타입은 `text/plain`이고 줄바꿈은 없다. Spring WebClient 7.1.1과 Reactor Netty 1.4.1에서 응답 헤더를 받은 뒤 본문 `Flux`에만 `timeout(Duration.ofMillis(400))`을 적용했다.

| 요청한 본문 타입 | 구독자에게 전달된 값 | 결과 |
|---|---|---|
| `DataBuffer` | A → B → C → D | 약 681ms에 마지막 값 수신 |
| `String` | 첫 줄을 받지 못함 | 시간 초과 |

첫 실행에서는 버퍼가 도착할 때마다 다음 요소를 기다리는 400ms가 새로 시작했다. 두 번째 실행에서 기본 문자열 디코더는 줄바꿈이나 본문 끝을 기다렸다. 제한을 빼고 한 번 더 요청하니 약 683ms에 `ABCD`가 한 요소로 전달됐다.

따라서 타이머가 보고 있는 것이 네트워크 읽기인지, 디코더가 완성한 한 줄인지 확인한다. 실제 네트워크에서는 서버가 나눠 쓴 바이트가 한 버퍼에 합쳐질 수도 있다.

#### 같은 400ms를 프록시에도 설정하면

이번에는 HTTP/1.1 서버가 `Content-Length: 4`와 `A`를 바로 쓰고 `B`는 200ms, `CD`는 500ms에 쓰도록 했다. 클라이언트는 위와 같이 본문 요소를 400ms씩 기다린다. 프록시를 거치는 경우에는 NGINX 1.30.9도 `proxy_read_timeout 400ms`로 설정하고 응답 버퍼링과 재시도를 껐다.

모두 200 헤더를 받았다. 표의 시각은 WebClient가 헤더를 받은 뒤부터 잰 대략적인 경과 시간이다.

| 경로와 본문 타입 | 받은 값 | 종료 |
|---|---|---|
| 직접 · 버퍼 | `ABCD` | 500ms에 완료 |
| 직접 · 문자열 | 없음 | 410ms에 시간 초과 |
| 프록시 · 버퍼 | `AB` | 400ms에 연결 종료 |

둘째 행은 `B`까지 와도 줄이 끝나지 않아 구독자가 `TimeoutException`을 받았다. 셋째 행은 `B`를 버퍼로 받았다. **다음 버퍼를 더 기다릴 수 있었는데 왜 연결이 먼저 닫혔을까?**

`B`를 받은 시점을 200ms로 놓고 타이머별 만료 예정 시각을 계산해 보자. 전송에 걸리는 짧은 시간은 생략했다.

```text
  0ms  A 도착 → 둘 다 400ms까지
200ms  B 도착
       버퍼 대기  200 + 400 = 600ms
       프록시     기존 400ms 유지
400ms  프록시가 연결 종료
500ms  서버의 CD 전송 예정 시각
```

클라이언트의 버퍼 대기 한도는 아직 약 200ms 남았다. 클라이언트가 받은 오류는 연결이 도중에 끝났다는 `PrematureCloseException`이었다.

프록시 오류 로그에는 `upstream timed out`이 남았다. [[리버스 프록시#바이트가 올 때마다 읽기 제한이 새로 시작될까?|NGINX가 기존 타이머를 유지한 경우]]다. 셋째 행에서 `B`를 보내는 시각만 330ms로 늦추자 프록시가 만료 시각을 갱신해 약 500ms에 `ABCD`를 모두 받았다.

### 서버가 쓴 시각과 클라이언트가 읽은 시각

주문 진행 이벤트가 늦게 보이면 같은 요청 ID로 아래 세 지점을 맞춰 본다.

| 확인할 지점 | 먼저 볼 신호 |
|---|---|
| Spring MVC | 첫 이벤트 쓰기와 응답 커밋 시각. `onTimeout` 혹은 전송 오류가 있었는지 확인 |
| 프록시 | 서버에서 첫 이벤트 바이트를 받은 시각과 클라이언트에 전달한 시각. 서버 쪽 수신은 제때인데 전달만 늦다면 응답 버퍼링을 확인 |
| 클라이언트 | 실제로 받은 응답 상태와 마지막 본문 진행 시각. 로컬 읽기 제한에 걸렸는지, 본문을 받았는데 이벤트 구분을 기다리는지 확인 |

클라이언트 제한이 1초이고 서버의 비동기 제한이 3초인 예에서, 클라이언트는 서버 타이머가 끝나기 전에 대기를 중단할 수 있다. 서버에서 관찰하는 [[DispatcherServlet 요청 처리 흐름#Servlet 비동기 응답의 타임아웃과 연결 종료|비동기 타임아웃과 쓰기 오류]]를 나눠 확인한다. 프록시를 거치면 [[Nginx 리버스 프록시 설정#호출자가 먼저 닫은 뒤의 업스트림 연결|호출자 종료 뒤 백엔드 연결과 업무 상태]]도 각각 확인한다. 프록시의 읽기 제한이 먼저 끝난 경우에는 [[리버스 프록시#느린 응답이 항상 504가 되지는 않는다|헤더 전달 전후의 결과]]를 본다.

## 실무 관점

### 한 구독자의 제한이 다른 구독자에게도 적용될까?

Reactor Core 3.9.1의 가상 시간으로 원본 `Mono`가 구독 700ms 뒤 `ready`를 보내도록 했다. 대기 한도는 400ms다. 각 체인에서 A는 0ms, B는 350ms, C는 800ms에 같은 객체를 구독한다. 캐시에는 만료 시간을 두지 않았다.

| 시각 | `cache()` 뒤에 제한 | 제한 뒤에 `cache()` |
|---|---|---|
| 0ms | A가 원본 시작 | A가 원본 시작 |
| 350ms | B의 대기 시작 | B가 원본 결과 대기 |
| 400ms | A만 시간 초과 | A·B 모두 시간 초과 |
| 700ms | B가 `ready` 수신 | 원본은 이미 취소됨 |
| 800ms | C가 즉시 `ready` 수신 | C가 즉시 시간 초과 오류 수신 |

- `source.cache().timeout(limit)`은 구독자마다 타이머를 시작한다. A가 기다리기를 멈춰도 캐시가 시작한 원본은 계속된다. B는 350ms만 기다렸다.
- `source.timeout(limit).cache()`는 원본의 시간 초과 오류를 저장한다. B가 기다린 시간은 50ms이고 C는 원본을 다시 호출하지 않았다.

두 체인 모두 원본 구독은 한 번이다. [[Spring WebFlux와 리액티브 스트림#캐시를 재시도 앞에 둘 때와 뒤에 둘 때|재시도가 원본까지 도달하는 조건]]도 같은 방식으로 확인한다.

### 재시도 전에 점검할 부하와 중복

- **중복 실행** — 응답을 못 받았어도 원격 서버가 커밋했을 수 있다. 주문·결제·상태 변경은 [[멱등성 키 설계]]처럼 중복 요청을 구별할 계약이 필요하다. [[멱등성 키 설계#같은 키로 다시 보내도 응답이 달라지는 경우|같은 키의 재시도 응답이 API에 따라 달라지는 예]]에서 처음 받은 오류를 보존하는 방식과 실패한 작업을 이어 실행하는 방식을 비교한다.
- **재시도 위치** — 게이트웨이·서비스·SDK가 각자 재시도하면 시도 수가 곱해질 수 있다. 기본 자동 재시도까지 포함해 한 요청의 실제 시도 수를 측정한다. Reactor Netty도 특정 연결 reset에 한 번 재시도하는 동작을 제공한다.
- **풀 대기** — Reactor Netty 1.3.8에서 `maxConnections`는 연결 수, `pendingAcquireTimeout`은 대기 시간을 제한한다. 대기 요청 수를 제한하는 `pendingAcquireMaxCount`를 `-1`로 두면 줄을 설 수 있는 요청 수에는 상한이 없다.
- **관측** — 풀 대기·연결·응답 지연·시도 횟수·전체 지연을 나눠 본다. 최종 성공률만 보면 재시도가 가린 성능 저하를 놓친다.
- **동기 호출** — `RestClient`의 제한과 취소 효과는 요청 팩토리마다 다르다. [[HTTP Service Client와 선언형 호출#Boot에서 서비스 그룹 등록하기|재고 조회 그룹의 200ms 제한]]도 실제 호출 경로에서 확인한다.
- **DB 작업에도 제한을 둔 경우** — [[트랜잭션 전파와 격리#JDBC 트랜잭션 제한을 확인하는 시점|JDBC 트랜잭션의 제한]]은 JDBC 문장에 남은 시간을 반영한다. 같은 트랜잭션 안에서 실행하는 외부 HTTP 호출에는 별도의 제한이 필요하다.
- **서비스를 연달아 호출하는 경우** — 상위에서 시간 초과를 반환할 때 하위 작업도 실제로 멈추는지 확인한다. [[gRPC#Q. 데드라인을 전달하지 않으면 하위 호출은 언제 끝날까?|동일한 데드라인 오류 뒤 하위 실행이 달라지는 예]]에서는 호출에 넘긴 컨텍스트를 비교한다.

### 0과 1밀리초 미만은 같은 제한일까?

Framework 7.1의 HTTP 클라이언트 지원에서 `Duration.ZERO`는 해당 시간 제한을 끈다. 이전 버전의 Jetty 요청 팩토리나 리액티브 HTTP 서비스 어댑터의 블로킹 제한을 옮길 때는 0의 의미를 다시 확인한다. **양수인 500µs**가 밀리초로 변환되며 0이 되는 경우는 요청 팩토리마다 다르다.

Framework 7.1.1과 Java 25에서 `RestClient`로 120ms 뒤에 `AB`를 보내는 로컬 서버를 호출했다. `SimpleClientHttpRequestFactory`와 `JdkClientHttpRequestFactory`의 `setReadTimeout(Duration)`에 같은 값을 넘겼다.

| 읽기 제한 | Simple | Jdk |
|---|---|---|
| 0 | `AB` 수신 | `AB` 수신 |
| 500µs | 설정 거부 | 요청 중 시간 초과 |
| 500ms | `AB` 수신 | `AB` 수신 |
| −1ms | 설정 거부 | 설정 거부 |

Simple은 0과 1ms 사이의 값을 설정 시 거부한다. Jdk는 500µs를 받아들이지만 요청 중 `toMillis()`가 0을 반환해 0ms 타이머를 건다. 이 실행에서는 `HttpTimeoutException`을 원인으로 한 `ResourceAccessException`이 발생했다. 소켓에 직접 넣은 0은 [[소켓 프로그래밍 기초#남은 시간을 밀리초로 바꿀 때 0의 의미|읽기 제한을 없애는 경우]]도 있다.

## 심화 Q&A

### Q. 1초 읽기 제한을 걸어도 다운로드가 10초 넘게 이어질까?
버퍼를 받을 때마다 1초를 새로 세면 다운로드가 10초를 넘겨도 끝까지 받을 수 있다. WebClient에서 본문 버퍼를 내보내는 `Flux`에 `timeout(Duration.ofSeconds(1))`을 걸었다. 프록시 없이 서버가 첫 바이트를 즉시 보내고 이후 500ms마다 한 바이트씩 총 22바이트를 보내자 **약 10.5초**에 수신이 끝났다.

첫 바이트부터 마지막까지 간격은 21번이다. 각 버퍼가 다음 1초 안에 도착해 `21 × 0.5초` 동안 계속 읽었다. [[#같은 400ms를 프록시에도 설정하면|프록시의 타이머와 본문 요소의 단위]]가 달라지면 같은 전송 간격에서도 중단될 수 있다. 다운로드 전체에 상한이 필요하면 별도 데드라인을 둔다.

### Q. 모든 5xx와 시간 초과를 재시도해도 될까?
오류 코드만으로 실패 시점이나 부수 효과를 알 수 없다. 영구 오류인지, 작업이 이미 반영됐는지, 본문을 다시 전송할 수 있는지, 남은 예산이 있는지를 함께 본다. 멱등한 메서드라도 서버 계약과 클라이언트의 본문 재생 가능성을 확인한다.

### Q. 한 시도에 700ms를 줘도 380ms 만에 멈추는 이유는?
[[#연산자 순서와 예산|세 번째 시도]]가 시작될 때 전체 1,800ms 중 1,420ms를 이미 썼기 때문이다. 개별 시도의 700ms가 지나기 전에 전체 제한이 남은 380ms를 소진한다. 이때 호출자는 대기를 멈추며 더 이상 재시도를 시작하지 않는다. 상위 요청의 응답을 만들 시간도 별도로 남긴다.

### Q. 시간 초과 직후 같은 요청을 보내면 부하가 왜 늘어날까?
원격 작업이 아직 실행 중이면 같은 작업이 겹치고, 풀 대기가 원인이면 대기 요청만 더 늘어난다. 일시적 실패를 재시도할 때는 다음 호출까지 기다리는 시간(백오프, backoff)에 무작위 편차(지터, jitter)를 넣어 같은 순간에 몰리는 요청을 줄인다. 동시 호출 수와 총 시도 수도 제한한다. 필요한 경우 [[서킷 브레이커와 장애 격리]]와 함께 적용한다.

## 관련 개념
- [WebClient와 RestTemplate](WebClient와%20RestTemplate.md)
- [Spring Retry와 재시도 전략](../인프라%20연동/Spring%20Retry와%20재시도%20전략.md)
- [멱등성 키 설계](../../시스템%20설계/대규모%20트래픽%20설계/멱등성%20키%20설계.md)
- [Bulkhead 패턴](../../시스템%20설계/안정성%20패턴/Bulkhead%20패턴.md)
- [서킷 브레이커와 장애 격리](../../시스템%20설계/확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md)
- [인터럽트와 작업 취소](../../Java/동시성과%20멀티스레딩/인터럽트와%20작업%20취소.md) — 호출자가 시간 초과를 받은 뒤에도 첫 요청이 서버에서 실행 중일 수 있다. 취소와 재시도 순서를 비교한다.

## 참고 자료

재시도 조건은 RFC 9110, 클라이언트 처리는 Spring Framework 7.0.9·7.1과 Reactor Core 3.8.7·3.9.1을 기준으로 한다.

Reactor Netty의 제한 기본값은 1.3.7, 풀 대기열은 1.3.8 기준이다. 본문 수신 예제에는 1.4.0·1.4.1을 썼다. 프록시를 거치는 경로는 NGINX 1.30.9에서 비교했다.

### 풀 대기와 연결·응답 제한

- [Reactor Netty 1.3.7 HTTP Client](https://projectreactor.io/docs/netty/1.3.7/reference/http-client.html#timeout-configuration) — 연결·풀·응답 제한의 범위와 기본값.
- [ConnectionProvider 1.3.8 소스](https://github.com/reactor/reactor-netty/blob/v1.3.8/reactor-netty-core/src/main/java/reactor/netty/resources/ConnectionProvider.java) — 대기열 수·시간 한도와 무제한 대기열 설정.
- [Reactor Netty 1.3.8 HttpClient API](https://projectreactor.io/docs/netty/1.3.8/api/reactor/netty/http/client/HttpClient.html) — responseTimeout과 disableRetry.
- [Spring Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes#consistent-handling-of-0-timeouts-in-http-clients) — Spring HTTP 클라이언트의 0·음수·하위 밀리초 타임아웃 처리.
- Framework 7.1.1의 [SimpleClientHttpRequestFactory](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/http/client/SimpleClientHttpRequestFactory.java)와 [JdkClientHttpRequestFactory](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/http/client/JdkClientHttpRequestFactory.java) · [JdkClientHttpRequest](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-web/src/main/java/org/springframework/http/client/JdkClientHttpRequest.java) — 읽기 제한 검증과 실행 중 밀리초 타이머 변환.

### 재시도 조건과 시간 예산

- [RFC 9110 §9.2.2·§10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3) — 멱등성과 자동 재시도 조건, Retry-After의 날짜·초 형식과 응답 수신 기준.
- [기본 상태 처리기](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/DefaultWebClient.java#L535-L536) · [오류 본문 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/DefaultClientResponse.java#L189-L222) — Framework 7.1.1이 오류 응답을 예외로 변환하는 순서.
- [Mono 3.8.7 API](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Mono.html) — timeout과 재구독.
- [Flux 3.8.7 API](https://projectreactor.io/docs/core/3.8.7/api/reactor/core/publisher/Flux.html) — timeout과 재구독.
- [RetryBackoffSpec 3.8.7 API](https://projectreactor.io/docs/core/3.8.7/api/reactor/util/retry/RetryBackoffSpec.html) — 재시도 횟수·필터·백오프·지터.
- [RetryBackoffSpec 3.9.1 소스](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/util/retry/RetryBackoffSpec.java) — 재시도 소진 시 기본 오류와 마지막 시도의 원인 예외.

### 스트리밍·버퍼링과 구독 취소

- [Spring MVC 7.1.0 StreamingResponseBody 처리기](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/StreamingResponseBodyReturnValueHandler.java) — 비동기 작업에서 응답 스트림 쓰기와 완료 후 flush.
- [StringDecoder 7.1.1](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/core/codec/StringDecoder.java) · [Reactor Core 3.9.1 Flux](https://raw.githubusercontent.com/reactor/reactor-core/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Flux.java) — 줄 구분자와 `timeout`의 첫 요소·후속 요소 대기.
- [Reactor Netty 1.4.1의 연결 종료 처리](https://github.com/reactor/reactor-netty/blob/v1.4.1/reactor-netty-http/src/main/java/reactor/netty/http/client/HttpClientOperations.java#L395-L410) · [NGINX 1.30.9 업스트림 읽기](https://github.com/nginx/nginx/blob/release-1.30.9/src/http/ngx_http_upstream.c#L4053-L4058) · [타이머 재등록](https://github.com/nginx/nginx/blob/release-1.30.9/src/event/ngx_event_timer.h#L54-L81) — 본문 수신 중 연결 종료와 버퍼링을 끈 프록시의 읽기 제한.
- Reactor Core 3.9.1 [Mono 캐시](https://github.com/reactor/reactor-core/blob/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/Mono.java#L1872-L1889) · [시간 초과 처리](https://github.com/reactor/reactor-core/blob/v3.9.1/reactor-core/src/main/java/reactor/core/publisher/FluxTimeout.java#L294-L302) — 최초 구독이 시작한 원본과 대기 제한에 따른 상위 구독 취소.
