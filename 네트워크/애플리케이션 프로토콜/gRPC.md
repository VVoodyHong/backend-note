---
category: "네트워크/애플리케이션 프로토콜"
tags: ["network", "grpc", "protocolbuffers", "rpc", "http2", "msa"]
updated: 2026-12-01
---

# gRPC

## 핵심 정의
gRPC는 Google에서 시작한 CNCF의 오픈소스 원격 프로시저 호출(Remote Procedure Call, RPC) 프레임워크다. Protocol Buffers(protobuf)를 기본 계약과 직렬화 형식으로 사용한다. `.proto` 파일에 서비스 메서드와 메시지 타입을 정의하면 컴파일러가 클라이언트 스텁(stub)과 서버에 연결할 코드를 생성한다.

아래 주문 예에서 클라이언트는 생성된 `GetOrder` 호출에 `OrderRequest`를 전달한다. 실제 요청과 응답은 HTTP/2를 거치므로, 네트워크 지연과 오류를 처리해야 한다. 여러 메시지를 주고받는 작업은 같은 계약에서 스트리밍으로 표현한다.

## 동작 원리 / 구조

### 개발 흐름
```protobuf
// order.proto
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
예제에서 메시지 타입 선언은 생략했다. `protoc`와 언어별 gRPC 코드 생성 플러그인을 쓰면 메시지 타입과 서비스 코드를 생성한다. 서버는 생성된 서비스 계약을 구현하고, 클라이언트는 스텁을 통해 원격 메서드를 호출한다.

### 4가지 통신 방식
| RPC 방식 | 메시지 방향과 개수 | 주문 서비스의 예 |
|---|---|---|
| Unary | 요청 1개, 응답 1개 | `GetOrder`로 주문 한 건 조회 |
| Server streaming | 요청 1개, 응답 스트림 | `StreamOrders`로 주문을 차례로 수신 |
| Client streaming | 요청 스트림, 응답 1개 | `UploadItems`로 여러 항목을 보낸 뒤 요약 수신 |
| Bidirectional streaming | 요청·응답이 각각 스트림 | `Chat`에서 양쪽이 독립적으로 메시지를 전송 |

### HTTP/2 매핑
```mermaid
sequenceDiagram
    accTitle: HTTP 200을 받은 주문 RPC의 성공과 즉시 실패
    accDescr: 정상 조회는 헤더, 주문 응답 메시지, 상태 0인 트레일러 순이다. 주문을 찾지 못하면 서버가 메시지 없이 HTTP 200과 gRPC 상태 5를 함께 보낼 수 있다. 클라이언트는 gRPC 상태로 호출 결과를 판단한다.
    participant C as gRPC 클라이언트
    participant S as gRPC 서버
    C->>S: HEADERS (POST /OrderService/GetOrder,<br/>application/grpc+proto, 기한 지정 시 grpc-timeout)
    C->>S: DATA (길이 접두어가 붙은 OrderRequest)
    alt 주문 조회 성공
        S-->>C: HEADERS (HTTP 200, application/grpc+proto)
        S-->>C: DATA (OrderResponse)
        S-->>C: Trailers (grpc-status=0, END_STREAM)
    else 메시지 없이 즉시 실패
        S-->>C: Trailers-Only (HTTP 200, grpc-status=5, END_STREAM)
    end
```
gRPC는 RPC 호출 하나를 HTTP/2 스트림 하나에 매핑한다. 일반 응답은 초기 HEADERS·메시지 DATA·최종 트레일러 순서로 오며, 트레일러의 `grpc-status`가 업무 성공·실패를 표현한다. 서버가 즉시 오류를 반환하면 메시지 DATA 없이 첫 HEADERS 블록에 상태를 포함한 `Trailers-Only` 응답도 가능하다. 따라서 HTTP가 `200 OK`여도 RPC는 실패일 수 있다. `grpc-timeout`은 호출자의 남은 시간 예산을 하위 서비스에 전달할 때 사용한다.

gRPC는 기본적으로 deadline을 설정하지 않으므로 호출자가 명시해야 한다. Java/Go 등 일부 구현은 받은 deadline을 하위 호출에 자동 전파하지만 모든 언어에 공통인 보장은 아니다. 취소가 DB 트랜잭션 rollback이나 외부 부작용 취소를 보장하지 않으므로 멱등성도 필요하다.

## 실무 관점

### 재시도와 스트리밍의 완료 경계

gRPC 클라이언트가 **초기 응답 헤더**를 받으면 그 호출은 내장 재시도 관점에서 확정된다. 업무 데이터가 DB에 커밋됐다는 뜻은 아니다. gRPC-Go 1.85.0에서 같은 메서드에 `UNAVAILABLE` 재시도 정책을 적용한 뒤 서버 응답만 바꿨다.

| 서버의 첫 시도 | 클라이언트의 동작 |
|---|---|
| 초기 헤더 없이 `Trailers-Only`로 실패 | 호출 이력을 새 스트림에서 재생 |
| `SendHeader` 후 같은 상태로 실패 | 첫 시도의 오류를 반환 |

명시적 정책이 없으면 위 상태 코드 자체가 재시도를 지시하지 않는다. 다만 서버 앱이 처리하지 않았다고 판단할 수 있는 일부 전송 실패에는 별도의 투명 재시도가 가능하다.

<details>
<summary>주문 42를 받은 뒤 스트림이 끊겼다. 다시 호출하면 43부터 올까?</summary>

위 `StreamOrders` 서버가 주문 42 한 건을 보내고 `UNAVAILABLE`로 종료하도록 했다. Python gRPC 1.80.1 클라이언트는 첫 메시지에서 42를 읽고 다음 메시지를 기다릴 때 오류를 받았다. 같은 요청을 새로 보내자 다시 **42**를 받았다.

</details>

호출의 최종 실패는 이미 받은 메시지를 취소하지 않는다. 처리한 주문 ID, 다시 시작할 커서, 중복 수신 시의 처리 규칙을 서비스 계약으로 정하고 남은 deadline을 확인한다. 쓰기 RPC도 상태 코드만으로 재실행의 안전성을 판단할 수 없다.

스트림에 쓰기를 넘긴 것은 네트워크 전송이나 상대 업무 처리의 완료를 뜻하지 않는다. 양쪽이 읽기를 멈춘 채 대량 쓰기만 기다리면 흐름 제어로 교착될 수 있으므로 읽기·쓰기를 함께 진행하고 대기 버퍼를 제한한다. 실제 수신·처리 확인이 필요하면 애플리케이션 응답 계약으로 표현한다.

- **내부 서비스 간 통신에 강점이 있다.** 스키마가 코드로 강제되어 로컬 코드와 생성된 타입의 불일치를 컴파일 시 발견할 수 있고, 바이너리 직렬화라 JSON보다 페이로드가 작고 파싱이 빠르며, HTTP/2 멀티플렉싱으로 커넥션 하나로 다수 요청을 처리한다. 반면 사람이 눈으로 바로 읽을 수 없고(디버깅 시 별도 도구 필요), 브라우저에서 네이티브 호출이 불가능해 공개 API보다는 서비스 간(server-to-server) 통신에 적합하다.
- **브라우저 호출은 gRPC-Web을 거쳐야 한다.** 브라우저는 HTTP/2 트레일러를 직접 다루는 API를 제공하지 않으므로, gRPC-Web 프록시(Envoy 등)가 트레일러를 헤더나 별도 프레임으로 변환해준다. 웹 프론트엔드에서는 gRPC-Web을 처리하는 프록시 또는 이를 직접 지원하는 서버가 필요하다.
- **장수명 커넥션과 L4 로드밸런서의 궁합 문제.** HTTP/2 연결은 한 번 맺으면 오래 유지되므로, L4(연결 단위) 로드밸런서 뒤에서는 새 연결이 생성될 때만 분산이 일어나 트래픽이 특정 인스턴스에 쏠릴 수 있다. 쿠버네티스 환경에서는 클라이언트 사이드 로드밸런싱(gRPC의 pick-first/round-robin 정책)이나 xDS 기반 서비스 메시(Istio 등), 또는 L7 프록시(Envoy)로 요청/스트림 단위 분산을 구성하는 것이 일반적이다.
- **Spring Boot 4.2.0**의 `spring-boot-starter-grpc-server`는 기본적으로 Netty에서 9090 포트를 연다. 서블릿 컨테이너로 전환하려면 `grpc-netty`를 제외하고 `grpc-servlet-jakarta`를 넣은 뒤 해당 웹 서버에서 HTTP/2를 켠다. 이 구성의 포트는 `server.port`가 결정한다. 배포 시 서비스 포트와 헬스체크가 실제로 어느 리스너를 향하는지 확인한다.
- **스키마 진화(schema evolution) 규칙을 지켜야 한다.** protobuf 필드 번호는 한 번 배포되면 절대 재사용하거나 변경하면 안 되고, 필드를 제거할 때는 `reserved`로 번호를 예약해 실수로 재사용되는 것을 막는다. 이를 어기면 롤링 배포 중 신버전과 구버전이 같은 필드 번호를 다른 의미로 해석해 데이터가 오염될 수 있다.
- **에러 처리**는 gRPC 표준 상태 코드로 실패 원인을 구분한다. `UNAVAILABLE`이나 `DEADLINE_EXCEEDED`라도 처리 여부가 불명확한 쓰기 RPC는 멱등성·처리 결과 조회 경로와 남은 deadline을 함께 고려한다.
- **연결 준비 대기(wait-for-ready)**를 켜면 채널이 일시적 연결 실패 상태(`TRANSIENT_FAILURE`)에서도 전송을 기다린다. 기본 호출은 이 상태에서 `UNAVAILABLE`로 실패할 수 있다. 대기에도 RPC deadline이 적용된다. 배치처럼 잠깐의 연결 실패를 기다릴 수 있는 경로에 쓰고, 대기량이 커지지 않도록 동시에 보내는 호출 수도 제한한다.

### 바이너리 호환성과 JSON 중계 경로는 따로 검증한다

proto3에서 새 필드를 추가한 메시지를 구버전 코드가 읽으면, 모르는 필드는 unknown field로 보존되어 바이너리 재직렬화에 포함될 수 있다. 그러나 중간 서비스가 JSON으로 바꾸거나 아는 필드만 하나씩 새 메시지에 복사하면 그 정보가 사라진다. 구버전 중계 서비스를 거치는 갱신 API에서는 이 손실이 신버전 필드의 덮어쓰기·초기화로 이어지는지 확인한다.

ProtoJSON은 바이너리와 같은 unknown field 보존 계약이 없다. 기본적으로 모르는 필드를 거부하며, 무시 옵션을 켜도 그 값을 다음 홉에 보존한다는 뜻은 아니다. REST 변환 게이트웨이가 있으면 필드 번호만 유지하는 것으로 호환성 검토를 끝내지 말고, 필드·enum 이름과 구버전 파서의 처리 정책까지 확인한다. 신버전 메시지를 구버전 중계 경로로 왕복시킨 뒤 새 필드가 유지되는지 검증한다.

`oneof`에 새 선택지를 추가하면 구버전 파서는 그 값을 모르는 필드로 보존하면서 `oneof` 자체는 비었다고 보고할 수 있다. 구버전 중계기가 이때 아는 선택지를 기본값으로 채우면 둘 다 바이너리에 포함될 수 있다. 신버전 파서는 전송 순서에서 마지막 선택지를 적용한다. Go protobuf 1.36.12로 두 순서를 대조하면 결과가 달라지므로 구버전 파서의 `not set`만으로 기본 선택지를 채우는 로직을 점검한다. ProtoJSON에서 새 enum 이름은 구버전 파서가 거부하거나 무시할 수 있다. 정수 enum 값을 보내는 계약에서도 구버전 업무 코드가 모르는 값을 어떻게 처리할지 정한다.

그림에서 같은 HTTP 200이어도 `grpc-status=0`은 성공이고 `5`는 `NOT_FOUND`다. gRPC 결과를 확인하는 코드는 최종 상태를 읽는다.

### 기본값으로 변경하는 요청에는 필드 존재 여부가 필요하다

proto3의 기본형 단일 필드에서 `optional`을 생략하면 암시적 존재(implicit presence)를 사용한다. 예를 들어 `bool enabled`는 미전달과 명시적인 `false`를 구분하지 못하고, 기본값은 직렬화와 `mergeFrom`에서 생략된다. 기존 값이 `true`인 자원에 이 메시지를 그대로 병합하면 `false`로 끄려던 요청이 반영되지 않을 수 있다.

```protobuf
syntax = "proto3";
message UpdateNotificationRequest {
  optional bool enabled = 1;
}
```

명시적 존재(explicit presence)를 쓰는 `optional`은 미전달과 `false`를 구분한다. 갱신 API는 존재 여부 또는 `FieldMask`로 변경 대상을 결정하고, 필드 미전달·기본값 설정·초기화의 의미를 계약으로 정한다. `optional` 전환은 바이너리 형식이 호환되어도 업무 의미가 항상 보존되는 변경은 아니다. 중간의 구버전 서비스가 같은 필드를 암시적 존재로 읽고 다시 직렬화하면 명시한 기본값의 존재 정보가 사라질 수 있으므로 롤링 배포 경로까지 확인한다.

### 서비스 상태와 연결 상태

`grpc.health.v1.Health`의 `Check`는 한 번의 상태 확인이고 `Watch`는 이후 상태 변경을 받는 스트림이다. gRPC-Go 1.85.0의 `health.Server`에서 이름을 생략한 상태는 초기 `SERVING`이며 별도로 등록한 서비스의 상태와 독립적이다. 등록하지 않은 이름의 `Check`는 `NOT_FOUND`로 끝나고, `Watch`는 `SERVICE_UNKNOWN`을 보낸 뒤 새 상태를 받을 수 있다.

gRPC keepalive의 HTTP/2 PING은 연결 상대가 응답하는지 확인한다. PING 응답을 받아도 같은 연결에서 호출하는 주문 서비스는 `NOT_SERVING`일 수 있다. 서버의 허용 정책을 넘는 PING에 `too_many_pings`를 담은 GOAWAY를 받을 수도 있으므로 서버와 중간 프록시의 정책을 같은 경로에서 확인한다.

클라이언트가 `healthCheckConfig.serviceName`과 상태 확인을 지원하는 정책을 설정하면, 전송 연결이 살아 있어도 지정한 서비스가 `SERVING`인 백엔드만 선택할 수 있다. gRPC-Go 1.85.0에서는 `round_robin`으로 이 경로를 사용할 수 있다. 서버가 전송을 닫기 전에 `NOT_SERVING`을 알리더라도 이미 배정된 호출의 처리는 별도 종료 단계에서 정리한다.

### 서버 종료 유예와 진행 중인 핸들러

gRPC-Go의 `GracefulStop()`은 새 RPC를 받지 않고 진행 중인 RPC가 끝날 때까지 기다린다. 애플리케이션이 종료 유예를 타이머로 제한하고, 시간이 지나면 `Stop()`으로 전송을 닫는 경로를 둘 수 있다. 1.84.0에서는 취소에 응답하지 않는 핸들러가 남아 있을 때 `GracefulStop()`의 대기가 뒤이은 `Stop()` 반환까지 막을 수 있었고, 1.85.0에서 이 대기 경합이 수정됐다. 강제 종료가 애플리케이션 고루틴을 중단해 주지는 않으므로 DB 호출이나 후속 작업도 요청 context의 취소를 전달받도록 한다.

## 심화 Q&A

### Q. 내부 마이크로서비스 통신에서 gRPC가 REST/JSON보다 유리한 이유는 구체적으로 무엇인가?
`.proto` 계약을 공유하는 서비스에서는 생성된 코드로 요청·응답 타입을 컴파일할 때 검사할 수 있다. 실제로 따로 배포된 두 버전이 맞는지는 호환성 시험으로 확인한다. HTTP/2 연결 하나에서 여러 RPC를 처리하고 스키마에 선언한 스트리밍을 사용할 수 있어, 여러 응답을 순차적으로 받아야 하는 내부 호출에 맞는다.

Protobuf는 필드 이름 대신 번호를 써서 전송량을 줄일 수 있다. 메시지 구조, 압축, 언어별 라이브러리에 따라 크기와 변환 비용은 달라진다. 공개 API는 외부 클라이언트가 스키마를 받아 갱신할 수 있는지도 함께 본다.

### Q. 브라우저에서 gRPC를 직접 호출할 수 없는 이유는 무엇이고, gRPC-Web은 이를 어떻게 우회하는가?
gRPC는 HTTP/2의 트레일러(trailer)에 최종 상태(`grpc-status`)를 싣는데, 브라우저의 `fetch`/`XMLHttpRequest` API는 트레일러에 접근하는 표준 방법을 제공하지 않고, 스트림을 세밀하게 제어하는 저수준 HTTP/2 프레임 접근도 허용하지 않는다. gRPC-Web은 클라이언트 라이브러리가 HTTP/1.1 또는 제한된 HTTP/2 위에서 요청을 보내고, 서버 앞단의 프록시(Envoy 등)가 이를 표준 gRPC(HTTP/2 + 트레일러)로 변환해 백엔드에 전달하며 응답도 반대로 변환해준다. 즉 브라우저 호환성 문제를 프록시 계층으로 흡수하는 구조다.

### Q. HTTP/2의 장수명 연결 특성이 로드밸런싱에서 왜 문제가 되고, 어떻게 대응하는가?
L4 로드밸런서는 새 TCP 연결을 만들 때 대상을 고른다. gRPC 클라이언트가 같은 HTTP/2 연결로 계속 RPC를 보내면, 서버를 추가해도 기존 연결의 요청은 기존 대상에 간다.

`MAX_CONNECTION_AGE`로 새 연결을 맺는 시점을 마련할 수 있다. 요청마다 대상을 선택해야 한다면 클라이언트 측 로드밸런싱이나 Envoy·Istio처럼 HTTP/2 스트림을 라우팅하는 L7 프록시를 사용한다.

### Q. protobuf 필드 번호를 잘못 다루면 어떤 장애로 이어지는가?
필드 번호는 와이어 포맷(wire format)에서 실제 필드를 식별하는 키다. 이미 배포된 필드의 번호를 재사용해 다른 타입/의미의 새 필드에 붙이면, 구버전 클라이언트/서버가 그 번호를 예전 의미로 역직렬화해 잘못된 값을 읽거나 타입 불일치로 파싱이 깨진다. 특히 롤링 배포 중에는 신버전과 구버전이 동시에 트래픽을 처리하므로, 필드 제거 시 번호를 재사용하지 않도록 `reserved` 예약을 걸어두는 것이 필수적이다.

### Q. 마이크로서비스 호출 체인에서 데드라인(deadline) 전파가 안 되면 어떤 문제가 생기는가?
하위 호출에는 새 타이머를 처음부터 시작하기보다 상위 요청의 남은 시간을 전달한다. A→B→C에서 A의 제한이 5초인데 B가 C에 새로 5초를 주면, A가 응답 대기를 끝낸 뒤에도 B와 C의 작업이 자원을 점유할 수 있다.

gRPC는 `grpc-timeout`으로 다음 호출에 남은 시간을 전파할 수 있다. 언어별 자동 전파 지원을 확인하고, 취소를 받은 애플리케이션도 자체 작업을 중단해야 한다. 이미 필요 없어진 작업이 계속 쌓이면 하위 서비스까지 장애가 번질 수 있다.

### Q. gRPC 응답이 HTTP 레벨에서는 200 OK인데 실패로 처리해야 하는 경우가 있다는 것은 무엇을 의미하는가?
RPC 결과는 `grpc-status`로 판정한다. 프록시가 만든 응답 등에서 이 값이 아예 없으면 gRPC 클라이언트가 HTTP 코드에 따른 대체 상태를 사용한다. 예를 들어 `grpc-status`가 없는 HTTP 503은 `UNAVAILABLE`로 해석되며, 같은 응답에 `grpc-status`가 있으면 그 값을 사용한다. 프록시와 모니터링은 HTTP 오류, gRPC 오류, 상태가 누락된 응답을 구별해야 전송 문제와 업무 실패를 찾을 수 있다.

## 관련 개념
- [HTTP 1.1과 HTTP 2 HTTP 3 비교](../HTTP와%20HTTPS/HTTP%201.1과%20HTTP%202%20HTTP%203%20비교.md)
- [MSA와 모놀리식 비교](../../시스템%20설계/아키텍처%20패턴/MSA와%20모놀리식%20비교.md)
- [REST와 GraphQL과 gRPC 비교](REST와%20GraphQL과%20gRPC%20비교.md)
- [서킷 브레이커와 장애 격리](../../시스템%20설계/확장성%20설계%20원칙/서킷%20브레이커와%20장애%20격리.md) — 실패하는 RPC를 반복 호출할 때 어떤 조건에서 새 요청을 차단하고 언제 다시 열지 살펴본다.

## 참고 자료

- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) — RPC lifecycle·message ordering·status.
- [gRPC over HTTP/2 프로토콜](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md) — 일반 트레일러와 `Trailers-Only` 형식, `grpc-status`.
- [gRPC Status Codes](https://grpc.io/docs/guides/status-codes/) — `OK`(0)와 `NOT_FOUND`(5) 등 최종 상태 코드.
- [HTTP to gRPC Status Code Mapping](https://github.com/grpc/grpc/blob/master/doc/http-grpc-status-mapping.md) — `grpc-status` 누락에 한정된 클라이언트 대체 매핑.
- [gRPC Deadlines](https://grpc.io/docs/guides/deadlines/) — deadline 기본 없음·언어별 전파·취소 처리.
- [gRPC Keepalive](https://grpc.io/docs/guides/keepalive/) — HTTP/2 PING과 서비스 헬스체크의 범위, 허용 간격과 GOAWAY.
- [Protocol Buffers proto3 guide](https://protobuf.dev/programming-guides/proto3/) — 스키마 진화, 바이너리 unknown field 보존, `oneof` 미설정과 최종 선택 규칙, JSON 변환·필드 복사 시 손실.
- [Spring Boot 4.2.0 gRPC](https://raw.githubusercontent.com/spring-projects/spring-boot/v4.2.0/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/io/grpc.adoc) — 서버 스타터, Netty의 기본 포트, 서블릿 HTTP/2 구성.
- [gRPC Wait-for-Ready](https://grpc.io/docs/guides/wait-for-ready/) — 일시 연결 실패 시 전송 대기와 deadline.
- [gRPC Retry](https://grpc.io/docs/guides/retry/) — gRPC 투명 재시도·응답 헤더 이후 확정.
- [gRPC Health Checking](https://grpc.io/docs/guides/health-checking/) — `Check`, `Watch`, 서비스 이름과 로드밸런서의 상태 확인 설정.
- [gRPC-Go 1.85.0 Health 서버](https://raw.githubusercontent.com/grpc/grpc-go/v1.85.0/health/server.go) — 빈 이름의 기본값과 미등록 이름, 종료 상태 변경.
- [gRPC-Go 1.85.0 Round Robin](https://raw.githubusercontent.com/grpc/grpc-go/v1.85.0/balancer/roundrobin/roundrobin.go) — 하위 연결의 서비스 상태 감시.
- [gRPC Graceful Shutdown](https://grpc.io/docs/guides/server-graceful-stop/) — 진행 중 RPC에 대한 유예와 타이머 뒤 강제 종료.
- [gRPC-Go 1.85.0](https://github.com/grpc/grpc-go/releases/tag/v1.85.0) — `GracefulStop()` 대기 중 `Stop()` 호출의 반환을 막던 문제 수정.
- [gRPC Flow Control](https://grpc.io/docs/guides/flow-control/) — 스트리밍 쓰기 완료·흐름 제어·교착 조건.
- [ProtoJSON Format](https://protobuf.dev/programming-guides/json/) — ProtoJSON의 미지 필드 기본 거부·무시 옵션과 새 enum 값의 JSON 호환 조건.
- [v33.1 JsonFormat 소스](https://raw.githubusercontent.com/protocolbuffers/protobuf/v33.1/java/util/src/main/java/com/google/protobuf/util/JsonFormat.java) — protobuf-java-util 4.33.1의 JSON 파서 미지 필드 처리; v33.1 소스.
- [Protocol Buffers Field Presence](https://protobuf.dev/programming-guides/field_presence/) — proto3 기본값·병합·optional 전환과 존재 정보.
- [v33.1 DynamicMessage 소스](https://raw.githubusercontent.com/protocolbuffers/protobuf/v33.1/java/core/src/main/java/com/google/protobuf/DynamicMessage.java) — protobuf-java 4.33.1 DynamicMessage의 기본값 제거 조건; v33.1 소스.
