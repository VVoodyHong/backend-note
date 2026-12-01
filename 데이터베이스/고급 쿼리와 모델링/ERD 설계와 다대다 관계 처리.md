---
category: "데이터베이스/고급 쿼리와 모델링"
tags: ["database", "erd", "data-modeling", "many-to-many", "jpa", "schema-design"]
updated: 2026-12-01
---

# ERD 설계와 다대다 관계 처리

## 핵심 정의

ERD(Entity-Relationship Diagram, 개체-관계 다이어그램)는 학생·강좌 같은 개체와 그 사이에 몇 건의 관계가 성립할 수 있는지 나타낸다. 학생 한 명은 여러 강좌를 듣고 한 강좌에는 여러 학생이 등록한다. 이 다대다(N:M) 관계를 관계형 DB에 저장할 때는 연결 테이블(junction table)의 **행 하나를 수강 한 건**으로 삼는다.

## 동작 원리 / 구조

### 카디널리티 표기와 분해

```mermaid
erDiagram
    accTitle: 학생과 강좌에서 수강 한 건으로 이어지는 두 관계
    accDescr: 수강 행 하나는 학생 한 명과 강좌 하나를 가리킨다. 학생 한 명의 수강 행은 0건 이상이고, 한 강좌에 등록한 수강 행도 0건 이상이다.
    학생 ||--o{ 수강 : 신청
    강좌 ||--o{ 수강 : 등록
```

`||`는 정확히 하나, `o{`는 0개 이상을 뜻한다. 아래 수강 행에서는 학생 ID와 강좌 ID를 합친 쌍이 기본 키다.

| 학생 ID | 강좌 ID | 수강 관계 |
|---|---|---|
| 1 | 10 | 학생 1이 강좌 10 수강 |
| 1 | 20 | 같은 학생이 강좌 20도 수강 |
| 2 | 10 | 학생 2도 강좌 10 수강 |

두 열은 각각 반복될 수 있다. 같은 학생이 같은 강좌에 한 번만 등록할 수 있다면 `(1, 10)` 쌍의 두 번째 입력을 제약으로 막는다.

아래 DDL은 `student`와 `course`의 `id`가 각각 `BIGINT` 기본 키로 이미 생성된 스키마에서 실행한다. `enrollment`는 그 두 키를 외래키로 참조한다. 두 열을 하나의 복합 기본 키 `(student_id, course_id)`로 묶어 위 표의 세 조합을 허용하고, 이미 있는 `(1, 10)`을 다시 넣는 것은 막는다.

```sql
CREATE TABLE enrollment (
  student_id BIGINT NOT NULL,
  course_id  BIGINT NOT NULL,
  enrolled_at DATE NOT NULL DEFAULT (CURRENT_DATE),
  grade CHAR(1),
  PRIMARY KEY (student_id, course_id),
  FOREIGN KEY (student_id) REFERENCES student(id),
  FOREIGN KEY (course_id) REFERENCES course(id)
);
```

### 대리 키(surrogate key) vs 복합 자연 키(composite natural key)

연결 테이블의 PK를 두 FK의 조합(복합 키)으로 할지, 별도의 자체 증가 `id` 대리 키로 할지는 설계 선택이다.

| 비교 | 복합 키 | 대리 키 |
|---|---|---|
| 중복 방지 | PK로 보장 | 별도 UNIQUE |
| 수강 한 건을 참조할 때 | 학생·강좌 ID 두 열 | 수강 ID 한 열 |
| 자식의 FK | 두 열 참조 | 한 열 참조 |
| JPA 매핑 | 복합 ID | 단일 ID |

이 예에서 복합 키는 `(student_id, course_id)`, 대리 키는 `enrollment_id`다. JPA는 복합 ID를 `@EmbeddedId`나 `@IdClass`로 표현한다. 대리 키를 쓰더라도 같은 수강 관계의 중복을 막으려면 두 FK를 묶어 UNIQUE를 둔다.

연결 테이블 자체에 속성이 거의 없고(순수 연결) 하위 자식 테이블도 없다면 복합 키가 군더더기 없이 깔끔하다. 반면 연결 테이블이 그 자체로 의미 있는 엔티티(예: "수강 신청"이 취소/이력 관리 대상이 되는 경우)로 커지고 그 밑에 또 다른 자식 테이블이 붙는다면, 대리 키를 두는 편이 이후 확장에 유리하다.

### 다대다 그 자체가 아니라 "관계에 속성이 있는 경우"

연결 테이블에 `enrolled_at`, `grade`처럼 관계 자체에 속하는 속성이 있다면, 이 연결 테이블은 단순 매핑을 넘어 하나의 독립된 엔티티(예: "수강 신청")로 취급하는 것이 맞다. JPA에서는 이런 경우 `@ManyToMany` 대신 두 개의 `@ManyToOne`을 가진 별도 엔티티 클래스로 승격시켜 매핑하는 것이 사실상 표준 관행이다.

### FK가 보장하는 관계의 방향과 인덱스

외래키(Foreign Key, FK)는 자식 행이 가리키는 부모가 존재함을 검사한다. nullable FK는 참조 없는 자식 행을 허용하므로 필수 관계에는 NOT NULL도 필요하다. 자식 FK에 UNIQUE를 더하면 부모당 자식이 최대 하나가 되지만, 모든 부모에 자식이 반드시 하나씩 생기는 것은 아니다. 생성 흐름이나 별도 제약 설계 없이 이를 필수 1:1 관계라고 단정하지 않는다.

PostgreSQL 18의 복합 FK는 기본 `MATCH SIMPLE`에서 구성 컬럼 중 하나라도 NULL이면 참조 검사를 면제한다. `MATCH FULL`은 모두 NULL인 경우만 면제하고 NULL·비NULL 혼합은 거부한다. 연결 테이블의 두 ID를 모두 NOT NULL로 선언하면 이런 빈 관계를 피할 수 있다.

자식 FK 인덱스 생성도 제품마다 다르다. PostgreSQL 18은 FK 선언만으로 자식 인덱스를 만들지 않지만, MySQL 8.4 InnoDB는 FK 컬럼이 앞부분에 같은 순서로 오는 적절한 인덱스가 없으면 자동 생성한다. 위 `PRIMARY KEY(student_id, course_id)`에서 course 기준 조회·삭제 검사를 위한 역방향 인덱스를 검토하되, MySQL에서는 이미 자동 생성됐는지 먼저 확인한다. 참조 부모 삭제가 큰 자식 테이블을 반복 스캔하면 잠금 보유 시간이 늘어날 수 있다.

## 실무 관점

- **`@ManyToMany`를 피하는 이유**: JPA/Hibernate의 `@ManyToMany` 연관관계만으로는 연결 행의 추가 속성을 엔티티 필드로 매핑할 수 없고, 컬렉션 전체를 지우고 다시 쓰는 방식으로 갱신되는 경우가 많아 의도치 않은 대량 DELETE/INSERT가 발생하기 쉽다. 실무에서는 처음부터 연결 테이블을 명시적인 엔티티(예: `Enrollment`)로 만들고 두 방향 `@ManyToOne`으로 매핑하는 것을 기본값으로 삼는 경우가 많다.
- **인덱스 설계**: 연결 테이블에서 `(student_id, course_id)` 복합 PK를 두면 `student_id`로 시작하는 조회는 그 인덱스로 커버되지만, `course_id`만으로 자주 조회한다면 `course_id`로 시작하는 인덱스를 검토한다. PostgreSQL 18의 skip scan이 기존 복합 인덱스를 활용할 수도 있지만, 선두 열인 `student_id`의 종류가 많으면 반복 탐색 비용이 커져 다른 계획을 선택할 수 있다. 강좌별 수강생 목록을 읽는 실제 계획과 MySQL의 자동 FK 인덱스 존재 여부를 함께 확인한다.
- **삭제 정책**: 학생이나 강좌가 삭제될 때 연결 테이블 행을 어떻게 처리할지(`ON DELETE CASCADE` vs 애플리케이션에서 명시적 처리)를 설계 단계에서 결정해야 한다. `CASCADE`는 편리하지만 실수로 상위 엔티티를 지웠을 때 하위 이력까지 조용히 사라지는 위험이 있다.
- **ORM 삭제 전파의 대상**: Hibernate ORM 7.1의 `@ManyToMany(cascade = REMOVE)`와 REMOVE를 포함하는 `ALL`은 연결 행을 넘어 상대 엔티티에도 삭제를 전파한다. 학생 삭제로 공유 강좌까지 삭제하려 하면 다른 학생의 FK 때문에 실패하거나, 참조가 없으면 보존해야 할 강좌가 삭제될 수 있다. 학생 → 수강 신청의 소유 관계와 수강 신청 → 공유 강좌의 참조 관계를 구분하고, 연결 엔티티의 `@ManyToOne`에도 `ALL`을 무조건 복사하지 않는다. DB의 연결 테이블 FK에 둔 `ON DELETE CASCADE`와 ORM의 상대 엔티티 REMOVE 전파는 같은 동작이 아니다.

### 수강이 없는 학생까지 집계하기

수강 행은 위 세 건 그대로 두고 `student`에 ID 3인 학생만 추가한다. 학생별 수강 건수를 출력하려면 학생에서 출발해 수강 행을 왼쪽 외부 조인(left join)한다.

```sql
SELECT s.id, COUNT(e.course_id) AS courses
FROM student AS s
LEFT JOIN enrollment AS e ON e.student_id = s.id
GROUP BY s.id
ORDER BY s.id;
```

결과는 학생 1이 2건, 학생 2가 1건, 학생 3이 0건이다. 학생 3에게도 조인 결과는 한 행 남고 오른쪽 수강 열이 NULL로 채워진다. 여기서 `COUNT(*)`를 쓰면 그 행을 세어 1건이 된다. `COUNT(e.course_id)`는 실제 수강이 연결됐을 때만 값이 있는 열을 센다.

모든 학생에게 수강이 필수인지, 한 학생이 같은 강좌에 중복 등록할 수 있는지는 별개의 규칙이다. ERD와 실제 DDL을 대조할 때는 관계선 양 끝의 최소·최대 건수를 PK, FK, UNIQUE가 각각 어디까지 강제하는지 확인한다.

## 심화 Q&A

### Q. 학생 테이블에 강좌 FK 하나만 두면 어떤 수강 정보를 놓치는가?

학생 1의 `course_id`가 10일 때 20으로 바꾸면, 강좌 10에도 여전히 등록돼 있다는 사실이 사라진다. 연결 테이블에 `(1, 10)`과 `(1, 20)`을 별도 행으로 저장하면 두 수강을 그대로 유지하고, 성적이나 등록일도 각각의 수강 건에 기록할 수 있다.

### Q. 연결 테이블의 PK를 복합 키로 할지 대리 키로 할지 결정하는 실질적 기준은?
"이 연결 테이블을 참조하는 또 다른 테이블이 생길 가능성이 있는가"가 핵심 기준이다. 없다면 복합 키가 더 간결하고 유니크 제약도 자동으로 따라온다. 있다면(예: 수강 신청에 대한 성적 정정 이력, 결제 내역처럼 연결 테이블 자체가 부모가 되는 구조) 자식 테이블이 두 컬럼을 모두 FK로 받아야 하는 복잡함을 피하기 위해 대리 키를 쓰는 것이 유지보수에 유리하다.

### Q. `@ManyToMany`로 매핑된 컬렉션에 항목을 삭제했는데 SQL 로그에는 여러 개의 DELETE와 INSERT가 찍히는 이유는?
Hibernate는 컬렉션 변경을 감지하면 연결을 다시 동기화한다. 순서를 나타내는 인덱스가 없는 `List` 매핑 등에서는 기존 연결을 모두 지운 뒤 남은 항목을 다시 넣을 수 있다.

연결 하나의 변경에 많은 쓰기와 잠금이 생긴다면 연결 엔티티를 두고 `@OneToMany`와 `@ManyToOne`으로 관리한다. 이때 삭제할 연결 행을 직접 지정할 수 있다.

### Q. 삼항 관계(ternary relationship, 세 엔티티 간의 관계)는 연결 테이블 두 개로 표현할 수 있는가?
원래 개체를 둘씩 짝지어 보관하면 **같은 수강 건에 속한 세 값**을 잃을 수 있다. 위 수강 표에 학기를 추가하고, 다음 세 건만 실제로 등록됐다고 하자.

| 학생 | 강좌 | 학기 |
|---:|---:|---|
| 1 | 10 | 봄 |
| 1 | 20 | 가을 |
| 2 | 10 | 가을 |

학생·강좌, 학생·학기, 강좌·학기 조합을 각각 보관한 뒤 세 목록을 전부 조인해도 **학생 1의 가을 강좌 10**이 추가로 나온다. 학생 1은 강좌 10을 들은 적이 있고, 가을에 수강한 적도 있으며, 강좌 10은 가을에 열렸다. 하지만 이 세 사실은 서로 다른 등록 건에서 왔다.

한 학생의 같은 강좌 재수강을 학기로 구분한다면 수강 행에 세 FK를 두고 `(student_id, course_id, term_id)` 조합을 유일하게 유지할 수 있다.

### Q. 다대다 연결 테이블에 정규화를 적용하다가 오히려 조회 성능이 나빠지는 경우는 언제인가?
매번 두 엔티티의 이름/속성까지 함께 보여줘야 하는 목록 조회가 매우 빈번하고 트래픽이 큰 경우, 매번 세 테이블 조인(연결 테이블 + 양쪽 테이블)이 필요해 조회 비용이 누적될 수 있다. 이런 경우 자주 함께 보여지는 일부 컬럼(예: 강좌명)을 연결 테이블에 반정규화해 캐싱하듯 중복 저장하는 절충안을 쓰기도 한다. 다만 이는 원본 데이터가 바뀔 때 동기화 책임이 추가되는 트레이드오프를 수반하므로, 조회 성능 이득이 갱신 복잡도 증가를 상쇄할 만큼 명확할 때만 적용해야 한다. 자세한 트레이드오프는 [[정규화와 반정규화]] 참고.

### Q. 대용량 다대다 연결 테이블에서 특정 방향 조회(예: 특정 강좌의 수강생 수 세기)가 느릴 때 어떻게 접근해야 하는가?
먼저 조회 방향에 맞는 인덱스가 있는지 확인한다(위에서 언급한 `course_id` 단독/선두 인덱스). 인덱스가 있는데도 느리다면, 자주 필요한 집계값(예: 강좌별 수강생 수)을 실시간 계산 대신 카운터 컬럼으로 비정규화하고 트리거나 애플리케이션 트랜잭션에서 증분 갱신하는 방식을 검토할 수 있다. 다만 카운터 컬럼은 갱신 시 잠금 경합(hot row)을 유발할 수 있어, 트래픽이 매우 높다면 비동기 집계나 캐시 계층(Redis 등)으로 분리하는 것도 고려 대상이다.

## 관련 개념
- [정규화와 반정규화](../관계형%20DB%20기초/정규화와%20반정규화.md)
- [CTE 공통 테이블 표현식](CTE%20공통%20테이블%20표현식.md)
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md)
- [NoSQL 데이터 모델 비교](../NoSQL/NoSQL%20데이터%20모델%20비교.md)

## 참고 자료

- [PostgreSQL 19 조인](https://www.postgresql.org/docs/19/queries-table-expressions.html#QUERIES-JOIN) · [집계 함수](https://www.postgresql.org/docs/19/functions-aggregate.html) — LEFT JOIN의 미일치 행과 COUNT의 NULL 처리.

- [Database System Concepts 7판, E-R 모델](https://www.db-book.com/slides-dir/PDF-dir/ch6.pdf) — 다항 관계와 이항 관계로 바꿀 때 보존해야 하는 제약.
- [PostgreSQL 18 Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) — 복합 PK·FK·UNIQUE·다대다 연결 테이블·삭제 정책, nullable·MATCH FULL과 자식 인덱스 비자동 생성.
- [Hibernate ORM 7.1 User Guide](https://docs.hibernate.org/orm/7.1/userguide/html_single/) — 7.1.36.Final의 Many-to-many 절에서 연결 엔티티·컬렉션 삭제 SQL과 REMOVE/ALL 전파 범위, `@OnDelete` 절에서 FK의 DB 수준 삭제와 ORM 상태 전파를 설명한다.
- [PostgreSQL 18 Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) — 선두 열 제약과 skip scan이 반복 검색을 선택하는 조건.
- [MySQL 8.4 Foreign Key Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html) — InnoDB FK의 인덱스 순서와 자동 생성.
