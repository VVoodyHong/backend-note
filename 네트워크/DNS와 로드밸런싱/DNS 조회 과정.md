---
category: "네트워크/DNS와 로드밸런싱"
tags: ["network", "dns", "인프라", "cache"]
aliases: ["DNS Resolution", "Domain Name System"]
updated: 2026-12-20
---

# DNS 조회 과정

## 핵심 정의
DNS(Domain Name System)는 도메인 이름의 자원 레코드(Resource Record, RR)를 계층적으로 관리하고 조회하는 분산 시스템이다. 예를 들어 `api.example.com`의 IPv4 주소는 A, IPv6 주소는 AAAA로 질의한다. 메일 서버를 찾을 때는 MX를 질의한다.

같은 이름을 조회해도 누가 언제 저장한 응답을 쓰는지에 따라 연결할 주소가 달라질 수 있다. [[#TTL과 캐시|서버 주소를 바꾼 시각]]과 클라이언트가 새 주소를 받은 시각, [[#Q. DNS가 바뀌어도 Java가 이전 DB에 연결하는 이유는?|앱이 새 서버에 연결한 시각]]을 구분한다.

## 동작 원리 / 구조

### 조회 흐름

앱이 운영체제(OS)에 `api.example.com`의 IPv4 주소를 묻는다. OS가 저장해 둔 답이 없으면 앱을 대신해 주소를 찾는 **재귀 리졸버**(recursive resolver)에 묻는다.

그림의 마지막 열은 이름 서버 여러 대를 한데 모은 것이다. 주소도 다음에 물어볼 이름 서버 정보(위임 정보)도 없으면 리졸버는 루트에서 시작한다. 주소와 함께 받는 TTL은 그 주소를 캐시에서 재사용할 수 있는 시간(초)이다.

```mermaid
---
config:
  sequence:
    width: 40
    messageMargin: 20
    mirrorActors: false
---
sequenceDiagram
    accTitle: 이름 조회가 OS나 재귀 리졸버 캐시에서 끝나는 경우
    accDescr: OS에 주소가 있으면 앱이 그 값을 받는다. OS에 없으면 재귀 리졸버에 묻는다. 리졸버도 캐시가 없을 때 루트, com, 권한 서버를 차례로 따라가 주소와 TTL을 받아 응답한다.
    participant C as 앱
    participant O as OS
    participant R as 리졸버
    participant D as 이름 서버
    C->>O: IPv4 조회
    opt OS 캐시 미스
        O->>R: A 질의
        opt 리졸버 캐시 미스
            R->>D: A 질의
            Note over R,D: 루트 → .com → 권한 서버
            D-->>R: 주소와 TTL
        end
        R-->>O: 주소
    end
    O-->>C: IPv4 주소
```

- **재귀 질의**(recursive query)에서 OS는 리졸버에 최종 답을 요청한다.
- **반복 질의**(iterative query)에서는 리졸버가 다음 서버를 안내받아 직접 찾아간다. 루트는 `.com` 최상위 도메인(TLD) 서버를, `.com`은 `example.com`의 레코드를 관리하는 권한 서버를 알려 준다. 위임 정보를 저장해 두었다면 [[#Q. 답이 캐시에 없어도 루트를 건너뛸 수 있을까?|루트를 건너뛸 수도 있다]].

### 주요 레코드 타입
| 타입 | 용도 |
|---|---|
| A | 도메인 → IPv4 |
| AAAA | 도메인 → IPv6 |
| CNAME | 도메인 → 다른 도메인(별칭) |
| MX | 메일 서버 지정 |
| TXT | 임의 텍스트(도메인 검증, SPF/DKIM 등) |
| NS | 해당 도메인을 관리하는 네임서버 |
| SOA | 존(zone)의 관리 정보(시리얼·갱신 주기·부정 캐시 TTL 계산용 MINIMUM 등) |

### A만 있는 이름에서 AAAA를 받는 경우

DNS64는 IPv6 전용 프로그램이 IPv4 서버에 연결할 수 있도록, 기존 AAAA가 없는 이름의 A 레코드에서 IPv6 주소를 합성한다. 로컬 CoreDNS 1.15.0에서 같은 존 데이터를 읽고 DNS64 사용 여부만 바꿨다. IPv6 루프백으로 질의했고 합성에는 예제용 접두사 `2001:db8:64::/96`을 썼다.

재고 서버는 A 레코드만 있었고 원본 존의 AAAA 응답은 비어 있었다. DNS64를 켠 뒤 AAAA를 물으면 `2001:db8:64::c000:222`가 돌아왔다.

| 질의 | 원본 존 | DNS64 사용 |
|---|---|---|
| 재고 AAAA | 없음 | 합성 주소 |
| 주문 AAAA | `2001:db8::35` | 원본 그대로 |
| 재고 A | `192.0.2.34` | 원본 그대로 |

재고 서버의 IPv4 주소 `192.0.2.34`를 16진수로 쓰면 `c000:0222`다. 합성한 AAAA의 마지막 32비트에 이 값이 들어갔다. 같은 AAAA 질의를 IPv4 루프백으로 보내면 이 CoreDNS의 기본 설정에서는 합성하지 않았다. 질의한 레코드 타입과 DNS 서버로 가는 연결의 IP 버전을 각각 확인한다. IPv6 목적지에 실제로 접속하는 경로는 [[VPC 구조#합성한 IPv6 주소로 보낼 때의 경로|DNS64 응답 뒤의 NAT64 경로]]에 따로 있다.

### 하위 레코드 한 줄이 와일드카드 응답을 바꾼다

DNS 존에서 질의 이름이 없으면, 권한 서버는 **가장 가까운 기존 상위 이름**(Closest Encloser) 바로 아래의 `*` 레코드를 확인한다. 그 위치에 와일드카드가 없으면 더 상위의 `*`까지 거슬러 올라가지 않는다.

로컬 CoreDNS 1.15.0의 `file` 권한 서버에 `*.example.com. A 192.0.2.42`를 두었다. `db.dev.example.com. A 192.0.2.43` 한 줄만 추가하면 `api.dev` 조회도 달라질까?

표의 세 이름 뒤에는 모두 `.example.com.`이 붙는다.

| A를 묻는 이름 | 추가 전 | 추가 후 |
|---|---|---|
| `a.b` | `192.0.2.42` | `192.0.2.42` |
| `api.dev` | `192.0.2.42` | `NXDOMAIN` |
| `db.dev` | `192.0.2.42` | `192.0.2.43` |

`db.dev`가 생기면 부모 `dev`는 자체 레코드가 없어도 존재한다. 이런 이름을 빈 비단말(Empty Non-Terminal, ENT)이라고 한다. `api.dev`의 가장 가까운 기존 상위 이름은 이제 `dev`다. `*.dev`가 없으므로 응답을 합성할 수 없다. `a.b`는 여전히 `*.example.com.`을 쓴다.

여기에 `*.dev.example.com. A 192.0.2.44`를 추가하면 `api.dev`는 `192.0.2.44`로 해석된다. 자체 레코드가 있는 `db.dev`는 `192.0.2.43`을 유지한다.

> [!note] `dev` 자체를 질의하면?
> RFC 8020에 따르면 빈 비단말의 A 질의에는 `NOERROR`와 빈 응답 섹션이 돌아온다. 위 CoreDNS `file` 구성에서는 `192.0.2.42`를 합성했다.

DNS로 주소를 얻은 다음 TLS 클라이언트는 별도의 이름 검증을 한다. [[PKI와 인증서 체계#체인 검증 성공과 서버 이름 일치|같은 와일드카드가 들어 있는 인증서]]는 `a.b.example.com`과 일치하지 않는다.

### TTL과 캐시
레코드의 TTL(Time To Live)이 길면 조회 부하가 줄고 주소 변경 반영이 늦어진다. 짧으면 캐시를 더 자주 갱신한다.

TTL이 지났는데 리졸버가 이전 주소를 돌려준다면 [[#주소 TTL이 만료됐을 때 이전 값을 받을 수 있는 경우|만료 응답 재사용(serve-stale)]] 정책을 확인한다. RFC 8767은 권한 서버에서 갱신할 수 없을 때 만료된 값을 돌려줄 수 있게 한다.

권한 서버가 `api.example.com`의 A 레코드 TTL을 300초에서 60초로 줄인다. 한 리졸버가 변경 1초 전에 이전 주소를 저장하고, 캐시가 만료되자마자 같은 이름의 조회 요청을 다시 받는 경우를 보자.

```text
09:59:59  이전 주소 저장 · 300초
10:00:00  권한 서버 TTL 변경 · 60초
10:01:00  첫 응답 잔여 239초
10:04:59  재조회 · 이전 주소 60초
10:05:00  권한 서버 주소 변경
10:05:59  두 번째 응답 만료
```

첫 응답을 저장한 지 61초가 지나면 남은 시간은 `300 − 61 = 239초`다. 새 TTL 60초는 재조회한 응답부터 적용된다. 주소 전환 1초 전에 재조회했으므로 이 리졸버는 전환 뒤에도 59초 동안 이전 주소를 쓸 수 있다.

DNS 응답의 `TTL 60`은 보통 레코드를 최대 60초 동안 캐시에 재사용할 수 있다는 뜻이다. 같은 응답을 싣는 IPv4 패킷의 TTL은 라우터가 전달할 때 줄이는 별도 값이다. [[OSI 7계층과 TCP-IP 4계층#데이터 캡슐화(encapsulation) 흐름|라우터를 통과하는 프레임]]에서 이 차이를 볼 수 있다.

#### CNAME의 TTL은 60초인데 2초로 보인다면

`api.example.test`가 CNAME으로 `blue.example.test`를 가리킨다. 권한 서버에서 별칭에는 TTL 60초, 대상의 A 레코드 `192.0.2.42`에는 2초를 설정했다. CoreDNS 1.15.0의 `file`로 만든 권한 서버와 `cache`·`forward`를 쓰는 중간 서버에 같은 `api.example.test`의 A를 질의했다. 성공 응답의 캐시 최소 TTL은 0초로 뒀다.

| 조회 위치와 시점 | CNAME | A |
|---|---:|---:|
| 권한 서버 직접 조회 | 60초 | 2초 |
| 중간 서버 첫 조회 | 2초 | 2초 |
| 약 1.1초 뒤 | 1초 | 1초 |
| 약 2.2초 뒤 | 2초 | 2초 |

레코드마다 원래 TTL은 다르지만 이 중간 서버는 응답에서 가장 짧은 TTL을 기준으로 캐시하고 두 레코드에 같은 잔여 시간을 표시했다. 약 1.1초 뒤에는 저장한 응답을 썼고 2.2초 뒤에는 권한 서버에 다시 물었다. 별칭의 TTL을 조사할 때는 **어느 서버에 어떤 타입을 질의했는지**도 맞춘다.

### 주소 TTL이 만료됐을 때 이전 값을 받을 수 있는 경우

CoreDNS 1.15.0의 세 리졸버에 `api.example.test`의 이전 주소 `192.0.2.42`를 TTL 2초로 저장했다. 권한 서버의 주소를 `192.0.2.43`으로 바꾸고, 새 주소 응답에 350ms가 걸리도록 했다. 같은 캐시 만료 뒤 첫 질의를 보내고 갱신이 끝난 뒤 다시 질의했다.

세 리졸버 모두 갱신이 끝나자 새 주소 `192.0.2.43`을 반환했다. 차이는 캐시 만료 직후의 첫 응답이다.

| `serve_stale` 모드 | 만료 뒤 첫 응답 |
|---|---|
| `immediate` | 이전 주소 · TTL 0초 |
| `verify` | 새 주소를 기다림 |
| `verify 100ms` | 이전 주소 · TTL 0초 |

`immediate`는 만료된 값을 먼저 보내고 갱신한다. `verify 100ms`는 응답을 기다리지만 이 예에서는 100ms 안에 도착하지 않아 이전 값을 보냈다. 갱신은 이어지므로 다음 질의에서 새 주소를 받을 수 있다. 이전 주소를 다시 내보낼 때의 응답 TTL은 기본 0초이며 이 버전에서는 따로 지정할 수 있다.

### 부정 캐시와 새 레코드 생성

부정 캐시(Negative Cache)는 주소 조회의 “없음”도 저장한다. RFC 2308에서 `NXDOMAIN`은 해석한 이름이 없다는 응답으로, 이름과 클래스를 기준으로 캐시한다. `NODATA`는 이름은 있지만 요청한 타입의 레코드가 없는 결과로, 이름·타입·클래스를 기준으로 캐시한다. `api.example.com`에 A만 있을 때 AAAA 조회는 `NODATA`가 될 수 있다.

**응답에 CNAME이 한 줄 있는데 왜 주소는 없을까?** CoreDNS 1.15.0의 `file` 권한 서버에 별칭 두 개를 두고 각각 A를 조회했다. 아래 이름에는 모두 `.example.com`이 붙는다.

| 질문한 별칭 | CNAME 대상 | 응답 코드 |
|---|---|---|
| `api` | `blue` | `NXDOMAIN` |
| `old` | `red` | `NOERROR` |

- `blue`라는 이름은 없다. `NXDOMAIN`이 가리키는 이름은 별칭 `api`를 따라간 끝의 `blue`다.
- `red`에는 AAAA만 있다. `old`의 A 응답에는 CNAME만 보였다. `red`의 A를 직접 조회하자 `NOERROR`와 빈 응답 섹션, 권한 섹션의 SOA가 보였다. 이 결과가 `NODATA`다. `old`의 AAAA를 조회하면 CNAME과 주소 `2001:db8::42`가 함께 온다.

RFC 2308에서 권한 서버가 부정 응답에 넣는 SOA의 TTL은 `min(SOA 레코드 TTL, SOA.MINIMUM)`이다. 새 A 레코드의 TTL을 짧게 주더라도 앞서 저장한 부정 응답의 수명은 달라지지 않는다.

CoreDNS 1.15.0의 `file` 권한 서버와 별도 `cache`·`forward` 리졸버에서 없는 이름을 먼저 조회했다. SOA 레코드 TTL을 9초, MINIMUM을 5초로 두고 캐시의 최소 TTL은 0으로 설정한 경우다.

| 시점 | 권한 서버에 직접 질의 | 캐시 리졸버에 질의 |
|---|---|---|
| 레코드 생성 전 | `NXDOMAIN`, SOA TTL 9초 | 같은 부정 응답 저장 |
| TTL 1초짜리 A 생성 직후 | `192.0.2.42` | `NXDOMAIN`, SOA 잔여 TTL 8초 |
| 첫 부정 응답에서 약 9초 후 | `192.0.2.42` | 새 A를 조회해 반환 |

이 구성에서 실제로 전송한 SOA TTL은 표준 계산값 5초와 달랐다. SOA TTL을 3초, MINIMUM을 5초로 바꾼 대조 실행에서는 약 3초 뒤에 새 주소가 보였다. 진단할 때는 권한 서버와 애플리케이션이 사용하는 리졸버 양쪽의 **응답 코드와 권한 섹션 TTL**을 확인한다. JVM처럼 이름 해석 결과를 따로 저장하는 계층도 있을 수 있다.

`SERVFAIL`이나 타임아웃은 이름·레코드가 없을 때의 응답과 구분한다. RFC 9520을 따르는 리졸버는 권한 서버 연결 실패나 DNSSEC 검증 실패도 1초 이상 5분 이하로 캐시한다. 이 실패가 캐시에 남아 있으면 같은 질의를 상위 서버에 다시 보내지 않는다. 권한 서버가 복구돼도 일부 리졸버가 계속 실패를 반환한다면 양쪽 응답 코드와 DNSSEC 검증 상태를 비교한다.

CoreDNS 1.15.0의 `cache` 플러그인처럼 DNS 응답을 전달하는 중간 캐시는 구현별로 별도 키와 기간을 쓴다. 이 플러그인은 질의 타입도 캐시 키에 포함하므로 `A`에 대한 `NXDOMAIN`을 받은 뒤 `AAAA`를 상위 서버에 따로 질의할 수 있다. 성공 응답에 적용하는 최소 TTL과 `SERVFAIL` 보관 시간도 별도 설정이다.

같은 버전의 `forward` 플러그인에서는 **어디서 어떤 응답을 받았는지**에 따라 재시도 여부가 달라진다.

- 상위 서버의 응답이 없어 타임아웃이 나면 다른 상위 서버를 시도한다.
- 상위 서버의 `SERVFAIL`은 기본적으로 그대로 전달한다. `failover SERVFAIL`을 설정하면 다음 서버도 시도한다. 헬스 체크 중의 `SERVFAIL`은 서버가 응답할 수 있다는 신호로 본다.
- 동시 질의 한도(`max_concurrent`)를 넘으면 CoreDNS가 직접 `REFUSED`를 반환한다. 상위 서버에는 질의하지 않으므로 그 서버의 장애 횟수도 늘지 않는다.

## 실무 관점
- **주소 전환** — [[#TTL과 캐시|300초 TTL을 60초로 낮추는 예]]처럼 기존 캐시가 만료될 시간을 두고 주소를 바꾼다. 전환이 끝나면 평상시 TTL로 되돌린다.
- **별칭 전환** — CNAME의 대상 이름을 바꿨는지, 대상의 A·AAAA만 바꿨는지 확인한다. [[#CNAME의 TTL은 60초인데 2초로 보인다면|리졸버가 돌려준 TTL]]도 대조한다. 존의 최상위 이름(zone apex, 예: `example.com`)에는 SOA·NS가 필요하다. CNAME을 이 레코드와 함께 둘 수 없으므로 Route 53의 Alias처럼 제공자가 지원하는 기능을 쓴다.
- **리전 간 분산** — 글로벌 서버 로드밸런싱(Global Server Load Balancing, GSLB)에서는 위치나 상태에 따라 다른 주소를 반환한다. Route 53은 지연 시간 또는 가중치 기반 라우팅도 지원한다. 장애 조치 라우팅은 [[#주·보조 엔드포인트가 모두 비정상이면 DNS는 무엇을 반환할까?|주·보조 서버가 모두 비정상일 때의 응답]]까지 확인한다.
- **조회 경로** — 앱이 DNS over HTTPS(DoH)나 DNS over TLS(DoT)로 직접 질의한다면 OS와 다른 리졸버를 쓸 수 있다. 권한 서버가 한 곳뿐이고 그 서버에 문제가 생기면 이미 주소를 저장해 둔 클라이언트와 새로 조회하는 클라이언트의 결과도 달라질 수 있다.

### 작은 조회만 성공하면 DNS의 TCP 경로도 확인한다

DNS는 UDP와 TCP를 모두 사용한다. RFC 7766은 범용 DNS 구현에 양쪽을 지원하도록 요구하며 처음부터 TCP로 조회하는 것도 허용한다. 큰 레코드 집합을 요청했는데 UDP 응답에 `TC`(truncated)가 설정되면, 그 메시지의 응답 섹션만 보고 레코드가 없다고 판단하면 안 된다.

로컬 CoreDNS 1.15.0 권한 서버에 `orders.example.test.`의 TXT 레코드 8개를 넣었다. `dig` 9.10.6에서 이름과 타입은 그대로 두고, 공통으로 `+noedns`를 지정해 UDP 응답 한도를 512바이트로 맞췄다. 전송 순서는 서버의 질의 로그에서 확인했다.

| 추가 옵션 | 서버가 받은 질의 | `dig`에 표시된 응답 |
|---|---|---|
| `+notcp` `+ignore` | UDP 한 번 | `NOERROR`, `tc` 있음, 4개 |
| `+notcp` | UDP → TCP | `NOERROR`, `tc` 없음, 8개 |
| `+tcp` | TCP 한 번 | `NOERROR`, `tc` 없음, 8개 |

`+ignore`는 잘린 응답을 그대로 보여 준다. 이를 빼면 `dig`는 UDP 응답에 `TC`가 있을 때 TCP로 다시 질의하고 최종 응답을 표시한다. 같은 서버에 EDNS로 1232바이트를 알린 별도 실행에서는 UDP 한 번으로 8개를 모두 받았다.

TCP 리스너 없이 UDP만 중계한 별도 경로에서는 작은 A 조회와 잘린 TXT 응답까지 받았다. TXT의 자동 TCP 재조회는 연결 거부로 끝났다. 일부 질의만 실패하면 **어느 구간에서** 잘림 표시 `TC`를 받았는지 찾고, 그 목적지로 TCP 연결도 가능한지 확인한다. 앱에서 리졸버까지의 경로와 리졸버에서 상위 DNS 서버까지의 경로는 따로 확인한다.

### Pod에서 외부 이름을 찾는데 서비스 접미사가 붙는 이유

Kubernetes의 `ClusterFirst` DNS 구성에서는 `demo.svc.cluster.local` 같은 검색 접미사와 `ndots:5`가 Pod의 `resolv.conf`에 들어갈 수 있다. `api.example.test`처럼 점이 두 개인 이름은 접미사를 붙여 먼저 조회할 수 있다. 같은 설정을 `dig` 9.10.6의 검색 옵션에 주고 로컬 DNS가 받은 이름을 확인했다.

입력 이름은 `api.example.test`다. 끝에 점을 붙이는 경우와 `ndots`를 바꾸는 경우를 비교했다.

| 끝에 점 | `ndots` | 질의 순서 |
|---|---:|---|
| 없음 | 5 | 접미사 추가 → 원래 이름 |
| 있음 | 5 | 원래 이름 한 번 |
| 없음 | 1 | 원래 이름 한 번 |

첫 행에서는 `api.example.test.demo.svc.cluster.local.`이 `NXDOMAIN`이어서 원래 이름까지 조회했다. 세 경우 모두 최종 주소는 `192.0.2.42`였다.

**접미사를 붙인 이름에도 주소가 있다면?** 같은 로컬 CoreDNS 1.15.0에 그 이름의 A 레코드 `192.0.2.99`를 추가했다. 첫 행만 결과가 바뀌었다.

```text
끝에 점 없음 · ndots 5
  접미사를 붙인 이름 → 192.0.2.99
  원래 이름은 조회하지 않음
```

나머지 두 경우에는 원래 이름의 `192.0.2.42`를 받았다. 앱이 기대와 다른 주소로 연결되면 검색 목록과 질의 순서, 실제 응답에 적힌 이름을 함께 확인한다.

### 주·보조 엔드포인트가 모두 비정상이면 DNS는 무엇을 반환할까?

Route 53에서 같은 이름에 주 레코드(primary) A와 보조 레코드(secondary) B를 만들고 각각 헬스체크를 연결했다고 하자. AWS가 문서화한 장애 조치 라우팅에서 리졸버가 새로 질의했을 때의 결과다.

| A의 상태 | B의 상태 | Route 53 응답 |
|---|---|---|
| 정상 | 정상 | A |
| 비정상 | 정상 | B |
| 비정상 | 비정상 | A |

헬스체크를 생략한 보조 레코드는 주 레코드의 검사 실패 시 선택된다. 또 DNS 서버가 새 응답에 B를 담기 시작해도, 리졸버에 저장된 A의 TTL이 20초 남았다면 그동안 A가 반환될 수 있다. 장애 조치 중에는 헬스체크가 검사한 실제 엔드포인트, 권한 서버의 새 응답, 애플리케이션 리졸버의 잔여 TTL을 각각 확인한다.

## 심화 Q&A

### Q. 답이 캐시에 없어도 루트를 건너뛸 수 있을까?
`api.example.com`의 주소가 없어도 **위임 정보**는 남아 있을 수 있다. 재귀 리졸버가 `example.com`의 위임을 저장했고 그 권한 서버의 주소도 쓸 수 있으면 해당 서버에 바로 묻는다. 위임 캐시까지 비었을 때는 [[#조회 흐름|루트와 .com 서버를 거치는 조회]]부터 시작한다.

### Q. TTL을 매우 짧게(예: 1초) 설정하면 어떤 문제가 생기는가?
캐시 적중률이 낮아지면 권한 서버의 부하와 조회 지연이 늘 수 있다. 리졸버가 같은 질의를 합치거나 앱이 응답을 저장하기도 하므로 HTTP 요청 수만으로 조회량을 추정하기 어렵다. TTL은 변경 반영 목표와 실제 질의량을 기준으로 정한다. 계획된 전환이라면 기존 TTL만큼 앞서 낮춘다.

### Q. 라운드로빈 DNS로 요청 수를 맞출 수 있을까?
DNS가 A와 B를 번갈아 첫 주소로 줘도 **주소 선택 횟수와 HTTP 요청 수**는 다르다. 캐시된 주소로 새 연결을 맺고 한 연결로 요청을 여러 번 보낼 수도 있다. [[L4와 L7 로드밸런싱#둘 다 라운드로빈이면 요청 수도 비슷해질까?|연결 두 개로 요청 여섯 건을 보낸 실험]]에서는 L4가 두 서버에 연결을 하나씩 나눠도 요청 수는 5대 1이었다.

### Q. DNS가 바뀌어도 Java가 이전 DB에 연결하는 이유는?
RDS 장애 조치로 DNS가 바뀌어도 JVM에 예전 IP가 남거나 풀이 이전 연결을 계속 쓸 수 있다. 어디에 이전 주소가 남았는지 순서대로 좁힌다.

1. 애플리케이션이 쓰는 리졸버가 아직 이전 주소를 돌려주면 DNS 응답과 남은 TTL을 본다.
2. 리졸버는 새 주소를 주는데 같은 Java 프로세스에서 `InetAddress`로 조회한 값이 이전 주소라면 JVM 캐시 정책을 본다.
3. Java 이름 조회도 새 주소라면 이전 상대 주소가 기록된 연결이 풀에서 재사용됐는지 본다.

성공한 `InetAddress` 조회의 캐시 기간은 보안 속성 `networkaddress.cache.ttl`로 정한다. 기본값은 구현마다 다르고 `-1`이면 영구 캐시다. `networkaddress.cache.negative.ttl`은 조회 실패를 기억할 기간이다. `networkaddress.cache.stale.ttl`은 갱신 실패 뒤 만료된 주소를 유지할 기간이다.

JBR 25.0.3과 Oracle JDK 27.0.1.1에서 `InetAddress`에 테스트 리졸버를 연결했다. 첫 조회는 `192.0.2.10`이었다. 성공 TTL 1초가 지난 뒤 조회를 한 번 실패시키고, 곧바로 리졸버가 새 주소 `192.0.2.20`을 반환하도록 했다. 실패 캐시는 2초로 같게 뒀다.

표의 실패는 `UnknownHostException`이다. 두 열은 만료된 주소를 유지할 수 있는 시간이다.

| 다시 조회한 때 | 0초 | 4초 |
|---|---|---|
| TTL 경과 · 리졸버 실패 | 실패 | `192.0.2.10` |
| 리졸버 복구 직후 | 실패 | `192.0.2.10` |
| 실패 후 약 1.4초 | 실패 | `192.0.2.20` |
| 실패 후 2초 넘음 | `192.0.2.20` | `192.0.2.20` |

복구 직후 두 프로세스는 모두 리졸버에 다시 묻지 않았다. 4초 보관 구성은 성공 TTL을 갱신 주기로 사용해 새 주소를 더 일찍 확인했다. 이 표는 JVM의 이름 조회 결과다. DB 풀의 실제 연결 상대는 따로 확인한다. [[HTTP Keep-Alive와 커넥션 풀링#해석한 주소가 바뀌면 풀의 연결도 사라질까?|Java HTTP/1.1 풀]]에서는 주소가 돌아오자 이전 소켓을 다시 썼다.

### Q. 애니캐스트 DNS의 같은 IP로 보낸 질의는 어느 노드로 가는가?
질의는 BGP가 선택한 경로의 노드로 간다. 애니캐스트(Anycast)에서는 여러 지역의 노드가 같은 서비스 IP를 광고한다. IP 하나로 요청을 분산하고 가까운 네트워크 경로를 활용할 수 있다.

서비스 상태를 감시해 문제가 생긴 노드의 경로를 철회하면 다른 노드로 갈 수 있다. BGP 자체는 DNS 프로세스의 장애를 감지하지 않으며 경로가 바뀌는 데도 시간이 걸린다.

### Q. DNS와 로드밸런서 중 어디서 대상을 바꿔야 전환이 빠를까?
로드밸런서의 가상 IP(VIP)를 유지하고 백엔드를 교체하면 DNS 캐시 만료를 기다릴 필요가 없다. DNS에서 주소를 바꾸면 [[#TTL과 캐시|전환 1초 전의 조회 결과]]처럼 일부 리졸버가 이전 주소를 계속 줄 수 있다.

기존 연결은 따로 확인한다. 연결 단위로 분산하면 같은 연결의 후속 요청도 이전 서버가 받을 수 있다. 대상 설정을 반영한 시각과 새 연결의 목적지, 이전 대상에 남은 연결 수를 비교한다.

## 관련 개념
- [L4와 L7 로드밸런싱](L4와%20L7%20로드밸런싱.md) — DNS가 반환한 주소에 연결한 뒤 어느 백엔드가 요청을 받을지 결정하는 단계를 본다.
- [리버스 프록시](리버스%20프록시.md)

## 참고 자료

### 조회와 레코드 선택

- [RFC 1034 §3.6·§4.2·§5.3](https://www.rfc-editor.org/rfc/rfc1034.html) — 별도 자원 레코드의 TTL, CNAME과 존 정점의 SOA·NS, 리졸버의 질의 처리.
- [Route 53 Alias records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html) — 존 정점에서 Alias로 지정할 수 있는 대상.
- [CoreDNS DNS64](https://coredns.io/plugins/dns64/) · [1.15.0의 요청 검사](https://github.com/coredns/coredns/blob/v1.15.0/plugin/dns64/dns64.go#L72-L116) — AAAA 합성 조건과 IPv4에서 들어온 질의의 기본 처리.
- [RFC 4592 §2.2·§3.3.1](https://www.rfc-editor.org/rfc/rfc4592.html#section-3.3.1) · [RFC 8020 §3.1](https://www.rfc-editor.org/rfc/rfc8020.html#section-3.1) — 와일드카드 레코드의 적용 범위와 빈 비단말 자체에 대한 응답.
- [CoreDNS 1.15.0 권한 파일 조회](https://raw.githubusercontent.com/coredns/coredns/v1.15.0/plugin/file/lookup.go) · [캐시의 TTL 계산](https://raw.githubusercontent.com/coredns/coredns/v1.15.0/plugin/pkg/dnsutil/ttl.go) — 와일드카드와 SOA를 선택하는 경로, `MinimalTTLWithMaximum`의 TTL 계산.

### TTL과 캐시 응답

- [RFC 2308 §1–5](https://www.rfc-editor.org/rfc/rfc2308.html#section-1) — CNAME 체인의 최종 이름, NXDOMAIN·NODATA 캐시 키와 SOA 기반 부정 캐시 TTL.
- [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767.html) — TTL 만료 데이터의 serve-stale 응답 조건.
- [CoreDNS 1.15.0 cache 플러그인](https://raw.githubusercontent.com/coredns/coredns/v1.15.0/plugin/cache/README.md) — 최소 TTL, `SERVFAIL`, `serve_stale` 모드와 대기 한도.
- [CoreDNS 1.15.0 캐시 항목](https://raw.githubusercontent.com/coredns/coredns/v1.15.0/plugin/cache/item.go) — `toMsgWithTTL`이 각 레코드에 같은 잔여 TTL을 반영하는 과정.
- [CoreDNS 1.15.0 cache 구현](https://github.com/coredns/coredns/tree/v1.15.0/plugin/cache) — `handler.go`에서 질의 타입을 넣는 `hash` 호출과 만료 응답의 TTL 선택.
- [RFC 9520 §3.2](https://www.rfc-editor.org/rfc/rfc9520.html#section-3.2) — 해석 실패 캐시의 상하한과 상위 재질의 방지.
- [CoreDNS forward 플러그인](https://coredns.io/plugins/forward/) — 상위 서버 재시도, 헬스 체크, `max_concurrent`.

### 전송과 검색 목록

- [RFC 6891 §6.2.3–6.2.5](https://www.rfc-editor.org/rfc/rfc6891.html#section-6.2.3) — EDNS UDP 페이로드 크기와 경로의 수신 한도.
- [RFC 7766 §4–5](https://www.rfc-editor.org/rfc/rfc7766.html#section-4) — UDP 응답 잘림·TCP 재조회·양 전송 지원 요구.
- [BIND 9 `dig` 조회 옵션](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility) — `+search`·`+domain`·`+ndots`의 검색 동작, `+ignore`·`+tcp`·`+noedns`의 전송 옵션.
- [CoreDNS log 형식](https://coredns.io/plugins/log/#log-format) — 서버가 수신한 UDP·TCP 질의와 응답 플래그.
- [OpenJDK jdk-25+36 DnsClient](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/jdk.naming.dns/share/classes/com/sun/jndi/dns/DnsClient.java) — JNDI DNS 리졸버가 잘린 응답을 받았을 때 TCP로 다시 조회하는 경로.
- [RFC 8484 §3](https://www.rfc-editor.org/rfc/rfc8484.html#section-3) · [RFC 7858 §3](https://www.rfc-editor.org/rfc/rfc7858.html#section-3) — HTTPS로 조회할 서버 선택과 DNS over TLS 연결.
- [Kubernetes Service와 Pod의 DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) — `ClusterFirst`에서 검색 목록과 `ndots`가 적용되는 예.

### 주소 전환과 Java 캐시

- [Route 53의 헬스체크와 레코드 선택](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-how-route-53-chooses-records.html) — 주·보조 레코드의 정상 여부에 따른 DNS 응답.
- [Java SE 25 InetAddress](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/InetAddress.html) — 성공·실패·stale 이름 해석 캐시와 보안 속성.
- [Java SE 25 InetAddressResolverProvider](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/spi/InetAddressResolverProvider.html) — Java 이름 해석에 사용할 리졸버 제공 경로.
- [RFC 4786: Operation of Anycast Services](https://www.rfc-editor.org/rfc/rfc4786.html) — §4.4 서비스 상태와 경로 철회.
