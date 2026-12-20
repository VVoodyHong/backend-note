---
category: "보안/애플리케이션 보안"
tags: ["security", "sqlinjection", "시큐어코딩", "jpa"]
aliases: ["SQL 인젝션"]
updated: 2026-12-20
---

# SQL Injection과 방어

## 핵심 정의
SQL 삽입(SQL Injection)은 외부 입력이 SQL 구문으로 해석돼 쿼리 구조까지 바꿀 수 있는 취약점이다. 주문을 검색할 때 서버가 SQL 구조를 정하고 고객명은 **값으로 따로 전달**한다. 이렇게 값과 매개변수를 연결하는 작업을 바인딩(binding)이라고 한다.

## 동작 원리 / 구조

### 고객 이름의 작은따옴표는 데이터다

주문 검색창에 `O'Neil`을 입력했다. 서버가 SQL 구조를 미리 정하고 [[#JDBC에서 같은 이름의 주문을 찾는 과정|이름을 매개변수로 넘기면]] 작은따옴표까지 **하나의 검색값**으로 비교한다.

### 정렬 기준과 검색값은 어디에서 처리할까?

여러 고객사(테넌트)가 주문 테이블을 공유한다. 서버는 로그인한 사용자가 선택한 고객사의 주문을 볼 수 있는지 확인한다. 정렬 기준도 입력받는다면 허용한 정렬식 중 하나를 고른 뒤 테넌트 번호와 고객명을 값으로 바인딩한다.

```mermaid
---
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 16
---
flowchart TB
    accTitle: 주문 검색에서 값·정렬·테넌트를 확인하는 위치
    accDescr: 허용하지 않은 정렬 옵션은 거부한다. 서버가 허용한 정렬식과 테넌트 조건으로 SQL을 정한 뒤 인가된 테넌트 번호와 고객명을 값으로 바인딩하고 최소 권한으로 조회한다.
    R["주문 목록 조회"] --> I{"허용 정렬?"}
    I -->|아니요| X["요청 거부"]
    I -->|예| M["정렬식 선택<br/>테넌트 조건 포함"]
    M --> Q["테넌트 번호와<br/>고객명 바인딩"]
    Q --> D["최소 권한으로 조회"]
```

### JDBC에서 같은 이름의 주문을 찾는 과정

H2 2.4.240의 `orders`에 테넌트 1의 주문 41과 테넌트 2의 주문 42를 넣었다. 두 주문의 `customer_name`은 모두 `O'Neil`이다. 정렬은 주문 번호 오름차순으로 고정한다.

다음은 `List<Integer>`를 반환하고 `SQLException`을 호출자에게 전달하는 JDBC 메서드의 본문이다. `connection`은 열린 연결이다. SQL의 **첫 번째** `?`에는 서버에서 인가를 마친 `int currentTenantId`, **두 번째**에는 검색창의 `String customerName`이 들어간다.

```java
List<Integer> orderIds = new ArrayList<>();
String sql = """
        SELECT id FROM orders
        WHERE tenant_id = ? AND customer_name = ?
        ORDER BY id
        """;
try (PreparedStatement ps = connection.prepareStatement(sql)) {
    ps.setInt(1, currentTenantId); // 인증·인가 결과에서 결정한 범위
    ps.setString(2, customerName);
    try (ResultSet rows = ps.executeQuery()) {
        while (rows.next()) {
            orderIds.add(rows.getInt("id"));
        }
    }
}
return orderIds;
```

같은 메서드를 세 번 호출했다. 첫 번째 요청에서 테넌트 번호만 바꾸거나 이름에서 작은따옴표만 빼면 어떻게 될까?

| 테넌트 | 검색값 | 주문 ID |
|---|---|---|
| 1 | `O'Neil` | `[41]` |
| 2 | `O'Neil` | `[42]` |
| 1 | `ONeil` | `[]` |

이름이 한 값으로 비교된 것은 **바인딩**, 다른 고객사의 주문이 제외된 것은 **테넌트 조건**의 효과다. DB에서 문장을 미리 준비하거나 실행 계획을 재사용할지는 드라이버와 DB 설정에 달려 있다.

### Spring Data JPA / MyBatis에서의 방어
같은 주문을 Spring Data JPA 4.2.1에서 조회해 보자. JPA 쿼리 언어(JPQL)에서는 `orders`에 매핑한 엔티티 `CustomerOrder`와 그 속성 `id`, `tenantId`, `customerName`을 사용한다. `:tenant`와 `:name`은 각각 `@Param`의 이름에 맞춘다.

```java
@Query("""
    select o.id from CustomerOrder o
    where o.tenantId = :tenant
      and o.customerName = :name
    order by o.id
    """)
List<Integer> findOrderIds(
    @Param("tenant") int currentTenantId,
    @Param("name") String customerName);
```

앞의 세 입력을 넘기자 JDBC와 같은 순서로 `[41]`, `[42]`, `[]`가 나왔다. JDBC의 위치 번호를 JPQL에서는 이름으로 지정했다.

MyBatis에서는 `#{customerName}`으로 값을 바인딩한다. `${...}`는 SQL에 문자열을 직접 치환한다. 정렬 열이나 방향은 값으로 바인딩할 수 없다.

**최신순·오래된순도 선택하려면?** 주문 테이블에 생성 시각 `created_at`이 있다고 하자. 서비스가 받는 값은 두 가지다. 매퍼는 `newest`에 `ORDER BY created_at DESC, id DESC`를, `oldest`에 `ORDER BY created_at ASC, id ASC`를 쓴다.

`IN` 목록도 각 항목을 값으로 바인딩한다. 목록이 비었을 때 ‘전체 주문’과 ‘조회 결과 없음’ 중 어느 의미인지 먼저 정한다. 특히 서버가 허용한 주문 ID 목록이 비어 있다면 조건을 생략하지 말고 빈 결과를 반환한다.

## 실무 관점

OWASP Top 10:2025의 A05 Injection은 외부 입력이 쿼리 구문으로 해석되는 위험을 다룬다. 영향 범위는 앱의 DB 권한과 실행 환경에 달려 있다.

- **동적 쿼리**에서는 `prepareStatement(sql)`을 호출하기 전에 만든 `sql`부터 확인한다. 테이블명이나 정렬식을 외부 입력으로 조립하면 이미 문장 구조가 달라진다. `EntityManager.createNativeQuery()`나 Criteria API의 사용자 정의 구문도 같은 기준으로 확인한다.
- **DB 권한**은 실제로 읽고 쓰는 테이블과 작업에 맞춰 제한한다. 앱 계정에는 스키마 변경 작업에 쓰는 권한을 함께 주지 않는다.
- **오류 응답**에는 DB 오류 원문이나 스택을 그대로 노출하지 않는다. 진단에 필요한 실행 정보는 접근을 제한한 내부 기록에 남긴다.
- **검증과 바인딩**은 함께 적용한다. 고객명 길이 검사를 통과한 문자열도 쿼리에 한 값으로 전달한다. 저장된 이름을 배치나 관리 화면에서 다시 읽어 검색할 때도 같은 규칙을 지킨다.

## 심화 Q&A

### Q. `A_B`를 값으로 바인딩했는데 `A1B`도 검색된 이유는?
`LIKE`가 바인딩한 값을 패턴으로 해석하기 때문이다. 테넌트 1에 이름이 `A_B`인 주문 43과 `A1B`인 주문 44를 추가했다. H2 2.4.240에서 고객명 조건과 바인딩할 값만 바꿨다.

```text
= ?                A_B  → [43]
LIKE ? ESCAPE '!'  A_B  → [43,44]
LIKE ? ESCAPE '!'  A!_B → [43]
```

`LIKE`에서 `_`는 임의의 한 글자다. `ESCAPE '!'`를 지정하면 `!_`는 밑줄 한 글자를 뜻한다. `LIKE` 패턴에 일반 문자열을 넣으려면 먼저 `!`를 `!!`로 바꾸고 `%`와 `_`를 각각 `!%`, `!_`로 바꾼 뒤 바인딩한다. 정확한 이름만 비교할 때는 첫 행처럼 `=`를 쓴다.

### Q. 저장 프로시저(stored procedure)의 내부 쿼리에도 바인딩이 필요한가?
프로시저도 내부에서 인수를 붙여 동적 SQL을 만들면 호출부에서 보장했던 값과 구문의 경계가 사라진다. 내부 쿼리에서도 값 매개변수를 사용한다.

### Q. 주문 조회가 느려졌을 때 응답 시간만으로 원인을 알 수 있을까?
응답 시간만으로는 연결 풀 대기와 쿼리 실행 지연을 구분할 수 없다. 쿼리 결과가 응답에 직접 보이지 않는 SQL 삽입(Blind SQL Injection)이 의심돼도 먼저 요청 ID로 앱과 DB 기록을 대조한다. 쿼리가 느리다면 실행 기록과 쿼리 형태별 집계를 비교하고 SQL 생성 코드의 바인딩도 확인한다. 로그에는 요청 ID와 검증 결과를 남기고 고객명·토큰 등 원시 입력은 제외한다.

실행 시간 제한은 한 문장이 자원을 오래 점유하는 시간을 줄인다. 쿼리 구조는 값 바인딩과 허용한 정렬 옵션으로 보호한다.

### Q. 네이티브 SQL과 Querydsl에서는 어디를 확인할까?
두 방식 모두 외부 입력이 쿼리 구조를 정하는 지점을 확인한다. `@Query(nativeQuery = true)`에서는 고정한 SQL에 조회값을 바인딩한다. Querydsl JPA는 JPQL을 생성하므로 쿼리 빌더에 값과 표현식을 어떻게 전달했는지 본다.

Querydsl 5.1.0에서 일반 조건은 생성된 경로의 `eq(input)`처럼 값을 따로 전달한다. 사용자 정의 구문이 필요하면 `Expressions`의 `stringTemplate`이나 `booleanTemplate`에 고정된 템플릿과 값 표현식을 각각 넘긴다. 요청 값으로 템플릿 본문을 조립하면 값과 구문의 경계가 사라진다.

### Q. NoSQL에서 입력값과 조회 조건은 어떻게 나눌까?
MongoDB 같은 NoSQL에서도 서버가 조회 조건을 정하고 입력은 정해진 타입의 값으로만 받는다. 예를 들어 주문 검색 API가 `customerName`에 문자열 한 개를 요구한다면 그 값으로 동등 비교를 한다. JSON 객체와 배열은 조회 전에 입력 오류로 처리한다. 여러 조건이 필요하면 검색 가능한 필드와 연산을 서버에서 열거하고 허용한 조합으로 조건을 만든다.

### Q. 웹 방화벽이 있어도 바인딩해야 할까?
웹 방화벽(Web Application Firewall, WAF)을 써도 쿼리를 실행하는 지점에서 값을 바인딩한다. WAF가 HTTP 요청을 검사해도 저장한 데이터를 나중에 배치에서 SQL로 만드는 과정까지 통제하지는 않는다.

## 관련 개념
- [OWASP Top 10](OWASP%20Top%2010.md)
- [QueryDSL과 동적 쿼리](../../Spring/데이터%20접근%20심화/QueryDSL과%20동적%20쿼리.md) — 검색 조건을 하나씩 빼도 허용된 팀의 회원만 조회될까?
- [RBAC와 ABAC 권한 모델](../인증과%20인가/RBAC와%20ABAC%20권한%20모델.md) — 테넌트 A의 관리자가 테넌트 B의 지출도 승인할 수 있을까?

## 참고 자료

- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — 값 바인딩·동적 구문 allowlist·stored procedure·최소 권한, 정상 파라미터를 이용한 무단 접근과 구분.
- [Java SE 25 PreparedStatement](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/PreparedStatement.html) — JDBC의 `setInt`·`setString`과 1부터 시작하는 매개변수 번호.
- [H2 2.4.240 CompareLike](https://github.com/h2database/h2database/blob/version-2.4.240/h2/src/main/org/h2/expression/condition/CompareLike.java) — `LIKE` 패턴의 `_`·`%`와 이스케이프 문자 해석.
- [Spring Data JPA 쿼리 메서드](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html) — Spring Data JPA 4.2.1의 `@Param`을 이용한 이름 있는 매개변수와 `LIKE` 패턴의 와일드카드.
- [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html#event-attributes) — 요청에 관련된 이벤트의 연결과 로그에서 제외할 데이터.
- [MyBatis 3 Mapper XML](https://mybatis.org/mybatis-3/sqlmap-xml.html) — `#{...}` 값 바인딩과 `${...}` 문자열 치환.
- [Querydsl 5.1.0 Expressions](https://github.com/querydsl/querydsl/blob/QUERYDSL_5_1_0/querydsl-core/src/main/java/com/querydsl/core/types/dsl/Expressions.java) — Querydsl 5.1.0의 템플릿 문자열·표현식·상수 생성.
- [SerializerBase.handleTemplate](https://github.com/querydsl/querydsl/blob/QUERYDSL_5_1_0/querydsl-core/src/main/java/com/querydsl/core/support/SerializerBase.java) — Querydsl 5.1.0 템플릿 직렬화의 표현식·상수 처리.
