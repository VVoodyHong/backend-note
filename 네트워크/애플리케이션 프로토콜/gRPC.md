---
category: "네트워크/애플리케이션 프로토콜"
tags: ["network", "grpc", "protocolbuffers", "rpc", "http2", "msa"]
aliases: ["Protobuf"]
updated: 2026-12-20
---

# gRPC

## 핵심 정의
gRPC는 다른 서버가 제공하는 메서드를 클라이언트 코드에서 호출하게 해 주는 원격 프로시저 호출(Remote Procedure Call, RPC) 프레임워크다. Google에서 시작한 CNCF의 오픈소스 프로젝트다.

기본적으로 Protocol Buffers(protobuf)의 `.proto` 파일에 메서드와 메시지를 정의한다. 여기서 생성한 클라이언트 객체를 **스텁**(stub)이라고 한다. 스텁의 `GetOrder`로 주문 42와 43을 조회한다. HTTP/2에서 [[#HTTP/2 매핑|두 응답의 상태 코드가 모두 200]]이어도 한 호출에서만 주문을 받을 수 있다.

## 동작 원리 / 구조

### 개발 흐름

`order.proto`의 `GetOrder`는 `OrderRequest`로 주문 번호 하나를 받는다. 이 예제의 서버는 42번이면 주문 응답에 상태 `READY`를 담고, 43번은 없는 주문이므로 `NOT_FOUND`로 호출을 끝낸다. 첫 실습에서는 `GetOrder`만 구현한다. 나머지 세 메서드는 [[#4가지 통신 방식|여러 메시지를 보내는 방향]]에 따라 `stream`의 위치가 다르다.

```protobuf
syntax = "proto3";

message OrderRequest { int64 id = 1; }
message OrderResponse {
  int64 id = 1;
  string status = 2;
}
message OrderQuery {}
message ItemRequest { int64 id = 1; }
message UploadSummary { int32 count = 1; }
message ChatMessage { string text = 1; }

service OrderService {
  rpc GetOrder(OrderRequest)
      returns (OrderResponse);
  rpc StreamOrders(OrderQuery)
      returns (stream OrderResponse);
  rpc UploadItems(stream ItemRequest)
      returns (UploadSummary);
  rpc Chat(stream ChatMessage)
      returns (stream ChatMessage);
}
```

Python에서 `grpcio`와 `grpcio-tools` 1.80.1을 설치하고 `order.proto`가 있는 디렉터리에서 실행했다.

```sh
python3 -m grpc_tools.protoc -I. \
  --python_out=. --grpc_python_out=. order.proto
```

컴파일러가 만든 `order_pb2.py`에는 직렬화·역직렬화에 쓸 메시지 타입이, `order_pb2_grpc.py`에는 서버 구현에 쓸 기반 클래스와 클라이언트 스텁이 있다.

**서버 구현.** 생성한 파일 옆에 `orders.py`를 만든다. 주문이 없으면 `abort()`가 해당 RPC를 오류로 끝낸다.

```python
from concurrent.futures import ThreadPoolExecutor
import grpc
import order_pb2 as msg
import order_pb2_grpc as api

class Orders(api.OrderServiceServicer):
    def GetOrder(self, request, context):
        if request.id != 42:
            context.abort(grpc.StatusCode.NOT_FOUND, "missing")
        return msg.OrderResponse(id=42, status="READY")
```

**클라이언트에서 결과 확인.** 같은 파일에 이어 쓴다. 로컬 실습용 서버가 `127.0.0.1`의 빈 포트에서 TLS 없이 요청을 받는다. `timeout=2`는 각 호출의 기한을 2초 뒤로 정한다.

```python
server = grpc.server(ThreadPoolExecutor(max_workers=2))
api.add_OrderServiceServicer_to_server(Orders(), server)
port = server.add_insecure_port("127.0.0.1:0")
server.start()
try:
    with grpc.insecure_channel(f"127.0.0.1:{port}") as channel:
        stub = api.OrderServiceStub(channel)
        for n in (42, 43):
            try:
                request = msg.OrderRequest(id=n)
                print(n, stub.GetOrder(request, timeout=2).status)
            except grpc.RpcError as error:
                print(n, error.code().name)
finally:
    server.stop(0).wait()
```

`python3 orders.py`를 실행하면 `42 READY`와 `43 NOT_FOUND`가 차례로 출력된다. `READY`는 주문 응답의 `status` 필드에서 읽었다. 43번에는 응답 메시지가 없어 `RpcError`에서 [[#HTTP/2 매핑|호출이 끝난 상태]]를 읽었다.

### 4가지 통신 방식
| RPC 방식 | 메시지 방향과 개수 | 주문 서비스의 예 |
|---|---|---|
| Unary | 요청 1개, 응답 1개 | `GetOrder`로 주문 한 건 조회 |
| Server streaming | 요청 1개, 응답 스트림 | `StreamOrders`로 주문을 차례로 수신 |
| Client streaming | 요청 스트림, 응답 1개 | `UploadItems`로 여러 항목을 보낸 뒤 요약 수신 |
| Bidirectional streaming | 요청·응답이 각각 스트림 | `Chat`에서 양쪽이 독립적으로 메시지를 전송 |

#### 요청 전송을 끝내고 응답을 받는 경우

gRPC-Go 1.85.0의 양방향 스트림으로 `order-42`, `order-43`을 보냈다. 서버는 요청 전송이 끝났다는 신호(`EOF`)를 읽으면 `ACK 2`를 보낸다. 이 문자열의 2는 앱이 받은 주문 ID 개수다.

| 두 주문을 보낸 뒤 클라이언트가 한 일 | 서버가 읽은 마지막 상태 | 클라이언트 결과 |
|---|---|---|
| `CloseSend()` | 요청 방향 `EOF` | `ACK 2` · 최종 `OK` |
| 호출의 context 취소 | `CANCELED` | 응답 본문 없이 `CANCELED` |

`CloseSend()`는 **이 RPC의 요청 방향**만 닫는다. 클라이언트는 응답과 최종 상태를 읽을 수 있다. 호출을 취소한 경우 이 서버는 집계 응답을 보내지 않았다. [[3-way handshake와 4-way handshake#Q. 왜 연결 종료는 4단계인데 연결 수립은 3단계로 끝나는가?|세 바이트를 쓰고 송신만 닫은 예]]는 **TCP 연결**의 한 방향을 닫았다는 점이 다르다.

### HTTP/2 매핑

gRPC의 HTTP/2 전송에서는 RPC의 **한 번의 시도**에 스트림 하나를 사용한다. 같은 호출을 [[#재시도와 스트리밍의 완료 경계|재시도하면 새 스트림을 연다]]. `GetOrder`의 요청 헤더에는 `POST /OrderService/GetOrder`와 `application/grpc+proto` 같은 콘텐츠 유형을 넣는다. 호출 기한을 지정했다면 남은 시간은 `grpc-timeout`으로 전달한다. 이어서 길이 접두어가 붙은 `OrderRequest`를 DATA로 보낸다.

로컬 gRPC-Go 1.85.0 서버에 있는 42번과 없는 43번을 같은 메서드로 조회해 응답 프레임을 확인했다.

```mermaid
---
config:
  sequence:
    messageMargin: 19
    mirrorActors: false
---
sequenceDiagram
    accTitle: HTTP 200을 받은 주문 RPC의 성공과 즉시 실패
    accDescr: 정상 조회는 HTTP 200 헤더, 주문 응답 DATA, 상태 0인 트레일러 순이다. 주문이 없으면 메시지 없이 HTTP 200과 상태 5를 같은 헤더 블록에 보낼 수 있다. 두 경로 모두 gRPC 상태가 있는 헤더에서 응답 스트림을 끝낸다.
    participant C as 클라이언트
    participant S as 서버
    C->>S: HEADERS · GetOrder
    C->>S: DATA · 주문 조회
    alt 주문 42 · 성공
        S-->>C: HEADERS · HTTP 200
        S-->>C: DATA · 주문 응답
        S-->>C: Trailers · 상태 0
    else 주문 43 · 없음
        S-->>C: Trailers-Only<br/>HTTP 200 · 상태 5
    end
```

두 응답의 HTTP 상태는 `200`이다. `grpc-status`가 0인 42번은 조회 성공, 5인 43번은 `NOT_FOUND`다. 즉시 오류를 보내는 `Trailers-Only` 응답은 메시지 DATA 없이 첫 HEADERS 블록에 HTTP 상태와 gRPC 상태를 함께 담는다. 두 경우 모두 마지막 헤더의 `END_STREAM`으로 응답이 끝난다. 프록시가 [[#Q. HTTP 상태와 gRPC 상태가 다르면 무엇을 읽는가?|gRPC 상태 없이 HTTP 오류를 보냈을 때]]는 클라이언트가 매긴 상태를 확인한다.

gRPC는 기본적으로 호출 기한(deadline)을 설정하지 않는다. 호출자가 정한 기한에는 [[#연결 준비를 기다리는 시간도 RPC 기한에 포함된다|연결 준비를 기다리는 시간]]도 포함된다. Java와 Go에서 기한과 취소 신호가 이어지려면 [[#Q. 데드라인을 전달하지 않으면 하위 호출은 언제 끝날까?|하위 호출에 전달한 요청 문맥]]도 확인한다. 이미 커밋한 DB 변경이나 외부 작업의 결과는 따로 확인한다.

## 실무 관점

### 압축한 요청도 수신 크기 제한에 걸릴까?

gRPC-Go 1.85.0 서버에 `grpc.MaxRecvMsgSize(1024)`를 설정했다. 로컬 unary RPC의 문자열 필드를 한 바이트 늘리면 직렬화한 Protobuf 크기가 1,024에서 1,025바이트가 된다. 두 요청을 gzip으로 보냈고, 클라이언트의 송신 통계와 서버 핸들러 호출 횟수를 확인했다.

두 메시지 모두 gzip 압축 후 32바이트였다. 서버는 두 번째 요청에 `RESOURCE_EXHAUSTED`를 반환했다.

| 압축 전 크기 | RPC 결과 | 핸들러 |
|---|---|---:|
| 1,024바이트 | `OK` | 1회 |
| 1,025바이트 | 한도 초과 | 0회 |

두 메시지 모두 gRPC의 5바이트 접두어까지 포함하면 37바이트다. 첫 요청은 압축을 끈 경우에도 메시지 1,024바이트로 통과했다. 두 번째 요청의 실패는 gzip을 쓰면 압축 해제 뒤, gzip을 끄면 수신 메시지 길이를 읽을 때 발생했다. 작은 전송량을 보고 한도를 넘지 않았다고 판단하기 전에 어느 쪽의 수신 한도인지와 압축 해제 뒤 메시지 크기를 함께 확인한다.

### 재시도와 스트리밍의 완료 경계

gRPC 클라이언트가 **초기 응답 헤더**를 받으면 그 호출은 내장 재시도 관점에서 확정된다. 업무 데이터가 DB에 커밋됐다는 뜻은 아니다. gRPC-Go 1.85.0에서 같은 메서드에 `UNAVAILABLE` 재시도 정책을 적용한 뒤 서버 응답만 바꿨다.

| 서버의 첫 시도 | 클라이언트의 동작 |
|---|---|
| 초기 헤더 없이 `Trailers-Only`로 실패 | 호출 이력을 새 스트림에서 재생 |
| `SendHeader` 후 같은 상태로 실패 | 첫 시도의 오류를 반환 |

명시적 정책이 없으면 위 상태 코드 자체가 재시도를 지시하지 않는다. 다만 서버 앱이 처리하지 않았다고 판단할 수 있는 일부 전송 실패에는 별도의 투명 재시도가 가능하다.

서버는 `Trailers-Only`의 `grpc-retry-pushback-ms`로 재시도 대기 시간(밀리초)이나 중단을 알릴 수 있다. gRPC-Go 1.85.0에서 첫 호출을 포함해 최대 두 번 시도하도록 하고 첫 백오프는 80ms로 정했다. 주문 서비스의 첫 응답은 `UNAVAILABLE`이고 두 번째 호출은 성공하도록 했다.

| 첫 응답의 재시도 지시 | 서버가 받은 호출 | 호출 결과 |
| --- | ---: | --- |
| 없음 | 2 | 설정된 백오프 범위에서 재시도해 성공 |
| `200` | 2 | 약 200ms 뒤 재시도해 성공 |
| `-1` | 1 | 즉시 `UNAVAILABLE` 반환 |
| `200` · 전체 기한 90ms | 1 | 대기 중 `DEADLINE_EXCEEDED` |

같은 양수 값을 보내도 첫 상태가 재시도 대상이 아닌 `INVALID_ARGUMENT`이면 시도는 한 번이었다. 서버 지시는 클라이언트 정책과 남은 기한 안에서 적용된다.

<details>
<summary>주문 42를 받은 뒤 스트림이 끊겼다. 같은 요청을 다시 보내면 43부터 올까?</summary>
<p>이 예에서는 <strong>42를 다시 받았다.</strong> 앞의 코드에 선언만 했던 <code>StreamOrders</code>를 별도로 구현해 주문 42 한 건을 보내고 <code>UNAVAILABLE</code>로 종료했다. Python gRPC 1.80.1 클라이언트는 첫 메시지에서 42를 읽고 다음 메시지를 기다릴 때 오류를 받았다. 새 호출에서도 서버는 첫 주문부터 보냈다.</p>
</details>

호출의 최종 실패는 이미 받은 메시지를 취소하지 않는다. [[Spring Retry와 재시도 전략#첫 구독에서 이미 받은 주문은 어떻게 될까?|Flux를 다시 구독한 호출자]]도 첫 주문을 두 번 받았다. 처리한 주문 ID, 다시 시작할 커서, 중복 수신 시의 처리 규칙을 서비스 계약으로 정하고 남은 deadline을 확인한다. 쓰기 RPC도 상태 코드만으로 재실행의 안전성을 판단할 수 없다.

스트림에 쓰기를 넘긴 것은 네트워크 전송이나 상대 업무 처리의 완료를 뜻하지 않는다. 양쪽이 읽기를 멈춘 채 대량 쓰기만 기다리면 흐름 제어로 교착될 수 있으므로 읽기·쓰기를 함께 진행하고 대기 버퍼를 제한한다. 실제 수신·처리 확인이 필요하면 애플리케이션 응답 계약으로 표현한다.

### 배포한 서버가 어떤 포트에서 호출을 받는가?

Spring Boot 4.2.0의 `spring-boot-starter-grpc-server`는 기본적으로 Netty에서 9090 포트를 연다. 서블릿 컨테이너로 전환하려면 `grpc-netty`를 제외하고 `grpc-servlet-jakarta`를 넣은 뒤 해당 웹 서버에서 HTTP/2를 켠다. 이 구성의 포트는 `server.port`가 결정한다.

배포 후에는 서비스와 헬스체크가 실제로 연결하는 포트를 대조한다. 포트까지 연결됐어도 [[#서비스 상태와 연결 상태|주문 서비스가 호출을 받을 준비가 됐는지]]는 따로 확인한다.

### 연결 준비를 기다리는 시간도 RPC 기한에 포함된다

`WaitForReady`를 켜면 채널이 일시적 연결 실패 상태(`TRANSIENT_FAILURE`)여도 기한 안에서 준비를 기다린다. gRPC-Go 1.85.0에서 첫 연결 시도가 실패해 채널이 이 상태일 때 주문 서비스의 `Health/Check`를 호출했다. 클라이언트 쪽에 별도 헬스 검사 정책은 없었다.

| 호출 조건 | 클라이언트 결과 | 서버 수신 |
|---|---|---|
| 기본 호출 | `UNAVAILABLE` | 0건 |
| 준비 대기 · 90ms 내 연결 불가 | `DEADLINE_EXCEEDED` | 0건 |
| 준비 대기 · 2초 내 연결 복구 | `OK`, 본문 `NOT_SERVING` | 1건 |

마지막 실행에서는 전송 채널이 `READY`가 된 뒤 요청을 보냈다. 이때도 [[#서비스 상태와 연결 상태|주문 서비스가 요청을 받을 준비가 됐는지]] 묻는 검사 결과는 `NOT_SERVING`이었다. 작업을 오래 기다려도 되는 배치에 사용한다면 RPC 기한과 동시에 대기할 호출 수도 함께 정한다.

### 바이너리 호환성과 JSON 중계 경로는 따로 검증한다

[[#개발 흐름|주문 응답]]에 `string tracking_code = 3;`을 추가했다. 신버전에서 주문 42의 상태 `READY`와 운송장 번호 `T42`를 보냈다. 구버전 중계기는 필드 1과 2만 안다. Python Protobuf 6.33.6에서 같은 주문을 구버전 중계기로 보냈다가 신버전에서 다시 읽었다.

| 구버전이 받은 형식 | 중계 방식 | 신버전에서 읽은 운송장 번호 |
|---|---|---|
| 바이너리 | 읽은 메시지를 바이너리로 다시 씀 | `T42` |
| 바이너리 | ProtoJSON으로 변환 | 빈 문자열 |
| ProtoJSON | 기본 파싱 | `ParseError`로 중단 |
| ProtoJSON | 모르는 필드를 무시하고 바이너리로 씀 | 빈 문자열 |

첫 행에서는 구버전이 모르는 필드도 바이트로 보존했다. 두 번째 행에서는 구버전이 JSON으로 내보낸 값이 `{"id":"42","status":"READY"}`뿐이었다. 아는 필드만 하나씩 복사해 새 메시지를 만들어도 이 정보를 잃을 수 있다. 구버전 중계 뒤에는 갱신 API가 새 필드를 빈 값으로 덮어쓰는지도 확인한다.

`oneof`에 선택지를 추가하면 구버전은 새 필드를 보존하면서도 알려진 선택이 없다고 보고할 수 있다. 이때 기본 선택지를 채우면 두 값이 모두 전송될 수 있다. Go protobuf 1.36.12에서 두 선택지의 순서를 바꾸자 신버전은 각각 마지막 선택지를 적용했다.

ProtoJSON에서 새 enum 이름은 구버전 파서가 거부하거나 무시할 수 있다. 정수 enum 값을 보내는 계약에서도 구버전 업무 코드가 모르는 값을 어떻게 처리할지 정한다.

#### 주문 번호 42는 왜 JSON 문자열이 됐을까?

위 `OrderResponse.id`는 `int64`다. ProtoJSON은 64비트 정수를 기본적으로 십진 문자열로 출력한다. Python Protobuf 6.33.6으로 주문 42를 변환하면 `"id": "42"`가 된다.

Node.js 26.5.0에서는 `"9007199254740992"`와 `"9007199254740993"`도 서로 다른 문자열이다. 중계기가 이를 JSON 숫자로 바꾸면 [[분산 ID 생성#큰 정수 ID는 JSON 전달 경로의 정밀도도 확인한다|두 ID가 같아져 다음 페이지에서 주문 하나가 빠질 수 있다]].

#### 같은 주문 메시지의 필드 순서를 바꾸면

[[#개발 흐름|OrderResponse]]처럼 주문 ID `42`를 필드 1, 상태 `READY`를 필드 2에 담은 두 바이너리를 만들었다. 세로줄은 필드의 경계다.

```text
필드 1, 2 순서
08 2a | 12 05 52 45 41 44 59

필드 2, 1 순서
12 05 52 45 41 44 59 | 08 2a
```

Java Protobuf 4.33.1에서 둘을 읽으면 같은 주문 메시지가 된다. 받은 바이트의 SHA-256은 달랐다. 같은 라이브러리로 다시 직렬화하면 두 결과의 바이트도 같았다. 여러 구현과 버전에서 사용할 정규 형식이 필요하면 별도 계약으로 정한다. 업무 중복을 판별한다면 [[멱등성 키 설계#같은 결제를 다른 JSON 바이트로 재전송한 경우|비교할 업무 필드와 표현을 정한 예]]를 참고한다.

### 기본값으로 변경하는 요청에는 필드 존재 여부가 필요하다

proto3의 기본형 단일 필드에서 `optional`을 생략하면 암시적 존재(implicit presence)를 사용한다. 예를 들어 `bool enabled`는 미전달과 명시적인 `false`를 구분하지 못하고, 기본값은 직렬화와 `mergeFrom`에서 생략된다. 기존 값이 `true`인 자원에 이 메시지를 그대로 병합하면 `false`로 끄려던 요청이 반영되지 않을 수 있다.

```protobuf
syntax = "proto3";
message UpdateNotificationRequest {
  optional bool enabled = 1;
}
```

이 선언에서는 `false`를 명시하면 값과 함께 필드가 있었다는 정보도 전송한다. Python Protobuf 6.33.6에서 표의 각 행마다 `enabled=true`인 수신 객체를 새로 만들고, 받은 메시지를 `MergeFrom`으로 병합했다. 구버전 중계기는 같은 필드를 `bool enabled = 1;`로 읽고 다시 직렬화했다.

| 보낸 값과 경로 | 수신한 바이트(16진수) | 병합 결과 |
|---|---|---|
| 생략 · 직접 | 없음 | `true` |
| `false` · 직접 | `08 00` | `false` |
| `false` · 구버전 경유 | 없음 | `true` |
| `true` · 구버전 경유 | `08 01` | `true` |

셋째 행에서도 송신자는 처음에 `08 00`을 보냈다. 구버전은 필드 1을 알고 값을 `false`로 읽지만, 다시 쓸 때 기본값을 생략한다. 수신자는 필드가 없는 요청을 받으므로 기존 `true`가 남는다. 둘째 행에서 `false`로 바뀐 객체에 이어서 병합했다면 `false`가 남는다. [[#바이너리 호환성과 JSON 중계 경로는 따로 검증한다|모르는 필드가 보존되는 경우]]와 차이가 생기는 지점이다.

갱신 API는 명시적 존재 여부나 `FieldMask`로 변경 대상을 정하고, 미전달·기본값 설정·초기화의 의미를 구분한다. `optional`을 도입할 때는 구버전이 중간에 있는 배포 순서로도 검증한다.

### 서비스 상태와 연결 상태

`grpc.health.v1.Health`의 `Check`는 한 번만 묻고 `Watch`는 이후 상태 변경도 받는다. `Check`의 RPC가 `OK`여도 본문은 `NOT_SERVING`일 수 있다. [[AWS 핵심 컴퓨트와 네트워크 서비스#gRPC 헬스체크에서 준비 상태와 상태 코드를 구분한다|ALB의 상태 코드 비교]]처럼 관측자가 어느 값을 검사하는지 확인한다.

- gRPC-Go 1.85.0의 `health.Server`에서 서비스 이름을 비우면 초기 상태는 `SERVING`이다. 이름을 지정해 등록한 주문 서비스의 상태는 따로 설정한다.
- 미등록 이름에 대한 `Check`는 `NOT_FOUND`로 끝난다. `Watch`는 먼저 `SERVICE_UNKNOWN`을 보낸 뒤 같은 스트림에서 새 상태를 보낼 수 있다.

gRPC keepalive의 HTTP/2 PING은 연결 상대가 응답하는지 확인한다. PING 응답을 받아도 같은 연결에서 호출하는 주문 서비스는 `NOT_SERVING`일 수 있다. 서버의 허용 정책을 넘는 PING에 `too_many_pings`를 담은 GOAWAY를 받을 수도 있으므로 서버와 중간 프록시의 정책을 같은 경로에서 확인한다.

클라이언트가 `healthCheckConfig.serviceName`과 상태 확인을 지원하는 정책을 설정하면, 전송 연결이 살아 있어도 지정한 서비스가 `SERVING`인 백엔드만 선택할 수 있다. gRPC-Go 1.85.0에서는 `round_robin`으로 이 경로를 사용할 수 있다. 서버가 전송을 닫기 전에 `NOT_SERVING`을 알리더라도 이미 배정된 호출의 처리는 별도 종료 단계에서 정리한다.

### 서버 종료 유예와 진행 중인 핸들러

gRPC-Go의 `GracefulStop()`은 새 RPC를 받지 않고 진행 중인 RPC가 끝나기를 기다린다. 종료 유예가 끝나면 다른 고루틴에서 `Stop()`을 호출해 전송을 닫을 수 있다. 이때 `Stop()`이 반환하면 **핸들러도 끝난 걸까?**

로컬에서 `Check` RPC 한 건을 실행했다. 핸들러가 취소 신호를 받아도 별도 신호를 주기 전에는 반환하지 않도록 했다. 기본 서버 설정에서 `GracefulStop()`으로 리스너가 닫힌 뒤 `Stop()`을 호출했다. 핸들러를 풀어 주기 전까지 `Stop()`이 반환했는지 비교했다.

| 종료 시작 직전 | 1.84.0 | 1.85.0 |
|---|---|---|
| 클라이언트 연결 유지 | 반환 | 반환 |
| 클라이언트가 먼저 연결 종료 | 대기 | 반환 |

둘째 행의 1.84.0에서는 연결 정리가 끝난 뒤 `GracefulStop()`이 서버 잠금을 쥔 채 핸들러를 기다렸다. `Stop()`도 같은 잠금이 필요했다. 1.85.0에서는 핸들러를 기다리는 동안 잠금을 놓는다.

네 경우 모두 `GracefulStop()`은 핸들러를 풀어 준 뒤에야 반환했다. 전송을 강제로 닫아도 앱 고루틴은 남을 수 있다. DB 호출이나 후속 작업에도 요청 문맥의 취소 신호를 전달하고 실제 종료를 확인한다.

## 심화 Q&A

### Q. 내부 API에서 gRPC를 선택하면 어떤 계약을 공유할 수 있는가?
서비스끼리 `.proto`를 공유하면 생성한 코드로 컴파일 시점에 요청·응답 타입을 검사할 수 있다. 두 버전을 따로 배포한다면 [[#바이너리 호환성과 JSON 중계 경로는 따로 검증한다|구버전 중계기가 새 필드를 보존하는지]]도 시험한다. HTTP/2 연결 하나에서 여러 RPC를 처리할 수 있다. 응답을 여러 번에 걸쳐 받는 내부 호출에는 스키마에 선언한 스트리밍을 쓸 수 있다.

Protobuf는 필드 이름 대신 번호를 써서 전송량을 줄일 수 있다. 메시지 구조, 압축, 언어별 라이브러리에 따라 크기와 변환 비용은 달라진다. 공개 API는 외부 클라이언트가 스키마를 받아 갱신할 수 있는지도 함께 본다.

### Q. 브라우저는 gRPC-Web에서 마지막 호출 상태를 어떻게 읽는가?
gRPC-Web은 응답 본문의 마지막 프레임에 트레일러를 담아 호출 상태를 알릴 수 있다. 브라우저의 `fetch`나 `XMLHttpRequest`로는 일반 gRPC 응답 끝의 HTTP/2 트레일러를 직접 읽기 어렵기 때문이다. 메시지가 없는 즉시 오류는 첫 헤더에 상태를 담아 끝낼 수 있다.

서버가 gRPC-Web을 직접 지원하면 브라우저용 라이브러리로 그 서버를 호출한다. 일반 gRPC만 지원하는 백엔드 앞에서는 Envoy 같은 프록시가 두 방식을 변환한다.

### Q. 서버를 늘렸는데 기존 gRPC 호출은 왜 한 서버에 계속 가는가?
L4 로드밸런서는 새 TCP 연결을 만들 때 대상을 고른다. gRPC 클라이언트가 같은 HTTP/2 연결로 계속 RPC를 보내면, 서버를 추가해도 기존 연결의 요청은 기존 대상에 간다.

`MAX_CONNECTION_AGE`로 새 연결을 맺는 시점을 마련할 수 있다. 요청마다 대상을 선택해야 한다면 클라이언트 측 로드밸런싱이나 Envoy·Istio처럼 HTTP/2 스트림을 라우팅하는 L7 프록시를 사용한다.

### Q. protobuf 필드 번호를 잘못 다루면 어떤 장애로 이어지는가?
같은 번호와 타입을 다른 의미로 재사용하면 **파싱에 성공해도 잘못된 값**을 읽을 수 있다. [[#같은 주문 메시지의 필드 순서를 바꾸면|주문 42의 바이너리]]에는 `status`라는 이름 없이 2번 필드에 문자열 `READY`가 들어 있다. 새 코드가 같은 2번을 `string tracking_code = 2;`로 선언하자 운송장 번호를 `READY`로 읽었다.

상태 필드를 제거한 다음 버전에서는 번호와 이름을 예약하고 운송장에는 새 번호를 준다.

```protobuf
message OrderResponse {
  int64 id = 1;
  reserved 2;
  reserved "status";
  string tracking_code = 3;
}
```

이 선언으로 이전 주문을 읽으면 운송장 번호는 빈 문자열이다. `tracking_code`를 다시 2번으로 바꾸자 `protoc`가 예약 번호 사용을 컴파일 단계에서 거부했다.

### Q. 데드라인을 전달하지 않으면 하위 호출은 언제 끝날까?
상위 호출의 기한(deadline)을 전달하지 않으면 상위 호출자가 기다리기를 그만둔 뒤에도 하위 서비스가 작업을 계속할 수 있다. gRPC-Go 1.82.1에서 A가 B를 호출할 때 350ms를 주고, B는 120ms를 쓴 뒤 처리에 600ms가 필요한 C를 호출했다.

A가 정한 기한에서 B의 처리 시간만 빼면 `350 − 120 = 230ms`다. 실제로는 요청을 전달하는 동안에도 시간이 흐른다. B가 C를 호출할 때 수신 요청의 `ctx`(타입 `context.Context`)를 넘긴 경우와 `context.Background()`로 새로 시작한 경우를 비교했다.

| B가 넘긴 문맥 | C가 받은 기한 | C의 작업 |
|---|---|---|
| 요청 문맥 | 약 225ms 남음 | `ctx.Done()`을 받아 중단 |
| 새 문맥 | 기한 없음 | 600ms 작업 완료 |

A는 두 번 모두 약 350ms 뒤 `DEADLINE_EXCEEDED`를 받았다. Go 클라이언트는 넘겨받은 요청 문맥에 기한이 있을 때만 남은 시간을 `grpc-timeout`에 담는다.

C의 핸들러는 받은 취소 신호가 실제 작업 종료로 이어지도록 처리해야 한다. [[우아한 성능 저하#200 응답 뒤에도 추천 작업이 남는 경우|취소 뒤에도 작업이 남는 HTTP/2 예]]처럼 DB 드라이버와 외부 API까지 취소가 이어지는지 확인한다.

### Q. HTTP 상태와 gRPC 상태가 다르면 무엇을 읽는가?

정상적인 gRPC 응답의 결과는 `grpc-status`에 있다. 프록시가 표준 gRPC 응답 대신 일반 HTTP 오류를 보낼 수 있으므로, 클라이언트에는 `grpc-status`가 누락된 HTTP 응답을 위한 대체 매핑도 있다.

gRPC-Go 1.85.0으로 같은 주문 조회를 호출하면서 로컬 HTTP/2 서버의 응답만 바꿨다. HTTP `404`와 gRPC `NOT_FOUND`가 어떻게 구별되는지 볼 수 있다.

표에서 gRPC의 미디어 타입은 `application/grpc`, 텍스트는 `text/plain`이다.

| HTTP 응답 | `grpc-status` | 클라이언트 상태 |
|---|---|---|
| 200 gRPC | `5` | `NOT_FOUND` |
| 404 텍스트 | 누락 | `UNIMPLEMENTED` |
| 503 텍스트 | 누락 | `UNAVAILABLE` |
| 503 gRPC | 누락 | `UNKNOWN` |

마지막 행은 `Content-Type`에 gRPC를 표시하고 필수 상태를 빠뜨린 응답이다. 이 클라이언트는 `Content-Type`으로 gRPC 응답인지를 판단하므로 두 `503`을 다르게 해석했다. 업무 오류와 프록시 오류를 구별할 때는 HTTP 코드, 미디어 타입, 마지막 상태의 수신 여부를 함께 확인한다.

## 관련 개념
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](../HTTP와%20HTTPS/HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [L4와 L7 로드밸런싱](../DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md) — 연결을 고르게 나눠도 한 서버에 RPC가 몰리는 이유를 본다.
- [REST와 GraphQL과 gRPC 비교](REST와%20GraphQL과%20gRPC%20비교.md)
- [서킷 브레이커와 장애 격리](../../시스템%20설계/확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md) — 앱에서 RPC를 재시도할 때 회로의 위치에 따라 실패 건수가 어떻게 달라질까?

## 참고 자료

### 서비스 선언과 스트리밍

- [Protocol Buffers proto3](https://protobuf.dev/programming-guides/proto3/) — 메시지·서비스 선언, 필드 번호 예약, 모르는 필드의 보존·손실 조건과 `oneof`의 최종 선택 규칙.
- [gRPC Python Basics](https://grpc.io/docs/languages/python/basics/) · [Python API](https://grpc.github.io/grpc/python/grpc.html#grpc.ServicerContext.abort) — 스텁 생성, 서버 구현과 `abort()`로 호출을 종료하는 방법.
- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) — 네 가지 호출 방식과 스트림 안의 메시지 순서, 양쪽이 판단하는 종료 상태.
- [gRPC-Go 1.85.0 ClientStream](https://pkg.go.dev/google.golang.org/grpc@v1.85.0#ClientStream) — `CloseSend()`로 송신을 끝낸 뒤 최종 상태를 읽는 방법.
- [gRPC Flow Control](https://grpc.io/docs/guides/flow-control/) — 쓰기 호출의 반환과 실제 전송의 차이, 양쪽이 쓰기만 할 때의 교착 조건.

### HTTP 전송과 RPC 상태

- [gRPC over HTTP/2 프로토콜](https://github.com/grpc/grpc/blob/9e14164cffe4786226366a991cb0974a9b86bb09/doc/PROTOCOL-HTTP2.md) — 일반 트레일러와 `Trailers-Only` 형식, `grpc-status`.
- [gRPC Status Codes](https://grpc.io/docs/guides/status-codes/) — `OK`(0)와 `NOT_FOUND`(5) 등 최종 상태 코드.
- [gRPC-Go 1.85.0 MaxRecvMsgSize](https://pkg.go.dev/google.golang.org/grpc@v1.85.0#MaxRecvMsgSize) · [수신 메시지 처리](https://raw.githubusercontent.com/grpc/grpc-go/v1.85.0/rpc_util.go) — `recvMsg`와 `decompress`가 각각 검사하는 압축 해제 전후의 크기.
- [HTTP to gRPC Status Code Mapping](https://github.com/grpc/grpc/blob/9e14164cffe4786226366a991cb0974a9b86bb09/doc/http-grpc-status-mapping.md) — `grpc-status` 누락에 한정된 클라이언트 대체 매핑.
- [gRPC-Go 1.85.0 HTTP/2 응답 처리](https://github.com/grpc/grpc-go/blob/v1.85.0/internal/transport/http2_client.go) — `operateHeaders`에서 미디어 타입과 HTTP 상태, `grpc-status`를 해석하는 순서.
- [gRPC-Web Protocol](https://github.com/grpc/grpc/blob/9e14164cffe4786226366a991cb0974a9b86bb09/doc/PROTOCOL-WEB.md) — 본문 마지막 프레임의 트레일러와 즉시 오류의 헤더.

### 연결 준비와 재시도, 호출 기한

- [gRPC Retry](https://grpc.io/docs/guides/retry/) — 투명 재시도와 초기 응답 헤더 수신 후 재시도를 멈추는 조건.
- [gRPC 재시도 설계의 Pushback](https://github.com/grpc/proposal/blob/c4878b17998926131ab7693007e6739708f99575/A6-client-retries.md#pushback) · [gRPC-Go 1.85.0 실행 경로](https://github.com/grpc/grpc-go/blob/v1.85.0/stream.go#L835-L903) — 트레일러 지시, 재시도 허용 코드와 대기 중 호출 기한.
- [gRPC Deadlines](https://grpc.io/docs/guides/deadlines/) — 기본 기한이 없는 호출, 언어별 기한 전파와 서버 작업의 취소.
- [gRPC-Go 1.82.1의 `grpc-timeout` 송신](https://github.com/grpc/grpc-go/blob/v1.82.1/internal/transport/http2_client.go#L607-L614) — 하위 호출 context의 기한을 남은 시간으로 변환하는 구현.
- [Spring Boot 4.2.0 gRPC](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/io/grpc.adoc) — 서버 스타터, Netty의 기본 포트, 서블릿 HTTP/2 구성.
- [gRPC Wait-for-Ready](https://grpc.io/docs/guides/wait-for-ready/) · [gRPC-Go 1.85.0 WaitForReady](https://pkg.go.dev/google.golang.org/grpc@v1.85.0#WaitForReady) — 일시 연결 실패 시 전송 대기와 RPC 기한.

### 메시지 호환성과 직렬화

- [ProtoJSON Format](https://protobuf.dev/programming-guides/json/) — 64비트 정수의 문자열 표현, ProtoJSON의 미지 필드 기본 거부·무시 옵션과 새 enum 값의 JSON 호환 조건.
- [v33.1 JsonFormat](https://raw.githubusercontent.com/protocolbuffers/protobuf/v33.1/java/util/src/main/java/com/google/protobuf/util/JsonFormat.java) — protobuf-java-util 4.33.1의 `ignoringUnknownFields()` 적용 여부에 따른 미지 필드 처리.
- [Protobuf Encoding의 필드 순서](https://protobuf.dev/programming-guides/encoding/#order) · [정규 형식과 결정적 직렬화](https://protobuf.dev/programming-guides/serialization-not-canonical/) — 필드 전송 순서와 바이트 해시가 달라질 수 있는 범위.
- [Protocol Buffers Field Presence](https://protobuf.dev/programming-guides/field_presence/) — proto3 기본값·병합·optional 전환과 존재 정보.
- [v33.1 DynamicMessage](https://raw.githubusercontent.com/protocolbuffers/protobuf/v33.1/java/core/src/main/java/com/google/protobuf/DynamicMessage.java) — protobuf-java 4.33.1 `Builder.setField`에서 기본값을 지우는 조건.

### 서비스 상태와 종료

- [gRPC Health Checking](https://grpc.io/docs/guides/health-checking/) — `Check`, `Watch`, 서비스 이름과 로드밸런서의 상태 확인 설정.
- [gRPC-Go 1.85.0 Health 서버](https://raw.githubusercontent.com/grpc/grpc-go/v1.85.0/health/server.go) — 빈 이름의 기본값과 미등록 이름, 종료 상태 변경.
- [gRPC Keepalive](https://grpc.io/docs/guides/keepalive/) — HTTP/2 PING과 서비스 헬스체크의 범위, 허용 간격과 GOAWAY.
- [gRPC-Go 1.85.0 Round Robin](https://raw.githubusercontent.com/grpc/grpc-go/v1.85.0/balancer/roundrobin/roundrobin.go) — `UpdateClientConnState`에서 하위 연결에 상태 감시를 켜는 지점.
- [gRPC Graceful Shutdown](https://grpc.io/docs/guides/server-graceful-stop/) — 진행 중 RPC에 대한 유예와 타이머 뒤 강제 종료.
- [gRPC-Go 1.85.0 릴리스](https://github.com/grpc/grpc-go/releases/tag/v1.85.0) · 서버 종료 처리 [1.84.0](https://github.com/grpc/grpc-go/blob/v1.84.0/server.go#L1687-L1729) · [1.85.0](https://github.com/grpc/grpc-go/blob/v1.85.0/server.go#L1687-L1735) — `GracefulStop()`에서 핸들러 종료를 기다릴 때 서버 잠금을 해제하는 변경.
