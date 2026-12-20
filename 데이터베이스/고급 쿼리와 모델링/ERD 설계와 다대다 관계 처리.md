---
category: "데이터베이스/고급 쿼리와 모델링"
tags: ["database", "erd", "data-modeling", "many-to-many", "jpa", "schema-design"]
aliases: ["Entity-Relationship Diagram"]
updated: 2026-12-20
---

# ERD 설계와 다대다 관계 처리

## 핵심 정의

ERD(Entity-Relationship Diagram, 개체-관계 다이어그램)는 학생·강좌 같은 개체와 그 사이에 몇 건의 관계가 성립할 수 있는지 나타낸다. [[#Q. 학생 테이블에 강좌 FK 하나만 두면 어떤 수강 정보를 놓치는가?|학생 한 명은 여러 강좌를 듣고]] 한 강좌에는 여러 학생이 등록한다. 이 다대다(N:M) 관계를 관계형 DB에 저장할 때는 연결 테이블(junction table)의 **행 하나를 수강 한 건**으로 삼는다.

## 동작 원리 / 구조

### 카디널리티 표기와 분해

```mermaid
erDiagram
    accTitle: 학생과 강좌에서 수강 한 건으로 이어지는 두 관계
    accDescr: 수강 행 하나는 학생 한 명과 강좌 하나를 가리킨다. 학생 한 명의 수강 행은 0건 이상이고, 한 강좌에 등록한 수강 행도 0건 이상이다.
    학생 ||--o{ 수강 : 신청
    강좌 ||--o{ 수강 : 등록
```

수강 한 건은 학생 한 명과 강좌 하나를 가리킨다(`||`). 반대로 학생 한 명이나 강좌 하나에 연결된 수강은 0건 이상이다(`o{`). 아래 표에서 학생 ID와 강좌 ID의 쌍이 기본 키다.

| 학생 ID | 강좌 ID | 수강 관계 |
|---|---|---|
| 1 | 10 | 학생 1이 강좌 10 수강 |
| 1 | 20 | 같은 학생이 강좌 20도 수강 |
| 2 | 10 | 학생 2도 강좌 10 수강 |

두 열은 각각 반복될 수 있다. 같은 학생이 같은 강좌에 한 번만 등록할 수 있다면 `(1, 10)` 쌍의 두 번째 입력을 제약으로 막는다.

PostgreSQL 19 또는 MySQL 8.4.13 InnoDB의 빈 연습용 스키마에서 위 세 건을 만든다. 기본 키(Primary Key, PK)는 두 열을 묶는다. 외래키(Foreign Key, FK)는 학생과 강좌를 하나씩 가리키므로 각각 따로 선언한다.

```sql
CREATE TABLE student (id BIGINT PRIMARY KEY);
CREATE TABLE course (id BIGINT PRIMARY KEY);
INSERT INTO student VALUES (1), (2);
INSERT INTO course VALUES (10), (20);

CREATE TABLE enrollment (
  student_id BIGINT NOT NULL,
  course_id  BIGINT NOT NULL,
  enrolled_at DATE NOT NULL DEFAULT (CURRENT_DATE),
  grade CHAR(1),
  PRIMARY KEY (student_id, course_id),
  FOREIGN KEY (student_id) REFERENCES student(id),
  FOREIGN KEY (course_id) REFERENCES course(id)
);

INSERT INTO enrollment (student_id, course_id)
VALUES (1, 10), (1, 20), (2, 10);
```

### 대리 키(surrogate key) vs 복합 자연 키(composite natural key)

성적 정정 이력이나 결제에서 수강 한 건을 어떻게 가리킬지 비교한다. 자바 객체와 테이블을 연결하는 [[JPA 영속성 컨텍스트|JPA]]에서는 이 키를 수강 객체의 식별자로 쓴다.

| 비교 | 복합 키 | 대리 키 |
|---|---|---|
| 중복 방지 | PK로 보장 | 별도 UNIQUE |
| 수강 한 건을 참조할 때 | 학생·강좌 ID 두 열 | 수강 ID 한 열 |
| JPA 매핑 | 복합 ID | 단일 ID |

복합 키 `(student_id, course_id)`에 학기까지 넣으면 성적 정정 이력도 세 열로 수강을 참조한다. 대리 키 `enrollment_id`를 쓰면 참조는 한 열로 유지되지만, 중복 수강을 막을 열 조합에는 별도 `UNIQUE`가 필요하다. JPA에서 복합 ID는 `@EmbeddedId`나 `@IdClass`로 표현한다.

### 성적은 어느 개체에 속하는가?

학생 1이 강좌 10에서는 A, 강좌 20에서는 B를 받았다면 학생의 속성 하나에 두 성적을 담기 어렵다. 강좌 10에서도 학생 1과 2의 성적이 다를 수 있다. `grade`와 `enrolled_at`은 **수강 한 건**에 속한다.

JPA의 `@ManyToMany`만 쓰면 연결 행의 추가 속성을 엔티티 필드로 다룰 수 없다. 수강을 `Enrollment` 엔티티로 만들고 학생·강좌를 각각 `@ManyToOne`으로 참조하면 수강별로 성적을 기록할 수 있다. 앞서 본 두 PK 방식 모두 이 구조에 쓸 수 있다.

### FK가 보장하는 관계의 방향과 인덱스

수강의 `student_id`에 FK와 `NOT NULL`을 두면 **모든 수강에 학생이 한 명** 있어야 한다. FK만 두고 `NULL`을 허용하면 학생을 지정하지 않은 행도 넣을 수 있다.

반대 방향은 어떨까? `student_id`에 `UNIQUE`까지 더하면 한 학생이 등록할 수 있는 수강은 최대 한 건으로 줄어든다. 그래도 학생만 등록하고 수강을 한 건도 만들지 않는 경우는 허용한다.

PostgreSQL 18의 복합 FK는 기본 `MATCH SIMPLE`에서 구성 컬럼 중 하나라도 NULL이면 참조 검사를 면제한다. `MATCH FULL`은 모두 NULL인 경우만 면제하고 NULL·비NULL 혼합은 거부한다. 연결 테이블의 두 ID를 모두 NOT NULL로 선언하면 이런 빈 관계를 피할 수 있다.

#### 개설 강좌를 아직 정하지 않은 수강 초안

초안이 `(course_id, term_id)` 두 열로 개설 강좌를 참조한다고 하자. 강좌 20은 가을에만 열린다. 두 열을 비운 초안과 가을의 강좌 20을 선택한 초안을 넣고, 강좌 20만 고른 초안 `(20, NULL)`을 추가했다.

| 초안의 제약 | `(20, NULL)` 추가 |
|---|---|
| PostgreSQL 19·MySQL 8.4 기본 복합 FK | 허용 |
| PostgreSQL 19의 `MATCH FULL` | 거부 |
| MySQL 8.4의 `MATCH FULL` 선언 | 허용 |
| MySQL 8.4의 기본 복합 FK와 `CHECK` | 거부 |

기본 복합 FK는 초안 3건을 모두 허용한다. 두 열을 기준으로 초안과 개설 강좌를 `LEFT JOIN`하면 초안은 모두 남지만 실제 강좌와 일치하는 초안은 1건뿐이다.

두 열을 함께 채우거나 비우게 하려면 PostgreSQL에서는 `MATCH FULL`을 쓴다. MySQL에서는 기본 FK에 `CHECK ((course_id IS NULL) = (term_id IS NULL))`을 추가한다.

#### MySQL에서 외래키 검사를 다시 켠 직후

MySQL 8.4.13 InnoDB에서 [[#카디널리티 표기와 분해|기존 수강 예제]]의 학생 1·2와 강좌 10·20을 그대로 사용했다. 학생 99는 없다. 같은 연결에서 `foreign_key_checks`만 바꿔 학생 99의 수강을 넣고 읽었다.

| 세션의 검사 설정 | 수강 행과 동작 | 결과 |
|---|---|---|
| `1` | `(99, 10)` 삽입 | `1452` 오류 |
| `0` | 같은 행 삽입 | 성공 |
| 다시 `1` | 기존 `(99, 10)` 조회 | 행이 남아 있음 |
| 다시 `1` | 새 `(99, 20)` 삽입 | `1452` 오류 |

`SET SESSION foreign_key_checks=1`로 돌아오면 새 쓰기를 검사한다. 앞서 넣은 행은 재검사하지 않아, `enrollment`에서 `student`로 `LEFT JOIN`하고 `student.id IS NULL`을 조건으로 조회하자 `(99, 10)`이 나왔다. 이관 후에는 검사 설정과 함께 기존 행의 참조도 확인한다.

#### 자식 FK 열의 인덱스

위 연결 테이블을 만든 직후 PostgreSQL 19의 `pg_indexes`에는 `(student_id, course_id)` 기본 키 인덱스만 있었다. MySQL 8.4.13 InnoDB의 `SHOW INDEX FROM enrollment`에는 `course_id` 인덱스도 있었다. InnoDB는 자식 FK 열이 같은 순서로 앞에 오는 인덱스가 없으면 하나 만든다.

학생 1의 수강 목록은 기본 키의 첫 열로 찾는다. 반대 방향인 강좌 10의 수강생 조회나 강좌 삭제 시 참조 검사에는 `course_id`로 시작하는 인덱스가 유리할 수 있다. PostgreSQL 18부터 기존 복합 인덱스에서 건너뛰기 스캔(skip scan)을 선택할 수도 있지만 선두 열의 고유값이 많으면 반복 탐색 비용이 커진다. 인덱스를 추가하기 전에 현재 인덱스와 실제 실행 계획을 확인한다.

## 실무 관점

### 학생을 지우면 강좌도 사라지는가?

별도 연습용 스키마에서 위 FK 중 `REFERENCES student(id)` 뒤에만 `ON DELETE CASCADE`를 붙였다. PostgreSQL 19와 MySQL 8.4.13에서 학생 1을 삭제한 결과가 같았다.

| 테이블 | 삭제 후 남은 행 |
|---|---|
| 학생 | 2 |
| 수강 | (2, 10) |
| 강좌 | 10, 20 |

학생 1의 수강 두 건만 함께 지워져 학생 2가 듣는 강좌 10도, 수강생이 없어진 강좌 20도 남았다. 수강 이력 보존이 필요하다면 부모 삭제 시 이력이 함께 사라져도 되는지 먼저 정한다.

Hibernate ORM 7.1의 `@ManyToMany(cascade = REMOVE)`나 `ALL`은 상대 엔티티인 **강좌**까지 삭제를 전파할 수 있다. 강좌 10은 학생 2의 FK 때문에 삭제가 실패할 수 있고, 20은 보존해야 해도 삭제될 수 있다. 연결 엔티티의 `@ManyToOne`에도 같은 전파 설정을 그대로 복사하지 않는다.

### 수강이 없는 학생까지 집계하기

삭제 실습을 한 스키마에서 [[#카디널리티 표기와 분해|처음 수강 세 건을 넣은 스키마]]로 돌아간다. `INSERT INTO student VALUES (3)`으로 수강이 없는 학생을 한 명 추가하고 수강 건수와 조인 결과 행 수를 비교한다.

```sql
SELECT s.id, COUNT(e.course_id) AS courses, COUNT(*) AS joined_rows
FROM student AS s
LEFT JOIN enrollment AS e ON e.student_id = s.id
GROUP BY s.id
ORDER BY s.id;
```

| 학생 ID | `courses` | `joined_rows` |
|---:|---:|---:|
| 1 | 2 | 2 |
| 2 | 1 | 1 |
| 3 | 0 | 1 |

학생 3의 조인 결과에는 오른쪽 수강 열이 NULL인 행 하나가 남는다. `COUNT(*)`는 이 행도 세고, `COUNT(e.course_id)`는 값이 있는 수강 열만 세므로 학생 3의 수강 건수는 0이다.

#### 전체 학생을 유지하며 강좌 20만 세기

학생 1은 강좌 10과 20을, 학생 2는 강좌 10만 듣는다. 학생 3은 수강한 강좌가 없다. PostgreSQL 19.0에서 위 쿼리에 강좌 20만 세는 조건을 추가했다.

| 위 쿼리에 추가한 조건 | 학생별 수강 건수 |
|---|---|
| `ON`에 `AND e.course_id = 20` | 1번 1건 · 2번 0건 · 3번 0건 |
| `WHERE e.course_id = 20` | 1번 1건 |

`ON`에서 강좌 20을 찾으면 2번과 3번 모두 일치하는 수강이 없어 수강 열이 NULL인 행으로 남는다. `WHERE`에서 강좌 20을 고르면 조인을 마친 뒤 행을 거른다.

이번에는 조건을 `WHERE e.course_id = 20 OR e.course_id IS NULL`로 바꾼다.

<details>
<summary>2번과 3번 학생도 모두 결과에 남을까?</summary>
<p><strong>1번 1건, 3번 0건</strong>만 남는다. 3번에게는 수강 열이 <code>NULL</code>인 행이 생긴다. 2번은 이미 강좌 10과 연결됐다. 그 행이 <code>WHERE</code>에서 빠져도 <code>NULL</code> 행이 새로 생기지 않는다.</p>
</details>

모든 학생에게 수강이 필수인지, 한 학생이 같은 강좌에 중복 등록할 수 있는지는 별개의 규칙이다. ERD와 실제 테이블 정의를 대조할 때는 관계선 양 끝의 최소·최대 건수를 PK, FK, UNIQUE가 각각 어디까지 강제하는지 확인한다.

## 심화 Q&A

### Q. 학생 테이블에 강좌 FK 하나만 두면 어떤 수강 정보를 놓치는가?

학생 1의 `course_id`가 10일 때 20으로 바꾸면, 강좌 10에도 여전히 등록돼 있다는 사실이 사라진다. 연결 테이블에 `(1, 10)`과 `(1, 20)`을 별도 행으로 저장하면 두 수강을 그대로 유지하고, 성적이나 등록일도 각각의 수강 건에 기록할 수 있다.

### Q. `@ManyToMany`에서 수강 하나를 삭제했는데 왜 `INSERT`도 실행될까?
순서를 나타내는 인덱스가 없는 `List` 매핑 등에서는 Hibernate가 그 학생의 수강 연결을 모두 지운 뒤 남은 연결을 다시 `INSERT`할 수 있다.

연결 하나의 변경에 많은 쓰기와 잠금이 생긴다면 연결 엔티티를 두고 `@OneToMany`와 `@ManyToOne`으로 관리한다. 이때 삭제할 연결 행을 직접 지정할 수 있다.

### Q. 학생·강좌·학기를 두 개씩 짝지어 저장해도 될까?
학생·강좌·학기의 삼항 관계(ternary relationship)를 쌍으로 나누면 **같은 수강 건에 속한 세 값**을 잃을 수 있다. 가능한 쌍을 세 표에 모두 저장한 경우에도 같은 문제가 생긴다. 위 수강 표에 학기를 추가하고, 다음 세 건만 실제로 등록됐다고 하자.

| 학생 | 강좌 | 학기 |
|---:|---:|---|
| 1 | 10 | 봄 |
| 1 | 20 | 가을 |
| 2 | 10 | 가을 |

학생·강좌, 학생·학기, 강좌·학기 조합을 각각 보관한 뒤 세 목록을 전부 조인해도 **학생 1의 가을 강좌 10**이 추가로 나온다. 학생 1은 강좌 10을 들은 적이 있고, 가을에 수강한 적도 있으며, 강좌 10은 가을에 열렸다. 하지만 이 세 사실은 서로 다른 등록 건에서 왔다.

한 학생의 같은 강좌 재수강을 학기로 구분한다면 `(student_id, course_id, term_id)`를 유일하게 두어 같은 학기의 중복 수강을 막는다. 수강 행의 `student_id`는 학생을 참조하고, 개설 여부는 `offering(course_id, term_id)`를 함께 가리키는 복합 FK로 검사한다. ^offering-composite-fk

위 표의 강좌·학기 조합만 개설됐다고 하자. PostgreSQL 19와 MySQL 8.4.13에서 학생 2의 봄 강좌 20을 넣어 봤다. 학생 2, 강좌 20, 봄 학기를 각각 참조하는 세 FK는 입력을 허용했다. 강좌·학기 복합 FK에서는 봄에 열린 강좌 20이 없으므로 입력을 거부했다.

### Q. 조회를 줄이려고 강좌명을 수강 행에 복사해도 될까?
현재 강좌명을 복사하면 이름을 바꿀 때 수강 행도 모두 고쳐야 한다. 학생·수강·강좌 세 테이블을 조인하는 비용을 측정하고 복사본을 유지할 비용과 비교한다.

성적표에 **수강 당시 강좌명**을 보존하는 목적이라면 이름이 바뀌어도 그 값을 유지한다. [[정규화와 반정규화#정규화 단계 요약|현재 상품 정보와 결제 당시 단가]]도 같은 기준으로 구분한다.

### Q. 강좌별 수강생 수를 미리 집계할 때 재수강은 어떻게 셀까?
학생 수를 구할 때는 같은 학생의 재수강을 한 번만 센다. 앞의 세 수강 건에 학생 1의 가을 강좌 10을 실제로 추가하고 PostgreSQL 19와 MySQL 8.4.13에서 비교했다.

| 강좌 10의 집계 | 추가 전 | 추가 후 |
|---|---:|---:|
| 등록 건수 `COUNT(*)` | 2 | 3 |
| 학생 수 `COUNT(DISTINCT student_id)` | 2 | 2 |

학생 수를 구하면서 등록할 때마다 카운터에 1을 더하면 재수강을 중복으로 센다. [[#자식 FK 열의 인덱스|강좌 ID가 앞에 오는 인덱스]]를 확인하고, 그래도 느리면 첫 등록과 마지막 취소를 구별해 집계할 수 있는지 본다. 동시에 많은 수강생이 한 카운터를 갱신해 잠금이 몰린다면 허용 지연에 따라 비동기 집계도 검토한다.

## 관련 개념
- [정규화와 반정규화](../관계형%20DB%20기초/정규화와%20반정규화.md)
- [CTE 공통 테이블 표현식](CTE%20공통%20테이블%20표현식.md)
- [인덱스 설계 전략](../쿼리%20성능%20최적화/인덱스%20설계%20전략.md)
- [실행 계획 읽는 법](../관계형%20DB%20기초/실행%20계획%20읽는%20법.md) — 강좌명을 수강 행에 복사하기 전에 조인 단계마다 읽는 행 수를 확인한다.

## 참고 자료

- [PostgreSQL 18 Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) · [PostgreSQL 19 Constraints](https://www.postgresql.org/docs/19/ddl-constraints.html) — 복합 PK·FK·UNIQUE·다대다 연결 테이블·삭제 정책, nullable·MATCH FULL과 자식 인덱스 비자동 생성.
- [MySQL 8.4 FOREIGN KEY Constraints](https://dev.mysql.com/doc/refman/8.4/en/constraint-foreign-key.html) · [CHECK Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html) — `MATCH` 구문, 복합 참조의 기본 NULL 처리와 행 단위 검사.
- [MySQL 8.4 foreign_key_checks](https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/server-system-variables.html#sysvar_foreign_key_checks) — 세션별 검사 설정과 재활성화 시 기존 행의 처리.
- [PostgreSQL 18 Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html) — 선두 열 제약과 skip scan이 반복 검색을 선택하는 조건.
- [MySQL 8.4 Foreign Key Constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html) — InnoDB FK의 인덱스 순서와 자동 생성.
- [PostgreSQL 19 조인](https://www.postgresql.org/docs/19/queries-table-expressions.html#QUERIES-JOIN) · [집계 함수](https://www.postgresql.org/docs/19/functions-aggregate.html) — LEFT JOIN에서 `ON`과 `WHERE`가 미일치 행에 미치는 영향, COUNT의 NULL 처리.
- [PostgreSQL 19 집계 표현식](https://www.postgresql.org/docs/19/sql-expressions.html#SYNTAX-AGGREGATES) · [MySQL 8.4 집계 함수](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html#function_count-distinct) — 등록 행 수와 중복을 뺀 학생 수의 집계.
- [Hibernate ORM 7.1 User Guide](https://docs.hibernate.org/orm/7.1/userguide/html_single/) — 7.1.36.Final의 Many-to-many 절에서 연결 엔티티·컬렉션 삭제 SQL과 REMOVE/ALL 전파 범위, `@OnDelete` 절에서 FK의 DB 수준 삭제와 ORM 상태 전파를 설명한다.
- [Database System Concepts 7판, E-R 모델](https://www.db-book.com/slides-dir/PDF-dir/ch6.pdf) — 다항 관계와 이항 관계로 바꿀 때 보존해야 하는 제약.
