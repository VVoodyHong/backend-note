---
category: "네트워크/DNS와 로드밸런싱"
tags: ["network", "dns", "인프라", "캐싱"]
aliases: ["DNS Resolution"]
updated: 2026-12-01
---

# DNS 조회 과정

## 핵심 정의
DNS(Domain Name System)는 도메인 이름의 자원 레코드(Resource Record, RR)를 계층적으로 관리하고 조회하는 분산 시스템이다. 예를 들어 `api.example.com`의 IPv4 주소는 A, IPv6 주소는 AAAA로 질의한다. 메일 서버를 찾을 때는 MX를 질의한다.

클라이언트의 재귀 리졸버가 캐시에서 답을 찾지 못하면 위임을 따라간다. 루트 서버에서 TLD 서버를, TLD 서버에서 해당 존의 권한 서버를 알아낸 뒤 답을 구한다. 서비스가 어떤 주소로 연결되는지에 관여하므로 로드밸런싱, 장애 조치, CDN 경로에 영향을 준다.

## 동작 원리 / 구조

### 조회 흐름

`api.example.com`의 IPv4 주소를 조회하는 예다. 캐시가 적중하면 그 위치에서 답이 돌아온다. 재귀 리졸버가 루트부터 묻는 경로는 위임 캐시도 비어 있다고 가정한다. 도식의 마지막 열은 순서대로 응답하는 루트, `.com`, `example.com` 권한 서버를 한 열에 표시한다. IPv6 주소가 필요할 때는 AAAA를 조회한다.
```mermaid
---
config:
  sequence:
    width: 40
---
sequenceDiagram
    accTitle: 이름 조회가 OS나 재귀 리졸버 캐시에서 끝나는 경우
    accDescr: OS에 주소가 있으면 브라우저가 그 값을 받는다. OS에 없으면 재귀 리졸버에 묻는다. 리졸버도 캐시가 없을 때 루트, com, 권한 서버를 차례로 따라가 주소와 TTL을 받아 응답한다.
    participant C as 앱
    participant O as OS
    participant R as 재귀
    participant D as DNS 서버
    C->>O: IPv4 조회
    alt OS 캐시 적중
        O-->>C: 저장된 주소
    else OS 캐시 미스
        O->>R: A 질의
        opt 재귀 캐시 미스
            R->>D: 루트에 질의
            D-->>R: .com 위임
            R->>D: .com에 질의
            D-->>R: 하위 도메인 위임
            R->>D: 권한 서버에 질의
            D-->>R: 주소와 TTL
        end
        R-->>O: 주소
        O-->>C: IPv4 주소
    end
```

- **재귀 질의(recursive query)**: 클라이언트 → 재귀 리졸버 구간. 리졸버가 최종 답을 찾을 때까지 대신 여러 서버를 순회한다.
- **반복 질의(iterative query)**: 재귀 리졸버 → 루트/TLD/Authoritative 구간. 위임을 받으면 다음 서버를 조회하고, 권한 있는 서버나 캐시에서 최종 답을 얻으면 조회를 끝낸다.
- 실제로는 각 단계에 캐시가 있어 대부분의 질의는 루트까지 가지 않고 리졸버 캐시나 ISP 캐시에서 끝난다.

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

### TTL과 캐시
DNS 레코드의 TTL(Time To Live)은 일반적인 캐시 재사용 시간을 제한한다. TTL이 크면 조회 부하는 줄지만 변경 반영이 늦어지고, 작으면 재조회가 늘어난다. 다만 모든 클라이언트의 전환 완료 시각을 보장하지는 않는다. 애플리케이션의 별도 이름 해석 캐시·기존 연결이 남을 수 있고, RFC 8767의 serve-stale을 지원하는 리졸버는 권한 서버에서 갱신할 수 없을 때 만료된 데이터를 정책에 따라 응답할 수 있다.

DNS 응답의 `TTL 60`은 보통 레코드를 최대 60초 동안 캐시에 재사용할 수 있다는 뜻이다. 같은 응답을 싣는 IPv4 패킷의 TTL은 라우터가 전달할 때 줄이는 별도 값이다. [[OSI 7계층과 TCP-IP 4계층#데이터 캡슐화(encapsulation) 흐름|라우터를 통과하는 프레임]]에서 이 차이를 볼 수 있다.

### 부정 캐시와 새 레코드 생성

부정 캐시(Negative Cache)는 주소 조회의 “없음”도 저장한다. RFC 2308에서 `NXDOMAIN`은 해석한 이름이 없다는 응답으로, 이름과 클래스를 기준으로 캐시한다. `NODATA`는 이름은 있지만 요청한 타입의 레코드가 없는 결과로, 이름·타입·클래스를 기준으로 캐시한다. `api.example.com`에 A만 있을 때 AAAA 조회는 `NODATA`가 될 수 있다.

`api.example.com`의 CNAME이 `blue.example.net`을 가리키고 그 대상 이름이 없으면, 응답에 CNAME과 `NXDOMAIN`이 함께 올 수 있다.

```text
질문           api.example.com. IN A
응답 코드      NXDOMAIN
응답 섹션      api.example.com. IN CNAME blue.example.net.
부재 대상      blue.example.net.
```

응답 코드가 어느 이름을 가리키는지 확인하려면 CNAME 체인의 끝까지 따라간다.

RFC 2308에서 권한 서버가 부정 응답에 넣는 SOA의 TTL은 `min(SOA 레코드 TTL, SOA.MINIMUM)`이다. 새 A 레코드의 TTL을 짧게 주더라도 앞서 저장한 부정 응답의 수명은 달라지지 않는다.

CoreDNS 1.15.0의 `file` 권한 서버와 별도 `cache`·`forward` 리졸버에서 없는 이름을 먼저 조회했다. SOA 레코드 TTL을 9초, MINIMUM을 5초로 두고 캐시의 최소 TTL은 0으로 설정한 경우다.

| 시점 | 권한 서버에 직접 질의 | 캐시 리졸버에 질의 |
|---|---|---|
| 레코드 생성 전 | `NXDOMAIN`, SOA TTL 9초 | 같은 부정 응답 저장 |
| TTL 1초짜리 A 생성 직후 | `192.0.2.42` | `NXDOMAIN`, SOA 잔여 TTL 8초 |
| 첫 부정 응답에서 약 9초 후 | `192.0.2.42` | 새 A를 조회해 반환 |

이 구성에서 실제로 전송한 SOA TTL은 표준 계산값 5초와 달랐다. SOA TTL을 3초, MINIMUM을 5초로 바꾼 대조 실행에서는 약 3초 뒤에 새 주소가 보였다. 진단할 때는 권한 서버와 애플리케이션이 사용하는 리졸버 양쪽의 **응답 코드와 권한 섹션 TTL**을 확인한다. JVM처럼 이름 해석 결과를 따로 저장하는 계층도 있을 수 있다.

`SERVFAIL`이나 타임아웃은 이름·레코드의 부재와 구분한다. RFC 9520을 따르는 리졸버는 권한 서버에 연결하지 못하거나 DNSSEC 검증에 실패하는 등 해석 실패도 1초 이상 5분 이하로 캐시한다. 같은 실패 항목이 남아 있는 동안은 대응하는 상위 질의를 다시 보내지 않으므로, 권한 서버가 복구된 직후에도 일부 리졸버에는 실패가 남을 수 있다. 문제가 나는 리졸버의 응답 코드와 권한 서버 응답, DNSSEC 검증 상태를 비교한다.

CoreDNS 1.15.0의 `cache` 플러그인처럼 DNS 응답을 전달하는 중간 캐시는 구현별로 별도 키와 기간을 쓴다. 이 플러그인은 질의 타입도 캐시 키에 포함하므로 `A`에 대한 `NXDOMAIN`을 받은 뒤 `AAAA`를 상위 서버에 따로 질의할 수 있다. 성공 응답에 적용하는 최소 TTL과 `SERVFAIL` 보관 시간도 별도 설정이다. `serve_stale`의 `immediate`는 만료값을 먼저 반환하고 갱신을 시도하며, `verify`는 상위 응답을 먼저 확인한다. 만료 응답의 TTL은 기본 0이며 이 버전에서는 별도 값을 지정할 수 있다.

같은 버전의 `forward`는 타임아웃 등 응답을 받지 못한 경우 다른 상위 서버를 시도한다. 상위 서버가 `SERVFAIL` 응답을 돌려주면 기본 설정은 그 응답을 전달하며, `failover SERVFAIL`을 설정하면 다음 상위 서버도 시도한다. 헬스 체크의 `SERVFAIL`은 상위 서버가 응답할 수 있다는 신호로 취급한다. `max_concurrent` 초과 시에는 CoreDNS가 상위 서버에 질의하지 않고 `REFUSED`를 돌려주므로 상위 서버의 장애 횟수도 늘지 않는다.

## 실무 관점
- **배포/장애 조치 시 TTL 전략**: 서버 IP를 바꾸거나 블루/그린 전환을 할 계획이 있다면 기존 TTL 이상 여유를 두고 TTL을 짧게(예: 60초) 낮춰두고 전환 후 다시 늘리는 방식을 쓴다. TTL을 낮추지 않고 IP를 바꾸면 일부 클라이언트가 옛 IP로 계속 요청을 보내 장애처럼 보일 수 있다.
- **CNAME과 존 정점(zone apex)**: 존의 최상위 이름(예: `example.com`)에는 SOA·NS가 필요하다. 같은 이름에 CNAME과 이 레코드를 함께 둘 수 없으므로, Route 53의 Alias처럼 해당 서비스를 지원하는 제공자 기능을 사용한다. 일반 CNAME으로 주소를 조회할 때는 별칭과 그 대상의 주소가 별개 레코드로 캐시된다. 별칭의 목적지 이름을 바꿨는지, 같은 대상 이름의 A·AAAA를 바꿨는지에 따라 확인할 잔여 TTL이 다르다.
- **GSLB(Global Server Load Balancing)**: DNS 응답 시 지리적 위치, 상태 확인(health check) 결과에 따라 다른 IP를 반환해 리전 간 트래픽을 분산하거나 장애 리전을 제외하는 방식. Route53의 지연 시간 기반 라우팅, 가중치 기반 라우팅 등이 대표적이다.
- **흔한 장애 패턴**
  - DNS 전파 지연을 고려하지 않고 즉시 트래픽이 옮겨갈 것으로 가정 → 일부 사용자만 새 서버로 이동하는 현상.
  - 애플리케이션의 DNS 캐시·기존 연결 재사용 정책이 DNS 레코드 TTL과 다름 → JDK 25의 `InetAddress`는 `networkaddress.cache.ttl` 등 보안 속성으로 캐시를 제어하며 영구 캐시 설정도 가능하다. 배포된 JDK의 실제 정책과 HTTP connection pool 수명을 확인한다.
  - Authoritative 네임서버 단일 장애점(SPOF) — NS 레코드를 이중화하지 않아 해당 서버 다운 시 도메인 전체 조회 실패.
- **관련 설정/튜닝 포인트**: TTL 값 조정, NS 레코드 다중화, 헬스체크 기반 라우팅 정책, 클라이언트 측 DNS 캐시 TTL(JVM, OS resolver) 점검, DNS-over-HTTPS/TLS 적용 여부.

### 작은 조회만 성공하면 DNS의 TCP 경로도 확인한다

DNS는 UDP와 TCP를 모두 사용한다. RFC 7766은 범용 DNS 구현에 양쪽을 지원하도록 요구하며 처음부터 TCP로 조회하는 것도 허용한다. 큰 레코드 집합을 요청했는데 UDP 응답에 `TC`(truncated)가 설정되면, 그 메시지의 응답 섹션만 보고 레코드가 없다고 판단하면 안 된다.

같은 리졸버에 같은 이름과 타입을 요청해 두 결과를 비교한다. `dig +ignore`는 UDP 잘림 이후의 자동 TCP 재조회를 끄고, `dig +tcp`는 처음부터 TCP를 사용한다. UDP에 `tc`가 보이는데 TCP에서 전체 답이 오면 응답을 재시도한 구간이 정상이다. TCP에서만 연결 오류가 나면 그 리졸버까지의 TCP 경로부터 확인한다.

전통적인 DNS의 UDP 53만 열어둔 방화벽은 작은 응답 테스트를 통과해도 TCP 재조회를 막을 수 있다. 애플리케이션이 쓰는 리졸버와 그 리졸버의 상위 서버 구간을 구분하고, 응답의 TC·오류 코드와 실제 TCP 연결 성공을 확인한다. EDNS로 UDP 크기를 늘렸다는 사실만으로 TCP 지원이 불필요해지는 것은 아니다.

## 심화 Q&A

### Q. 루트 서버가 `api.example.com`의 주소를 주지 않아도 리졸버는 어떻게 답을 찾는가?
클라이언트는 재귀 리졸버에 최종 결과를 요청한다. 위 그림에서 위임 캐시가 비어 있으면 리졸버는 루트의 `.com` 위임, TLD 서버의 `example.com` 위임을 따라 권한 서버에 묻는다. 이때 각 서버는 자신이 알고 있는 답이나 다음에 물을 곳을 돌려준다. 이미 `example.com`의 위임을 캐시한 리졸버는 중간 두 질의를 건너뛸 수 있다.

### Q. TTL을 매우 짧게(예: 1초) 설정하면 어떤 문제가 생기는가?
A. 캐시를 공유하는 질의의 도착률에 따라 적중률이 낮아지고 권한 서버 재조회와 지연이 늘어날 수 있다. 짧은 TTL이라고 모든 HTTP 요청마다 권한 서버를 조회하는 것은 아니며, 리졸버의 캐시 공유·병합과 앱의 별도 캐시가 영향을 준다. TTL은 DNS 변경 반영 목표와 실제 질의량을 기준으로 정하고, 계획된 전환에서는 전환 예정 시각보다 기존 TTL 이상 앞서 낮춘다.

### Q. 애플리케이션에서 DNS 기반 로드밸런싱(라운드로빈 DNS)을 신뢰하기 어려운 이유는?
A. DNS 라운드로빈은 여러 IP를 순서를 바꿔가며 응답하는 방식인데, 클라이언트/OS/애플리케이션 각 단계의 캐싱 때문에 실제 분산 비율이 균등하지 않다. 또한 헬스체크 없이 죽은 IP도 그대로 반환하는 경우가 많아(별도 헬스체크 연동 서비스 제외) 장애 노드로 트래픽이 계속 흘러갈 수 있다. 이 때문에 실제 트래픽 분산과 장애 조치는 L4/L7 로드밸런서에 맡기고, DNS는 리전 단위의 큰 단위 라우팅이나 로드밸런서 자체를 가리키는 용도로 쓰는 것이 일반적이다.

### Q. DB의 DNS 주소가 바뀌었는데 Java 애플리케이션은 왜 이전 서버로 연결하는가?
A. RDS 장애 조치로 DNS가 새 주소를 돌려줘도, JVM이 이전 주소를 캐시하고 있으면 새 DB 연결도 이전 주소로 시도할 수 있다. 캐시 만료와 이미 열린 연결을 재사용하는 기간을 함께 확인한다.

Java SE 25의 `InetAddress` 문서에서 성공 조회의 `networkaddress.cache.ttl` 기본 기간은 구현에 따라 다르며, `-1`은 영구 캐시다. 실패 캐시는 `networkaddress.cache.negative.ttl`, 만료된 주소 재사용은 `networkaddress.cache.stale.ttl`로 별도 제어한다. 과거 SecurityManager 기반 설명을 Java 25에 그대로 적용하지 않는다. 조회 부하와 장애 조치 요구에 맞게 실제 JDK에서 캐시 기간을 정한다.

### Q. Anycast 방식의 DNS 서비스(예: 8.8.8.8, 1.1.1.1)는 일반 DNS 서버와 무엇이 다른가?
A. 애니캐스트(Anycast)는 여러 지역의 노드가 같은 서비스 IP를 광고하는 방식이다. 클라이언트의 요청은 BGP가 선택한 경로의 노드로 간다. 단일 IP로 요청을 분산하고 가까운 네트워크 경로를 활용할 수 있다.

서비스 상태를 감시해 문제가 생긴 노드의 경로를 철회하면 다른 노드로 갈 수 있다. BGP 자체는 DNS 프로세스의 장애를 감지하지 않으며 경로가 바뀌는 데도 시간이 걸린다.

### Q. 리버스 프록시나 로드밸런서 뒤에 있는 서버로 DNS만으로 트래픽을 전환하는 것과, 로드밸런서 설정으로 전환하는 것의 차이는?
A. DNS 전환은 TTL 만료 전까지 구버전 IP로 향하는 요청을 제어할 수 없어 전환이 점진적이고 예측이 어렵다(캐시를 무시하는 클라이언트도 존재). 반면 로드밸런서(L4/L7) 설정 변경은 로드밸런서의 VIP(가상 IP)는 그대로 유지한 채 뒷단 대상 그룹을 교체하므로 DNS 캐시 만료와 독립적으로 전환할 수 있다. 설정 전파, 기존 연결, draining 때문에 모든 요청이 즉시 바뀌는 것은 아니다. 그래서 실무에서는 도메인이 로드밸런서를 가리키게 고정해두고, 실제 배포/전환은 로드밸런서 대상 그룹 수준에서 처리하는 구조를 선호한다.

## 관련 개념
- [L4와 L7 로드밸런싱](L4와%20L7%20로드밸런싱.md) — DNS가 반환한 주소에 연결한 뒤 어느 백엔드가 요청을 받을지 결정하는 단계를 본다.
- [리버스 프록시](리버스%20프록시.md)

## 참고 자료

- [RFC 1034 §3.6·§4.2·§5.3](https://www.rfc-editor.org/rfc/rfc1034.html) — 별도 자원 레코드의 TTL, CNAME과 존 정점의 SOA·NS, 리졸버의 질의 처리.
- [RFC 2308 §1–5](https://www.rfc-editor.org/rfc/rfc2308.html#section-1) — CNAME 체인의 최종 이름, NXDOMAIN·NODATA 캐시 키와 SOA 기반 부정 캐시 TTL.
- [RFC 4786: Operation of Anycast Services](https://www.rfc-editor.org/rfc/rfc4786.html) — §4.4 서비스 상태와 경로 철회.
- [Java SE 25 InetAddress](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/InetAddress.html) — Java SE 25의 성공·실패·stale 이름 해석 캐시와 보안 속성.
- [Route 53 Alias records](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html) — Alias와 zone apex 제약.
- [RFC 8767](https://www.rfc-editor.org/rfc/rfc8767.html) — TTL 만료 데이터의 serve-stale 응답 조건.
- [CoreDNS forward 플러그인](https://coredns.io/plugins/forward/) — 상위 서버 재시도, 헬스 체크, `max_concurrent`.
- [CoreDNS 1.15.0 권한 파일 조회](https://raw.githubusercontent.com/coredns/coredns/v1.15.0/plugin/file/lookup.go) · [캐시의 TTL 계산](https://raw.githubusercontent.com/coredns/coredns/v1.15.0/plugin/pkg/dnsutil/ttl.go) — 부정 응답의 권한 섹션과 수신한 레코드 TTL 처리.
- [CoreDNS cache 플러그인](https://coredns.io/plugins/cache/) — 최소 TTL, `SERVFAIL`, `serve_stale` 모드.
- [CoreDNS v1.15.0 cache 소스](https://github.com/coredns/coredns/tree/v1.15.0/plugin/cache) — 질의 타입이 포함된 캐시 키와 만료 응답의 TTL 설정.
- [RFC 9520 §3.2](https://www.rfc-editor.org/rfc/rfc9520.html#section-3.2) — 해석 실패 캐시의 상하한과 상위 재질의 방지.
- [RFC 7766 §4–5](https://www.rfc-editor.org/rfc/rfc7766.html) — UDP 응답 잘림·TCP 재조회·양 전송 지원 요구.
- [BIND 9 dig 설명](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility) — `+ignore`와 `+tcp`로 재조회 경로 확인.
- [OpenJDK jdk-25+36 DnsClient](https://raw.githubusercontent.com/openjdk/jdk/jdk-25%2B36/src/jdk.naming.dns/share/classes/com/sun/jndi/dns/DnsClient.java) — jdk-25+36 JNDI DNS provider의 truncated 응답 TCP 처리; OS 기본 리졸버와 구분.
