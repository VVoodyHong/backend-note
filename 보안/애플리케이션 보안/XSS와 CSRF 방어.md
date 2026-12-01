---
category: "보안/애플리케이션 보안"
tags: ["security", "xss", "csrf", "시큐어코딩", "spring-security"]
updated: 2026-12-01
---

# XSS와 CSRF 방어

## 핵심 정의
교차 사이트 스크립팅(Cross-Site Scripting, XSS)은 앱이 받은 데이터를 브라우저가 실행할 스크립트로 해석할 때 발생한다. 방어를 검토할 때는 입력이 HTML 본문, 속성, URL 중 어디에 들어가는지부터 확인한다.

교차 사이트 요청 위조(Cross-Site Request Forgery, CSRF)는 브라우저가 로그인 상태의 자격 증명을 요청에 자동으로 붙일 때, 서버가 사용자의 의도와 무관하게 유도된 요청을 처리하는 문제다. 상태를 바꾸는 요청이라면 서버에서 요청이 의도한 흐름을 통해 왔는지 확인한다.

## 동작 원리 / 구조

### XSS는 데이터가 화면에 들어가는 위치에서 막는다

| 입력이 화면에 도달하는 경로 | 확인할 위치 |
|---|---|
| 저장형(Stored) · 저장했던 댓글을 여러 사람이 읽음 | 조회 시 템플릿이 댓글 본문을 텍스트로 출력하는가? |
| 반사형(Reflected) · 요청의 검색어를 결과 화면에 표시함 | 이번 응답에 반영하는 검색어를 출력 문맥에 맞게 인코딩하는가? |
| DOM 기반(DOM-based) · 브라우저 코드가 화면을 갱신함 | DOM에 문자열을 넣을 때 일반 텍스트를 `textContent`로 처리하는가? |

저장·반사는 **값이 어디서 왔는지**, DOM 기반은 **브라우저 코드가 어디서 값을 해석하는지**를 설명한다. 저장된 댓글도 브라우저가 DOM에 삽입하는 방식에 따라 문제가 생길 수 있다.

### CSRF는 서버가 상태를 바꾸기 전에 검사한다

```mermaid
sequenceDiagram
    accTitle: 이메일 변경 요청이 처리되는 조건
    accDescr: 쿠키로 세션을 찾은 뒤 CSRF 토큰을 검사한다. 토큰이 맞으면 권한과 입력까지 확인하고 변경하며, 누락되거나 다르면 변경 전에 거절한다.
    participant B as 브라우저
    participant S as 계정 서비스
    B->>S: 이메일 변경 요청<br/>세션 쿠키 포함
    S->>S: 세션 식별
    alt 세션의 CSRF 토큰 일치
        S->>S: 권한·입력 검사
        S-->>B: 검사 통과 시 변경 완료
    else 토큰 누락·불일치
        S-->>B: 거부 · 이메일 유지
    end
```

그림은 쿠키가 이미 첨부됐고 동기화 토큰 방식을 적용한 서비스의 흐름이다. 브라우저가 쿠키를 보낼지는 도메인·경로·Secure·SameSite 정책에 달려 있다. 서버는 쿠키로 로그인 세션을 식별하고, 토큰으로 해당 요청이 그 세션에서 발급받은 값을 제시했는지 확인한다.

### 댓글 한 줄이 화면에 어떻게 보이는가?

일반 텍스트를 HTML 본문에 표시할 때는 템플릿의 이스케이프 기능을 사용한다. 예를 들어 댓글이 `<b>좋아요</b>`일 때 아래 템플릿은 꺾쇠괄호까지 화면에 그대로 표시한다. JSP에서는 `c:out`처럼 이스케이프를 제공하는 출력 방식을 선택한다.

```html
<p th:text="${comment}"></p>
```

브라우저에서 이미 만든 `<p>` 요소의 `textContent`에 같은 댓글을 대입해도 화면에는 `<b>좋아요</b>`가 문자 그대로 보인다. 이때 자식 요소 수는 0개이고, HTML로 직렬화하면 `&lt;b&gt;좋아요&lt;/b&gt;`가 된다. 화면에 보이는 문자, DOM의 요소, HTML 원문을 구분하면 같은 값이 두 번 이스케이프되는 문제도 진단할 수 있다.

서식 있는 댓글에서 굵은 글씨를 실제로 허용해야 한다면 허용할 태그와 속성을 정하고 HTML 정화 도구(sanitizer)를 거친다. URL·스크립트·속성에 데이터를 넣을 때는 각각의 문맥을 따로 검토한다. 콘텐츠 보안 정책(Content Security Policy, CSP)은 브라우저에서 실행할 스크립트를 더 제한할 수 있다. `HttpOnly`는 스크립트의 쿠키 읽기를, `Secure`는 쿠키의 전송 경로를 제한한다.

### CSRF 방어
1. **CSRF Token(Synchronizer Token Pattern)**: 서버가 세션마다 예측 불가능한 토큰을 발급하고, 상태 변경 요청(POST/PUT/DELETE)마다 해당 토큰을 함께 검증. 공격자는 피해자 세션의 토큰 값을 알 수 없으므로 위조 요청에 포함시킬 수 없다.
2. **SameSite 쿠키 속성**: Strict는 cross-site 전송을 크게 제한하고 Lax는 top-level safe navigation 등에 쿠키를 보낼 수 있다. same-site와 same-origin은 다르므로 하위 도메인 공격을 포함한 위협 모델에서 보조 방어로 사용한다.
```
Set-Cookie: JSESSIONID=abc123; HttpOnly; Secure; SameSite=Strict
```
3. **Custom Header 검증**: `X-Requested-With` 같은 커스텀 헤더는 단순 HTML 폼(`<form>`)으로는 위조 요청에 추가할 수 없으므로 CSRF 방어 보조 수단이 된다.

### Spring Security 기본 동작
Spring Security 기본 CSRF matcher는 GET·HEAD·TRACE·OPTIONS 이외의 메서드를 보호한다. JWT나 stateless라는 이름만으로 보호를 끄지 않는다. 브라우저가 자동 첨부하는 쿠키·HTTP Basic 등 다른 인증 경로가 없고, 신뢰하는 코드가 Authorization 헤더를 명시적으로 만드는 API인지 확인한 뒤 해당 경로에 한정해 설정한다.

사용자 정의 헤더를 CSRF 방어에 쓰는 API는 해당 헤더가 빠진 상태 변경 요청을 서버에서 거부하고, 자격 증명을 포함한 교차 출처 요청은 신뢰하는 출처에만 허용해야 한다.

## 실무 관점
- **클라이언트 측 CSRF(Client-side CSRF)**: 정상 JavaScript가 URL fragment·외부 메시지 등 공격자가 통제하는 입력으로 요청 경로·메서드를 만들면, 정상 CSRF 토큰과 인증 정보까지 붙여 원하지 않은 요청을 보낼 수 있다. 토큰·SameSite만으로 해결되지 않으므로 요청 조합에 쓰는 외부 입력을 제한하고 허용된 동작을 명시한다.
- **REST API + JWT 조합에서 CSRF를 꺼도 되는 이유와 전제 조건**: 해당 API가 신뢰하는 코드가 만든 `Authorization: Bearer` 헤더만 인증 수단으로 허용하고, 쿠키·HTTP Basic 등 자동 첨부 자격증명을 받아들이지 않는지 확인한다. 이 전제에서는 전형적인 브라우저 CSRF의 자동 인증 조건이 없다. JWT가 쿠키에 들어가거나 로그인·refresh·관리자 경로가 세션을 함께 사용하면 그 경로는 별도로 보호해야 한다. 토큰 이름만 보고 애플리케이션 전체에서 CSRF를 끄지 않는다.
- **프론트엔드 프레임워크(React, Vue)는 기본적으로 JSX/템플릿 바인딩 시 자동 이스케이프를 제공**하지만, `dangerouslySetInnerHTML`(React), `v-html`(Vue) 사용 시 이스케이프가 해제되므로 반드시 Sanitizer를 거쳐야 한다.
- CSRF 토큰의 세션 내 재사용은 synchronizer token의 정상 설계다. 인증 성공·로그아웃 등 보안 컨텍스트 변경 때 기존 토큰을 폐기/갱신하고 SPA가 새 토큰을 다시 얻도록 구성해야 한다.
- 흔한 실수: `SameSite=Lax`만 믿고 CSRF 토큰 검증을 완전히 제거하는 것. `Lax`는 최상위 GET 내비게이션(링크 클릭)에는 쿠키를 첨부하므로, GET 요청으로 상태를 변경하는 API(안전성 위반 설계)가 있다면 여전히 취약할 수 있다.
- **CSP 정책 전환**: CSP Level 3의 `Content-Security-Policy-Report-Only` 응답 헤더로 새 정책의 위반 보고를 확인할 수 있다. 이 헤더는 브라우저 로딩을 차단하지 않는다. 실제 차단은 `Content-Security-Policy`로 적용하고, 보고는 정상 리소스가 정책과 충돌하는지 확인하는 신호로 사용한다.
- 관련 사고 패턴: 관리자 페이지처럼 민감한 기능일수록 CSRF 방어를 소홀히 하는 경우가 많다(내부용이라 안전할 것이라는 오판). 내부 사용자도 피싱 링크를 클릭하면 동일하게 노출된다.

## 심화 Q&A

### Q. HttpOnly 쿠키는 XSS로부터 세션을 완전히 보호해주는가?
A. 아니다. HttpOnly는 JavaScript의 `document.cookie` 접근만 차단할 뿐, XSS로 스크립트가 실행되는 것 자체를 막지는 못한다. 공격자는 쿠키를 직접 훔치는 대신, 피해자의 브라우저 컨텍스트 안에서 스크립트를 실행시켜 임의의 API 요청을 대신 보내게 하거나(요청 자체를 쿠키 포함해서 발생시킴), 화면에 표시된 민감 정보를 탈취하는 방식으로 여전히 피해를 줄 수 있다. HttpOnly는 심층 방어의 한 층일 뿐 근본 대책(출력 인코딩, CSP)을 대체하지 않는다.

### Q. SameSite=Strict 쿠키만으로 CSRF 토큰 검증을 완전히 대체할 수 있는가?
A. `SameSite=Strict`는 지원 브라우저가 교차 사이트 요청에 그 쿠키를 보내지 않게 한다. 같은 HTTPS 사이트의 서로 다른 서브도메인은 출처가 달라도 이 제한에 걸리지 않을 수 있다. 상태를 바꾸는 쿠키 인증 요청에서는 CSRF 토큰 등으로 요청을 검증하고, SameSite는 쿠키의 전송 범위를 줄이는 데 쓴다.

### Q. Reflected XSS와 Stored XSS 중 어느 쪽이 더 위험하다고 평가되며, 그 근거는 무엇인가?
A. Stored XSS는 한 번 저장한 입력이 여러 사용자에게 반복 노출될 수 있어 피해 범위와 지속성이 커지기 쉽다. 그렇다고 Reflected XSS가 반드시 직접 링크 클릭을 요구하거나 피해가 더 작다는 뜻은 아니다. 조작된 폼 제출이나 공격자 사이트 방문에서 취약한 응답을 열게 하는 경로도 있다. 두 유형 모두 실행된 페이지의 권한으로 동작하므로, 저장 여부만으로 심각도를 정하지 않고 도달 가능한 사용자·관리자 권한·노출 데이터·실행 조건을 함께 평가한다.

### Q. CSP(Content Security Policy)를 `script-src 'unsafe-inline'`으로 설정하면 어떤 문제가 생기는가?
A. CSP Level 3에서 `script-src`에 `'unsafe-inline'`만 두면 인라인 스크립트 실행을 허용한다. 같은 소스 목록에 nonce나 해시 출처가 있으면 이를 지원하는 브라우저는 `'unsafe-inline'`을 일괄 허용 규칙으로 적용하지 않는다. 실제 배포 정책과 지원 브라우저에서 승인한 스크립트만 실행되는지 확인한다.

### Q. 네이티브 앱의 API 호출과 쿠키를 공유하는 WebView는 CSRF 판단이 어떻게 다른가?
A. 네이티브 앱이나 서버가 신뢰하는 코드에서 인증 헤더를 직접 만들어 보낸다면 일반적인 브라우저 CSRF의 자동 인증 조건이 없다. 같은 앱이라도 WebView가 쿠키 세션을 공유하면 브라우저 경로는 따로 보호한다. API가 브라우저의 쿠키나 자동 첨부될 수 있는 HTTP Basic 자격증명도 받는지 확인한다. 딥링크와 외부 입력의 검증은 별도다.

### Q. CORS(Cross-Origin Resource Sharing) 설정을 올바르게 하면 CSRF 방어도 자동으로 되는가?
A. 자동으로 보장되지는 않는다. 사전 요청(Preflight)이 필요한 cross-origin 요청은 사전 요청의 CORS 검사에 실패하면 본 요청이 전송되지 않지만, 단순 폼 요청 등은 사전 검사 없이 서버에 도달할 수 있다. 사전 검사가 성공한 뒤 본 응답의 CORS 검사만 실패할 수도 있으므로, 브라우저의 CORS 오류만으로 요청이 미전송됐다고 판단하지 않는다. API가 사용자 정의 헤더를 반드시 요구하고 신뢰하는 origin만 허용하면 preflight를 CSRF 방어에 활용할 수 있다. 이 경우에도 허용 origin의 탈취, 단순 요청을 받는 다른 경로, 클라이언트 측 CSRF는 별도로 검토한다.

## 관련 개념
- [OWASP Top 10](OWASP%20Top%2010.md)
- [SQL Injection과 방어](SQL%20Injection과%20방어.md)
- [세션 기반 인증과 토큰 기반 인증 비교](../인증과%20인가/세션%20기반%20인증과%20토큰%20기반%20인증%20비교.md)

## 참고 자료

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — 보고 전용과 강제 헤더, 소스 목록의 인라인 허용 판정.
- [OWASP Cross Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — 출력 문맥·sanitizer·안전한 sink.
- [OWASP Cross-Site Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — SameSite·token·CORS·simple request·custom header/preflight·client-side CSRF 경계.
- [Spring Security CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html) — 7.x safe methods·token lifecycle·DSL; 로그인·로그아웃 CSRF 보호. [브라우저의 자동 인증](https://docs.spring.io/spring-security/reference/features/exploits/csrf.html#csrf-when-stateless)은 쿠키와 HTTP Basic의 적용 경계를 설명한다.
- [Fetch Standard: HTTP fetch](https://fetch.spec.whatwg.org/#http-fetch) — preflight 실패 시 조기 반환과 본 응답 CORS 검사를 구분한다.
- [OWASP XSS: Reflected/Stored와 Attack Consequences](https://community.owasp.org/attacks/xss/) — Reflected/Stored XSS의 전달 경로와 실행 영향; 직접 링크 클릭·저장 여부만으로 위험도를 단정하지 않음.
