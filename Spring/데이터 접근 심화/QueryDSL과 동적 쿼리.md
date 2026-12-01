---
category: "Spring/데이터 접근 심화"
tags: ["spring", "jpa", "querydsl", "동적쿼리"]
updated: 2026-12-01
---

# QueryDSL과 동적 쿼리

## 핵심 정의
Querydsl은 Java에서 타입 안전(type-safe)한 쿼리를 작성하는 도구다. 빌드 중 애노테이션 프로세서가 엔티티에서 `QMember` 같은 Q타입을 생성하고, 조회 코드는 그 필드로 조건을 조립한다. 엔티티 속성의 이름이 바뀌면 이전 필드를 쓰는 곳이 컴파일 오류로 드러난다.

Spring Data JPA 4.1.1 공식 문서는 원본 `com.querydsl`과 OpenFeign 포크 `io.github.openfeign.querydsl` 설정을 함께 다루며 포크 연동을 best-effort 범위로 지원한다. 배포판을 고를 때는 groupId와 Jakarta 대응 classifier, Java와 JPA 호환 버전을 함께 확인한다.

## 동작 원리 / 구조

### Q타입 생성 과정
```mermaid
flowchart TD
    accTitle: Q타입을 생성하는 빌드와 조회하는 실행 시점
    accDescr: 빌드할 때 애노테이션 프로세서가 엔티티로부터 Q타입을 생성한다. 요청이 들어올 때는 이미 생성한 Q타입을 사용해 조건을 조립하고 Hibernate가 SQL을 실행한다.
    subgraph Build["빌드 시점"]
        A["@Entity 클래스"] --> B["annotationProcessor<br/>querydsl-apt"]
        B --> C["QMember·QTeam 생성 및 컴파일"]
    end
    subgraph Runtime["요청 실행 시점"]
        D["JPAQueryFactory<br/>입력에 맞는 조건 조립"] --> E["JPQL"]
        E --> F["Hibernate가 SQL로 변환 및 실행"]
    end
    C -->|생성된 타입을 코드에서 참조| D
```

OpenFeign 포크의 Gradle 설정 예다. JPA 라이브러리와 애노테이션 프로세서의 배포 버전을 각각 확인한다.

```gradle
dependencies {
    implementation "io.github.openfeign.querydsl:querydsl-jpa:7.8.2"
    annotationProcessor "io.github.openfeign.querydsl:querydsl-apt:7.8:jpa"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api:3.0.0"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api:3.2.0"
}
```

`querydsl-jpa:7.8.2`와 함께 배포된 POM은 APT 기준 버전으로 `7.8`을 사용한다. JDK 25에서 이 조합으로 `Member`의 `QMember`를 생성하고 쿼리 코드를 컴파일할 수 있다. 프로젝트에 별도 버전 관리가 있다면 프로세서 구성에도 필요한 Jakarta API가 해석되는지 확인한다.

### 동적 쿼리 조합 - BooleanExpression과 null 반환
```java
public List<Member> search(String name, Integer minAge) {
    return queryFactory
        .selectFrom(member)
        .where(
            nameEq(name),
            ageGoe(minAge)
        )
        .fetch();
}

private BooleanExpression nameEq(String name) {
    return StringUtils.hasText(name) ? member.name.eq(name) : null;
}

private BooleanExpression ageGoe(Integer age) {
    return age != null ? member.age.goe(age) : null;
}
```
`where()`는 `null` 조건을 생략한다. 회원 1번은 Mina(22세), 2번은 Mina(17세), 3번은 Jin(25세)이라고 하자. 위 코드를 실행하면 입력에 따라 적용되는 조건과 결과 집합이 달라진다.

| 이름 / 최소 나이 | 적용된 조건 | 결과 ID |
|---|---|---|
| `Mina` / `20` | 이름과 나이 | 1 |
| 공백 / `20` | 나이 | 1, 3 |
| 공백 / `null` | 조건 없음 | 1, 2, 3 |

두 선택 조건이 비어 있는 마지막 입력에서는 세 행을 모두 읽는다. 서비스의 검색 범위와 반환 건수 한도는 별도로 정한다. `BooleanExpression`으로 작성한 조건은 다른 쿼리와 조합할 수 있고, 타입이 달라지면 컴파일러에서 확인할 수 있다.

### Querydsl-JPA와 Spring Data 리포지토리 결합
QuerydslPredicateExecutor로 기본 Predicate 조회를 사용하거나 사용자 정의 리포지토리 fragment와 JPAQueryFactory를 결합한다. 조인·DTO·별도 count를 명시할 때는 후자가 제어 범위를 드러낸다. QuerydslRepositorySupport는 Spring Data API지만 Querydsl4RepositorySupport라는 이름은 별도 사용자 유틸리티일 수 있으므로 공식 클래스로 가정하지 않는다.

## 실무 관점
- **선택 조건과 필수 범위 분리**: 검색어가 없을 때 조건을 생략하는 패턴을 테넌트·소유자 조건에 그대로 쓰지 않는다. 원본 Querydsl JPA 5.1.0에서 `where((Predicate) null, new BooleanBuilder())`만 남은 삭제 쿼리는 조건 없는 전체 삭제가 된다. 인증 정보에서 얻은 필수 범위가 없으면 쿼리 실행 전에 거부하고, 선택 조건이 모두 비어도 필수 조건은 유지한다. 수정·삭제 테스트에는 다른 테넌트의 행이 그대로 남는지 포함한다.
- **언제 쓰는가**: 가변 검색 조건과 재사용할 조건 표현식이 많을 때 검토한다. 조건 개수만으로 도입을 결정하지 않는다. 단순 CRUD나 고정 쿼리는 파생 메서드와 @Query로 충분할 수 있다.
- **Specification과의 비교**: JPA Criteria의 정적 메타모델을 사용하면 Specification도 타입 안전하게 작성할 수 있다. 문자열 get("name") 사용 여부와 DSL 가독성, 생성 코드·의존성 관리 비용을 비교한다.
- **Query by Example** — 이름이 Jin인 회원을 찾으려고 probe의 이름만 채웠다고 하자. `int points`는 초기값 0을 가지므로 검색 조건에 남는다. Spring Data JPA 4.2.0과 H2에 Jin(8점), Min(0점), Ara(5점)을 넣고 조회했다.

  | 매처 | 실제 조건 | 반환한 이름 |
  |---|---|---|
  | `matchingAll()` | 이름 Jin **그리고** 0점 | 없음 |
  | `matchingAny()` | 이름 Jin **또는** 0점 | Jin, Min |
  | 점수 경로 제외 | 이름 Jin | Jin |

  마지막 행은 `withIgnorePaths("points")`를 추가한 결과다. 생략이 필요한 값은 nullable 래퍼 타입으로 표현할 수도 있다. 4.1.1·4.2.0에서 null은 기본적으로 무시되며 `withIncludeNullValues()`는 단일 속성에 `IS NULL` 조건을 만들 수 있다. 이때 생성 전 ID 같은 경로는 따로 제외한다. 채워 둔 List·Map의 원소 조건과 임의의 중첩 조합에는 별도 쿼리가 필요하다.
- **DTO 프로젝션**: `Projections.constructor()`, `Projections.fields()`, `@QueryProjection`(생성자에 애노테이션을 붙여 Q타입을 생성) 세 가지 방식이 있다. `@QueryProjection`은 컴파일 타임에 생성자 시그니처를 검증하지만 DTO가 QueryDSL에 의존하게 되는 트레이드오프가 있어, 계층 분리를 중시하는 프로젝트는 `Projections.constructor()`를 더 선호하기도 한다.
- **페이지의 전체 건수** — 원본 Querydsl의 `fetchCount()`와 `fetchResults()`는 deprecated다. 여러 GROUP BY 요소나 HAVING이 있으면 전체 결과를 메모리에서 세는 경로가 있다. 사용하는 포크와 버전을 확인하고, 중복·그룹을 반영하는 별도 count를 작성한다.
- **컬렉션을 조인한 페이지의 조회 계획** — Hibernate 7.4부터 지원 DB에서는 SQL로 부모 수를 제한할 수 있다. 어떤 행을 가져와 애플리케이션에서 자를지는 [[N+1 문제#Q. fetch join과 페이징(`Pageable`)은 Hibernate 버전에 따라 어떻게 다른가?|Hibernate 버전별 SQL]]에서 비교한다.
- **빌드 설정**: 생성 소스 디렉터리는 버전 관리에서 제외하고 annotationProcessor를 빌드에 선언한다. IDE가 Gradle에 빌드를 위임하는지 자체 컴파일하는지에 따라 설정이 다르다. 생성된 Q클래스가 필요한 모듈의 컴파일·실행 클래스패스에 포함되도록 한다.
- **마이그레이션**: Jakarta JPA용 원본 설정은 querydsl-jpa와 querydsl-apt에 jakarta classifier를 쓰지만, 공식 문서의 OpenFeign 설정은 querydsl-jpa에 classifier 없이 querydsl-apt에 jpa를 사용한다. JPA EntityManager의 javax/jakarta 혼용과 두 groupId의 중복 포함을 의존성 트리에서 확인한다.

## 심화 Q&A

### Q. `where()`에 여러 `BooleanExpression`을 콤마로 나열하는 방식과 `.and()`로 체이닝하는 방식은 어떤 차이가 있는가?
where(a, b)는 null 조건을 건너뛰며 AND로 결합한다. a.and(null)은 a가 null이 아니라면 허용되고 원래 표현식을 반환한다. NPE는 nameEq(null).and(other)처럼 메서드를 호출하는 수신 객체 자체가 null일 때 발생한다. 따라서 null을 반환하는 조건 메서드들은 where의 인자로 전달하는 방식이 간단하다.

### Q. `@QueryProjection` 방식과 `Projections.constructor()` 방식 중 어떤 걸 선택해야 하는가?
`@QueryProjection`으로 만든 `QMemberDto`는 생성자 인자의 개수와 타입을 컴파일 때 검사한다. DTO 모듈은 Querydsl에 의존한다. `Projections.constructor()`를 쓰면 DTO를 Querydsl 없이 공유할 수 있고, 생성자 시그니처 불일치는 실행 중 드러난다. 조회 전용 DTO인지 여러 계층의 공용 타입인지에 따라 고른다.

### Q. QueryDSL로 작성한 동적 쿼리가 카티션 곱(cartesian product)을 유발하는 상황은 언제이고 어떻게 피하는가?
한 주문에 주문 항목이 2개, 배송 이벤트가 3개 있다고 하자. 두 컬렉션을 주문 ID로 한꺼번에 조인하면 DB는 항목마다 이벤트 세 개를 짝지어 **주문 하나에 6행**을 만든다. 한 컬렉션만 fetch하고 나머지를 별도로 읽으면 이 곱셈을 피할 수 있다.

같은 부모에서 갈라지는 두 컬렉션과 한 경로를 따라가는 중첩 조인은 구분한다. Hibernate는 여러 bag의 동시 fetch 자체를 거절할 수도 있다. SQL이 실행되는 경우에는 부모 객체 개수와 DB가 반환한 행 수를 따로 본다. [[N+1 문제]]

### Q. `BooleanBuilder`와 조건 메서드(`BooleanExpression` 반환)를 조합하는 방식 중 무엇이 더 권장되는가?
BooleanBuilder는 변경 가능한 조건 누적기이며 반복문이나 중첩 그룹을 구성할 때 유용하다. BooleanExpression 메서드는 조건 재사용과 조합을 드러내기 좋다. 둘 다 유효한 방식이며 조건의 괄호와 null 처리를 읽기 쉽게 표현하는 쪽을 선택한다.

### Q. Native SQL이 필요한 복잡한 통계 쿼리도 QueryDSL로 대체할 수 있는가?
`querydsl-sql` 모듈을 쓰면 JPA 엔티티가 아닌 테이블 메타데이터 기반으로 순수 SQL에 가까운 쿼리를 타입 안전하게 작성할 수 있지만, JPQL 기반 `querydsl-jpa`와는 별도 모듈이며 영속성 컨텍스트와 무관하게 동작한다. DB 종속적인 윈도우 함수, CTE, 벤더 전용 함수가 필요한 복잡한 리포트성 쿼리는 QueryDSL로 무리하게 표현하려 하기보다 `@Query`의 native query나 MyBatis 같은 별도 도구로 분리하는 것이 유지보수 측면에서 더 낫다는 것이 실무 판단 기준이다.

### Q. 생성된 Q타입을 CI/CD에서 어떻게 관리해야 하는가?
Q타입은 생성된 Java 소스이며 컴파일된 클래스는 쿼리 조립을 위해 런타임에도 필요하다. 매번 무조건 재생성하는 것은 아니며 정상적인 증분 빌드·캐시는 입력 변경을 추적한다. CI에서는 깨끗한 체크아웃에서도 생성→컴파일→패키징이 성공하는지 확인하고, 생성물을 누락한 아티팩트나 잘못된 캐시 입력 설정을 점검한다.

## 관련 개념
- [N+1 문제](../데이터%20접근과%20트랜잭션/N+1%20문제.md)
- [지연 로딩과 즉시 로딩](../데이터%20접근과%20트랜잭션/지연%20로딩과%20즉시%20로딩.md)
- [JPA 영속성 컨텍스트](../데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [페이징 최적화](../../데이터베이스/쿼리%20성능%20최적화/페이징%20최적화.md)

## 참고 자료

적용 범위: Spring Data JPA 4.1.1의 Querydsl 연동, Data JPA 4.1.1·4.2.0 Query by Example, 원본 Querydsl 5·5.1.0 API. OpenFeign 예제는 JPA 7.8.2·APT 7.8. Hibernate 컬렉션 페이징은 7.1과 7.4를 구분.

- [OpenFeign Querydsl JPA 7.8.2 POM](https://repo.maven.apache.org/maven2/io/github/openfeign/querydsl/querydsl-jpa/7.8.2/querydsl-jpa-7.8.2.pom) — APT 기준인 부모 버전 7.8과 코어 버전 7.8.1.

- [Spring Data Querydsl 연동](https://docs.spring.io/spring-data/jpa/reference/repositories/core-extensions.html) — 원본/OpenFeign 의존성 설정과 best-effort 지원.
- [Query by Example — Spring Data JPA 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/src/main/antora/modules/ROOT/pages/repositories/query-by-example.adoc) — probe 타입·매칭 모드와 관계형 쿼리 한계.
- [QueryByExamplePredicateBuilder 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/convert/QueryByExamplePredicateBuilder.java) — 단일 속성 순회, null 판정과 AND·OR 결합.
- [BooleanExpression 소스](https://raw.githubusercontent.com/querydsl/querydsl/master/querydsl-core/src/main/java/com/querydsl/core/types/dsl/BooleanExpression.java) — and/or의 null 인자 처리.
- [DefaultQueryMetadata 5.1.0 소스](https://raw.githubusercontent.com/querydsl/querydsl/QUERYDSL_5_1_0/querydsl-core/src/main/java/com/querydsl/core/DefaultQueryMetadata.java) — null·빈 조건의 제거.
- [JPADeleteClause 5.1.0 소스](https://raw.githubusercontent.com/querydsl/querydsl/QUERYDSL_5_1_0/querydsl-jpa/src/main/java/com/querydsl/jpa/impl/JPADeleteClause.java) — 조건으로 구성한 JPQL 삭제 실행.
- [AbstractJPAQuery 소스](https://raw.githubusercontent.com/querydsl/querydsl/master/querydsl-jpa/src/main/java/com/querydsl/jpa/impl/AbstractJPAQuery.java) — 원본 fetchCount/fetchResults의 메모리 집계 제약.
- [Hibernate ORM 7.1 User Guide](https://docs.hibernate.org/orm/7.1/userguide/html_single/) — 7.1의 fetch join과 페이징.
- [Hibernate ORM 7.4 What's New](https://docs.hibernate.org/orm/7.4/whats-new/) — 7.4의 지원 DB별 컬렉션 fetch 페이징 변경.
- [Hibernate Query Language 7.4](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/Hibernate_Query_Language.html) — 병렬 to-many fetch의 행 증폭과 to-one·중첩 fetch 구분.
