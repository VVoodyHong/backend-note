---
category: "보안/애플리케이션 보안"
tags: ["security", "xss", "csrf", "시큐어코딩", "spring-security"]
aliases: ["Cross-Site Scripting", "Cross-Site Request Forgery", "교차 사이트 스크립팅", "교차 사이트 요청 위조"]
updated: 2026-12-20
---

# XSS와 CSRF 방어

## 핵심 정의
교차 사이트 스크립팅(Cross-Site Scripting, XSS)은 브라우저가 외부 입력을 실행할 코드로 해석할 때 발생한다. **댓글을 보여 줄 때**는 댓글 원문이 HTML 본문, 속성, URL 중 어디에서 해석되는지 확인한다.

교차 사이트 요청 위조(Cross-Site Request Forgery, CSRF)는 사용자가 의도하지 않은 요청에 브라우저가 인증 정보를 자동으로 붙이고 서버가 이를 받아들일 때 발생한다. **이메일을 변경할 때**는 로그인 쿠키 외에 [[#CSRF는 서버가 상태를 바꾸기 전에 검사한다|해당 세션에서 발급한 CSRF 토큰]]도 확인할 수 있다.

## 동작 원리 / 구조

### XSS는 데이터가 화면에 들어가는 위치에서 막는다

브라우저가 HTML 문서를 읽어 메모리에 구성한 구조를 DOM(Document Object Model)이라고 한다. 서버가 HTML을 만들어 보낼 때와 브라우저 코드가 DOM을 바꿀 때 모두 외부 입력을 어떻게 해석하는지 확인한다.

| 입력이 화면에 도달하는 경로 | 확인할 위치 |
|---|---|
| 저장형(Stored) · 저장했던 댓글을 여러 사람이 읽음 | 조회 시 템플릿이 댓글 본문을 텍스트로 출력하는가? |
| 반사형(Reflected) · 요청의 검색어를 결과 화면에 표시함 | 이번 응답에 반영하는 검색어를 출력 문맥에 맞게 인코딩하는가? |
| DOM 기반(DOM-based) · 브라우저 코드가 화면을 갱신함 | DOM에 문자열을 넣을 때 일반 텍스트를 `textContent`로 처리하는가? |

저장·반사는 **값이 어디서 왔는지**, DOM 기반은 **브라우저 코드가 어디서 값을 해석하는지**를 설명한다. 저장된 댓글도 브라우저가 DOM에 삽입하는 방식에 따라 문제가 생길 수 있다.

### 댓글 한 줄이 화면에 어떻게 보이는가?

저장한 댓글이 `<b>좋아요</b>`다. 굵게 표시하지 않고 꺾쇠괄호까지 그대로 보여 주려면 어떻게 할까? 서버에서 HTML을 만들 때는 템플릿의 이스케이프 기능을 쓴다. Thymeleaf 3.1.7의 `th:text`에 원문을 넘겨 보자.

```html
<p th:text="${comment}"></p>
```

서버가 만든 HTML은 `<p>&lt;b&gt;좋아요&lt;/b&gt;</p>`다. 브라우저가 읽으면 `<p>` 안에 텍스트 노드 하나가 생긴다. JSP에서는 `c:out`처럼 이스케이프를 제공하는 출력 방식을 선택한다.

브라우저에서 같은 댓글을 넣으려면 `textContent`에 원문을 넘긴다. 다음 코드는 새 `<p>`를 문서에 붙이기 전에 그 안에 무엇이 생겼는지 확인한다.

```javascript
const p = document.createElement("p");
p.textContent = "<b>좋아요</b>";
console.log(p.textContent);       // <b>좋아요</b>
console.log(p.childElementCount); // 0
console.log(p.innerHTML);         // &lt;b&gt;좋아요&lt;/b&gt;
```

서버의 `th:text`와 브라우저의 `textContent` 모두 `<b>` 요소를 만들지 않는다. 문단에 `<b>좋아요</b>`가 그대로 보인다. `innerHTML`은 이 텍스트를 HTML로 직렬화한 값이다.

**이미 이스케이프한 문자열을 넘기면?** `p.textContent`에 `"&lt;b&gt;좋아요&lt;/b&gt;"`를 대입하면 `&lt;`와 `&gt;`까지 문자 그대로 보인다. `textContent`에는 원문을 넘긴다.

댓글에 굵은 글씨 같은 서식을 허용하려면 태그와 속성의 허용 목록을 정하고 HTML 정화 도구(sanitizer)를 거친다. URL·스크립트·속성에 넣는 값은 각 문맥에 맞게 검토한다.

콘텐츠 보안 정책(Content Security Policy, CSP)은 브라우저에서 실행할 스크립트를 더 제한할 수 있다. `HttpOnly`는 스크립트의 쿠키 읽기를, `Secure`는 쿠키의 전송 경로를 제한한다.

### CSRF는 서버가 상태를 바꾸기 전에 검사한다

계정 서비스가 로그인 세션에 연결된 CSRF 토큰을 발급했다. 브라우저가 세션 쿠키를 보낸 상태에서 이메일 변경 요청에 담긴 토큰에 따라 결과가 어떻게 달라질까?

```mermaid
sequenceDiagram
    accTitle: 이메일 변경 요청이 처리되는 조건
    accDescr: 계정 서비스는 쿠키로 세션을 찾는다. CSRF 토큰이 없거나 다르면 요청을 거부한다. 토큰이 일치해도 권한과 입력 검사를 모두 통과해야 이메일을 변경한다.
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

브라우저가 쿠키를 보낼지는 도메인·경로·`Secure`·`SameSite` 정책에 달려 있다. 쿠키로 세션을 찾고 토큰 검사까지 통과해도 이메일을 바꿀 권한과 새 주소의 유효성은 따로 확인한다.

### CSRF 방어

1. **동기화 토큰 방식**은 위 예처럼 서버가 세션에 연결한 예측하기 어려운 값을 헤더나 폼 필드로 받아 검사한다.
2. 쿠키의 `SameSite`는 교차 사이트 요청에 쿠키를 붙일 조건을 정한다. 아래 `Strict` 설정은 교차 사이트 전송을 막는다. 서로 다른 출처가 같은 사이트에 속할 수도 있다.

   ```http
   Set-Cookie: JSESSIONID=example; HttpOnly; Secure; SameSite=Strict
   ```

3. **사용자 정의 헤더**를 요구하는 API라면 일반 HTML 폼으로 보낼 수 없는 헤더가 빠진 경우 서버에서 변경 요청을 거절한다. 자격 증명을 포함한 교차 출처 요청은 신뢰하는 출처에만 허용한다.

**같은 출처인데도 세션 쿠키가 빠졌다면** 발급 경로를 확인한다. 위 `Set-Cookie` 예시에서는 `Path`를 생략했다. Chromium 153에서 `/account/login`의 HTTPS 응답으로 발급하자 기본 경로는 `/account`였다. 같은 출처에서 보낸 조회 요청 중 `/account/email`에는 쿠키가 붙었고 `/profile/email`에는 붙지 않았다.

### Spring Security 기본 동작
Spring Security 7.2는 기본적으로 `GET`·`HEAD`·`TRACE`·`OPTIONS` 이외의 HTTP 메서드에서 CSRF 토큰을 검사한다. 유효한 토큰을 제출한 뒤에도 인가에서 거부될 수 있다.

[[Method Security와 CSRF 방어#같은 403이라도 서비스가 거부했을까?|발행 요청 실험]]에서는 로그인한 사용자가 `POST /publish`를 요청할 수 있고, 서비스 메서드는 관리자만 실행할 수 있다. 관리자라도 토큰을 빠뜨리면 컨트롤러 호출 전에 `403`이 나왔다. 일반 사용자가 유효한 토큰을 보내면 컨트롤러가 실행되고 **서비스 메서드 진입 전**에 `403`이 나왔다.

## 실무 관점
- **출력 위치**를 확인한다. React의 JSX나 Vue 템플릿에서 일반 텍스트를 출력하다가 `dangerouslySetInnerHTML`이나 `v-html`로 바꾸면 문자열을 HTML로 해석한다. 사용자가 입력한 댓글 원문을 그대로 넘기지 않는다.
- **인증 경로**마다 자동으로 전달되는 자격 증명을 확인한다. 조회 API에서 `Authorization: Bearer`만 쓰더라도 로그인·토큰 갱신·관리자 기능이 쿠키나 HTTP Basic을 받으면 해당 경로를 따로 보호한다.
- **인증 상태가 바뀔 때** 토큰도 확인한다. 동기화 토큰을 같은 세션에서 여러 번 쓸 수 있어도 Spring Security 7.2의 기본 흐름은 로그인·로그아웃 성공 시 이전 CSRF 토큰을 지운다. 단일 페이지 앱(SPA)은 다음 변경 요청 전에 새 토큰을 얻는다.
- **요청을 만드는 코드**도 확인한다. 정상 JavaScript가 외부 입력으로 경로·메서드를 정하면 유효한 CSRF 토큰을 붙여 의도와 다른 요청을 만들 수 있다. 이런 클라이언트 측 CSRF를 막으려면 실행 가능한 동작을 미리 정하고 입력을 제한한다.
- **CSP 정책**을 바꿀 때는 위반 보고와 실제 차단을 구분한다. CSP Level 3의 `Content-Security-Policy-Report-Only`로 정상 리소스가 새 정책과 충돌하는지 확인하고, 실제 차단에는 `Content-Security-Policy`를 쓴다.

## 심화 Q&A

### Q. HttpOnly 쿠키는 XSS로부터 세션을 완전히 보호해주는가?
`HttpOnly`는 스크립트의 쿠키 읽기를 막아도 브라우저가 요청에 쿠키를 첨부하는 동작은 유지한다. `document.cookie`에 세션 ID가 보이지 않아도 로그인한 페이지의 스크립트가 계정 API를 호출할 수 있다. 출력 위치에 맞는 인코딩과 CSP도 적용한다.

### Q. SameSite=Strict면 CSRF 검증을 생략해도 될까?
`SameSite=Strict`만으로는 같은 사이트 안의 다른 출처를 구별할 수 없다. 예를 들어 `https://orders.notes.test`와 `https://reports.notes.test`는 출처가 달라도 같은 사이트다. 주문 페이지에서 보고서 서버에 요청하면 사이트 조건을 통과할 수 있다. 쿠키 자체의 [[세션 기반 인증과 토큰 기반 인증 비교#세션 쿠키의 호스트 범위를 좁힌다|호스트 범위]]도 확인한다.

`Strict`는 교차 사이트 요청에서 쿠키를 보내지 않도록 제한한다. `Lax`는 다른 사이트로 이동하는 최상위 GET 요청에도 쿠키를 보낼 수 있다. GET으로 계정 상태를 변경하지 않는다.

### Q. 저장형 XSS와 반사형 XSS의 영향을 어떻게 비교할까?
저장된 댓글을 여러 사용자가 반복해서 읽으면 노출 범위가 커질 수 있다. 반사형도 입력을 담은 응답을 누가 어떤 경로로 열었는지에 따라 영향이 다르다. 두 유형 모두 해당 페이지의 권한으로 코드가 실행되므로 노출되는 사용자 수와 데이터, 관리자 권한, 실행 조건을 함께 평가한다.

### Q. CSP의 'unsafe-inline'은 무엇을 허용할까?
CSP Level 3에서 `script-src 'unsafe-inline'`만 지정하면 인라인 스크립트를 실행할 수 있다. 같은 소스 목록에 nonce나 해시 출처도 있으면 이를 지원하는 브라우저는 `'unsafe-inline'`을 일괄 허용 규칙으로 적용하지 않는다. 실제 정책과 지원 브라우저에서 승인한 스크립트만 실행되는지 확인한다.

### Q. 앱과 WebView의 CSRF 위험은 어떻게 다를까?
네이티브 앱이 인증 헤더를 직접 넣는 API에서는 브라우저가 자격 증명을 자동으로 붙이지 않는다. 같은 앱에서도 쿠키 세션을 공유하는 WebView의 요청에는 쿠키가 자동으로 붙을 수 있어 CSRF 방어가 필요하다. API가 쿠키나 HTTP Basic처럼 브라우저가 자동 전송할 수 있는 자격 증명도 받는지 확인한다. 딥링크와 외부 입력은 따로 검증한다.

### Q. CORS로 CSRF도 막을 수 있을까?
CORS(Cross-Origin Resource Sharing)가 응답 읽기를 막아도 서버는 요청을 받을 수 있다. Chrome에서 서로 다른 로컬 출처 사이에 요청을 보내고, 상태를 바꾸지 않는 서버에서 수신한 메서드만 기록했다.

| 브라우저와 서버 사이에서 일어난 일 | 서버에 남은 메서드 |
|---|---|
| 사전 검사가 없는 요청. 본 응답을 읽지 못함 | POST |
| 사전 요청(preflight) 검사에서 거절 | OPTIONS |
| 사전 검사는 성공. 본 응답의 CORS 검사에서 거절 | OPTIONS → POST |

브라우저의 호출은 세 경우 모두 오류로 끝났지만 첫째와 셋째 경우에는 서버가 `POST`를 받았다. 이메일을 변경하는 서버는 CSRF 검사와 인가를 통과한 뒤에만 저장한다. 사용자 정의 헤더를 요구한다면 헤더가 빠진 요청을 거부하고 사전 검사를 허용할 출처를 좁힌다. [[CORS 설정#쿠키 인증 조회의 사전 요청|사전 검사에 쿠키가 포함되는지]]도 따로 확인한다.

## 관련 개념
- [OWASP Top 10](OWASP%20Top%2010.md)
- [SQL Injection과 방어](SQL%20Injection과%20방어.md)
- [세션 기반 인증과 토큰 기반 인증 비교](../인증과%20인가/세션%20기반%20인증과%20토큰%20기반%20인증%20비교.md)

## 참고 자료

### 화면 출력과 스크립트 정책

- [OWASP Cross Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — 출력 위치별 인코딩과 HTML 정제, 입력을 텍스트로 처리하는 API.
- [React의 HTML 출력](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html) · [Vue 3의 `v-html`](https://vuejs.org/api/built-in-directives.html#v-html) — 텍스트와 HTML로 해석되는 입력의 차이.
- [Thymeleaf 3.1](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html) · [MDN DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) · [MDN Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) — Thymeleaf 3.1.7의 `th:text`와 DOM 텍스트 노드 삽입.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — §3.1–3.2의 강제·보고 전용 헤더, §6.7.3.2의 인라인 실행 허용 조건.
- [OWASP XSS: Reflected/Stored와 Attack Consequences](https://community.owasp.org/attacks/xss/) — 반사형과 저장형 XSS의 전달 경로와 사용자에게 미치는 영향.

### 쿠키 전송과 요청 검증

- [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value) — `SameSite`의 교차 사이트 요청과 최상위 탐색 조건.
- [RFC 6265 §5.1.4](https://www.rfc-editor.org/rfc/rfc6265.html#section-5.1.4) — 기본 쿠키 경로 계산과 요청 경로 일치 조건.
- [OWASP Cross-Site Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — `SameSite`와 토큰, 단순 요청과 사용자 지정 헤더의 사전 요청, 클라이언트 측 CSRF.
- [Spring Security 7.2 CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html) — 기본 보호 메서드, 세션 토큰과 로그인·로그아웃 시 갱신, 쿠키·HTTP Basic 인증 범위.
- [Fetch Standard: HTTP fetch](https://fetch.spec.whatwg.org/#http-fetch) — preflight 실패 시 조기 반환과 본 응답 CORS 검사를 구분한다.
