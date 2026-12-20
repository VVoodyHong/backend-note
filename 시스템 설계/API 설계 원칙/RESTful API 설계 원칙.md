---
category: "시스템 설계/API 설계 원칙"
tags: ["system-design", "api-design", "rest", "http", "spring"]
aliases: ["Representational State Transfer"]
updated: 2026-12-20
---

# RESTful API 설계 원칙

## 핵심 정의
REST(Representational State Transfer)는 서로 다른 클라이언트와 서버가 공통 인터페이스로 리소스(resource)를 다루도록 제약을 정한 아키텍처 스타일이다. 예를 들어 `GET /orders/42`에서 URI는 주문 42를 가리킨다. 서버가 돌려준 JSON은 그 시점의 주문 상태를 담은 표현(representation)이다. 주문이 출고되면 같은 URI를 조회해도 표현이 달라진다.

Roy Fielding은 클라이언트와 서버를 분리하고, 계층화된 시스템에서 일관된 인터페이스를 쓰도록 했다. 각 요청은 [[#무상태성(statelessness)과 서버 구조|처리에 필요한 문맥]]을 모두 담고(무상태성), 응답은 재사용 가능 여부를 알린다(캐시 가능성). 서버에서 받은 코드를 실행하는 코드 온 디맨드는 선택 사항이다.

REST는 다른 프로토콜에도 적용할 수 있고, 실무의 HTTP API는 이 제약 중 일부를 채택하기도 한다.

## 동작 원리 / 구조

### Richardson 성숙도 모델(Richardson Maturity Model)

HTTP API의 설계 특성을 4단계로 나누는 보조 모델로, 실무 API가 어느 수준에 있는지 진단하는 데 쓰인다. Fielding의 REST 제약을 모두 판정하는 공식 인증 기준은 아니다.

| 레벨 | 주문 42를 조회하는 예 |
|---|---|
| 0 · 단일 진입점 | `POST /api`의 본문에 조회할 동작과 주문 ID를 보낸다. |
| 1 · 리소스 식별 | `/orders/42`로 대상을 나눈다. 조회·취소 등의 동작은 여전히 요청 본문으로 전달할 수 있다. |
| 2 · HTTP 의미 활용 | `GET /orders/42`로 조회한다. 주문이 있으면 200, 없으면 404를 반환한다. |
| 3 · 하이퍼미디어 | 조회 응답에 그 주문 상태에서 가능한 다음 동작의 링크를 넣는다. 예를 들어 아직 취소할 수 있는 주문은 취소 경로를 제공한다. |

레벨 2 API에서는 클라이언트가 문서로 다음 URI와 메서드를 익힌다. 레벨 3에서는 서버가 현재 상태에서 쓸 수 있는 다음 동작을 응답에 담고, 클라이언트가 그 관계를 해석해 이동한다. 링크를 받아도 URL을 직접 조립하는 클라이언트라면 탐색 경로를 바꾸는 이점은 얻기 어렵다.

### 리소스 모델링과 URI 설계

- 주문을 가리키는 경로는 `/orders/{id}`처럼 리소스 이름으로 짓고, 조회나 변경은 HTTP 메서드로 표현할 수 있다. URI에 동사가 있는지만으로 HTTP 계약을 판단하지는 않는다.
- 사용자에게 속한 주문 목록은 `GET /users/{userId}/orders`처럼 소속을 경로에 드러낼 수 있다. 컬렉션에 복수형을 쓸지는 팀 안에서 일관되게 정한다.
- 주문 취소나 비밀번호 재설정처럼 이력과 상태를 따로 관리할 업무는 `POST /orders/{id}/cancellations`, `POST /password-resets`처럼 새 리소스 생성으로 모델링할 수 있다.

#### 경로와 쿼리에서 +가 다르게 읽힐 때

Spring MVC 7.1.0과 내장 Tomcat 11.0.27에서 `GET /orders/A+B?code=A+B`를 보냈다. 경로의 주문 코드는 `@PathVariable`, 쿼리의 `code`는 `@RequestParam`으로 받았다. 두 위치에 같은 입력을 보내도 결과가 달라질 수 있다.

| 경로와 쿼리에 똑같이 보낸 값 | 경로 변수 | 쿼리 매개변수 |
|---|---|---|
| `A+B` | `A+B` | `A B` |
| `A%2BB` | `A+B` | `A+B` |
| `A%20B` | `A B` | `A B` |

이 구성에서 쿼리를 폼 방식으로 해석하면 입력의 `+`를 공백으로 바꾼 뒤 퍼센트 인코딩을 푼다. 경로에서는 그대로 보낸 `+`가 남았다. 쿼리 값에 문자 `+`를 보내려면 전송 URI의 값에 `%2B`를 사용한다.

### HTTP 메서드의 시맨틱스(semantics)

**멱등성**(idempotency)은 같은 요청을 여러 번 보내도 서버에 요청한 효과가 한 번 보낼 때와 같다는 뜻이다. 응답 값이나 상태 코드는 달라질 수 있다.

| 메서드 | 요청한 효과 | 같은 요청을 반복하면 |
|---|---|---|
| GET / HEAD | 주문 표현 / 헤더 조회 | 상태 변경을 요청하지 않아 멱등하다. |
| PUT | 지정한 URI에 생성·교체 | 의도한 최종 상태는 같다. |
| DELETE | URI와 현재 기능·표현의 연결 제거 | 삭제 효과는 같다. |
| POST | 새 주문 생성 등 대상별 처리 | 중복 방지 계약이 없으면 여러 건 생길 수 있다. |
| PATCH | 주문 일부 변경 | [[#Q. PUT과 PATCH의 멱등성 계약은 어떻게 다른가?\|배열 교체와 원소 추가]]의 결과가 다르다. |

GET과 HEAD는 클라이언트가 업무 상태 변경을 요청하지 않는 **안전한 메서드**(safe method)다. 서버가 접근 로그를 남겨도 이 의미는 유지된다. PUT과 DELETE는 상태 변경을 요청하면서도 멱등하다.

PUT에서 생략한 필드와 서버가 관리하는 필드의 처리, PATCH가 받을 문서 형식(JSON Patch, JSON Merge Patch)은 API 계약에서 정한다.

복잡한 검색 조건을 본문으로 전달해야 하면 [[HTTP 메서드와 상태 코드#본문이 필요한 조회와 QUERY|QUERY의 요청 형식과 프록시 지원]]을 함께 확인한다.

### 상태 코드 매핑

| 상태 | 주문 API에서 읽는 방법 |
|---|---|
| 200 OK | 요청이 성공했다. GET은 표현을 보내고 HEAD는 본문 없이 헤더만 보낸다. |
| 201 Created | 새 주문을 만들었다. 주 리소스의 URI는 `Location`에서 찾는다. 헤더가 없으면 요청 대상 URI를 쓴다. |
| 202 Accepted | 주문 작업을 접수했다. [[에러 응답 표준화#Q. 202 이후 작업이 실패하면 어떻게 알릴까?\|작업 조회]]로 최종 결과를 확인하는 방법을 API에 명시한다. |
| 204 No Content | 작업은 성공했고 응답 본문이 없다. |
| 400 / 422 | 400은 서버가 판단한 클라이언트 오류다. 422는 형식과 문법을 이해했어도 요청의 지시를 처리할 수 없을 때 쓴다. |
| 401 / 403 | 유효한 자격 증명이 없으면 401과 `WWW-Authenticate`를 보낸다. 403은 요청을 이해했지만 거부한다는 뜻이다. |
| 404 Not Found | 대상의 현재 표현을 찾지 못했거나 그 존재를 공개하지 않는다. |
| 409 Conflict | 현재 리소스 상태와 충돌한다. `If-Match` 같은 명시적 전제조건이 실패하면 보통 412를 쓴다. |
| 429 / 5xx | 일정 시간에 요청을 너무 많이 보낸 호출자에게는 429를, 서버에서 요청 처리에 실패하면 5xx를 보낸다. |

### 무상태성(statelessness)과 서버 구조

```mermaid
flowchart TD
    accTitle: 주문 42를 서로 다른 인스턴스에서 조회
    accDescr: 클라이언트는 매 요청에 필요한 자격 증명을 담는다. 첫 요청은 A가, 두 번째는 B가 같은 주문을 처리할 수 있다.
    C["클라이언트<br/>요청마다 자격 증명 포함"]
    C -->|"① 주문 42 조회"| A["인스턴스 A"]
    C -->|"② 같은 주문 재조회"| B["인스턴스 B"]
```

B는 두 번째 요청에 담긴 정보로 사용자를 확인하고 주문 42를 조회한다. A가 첫 요청을 어떻게 처리했는지 기억할 필요가 없다. 주문 자체는 서버가 보관하는 리소스 상태다. [[수평 확장과 무상태성#라우팅 쿠키가 있으면 로그인도 유지될까?|공유 저장소에 세션을 두면 인스턴스를 교체]]할 수 있지만, 서버가 요청 사이의 대화 문맥을 보관하므로 엄격한 REST 무상태 제약과는 구분한다.

## 실무 관점

- **여러 클라이언트가 쓰는 API**에서는 리소스 주소, 메서드, 상태 코드와 미디어 타입이 클라이언트 간 공통 계약이 된다. 프런트엔드와 백엔드를 한 팀이 소유하는 경우에도 이 계약은 유용하다.
- **여러 리소스를 조합하는 화면**에서 요청이 너무 많아지면 필요한 데이터를 모아 주는 BFF(Backend for Frontend)나 부분 필드 선택(`?fields=`)을 둘 수 있다. 한 페이지를 표시하는 데 필요한 왕복 횟수와 응답 크기로 판단한다.
- **오류를 모두 200으로 보내면** 캐시·프록시·클라이언트가 성공으로 해석할 수 있다. 실패한 요청에는 HTTP 상태를 유지하고, 업무별 사유는 [[에러 응답 표준화|오류 본문]]에 담는다.
- **GET 처리에 주문 취소를 넣으면** 브라우저가 링크를 미리 읽을 때도 취소가 실행될 수 있다. 조회 로그 같은 부수 기록과 사용자가 요청한 상태 변경을 구분한다.
- **같은 표현을 다시 읽을 때**는 이전 응답의 `ETag`를 `If-None-Match`에 담는다. 수정 시각을 쓴다면 `Last-Modified`를 `If-Modified-Since`에 담는다. 표현이 그대로면 본문 전송을 줄인다.

### 조건부 쓰기로 갱신 유실 방지

클라이언트가 조회할 때 받은 `ETag`를 `If-Match`에 담아 보내면 서버는 표현이 여전히 일치할 때만 변경할 수 있다. 특정 태그를 지정한 `If-Match`는 두 태그가 모두 강하고 값도 같아야 일치하는 강한 비교(strong comparison)를 사용한다.

조건이 거짓이면 변경을 수행하지 않고 보통 412를 반환한다. 이미 같은 변경이 성공했음을 확인한 경우에는 명세가 정한 조건에서 2xx로 응답할 수 있다. 조건부 요청을 필수로 정한 API에서는 조건 누락에 428을 쓸 수 있다. 날짜 조건까지 있다면 [[HTTP 메서드와 상태 코드#날짜 조건과 ETag 조건을 같이 보낸 경우|태그를 우선해 평가하는 경우]]를 확인한다.

서버가 주문 42의 현재 태그를 `"rev-7"`로 정했다고 하자. Spring MVC 7.1.0의 전제조건 처리기에 같은 약한 태그 `W/"rev-7"`를 넘긴 결과다.

| 메서드와 조건 | 비교 | 응답 |
|---|---|---|
| GET · `If-None-Match` | 약한 비교로 일치 | 304 |
| PUT · `If-Match` | 강한 비교로 불일치 | 412 |

PUT에서 강한 `"rev-7"`를 보내면 HTTP 전제조건을 통과해 저장 여부를 판단할 수 있다. 행의 버전이 검사 뒤 바뀌는 상황도 고려해야 한다.

#### 두 요청 모두 검사 시점에는 버전이 맞았다면?

A와 B가 메모가 `문 앞`인 주문 42를 읽어 같은 강한 ETag `"rev-7"`을 받았다. 두 요청이 모두 HTTP 검사를 통과하더라도 **저장할 때** 행 버전을 다시 확인해야 한다. 아래는 이 태그를 행 버전 7에 대응시켜 PostgreSQL 19.0의 두 연결에서 실행한 갱신이다. `:memo`는 요청별 메모를 바인딩하는 자리다.

```sql
UPDATE orders SET memo = :memo, version = version + 1
WHERE id = 42 AND version = 7
RETURNING version, memo;
```

1. A가 메모에 `경비실`을 쓰고 `RETURNING`에서 버전 8을 받았다. 트랜잭션은 아직 끝나지 않았다.
2. B가 `택배함`을 쓰려다 A의 행 잠금 때문에 기다린다.
3. A가 트랜잭션을 마치면 B가 깨어난다. B도 처리를 마친 뒤 A가 같은 태그로 한 번 더 시도한다.

격리 수준은 `READ COMMITTED`다. A가 처음에 커밋했는지만 바꾼 결과다.

| A의 첫 처리 | B의 갱신 | 최종 메모와 버전 |
|---|---|---|
| 커밋 | 버전 8이라 0건 | 경비실 · 8 |
| 롤백 | 버전 7이라 1건 | 택배함 · 8 |

**A의 재시도는 두 경우 모두 0건이다.** 이 API가 전제조건 불일치에 항상 412를 반환한다면, 첫 응답을 잃은 A는 재시도 결과만으로 어느 쪽이 커밋했는지 알 수 없다. 주문을 다시 조회해야 실제로 저장된 메모를 확인할 수 있다.

최신 태그가 맞아도 출고가 끝나 변경할 수 없다면 업무 규칙에 따른 409를 쓸 수 있다.

#### 강한 태그가 가리키는 범위

강한 ETag는 선택한 표현에 대한 검증자다. 같은 행이라도 본문을 gzip으로 인코딩한 표현과 인코딩하지 않은 표현에는 서로 다른 강한 태그를 쓴다. [[CDN 동작 원리#압축 표현의 ETag와 이어받기|같은 파일을 다른 인코딩으로 읽은 예]]처럼 행 버전만으로는 두 표현을 구별할 수 없다.

PUT 성공 응답에 `ETag`나 `Last-Modified`를 붙이려면 요청 표현을 변환 없이 저장해야 한다. 검증자도 그 새 표현을 가리켜야 한다(RFC 9110 §9.3.4).

예를 들어 `PUT /orders/42`에서 메모 `" 경비실 "`의 앞뒤 공백을 제거하고 저장했다면 성공 응답에 검증자를 붙이지 않는다. 클라이언트는 이어지는 GET에서 저장된 표현과 그 표현의 ETag를 함께 받는다.

`If-Match: *`는 현재 표현이 있는지만 확인한다. 특정 버전과의 일치가 필요하면 조회 때 받은 강한 ETag를 보낸다. 반대로 최초 생성만 허용하는 `PUT`에는 `If-None-Match: *`를 사용하며, 이미 표현이 있으면 412로 처리한다. 서버는 조건 확인과 삽입을 유일 제약이 있는 원자적 생성으로 연결해 동시에 들어온 두 생성이 모두 성공하지 않게 한다.

### PATCH의 누락·null·배열 의미

JSON Merge Patch(RFC 7396)는 객체 안에서 생략된 멤버를 유지하고 `null`인 멤버를 삭제한다. 배열은 통째로 교체한다. 예를 들어 배송 주문에 아래 패치를 적용하면 주문번호는 유지되고 배송 메모는 사라진다.

기존 표현은 `{"id":42,"memo":"문 앞","items":["책","펜"]}`이다. 다음 본문을 `application/merge-patch+json`으로 보낸다.

```json
{"memo":null,"items":["책"]}
```

결과는 `{"id":42,"items":["책"]}`이다. 배열 전체를 바꿨으므로 기존의 `펜`도 빠졌다.

이 형식으로는 객체의 멤버를 삭제하는 것과 값 `null`을 저장하는 것을 구별할 수 없다. 패치 자체가 객체가 아니면 대상 전체를 그 값으로 교체한다. 필드별 변경 권한을 검사하고 동시 수정에는 조건부 쓰기를 함께 적용한다.

**JSON Patch의 두 번째 연산이 실패하면 첫 번째 변경도 취소된다.** 주문을 원래 상태(메모 `문 앞`, 첫 상품 `책`)로 되돌리고 두 연산을 한 요청에 담는다. 이번에는 `Content-Type: application/json-patch+json`을 보낸다.

```json
[
  {"op": "replace", "path": "/memo", "value": "경비실"},
  {"op": "test", "path": "/items/0", "value": "펜"}
]
```

각 요청은 원래 주문에서 시작한다. 첫 번째 `replace`가 메모를 `경비실`로 바꾼 뒤, 두 번째 `test`에 넘긴 값에 따라 결과가 갈린다.

| `test`가 기대한 첫 상품 | 패치 결과 | 다시 조회한 메모 |
|---|---|---|
| `펜` | 실제로는 `책`이라 실패 | `문 앞` |
| `책` | 두 연산 모두 성공 | `경비실` |

서버는 패치 전체를 원자적으로 적용하므로 처리 도중에 다른 요청이 중간 상태를 읽어서도 안 된다.

**앞의 Merge Patch 형식을 그대로 쓰면?** Python의 `json-merge-patch` 0.3.0에 이 배열을 패치로 전달했다. `replace`와 `test`를 실행하지 않고 **두 연산을 담은 배열 자체**로 주문 객체를 교체했다. 실제 API에서는 지원하는 요청 타입과 패치 결과가 주문의 스키마에 맞는지 확인한 뒤 저장한다.

## 심화 Q&A

### Q. PUT과 PATCH의 멱등성 계약은 어떻게 다른가?
PUT은 동일 요청을 반복해도 의도한 효과가 한 번과 같아야 한다. PATCH는 변경 지시에 따라 달라진다. 위 Merge Patch는 두 번 보내도 `items`에 책 한 권만 남는다. JSON Patch(RFC 6902)는 [[HTTP 메서드와 상태 코드#Q. PATCH가 멱등하지 않을 수 있다고 했는데, 언제 멱등하고 언제 아닌가?|배열의 첫 상품을 교체할 때와 끝에 상품을 추가할 때]] 재시도 결과가 다르다.

### Q. 생성 응답에서 201 Created와 Location 헤더를 언제 사용하는가?
`POST /orders`로 주문 생성을 마쳤다면 `201 Created`와 `Location: /orders/42`로 새 주문의 주소를 알려 준다. Spring의 `ResponseEntity.created(uri)`는 이 상태와 헤더를 함께 설정한다.

상대 `Location`은 **생성 요청의 대상 URI**를 기준으로 해석한다. Node.js 26.5.0의 `fetch`로 로컬 서버의 201을 받아 `new URL(location, response.url)`로 주소를 계산했다.

같은 `Location: 42`를 받아도 POST 경로 끝의 슬래시에 따라 결과가 달라진다.

- `/api/orders`로 요청하면 마지막 경로 부분인 `orders`를 `42`로 바꿔 `/api/42`가 된다.
- `/api/orders/`로 요청하면 그 뒤에 `42`가 붙어 `/api/orders/42`가 된다.

세 번째로 `/api/orders`에 요청해 처음부터 `Location: /api/orders/42`를 받았다. 이번에는 헤더의 경로를 그대로 쓴다. 세 경우 모두 서버에는 POST 한 건만 도착했다. 이후 주문을 읽는 API 호출은 클라이언트가 결정한다.

클라이언트가 URI를 정하고 같은 `PUT /orders/42`를 두 번 보낸다. 첫 요청으로 주문을 만들면 201, 둘째 요청으로 그 주문을 갱신하면 200이나 204가 온다. 응답은 달라도 주문은 하나다.

### Q. 취소 링크가 있는 주문은 언제나 취소할 수 있을까?
취소 링크는 **조회 시점**에 가능한 동작을 알려 준다. 그 뒤 출고될 수 있어 서버는 요청을 받을 때 권한과 상태를 다시 확인한다. PostgreSQL 19.0에서 `WHERE id = 42 AND state = 'PAID'`로 취소하면 결제 직후에는 1행, 출고를 먼저 커밋한 뒤에는 0행이 바뀌었다.

**주문의 ETag로 취소 목록의 상태도 검사할 수 있을까?** `If-Match`는 요청 대상의 표현과 비교한다. 이번에는 주문 42가 조회 때와 같은 상태라고 하자. Spring MVC 7.1.1의 `ServletWebRequest`에서 두 요청에 같은 `If-Match: "rev-7"`을 적용했다.

```text
PATCH /orders/42
  주문 "rev-7" → 일치

POST /orders/42/cancellations
  취소 목록 "list-3" → 412
```

두 번째 요청은 취소 목록의 태그와 비교하므로 주문이 그대로여도 실패한다. 별도 취소 리소스를 만들면서 주문 버전까지 검사하려면 기대하는 주문 버전을 어떻게 전달하고 저장 시 확인할지 정한다.

링크에 주소만 있으면 메서드와 입력 필드는 따로 알아야 한다. [[Spring HATEOAS#Q. 회원 이름을 바꾸는 방법을 HAL만 보고 알 수 있을까?|HAL과 HAL-FORMS의 회원 이름 변경 예]]에서 두 표현이 알려 주는 정보를 비교한다. 저장소 링크를 자동으로 만드는 방법은 [[Spring Data REST]]에서 다룬다.

### Q. 주문 상세 화면에서 고객과 상품을 한 번에 요청해도 될까?
상세 화면에는 `GET /orders/42?expand=items,customer`로 함께 제공하고 목록에는 요약만 보낼 수 있다. 여러 서비스의 결과를 앱마다 다르게 모아야 한다면 전용 집계 API를 검토한다. 요청이 하나여도 [[REST와 GraphQL과 gRPC 비교#같은 요구사항을 세 방식으로 처리하는 예|주문 42·43의 같은 고객을 두 번 조회]]할 수 있다.

### Q. 같은 DELETE에 204와 404가 차례로 오면 멱등성이 깨졌을까?
첫 요청으로 주문이 삭제된 상태가 유지되면 멱등적이다. 반대로 재요청마다 같은 주문을 중복 환불하면 계약이 깨진다. 새 주문을 만드는 `POST`는 [[멱등성 키 설계#상태 처리 세부 사항|이전 시도의 완료 여부]]에 따라 처리를 정한다.

### Q. REST 외에 GraphQL이나 gRPC를 검토할 때는 무엇을 측정할까?
같은 화면을 만들 때 요청 횟수와 전송량, 서버의 조회 비용을 함께 측정한다. 앱마다 필요한 필드가 다르면 GraphQL의 필드 선택을, 내부 서비스가 같은 메시지를 자주 주고받는다면 gRPC의 직렬화 비용과 연결 재사용을 비교한다. REST를 적용한 API도 HTTP/2를 쓸 수 있으므로 프로토콜과 메시지 형식을 맞춰 비교한다.

## 관련 개념

- [REST와 GraphQL과 gRPC 비교](../../네트워크/애플리케이션%20프로토콜/REST와%20GraphQL과%20gRPC%20비교.md)
- [API 버저닝 전략](API%20버저닝%20전략.md)
- [Spring Data REST](../../Spring/데이터%20접근%20심화/Spring%20Data%20REST.md) — 브라우저가 받은 HAL 링크로 다음 리소스를 찾는 예를 본다.
- [API Gateway](../아키텍처%20패턴/API%20Gateway.md)

## 참고 자료

### REST 제약과 HTTP 적용

- [Fielding Dissertation Chapter 5](https://roy.gbiv.com/pubs/dissertation/rest_arch_style.htm) — §5.1의 REST 제약과 §5.1.5에서 일관된 인터페이스에 요구하는 조건.
- [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html) — HTTP 활용 수준을 리소스·메서드·하이퍼미디어로 나누는 기준과 REST의 관계.
- [WHATWG URL의 폼 디코딩](https://url.spec.whatwg.org/#urlencoded-parsing) · [Tomcat 11.0.27 쿼리 해석](https://github.com/apache/tomcat/blob/11.0.27/java/org/apache/tomcat/util/buf/UDecoder.java#L129-L147) · [Spring 7.1.0 경로 처리](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/http/server/DefaultPathContainer.java#L124-L129) — 쿼리의 `+` 처리와 경로 세그먼트의 퍼센트 디코딩.
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) — §9 메서드와 PUT 검증자, §10.2.2 상대 Location, §13 조건부 요청, §15 상태 코드와 인증 응답.

### 변경 전제조건과 저장 시점

- [RFC 6585 §3](https://www.rfc-editor.org/rfc/rfc6585.html#section-3) — 서버가 전제조건을 요구하는데 요청에 조건이 없을 때의 428 응답.
- [Spring Framework 7.1.0 ServletWebRequest](https://github.com/spring-projects/spring-framework/blob/v7.1.0/spring-web/src/main/java/org/springframework/web/context/request/ServletWebRequest.java) — `If-Match`와 `If-None-Match`의 비교와 응답 상태 선택.
- [Spring Framework 7.1.1 ServletWebRequest](https://github.com/spring-projects/spring-framework/blob/v7.1.1/spring-web/src/main/java/org/springframework/web/context/request/ServletWebRequest.java) — 서버가 전달한 현재 태그에 대한 `If-Match` 검사와 412 처리.
- [PostgreSQL 19 Read Committed](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-READ-COMMITTED) — 다른 갱신의 커밋을 기다린 뒤 새 행 버전으로 `WHERE` 조건을 다시 평가하는 과정.

### 부분 변경의 적용 단위

- [RFC 5789 §2](https://www.rfc-editor.org/rfc/rfc5789.html#section-2) — PATCH의 멱등성, 조건부 적용, 중간 상태 노출과 부분 반영을 막는 원자성 요구.
- [RFC 7396 §2](https://www.rfc-editor.org/rfc/rfc7396.html#section-2) — JSON Merge Patch의 null·배열·전체 대체 의미.
- [RFC 6902 §4–5](https://www.rfc-editor.org/rfc/rfc6902.html#section-4) — JSON Patch의 배열 끝 추가와 반복 적용, 연산 실패가 전체 문서에 미치는 영향.
