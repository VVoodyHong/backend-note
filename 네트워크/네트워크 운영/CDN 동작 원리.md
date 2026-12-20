---
category: "네트워크/네트워크 운영"
tags: ["network", "cdn", "cache", "엣지"]
aliases: ["Content Delivery Network"]
updated: 2026-12-20
---

# CDN 동작 원리

## 핵심 정의
CDN(Content Delivery Network)은 여러 지역의 거점(Point of Presence, PoP)에서 콘텐츠 요청을 처리한다. 사용자가 연결하는 서버를 엣지(edge), 원본을 제공하는 서버를 오리진(origin)이라고 한다. 엣지에 바로 재사용할 수 있는 응답 사본이 있으면 사용자는 오리진까지 왕복하는 시간을 아끼고, 오리진은 처리할 요청이 줄어든다.

이미지·스크립트·동영상은 주로 캐시를 쓴다. 응답을 캐시하지 않는 API에서도 [[#동적 콘텐츠 가속|연결을 재사용하면]] 시간을 아낄 수 있다.

## 동작 원리 / 구조

### 요청 흐름과 캐시 계층

사용자가 `/assets/app.js`를 요청한다. 이 예에서는 사용자와 연결한 엣지와 원본 서버(오리진) 사이에 여러 엣지가 함께 쓰는 중간 캐시 **Origin Shield**를 두었다. 재검증 없이 보낼 수 있는 사본이 있으면 어느 단계에서 조회가 끝날까?
```mermaid
---
config:
  sequence:
    width: 42
    messageMargin: 20
    mirrorActors: false
---
sequenceDiagram
    accTitle: 엣지와 Origin Shield의 적중 여부에 따른 응답 출처
    accDescr: 엣지에 신선한 파일이 있으면 거기서 응답한다. 없으면 Shield를 확인하고 거기도 없을 때만 오리진에 요청한다. 각 경우 사용자에게 응답하는 연결 상대는 엣지다.
    participant U as 사용자
    participant E as 엣지
    participant H as Shield
    participant O as 오리진
    U->>E: GET /assets/app.js
    opt 엣지 미스
        E->>H: 같은 캐시 키로 조회
        opt Shield 미스
            H->>O: 파일 요청
            O-->>H: 응답
        end
        H-->>E: 파일 응답
    end
    E-->>U: 파일 응답
```

**어느 엣지에 도착하는가?** DNS 기반 라우팅은 리졸버의 IP 등으로 위치를 추정해 엣지 주소를 고른다. 애니캐스트(Anycast)에서는 여러 거점이 같은 IP 대역을 알린다. 라우터는 네트워크 간에 경로를 교환하는 BGP의 정책에 따라 경로를 고른다. 두 경우 모두 지도로 봤을 때 가장 가까운 거점에 도착한다는 보장은 없다.

**어디까지 요청을 보내는가?** 엣지에서 바로 쓸 사본을 찾으면 적중(hit)이다. 없으면(miss) Shield를 확인한다. 그림에서는 두 곳 모두 바로 쓸 사본이 없을 때 오리진까지 요청이 간다. 만료 사본은 [[#만료 후에도 이전 응답이 제공되는 경우|재검증 중이거나 오리진에 장애가 있을 때]] 사용할 수도 있다.

**언제 사본을 준비하는가?** 요청이 들어올 때 필요한 콘텐츠를 가져오는 방식을 풀(pull), 배포할 파일을 CDN에 미리 올려 두는 방식을 푸시(push)라고 한다.

### 동적 콘텐츠 가속
CloudFront는 사용자 연결과 별도로 오리진과 맺은 연결을 다음 요청에 재사용할 수 있다. 오리진도 지속 연결을 허용해야 하며 유휴 한도를 넘기면 새 연결이 필요하다. 연결이 이미 열려 있어도 [[#Q. 응답을 캐시하지 않는 API도 CDN을 거치면 빨라질까?|엣지를 거치는 왕복 시간]]은 사용자 위치와 경로에 따라 달라진다.

## 실무 관점

### 배포했는데 이전 버전이 계속 보인다면

1. **브라우저가 CDN까지 요청했는가?** 파일 이름에 콘텐츠 해시를 넣고 HTML도 새 주소를 가리키도록 바꾼다. [[#Q. CDN 캐시를 무효화했는데 브라우저마다 다른 버전이 보이는 이유는?|CDN을 무효화해도 브라우저에 남는 사본]]을 확인한다.
2. **엣지의 사본이 아직 신선한가?** 공유 캐시용 `s-maxage`, 브라우저가 참고하는 `max-age`와 CDN 정책을 대조한다. [[API 버저닝 전략#오리진이 종료된 뒤에도 캐시 응답이 남을 수 있다|오리진은 410을 보내는데 캐시는 200을 보내는 경우]]처럼 오리진을 바꾼 시각과 캐시 만료 시각은 다를 수 있다.
3. **오리진에 갔을 때 언어와 버전 정보가 전달됐는가?** 전달한 값과 [[#오리진 전달 정책과 캐시 키를 따로 검토한다|응답을 구분하는 키]]를 각각 확인한다.

### 만료 후에도 이전 응답이 제공되는 경우

CloudFront는 엣지에 남아 있는 만료 사본을 다음 두 상황에서 쓸 수 있다. 두 지시어 모두 캐시 정책에서 정한 최대 보관 시간(Maximum TTL)의 적용을 받는다.

- `stale-while-revalidate` — 만료 뒤 지정한 시간 동안 이전 응답을 보내며 백그라운드에서 오리진에 재검증한다.
- `stale-if-error` — 오리진이 응답할 수 없거나 일부 5xx로 실패했을 때 이전 응답을 제공한다. 이미 엣지에서 사본이 사라졌다면 사용할 수 없다.

배포 직후 사용자 일부가 이전 응답을 계속 받는다면 브라우저 캐시와 엣지의 stale 응답을 구분한다. [[HTTP 메서드와 상태 코드#같은 본문을 써도 캐시의 재검증 정책은 바뀔까?|304로 브라우저 캐시의 수명이 바뀌는 예]]에서는 다음 조회가 오리진에 도달하지 않는다. 최신성이 중요한 응답에는 엣지에서 이전 사본을 내보낼 수 있는 시간을 정하고, 정상 갱신 중과 오리진 오류 중의 응답을 각각 확인한다.

### 오리진 전달 정책과 캐시 키를 따로 검토한다

캐시 키는 어떤 요청끼리 응답을 공유할지 정한다. CloudFront의 기본 키는 배포 도메인과 URL 경로를 포함한다. 캐시 정책에 넣은 헤더·쿠키·쿼리는 키에 들어가고 오리진에도 전달된다. 오리진 요청 정책은 키에 넣지 않은 값도 추가로 전달할 수 있다.

예를 들어 `/assets/messages.js?lang=ko`와 `?lang=en`은 경로가 같고 쿼리만 다르다. **오리진은 언어를 구별해도 캐시는 두 요청에 같은 파일을 보낼 수 있다.** 로컬 NGINX 1.30.9에서 원본이 요청에 담긴 언어 코드를 본문에 쓰고 60초간 공유 캐시를 허용하게 했다. 캐시를 비운 뒤 한국어, 영어, 한국어 순서로 조회했다.

| 캐시 키에 넣은 값 | 받은 본문 순서 | 원본 호출 |
|---|---|---|
| 경로만 | ko → ko → ko | 1회 |
| 경로와 쿼리 | ko → en → ko | 2회 |

경로만 키로 쓴 첫 행은 영어 요청도 캐시 적중으로 끝났다. 빈 캐시에서 영어로 먼저 조회하면 세 번 모두 영어가 왔다. 언어를 요청 헤더로 구분하는 서비스라면 [[Nginx 리버스 프록시 설정#첫 응답이 언어를 구분하지 않으면|첫 응답의 Vary]]도 확인한다.

이번에는 같은 NGINX의 기본 캐시 키로 `/orders/123`을 세 번 조회했다. 빈 캐시에서 시작해 쿼리 매개변수의 순서만 바꿨다.

```text
?lang=ko&format=json
?format=json&lang=ko
?lang=ko&format=json
```

<details>
<summary>세 요청 중 어느 요청이 캐시에 적중했을까?</summary>
<p><strong>세 번째만 적중했다.</strong> 기본 키에는 쿼리 문자열이 들어가므로 매개변수 순서가 다른 첫 두 요청은 각각 원본까지 갔다.</p>
</details>

오리진이 같은 응답을 줄 때만 쿼리를 정렬하거나 일부 값을 제외한다. [[페이지네이션 전략#커서가 맞는데 첫 페이지가 반복된다면?|목록의 커서를 키에서 빼면]] 첫 페이지가 반복될 수 있다.

개인화된 응답은 공유 캐시 허용 여부부터 정한다. CloudFront의 최소 TTL이 0보다 크면 오리진의 `no-cache`, `no-store`, `private`에도 최소 기간 캐시할 수 있다. 경로별 정책과 [[리버스 프록시#Q. 개인화 응답이 공유 캐시에 들어가면 누가 볼 수 있는가?|서로 다른 사용자에게 전달되는 본문]]을 함께 확인한다.

### 압축 표현의 ETag와 이어받기

오리진에 있던 파일을 CloudFront가 직접 압축하면 강한 ETag `"v1"`은 약한 `W/"v1"`이 될 수 있다. 이 값은 `If-None-Match`로 캐시를 재검증할 때 쓸 수 있다.

이어받을 때는 저장한 조각과 새 응답이 바이트 단위로 같은 표현인지 확인한다. `If-Range`에 ETag를 쓸 때는 같은 인코딩으로 선택된 표현의 **강한** ETag가 필요하다. `200 OK`로 전체가 오면 이전 조각을 교체한다. [[HTTP 메서드와 상태 코드#같은 크기로 파일을 교체하면 이전 조각을 이어 써도 될까?|같은 길이의 파일을 교체한 예]]에서는 태그가 내용 변경을 반영하는지도 살핀다.

Go 1.27.5의 HTTP/1.1 클라이언트로 로컬 서버의 `/report.txt`를 조회했다. 파일은 `0123456789`를 100번 반복한 1,000바이트다. 원본 표현의 태그는 `"identity-7"`, Go의 기본 gzip 압축으로 만든 39바이트 표현의 태그는 `"gzip-7"`이다. 클라이언트 코드에서는 `Accept-Encoding`을 직접 지정하지 않았다.

둘째·셋째 요청에는 `Range: bytes=3-5`를 붙이고, 바로 전 응답의 `ETag`를 요청의 `If-Range`에 넣었다.

| 요청의 `If-Range` | 서버가 고른 표현 | 읽은 결과 |
|---|---|---|
| 없음 · 일반 GET | gzip · 39바이트 | 200 · 압축 해제 후 1,000바이트 |
| `"gzip-7"` | 원본 | 200 · 1,000바이트 전체 |
| `"identity-7"` | 원본 | 206 · `345` |

전송기는 첫 요청에만 `Accept-Encoding: gzip`을 붙였다. 자동으로 압축이 풀려도 **첫 응답의 태그는 압축된 표현**을 가리켰다. 둘째 요청부터는 `Range`가 있어 전송기가 gzip을 자동 요청하지 않았다. 서버가 고른 원본의 태그와 `"gzip-7"`이 달라 전체 파일이 왔다. 셋째 요청은 원본 태그와 일치해 **0부터 센 3~5번 바이트**만 받았다.

CloudFront는 보관된 전체 객체 또는 요청 범위가 있으면 Range GET을 캐시에서 처리할 수 있다. 캐시 미스 때에는 오리진에 더 큰 범위를 요청할 수 있다. 오리진이 범위를 지원하지 않거나 `Transfer-Encoding: chunked`로 응답하면 CloudFront가 전체 객체를 반환하는 경우도 있으므로, 이어받는 클라이언트는 상태 코드와 `Content-Range`를 확인한다.

## 심화 Q&A

### Q. 여러 엣지에서 동시에 캐시 미스가 나면 오리진 부하를 어떻게 줄일까?
Origin Shield와 요청 병합으로 같은 파일을 가져오는 원본 요청 수를 줄일 수 있다. 인기 콘텐츠가 만료되거나 새 버전을 배포한 직후 여러 엣지의 조회가 한꺼번에 원본에 몰리는 현상을 캐시 스탬피드(cache stampede)라고 한다.

요청 병합(request coalescing)은 같은 리소스를 가져오는 작업이 이미 진행 중이면 후속 요청을 기다리게 하고 그 결과를 공유한다. [[Nginx 리버스 프록시 설정#캐시가 비었을 때 뒤 요청을 합치는 조건|빈 공유 캐시에서 원본 호출이 1건과 2건으로 갈리는 예]]는 잠금 대기 한도가 있는 로컬 프록시의 관찰 결과다.

### Q. DNS와 Anycast는 장애 뒤 언제 다른 거점으로 전환되는가?
DNS 기반 라우팅에서는 리졸버가 저장한 주소의 TTL이 남아 있으면 장애 거점으로 새 연결을 시도할 수 있다. Anycast에서는 여러 거점이 같은 IP를 공유한다. 문제가 생긴 거점의 경로를 철회하고 BGP가 다른 경로로 수렴하면 트래픽이 이동한다.

Anycast도 애플리케이션 장애를 감지해 경로 철회까지 연결하는 시간이 필요하다. 경로가 바뀌면 기존 TCP 연결의 패킷도 다른 거점으로 가서 연결이 끊길 수 있다.

### Q. CDN 캐시를 무효화했는데 브라우저마다 다른 버전이 보이는 이유는?
캐시 무효화(purge)는 CDN이 저장한 응답에 적용한다. CDN 내부에 변경이 퍼지는 시간은 제품마다 다르다. 브라우저와 중간 HTTP 캐시는 각자의 만료 정책을 따른다.

오리진의 `/portal.css`를 v2로 바꾸고 CloudFront에서 이 경로의 무효화를 마쳤다고 하자.

- **브라우저 A**에는 아직 유효한 v1이 있다. 로컬 사본을 쓰면 CloudFront에 요청하지 않는다.
- **브라우저 B**에는 로컬 사본이 없다. CloudFront에 요청하면 엣지가 오리진에서 가져온 v2를 받을 수 있다.

파일명을 `/portal-v2.css`로 바꾸고 HTML의 참조도 갱신하면 새 HTML을 받은 브라우저는 새 경로를 조회한다.

관찰한 문제가 옛 서버 주소로 접속하는 현상이라면 [[DNS 조회 과정#TTL과 캐시|DNS 레코드 TTL]]과 이미 열린 연결도 함께 본다. CDN 응답의 만료는 저장한 본문에, DNS 레코드의 TTL은 저장한 주소에 적용된다.

### Q. 응답을 캐시하지 않는 API도 CDN을 거치면 빨라질까?
엣지를 거쳐 네트워크 왕복이 짧아지면 빨라지고, 멀리 돌아가면 오히려 느려진다. 작은 요청·응답을 주고받고 오리진 처리에 80ms가 걸린다고 하자. 경로 차이만 보려고 양쪽 모두 이미 열린 연결을 쓴다.

| 경로별 왕복 시간(RTT) | 사용자가 첫 응답을 받기까지 |
|---|---:|
| 사용자 ↔ 오리진 60ms | 60 + 80 = **140ms** |
| 사용자 ↔ 엣지 12ms, 엣지 ↔ 오리진 40ms | 12 + 40 + 80 = **132ms** |
| 사용자 ↔ 엣지 12ms, 엣지 ↔ 오리진 80ms | 12 + 80 + 80 = **172ms** |

같은 지역의 요청을 비교할 때도 새 연결과 재사용한 연결을 구분해야 경로 차이에 연결 수립 시간이 섞이지 않는다.

### Q. 같은 응답을 CloudFront와 브라우저가 얼마나 오래 쓸까?
`max-age`와 `s-maxage`가 모두 있으면 CloudFront는 공유 캐시용 `s-maxage`를 정책의 최소·최대 TTL 범위에 맞춘다. 브라우저는 `max-age`를 사용한다. 최소 TTL이 60초, 최대 TTL이 120초인 배포에서 오리진이 다음 응답을 보냈다고 하자.

```http
Cache-Control: public, max-age=600, s-maxage=300
```

오리진에서 응답을 만든 뒤 100초가 지나 브라우저가 엣지에서 `Age: 100`인 응답을 받았다. 다른 시간 보정이나 추가 재검증이 없다고 가정한다.

| 저장 위치 | 신선 수명 | 받은 순간의 잔여 시간 |
|---|---:|---:|
| CloudFront | 최대 TTL인 120초 | 20초 |
| 브라우저 | `max-age`의 600초 | 500초 |

20초가 지나면 엣지 사본은 만료되지만 브라우저 사본은 480초가 남는다. 이 브라우저는 로컬 사본을 계속 쓸 수 있다. 다른 사용자가 같은 파일을 요청하면 그때 엣지가 오리진에 확인할 수 있다.

CloudFront는 객체를 저장할 때 수명을 정한다. 표의 시점에 최대 TTL을 60초로 줄여도 기존 사본에는 처음의 120초가 적용된다. 중간 캐시가 304를 보냈다면 [[Nginx 리버스 프록시 설정#저장한 응답의 유효 기간과 재검증|원본에 재검증을 요청했는지]]도 확인한다.

#### 중간 캐시가 `Age`를 반영하는지 확인하기

이번에는 로컬 NGINX 1.30.9의 `proxy_cache`를 중간에 두고 `/app.js`를 요청했다. 상위 서버는 `Age: 3`과 `Cache-Control: public, max-age=60, s-maxage=4`를 반환했다. RFC 9111에 따라 계산하면 공유 캐시가 재검증 없이 쓸 수 있는 시간은 처음부터 **최대 1초**다.

| 첫 조회 이후 | 중간 캐시 | 본문 | 상위 호출 누계 |
|---|---|---|---:|
| 처음 | `MISS` | v1 | 1회 |
| 약 2초 | `HIT` | v1 | 1회 |
| 약 5초 | `EXPIRED` | v2 | 2회 |

이 NGINX 구성은 응답을 받은 시각에 `s-maxage` 4초를 더해 만료 시각을 정했다. 2초 뒤에도 이전 사본을 썼고 클라이언트가 받은 `Age`는 여전히 3이었다. 캐시가 여러 층이면 `Age`만으로 남은 시간을 판단하기 어렵다. 각 층의 적중 기록과 바로 위 서버의 호출 시각을 대조한다.

### Q. 내 CloudFront 배포를 거친 요청만 오리진에 허용하려면?
CloudFront의 관리형 접두사 목록(prefix list)은 여러 배포가 공유하는 원본 요청용 IP 범위를 나타낸다. 이 범위로 접근을 제한해도 어느 배포가 보낸 요청인지는 구별할 수 없다.

공개 ALB를 오리진으로 쓴다면 CloudFront가 추가한 무작위 비밀 헤더를 ALB 리스너에서 확인하고, 일치하지 않는 요청은 기본 규칙으로 거부한다. ALB에 직접 온 요청이나 해당 헤더가 없는 경유 요청이 모두 거부되는지 확인한다.

헤더 이름과 값은 자격 증명으로 관리한다. 로그와 클라이언트 응답에 노출하지 않고 오리진까지 HTTPS로 연결하며 교체 절차를 마련한다. 공개 경로가 필요 없다면 내부 ALB를 쓰는 VPC 오리진도 검토한다.

## 관련 개념
- [리버스 프록시](../DNS와%20로드밸런싱/리버스%20프록시.md)
- [DNS 조회 과정](../DNS와%20로드밸런싱/DNS%20조회%20과정.md)
- [캐시 스탬피드](../../캐시/캐시%20전략/캐시%20스탬피드.md) — 앱 서버 여러 대가 같은 상품을 동시에 찾을 때 DB 조회를 한 번으로 합칠 수 있을까?
- [HTTP Keep-Alive와 커넥션 풀링](HTTP%20Keep-Alive와%20커넥션%20풀링.md) — 프록시 앞뒤의 연결을 따로 재사용하는 조건을 살핀다.

## 참고 자료

### 엣지와 오리진 사이의 경로

- [RFC 4786: Anycast Services](https://www.rfc-editor.org/rfc/rfc4786.html) — 경로 선택·철회·수렴.
- [CloudFront Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html) — 오리진 앞의 선택적 캐시와 같은 객체에 대한 요청 병합.
- [CloudFront의 사용자 지정 오리진 연결](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RequestAndResponseBehaviorCustomOrigin.html) — 오리진 요청 연결의 재사용과 유지 시간.
- [CloudFront의 ALB 접근 제한](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html) — 관리형 prefix list 범위·ALB 비밀 헤더 검사·HTTPS·헤더 교체·VPC origin.

### 캐시 키와 사본의 수명

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) — 공유 캐시·`Vary`·`Cache-Control`, §4.2의 현재 나이와 §5.2.2.10의 `s-maxage`.
- [CloudFront expiration](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html) — TTL 결정 시점·정책 변경 전 사본의 수명과 `stale-while-revalidate`·`stale-if-error`의 Maximum TTL 상한.
- [CloudFront invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html) — 무효화 뒤 재조회와 브라우저·중간 캐시에 남는 사본, 버전이 들어간 이름 사용.
- [NGINX proxy_cache_key](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_key) — 조회 경로와 쿼리가 캐시 키에 포함되는 범위.
- [CloudFront default cache key](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-the-cache-key.html) — 기본 키의 배포 도메인·경로 범위와 쿼리·헤더·쿠키 선택.
- [CloudFront cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-understand-cache-policy.html) — 캐시 키 구성과 Minimum TTL이 0보다 클 때 원본의 캐시 금지 지시어를 처리하는 방식.
- [CloudFront: Control origin requests](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-origin-requests.html) — cache policy 값의 자동 전달과 origin request policy 값의 캐시 키 제외.
- [NGINX 1.30.9 업스트림 캐시 처리](https://raw.githubusercontent.com/nginx/nginx/release-1.30.9/src/http/ngx_http_upstream.c) — `ngx_http_upstream_process_cache_control`에서 현재 시각과 `s-maxage`로 `valid_sec`를 계산하는 경로.

### 압축과 이어받기

- [CloudFront: Serve compressed files](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ServingCompressedFiles.html) — 엣지 압축 시 강한 ETag의 약한 ETag 변환.
- [RFC 9110: If-Range](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.5) — 강한 검증자와 불일치 시 범위 요청 무시.
- [CloudFront: Range GETs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/RangeGETs.html) — 전체·부분 적중과 오리진 응답에 따른 범위 처리.
- [Go 1.27.5 HTTP/1.1 전송기](https://github.com/golang/go/blob/go1.27.5/src/net/http/transport.go#L3026-L3045) — `Range`가 있으면 자동으로 `Accept-Encoding: gzip`을 붙이지 않는 조건.
