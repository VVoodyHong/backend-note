---
category: "보안/애플리케이션 보안"
tags: ["security", "ssrf", "http", "클라우드보안", "input-validation"]
aliases: ["SSRF", "Server-Side Request Forgery"]
updated: 2026-12-20
---

# SSRF와 아웃바운드 요청 검증

## 핵심 정의
서버 측 요청 위조(Server-Side Request Forgery, SSRF)는 외부 입력을 받은 서버가 원래 허용하지 않은 목적지로 요청을 보내는 문제다. 이미지 미리보기나 웹훅에서 사용자가 주소를 고를 수 있더라도, 그 주소로 연결할 권한은 서버의 네트워크와 자격 증명에서 나온다.

응답을 사용자에게 보여 주지 않는 블라인드 SSRF(blind SSRF)에서도 서버가 보낸 요청은 이미 상대 서비스에 도착했을 수 있다. 검사는 **연결하기 전**에 한다. API로 직접 받은 URL과 문서 변환 중 읽는 외부 리소스에 같은 원칙을 적용한다.

## 동작 원리 / 구조

### 목적지를 문자열에서 실제 연결까지 검증한다

정산 파일을 보낼 파트너가 둘뿐이면 앱이 파트너 ID를 받아 서버 설정에서 목적지와 자격 증명을 고른다. 고객이 웹훅 주소를 직접 등록할 수 있다면 **큐에 넣은 뒤에도 발송 권한이 남아 있을까?**

| 시각 | 웹훅 처리 |
|---|---|
| 09:00 | 고객이 등록한 파트너 A의 웹훅으로 보낼 작업을 큐에 넣는다. |
| 09:05 | 고객이 A와의 연동을 해지한다. |
| 09:10 | 워커가 큐에서 꺼내 현재 등록 상태를 확인하고 전송을 중단한다. |

연동이 유지되고 있어도 전송·재시도 때마다 아래 순서로 목적지를 확인한다.

```mermaid
flowchart TD
    accTitle: 아웃바운드 요청에서 목적지를 결정하는 검사
    accDescr: 목적지와 IP가 허용되면 검사한 주소로 연결한다. 리다이렉트를 허용하면 새 주소도 같은 검사를 거친다. 허용하지 않은 경우에는 중단하고, 최종 응답은 크기와 형식을 확인한다.
    I{"목적지와 IP가<br/>허용되는가?"}
    I -->|허용| C["검사한 주소로 연결"]
    I -->|거부| X["중단"]
    C --> R{"받은 응답"}
    R -->|최종| O["크기·형식<br/>확인"]
    R -->|리다이렉트| G{"따라갈 수<br/>있는가?"}
    G -->|아니요| X
    G -->|예| N["새 URL"]
    N --> I
```

외부 요청을 보내는 워커와 송신 경로를 내부 서비스와 분리한다. 아래 단계마다 어떤 값을 검사했고 **실제 요청에도 그 제한이 적용됐는지** 확인한다.

| 단계 | 적용할 정책 | 놓치기 쉬운 점 |
|---|---|---|
| 파싱 | 스킴·호스트·포트 허용 목록 | 클라이언트와 다른 URL 해석 |
| 이름 해석 | DNS 결과와 실제 연결 주소 검사 | IPv4만 검사하거나 연결 전 다시 조회 |
| 이동 | 기본 차단, 허용 시 목적지마다 재검사 | 첫 URL만 확인 |
| 네트워크 | 필요한 송신 경로만 허용 | 워커에서 관리망에 접근 가능 |
| 응답 | 형식·크기·처리 시간 제한 | 원문 노출, 변환 중 자원 고갈 |

검증기와 HTTP 클라이언트는 같은 방식으로 URL을 해석해야 한다. 리다이렉트를 따라가면 바뀐 목적지에도 같은 검사를 거친다.

인터넷에서 파일을 받는 기능이라면 RFC 1918의 사설 IPv4 주소 외에도 루프백·링크 로컬·클라우드 메타데이터·조직 내부 주소를 구분한다. IPv6에도 목적지 정책을 적용한다. 정당한 내부 호출은 별도 경로와 명시적인 허용 목록을 사용한다.

### DNS 검사와 연결 사이의 차이

DNS에서 얻은 IPv4(A)·IPv6(AAAA) 주소를 모두 확인한다. 이미지 서버 이름이 처음에 허용된 IP로 해석돼도 [[DNS 조회 과정#TTL과 캐시|리졸버의 캐시 상태]]에 따라 이후 결과가 달라질 수 있다. 실제로 목적지에 연결하는 쪽에서 주소를 제한한다.

- **직접 연결할 때**는 워커의 HTTP 클라이언트가 검증한 주소 집합 안에서만 접속하게 한다.
- **송신 프록시(egress proxy)를 거칠 때**는 워커와 프록시가 서로 다른 주소를 받을 수 있다. 프록시가 최종 목적지 정책을 적용하는지 확인한다.

Java SE 25 `HttpClient.Builder`는 별도 설정이 없으면 기본 `ProxySelector`를 사용한다. 코드에서 프록시를 지정하지 않았어도 실행 환경에서 어떤 경로를 선택했는지 확인한다.

HTTPS에서는 원래 호스트 이름으로 서버 이름 표시(SNI)와 인증서의 호스트 이름 검증도 유지한다. URL의 호스트를 IP로 교체하면서 인증서 검증을 끄면 서버의 신원을 확인할 수 없게 된다.

### HTTPS 리다이렉트면 새 목적지도 허용해도 될까?

Java SE 25 `HttpClient`는 기본값 `NEVER`에서 리다이렉트를 자동으로 따라가지 않는다. `NORMAL`은 HTTPS에서 HTTP로 내려가는 이동을 막지만 서비스가 정한 허용 도메인까지 확인해 주지는 않는다.

이미지 워커가 `images.notes.test`의 HTTPS 443 포트만 허용한다. 최초 URL `https://images.notes.test/catalog/item`을 기준으로 `URI.resolve()`에 두 `Location` 값을 넣었다. 네트워크 요청 없이 다음 요청의 후보만 비교했다.

- `/v2/cover.png`는 원래 호스트와 HTTPS를 유지한다. 포트가 생략돼 기본 포트 443을 쓴다. 이 세 조건을 통과해도 새 연결을 열기 전에 실제 연결 주소를 확인한다.
- `https://downloads.notes.test/cover.png`라면 허용 목록에 없는 호스트다. HTTPS여도 후속 요청을 보내지 않는다.

웹훅의 `POST`가 `307` 응답을 받아 자동으로 이동하면 요청 메서드가 유지된다. 본문을 새 목적지에도 전달해도 되는지 판단할 수 없다면 이동을 중단한다.

### EC2 메타데이터 방어

EC2 인스턴스 메타데이터 서비스의 버전 2(IMDSv2)를 쓰는 클라이언트는 먼저 PUT으로 세션 토큰을 발급받는다. 이 토큰을 메타데이터 요청 헤더에 넣는다. `HttpTokens=required`는 IMDSv1을 허용하지 않는 설정이다. IMDSv2는 일부 SSRF에 대한 추가 방어이며 임의의 메서드·헤더·응답 처리를 제어할 수 있는 SSRF까지 제거하는 것은 아니다.

메타데이터가 불필요하면 접근을 차단한다. 필요한 워크로드에는 최소 권한 IAM 역할과 네트워크 격리를 함께 적용한다. `HttpPutResponseHopLimit`은 토큰 PUT **응답**의 홉(hop) 수를 제한한다. 값을 1로 두면 컨테이너가 응답을 받지 못할 수 있다. 값을 낮추기 전에 네트워크 경로와 자격 증명 전달 방식을 확인한다.

## 실무 관점

- **요청을 만드는 위치**를 찾는다. API 본문의 URL뿐 아니라 저장된 웹훅 주소, 리다이렉트 대상, 이미지·XML·PDF 안의 외부 참조까지 확인한다.
- **자격 증명**은 목적지별로 분리한다. 외부 파일 요청에 내부 서비스용 `Authorization` 헤더·쿠키·클라이언트 인증서를 재사용하지 않는다. 이동할 때 인증 정보가 새 목적지로 넘어가는지도 확인한다.
- **다운로드·변환 한도**는 정상 데이터 분포를 기준으로 정한다. 전체 처리 시간 외에 동시 작업 수, 수신 바이트 수, 압축 해제 후 크기도 제한한다.
- **운영 기록**에는 허용·거부한 목적지, 선택한 IP, 리다이렉트 횟수와 차단 사유를 남긴다. 민감한 쿼리 값과 토큰은 제외한다. 검증에는 통제된 테스트 서버를 사용한다.

## 심화 Q&A

### Q. CORS를 엄격하게 설정하면 SSRF도 막을 수 있는가?
CORS는 브라우저의 교차 출처 접근 정책이고 SSRF의 요청 주체는 서버다. 서버의 HTTP 클라이언트에는 브라우저의 CORS 검사가 적용되지 않으므로 목적지 검증과 송신 경로 통제가 별도로 필요하다.

### Q. 워커가 목적지를 검증했다면 프록시도 같은 주소에 연결할까?
프록시가 호스트 이름을 다시 해석한다면 다를 수 있다. 워커에서 허용한 호스트와 실제 접속한 IP를 요청 ID로 연결해 두면 [[#DNS 검사와 연결 사이의 차이|최종 연결을 담당하는 쪽]]에서 적용한 정책과 결과를 확인할 수 있다.

### Q. IMDSv2를 강제했는데 왜 IAM 최소 권한이 여전히 필요한가?
IMDSv2가 요청의 애플리케이션 업무 의도를 검증하지는 않는다. SSRF 외에도 코드 실행·자격증명 유출 경로가 있고, 메타데이터 접근에 성공했을 때 피해 범위는 역할 권한에 좌우된다. IMDS 설정과 [[클라우드 IAM 최소 권한 원칙]]은 서로 다른 방어 계층이다.

## 관련 개념

- [OWASP Top 10](OWASP%20Top%2010.md)
- [DNS 조회 과정](../../네트워크/DNS와%20로드밸런싱/DNS%20조회%20과정.md)
- [NAT와 방화벽 기초](../../네트워크/네트워크%20운영/NAT와%20방화벽%20기초.md)
- [VPC 구조](../../인프라와%20운영/클라우드/VPC%20구조.md)
- [클라우드 IAM 최소 권한 원칙](../../인프라와%20운영/보안%20운영/클라우드%20IAM%20최소%20권한%20원칙.md)
- [시크릿 관리](../../인프라와%20운영/IaC와%20배포/시크릿%20관리.md)
- [CORS 설정](../../Spring/웹%20심화/CORS%20설정.md) — 브라우저에서는 사전 요청과 실제 요청 중 어느 쪽에서 막혔는지 구분한다.

## 참고 자료

- [CWE-918](https://cwe.mitre.org/data/definitions/918.html) — CWE 4.20의 정의·신뢰 경계·영향.
- [OWASP API Security Top 10 API7](https://api-security.owasp.org/editions/2023/en/0xa7-server-side-request-forgery/) — 외부 요청 격리, 프로토콜·포트 허용 목록, 리다이렉트 비활성화, 응답 노출 방지.
- [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [RFC 1918 §3](https://www.rfc-editor.org/rfc/rfc1918.html#section-3) — 사설 IPv4 주소 범위, A·AAAA와 실제 목적지 검사, DNS 변경과 네트워크 통제.
- [OWASP URL Parser 연구 자료](https://cheatsheetseries.owasp.org/assets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet_Orange_Tsai_Talk.pdf) — 검증 후 재해석과 URL 파서 불일치의 원리.
- [AWS IMDS 사용](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — IMDSv2 세션 토큰과 요청 흐름.
- [AWS IMDS 옵션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html) — HttpTokens와 PUT 응답 hop limit, 컨테이너 고려 사항.
- [Java SE 25 URI.resolve](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/net/URI.html#resolve(java.lang.String)) — 기준 URI에서 상대·절대 주소를 해석하는 규칙.
- [RFC 9110 §4.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-4.2.2) · [§15.4.8](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.8) — HTTPS 기본 포트와 `307`을 따라갈 때 요청 메서드 유지.
- [Java SE 25 HttpClient.Redirect](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.Redirect.html) — Java SE 25 Redirect 정책의 NEVER·NORMAL과 HTTPS→HTTP 예외.
- [HttpClient.Builder](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.Builder.html) — Java SE 25의 기본 redirect 정책·ProxySelector.
