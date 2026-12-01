---
category: "Spring/데이터 접근 심화"
tags: ["spring", "spring-data", "rest", "hateoas", "jpa"]
updated: 2026-12-01
---

# Spring Data REST

## 핵심 정의
Spring Data REST는 지원되는 Spring Data 리포지토리를 HTTP 리소스로 노출한다. 예를 들어 `GET /members/1`은 내장 컨트롤러가 저장소에서 회원을 조회하고 응답 데이터와 링크를 HAL(Hypertext Application Language) 형식으로 반환하는 경로다.

어떤 엔드포인트가 열리는지는 저장소에 있는 CRUD·페이징 메서드와 노출 설정에 따른다. Spring Data 3.0부터 `PagingAndSortingRepository`만 상속하면 CRUD 메서드가 포함되지 않는다. 아래 JPA 예제는 `JpaRepository`를 사용한다.

## 동작 원리 / 구조

### 요청 처리 흐름
```mermaid
flowchart TD
    accTitle: 회원 1번 조회가 HAL 응답이 되는 경로
    accDescr: Spring Data REST의 내장 컨트롤러가 저장소를 통해 회원을 조회한다. 어셈블러가 조회 결과를 링크가 포함된 리소스로 만들고, HTTP 클라이언트는 그 표현을 받는다.
    A["GET /members/1"] --> B["Data REST의 핸들러 매핑"]
    B --> C["내장 리소스 컨트롤러"]
    C --> D["JPA 저장소에서 회원 조회"]
    D --> F["리소스 어셈블러가 링크 추가"]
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

회원의 `self.href`를 열면 위 도식의 단건 조회가 실행된다. 목록의 `search.href`를 열면 검색 결과 대신 `findByTeamId`를 호출할 URI 템플릿이 나온다.

### 검색 결과가 0건일 때

검색 템플릿의 `teamId`를 바꿔 요청한 결과다. `List<Member>`를 반환하는 메서드이므로 두 경우 모두 검색 자체는 성공했다.

| 검색 요청의 `teamId` | 상태 | 응답의 `_embedded.members` |
|---|---|---|
| 1 | 200 | Jin 한 건 |
| 77 | 200 | 빈 배열 `[]` |

직접 만든 컨트롤러에서는 [[Spring HATEOAS#빈 목록을 HAL로 표현하기|빈 목록의 HAL 모델]]을 어떻게 만들었는지에 따라 필드가 생략될 수 있다.

- 쿼리 메서드는 `/search` 하위 경로로 자동 노출되며, `@RestResource(exported = false)`로 개별 메서드나 리포지토리를 숨길 수 있다.
- 연관관계는 `_links`로 표현되고 별도 요청으로 지연 탐색한다(HAL의 하이퍼미디어 원칙).
- ALPS(Application-Level Profile Semantics) 메타데이터를 `/profile`(루트에서는 단일 링크, 리소스별로는 `/profile/{리포지토리명}`) 경로에서 제공해 클라이언트가 리소스 구조를 발견할 수 있다.

## 실무 관점
- **적합한 상황**: 내부 관리자 도구, 프로토타입, CRUD 위주의 백오피스처럼 API 설계 유연성보다 개발 속도가 중요한 경우에 유리하다. 짧은 시간에 CRUD 엔드포인트 뼈대를 갖추고 싶을 때 채택한다.
- **부적합한 상황**: 도메인 로직(검증, 트랜잭션 조합, 권한 세분화)이 복잡한 서비스 API에는 적합하지 않다. 엔티티 구조가 API 스펙에 그대로 노출되므로 엔티티 변경이 곧 API 스펙 변경이 되어 버전 관리와 하위 호환성 유지가 어렵다. 실무에서는 이런 이유로 공개 API나 도메인 복잡도가 높은 서비스에는 잘 채택하지 않고, 직접 `@RestController` + 서비스 계층을 작성하는 방식을 선호한다.
- **보안**: 리포지토리·메서드 노출 설정과 실제 인증·인가를 별도로 설계한다. 공개할 저장소만 명시적으로 내보내는 정책을 검토하고, URL·메서드·행/필드별 권한을 검증한다. exported=false는 해당 REST 노출을 막는 설정이지 다른 코드 경로의 인가를 대체하지 않는다.
- **이벤트 훅** — 저장·삭제 전후에 처리할 작업은 `@RepositoryEventHandler`에 모을 수 있다. 예를 들어 기존 리소스 저장 전에는 `@HandleBeforeSave`, 새 리소스 생성 뒤에는 `@HandleAfterCreate`가 대응한다. 같은 요청의 전후 단계에 훅을 여러 개 두면 실행 순서와 실패 시점을 각 핸들러에서 추적해야 한다.
- **프로젝션과 Excerpt**: excerpt는 목록·연관 리소스의 기본 표현에 적용되며 개별 리소스에는 자동 적용되지 않는다. 프로젝션은 @JsonIgnore로 숨긴 필드도 getter로 다시 노출할 수 있어 보안 allowlist로 간주하면 안 된다. 연관 필드를 펼치면 N+1도 발생할 수 있다.
- **클라이언트 계약**: 링크를 따라 리소스를 발견하는지, 고정 URL과 필드만 사용하는지 합의한다. 생성 API를 쓰더라도 페이지·정렬·표현 형식과 변경 호환성을 계약으로 테스트한다.
### 같은 회원을 두 사람이 수정하면 어떻게 될까?

JPA 엔티티에 `@Version`이 있으면 Spring Data REST는 해당 값을 HTTP 응답의 `ETag`로 보낸다. 두 클라이언트가 모두 회원 1의 이름 `Jin`과 ETag `"0"`을 읽었다고 하자. 아래는 Data REST 5.1.1·5.2.0에서 응답 본문을 요청하지 않고 `application/merge-patch+json`으로 이름을 바꾼 예다.

| 이어서 보낸 PATCH | 응답 | 다음 GET의 이름·ETag |
|---|---|---|
| A가 `If-Match: "0"`으로 이름 A 저장 | 204 | A · `"1"` |
| B가 예전 `If-Match: "0"`으로 이름 B 저장 | 412 | A · `"1"` |
| B가 조건 헤더 없이 이름 C 저장 | 204 | C · `"2"` |

DB의 버전 검사는 동시에 진행 중인 저장 충돌을 감지한다. 하지만 마지막 요청처럼 앞선 저장이 끝난 뒤 새 요청이 현재 행을 읽으면 예전 화면에서 보낸 수정도 적용될 수 있다. **사용자가 본 버전**을 기준으로 충돌을 막으려면 앞선 GET의 ETag 하나를 보내도록 하고, 헤더 누락도 서버에서 처리한다. 412를 받으면 현재 값을 다시 읽고 어떤 변경을 유지할지 판단한다.

5.1.1의 인자 리졸버는 `If-Match`를 단일 문자열로 읽는다. HTTP 표준에서 허용하는 태그 목록·와일드카드 조건은 [[HTTP 메서드와 상태 코드#조건부 조회와 조건부 쓰기는 결과가 다르다]]에서 다룬다.

## 심화 Q&A

### Q. Spring Data REST와 일반 `@RestController` + `@Service` 계층 구조 중 어떤 기준으로 선택하는가?
단순 관리 CRUD에서 리포지토리 연산을 API에 가깝게 노출하려면 Spring Data REST가 편하다. 여러 리포지토리를 조합하거나 트랜잭션 경계를 명시해야 하면 일반 MVC 컨트롤러와 서비스에 그 규칙을 둔다. 실무에서는 두 방식을 혼합해, 내부 관리 도구는 Spring Data REST로, 외부 공개 API는 커스텀 컨트롤러로 분리하는 경우가 많다.

### Q. 엔티티 필드를 변경했더니 API 응답 구조가 바로 바뀌어 버리는 문제는 어떻게 완화하는가?
엔티티와 API 계약의 결합을 줄이려면 RepresentationModelProcessor 등으로 표현을 가공할 수 있지만, 프로젝션만 추가해 모든 엔드포인트의 노출 필드가 고정되지는 않는다. 목록·단건·검색·연관관계·프로젝션별 응답을 함께 확인한다. 독립된 계약과 복잡한 쓰기 규칙이 필요하면 DTO 기반 컨트롤러와 서비스 경계가 더 명확하다.

### Q. `findByTeamId` 같은 파생 쿼리 메서드가 `/search` 경로로 노출될 때 발생할 수 있는 성능 문제는?
회원 목록을 만들 때 회원마다 팀 이름을 읽는 투영을 생각해 보자. 서로 다른 팀이 지연 로딩되고 캐시·배치 로딩이 없으면 목록 조회 뒤에 팀별 SELECT가 추가될 수 있다. 먼저 응답 생성까지 실행한 SQL을 센다. 팀이 항상 필요한 검색에는 `@EntityGraph`를 지정하고, 이름만 필요한 응답에는 필요한 필드를 쿼리로 직접 가져오는 투영을 검토한다. [[N+1 문제]]

### Q. PATCH와 PUT 요청 처리 방식의 차이는 무엇이며 부분 수정에서 무엇을 검증해야 하는가?
PUT은 리소스 교체, PATCH는 부분 변경을 표현한다. PATCH에서도 Content-Type에 따른 JSON Patch 연산과 merge patch의 null·배열 의미를 구분해야 한다. 부분 변경이 권한·필수값·도메인 불변식 검증을 생략하게 해주지는 않는다. 동시 수정 충돌은 버전/ETag와 If-Match 등으로 별도 제어한다.

### Q. 클라이언트가 HAL 링크를 활용하지 않아도 Spring Data REST의 이점이 있는가?
페이징·정렬·검색 API를 자동 제공하는 이점은 남는다. 다만 HAL 링크를 제거하는 것만으로 일반 DTO API 계약이 되지는 않는다. 클라이언트가 요구하는 응답 형식과 도메인 로직이 자동 노출 모델에 맞는지 비교한다.

### Q. 이벤트 핸들러(`@HandleBeforeSave` 등)에서 예외를 던지면 트랜잭션과 HTTP 응답은 어떻게 처리되는가?
내장 컨트롤러는 BeforeSave/Create → 저장소 `save()` → AfterSave/Create 순서로 동기 처리한다. Before 리스너의 예외는 저장 호출을 막는다. 저장소 메서드가 트랜잭션을 열고 그 안에서 커밋했다면 After 리스너의 예외는 이미 확정된 변경을 되돌리지 못한다. 바깥 트랜잭션이 있으면 After도 그 안에서 실행될 수 있다.

HTTP 상태는 예외 매핑에 따르며 매핑되지 않은 예외는 5xx가 될 수 있다. 함께 성공해야 할 검증과 저장은 서비스 트랜잭션에 둔다. 커밋 이후 외부 전송의 내구성은 아웃박스 같은 별도 경계에서 다룬다.

## 관련 개념
- [N+1 문제](../데이터%20접근과%20트랜잭션/N+1%20문제.md)
- [QueryDSL과 동적 쿼리](QueryDSL과%20동적%20쿼리.md)
- [Bean Validation](../Spring%20MVC/Bean%20Validation.md)
- [페이징 최적화](../../데이터베이스/쿼리%20성능%20최적화/페이징%20최적화.md)

## 참고 자료

Spring Data REST 5.1.1·5.2.0의 단일 ETag 수정과 Spring Data Commons 3.0 이후의 리포지토리 인터페이스를 다룬다.

- [Repository Resources](https://docs.spring.io/spring-data/rest/reference/repository-resources.html) — CRUD와 PUT/PATCH 리소스.
- [리포지토리 정의](https://docs.spring.io/spring-data/commons/reference/repositories/definition.html) — sorting 인터페이스와 CRUD의 분리.
- [Projections and Excerpts](https://docs.spring.io/spring-data/rest/reference/projections-excerpts.html) — excerpt 범위와 숨김 데이터 노출.
- [Security](https://docs.spring.io/spring-data/rest/reference/security.html) — 메서드 인가.
- [RepositoryEntityController 소스](https://raw.githubusercontent.com/spring-projects/spring-data-rest/main/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/RepositoryEntityController.java) — 저장 전후 이벤트 발행 순서.
- [Conditional Operations — Data REST 5.1.1](https://github.com/spring-projects/spring-data-rest/blob/5.1.1/src/main/antora/modules/ROOT/pages/etags-and-other-conditionals.adoc) · [5.2.0](https://github.com/spring-projects/spring-data-rest/blob/5.2.0/src/main/antora/modules/ROOT/pages/etags-and-other-conditionals.adoc) — 버전 기반 ETag와 조건부 수정.
- [ETag 5.1.1 소스](https://raw.githubusercontent.com/spring-projects/spring-data-rest/5.1.1/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/support/ETag.java) — NO_ETAG와 버전 비교 조건.
- [ETagArgumentResolver 5.1.1 소스](https://github.com/spring-projects/spring-data-rest/blob/5.1.1/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc/support/ETagArgumentResolver.java) — 단일 If-Match 필드값 추출.
