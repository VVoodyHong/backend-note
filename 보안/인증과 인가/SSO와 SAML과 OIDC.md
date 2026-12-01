---
category: "보안/인증과 인가"
tags: ["security", "sso", "saml", "oidc", "federation", "identity"]
aliases: ["Single Sign-On", "SSO", "SAML", "OIDC"]
updated: 2026-12-01
---

# SSO와 SAML과 OIDC

## 핵심 정의
싱글 사인온(Single Sign-On, SSO)은 사용자가 한 번 로그인한 뒤 신뢰 관계를 맺은 여러 앱에 접근할 수 있게 하는 인증 모델이다. 새 앱을 열면 서비스 제공자(Service Provider, SP)가 로그인 여부를 직접 관리하는 대신 신원 제공자(Identity Provider, IdP)의 인증 결과를 신뢰할 수 있는지 확인한다. 이 구조를 연합 인증(federated authentication)이라 한다. SAML과 OIDC는 두 주체가 인증 결과를 교환하는 방법을 정의한다.

SAML(Security Assertion Markup Language) 2.0은 2005년 확정된 XML 기반 표준으로, IdP가 서명된 XML 문서(Assertion)를 브라우저를 통해 SP에 전달하는 방식이다. OIDC(OpenID Connect)는 OAuth 2.0 위에 얹은 JSON 기반 인증 표준으로, IdP가 서명된 JWT 형태의 `id_token`을 발급한다. OAuth2/OIDC의 위임 인가 관점 세부 동작은 [[OAuth2와 소셜 로그인]]을 참고하고, 이 노트는 기업 환경의 SSO 연합 인증 관점에 집중한다.

## 동작 원리 / 구조

```mermaid
sequenceDiagram
    participant U as User(Browser)
    participant SP as Service Provider(사내 앱)
    participant IdP as Identity Provider

    U->>SP: 앱 접근 시도
    SP->>U: 인증 안 됨 -> IdP로 리다이렉트 (AuthnRequest 또는 Authorization Request)
    U->>IdP: 리다이렉트
    IdP->>U: 로그인 화면(요청 조건이 기존 세션 재사용을 허용하면 생략)
    U->>IdP: 필요시 자격 증명 입력
    IdP-->>U: SAML Response 또는 OIDC authorization code
    U->>SP: 응답 전달
    opt OIDC Authorization Code Flow
        SP->>IdP: code + PKCE verifier (및 client 인증)
        IdP-->>SP: ID Token + Access Token
    end
    SP->>SP: 응답·서명·issuer/audience·요청 연계 검증, 로컬 세션 생성
    SP-->>U: 로그인 완료
```

| 구분 | SAML 2.0 | OIDC |
|---|---|---|
| 포맷 | XML (서명된 Assertion, base64 인코딩) | JSON (JWT 형태 id_token) |
| 기반 프로토콜 | 독자 표준 | OAuth 2.0 확장 |
| 전송 방식 | 브라우저 리다이렉트/POST 바인딩 | HTTP redirect + REST(token endpoint) |
| 토큰/메타데이터 크기 | 상대적으로 큼(수 KB XML) | claim·서명 크기에 따라 달라짐 |
| 키/메타데이터 갱신 | IdP 메타데이터 XML에 인증서를 등록, 신뢰하는 메타데이터 갱신과 키 overlap 필요; 자동화 가능 | JWKS 엔드포인트에서 공개키를 동적으로 조회, 자동 회전에 유리 |
| 모바일/SPA 지원 | 브라우저 SSO 중심; 모바일은 외부 브라우저·broker 통합 필요 | Authorization Code + PKCE로 자연스럽게 지원 |
| 대표 사용처 | 레거시 엔터프라이즈 IdP, 규제 산업, B2B 연합 | 신규 서비스, 모바일 앱, API, SPA |

프로토콜 선택은 연동할 IdP, 고객의 지원 요구, 기존 인증 체계에 따른다. 실무에서 SP를 만들 때는 특정 프로토콜에 종속되지 않도록 Spring Security의 `saml2Login()`과 `oauth2Login()`처럼 프로토콜을 추상화한 설정 계층을 쓰는 것이 일반적이다.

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
- **SCIM과 세트로 도입**: 로그인만 연합하고 사용자 생성/삭제/역할 변경을 수동으로 관리하면 퇴사자 계정이 SP마다 남아있는 사고로 이어진다. 엔터프라이즈 SSO는 실무적으로 SAML/OIDC(인증) + SCIM(사용자 생명주기 동기화) + MFA/감사 로그(컴플라이언스)를 함께 갖추는 것이 표준 요구사항이다.
- **인증서 롤오버 장애**: SAML은 IdP 서명 인증서가 만료되기 전에 새 인증서를 메타데이터에 겹쳐서(overlap window) 배포하고, 모든 SP가 새 인증서를 갱신해야 한다. 이 절차를 누락하면 특정 시점에 다수 SP의 SSO가 동시에 끊기는 장애가 발생한다. OIDC는 JWKS 엔드포인트를 통해 키 ID(kid) 기반으로 클라이언트가 자동으로 새 키를 가져오므로 이런 수동 롤오버 부담이 적다.
- **XML 서명 취약점**: SAML 구현체에서 XML Signature Wrapping, XML 엔티티 확장(XXE) 같은 취약점이 반복적으로 보고되어 왔다. 직접 파서를 구현하기보다 검증된 라이브러리(Spring Security SAML2, OpenSAML 등)를 최신 버전으로 유지하는 것이 중요하다.
- **리다이렉트 URI/ACS URL 불일치**: OIDC의 redirect_uri, SAML의 Assertion Consumer Service(ACS) URL이 IdP에 등록된 값과 정확히 일치하지 않으면 로그인이 실패한다. 로컬(http)과 운영(https) 환경 값을 혼용하는 실수가 흔하다.
- **선택 기준**: 신규 서비스이고 모바일/API 지원이 필요하면 OIDC를 기본으로 하고, 고객사가 사내 IdP(ADFS, 레거시 Okta/PingFederate 구성 등)로 SAML만 지원한다면 SP 쪽에서 SAML도 함께 구현해야 하는 경우가 많다. 두 프로토콜 모두 지원하되 내부 세션/토큰 모델은 통일하는 것이 유지보수에 유리하다.

### OIDC 계정 연결의 식별자

OIDC Core 1.0 errata set 2에서 사용자를 안정적으로 구별하는 기준은 검증된 `iss`와 `sub`의 조합이다. `sub`는 발급자 내부에서 유일하며 다른 사용자에게 재할당되지 않지만, 다른 IdP의 같은 문자열까지 같은 사용자를 뜻하지 않는다. 이메일과 `preferred_username`은 유일성·불변성이 보장되지 않는다.

따라서 이메일이 같다는 이유로 신규 연합 계정을 기존 관리자 계정에 자동 연결하지 않는다. `email_verified=true`도 해당 IdP가 검증 시점의 이메일 제어권을 확인했다는 뜻이지, 다른 IdP 계정과 동일인이라는 보장은 아니다. 로컬 계정과 연합 신원의 매핑을 따로 보관하고, 계정 연결에는 기존 계정 소유 확인이나 신뢰한 조직의 별도 연결 절차를 둔다.

UserInfo를 추가로 조회했다면 응답의 `sub`가 이미 검증한 ID Token의 `sub`와 정확히 같은지 확인해야 한다. 불일치한 프로필을 로그인 사용자에게 붙여서는 안 된다. Pairwise subject identifier를 쓰는 IdP에서는 같은 사람도 클라이언트의 sector에 따라 다른 `sub`를 받을 수 있으므로, 서비스 간 계정 병합을 `sub` 문자열 비교만으로 구현하지 않는다.

### 최근에 발급한 토큰과 최근의 사용자 인증은 다르다

민감한 작업에서 최근 재인증을 요구한다면 ID Token의 발급 시각인 `iat`만 보지 않는다. OIDC Core 1.0 errata set 2의 `auth_time`은 사용자가 실제 인증한 시각이다. Refresh Token으로 새 ID Token을 받으면 `iat`는 새 발급 시각이지만, 포함된 `auth_time`은 원래 인증 시각이어야 한다. 토큰 갱신 성공을 사용자가 방금 재인증했다는 증거로 취급하지 않는다.

```text
09:00  로그인            auth_time = 09:00
09:40  ID Token 재발급    auth_time = 09:00   iat = 09:40
09:42  민감 작업 요청     마지막 인증으로부터 42분 경과
```

최근 10분 이내 인증을 요구하는 서비스라면 이 예에서 재인증이 필요하다. 토큰은 2분 전에 발급됐다.

허용 인증 경과 시간을 `max_age`로 요청하면 반환 ID Token에 `auth_time`이 포함되어야 한다. 클라이언트는 기존 ID Token 검증에 더해 이 값을 자신의 재인증 정책과 대조한다. 로그인 화면을 거쳤다는 UI 흐름이나 로컬 세션 생성 시각만으로 최근 인증 조건을 충족했다고 판단하지 않는다. 재인증의 신선도와 MFA 등 인증 강도는 별도 조건이므로, 후자가 필요하면 IdP와 합의한 인증 컨텍스트도 검증한다.

### OIDC 로그아웃의 적용 범위

애플리케이션(Relying Party, RP)의 로컬 세션을 지워도 OpenID Provider(OP)의 브라우저 세션이 남으면 다음 로그인 요청에서 사용자 입력 없이 인증될 수 있다. RP-Initiated Logout을 지원한다면 로컬 세션을 종료하고, OP의 `end_session_endpoint`로 로그아웃을 요청한다. 로그아웃 뒤 복귀 주소는 OP에 미리 등록한 `post_logout_redirect_uri`를 사용한다.

여러 RP의 로컬 세션을 끝내려면 OP의 로그아웃 통지와 각 RP의 처리가 필요하다. Front-Channel Logout은 브라우저를 경유하므로 iframe에서 쿠키 등 사이트 데이터가 제한되면 실패할 수 있다. Back-Channel Logout은 OP가 RP에 서명된 Logout Token을 직접 전달한다. RP는 서명·`iss`·`aud`·`iat`·`exp`를 검증한다. `events`에는 Back-Channel Logout 이벤트가 있어야 하고, `nonce`는 없어야 한다. 명세는 다른 용도의 JWT와 혼동을 줄이도록 헤더의 `typ`에 `logout+jwt`를 명시할 것을 권장한다. `sid`가 있으면 해당 OP 세션에 연결된 로컬 세션을 찾아 폐기하고, `sid` 없이 `sub`만 있으면 해당 `iss`와 `sub`에 연결된 RP 세션 전체가 대상이다.

두 브라우저나 기기에서 로그인한 상태로 단일 세션 종료와 사용자 전체 종료를 각각 시험한다. 명세는 로그아웃한 세션에서 `offline_access` 없이 발급한 Refresh Token의 폐기를 권장한다. `offline_access`를 허용해 발급한 토큰은 일반적으로 유지한다. 이미 발급된 Access Token의 사용 가능 여부는 리소스 서버의 토큰 만료·폐기 정책에 달려 있다. [[세션 기반 인증과 토큰 기반 인증 비교]]에서 세션과 토큰의 수명 경계를 이어서 다룬다.

## 심화 Q&A

### Q. SAML과 OIDC 중 하나가 기술적으로 완전히 대체하지 못하고 공존하는 이유는?
A. 기술적 우위와 별개로 이미 구축된 설치 기반(installed base)이 크기 때문이다. 대기업과 공공기관, 고등교육 연합 인증망 다수가 SAML 기반으로 이미 운영 중이고 이를 교체하는 비용이 크다. 반면 모바일/API/SPA 같은 신규 아키텍처는 SAML이 구조적으로 대응하기 어려워 OIDC Authorization Code + PKCE가 표준화된 선택지다. 결과적으로 B2B SaaS는 두 프로토콜을 모두 지원해야 시장을 놓치지 않는 상황이 된다.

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
- [[OAuth2와 소셜 로그인]]
- [[JWT 인증]]
- [[RBAC와 ABAC 권한 모델]]
- [[TLS Handshake 과정]]

## 참고 자료

- [OIDC Core 1.0 errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — Core 1.0 errata 2의 code flow·ID token·iss/sub·UserInfo·pairwise sector·이메일 식별자·auth_time/acr/max_age·refresh 재인증 계약.
- [OIDC RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OP 로그아웃 요청과 등록된 복귀 주소.
- [OIDC Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — 브라우저를 통한 로그아웃 통지와 서드파티 사이트 데이터 제한.
- [OIDC Back-Channel Logout 1.0 errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — Logout Token 검증·sid/sub별 로컬 세션 종료 범위.
- [RFC 9700: OAuth Security BCP](https://www.rfc-editor.org/rfc/rfc9700.html) — code·PKCE·redirect URI·CSRF.
- [RFC 8252: OAuth for Native Apps](https://www.rfc-editor.org/rfc/rfc8252.html) — 외부 사용자 에이전트.
- [OWASP SAML Security](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) — 서명·Audience·Recipient·InResponseTo·재생 검증.
- [Spring Security SAML2 Login](https://docs.spring.io/spring-security/reference/servlet/saml2/login/overview.html) — SP 자격증명과 메타데이터.
- [OASIS SAML 2.0 Profiles](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — SAML 2.0 Web Browser SSO bearer 프로파일: Audience·Recipient·SP 시작/unsolicited 요청·POST 재사용 방지.
- [SAML Approved Errata 05](https://docs.oasis-open.org/security/saml/v2.0/errata05/os/saml-v2.0-errata05-os.html) — SAML 2.0 Profiles 관련 Approved Errata 05 보정.
