---
category: "Spring/데이터 접근 심화"
tags: ["spring", "jpa", "querydsl", "동적쿼리"]
updated: 2026-12-20
---

# QueryDSL과 동적 쿼리

## 핵심 정의
Querydsl은 Java에서 타입 안전(type-safe)한 쿼리를 작성하는 도구다. 빌드 중 애노테이션 프로세서가 엔티티에서 `QMember` 같은 Q타입을 생성하고, 조회 코드는 그 필드로 조건을 조립한다. 엔티티 속성의 이름이 바뀌면 이전 필드를 쓰는 곳이 컴파일 오류로 드러난다.

두 조건이 모두 컴파일돼도 결과는 다를 수 있다. 7팀 회원을 검색하면서 [[#`or()`를 붙였더니 다른 팀 회원도 나온다면|나이 조건을 어디에 붙이느냐]]에 따라 8팀 회원까지 조회된다. 삭제에서도 [[#검색 조건이 비어도 남아야 하는 조건|선택 조건을 모두 생략했을 때 팀 범위가 유지되는지]] 확인한다.

Spring Data JPA 4.1.1 공식 문서는 원본 `com.querydsl`과 OpenFeign 포크 `io.github.openfeign.querydsl` 설정을 함께 다루며 포크 연동을 best-effort 범위로 지원한다. 배포판을 고를 때는 groupId와 Jakarta 대응 classifier, Java와 JPA 호환 버전을 함께 확인한다.

## 동작 원리 / 구조

### 동적 쿼리 조합 - BooleanExpression과 null 반환

`where()`는 `null` 조건을 생략하고, `orderBy()`는 결과를 회원 ID 오름차순으로 정렬한다. H2에 회원 1번 Mina(22세), 2번 Mina(17세), 3번 Jin(25세)을 넣고 Querydsl JPA 7.8.2로 실행한 결과다.

| 이름 / 최소 나이 | 적용된 조건 | 결과 ID |
|---|---|---|
| `Mina` / `20` | 이름과 나이 | 1 |
| 공백 / `20` | 나이 | 1, 3 |
| 공백 / `null` | 조건 없음 | 1, 2, 3 |

아래 `member`는 생성된 `QMember.member`다. `StringUtils`는 `org.springframework.util.StringUtils`를 사용한다. 리포지토리는 Spring에서 주입받은 `EntityManager`를 `new JPAQueryFactory(entityManager)`에 전달해 `queryFactory`를 준비한다.

```java
public List<Member> search(String name, Integer minAge) {
    return queryFactory
        .selectFrom(member)
        .where(
            nameEq(name),
            ageGoe(minAge)
        )
        .orderBy(member.id.asc())
        .fetch();
}

private BooleanExpression nameEq(String name) {
    return StringUtils.hasText(name) ? member.name.eq(name) : null;
}

private BooleanExpression ageGoe(Integer age) {
    return age != null ? member.age.goe(age) : null;
}
```

마지막 입력에서는 조건이 모두 빠져 세 행을 읽는다. 서비스에서 허용할 검색 범위와 반환 건수는 따로 제한한다.

**공백만 들어온 경우와 이름 앞뒤에 공백이 있는 경우**도 다르다. `hasText`는 공백이 아닌 문자가 있는지 검사한다. `search(" Mina ", 20)`은 공백을 포함한 이름을 `eq`에 넘겨 H2 2.5.252에서 0건이었다. 입력의 양끝 공백을 무시하기로 했다면 비교할 이름을 먼저 정리한다.

#### `or()`를 붙였더니 다른 팀 회원도 나온다면

앞의 세 회원 중 1·2번은 7팀, 3번은 8팀 소속이다. **7팀 안에서 이름이 Mina이거나 20세 이상인 회원**을 찾는다. 이 예에서 팀 번호는 정수 속성이므로 `team`은 `member.team.eq(7)`이다. `name`과 `age`는 각각 `nameEq("Mina")`와 `ageGoe(20)`이 반환한 `BooleanExpression`이다.

```java
// (7팀이고 Mina) 또는 20세 이상
var broad = team.and(name).or(age);

// 7팀이고 (Mina 또는 20세 이상)
var scoped = team.and(name.or(age));
```

두 식을 각각 `where()`에 넣고 ID 오름차순으로 읽었다. 첫 식은 1·2·3번을 반환했다. Jin은 25세라서 팀과 관계없이 통과했다. 둘째 식은 1·2번만 반환했다. OpenFeign Querydsl JPA 7.8.2와 H2 2.5.252에서 확인했다.

앞의 `nameEq()`가 `null`을 반환하면 `name.or(age)` 자체를 호출할 수 없다. 두 조건을 모두 생략할 수 있다면 `com.querydsl.core.types.ExpressionUtils`의 `anyOf()`로 묶고, 7팀 조건은 별도 인자로 유지한다.

```java
var match = ExpressionUtils.anyOf(name, age);
queryFactory.selectFrom(member)
    .where(team, match)
    .orderBy(member.id.asc())
    .fetch();
```

이름을 생략하고 최소 나이만 20으로 두면 7팀의 1번만 남는다. 둘 다 생략하면 `match`가 `null`이고 7팀 조건만 남아 1·2번을 읽는다.

### Q타입 생성 과정
```mermaid
flowchart TD
    accTitle: Q타입을 생성하는 빌드와 조회하는 실행 시점
    accDescr: 빌드에서 annotationProcessor로 등록한 querydsl-apt가 엔티티를 읽고 Q타입을 생성한다. 생성된 타입을 컴파일해 조회 코드에서 사용한다. 요청이 오면 JPAQueryFactory로 조건을 조립한 뒤 Hibernate가 JPQL을 SQL로 바꿔 실행한다.
    A["빌드<br/>@Entity → querydsl-apt<br/>QMember·QTeam 생성·컴파일"]
    A -->|생성한 Q타입 참조| B["요청 실행<br/>JPAQueryFactory로 조건 조립<br/>JPQL → Hibernate → SQL 실행"]
```

생성된 Q타입으로 지정한 것은 회원의 속성이다. JPA 쿼리 언어인 JPQL에도 이 속성이 들어간다. [[JPA 영속성 컨텍스트#JPQL과 SQL에서 수량을 읽는 이름|엔티티 속성과 DB 열의 이름이 다르면]] Hibernate가 매핑을 보고 SQL에 쓸 열을 고른다.

OpenFeign 포크로 `QMember`를 생성한다. Java 플러그인을 적용하고 Maven Central을 저장소로 등록한 `build.gradle`에 아래 의존성을 넣는다. 이 구성은 엔티티와 Q타입을 컴파일하는 데 쓴다. 조회까지 실행하려면 Hibernate 같은 JPA 구현체와 DB 드라이버도 준비한다.

```gradle
dependencies {
    implementation "jakarta.persistence:jakarta.persistence-api:3.2.0"
    implementation "io.github.openfeign.querydsl:querydsl-jpa:7.8.2"
    annotationProcessor "io.github.openfeign.querydsl:querydsl-apt:7.8:jpa"
    annotationProcessor "jakarta.annotation:jakarta.annotation-api:3.0.0"
    annotationProcessor "jakarta.persistence:jakarta.persistence-api:3.2.0"
}
```

JPA 라이브러리와 프로세서의 버전이 다르다. `querydsl-jpa:7.8.2`가 사용하는 부모 POM의 APT 기준 버전은 `7.8`이다.

#### 같은 Jakarta API를 두 곳에 적는 이유

`implementation`은 `Member.java`를 컴파일할 때, `annotationProcessor`는 Q타입을 생성하는 프로세서를 실행할 때 쓰인다. Gradle 9.9.4와 JDK 25에서 위 의존성만 있는 모듈로 `clean jar`를 실행했다.

| Jakarta Persistence API를 제공한 위치 | 결과 |
|---|---|
| 프로세서에만 | `@Entity`와 `@Id` 컴파일 실패 |
| 양쪽에 | JAR에 `Member.class`와 `QMember.class` 포함 |

이미 JPA 스타터를 쓰는 모듈이라면 `compileClasspath`에 API가 있는지 먼저 확인한다. 프로세서가 읽는 경로는 별도다.

### Querydsl-JPA와 Spring Data 리포지토리 결합
기본 조건 조회는 `QuerydslPredicateExecutor`를 사용한다. 조인, DTO, 별도의 전체 건수 쿼리까지 직접 작성하려면 사용자 정의 리포지토리 조각(fragment)에서 `JPAQueryFactory`를 사용한다. `QuerydslRepositorySupport`는 Spring Data API지만 `Querydsl4RepositorySupport`라는 이름은 프로젝트에 따로 만든 클래스일 수 있다.

### 리포지토리 메서드에서 ById가 가리키는 필드

이번에는 기본 키와 회원 번호를 따로 둔 `Member`를 사용한다. `JpaRepository<Member, Long>`을 상속하고 `findMemberById`, `existsMemberById`를 추가했다. `Member`의 기본 키는 `@Id`를 붙인 `pk`다. Java 속성 `id`는 별도의 회원 번호이며 DB 열 이름은 `member_number`다. Mina는 기본 키 42·회원 번호 90, Jin은 기본 키 7·회원 번호 42로 저장했다.

Spring Data JPA 4.2.0, Hibernate 7.4.15.Final, H2 2.5.252에서 **42로 회원을 조회**하고 **90으로 회원이 있는지** 확인했다.

| 메서드 | 기준 | 결과 |
|---|---|---|
| `findById` | `pk` | Mina |
| `findMemberById` | `id` | Jin |
| `existsById` | `pk` | `false` |
| `existsMemberById` | `id` | `true` |

- **상속한 예약 메서드**는 엔티티 식별자 `pk`를 본다. `existsById`는 이 조건으로 COUNT를 실행했다.
- **이름으로 쿼리를 만든 메서드**는 `By` 뒤의 속성 `id`를 본다. `existsMemberById`는 회원 번호가 일치하는 행의 기본 키를 최대 한 건 조회했다.

#### 같은 90을 기본 키로 조회하거나 참조할 때

Mina의 회원 번호는 90이지만 기본 키가 90인 행은 없다. 같은 `90L`을 `findById`와 `getReferenceById`에 각각 넘겨, 새 영속성 컨텍스트가 열린 트랜잭션 안에서 확인했다. `findById`는 빈 `Optional`을 반환했다. 표의 횟수는 호출할 때마다 추가로 실행한 SELECT다.

| 호출 | 횟수 | 결과 |
|---|---:|---|
| `findById` | 1회 | 행 없음 |
| `getReferenceById` | 0회 | 초기화 전 참조 |
| 참조의 `getName()` | 1회 | 행 없음 예외 |

Spring Data JPA 4.1.1·Hibernate 7.4.5.Final과 4.2.0·Hibernate 7.4.15.Final에서 같은 결과였다. 두 구성은 H2 2.5.252를 사용했다. 이름을 읽을 때 발생한 예외는 `EntityNotFoundException`이다. JPA 계약은 공급자가 참조를 얻는 호출에서 이 예외를 던지는 것도 허용한다.

## 실무 관점

### 검색 조건이 비어도 남아야 하는 조건

앞 예제의 7팀 회원 1·2번과 8팀 회원 3번을 사용한다. 7팀의 회원만 삭제하는 작업에서 나이 조건은 생략할 수 있다. **팀 조건도 함께 빠지면** 몇 명이 남을까?

OpenFeign Querydsl JPA 7.8.2와 H2 2.5.252에서 테스트 전용 트랜잭션으로 확인했다. 삭제한 뒤 남은 ID를 읽고 매번 롤백했다.

| 팀 조건 | 나이 조건 | 삭제 건수 | 남은 ID |
|---|---|---:|---|
| 누락 | 없음 | 3 | 없음 |
| 7팀 | 없음 | 2 | 3 |
| 7팀 | 20세 이상 | 1 | 2, 3 |

첫 행은 `null`과 비어 있는 `BooleanBuilder`만 남아 WHERE 절이 사라졌다. 원본 Querydsl JPA 5.1.0에서도 같은 조건이면 전체 행이 삭제된다.

인증 정보에서 테넌트나 소유자 같은 필수 범위를 얻지 못하면 쿼리를 실행하기 전에 거부한다. 수정·삭제 테스트에서는 선택 조건을 모두 비워도 다른 팀의 행이 남는지 확인한다.

### 조회 방식을 고를 때
- **언제 쓰는가**: 가변 검색 조건과 재사용할 조건 표현식이 많을 때 검토한다. 조건 개수만으로 도입을 결정하지 않는다. 단순 CRUD나 고정 쿼리는 파생 메서드와 @Query로 충분할 수 있다.
- **Specification과의 비교**: JPA Criteria의 정적 메타모델을 사용하면 Specification도 타입 안전하게 작성할 수 있다. 문자열 get("name") 사용 여부와 DSL 가독성, 생성 코드·의존성 관리 비용을 비교한다.
- **Query by Example** — 이름이 Jin인 회원을 찾으려고 probe의 이름만 채웠다고 하자. `int points`는 초기값 0을 가지므로 검색 조건에 남는다. Spring Data JPA 4.2.0과 H2에 Jin(8점), Min(0점), Ara(5점)을 넣고 조회했다.

  | 매처 | 실제 조건 | 반환한 이름 |
  |---|---|---|
  | `matchingAll()` | 이름 Jin **그리고** 0점 | 없음 |
  | `matchingAny()` | 이름 Jin **또는** 0점 | Jin, Min |
  | 점수 경로 제외 | 이름 Jin | Jin |

  마지막 행은 `withIgnorePaths("points")`를 추가한 결과다. 생략이 필요한 값은 nullable 래퍼 타입으로 표현할 수도 있다. 4.1.1·4.2.0에서 null은 기본적으로 무시되며 `withIncludeNullValues()`는 단일 속성에 `IS NULL` 조건을 만들 수 있다. 이때 생성 전 ID 같은 경로는 따로 제외한다. 채워 둔 List·Map의 원소 조건과 임의의 중첩 조합에는 별도 쿼리가 필요하다.
- **DTO 프로젝션** — `Projections.fields()`로 필드에 값을 채우거나 생성자를 사용한다. 생성자를 쓸 때는 [[#Q. `@QueryProjection`은 생성자 인자의 순서까지 검사할까?|인자 타입의 불일치가 드러나는 시점]]을 비교한다.
- **페이지의 전체 건수** — 원본 Querydsl의 `fetchCount()`와 `fetchResults()`는 deprecated다. 여러 `GROUP BY` 요소나 `HAVING`이 있으면 전체 결과를 메모리에서 세는 경로가 있다. [[#판매 집계 페이지에서 세어야 할 행|고객·판매 채널별 집계]]에서 포크의 실행 SQL과 별도 집계 쿼리를 비교한다.
- **컬렉션을 조인한 페이지의 조회 계획** — Hibernate 7.4부터 지원 DB에서는 SQL로 부모 수를 제한할 수 있다. 어떤 행을 가져와 애플리케이션에서 자를지는 [[N+1 문제#Q. 컬렉션 페치 조인의 페이지 크기는 DB에서 제한될까?|Hibernate 버전별 SQL]]에서 비교한다.
- **빌드 설정**: 생성 소스 디렉터리는 버전 관리에서 제외하고 annotationProcessor를 빌드에 선언한다. IDE가 Gradle에 빌드를 위임하는지 자체 컴파일하는지에 따라 설정이 다르다. 생성된 Q클래스가 필요한 모듈의 컴파일·실행 클래스패스에 포함되도록 한다.
- **마이그레이션**: Jakarta JPA용 원본 설정은 querydsl-jpa와 querydsl-apt에 jakarta classifier를 쓰지만, 공식 문서의 OpenFeign 설정은 querydsl-jpa에 classifier 없이 querydsl-apt에 jpa를 사용한다. JPA EntityManager의 javax/jakarta 혼용과 두 groupId의 중복 포함을 의존성 트리에서 확인한다.

### 판매 집계 페이지에서 세어야 할 행

고객·판매 채널별 합계가 100 이상인 조합을 두 건씩 보여 준다. 판매 엔티티의 `customerId`와 `channel`로 묶고, 정수 `amount`의 합계는 `amount.sumLong().goe(100L)`로 제한했다.

| 고객 | 채널 | 판매 금액 |
|---|---|---|
| 11 | `STORE` | 120 |
| 11 | `WEB` | 60, 50 |
| 22 | `STORE` | 150 |
| 22 | `WEB` | 99 |

원본 판매 5행을 고객·채널 네 조합으로 묶는다. `11/WEB`은 60과 50을 더한 110이어서 남고, `22/WEB`은 99라 빠진다. 조건을 만족한 고객은 2명이지만 페이지 단위는 고객·채널 조합이므로 전체 건수는 3건이다.

OpenFeign Querydsl JPA 7.8.2, Hibernate 7.4.5.Final·7.4.15.Final, H2 2.5.252에서 고객과 채널 순으로 정렬했다.

| 조회 | 관찰한 결과 |
|---|---|
| `limit(2).fetch()` | SQL에서 2행 제한. `11/STORE`, `11/WEB` 반환 |
| `fetchCount()` | 제한 없는 집계 SELECT. 메모리에서 3행을 셈 |
| 아래 SQL의 `COUNT(*)` | DB에서 조합 3건을 세고 숫자 하나를 반환 |

두 번째 페이지에는 `22/STORE` 한 건만 남는다. 전체 건수 SQL에도 같은 `GROUP BY`와 `HAVING`을 적용한다.

```sql
select count(*)
from (
    select customer_id, channel
    from sale
    group by customer_id, channel
    having sum(amount) >= 100
) as grouped_sale;
```

`22/WEB`의 금액만 99에서 100으로 바꾸면 첫 페이지는 그대로다. 하지만 `HAVING`이 경계값 100을 포함하므로 전체는 4건으로 늘고, 둘째 페이지에 `22/WEB`이 추가된다. 총 판매 행 수는 여전히 5개다. 전체 건수를 검증할 때는 첫 페이지뿐 아니라 마지막 페이지의 항목도 확인한다.

## 심화 Q&A

### Q. 조건을 생략하는 `null`과 SQL의 `IS NULL`은 어떻게 다를까?
조건식 자체가 `null`이면 `where()`가 그 조건을 건너뛴다. 이름이 비어 있는 행만 찾으려면 `member.name.isNull()`로 조건을 만든다.

앞의 세 회원 중 **2번 이름만 DB의 NULL로 바꿨다.** Java의 `String name`은 `null`이고 다른 검색 조건은 없다.

| `where()`에 넣으려는 식 | 결과 |
|---|---|
| `nameEq(name)` | 조건 생략, 1·2·3번 |
| `member.name.isNull()` | 2번 |
| `member.name.eq(name)` | 식 생성 중 예외 |

OpenFeign Querydsl Core 7.8.1에서 마지막 식은 SQL을 보내기 전에 `IllegalArgumentException`을 던진다. 선택 조건끼리는 `where(a, b)`로 각각 넘기면 된다. `team.and(null)`은 팀 조건을 유지하지만 `nameEq(null).and(age)`는 호출 대상 자체가 `null`이라서 `NullPointerException`이 난다.

### Q. `@QueryProjection`은 생성자 인자의 순서까지 검사할까?
서로 다른 타입을 잘못 넘기면 컴파일 단계에서 잡을 수 있다. 타입이 같은 두 인자가 서로 바뀌면 그대로 컴파일된다. 생성자가 `MemberDto(String name, int age, int team)`인 DTO로 1번 Mina를 조회했다.

```java
var m = QMember.member;
var correct = new QMemberDto(m.name, m.age, m.team);
var swapped = new QMemberDto(m.name, m.team, m.age);
```

| `select()`에 넘긴 식 | 나이 | 팀 번호 |
|---|---:|---:|
| `correct` | 22 | 7 |
| `swapped` | 7 | 22 |

`@QueryProjection`을 생성자에 붙여 Q타입을 만들면 DTO 모듈이 Querydsl에 의존한다. 대신 나이와 **이름**을 바꿔 첫 인자에 `m.age`를 넣으면 컴파일이 실패한다. `Projections.constructor()`는 DTO에서 Querydsl 의존성을 뺄 수 있다. 같은 오류가 실행 중 생성자를 찾을 때 `ExpressionException`으로 드러났다.

### Q. 주문 하나를 조회했는데 왜 SQL 결과는 여섯 행일까?
주문 ID로 항목 2개와 배송 이벤트 3개를 한꺼번에 조인하면 **2 × 3 = 6행**이 나온다. DB가 각 항목을 이벤트 세 개와 짝짓기 때문이다. 한 컬렉션만 fetch하고 나머지를 별도로 읽으면 이 곱셈을 피할 수 있다.

같은 부모에서 갈라지는 두 컬렉션과 한 경로를 따라가는 중첩 조인은 구분한다. Hibernate는 여러 bag의 동시 fetch 자체를 거절할 수도 있다. SQL이 실행되는 경우에는 부모 객체 개수와 DB가 반환한 행 수를 따로 본다. [[N+1 문제]]

### Q. `BooleanBuilder`에 조건을 모으는 편이 나을 때는?
반복문에서 검색어 수만큼 조건을 추가할 때는 `BooleanBuilder`에 누적하기 쉽다. 이 객체는 호출할 때마다 내부 조건이 바뀌므로 조회마다 새로 만든다. 앞의 `nameEq()`와 `ageGoe()`처럼 여러 조회에서 같은 조건을 재사용할 때는 `BooleanExpression`을 반환하는 메서드로 빼면 조합을 한눈에 읽을 수 있다.

### Q. 집계 건수를 세려면 `querydsl-sql`까지 필요할까?
한두 개의 통계 쿼리는 [[#판매 집계 페이지에서 세어야 할 행|전체 조합 수를 센 예]]처럼 네이티브 SQL로 관리할 수 있다. `querydsl-jpa`는 JPQL을, 별도 모듈 `querydsl-sql`은 테이블 메타데이터를 사용해 SQL을 작성한다. 예를 들어 위 집계에서 DB가 조합 수만 돌려주게 하려면 파생 테이블을 사용하는 `COUNT(*)`를 표현할 수 있어야 한다. 필요한 SQL을 라이브러리와 DB 방언이 지원하는지 확인한 뒤 타입 검사와 쿼리 유지 비용을 비교한다.

### Q. CI에서 Q타입 생성을 어디까지 확인해야 할까?
깨끗한 체크아웃에서 생성과 컴파일을 거쳐 실행에 쓸 클래스가 패키지에 들어갔는지 확인한다. 조회 코드는 실행할 때도 `QMember`를 참조한다. 생성한 Java 파일이 있는데도 배포한 앱이 시작되지 않으면 생성 모듈의 JAR과 앱의 런타임 클래스패스를 확인한다. 증분 빌드와 캐시를 쓸 때는 엔티티와 프로세서 설정의 변경을 입력으로 추적하는지도 본다.

## 관련 개념
- [N+1 문제](../데이터%20접근과%20트랜잭션/N+1%20문제.md)
- [지연 로딩과 즉시 로딩](../데이터%20접근과%20트랜잭션/지연%20로딩과%20즉시%20로딩.md)
- [JPA 영속성 컨텍스트](../데이터%20접근과%20트랜잭션/JPA%20영속성%20컨텍스트.md)
- [페이징 최적화](../../데이터베이스/쿼리%20성능%20최적화/페이징%20최적화.md) — 한 페이지에 담을 행을 고르는 쿼리와 전체 건수를 세는 쿼리의 비용을 나눠 본다.

## 참고 자료

Spring Data JPA 4.1.1의 Querydsl 연동과 4.1.1·4.2.0의 Query by Example을 다룬다. 컬렉션 페이징은 Hibernate 7.1과 7.4를 구분한다.

원본 Querydsl은 5.1.0 API를 기준으로 한다. OpenFeign 예제는 JPA 7.8.2·APT 7.8을 쓰고, `null` 비교는 Core 7.8.1을 기준으로 한다.

### 조건 조합과 일괄 삭제

- [ConstructorExpression 7.8.1](https://github.com/OpenFeign/querydsl/blob/7.8.1/querydsl-libraries/querydsl-core/src/main/java/com/querydsl/core/types/ConstructorExpression.java) · [BooleanBuilder](https://github.com/OpenFeign/querydsl/blob/7.8.1/querydsl-libraries/querydsl-core/src/main/java/com/querydsl/core/BooleanBuilder.java) — 생성자 탐색과 조건 누적 방식.
- [OpenFeign Querydsl Core 7.8.1 ExpressionUtils](https://raw.githubusercontent.com/OpenFeign/querydsl/7.8.1/querydsl-libraries/querydsl-core/src/main/java/com/querydsl/core/types/ExpressionUtils.java) — `anyOf()`의 `null` 생략과 OR 결합.
- [OpenFeign Querydsl Core 7.8.1 BooleanExpression](https://raw.githubusercontent.com/OpenFeign/querydsl/7.8.1/querydsl-libraries/querydsl-core/src/main/java/com/querydsl/core/types/dsl/BooleanExpression.java) — `and()`와 `or()`의 결합 순서와 `null` 인자 처리.
- [Spring Framework 7.1.1 StringUtils](https://raw.githubusercontent.com/spring-projects/spring-framework/v7.1.1/spring-core/src/main/java/org/springframework/util/StringUtils.java) · [Querydsl Core 7.8.1 SimpleExpression](https://raw.githubusercontent.com/OpenFeign/querydsl/7.8.1/querydsl-libraries/querydsl-core/src/main/java/com/querydsl/core/types/dsl/SimpleExpression.java) — `hasText`의 공백 판정과 `eq`에 들어간 값.
- [DefaultQueryMetadata 5.1.0 소스](https://raw.githubusercontent.com/querydsl/querydsl/QUERYDSL_5_1_0/querydsl-core/src/main/java/com/querydsl/core/DefaultQueryMetadata.java) — null·빈 조건의 제거.
- [JPADeleteClause 5.1.0 소스](https://raw.githubusercontent.com/querydsl/querydsl/QUERYDSL_5_1_0/querydsl-jpa/src/main/java/com/querydsl/jpa/impl/JPADeleteClause.java) · [OpenFeign JPA 7.8.2](https://github.com/OpenFeign/querydsl/blob/7.8.2/querydsl-libraries/querydsl-jpa/src/main/java/com/querydsl/jpa/impl/JPADeleteClause.java) · [Core 7.8.1](https://github.com/OpenFeign/querydsl/blob/7.8.1/querydsl-libraries/querydsl-core/src/main/java/com/querydsl/core/DefaultQueryMetadata.java) — 삭제 조건 수집과 빈 조건 생략.

### 의존성과 Q타입 생성

- [OpenFeign Querydsl JPA 7.8.2 POM](https://repo.maven.apache.org/maven2/io/github/openfeign/querydsl/querydsl-jpa/7.8.2/querydsl-jpa-7.8.2.pom) · [부모 POM 7.8](https://raw.githubusercontent.com/OpenFeign/querydsl/7.8/querydsl-libraries/pom.xml) — 코어 버전 7.8.1과 Jakarta Persistence API의 `provided` 범위.
- [Gradle Java 플러그인](https://docs.gradle.org/9.9.4/userguide/java_plugin.html) — Gradle 9.9.4 예제에서 소스 컴파일 경로와 애노테이션 프로세서 경로의 분리.
- [Spring Data Querydsl 연동](https://docs.spring.io/spring-data/jpa/reference/repositories/core-extensions.html) — 원본/OpenFeign 의존성 설정과 best-effort 지원.

### 리포지토리 조회와 예제 기반 검색

- [Spring Data Commons 4.2.0의 예약 메서드 이름](https://raw.githubusercontent.com/spring-projects/spring-data-commons/4.2.0/src/main/antora/modules/ROOT/pages/repositories/query-methods-details.adoc) — 이름 기반 쿼리와 식별자를 조회하는 기본 메서드.
- Spring Data JPA 4.2.0의 [기본 리포지토리](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java) · [파생 쿼리](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/PartTreeJpaQuery.java) — 식별자 조회·참조와 COUNT·한 건 제한의 실행 경로.
- [JPA 3.2의 참조 계약](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html#getReference(java.lang.Class,java.lang.Object)) · [Spring Data JPA 4.1.1 기본 리포지토리](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.1.1/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java) — `getReferenceById` 위임과 행이 없을 때 예외를 허용하는 시점.
- [Query by Example — Spring Data JPA 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/src/main/antora/modules/ROOT/pages/repositories/query-by-example.adoc) — probe 타입·매칭 모드와 관계형 쿼리 한계.
- [QueryByExamplePredicateBuilder 4.2.0](https://raw.githubusercontent.com/spring-projects/spring-data-jpa/4.2.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/convert/QueryByExamplePredicateBuilder.java) — 단일 속성 순회, null 판정과 AND·OR 결합.

### 집계 건수와 컬렉션 페이징

- [OpenFeign Querydsl JPA 7.8.2 집계 소스](https://raw.githubusercontent.com/OpenFeign/querydsl/7.8.2/querydsl-libraries/querydsl-jpa/src/main/java/com/querydsl/jpa/impl/AbstractJPAQuery.java) — 여러 그룹 조건과 `HAVING`의 메모리 집계 경로.
- [AbstractJPAQuery 소스](https://raw.githubusercontent.com/querydsl/querydsl/QUERYDSL_5_1_0/querydsl-jpa/src/main/java/com/querydsl/jpa/impl/AbstractJPAQuery.java) — 원본 fetchCount/fetchResults의 메모리 집계 제약.
- [Hibernate ORM 7.1 User Guide](https://docs.hibernate.org/orm/7.1/userguide/html_single/) — 7.1의 fetch join과 페이징.
- [Hibernate ORM 7.4 What's New](https://docs.hibernate.org/orm/7.4/whats-new/) — 7.4의 지원 DB별 컬렉션 fetch 페이징 변경.
- [Hibernate Query Language 7.4](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/Hibernate_Query_Language.html) — 병렬 to-many fetch의 행 증폭과 to-one·중첩 fetch 구분.
