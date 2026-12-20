---
category: "보안/인증과 인가"
tags: ["security", "sso", "saml", "oidc", "federation", "identity", "authentication"]
aliases: ["Single Sign-On", "SSO", "SAML", "OIDC", "싱글 사인온", "OpenID Connect"]
updated: 2026-12-20
---

# SSO와 SAML과 OIDC

## 핵심 정의
싱글 사인온(Single Sign-On, SSO)을 쓰면 사내 포털에 로그인한 뒤 비용 정산 앱에서도 같은 신원 제공자(Identity Provider, IdP)의 인증 결과를 재사용할 수 있다. 정산 앱은 [[#사내 앱이 받는 인증 결과 비교|그 결과를 검증]]하고 **자체 로그인 세션**을 만든다. 서로 신뢰하는 시스템 사이에서 인증을 맡기는 방식을 연합 인증(federated authentication)이라 한다.

## 동작 원리 / 구조

### 사내 앱을 열 때 어떤 요청이 브라우저를 지나가는가?

포털에 로그인한 뒤 정산 앱을 처음 연다. 신원 제공자(IdP)가 기존 로그인을 인정하면 사용자는 비밀번호를 다시 입력하지 않아도 된다. **브라우저가 정산 앱에 전달하는 값**은 프로토콜마다 다르다.

- SAML(Security Assertion Markup Language) 2.0에서는 인증 결과를 담은 XML 응답이 온다.
- OIDC(OpenID Connect)의 인가 코드 방식에서는 일회용 코드가 온다. 그림의 정산 앱은 PKCE(Proof Key for Code Exchange)로 로그인 시작과 코드 교환을 연결한다. 처음에는 `code_challenge`를 보내고, 코드를 토큰으로 교환할 때는 그 값을 만드는 데 쓴 `code_verifier`를 IdP에 보낸다.

```mermaid
---
config:
  sequence:
    messageMargin: 15
    noteMargin: 5
    boxMargin: 5
    actorMargin: 24
    width: 64
    mirrorActors: false
---
sequenceDiagram
    accTitle: 사내 앱의 로그인 세션이 만들어지는 과정
    accDescr: 브라우저는 IdP에서 기존 세션을 사용하거나 새로 로그인한 뒤, SAML 응답 또는 OIDC 코드를 사내 앱에 전달한다. 코드 방식에서는 앱이 IdP와 서버 간 통신으로 코드를 교환한다. 인증 결과를 검증한 앱은 자기 세션을 만든다.
    participant U as 브라우저
    participant SP as 사내 앱
    participant I as IdP
    U->>SP: 앱 접근
    SP-->>U: IdP로 이동
    U->>I: 인증 요청
    Note over U,I: 기존 세션 사용 또는 새 로그인
    I-->>U: SAML 응답 또는 OIDC 코드
    U->>SP: 인증 응답 전달
    opt OIDC 코드 방식
        SP->>I: 코드와 PKCE verifier
        I-->>SP: ID Token과 Access Token
    end
    SP-->>U: 검증 뒤 앱 세션 발급
```

정산 앱은 SAML의 `AuthnRequest`나 OIDC의 인증 요청으로 로그인을 시작한다. 앱이 받는 응답이 [[OAuth2와 소셜 로그인#Q. 로그인 시작과 콜백을 어떻게 같은 시도로 연결하는가?|처음 시작한 로그인과 연결되는지]]도 확인한다.

### 사내 앱이 받는 인증 결과 비교

SAML에서 정산 앱은 서비스 제공자(Service Provider, SP)다. OIDC는 [[OAuth2와 소셜 로그인|OAuth 2.0]]에 인증을 더한다. 어느 쪽이든 앱이 로그인 세션을 만들기 전에 인증 결과를 검증한다.

| 확인 항목 | SAML 2.0 Web Browser SSO 예 | OIDC 코드 방식 예 |
|---|---|---|
| 브라우저가 앱에 전달 | 인증 결과인 XML Assertion을 담은 SAML Response | 일회용 인가 코드 |
| 앱의 검증 대상 | 신뢰한 IdP의 서명, Assertion의 대상·시각·요청 조건 등 | 코드 교환으로 얻은 ID Token의 서명·발급자·대상·요청 조건 등 |
| 검증 키의 출처 | 신뢰한 IdP 메타데이터의 인증서 등 | 신뢰한 발급자의 공개키 목록(JWK Set, JWKS) 등 |

- **SAML**에서는 응답이 원래 보낸 요청에 대응하는지, 신원 정보를 담은 Assertion을 이미 사용했는지도 확인한다.
- **OIDC 코드 방식**에서는 앱이 요청에 연결된 `state`를 확인하고 등록한 방식에 따라 클라이언트를 인증한다. 받은 ID 토큰은 서명·발급자·수신 대상·만료를 검증하고, 인증 요청에 `nonce`를 보냈다면 같은 값인지 확인한다.

### 정산 앱은 어느 키로 서명하고 어느 인증서로 검증할까?

Spring Security는 SAML에 `saml2Login()`, OIDC에 `oauth2Login()`을 제공한다. 다음은 Spring Boot 4.2.1의 `application.yml`에서 SAML 등록 이름이 `okta`인 예다. 앱은 **보내는 요청에 자기 개인키로 서명**하고, 받는 응답은 **IdP 인증서로 서명을 검증**한다.

```yaml
spring.security.saml2.relyingparty.registration.okta:
  assertingparty:
    entity-id: https://idp.example.com/saml/metadata
    singlesignon:
      url: https://idp.example.com/saml/sso
      sign-request: true
    verification:
      credentials:
        - certificate-location: classpath:idp-cert.crt
  signing:
    credentials:
      - private-key-location: file:/run/secrets/sp-key.pem
        certificate-location: classpath:sp-certificate.crt
```

Spring Boot의 `Binder`로 읽으면 `sign-request`는 `true`다. `signing`은 앱의 개인키 파일과 인증서 `sp-certificate.crt`를, `assertingparty.verification`은 `idp-cert.crt`를 가리킨다. 개인키는 앱에 함께 넣지 않고 [[시크릿 관리|실행 환경에서 별도 파일로 제공]]한다.

여기까지 확인한 것은 설정값과 파일 경로다. 실제 로그인에는 키와 인증서를 준비하고 예시 URL과 식별자를 연동하는 IdP의 값으로 바꿔야 한다.

## 실무 관점
- **로그인과 계정 수명**은 따로 관리한다. 사용자·그룹 변경을 동기화하는 SCIM(System for Cross-domain Identity Management)을 써도 [[#Q. SSO를 쓰면 퇴사자의 접근도 바로 막힐까?|새 로그인과 기존 앱 세션이 각각 언제 차단되는지]] 확인한다. 다중 인증(MFA)과 감사 기록을 IdP와 앱 중 어디서 맡는지도 정한다.
- **서명 키 교체**를 계획할 때는 검증기가 새 공개키를 미리 가져올 수 있게 준비한다. SAML에서는 [[#Q. SAML 서명 키를 교체한 뒤 일부 앱에서만 로그인이 실패하는 이유는?|앱이 IdP 인증서를 갱신하는 시점]]을 확인한다. OIDC에서는 토큰 헤더의 키 식별자(`kid`)로 JWKS의 키를 찾으므로 [[#Q. OIDC 발급자가 새 키로 서명하기 시작하면 기존 공개키를 내려도 될까?|기존 토큰도 검증할 수 있게]] 이전 공개키를 함께 제공한다.
- **SAML 응답 처리**는 서명과 XML을 함께 검증하는 라이브러리에 맡긴다. Spring Security SAML2나 OpenSAML 등 사용 중인 구현의 보안 업데이트를 반영한다.
- **응답 수신 주소**는 외부에서 접근하는 URL을 기준으로 확인한다. OIDC의 `redirect_uri`, SAML의 응답 수신 주소(Assertion Consumer Service, ACS)가 프록시 뒤 내부 주소로 만들어지면 IdP 등록값과 달라질 수 있다.

### OIDC 계정 연결의 식별자

검증된 ID 토큰에서 **발급자와 사용자 식별자의 쌍**(`iss`, `sub`)으로 계정을 찾는다. `sub`는 발급자 안에서 유일하며 다른 사용자에게 재할당되지 않는다(OIDC Core 1.0 errata set 2).

정산 앱이 신뢰하는 A와 B가 각각 발급한 ID 토큰의 검증이 끝났다. `iss`는 각각 `https://login.a.example`과 `https://login.b.example`이다. 이메일은 둘 다 `user@example.com`이다. 같은 계정으로 로그인시켜도 될까?

| 검증한 발급자 | `sub` | 로컬 서비스의 판단 |
|---|---|---|
| A | `42` | A의 42에 연결된 계정 조회 |
| B | `42` | B의 42는 별도 신원. 계정 연결에는 소유 확인 필요 |

이메일과 `preferred_username`은 유일하거나 변하지 않는다는 보장이 없다. `email_verified=true`는 각 발급자가 이메일 제어권을 확인했다는 뜻이다. 두 계정을 연결하려면 기존 계정 소유 확인이나 신뢰한 조직의 별도 연결 절차가 필요하다.

- **프로필을 추가 조회**했다면 UserInfo 응답의 `sub`가 검증된 ID 토큰의 `sub`와 정확히 같을 때만 연결한다.
- **같은 사람이 여러 앱을 쓴다면** IdP가 앱을 묶은 범위(sector)마다 다른 식별자를 줄 수 있다. 이 방식(pairwise subject identifier)에서는 여러 서비스의 `sub`만 비교해 계정을 합칠 수 없다.

### 최근에 발급한 토큰과 최근의 사용자 인증은 다르다

토큰 발급 시각(`iat`)과 사용자 인증 시각(`auth_time`)은 다를 수 있다. 리프레시 토큰으로 ID 토큰을 다시 받으면 `iat`는 새 발급 시각이다. `auth_time`이 포함됐다면 원래 인증 시각을 가리켜야 한다.

```text
09:00  사용자 로그인
09:40  ID Token 재발급
       auth_time = 09:00
       iat       = 09:40
09:42  민감 작업 요청
```

09:42에 토큰을 발급한 지는 2분이지만, 사용자가 인증한 지는 **42분**이다. 최근 10분 이내 인증을 요구하는 서비스라면 재인증이 필요하다.

허용할 인증 경과 시간을 `max_age`로 지정해 요청하면 ID 토큰에 `auth_time`이 포함되어야 한다. 앱은 이 값을 재인증 정책과 대조한다. MFA까지 요구한다면 IdP와 합의한 인증 방식이나 강도도 별도로 확인한다.

### OIDC 로그아웃의 적용 범위

OIDC에서 정산 앱은 인증 결과를 받는 쪽(Relying Party, RP)이고 신원 제공자는 OpenID Provider(OP)다. 앱 세션을 지워도 OP의 브라우저 세션이 남으면 사용자 입력 없이 다시 로그인할 수 있다. RP-Initiated Logout에서는 RP가 브라우저를 OP의 `end_session_endpoint`로 보낸다. 앱이 자기 세션을 종료하는 시점은 브라우저를 보내기 전일 수도, OP의 통지를 받은 뒤일 수도 있다.

OP가 로그아웃 뒤 사용자를 앱으로 돌려보내려면 `post_logout_redirect_uri`가 사전 등록값과 정확히 일치해야 한다. OP에 `id_token_hint`를 함께 보내는 것이 권장된다. 힌트가 없을 때는 OP가 다른 수단으로 복귀 대상의 정당성을 확인할 수 있어야 한다.

여러 앱의 세션을 끝내려면 앱마다 OP의 통지를 처리해야 한다. 브라우저를 거치는 Front-Channel Logout은 iframe에서 쿠키 접근이 제한되면 세션을 찾지 못할 수 있다. Back-Channel Logout에서는 OP가 서명한 로그아웃 토큰(Logout Token)을 앱에 직접 보낸다.

#### 노트북만 로그아웃할까, 휴대폰도 함께 로그아웃할까?

RP는 서명과 발급자(`iss`), 수신 대상(`aud`), 발급·만료 시각(`iat`, `exp`)을 검증한다. Logout Token에는 토큰 ID(`jti`)와 로그아웃을 나타내는 `events`가 필요하다. `nonce`는 허용하지 않는다. 최근에 같은 `jti`를 처리했는지 추가로 검사할 수 있다. 명세는 토큰 용도를 나타내는 헤더 `typ: logout+jwt`도 권장한다.

Logout Token에는 세션 ID(`sid`)와 사용자 식별자(`sub`) 중 적어도 하나가 있어야 한다. RP가 `backchannel_logout_session_required`를 `true`로 등록했다면 `sid`가 필수다.

정산 앱에 발급자 A의 사용자 `42`가 노트북(`S1`)과 휴대폰(`S2`)으로 로그인했다. 발급자 B에도 `sub=42`, `sid=S1`인 세션이 따로 있다. 앱은 `sid`를 필수로 요구하지 않는다. 매번 세 세션이 모두 열린 상태에서 A가 보낸 통지를 검증한 뒤 A의 두 세션을 확인했다.

| A가 보낸 통지의 식별자 | 노트북 | 휴대폰 |
|---|---|---|
| `sid=S1` | 종료 | 유지 |
| `sid=S1`, `sub=42` | 종료 | 유지 |
| `sub=42`만 포함 | 종료 | 종료 |

`sid`가 없으면 이 앱에서 같은 `iss`와 `sub`로 로그인한 세션을 모두 종료한다. 세션 ID도 발급자 안에서만 유일하므로 **B의 세션은 세 경우 모두 유지**한다.

검증한 통지가 이미 종료한 세션을 지정해도 로그아웃은 성공으로 처리한다. 만료된 통지나 중복 검사에서 거부한 토큰은 이 단계에 도달하지 않는다.

해당 세션에서 `offline_access` 없이 발급한 리프레시 토큰은 폐기가 권장되며, 오프라인 접근용으로 발급한 토큰은 일반적으로 유지한다. [[세션 기반 인증과 토큰 기반 인증 비교#로그아웃 뒤 기존 액세스 토큰과 새 토큰 발급|이미 발급한 액세스 토큰이 거부되는 시점]]은 API가 적용하는 만료·폐기 정책에 달려 있다.

## 심화 Q&A

### Q. OIDC를 지원하는 앱이 SAML 연동을 유지하는 이유는?
기존 고객을 OIDC로 옮기려면 양쪽의 로그인 설정을 바꿔야 한다. 기업 IdP와 SaaS를 SAML 메타데이터, 서명 키, 속성 매핑으로 연동했다면 [[#OIDC 계정 연결의 식별자|사용자 식별자 매핑]]도 다시 정한다. B2B SaaS에서는 고객 IdP와 필요한 로그인 경로에 맞춰 유지 비용과 전환 비용을 비교한다.

### Q. SAML 서명 키를 교체한 뒤 일부 앱에서만 로그인이 실패하는 이유는?
IdP가 새 키로 서명을 시작했는데 앱이 이전 키만 신뢰하면 로그인에 실패한다. SAML 메타데이터에 포함된 인증서의 만료일을 검증에 적용하는 방식은 구현과 정책에 달려 있다. 인증서 만료일과 함께 메타데이터의 유효기간, 앱의 갱신 주기, 이전 키와 새 키를 함께 제공하는 기간을 확인한다.

### Q. OIDC 발급자가 새 키로 서명하기 시작하면 기존 공개키를 내려도 될까?
계획된 교체라면 기존 토큰을 검증해야 하는 동안 이전 공개키도 제공한다. OIDC 검증자는 신뢰한 발급자의 `jwks_uri`에서 서명 검증용 공개키 목록을 읽어 캐시할 수 있다. 먼저 새 공개키를 목록에 추가한 뒤 새 키로 서명한 토큰을 발급한다.

Spring Security 7.2.0 검증기에 같은 발급자와 수신자를 설정하고, 로컬 JWKS에서 두 키를 교체했다. 두 토큰 모두 유효 기간 안에 있었다.

| JWKS에 공개한 키 | 서명 검증에서 확인한 결과 |
|---|---|
| A | A로 서명한 토큰을 받으면 키 목록을 가져와 검증 |
| A와 B | 기존 검증기는 B로 서명한 토큰을 받고 목록을 다시 읽음. A 토큰도 계속 검증 |
| B | 이때 처음 목록을 읽은 검증기는 B 토큰을 검증하고 A 토큰은 거부 |

마지막 행의 A 토큰은 만료 전이었다. 서명 검증에 필요한 공개키가 없다면 만료 시각이 남아 있어도 수락할 수 없다. 실제 전환에서는 옛 토큰의 남은 수명과 검증기별 캐시 갱신 시점을 확인한다.

### Q. SSO를 쓰면 퇴사자의 접근도 바로 막힐까?
퇴사자가 IdP에서 더 이상 로그인할 수 없더라도 정산 앱에 만들어 둔 세션은 남을 수 있다. SCIM으로 사용자·그룹 상태를 동기화하고, 앱이 비활성 계정의 세션과 발급된 토큰을 처리하게 한다. 계정 변경 통지를 받는 시점과 실제 접근을 차단한 시점은 따로 확인한다.

### Q. SAML의 Audience와 Recipient는 어떻게 다를까?
`Audience`는 **어느 앱을 위한 인증인지**, `Recipient`는 **어느 주소로 전달할지**를 가리킨다. 신뢰한 IdP의 서명이 실제 사용할 응답이나 Assertion을 보호하는지 확인하고 유효 시간과 수신 대상을 검사한다. 위 설정에 등록한 `okta`와 외부 기본 주소 `https://expenses.example`을 Spring Boot 4.2.1의 기본 경로에 대입하면 다음처럼 다르다.

- `Audience`에는 SP의 엔티티 ID `https://expenses.example/saml2/service-provider-metadata/okta`가 들어간다.
- 전달자(bearer) 방식의 `SubjectConfirmationData.Recipient`에는 ACS 주소 `https://expenses.example/login/saml2/sso/okta`가 들어간다.

대상을 검사하지 않으면 다른 앱을 위한 인증 결과를 받아들일 수 있다. `SubjectConfirmationData`의 `NotOnOrAfter`와 SP가 시작한 요청의 `InResponseTo`도 검증한다. HTTP POST 프로파일에서는 유효 기간 동안 사용한 Assertion ID를 추적해 같은 응답의 재사용을 막는다.

IdP가 먼저 보낸 응답(unsolicited response)에는 대응하는 `AuthnRequest`가 없으므로 `InResponseTo`도 없어야 한다. 이 흐름을 허용해도 수신 주소·유효 시간·대상 앱·서명·재사용 여부는 검증한다.

SP는 자신을 대상으로 발급한 Assertion의 인증 결과와 속성을 각각 확인한다. 검증한 속성은 앱의 인가 정책에 사용할 수 있다.

### Q. 정산 앱에서 받은 ID 토큰으로 정산 API도 호출할 수 있을까?
정산 내역을 읽으려면 정산 API가 요구하는 권한을 가진 액세스 토큰이 필요하다. 웹 앱용 ID 토큰(`id_token`)은 로그인한 사용자를 확인하는 데 쓴다. 정산 웹 앱 `expenses-web`과 정산 API `expenses-api`가 같은 발급자를 신뢰한다고 하자.

| 받은 토큰 | 누가 무엇을 확인할까? |
|---|---|
| ID 토큰 | 웹 앱이 수신 대상에 `expenses-web`이 있는지 확인한 뒤 로그인 처리 |
| 정산 API용 액세스 토큰 | API가 `expenses-api`용 토큰인지와 정산 내역 읽기 권한을 확인 |

이 예에서는 두 토큰의 서명이 모두 올바르더라도, 웹 앱용 ID 토큰을 정산 API의 인증 수단으로 받아들이지 않는다.

### Q. 모바일 애플리케이션에 SAML을 그대로 적용하기 어려운 이유는?
SAML Web Browser SSO는 브라우저 중심 프로파일이다. 모바일 앱에는 중개자(broker)나 서버 측 세션 교환 같은 연동이 필요하지만 임베디드 WebView가 필수는 아니다. OIDC/OAuth 네이티브 앱은 RFC 8252에 따라 외부 브라우저와 Authorization Code + PKCE를 쓴다. 앱이 사용자 자격 증명을 직접 다루지 않기 위해서다.

## 관련 개념
- [OAuth2와 소셜 로그인](../../Spring/Spring%20Security/OAuth2와%20소셜%20로그인.md)
- [JWT 인증](../../Spring/Spring%20Security/JWT%20인증.md) — 서명 키를 찾은 뒤 토큰 발급자와 수신 대상을 검증하는 경로를 따라간다.
- [RBAC와 ABAC 권한 모델](RBAC와%20ABAC%20권한%20모델.md)
- [세션 기반 인증과 토큰 기반 인증 비교](세션%20기반%20인증과%20토큰%20기반%20인증%20비교.md) — 로그인한 앱을 계속 써도 세션이 만료될 수 있을까?

## 참고 자료

### 인증 요청과 계정 식별

- [OIDC Core 1.0 errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — ID 토큰과 코드 흐름의 `acr`·`max_age`(§2·3.1), UserInfo·이메일·`iss`와 `sub`(§5.3·5.7), 앱 그룹별 식별자(§8.1), 서명 키 교체(§10.1.1), 재발급 시 `iat`와 `auth_time`(§12.2).
- [RFC 7636 §4](https://www.rfc-editor.org/rfc/rfc7636.html#section-4) — PKCE 요청을 준비하고 코드 교환 시 `code_verifier`를 제출하는 절차.
- [RFC 9700: OAuth Security BCP](https://www.rfc-editor.org/rfc/rfc9700.html) — §2.1의 인가 코드·PKCE와 리다이렉트 URI 검사, §4.7.1의 CSRF 방어.
- [RFC 8252: OAuth for Native Apps](https://www.rfc-editor.org/rfc/rfc8252.html) — §6의 네이티브 앱에서 외부 브라우저로 인가 요청을 여는 절차.
- [Spring Security 7.2.0 NimbusJwtDecoder](https://github.com/spring-projects/spring-security/blob/7.2.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/NimbusJwtDecoder.java) — `SpringJWKSource.getJWKSet`에서 검증 키 목록을 캐시하고 갱신하는 경로.

### SAML 응답과 Spring 설정

- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — §4.1.4–4.1.5의 웹 브라우저 SSO, SP가 시작한 요청과 요청 없이 온 응답, POST 재사용 방지.
- [SAML Approved Errata 05](https://docs.oasis-open.org/security/saml/v2.0/errata05/os/saml-v2.0-errata05-os.html) — E26에서 보정한 `Audience`·`Recipient`·`InResponseTo` 검증 조건.
- [OWASP SAML Security](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) — 서명·Audience·Recipient·InResponseTo·재생 검증.
- [Spring Security 7.2 SAML2 Login](https://docs.spring.io/spring-security/reference/servlet/saml2/login/overview.html#servlet-saml2login-relyingpartyregistration) — SP 자격 증명과 메타데이터.
- [Spring Boot 4.2 SAML 2.0](https://docs.spring.io/spring-boot/reference/security/saml2.html#security.saml2.relying-party) · [4.2.1 Saml2RelyingPartyProperties](https://github.com/spring-projects/spring-boot/blob/v4.2.1/module/spring-boot-security-saml2/src/main/java/org/springframework/boot/security/saml2/autoconfigure/Saml2RelyingPartyProperties.java) — 서명·검증 설정과 SP 엔티티 ID·ACS 기본 경로.
- [Spring Framework 리소스](https://docs.spring.io/spring-framework/reference/core/resources.html) — Spring Framework 7.1.1에서 `classpath:`와 `file:` 위치를 읽는 방식.

### 로그아웃과 계정 변경

- [OIDC RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OP 로그아웃 요청과 등록된 복귀 주소.
- [OIDC Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — 브라우저를 통한 로그아웃 통지와 서드파티 사이트 데이터 제한.
- [OIDC Back-Channel Logout 1.0 errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — §§2.1–2.7의 `sid` 요구 조건, Logout Token 검증과 발급자·세션·사용자별 종료 범위.
- [RFC 7644, SCIM 2.0](https://www.rfc-editor.org/rfc/rfc7644.html#section-1) — 서비스 사이의 사용자·그룹 생성과 변경.
