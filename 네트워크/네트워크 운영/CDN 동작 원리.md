---
category: "네트워크/네트워크 운영"
tags: ["network", "cdn", "캐싱", "엣지"]
aliases: ["Content Delivery Network"]
updated: 2026-12-01
---

# CDN 동작 원리

## 핵심 정의
CDN(Content Delivery Network)은 사용자 가까이 분산 배치한 거점(Point of Presence, PoP)에서 콘텐츠 요청을 처리한다. 사용자는 라우팅 정책과 지연·부하에 따라 선택된 엣지 서버(edge server)에 연결한다. 엣지에 오리진(origin)의 응답 사본이 있으면 그 자리에서 응답해 왕복 시간과 오리진에 도달하는 요청을 줄인다.

이미지·스크립트·동영상은 이 캐시 경로를 활용한다. 동적 API도 캐시 가능 여부와 별개로 엣지와 오리진 사이의 경로 최적화나 연결 재사용 효과를 볼 수 있다.

## 동작 원리 / 구조

### 요청 흐름과 캐시 계층

Shield가 구성된 CDN에 정적 파일을 요청하는 예다. DNS나 Anycast로 엣지가 선택된 뒤, 재검증 없이 보낼 수 있는 응답이 어느 층에 있는지에 따라 더 안쪽의 호출이 생략된다.
```mermaid
sequenceDiagram
    accTitle: 엣지와 Origin Shield의 적중 여부에 따른 응답 출처
    accDescr: 엣지에 신선한 파일이 있으면 거기서 응답한다. 없으면 Shield를 확인하고 거기도 없을 때만 오리진에 요청한다. 각 경우 사용자에게 응답하는 연결 상대는 엣지다.
    participant U as 사용자
    participant E as 가까운 엣지
    participant H as Origin Shield
    participant O as 오리진
    U->>E: GET /assets/app.js
    alt 엣지의 신선한 응답 적중
        E-->>U: 엣지에서 응답
    else 바로 보낼 엣지 사본이 없음
        E->>H: 같은 캐시 키의 파일 조회
        alt Shield 적중
            H-->>E: Shield에 저장된 응답
        else Shield 미스
            H->>O: 파일 요청
            O-->>H: 응답
            H-->>E: 응답 전달
        end
        E-->>U: 응답 반환
    end
```

- **사용자를 가까운 PoP로 유도**: 크게 두 가지 방식이 쓰인다.
  - **DNS 기반 라우팅**: CDN의 DNS가 요청자의 위치(resolver IP 기반 추정)에 따라 다른 엣지 IP를 응답. GeoDNS와 결합해 지역별 트래픽 분산.
  - **Anycast**: 여러 PoP가 동일한 IP 주소를 광고(BGP)하고, 라우팅 프로토콜이 BGP 정책상 선호하는 경로의 PoP로 패킷을 보내게 한다. 서비스 상태와 경로 철회를 연동하면 DNS TTL에 의존하지 않는 failover가 가능하지만 감지·BGP 수렴 시간이 필요.
- **Cache Hit / Miss**: 엣지에서 신선한 사본을 찾으면 바로 응답한다. 사본이 없거나 재검증이 필요하면 Shield나 오리진으로 간다. 만료된 사본을 임시로 보낼 수 있는 조건은 아래에서 다룬다.
- **Origin Shield**: 여러 엣지가 동시에 캐시 미스를 겪을 때 오리진에 직접 몰리지 않도록, 엣지와 오리진 사이에 단일 집결 계층을 둬 오리진으로 가는 요청 수를 줄인다.
- **Pull 방식 vs Push 방식**
  - Pull(On-demand): 첫 요청이 들어올 때 엣지가 오리진에서 가져와 캐싱(대부분의 CDN 기본 동작).
  - Push: 콘텐츠를 미리 CDN에 업로드해두는 방식. 트래픽이 예측 가능한 대용량 정적 파일(대규모 배포 자산, 동영상 원본)에 적합.
- **캐시 키(Cache Key)**: 같은 요청으로 볼 기준을 정한다. CloudFront의 기본 키는 배포의 도메인과 URL 경로를 포함한다. 쿼리 문자열·헤더·쿠키를 사용할지는 캐시 정책으로 정한다. 예를 들어 오리진이 `/assets/messages.js?lang=ko`와 `?lang=en`에 서로 다른 파일을 반환한다면 키에도 `lang`이 필요하다.
- **TTL과 무효화(Invalidation/Purge)**: `Cache-Control: max-age`, `s-maxage`로 캐시 유효 시간을 지정한다. 배포 직후 즉시 갱신이 필요하면 CDN의 퍼지(purge) API를 호출해 특정 경로/태그 단위로 캐시를 강제 삭제한다.

### 동적 콘텐츠 가속
캐시에 저장할 수 없는 응답은 매번 오리진까지 간다. CloudFront는 사용자 연결과 별도로 오리진과 맺은 연결을 일정 시간 유지해 다음 요청에서 재사용할 수 있다. 오리진도 지속 연결을 허용해야 하며, 유휴 시간이 지나면 다음 요청에서 새 연결을 맺는다. 엣지를 경유한 왕복 시간이 직접 연결보다 짧은지는 사용자 위치와 실제 경로에 따라 달라진다.

CDN이 모든 Vary 헤더를 자동으로 캐시 키에 반영한다고 가정하지 않는다. CloudFront에서는 cache policy로 필요한 헤더·쿠키·쿼리를 명시한다. 특히 Minimum TTL이 0보다 크면 origin의 no-cache, no-store, private에도 최소 기간 캐시할 수 있다고 문서화되어 있으므로 개인화 경로는 캐시 정책 자체를 점검한다.

## 실무 관점
- **언제 쓰는지**: 정적 자원 서빙, 이미지/동영상 트래픽 분산, 글로벌 사용자를 대상으로 한 지연시간 단축, DDoS 흡수(대량 트래픽을 엣지 레벨에서 필터링), TLS Termination을 엣지에서 처리해 오리진 부담 경감.
- **캐시 정합성 트레이드오프**: 캐시는 항상 "최신성 vs 성능"의 트레이드오프를 가진다. TTL을 길게 두면 오리진 부하는 줄지만 배포 후 오래된 콘텐츠가 노출될 위험이 커지고, TTL을 짧게 두면 오리진 부하 감소 효과가 줄어든다.
- **흔한 실수/장애 패턴**
  - 배포 시 정적 자산의 파일명을 그대로 두고 내용만 바꿔서, 퍼지 없이는 사용자가 계속 이전 버전을 받는 문제(해시가 포함된 파일명 전략(fingerprinting)으로 예방).
  - `Cache-Control: private`이 필요한 개인화 응답을 CDN이 공용 캐시로 캐싱해 다른 사용자에게 노출되는 사고. 이 부분은 [[리버스 프록시]] 노트의 캐싱 위험 논의와 동일한 원인 구조를 공유한다.
  - 오리진이 인터넷에 공개되어 있으면 CDN 장애 여부와 관계없이 직접 접근으로 WAF·요청 제한을 우회할 수 있다. CDN IP 대역 제한과 내 배포의 오리진 요청 검증을 함께 적용한다.
  - 캐시 미스가 특정 시점(콘텐츠 만료, 신규 배포)에 몰려 오리진에 순간적으로 트래픽이 집중되는 캐시 스탬피드(cache stampede).
- **관련 설정/튜닝 포인트**: `Cache-Control`/`Vary`/`ETag` 헤더 설계, 캐시 키 정규화(쿼리스트링 정렬, 불필요한 파라미터 제외), Origin Shield 활성화, 퍼지 API 자동화(CI/CD 배포 파이프라인에 연동), WAF/Rate Limiting 룰.

### 만료 후에도 이전 응답이 제공되는 경우

CloudFront의 `stale-while-revalidate`는 캐시가 만료된 뒤 정한 시간 동안 이전 응답을 내보내며 백그라운드에서 오리진 응답을 갱신할 수 있게 한다. `stale-if-error`는 오리진이 응답할 수 없거나 일부 5xx로 실패할 때 이전 응답을 제공한다. 두 지시어 모두 CloudFront의 Maximum TTL 범위 안에서 동작한다. 엣지에 객체가 남아 있어야 하므로 장애 시 이전 응답의 제공을 보장하는 설정으로 보기는 어렵다.

배포 직후 사용자 일부가 이전 응답을 계속 받는다면 브라우저 캐시와 엣지의 stale 응답을 구분한다. 최신성이 중요한 응답에는 허용할 stale 기간을 명시하고, 정상 갱신 중과 오리진 오류 중의 응답을 각각 확인한다.

### 오리진 전달 정책과 캐시 키를 따로 검토한다

CloudFront의 캐시 정책(cache policy)에 포함한 헤더·쿠키·쿼리는 캐시 키에 들어가고 오리진에도 전달된다. 반면 오리진 요청 정책(origin request policy)은 값을 오리진으로 전달하면서 캐시 키에는 넣지 않을 수 있다. 따라서 “사용자 구분 헤더를 전달했다”는 사실만으로 사용자별 캐시가 분리되지는 않는다. 오리진이 그 값에 따라 응답을 바꾸는데 동일 캐시 키를 쓰면, 첫 요청이 만든 응답을 다른 요청이 캐시 적중(hit)으로 받을 수 있다.

예를 들어 통화·언어별 응답을 캐시하려면 실제 응답을 바꾸는 값을 키에 반영하고, 인증된 개인화 경로는 공유 캐시 허용 여부부터 결정한다. 키 정규화·파라미터 제외도 오리진이 같은 응답으로 취급하는 값에만 적용한다. 검증은 사용자 A의 캐시 미스(miss) 뒤 사용자 B가 같은 경로로 접근하는 순서와 그 역순을 모두 포함한다. 오리진 로그에서 전달값만 확인하지 말고, 적중 응답의 본문·계정 경계까지 확인한다.

### 압축 표현의 ETag와 이어받기

오리진에 있던 파일을 CloudFront가 직접 압축하면 강한 ETag `"v1"`은 약한 `W/"v1"`이 될 수 있다. 이 값은 `If-None-Match`로 캐시를 재검증할 때 쓸 수 있다.

파일 일부를 저장한 뒤 이어 받으려면 저장한 조각과 새 응답이 바이트 단위로 같은 표현인지 확인해야 한다. `If-Range`에 ETag를 쓸 때는 같은 인코딩으로 선택된 표현의 **강한** ETag가 필요하다. 전체 `200 OK`를 받으면 이전 조각을 새 응답으로 교체한다. [[HTTP 메서드와 상태 코드#대용량 다운로드의 재개와 If-Range]]

CloudFront는 보관된 전체 객체 또는 요청 범위가 있으면 Range GET을 캐시에서 처리할 수 있다. 캐시 미스 때에는 오리진에 더 큰 범위를 요청할 수 있다. 오리진이 범위를 지원하지 않거나 `Transfer-Encoding: chunked`로 응답하면 CloudFront가 전체 객체를 반환하는 경우도 있으므로, 이어받는 클라이언트는 상태 코드와 `Content-Range`를 확인한다.

## 심화 Q&A

### Q. 캐시 스탬피드(cache stampede)는 왜 발생하고, CDN 레벨에서는 어떻게 완화하는가?
A. 인기 콘텐츠가 동시에 만료되거나 신규 배포 뒤 여러 엣지에서 캐시 미스가 나면, 같은 콘텐츠를 가져오는 요청이 원본 서버에 몰린다.

Origin Shield는 여러 엣지의 원본 접근을 중간 캐시로 모은다. 요청 병합(request coalescing)은 같은 리소스를 가져오는 작업이 이미 진행 중이면 후속 요청을 기다리게 하고 그 결과를 공유한다.

### Q. Anycast 기반 라우팅과 DNS 기반 GeoDNS 라우팅의 차이는 무엇이고 장애 조치 속도에 어떤 영향을 주는가?
A. DNS 기반 라우팅은 리졸버가 캐싱한 DNS 응답의 TTL이 만료되기 전까지는 장애가 발생한 PoP로 계속 트래픽이 흘러갈 수 있다. 반면 Anycast는 IP 주소 자체를 여러 PoP가 공유하고 BGP 라우팅 광고를 철회하고 다른 경로로 수렴하면 트래픽이 이동한다. 애플리케이션 장애 감지와 라우팅 연동이 필요하므로 즉시 전환을 보장하지 않는다. 다만 Anycast는 라우팅 변경(경로 재수렴) 중 짧은 순간 세션이 다른 PoP로 옮겨가며 TCP 연결이 끊길 수 있다는 트레이드오프가 있다.

### Q. CDN 퍼지(purge)를 호출해도 사용자에게 오래된 콘텐츠가 계속 보이는 경우가 있는 이유는?
A. 퍼지는 CDN 엣지 캐시만 지운다. 브라우저 자체 캐시나 중간 경로의 다른 캐시(사내 프록시, ISP 캐시)에 남아있는 사본, 혹은 아직 퍼지가 전파되지 않은 일부 PoP가 원인일 수 있다. 퍼지 범위·전파 시간·완료 보장은 CDN별 API 계약을 확인한다. 배포 직후 정합성이 중요한 리소스는 퍼지에만 의존하지 말고 파일명에 버전/해시를 포함시켜 애초에 캐시 키 자체를 바꾸는 전략이 더 안전하다.

### Q. 동적 API 응답처럼 캐싱이 불가능한 트래픽에도 CDN을 앞에 두는 것이 의미가 있는가?
오리진 처리 시간은 그대로여도 연결 수립이나 네트워크 왕복에서 시간을 줄일 수 있다. 반대로 엣지를 돌아가는 경로가 더 길면 지연이 늘 수 있다. 연결은 이미 열려 있고 작은 요청·응답에 오리진 처리 80ms가 걸린다고 가정하자. 아래 수치는 경로의 영향만 보는 계산 예다.

| 경로별 RTT | 사용자가 첫 응답을 받기까지 |
|---|---:|
| 사용자 ↔ 오리진 60ms | 60 + 80 = **140ms** |
| 사용자 ↔ 엣지 12ms, 엣지 ↔ 오리진 40ms | 12 + 40 + 80 = **132ms** |
| 사용자 ↔ 엣지 12ms, 엣지 ↔ 오리진 80ms | 12 + 80 + 80 = **172ms** |

같은 사용자 지역에서 직접 연결과 CDN 경유를 비교할 때는 연결을 새로 맺은 요청과 재사용한 요청을 구분한다. 이미 열린 연결끼리 비교해야 위 계산처럼 경로 차이를 볼 수 있다.

### Q. `Cache-Control: max-age`와 CDN 콘솔에서 별도로 지정한 TTL이 다르면 어떤 값이 우선하는가?
응답에 두 지시어가 모두 있으면 CloudFront는 공유 캐시용 `s-maxage`를 정책의 최소·최대 TTL 범위에 맞추고, 브라우저는 `max-age`를 사용한다. CloudFront의 최소 TTL이 60초, 최대 TTL이 120초인 배포에서 오리진이 다음 응답을 보냈다고 하자.

```http
Cache-Control: public, max-age=600, s-maxage=300
```

- **CloudFront**는 공유 캐시용 300초를 정책의 상한으로 제한해 120초의 신선 수명을 사용한다.
- **브라우저**는 `max-age`에 따른 600초의 신선 수명을 사용한다. 이미 `Age: 100`인 응답을 받으면 다른 시간 보정이 없을 때 남은 수명은 약 500초다.

따라서 120초가 지나 엣지가 재검증해도 이미 받아 둔 브라우저 사본은 계속 신선할 수 있다. 배포에서 엣지 갱신과 기존 브라우저의 갱신을 따로 확인해야 하는 이유다.

### Q. 오리진 서버가 CDN을 거치지 않고 직접 공격받는 상황을 막으려면 어떤 조치가 필요한가?
A. CDN 사업자의 IP 허용목록은 그 사업자에서 온 트래픽을 제한할 뿐 특정 고객·배포를 인증하지 않는다. CloudFront의 관리형 prefix list도 사업자 범위의 네트워크 제어이므로, 다른 배포를 경유한 접근까지 내 배포의 요청으로 신뢰하면 안 된다.

인터넷에 공개된 ALB를 오리진으로 쓴다면 CloudFront가 추가하는 무작위 비밀 헤더를 ALB listener에서 검사하고, 불일치 요청은 기본 규칙으로 거부한다. 헤더 이름·값은 자격증명으로 취급해 로그·클라이언트 응답에 노출하지 않고, CloudFront→오리진 HTTPS와 교체 절차를 구성한다. 직접 ALB 접근과 헤더 없는 다른 경유 요청이 모두 거부되는지 확인한다. private ALB를 쓰는 VPC origin 등 접근 경로 자체를 비공개로 만드는 방식도 요구사항에 맞게 검토한다.

## 관련 개념
- [리버스 프록시](../DNS와%20로드밸런싱/리버스%20프록시.md)
- [DNS 조회 과정](../DNS와%20로드밸런싱/DNS%20조회%20과정.md)
- [L4와 L7 로드밸런싱](../DNS와%20로드밸런싱/L4와%20L7%20로드밸런싱.md)
- [TLS Handshake 과정](../HTTP와%20HTTPS/TLS%20Handshake%20과정.md)

## 참고 자료

- [RFC 4786: Anycast Services](https://www.rfc-editor.org/rfc/rfc4786.html) — 경로 선택·철회·수렴.
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) — 공유 캐시·Vary·Cache-Control.
- [RFC 9110: If-Range](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.5) — 강한 검증자와 불일치 시 범위 요청 무시.
- [CloudFront의 사용자 지정 오리진 연결](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorCustomOrigin.html) — 오리진 요청 연결의 재사용과 유지 시간.
- [CloudFront expiration](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html) — TTL 정책과 `stale-while-revalidate`·`stale-if-error`의 Maximum TTL 상한.
- [CloudFront default cache key](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html) — 기본 키의 배포 도메인·경로 범위와 쿼리·헤더·쿠키 선택.
- [CloudFront cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-understand-cache-policy.html) — cache key·Minimum TTL 예외.
- [CloudFront: Control origin requests](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-origin-requests.html) — cache policy 값의 자동 전달과 origin request policy 값의 캐시 키 제외.
- [CloudFront: Serve compressed files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ServingCompressedFiles.html) — 엣지 압축 시 강한 ETag의 약한 ETag 변환.
- [CloudFront: Range GETs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RangeGETs.html) — 전체·부분 적중과 오리진 응답에 따른 범위 처리.
- [CloudFront의 ALB 접근 제한](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html) — 관리형 prefix list 범위·ALB 비밀 헤더 검사·HTTPS·헤더 교체·VPC origin.
