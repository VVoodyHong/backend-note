---
category: "보안/애플리케이션 보안"
tags: ["security", "sqlinjection", "시큐어코딩", "jpa"]
aliases: ["SQL 인젝션"]
updated: 2026-12-01
---

# SQL Injection과 방어

## 핵심 정의
SQL 삽입(SQL Injection)은 애플리케이션이 외부 입력을 데이터로 전달하지 않고 SQL 문자열에 붙여 쿼리의 구조까지 바꿀 수 있게 하는 취약점이다. JDBC에서는 SQL 문장과 값의 경계를 비교하면 원인을 찾기 쉽다. 고정된 SQL에 값만 별도로 바인딩하는 것이 아래 방어 예제의 출발점이다.

## 동작 원리 / 구조

### 고객 이름의 작은따옴표는 데이터다

주문 검색창에 실제 성씨인 `O'Neil`을 입력했다고 하자. 이름을 SQL 문장에 직접 이어 붙이면 문자열 경계를 올바르게 다루는 책임이 호출 코드마다 생긴다. 고정된 SQL을 만들고 이름은 매개변수로 넘기면 작은따옴표까지 **하나의 검색값**으로 처리한다.

### 방어 계층 구조

```mermaid
flowchart TD
    accTitle: 주문 검색에서 값·정렬·테넌트를 확인하는 위치
    accDescr: 고객명은 매개변수로 전달하고 정렬 옵션은 서버가 허용한 구문으로 매핑한다. 접근 권한이 있는 테넌트로 범위를 제한한 뒤 실행한다.
    R["주문 목록 조회<br/>고객명과 정렬 옵션"] --> V["고객명은 값으로 바인딩"]
    V --> I{"허용한 정렬 옵션인가?"}
    I -->|아니요| X["요청 거부"]
    I -->|예| M["서버가 정한 정렬 구문 선택"]
    M --> Q["인가된 테넌트 범위로 제한"]
    Q --> D["최소 권한 DB 계정으로 실행"]
```

### JDBC에서 같은 이름의 주문을 찾는 과정

테넌트 1과 2에 성씨가 같은 고객이 있다. 아래 코드는 정렬을 `id`로 고정하고 서버가 확인한 테넌트와 사용자가 입력한 이름을 각각 바인딩한다.

```java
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
```

H2 2.4.240에 테넌트 1의 주문 41, 테넌트 2의 주문 42를 만들고 고객명은 둘 다 `O'Neil`로 저장했다. 테넌트 1의 위 쿼리에 `O'Neil`을 넣으면 41만, `Oneil`을 넣으면 0건이 나왔다. 이름이 한 값으로 비교된 것은 **바인딩**, 42가 제외된 것은 **테넌트 조건**의 효과다. 서버 준비 구문 사용이나 실행 계획 재사용 여부는 JDBC 드라이버·DB 설정에 따라 달라질 수 있다.

### Spring Data JPA / MyBatis에서의 방어
```java
// JPQL - 파라미터 바인딩 (안전)
@Query("SELECT u FROM User u WHERE u.username = :username")
User findByUsername(@Param("username") String username);
```
MyBatis의 `#{username}`은 값 바인딩에 쓰고, `${...}`는 SQL 자체에 문자열을 치환한다. 정렬 열이나 방향은 값 매개변수로 바인딩할 수 없으므로 허용한 옵션만 서버가 작성한 SQL 조각으로 매핑한다. 예를 들어 서비스가 `newest`·`oldest` 중 하나로 검증한 뒤 매퍼가 그에 맞는 `ORDER BY created_at DESC, id DESC` 또는 `ORDER BY created_at ASC, id ASC`를 선택하게 한다.

`IN` 목록도 각 항목을 값으로 바인딩한다. 사용자 인증에서는 이름으로 저장된 비밀번호 해시를 조회하고, 입력 비밀번호는 전용 검증기로 비교한다. [[해시 함수와 솔팅#가입 때 두 번 계산한 결과가 달라도 로그인할 수 있는 이유|저장된 해시로 비밀번호를 검증하는 예]]

## 실무 관점

OWASP Top 10:2025의 A05 Injection은 외부 입력이 쿼리 구문으로 해석되는 위험을 다룬다. 영향 범위는 앱의 DB 계정과 실행 환경에 달려 있다. 응답에 오류가 없어도 코드에서 SQL을 만드는 위치와 입력을 전달하는 인수를 확인한다.
- **동적 쿼리 검토**. `@Query(nativeQuery = true)`와 `EntityManager.createNativeQuery()`에서도 조회값은 바인딩하고 SQL 문장은 고정한다. Querydsl·Criteria API의 사용자 정의 템플릿에도 같은 기준을 적용한다. `ORDER BY`의 열 이름·정렬 방향이나 테이블명처럼 바인딩할 수 없는 부분은 서버가 허용한 선택지에 매핑한다.
- **최소 권한 원칙**: 애플리케이션 계정은 필요한 테이블·뷰의 필요한 작업만 허용하고 DDL·마이그레이션 계정과 분리한다. 메타데이터 접근은 DB·드라이버·ORM의 실제 필요 범위를 확인한다. 관리자 권한을 주지 않는 것은 Injection이 뚫려도 피해 범위를 제한하는 심층 방어(defense in depth)다.
- **에러 메시지 노출 주의**: 스택 트레이스나 DB 에러 메시지를 그대로 클라이언트에 반환하면 Error-based Injection에 필요한 정보(테이블 구조, DB 종류)를 그대로 제공하게 된다.
- **저장 프로시저도 안전을 보장하지 않는다.** 프로시저 내부에서 동적 SQL을 문자열 결합으로 구성하면 동일하게 취약하다.
- 흔한 실수: 입력값 길이 제한이나 특수문자 필터링(blacklist)만으로 방어했다고 착각하는 것. 인코딩 우회(예: URL 인코딩, 유니코드 정규화)나 필터링 누락 케이스가 항상 존재하므로 blacklist는 보조 수단일 뿐 근본 대책이 아니다. 근본 대책은 파라미터 바인딩이다.
- 실무 점검 도구: SAST(SonarQube, Checkmarx), DAST(OWASP ZAP, Burp Suite)로 CI/CD에 자동 스캔을 넣는 것이 정적 리뷰만으로 놓치기 쉬운 동적 쿼리 조합을 잡아낸다.

## 심화 Q&A

### Q. 바인딩을 올바르게 하면 다른 테넌트의 데이터 조회도 막을 수 있는가?
A. 아니다. `WHERE id = ?`에 다른 사용자의 정상 형식 ID를 넣는 것은 쿼리 구조를 바꾸지 않으므로 SQL Injection이 아니다. 인가된 테넌트·소유 범위를 서버의 신뢰할 수 있는 인증 정보에서 정해 쿼리에 포함하고, 조회·수정·삭제 경로 모두에 같은 정책을 적용해야 한다. 파라미터 바인딩, 객체 접근 권한 검증, DB 최소 권한은 서로 다른 방어선이다.

DB에 이미 저장된 문자열도 이후 동적 SQL에 이어 붙이면 안전하지 않다. 사용자 입력이 저장 과정을 거쳤다는 이유로 신뢰하지 말고, 검색·배치·관리자 기능에서 다시 읽어 쓸 때도 값 바인딩을 유지한다. 동적 정렬은 요청 문자열을 그대로 붙이기보다 서버가 정한 열·방향 조합으로 매핑한다.


### Q. PreparedStatement를 쓰는데도 여전히 SQL Injection이 발생할 수 있는 경우는?
A. 테이블명, 컬럼명, 정렬 방향(`ASC`/`DESC`) 등 값이 아닌 식별자를 동적으로 넣어야 할 때다. PreparedStatement의 `?`는 리터럴 값 자리에만 쓸 수 있고 식별자 자리에는 쓸 수 없기 때문에, 이런 부분을 문자열 결합으로 처리하면서 사용자 입력을 그대로 넣으면 여전히 취약하다. 반드시 허용된 값 목록(enum 매핑 등)으로 화이트리스트 검증을 거쳐야 한다.

### Q. Stored Procedure(저장 프로시저)를 쓰면 SQL Injection에서 자유로운가?
A. 아니다. 프로시저 내부에서 `EXEC(@sql)`처럼 동적 SQL 문자열을 조립하면 동일하게 취약하다. 프로시저 자체가 안전한 것이 아니라, 프로시저 내부에서도 파라미터를 바인딩 방식으로 처리해야 안전하다.

### Q. Blind SQL Injection(특히 Time-based)은 데이터가 화면에 전혀 노출되지 않는데 어떻게 탐지·방어하는가?
A. 탐지 관점에서는 비정상적으로 느린 요청 패턴(예: 매 요청마다 응답 시간이 5초씩 증가)이 WAF(Web Application Firewall)나 APM 도구에서 이상 징후로 잡힌다. 방어는 근본적으로 In-band와 동일하게 파라미터 바인딩이며, 추가로 DB 커넥션에 쿼리 타임아웃을 짧게 설정해 Time-based 기법 자체의 효용을 낮추는 것도 완화책이 된다.

### Q. JPA의 `@Query(nativeQuery = true)`와 QueryDSL의 동적 쿼리 빌더는 안전성 측면에서 어떻게 다른가?
A. 안전성 기준은 쿼리 작성 도구가 아니라 입력값과 쿼리 구조의 분리다. 고정된 native SQL에 값을 바인딩하면 안전하고, Querydsl에서도 외부 입력을 사용자 정의 쿼리 구문에 넣으면 취약해질 수 있다. Querydsl JPA는 JPQL을 생성하므로 모든 backend가 직접 JDBC 바인딩을 강제한다는 설명도 맞지 않는다.

Querydsl 5.1.0에서 일반 조건은 생성된 경로의 `eq(input)`처럼 값을 따로 전달한다. 사용자 정의 구문이 필요하면 `Expressions`의 `stringTemplate`이나 `booleanTemplate`에 고정된 템플릿과 값 표현식을 각각 넘긴다. 요청 값으로 템플릿 본문을 조립하면 값과 구문의 경계가 사라진다. 열 이름처럼 바인딩할 수 없는 부분은 서버가 미리 정한 표현식에서 선택한다.

### Q. NoSQL(MongoDB 등)에서도 SQL Injection과 유사한 문제가 발생하는가?
A. 그렇다. NoSQL Injection이라 부르며, MongoDB의 경우 JSON 형태의 쿼리 연산자(`$where`, `$ne`, `$gt` 등)를 사용자 입력이 그대로 덮어쓸 수 있을 때 발생한다. 예를 들어 로그인 폼에서 `password` 필드에 `{"$ne": null}`을 주입하면 비밀번호 비교 조건을 무력화할 수 있다. 방어 원리는 동일하게 "입력값을 쿼리 구조와 분리"하는 것이며, Spring Data MongoDB의 Criteria API 사용, 입력 타입 강제 검증(문자열 필드에 객체/배열이 들어오지 못하게 막기)이 핵심이다.

### Q. WAF(Web Application Firewall)를 도입하면 애플리케이션 레벨의 파라미터 바인딩 작업을 생략해도 되는가?
A. 아니다. WAF는 알려진 패턴 등을 바탕으로 HTTP 요청을 검사하는 애플리케이션 계층의 심층 방어 수단이며, 인코딩 우회나 신종 페이로드에는 우회당할 수 있다. 애플리케이션 코드 수준의 파라미터 바인딩이 1차 방어선이고, WAF는 이를 대체하는 것이 아니라 보완하는 계층으로 취급해야 한다.

## 관련 개념
- [OWASP Top 10](OWASP%20Top%2010.md)
- [XSS와 CSRF 방어](XSS와%20CSRF%20방어.md)
- [RBAC와 ABAC 권한 모델](../인증과%20인가/RBAC와%20ABAC%20권한%20모델.md) — 값을 안전하게 바인딩한 뒤에도 요청자가 해당 주문을 읽을 권한이 있는지 확인한다.

## 참고 자료

- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — 값 바인딩·동적 구문 allowlist·stored procedure·최소 권한; 정상 파라미터를 이용한 무단 접근과 구분.
- [Java SE 25 PreparedStatement](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/PreparedStatement.html) — JDBC 파라미터 API.
- [MyBatis 3 Mapper XML](https://mybatis.org/mybatis-3/sqlmap-xml.html) — #{}/ ${} 처리.
- [Querydsl 5.1.0 Expressions](https://github.com/querydsl/querydsl/blob/QUERYDSL_5_1_0/querydsl-core/src/main/java/com/querydsl/core/types/dsl/Expressions.java) — Querydsl 5.1.0의 템플릿 문자열·표현식·상수 생성.
- [SerializerBase.handleTemplate](https://github.com/querydsl/querydsl/blob/QUERYDSL_5_1_0/querydsl-core/src/main/java/com/querydsl/core/support/SerializerBase.java) — Querydsl 5.1.0 템플릿 직렬화의 표현식·상수 처리.
