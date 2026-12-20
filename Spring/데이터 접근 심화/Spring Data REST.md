---
category: "Spring/데이터 접근 심화"
tags: ["spring", "spring-data", "rest", "hateoas", "jpa"]
updated: 2026-12-20
---

# Spring Data REST

## 핵심 정의
Spring Data REST는 지원되는 Spring Data 리포지토리를 HTTP 리소스로 노출한다. 예를 들어 `GET /members/1`은 내장 컨트롤러가 저장소에서 회원을 조회하고 응답 데이터와 링크를 HAL(Hypertext Application Language) 형식으로 반환하는 경로다.

어떤 엔드포인트가 열리는지는 저장소에 있는 CRUD·페이징 메서드와 노출 설정에 따른다. Spring Data 3.0부터 `PagingAndSortingRepository`만 상속하면 CRUD 메서드가 포함되지 않는다. 아래 JPA 예제는 `JpaRepository`를 사용한다. 회원 목록은 페이지 단위로 조회할 수 있다. [[#검색 URL에 `size=1`을 넣어도 두 명이 오는 이유|팀 검색에도 페이지 크기가 적용될까?]] 검색 메서드가 받는 인자에 달려 있다.

## 동작 원리 / 구조

### 요청 처리 흐름
```mermaid
---
config:
  flowchart:
    rankSpacing: 20
---
flowchart TD
    accTitle: 회원 1번 조회가 HAL 응답이 되는 경로
    accDescr: Spring Data REST의 내장 컨트롤러가 저장소를 통해 회원을 조회한다. 어셈블러가 조회 결과를 링크가 포함된 리소스로 만들고, HTTP 클라이언트는 그 표현을 받는다.
    A["GET /members/1"] --> B["Data REST 핸들러 매핑"]
    B --> C["내장 리소스 컨트롤러"]
    C --> D["JPA 저장소에서 회원 조회"]
    D --> F["어셈블러가 링크 추가"]
    F --> G["HAL 응답<br/>회원과 _links"]
```

`DispatcherServlet`이 전달한 요청은 Spring Data REST의 내장 컨트롤러(`RepositoryEntityController` 등)가 받아 리포지토리에 위임한다. `@RepositoryRestResource`, `@RestResource`, `RepositoryRestConfigurer`로 노출 여부, 경로, 페이지 설정을 바꿀 수 있다.

### 자동 생성되는 리소스 예시
```java
public interface MemberRepository extends JpaRepository<Member, Long> {
    List<Member> findByTeamId(@Param("teamId") Long teamId);
}
```
Spring Data REST 5.2.0과 H2에서 `teamId=1`인 회원 Jin 한 명을 저장했다. `Accept: application/hal+json`으로 `GET /members`를 호출한 응답에서 회원과 탐색 경로를 발췌하면 다음과 같다. 절대 URL은 경로만 표시했다.

```json
{
  "_embedded": {
    "members": [
      {
        "name": "Jin",
        "teamId": 1,
        "_links": { "self": { "href": "/members/1" } }
      }
    ]
  },
  "_links": {
    "self": { "href": "/members?page=0&size=20" },
    "search": { "href": "/members/search" },
    "profile": { "href": "/profile/members" }
  },
  "page": {
    "size": 20, "totalElements": 1,
    "totalPages": 1, "number": 0
  }
}
```

회원의 `self.href`인 `/members/1`을 열면 [[#요청 처리 흐름|회원 한 건의 HAL 조회 경로]]를 거친다. 목록의 `search.href`인 `/members/search`에는 `findByTeamId`를 호출할 URI 템플릿이 있다.

### 검색 결과가 0건일 때

Spring Data REST 5.2.1과 H2 2.5.252에서 같은 회원을 저장했다. `GET /members/search`가 알려 준 템플릿은 `/members/search/findByTeamId{?teamId}`다. `GET /members/search/findByTeamId?teamId=1`을 보낸 뒤 팀 번호만 77로 바꿨다.

| 검색 요청의 `teamId` | 상태 | 응답의 `_embedded.members` |
|---|---|---|
| 1 | 200 | Jin 한 건 |
| 77 | 200 | 빈 배열 `[]` |

77팀에 속한 회원은 없지만 `findByTeamId`는 `List<Member>`를 반환하므로 빈 목록도 정상 결과다. 반대로 존재하지 않는 **회원 77 한 명**을 요청한 `GET /members/77`은 404였다. 직접 만든 컨트롤러는 [[Spring HATEOAS#빈 목록을 HAL로 표현하기|빈 목록의 HAL 모델]]에 따라 배열 필드 자체가 생략될 수 있다.

- 공개한 쿼리 메서드는 `/search` 아래에서 찾는다. 검색 하나를 숨길 때는 메서드에 `@RestResource(exported = false)`를, 저장소 전체를 숨길 때는 인터페이스에 `@RepositoryRestResource(exported = false)`를 붙인다.
- 연관관계는 `_links`로 표현되고 별도 요청으로 지연 탐색한다(HAL의 하이퍼미디어 원칙).
- ALPS(Application-Level Profile Semantics) 메타데이터를 `/profile`(루트에서는 단일 링크, 리소스별로는 `/profile/{리포지토리명}`) 경로에서 제공해 클라이언트가 리소스 구조를 발견할 수 있다.

### 검색 URL에 `size=1`을 넣어도 두 명이 오는 이유

1팀에 두 번째 회원 Mina를 추가했다. `/members` 목록은 페이지를 지원하지만 앞의 `findByTeamId`는 팀 번호만 받는다. 같은 `MemberRepository`에 `Pageable`을 인자로 받는 메서드를 추가해 비교했다. `Page`와 `Pageable`은 `org.springframework.data.domain` 패키지에 있다.

```java
Page<Member> findPageByTeamId(
        @Param("teamId") Long teamId, Pageable pageable);
```

Data REST 5.2.1에서 두 검색 경로에 같은 `?teamId=1&page=0&size=1&sort=id,asc`를 보냈다.

- `findByTeamId`의 링크 템플릿은 `{?teamId}`로 끝난다. 응답에는 Jin과 Mina가 모두 있었고 `page`는 없었다.
- `findPageByTeamId`의 템플릿은 `{?teamId,page,size,sort*}`로 끝난다. 첫 페이지에는 Jin만 있고 `page.totalElements`는 2다. `_links.next.href`의 주소를 조회하면 Mina가 나온다.

## 실무 관점
- **저장소와 API의 변경 범위** — 회원의 `teamId`를 연관관계로 바꾸더라도 기존 클라이언트가 숫자 필드를 계속 읽어야 한다면 목록·단건·검색 응답을 함께 검사한다. 저장소와 별도로 응답 형식을 유지하려면 DTO를 반환하는 컨트롤러도 검토한다.
- **공개 범위와 인가** — [[#검색 링크가 보이면 호출 권한도 있을까?|검색 링크가 보이는지와 호출 결과]]를 나눠 검사한다. 허용된 요청도 사용자에게 보여 줄 행과 필드만 반환하는지 확인한다.
- **저장 이벤트** — `@RepositoryEventHandler` 빈에서 기존 회원 저장 전에는 `@HandleBeforeSave`, 새 회원 생성 뒤에는 `@HandleAfterCreate`로 작업을 등록한다. Data REST 5.2.1에서는 핸들러 메서드의 첫 인자 타입으로 대상 엔티티를 정한다. [[#Q. 저장 이벤트에서 500이 나면 이름 변경도 취소될까?|저장 전후 예외]]는 같은 HTTP 응답이어도 DB 결과가 다를 수 있다.
- **응답 필드** — 기본 프로젝션(excerpt)은 목록·연관 리소스에 적용된다. 개별 리소스에는 자동으로 적용되지 않는다. 프로젝션의 getter가 `@JsonIgnore`로 숨긴 값까지 노출할 수 있다. 연관 필드를 펼칠 때는 추가 조회 횟수도 확인한다.
- **클라이언트 계약** — 링크를 따라 리소스를 발견하는지, 고정 URL과 필드만 사용하는지 합의한다. 생성 API를 쓰더라도 페이지·정렬·표현 형식과 변경 호환성을 계약으로 테스트한다.

### 검색 링크가 보이면 호출 권한도 있을까?

앞의 두 검색 메서드에 서로 다른 권한을 적용했다. Spring Data REST 5.2.1과 Spring Security 7.2.1에서 `@EnableMethodSecurity`를 켜고 URL에서는 로그인 여부만 확인했다. 기존 `MemberRepository`에 `@PreAuthorize`를 두 곳 추가했다. 페이지 검색에는 별도 규칙을 두지 않았다.

- 인터페이스 선언 위에 `@PreAuthorize("hasAuthority('member.read')")`
- `findByTeamId` 선언 위에 `@PreAuthorize("hasAuthority('team.read')")`

표의 세 사용자는 모두 `GET /members/search`에서 두 링크를 봤다. MockMvc로 각 링크에 앞과 같은 1팀 검색 조건과 `size=1`을 넣었다.

| 사용자 권한 | 일반 검색 | 페이지 검색 |
|---|---|---|
| `member.read`만 | 403 | 200 · Jin |
| `team.read`만 | 200 · Jin, Mina | 403 |
| 둘 다 | 200 · Jin, Mina | 200 · Jin |

일반 검색에서는 메서드의 규칙이 인터페이스 규칙을 덮어쓴다. 두 권한이 모두 필요하다면 메서드의 한 표현식에서 두 조건을 `and`로 연결한다. 이렇게 바꾸면 첫 두 사용자는 일반 검색에서 모두 403을 받는다.

처음 설정으로 돌아가 일반 검색에만 `@RestResource(exported = false)`를 붙였다. 이제 `team.read` 사용자도 링크를 볼 수 없고 기존 URL은 404를 반환한다. 같은 사용자로 Spring이 주입한 저장소의 `findByTeamId(1L)`을 직접 호출하면 두 명이 나온다. REST 경로를 숨긴 뒤에도 [[Method Security와 CSRF 방어#Q. URL 인가를 통과해도 서비스에서 거부될까?|프록시를 통한 메서드 호출]]에는 인가 규칙이 적용된다.

### 같은 회원을 두 사람이 수정하면 어떻게 될까?

JPA 엔티티에 `@Version`이 있으면 Spring Data REST는 해당 값을 HTTP 응답의 `ETag`로 보낸다. 두 클라이언트가 모두 회원 1의 이름 `Jin`과 ETag `"0"`을 읽었다고 하자. 아래는 Data REST 5.1.1·5.2.0에서 `Accept`를 생략하고 `application/merge-patch+json`으로 이름을 바꾼 예다.

| 이어서 보낸 PATCH | 응답 | 다음 GET의 이름·ETag |
|---|---|---|
| A가 `If-Match: "0"`으로 이름 A 저장 | 204 | A · `"1"` |
| B가 예전 `If-Match: "0"`으로 이름 B 저장 | 412 | A · `"1"` |
| B가 조건 헤더 없이 이름 C 저장 | 204 | C · `"2"` |

표의 마지막 요청에서 B의 화면은 여전히 버전 0이지만 서버가 다시 읽은 버전은 1이다. [[JPA 낙관적 락과 비관적 락#Q. 사용자가 수량을 편집하는 동안에도 DB 잠금을 유지할까?|재고 변경 시 UPDATE가 검사한 버전]]처럼 새로 읽은 행을 기준으로는 충돌이 없다. **사용자가 본 버전**을 기준으로 충돌을 막으려면 앞선 GET의 ETag를 보내도록 하고, 헤더 누락도 서버에서 처리한다. 412를 받으면 현재 값을 다시 읽고 어떤 변경을 유지할지 판단한다.

#### 수정에 성공했는데 왜 본문이 없을까?

회원 1을 매번 `Jin`과 ETag `"0"`으로 초기화하고 첫 PATCH의 `Accept`만 바꿨다. 기본 설정에서 생략하면 204와 빈 본문, `Accept: application/hal+json`을 보내면 200과 수정된 회원의 HAL 본문을 받았다. 두 응답의 ETag는 모두 `"1"`이고 다음 GET에서도 이름 `A`와 ETag `"1"`이 확인됐다.

5.1.1의 인자 리졸버는 `If-Match`를 단일 문자열로 읽는다. HTTP 표준에서 허용하는 태그 목록·와일드카드 조건은 [[HTTP 메서드와 상태 코드#조건부 조회와 조건부 쓰기는 결과가 다르다]]에서 다룬다.

## 심화 Q&A

### Q. 회원의 팀 이동 API를 별도 서비스로 빼는 기준은?
팀 변경과 승인 내역 저장을 함께 커밋해야 하면 두 작업을 하나의 서비스 메서드로 묶는다. 여러 리포지토리의 작업을 조합할 때도 일반 MVC 컨트롤러에서 서비스를 호출하면 트랜잭션 경계가 드러난다. 회원 목록 조회와 이름 수정처럼 저장소 연산을 그대로 제공해도 되는 관리 API에는 Spring Data REST가 편하다.

### Q. 엔티티 필드를 바꿔도 기존 응답을 유지하려면?
한 가지 응답만 조정하려면 `RepresentationModelProcessor`로 표현을 가공할 수 있다. `teamId`를 연관관계로 바꾼다면 기존 숫자 필드가 목록·단건·검색·연관관계·프로젝션 응답 중 어디에 남아야 하는지 각각 검사한다. 응답과 쓰기 규칙이 엔티티와 독립적으로 바뀐다면 별도 DTO와 컨트롤러를 둔다.

### Q. 팀 검색이 느리면 무엇부터 확인할까?
[[#검색 URL에 `size=1`을 넣어도 두 명이 오는 이유|검색이 반환하는 회원 수]]와 응답을 다 만들 때까지 실행한 SQL 수를 본다. 회원 수가 많아도 모두 같은 팀이라면 한 영속성 컨텍스트에서 팀을 한 번만 조회할 수 있다. 서로 다른 여러 팀의 이름을 지연 로딩하면 캐시·배치 로딩이 없을 때 팀별 SELECT가 늘어난다. [[N+1 문제|추가 조회]]가 보이면 `@EntityGraph`나 필요한 열만 조회하는 DTO를 검토한다.

### Q. 이름만 보내면 `teamId`는 그대로 남을까?
이 예에서는 Merge Patch로 이름만 보내면 팀 번호가 유지된다. Spring Data REST 5.2.1과 H2 2.5.252에서 회원 1을 매번 이름 `Jin`, 팀 번호 1, 버전 0으로 초기화했다. `teamId`는 null을 허용하는 `Long` 속성이다.

`If-Match: "0"`과 `Accept: application/hal+json`을 보냈다. PATCH의 미디어 타입은 `application/merge-patch+json`, PUT은 `application/json`이다. 세 번 모두 200과 ETag `"1"`을 받았다.

| 요청 | 보낸 필드 | 저장된 팀 번호 |
|---|---|---|
| PATCH | 이름만 `Mina` | 1 |
| PATCH | 이름과 `teamId: null` | `null` |
| PUT | 이름만 `Mina` | `null` |

PUT은 리소스 상태를 교체한다. PATCH는 [[RESTful API 설계 원칙#PATCH의 누락·null·배열 의미|어떤 형식으로 변경을 표현했는지]]부터 본다. JSON Patch로 [[HTTP 메서드와 상태 코드#Q. PATCH가 멱등하지 않을 수 있다고 했는데, 언제 멱등하고 언제 아닌가?|배열 끝에 추가하는 연산]]을 반복하면 같은 항목이 두 번 들어갈 수 있다. 요청자가 해당 필드를 바꿀 수 있는지, 변경 후에도 회원이 제약을 만족하는지 확인한다.

### Q. 클라이언트가 HAL 링크를 따라가지 않아도 쓸 만할까?
페이징·정렬·검색 API를 자동 제공하는 이점은 남는다. 다만 HAL 링크를 제거하는 것만으로 일반 DTO API 계약이 되지는 않는다. 클라이언트가 요구하는 응답 형식과 도메인 로직이 자동 노출 모델에 맞는지 비교한다.

### Q. 저장 이벤트에서 500이 나면 이름 변경도 취소될까?
저장소가 이미 커밋한 뒤라면 이름은 바뀐 채로 남는다. 바로 앞의 이름만 바꾸는 PATCH를 사용했다. 내장 컨트롤러의 바깥에 트랜잭션을 두지 않고 Spring Data JPA 4.2.1의 `save()`가 트랜잭션을 열고 커밋하도록 했다.

저장 전 또는 후의 동기 핸들러에서 `IllegalStateException`을 던졌다. 둘 다 첫 응답은 500이었다. GET으로 이름과 ETag를 확인한 뒤, 예외를 끄고 **같은 `If-Match`로** 다시 요청했다.

| 실패한 핸들러 | 첫 실패 직후 GET | 재요청 |
|---|---|---|
| `@HandleBeforeSave` | Jin · `"0"` | 200 |
| `@HandleAfterSave` | Mina · `"1"` | 412 |

저장 전 실패는 `save()`에 도달하지 않았다. 저장 후 실패는 첫 요청에서 이미 버전이 올라가 재요청이 조건 검사에서 멈췄다. 이 412 요청에서는 저장 전후 핸들러가 모두 실행되지 않았다.

예외 매핑이나 바깥 트랜잭션을 추가하면 결과가 달라질 수 있다. 함께 성공해야 할 검증과 저장은 서비스 트랜잭션에 둔다. 외부 전송을 나중에도 재개해야 한다면 [[트랜잭셔널 아웃박스|발행할 이벤트를 같은 트랜잭션에 기록하는 방식]]을 검토한다.

## 관련 개념
- [N+1 문제](../데이터%20접근과%20트랜잭션/N+1%20문제.md)
- [QueryDSL과 동적 쿼리](QueryDSL과%20동적%20쿼리.md)
- [Method Security와 CSRF 방어](../Spring%20Security/Method%20Security와%20CSRF%20방어.md) — 검색 링크를 연 사용자가 URL 검사를 통과한 뒤에도 메서드 호출에서 거부되는 조건을 확인한다.
- [페이징 최적화](../../데이터베이스/쿼리%20성능%20최적화/페이징%20최적화.md)

## 참고 자료

리포지토리 인터페이스는 Spring Data Commons 3.0 이후, 단일 ETag를 사용한 수정은 Spring Data REST 5.1.1·5.2.0·5.2.1을 다룬다. 검색 권한 예제에는 Boot 4.2.1과 Security 7.2.1을 썼다.

### 리소스·검색과 노출 범위

- [Repository Resources](https://docs.spring.io/spring-data/rest/reference/repository-resources.html) — CRUD와 PUT/PATCH 리소스.
- [Data REST 5.2.1 검색 컨트롤러](https://github.com/spring-projects/spring-data-rest/blob/5.2.1/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/RepositorySearchController.java#L309-L354) · [Data Commons 4.2.1 ReflectionRepositoryInvoker](https://raw.githubusercontent.com/spring-projects/spring-data-commons/4.2.1/src/main/java/org/springframework/data/repository/support/ReflectionRepositoryInvoker.java) — 경로에 대응하는 검색 메서드 조회와 `Pageable`을 전달하는 조건.
- [리포지토리 정의](https://docs.spring.io/spring-data/commons/reference/repositories/definition.html) — sorting 인터페이스와 CRUD의 분리.
- [Projections and Excerpts](https://docs.spring.io/spring-data/rest/reference/projections-excerpts.html) — excerpt 범위와 숨김 데이터 노출.
- [Data REST 검색 경로 설정](https://docs.spring.io/spring-data/rest/reference/customizing/configuring-the-rest-url-path.html) · [저장소 보안](https://docs.spring.io/spring-data/rest/reference/security.html) — 저장소·검색 메서드의 공개 범위와 같은 인가 애노테이션의 메서드 설정 우선순위.

### 수정 조건과 응답 처리

- [Conditional Operations — Data REST 5.1.1](https://github.com/spring-projects/spring-data-rest/blob/5.1.1/src/main/antora/modules/ROOT/pages/etags-and-other-conditionals.adoc) · [5.2.0](https://github.com/spring-projects/spring-data-rest/blob/5.2.0/src/main/antora/modules/ROOT/pages/etags-and-other-conditionals.adoc) — 버전 기반 ETag와 조건부 수정.
- [ETag 5.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-data-rest/5.1.1/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/support/ETag.java) — NO_ETAG와 버전 비교 조건.
- [ETagArgumentResolver 5.1.1 소스](https://github.com/spring-projects/spring-data-rest/blob/5.1.1/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/support/ETagArgumentResolver.java) — 단일 If-Match 필드값 추출.
- [RepositoryEntityController 소스](https://raw.githubusercontent.com/spring-projects/spring-data-rest/5.2.1/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/RepositoryEntityController.java) — ETag를 확인하고 저장 전후 이벤트를 발행하는 순서.
- [RepositoryEventHandler 5.2.1](https://github.com/spring-projects/spring-data-rest/blob/5.2.1/spring-data-rest-core/src/main/java/org/springframework/data/rest/core/annotation/RepositoryEventHandler.java) · [Spring Data REST 이벤트](https://docs.spring.io/spring-data/rest/reference/events.html) · [Spring Data JPA 트랜잭션](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) — 핸들러의 첫 인자와 저장소 메서드가 참여하는 트랜잭션.
- [수정 응답 본문 설정 — Data REST 5.2.0](https://github.com/spring-projects/spring-data-rest/blob/5.2.0/spring-data-rest-core/src/main/java/org/springframework/data/rest/core/config/RepositoryRestConfiguration.java#L359-L377) — 기본값에서 `Accept`를 읽는 조건.
