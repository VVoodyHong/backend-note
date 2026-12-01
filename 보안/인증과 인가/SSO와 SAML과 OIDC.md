---
category: "보안/인증과 인가"
tags: ["security", "sso", "saml", "oidc", "federation", "identity"]
aliases: ["Single Sign-On", "SSO", "SAML", "OIDC"]
updated: 2026-12-01
---

# SSO와 SAML과 OIDC

## 핵심 정의
싱글 사인온(Single Sign-On, SSO)을 사용하면 사내 포털에 로그인한 사람이 비용 정산 앱을 열 때 같은 신원 제공자(Identity Provider, IdP)의 인증 결과를 재사용할 수 있다. 정산 앱은 그 결과를 검증한 뒤 **자기 앱의 로그인 세션**을 만든다. 이렇게 서로 신뢰하는 시스템 사이에서 인증을 맡기는 방식을 연합 인증(federated authentication)이라 한다.

## 동작 원리 / 구조

### 사내 앱을 열 때 어떤 요청이 브라우저를 지나가는가?

```mermaid
sequenceDiagram
    accTitle: 사내 앱의 로그인 세션이 만들어지는 과정
    accDescr: 브라우저가 IdP의 응답을 사내 앱에 전달한다. OIDC 코드 방식에서는 앱이 서버 간에 코드를 교환한다. 검증이 끝나면 앱이 별도의 로컬 세션을 만든다.
    participant U as 브라우저
    participant SP as 사내 앱
    participant I as IdP
    U->>SP: 앱 접근
    SP-->>U: IdP로 리다이렉트
    U->>I: 인증 요청
    opt 새 로그인이 필요한 경우
        U->>I: IdP 화면에서 사용자 인증
    end
    I-->>U: SAML Response 또는 OIDC code
    U->>SP: 응답 전달
    opt OIDC 코드 교환
        SP->>I: code와 PKCE verifier
        I-->>SP: ID Token과 Access Token
    end
    SP->>SP: 응답 검증 및 로컬 세션 생성
    SP-->>U: 로그인 완료
```

앱의 인증 요청은 SAML의 `AuthnRequest` 또는 OIDC의 Authorization Request다. 요청 조건이 기존 IdP 세션의 재사용을 허용하면 로그인 화면과 자격 증명 입력을 건너뛴다. OIDC 코드 교환에서는 등록한 방식에 따라 클라이언트도 인증한다. 앱은 각 프로토콜에 맞게 서명, 발급자, 수신 대상, 보낸 요청과의 연계를 검증한 뒤 로컬 세션을 만든다.

### 사내 앱이 받는 인증 결과 비교

SAML(Security Assertion Markup Language) 2.0의 브라우저 SSO에서는 서비스 제공자(Service Provider, SP)인 사내 앱이 XML 형식의 인증 응답을 검증한다. OIDC(OpenID Connect)는 OAuth 2.0에 인증을 더한다. 코드 방식에서는 앱이 서버 간 교환으로 받은 ID 토큰을 검증한다. API를 대신 호출할 권한은 [[OAuth2와 소셜 로그인]]에서 다룬다.

| 같은 로그인에서 확인할 것 | SAML 2.0 Web Browser SSO 예 | OIDC 코드 방식 예 |
|---|---|---|
| 브라우저가 앱으로 가져오는 값 | 인증에 관한 XML Assertion을 담은 SAML Response | 일회용 인가 코드 |
| 앱이 검증하는 인증 결과 | 신뢰한 IdP의 서명과 Assertion의 대상·시각·요청 조건 등 | 코드 교환으로 받은 ID Token의 서명·발급자·대상·요청 조건 등 |
| 검증 키를 얻는 곳 | 신뢰하기로 한 IdP 메타데이터의 인증서 등 | 신뢰한 발급자의 JWKS 등 |

기업 고객이 어느 방식을 지원하는지에 따라 Spring Security의 `saml2Login()` 또는 `oauth2Login()`을 구성한다. 아래 YAML은 인증 요청에 서명할 사내 앱의 키와, 응답 검증에 쓰는 IdP 인증서를 서로 다른 위치에 설정한 SAML 예다.

```yaml
# Spring Security SAML2 SP 설정 예시
spring:
  security:
    saml2:
      relyingparty:
        registration:
          okta:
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
                - private-key-location: classpath:sp-private-key.pem
                  certificate-location: classpath:sp-certificate.crt
```

서명 검증만으로 로그인 응답을 수락하지 않는다. OIDC는 issuer·audience·exp와 요청의 state/nonce 및 PKCE를 사용 흐름에 맞게 검증한다. SAML은 신뢰하는 IdP 서명, Destination/Recipient, Audience, 시간 조건과 assertion 재사용 차단을 확인한다. SP가 시작한 로그인은 InResponseTo로 원래 요청에 연결하고, IdP가 시작한 unsolicited 응답은 별도 허용 정책으로 다룬다. YAML은 키/인증서 파일을 실제 제공해야 하는 SP 설정 발췌다.

## 실무 관점
- **로그인과 계정 수명**. SAML이나 OIDC로 로그인을 연합해도 퇴사자의 계정은 각 SP에 남을 수 있다. SCIM으로 사용자·그룹 변경을 동기화할지, MFA와 감사 기록을 어디서 맡을지 별도로 정한다.
- **서명 키 교체**. SAML은 메타데이터에 기존 키와 새 키를 함께 배포해 각 SP가 새 서명을 검증할 시간을 둔다. OIDC도 새 `kid`에 맞는 키를 JWKS에서 얻지 못하면 검증할 수 없다. 어느 쪽이든 발급자가 키를 전환하기 전에 검증자의 갱신 경로를 확인한다.
- **XML 서명 취약점**: SAML 구현체에서 XML Signature Wrapping, XML 엔티티 확장(XXE) 같은 취약점이 반복적으로 보고되어 왔다. 직접 파서를 구현하기보다 검증된 라이브러리(Spring Security SAML2, OpenSAML 등)를 최신 버전으로 유지하는 것이 중요하다.
- **리다이렉트 URI/ACS URL 불일치**: OIDC의 redirect_uri, SAML의 Assertion Consumer Service(ACS) URL이 IdP에 등록된 값과 정확히 일치하지 않으면 로그인이 실패한다. 로컬(http)과 운영(https) 환경 값을 혼용하는 실수가 흔하다.
- **선택 기준**: 신규 서비스이고 모바일/API 지원이 필요하면 OIDC를 기본으로 하고, 고객사가 사내 IdP(ADFS, 레거시 Okta/PingFederate 구성 등)로 SAML만 지원한다면 SP 쪽에서 SAML도 함께 구현해야 하는 경우가 많다. 두 프로토콜 모두 지원하되 내부 세션/토큰 모델은 통일하는 것이 유지보수에 유리하다.

### OIDC 계정 연결의 식별자

OIDC Core 1.0 errata set 2에서 사용자를 안정적으로 구별하는 기준은 검증된 `iss`와 `sub`의 조합이다. `sub`는 발급자 내부에서 유일하며 다른 사용자에게 재할당되지 않지만, 다른 IdP의 같은 문자열까지 같은 사용자를 뜻하지 않는다. 이메일과 `preferred_username`은 유일성·불변성이 보장되지 않는다.

같은 이메일 주소가 있는 두 로그인 응답을 비교해 보자. 이 예의 두 발급자는 모두 서비스가 신뢰하며, 각 ID Token 검증을 통과했다.

| 검증한 발급자 | `sub` | 로컬 서비스의 판단 |
|---|---|---|
| A | `42` | A의 42에 연결된 계정 조회 |
| B | `42` | B의 42는 별도 신원. 계정 연결에는 소유 확인 필요 |

여기서 A와 B의 `iss`는 각각 `https://login.a.example`과 `https://login.b.example`이고, 이메일은 둘 다 `user@example.com`이다.

`email_verified=true`는 해당 발급자가 이메일 제어권을 확인했다는 뜻이다. 서로 다른 발급자의 계정을 연결할 때는 기존 계정 소유 확인이나 신뢰한 조직의 별도 연결 절차가 필요하다.

UserInfo를 추가로 조회했다면 응답의 `sub`가 이미 검증한 ID Token의 `sub`와 정확히 같은지 확인해야 한다. 불일치한 프로필을 로그인 사용자에게 붙여서는 안 된다. Pairwise subject identifier를 쓰는 IdP에서는 같은 사람도 클라이언트의 sector에 따라 다른 `sub`를 받을 수 있으므로, 서비스 간 계정 병합을 `sub` 문자열 비교만으로 구현하지 않는다.

### 최근에 발급한 토큰과 최근의 사용자 인증은 다르다

민감한 작업에서 최근 재인증을 요구한다면 ID Token의 발급 시각인 `iat`만 보지 않는다. OIDC Core 1.0 errata set 2의 `auth_time`은 사용자가 실제 인증한 시각이다. Refresh Token으로 새 ID Token을 받으면 `iat`는 새 발급 시각이지만, 포함된 `auth_time`은 원래 인증 시각이어야 한다. 토큰 갱신 성공을 사용자가 방금 재인증했다는 증거로 취급하지 않는다.

```text
09:00  사용자 로그인
09:40  ID Token 재발급
       auth_time = 09:00
       iat       = 09:40
09:42  민감 작업 요청
```

최근 10분 이내 인증을 요구하는 서비스라면 이 예에서 재인증이 필요하다. 토큰은 2분 전에 발급됐다.

허용 인증 경과 시간을 `max_age`로 요청하면 반환 ID Token에 `auth_time`이 포함되어야 한다. 클라이언트는 기존 ID Token 검증에 더해 이 값을 자신의 재인증 정책과 대조한다. 로그인 화면을 거쳤다는 UI 흐름이나 로컬 세션 생성 시각만으로 최근 인증 조건을 충족했다고 판단하지 않는다. 재인증의 신선도와 MFA 등 인증 강도는 별도 조건이므로, 후자가 필요하면 IdP와 합의한 인증 컨텍스트도 검증한다.

### OIDC 로그아웃의 적용 범위

애플리케이션(Relying Party, RP)의 세션을 지워도 OpenID Provider(OP)의 브라우저 세션이 남으면 다음 로그인 때 사용자 입력 없이 인증될 수 있다. RP-Initiated Logout에서는 RP가 브라우저를 OP의 `end_session_endpoint`로 보낸다. RP가 리다이렉트 전에 자기 세션부터 종료할지, OP의 통지를 받아 종료할지는 RP가 정한다.

OP가 로그아웃 뒤 사용자를 앱으로 돌려보내려면 `post_logout_redirect_uri`가 사전 등록값과 정확히 일치해야 한다. OP에 `id_token_hint`를 함께 보내는 것이 권장된다. 힌트가 없을 때는 OP가 다른 수단으로 복귀 대상의 정당성을 확인할 수 있어야 한다.

여러 RP의 로컬 세션을 끝내려면 OP의 통지를 각 RP가 처리해야 한다. Front-Channel Logout은 브라우저를 경유한다. iframe에서 쿠키 등 사이트 데이터 접근이 제한되면 세션을 찾지 못할 수 있다. Back-Channel Logout은 OP가 서명된 Logout Token을 RP에 직접 보낸다.

RP는 서명과 발급자(`iss`), 수신 대상(`aud`), 발급·만료 시각(`iat`, `exp`)을 검증한다. Logout Token에는 토큰 ID(`jti`)와 로그아웃을 나타내는 `events`가 필요하다. `nonce`는 허용하지 않는다. 최근에 같은 `jti`를 처리했는지 추가로 검사할 수 있다. 명세는 토큰 용도를 나타내는 헤더 `typ: logout+jwt`도 권장한다.

검증한 통지의 `sid`는 해당 OP 세션에 연결된 로컬 세션을, `sid` 없이 들어온 `sub`는 같은 `iss`와 `sub`의 RP 세션 전체를 가리킨다.

같은 발급자의 같은 사용자에게 노트북 세션 S1, 휴대폰 세션 S2가 있고 앱이 둘을 구분해 저장했다고 하자. 각각 두 세션이 모두 열려 있는 상태에서 시작해 통지의 적용 범위를 비교한다.

| RP가 검증한 통지 | 노트북 S1 | 휴대폰 S2 |
|---|---|---|
| S1의 `sid`로 세션 지정 | 종료 | 유지 |
| `sid` 없이 해당 사용자의 `sub`만 지정 | 종료 | 종료 |

검증에 성공한 통지가 이미 종료한 세션을 지정해도 로그아웃은 성공으로 처리한다. 만료된 통지나 RP의 중복 검사에서 거부된 토큰은 이 단계에 도달하지 않는다. 로그아웃한 세션에서 `offline_access` 없이 발급한 Refresh Token은 폐기가 권장되며, 오프라인 접근용으로 발급한 토큰은 일반적으로 유지한다. 이미 발급된 Access Token의 사용 가능 여부는 리소스 서버의 만료·폐기 정책에 달려 있다. [[세션 기반 인증과 토큰 기반 인증 비교]]

## 심화 Q&A

### Q. SAML과 OIDC 중 하나가 기술적으로 완전히 대체하지 못하고 공존하는 이유는?
A. 기존 기업 IdP와 SaaS가 SAML 메타데이터, 서명 키, 속성 매핑으로 연동되어 있다면 OIDC로 옮길 때 양쪽 설정과 사용자 식별자 매핑도 바뀐다. 기존 연동을 유지하는 비용과 전환 비용을 함께 본다. 네이티브 앱 로그인에는 외부 브라우저를 쓰는 OIDC 인가 코드 흐름과 PKCE를 적용할 수 있다. B2B SaaS가 지원할 프로토콜은 고객 IdP와 필요한 로그인 경로로 정한다.

### Q. SAML 기반 SSO에서 인증서 만료 시 흔히 발생하는 장애 패턴과 예방법은?
A. IdP가 서명 키를 바꿨는데 SP가 새 키를 신뢰하지 않으면 로그인이 실패한다. SAML 메타데이터의 인증서를 공개 웹 PKI 인증서처럼 만료일만으로 검증하는지는 구현 정책에 달려 있어 만료 즉시 전부 실패한다고 일반화하지 않는다. 메타데이터 신뢰·유효기간·자동 갱신과 구/신 키 overlap을 함께 관리한다.

### Q. OIDC의 JWKS 기반 키 회전이 SAML의 인증서 롤오버보다 운영 부담이 적은 이유는?
A. OIDC discovery의 신뢰하는 issuer에서 jwks_uri를 얻고 키를 캐싱해 검증한다. 매 요청마다 원격 JWKS를 가져오는 것이 아니며 unknown kid 재조회에도 제한이 필요하다. 구/신 키 겹침, 캐시 만료, endpoint 장애를 고려해야 한다. SAML도 서명된 메타데이터의 안전한 자동 갱신을 지원하므로 수동 대 자동이라는 이분법은 부정확하다.

### Q. SSO를 도입하면서 SCIM 없이 로그인 연합만 구현하면 어떤 문제가 남는가?
A. 로그인은 IdP를 통해 위임되지만 각 SP 내부의 사용자 계정 자체는 별도로 관리되므로, IdP에서 계정을 비활성화(퇴사 처리)해도 SP에 남아있는 로컬 세션이나 발급된 장기 토큰이 즉시 무효화되지 않을 수 있다. SCIM 등의 provisioning으로 계정 상태를 동기화하고 SP가 세션·토큰을 별도로 폐기해야 한다. SCIM 전송만으로 즉시 전역 로그아웃이 보장되지는 않는다.

### Q. SAML Assertion 검증에서 SP가 반드시 확인해야 할 항목은 무엇이며, 누락 시 어떤 공격에 노출되는가?
A. 신뢰하는 IdP의 서명이 실제 사용할 응답/Assertion을 보호하는지와 Assertion의 시간 조건을 검증한다. `AudienceRestriction`의 Audience는 SP의 엔티티 ID이고, bearer `SubjectConfirmationData.Recipient`는 응답이 도착한 ACS URL이다. 두 값을 같은 식별자로 비교하면 안 된다. SubjectConfirmationData의 `NotOnOrAfter`와 SP가 시작한 요청의 `InResponseTo`도 검증하고, HTTP POST 프로파일에서는 허용 유효 기간 동안 사용한 Assertion ID를 추적해 재사용을 막는다. Audience 누락은 다른 SP용 Assertion 수락으로, 요청 연계·재사용 검사 누락은 로그인 응답의 재전송으로 이어질 수 있다.

IdP가 시작한 unsolicited 응답은 원래 AuthnRequest가 없으므로 InResponseTo가 없어야 한다. 이 흐름을 허용할지 별도 결정하고, 요청 연계를 생략한다는 이유로 Recipient·시간·Audience·서명·재사용 검사를 함께 생략하지 않는다.

### Q. OIDC의 `id_token`을 리소스 접근에 그대로 사용하면 안 되는 이유는 무엇이며 SAML과 비교해 어떤 개념적 차이를 보여주는가?
A. `id_token`은 "이 사용자가 인증되었다"는 신원 증명이지 리소스 접근 권한을 위임하는 토큰이 아니다. 리소스 접근에는 별도의 `access_token`을 사용해야 한다. 이는 OIDC가 인증(신원 증명)과 인가(자원 접근 위임)를 명확히 분리한 설계이며, SAML은 Assertion 하나가 신원 정보와 속성(attribute)을 동시에 담아 SP가 이를 인가 판단에도 재사용하는 경우가 많다는 점에서 설계 철학의 차이를 보여준다.

### Q. 모바일 애플리케이션에 SAML을 그대로 적용하기 어려운 이유는?
A. SAML Web Browser SSO는 브라우저 중심 프로파일이라 모바일 앱에는 broker나 서버 측 세션 교환 같은 통합이 필요하다. 임베디드 WebView가 필수인 것은 아니다. OIDC/OAuth 네이티브 앱에서는 RFC 8252에 따라 외부 브라우저와 Authorization Code + PKCE를 사용해 앱이 사용자 자격 증명을 직접 다루지 않도록 한다.

## 관련 개념
- [OAuth2와 소셜 로그인](../../Spring/Spring%20Security/OAuth2와%20소셜%20로그인.md)
- [JWT 인증](../../Spring/Spring%20Security/JWT%20인증.md) — 서명 키를 찾은 뒤 토큰 발급자와 수신 대상을 검증하는 경로를 따라간다.
- [RBAC와 ABAC 권한 모델](RBAC와%20ABAC%20권한%20모델.md)
- [TLS Handshake 과정](../../네트워크/HTTP와%20HTTPS/TLS%20Handshake%20과정.md)

## 참고 자료

- [OIDC Core 1.0 errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — Core 1.0 errata 2의 code flow·ID token·iss/sub·UserInfo·pairwise sector·이메일 식별자·auth_time/acr/max_age·refresh 재인증 계약.
- [RFC 7644, SCIM 2.0](https://www.rfc-editor.org/rfc/rfc7644.html#section-1) — 서비스 사이의 사용자·그룹 생성과 변경.
- [OIDC RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OP 로그아웃 요청과 등록된 복귀 주소.
- [OIDC Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — 브라우저를 통한 로그아웃 통지와 서드파티 사이트 데이터 제한.
- [OIDC Back-Channel Logout 1.0 errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — Logout Token 검증·sid/sub별 로컬 세션 종료 범위.
- [RFC 9700: OAuth Security BCP](https://www.rfc-editor.org/rfc/rfc9700.html) — code·PKCE·redirect URI·CSRF.
- [RFC 8252: OAuth for Native Apps](https://www.rfc-editor.org/rfc/rfc8252.html) — 외부 사용자 에이전트.
- [OWASP SAML Security](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) — 서명·Audience·Recipient·InResponseTo·재생 검증.
- [Spring Security SAML2 Login](https://docs.spring.io/spring-security/reference/servlet/saml2/login/overview.html) — SP 자격증명과 메타데이터.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — SAML 2.0 Web Browser SSO bearer 프로파일: Audience·Recipient·SP 시작/unsolicited 요청·POST 재사용 방지.
- [SAML Approved Errata 05](https://docs.oasis-open.org/security/saml/v2.0/errata05/os/saml-v2.0-errata05-os.html) — SAML 2.0 Profiles 관련 Approved Errata 05 보정.
