---
category: "보안/인증과 인가"
tags: ["security", "authorization", "rbac", "abac", "access-control"]
aliases: ["RBAC", "ABAC", "역할 기반 접근 제어", "속성 기반 접근 제어"]
updated: 2026-12-20
---

# RBAC와 ABAC 권한 모델

## 핵심 정의
역할 기반 접근 제어(Role-Based Access Control, RBAC)는 지출 승인 같은 권한(permission)을 역할(role)에 묶고 사용자에게 역할을 부여한다. 여러 사용자가 같은 역할을 맡을 수 있고 한 사용자가 여러 역할을 가질 수도 있다.

속성 기반 접근 제어(Attribute-Based Access Control, ABAC)는 사람·대상·동작·환경의 속성(attribute)을 정책과 대조한다. **관리자에게 승인 권한이 있는지**는 역할로 판단한다. **이 관리자가 지금 이 지출을 승인할 수 있는지**는 [[#역할은 같지만 요청 조건이 달라지는 경우|부서·금액·시각]]까지 확인한다.

두 모델은 [[세션 기반 인증과 토큰 기반 인증 비교#주문 조회에서 서버는 무엇을 확인하는가?|요청자의 신원을 확인]]한 뒤 허용할 동작을 정하는 인가(authorization)에 함께 쓸 수 있다.

## 동작 원리 / 구조

### 지출을 승인할 역할과 조건

재무팀 관리자가 17:59에 같은 팀의 지출 42를 승인하려 한다. 금액은 90, 승인 한도는 100이다. 둘 다 같은 통화의 최소 단위로 표시한다. 승인 시간은 09:00부터 18:00 직전까지다. 요청 시각만 18:00으로 바꾸면 어디에서 멈출까?

```mermaid
---
config:
  flowchart:
    rankSpacing: 27
    nodeSpacing: 23
---
flowchart TD
    accTitle: 재무팀 관리자의 지출 승인을 판정하는 순서
    accDescr: 역할에 승인 권한이 없으면 속성을 읽기 전에 거절한다. 권한이 있어도 사용자 속성이나 지출이 없으면 거절한다. 같은 부서, 한도 이내, 09시 이상 18시 미만을 모두 만족하면 승인한다.
    R["재무팀의 지출 승인 요청"] --> RB{"역할에 승인 권한?"}
    RB -->|아니요| X["거절"]
    RB -->|예| F{"사용자 속성과<br/>지출을 찾았나?"}
    F -->|아니요| X
    F -->|예| AB{"같은 부서<br/>한도 이내<br/>승인 시간 안"}
    AB -->|모두 충족| A["승인 실행"]
    AB -->|아니요| X
```

Spring Security 7.2.1의 기본 접두사를 쓰면 `hasRole('MANAGER')`는 인증 객체의 권한(`GrantedAuthority`) 중 `ROLE_MANAGER`가 있는지 검사한다. 역할 계층을 적용하면 [[#Q. 역할 계층(Role Hierarchy)을 도입할 때 주의할 점은?|상위 역할이 물려받은 권한]]도 이 검사를 통과할 수 있다.

다음 `@PreAuthorize`를 서비스의 `approveExpense(Long expenseId)`에 붙인다. 설정 클래스에서 `@EnableMethodSecurity`를 켜고 스프링 빈 `expensePolicy`를 등록한다. `#expenseId`를 해석할 수 있게 Java 컴파일 옵션 `-parameters`를 주거나 메서드 인자에 `@P("expenseId")`를 붙인다.

```java
@PreAuthorize("hasRole('MANAGER') and " +
        "@expensePolicy.canApprove(authentication, #expenseId)")
```

정책 결정 지점(Policy Decision Point, PDP)인 `expensePolicy` 빈은 사용자의 부서·한도와 지출의 부서·금액을 대조한다. `clock`은 업무 시간대로 설정하고, `attributeService`와 `expenseRepository`는 사용자 속성과 지출을 조회한다.

```java
// 단일 테넌트 예시. getUser는 등록된 속성이 없으면 null을 반환한다.
public boolean canApprove(Authentication auth, Long expenseId) {
    UserAttributes user = attributeService.getUser(auth.getName());
    Expense expense = expenseRepository.findById(expenseId).orElse(null);
    if (user == null || expense == null) {
        return false;
    }
    boolean sameDept = user.getDept() != null
            && user.getDept().equals(expense.getDept());
    boolean withinLimit = expense.getAmount() <= user.getApprovalLimit();
    LocalTime now = LocalTime.now(clock); // 정책 시간대의 Clock을 주입
    boolean businessHours = !now.isBefore(LocalTime.of(9, 0))
            && now.isBefore(LocalTime.of(18, 0));
    return sameDept && withinLimit && businessHours;
}
```

### 역할은 같지만 요청 조건이 달라지는 경우

재무팀의 지출 42는 금액이 90이고 관리자의 한도는 100이다. 스프링의 [[Method Security와 CSRF 방어#Method Security|서비스 프록시]]를 통해 `approveExpense(42L)`을 호출하면서 역할과 시각을 바꿨다. 시각은 `Clock.fixed`로 `Asia/Seoul` 기준에 맞췄고, 마지막에는 지출 42가 없을 때를 확인했다.

| 지출 승인 요청 | `canApprove` 호출 | 승인 실행 |
| --- | ---: | --- |
| 일반 직원 · 42 · 17:59 | 0회 | 거부 |
| `MANAGER` · 42 · 17:59 | 1회 | 실행 |
| `MANAGER` · 42 · 18:00 | 1회 | 거부 |
| `MANAGER` · 존재하지 않는 지출 · 17:59 | 1회 | 거부 |

일반 직원은 역할 검사에서 멈춰 지출 속성을 읽지 않았다. 관리자는 **09:00부터 18:00 직전까지** 같은 부서의 지출을 **한도 100까지** 승인할 수 있다. 금액 100은 08:59에 거부되고 09:00에 승인됐다. 같은 09:00에 금액을 101로 올리거나 다른 부서의 지출 90을 고르면 거부됐다.

## 실무 관점

- **역할 폭발**(Role Explosion)은 부서·지역·금액별 역할 조합이 늘어나 어떤 권한을 누구에게 주었는지 파악하기 어려워지는 문제다. 직무와 별개로 자주 바뀌는 조건은 정책으로 옮긴다.
- **최소 권한**을 적용할 때는 직접 받은 역할과 계층으로 물려받은 역할을 모두 확인한다. 운영 계정에서 불필요한 관리자 권한도 정리한다.
- **감사 로그**에는 승인 주체, 지출 ID와 버전, 적용한 정책 버전과 판단 결과를 남긴다. 정책에서 거절한 요청과 속성을 불러오지 못한 요청을 구분한다.

### 승인하기 전에 금액이 달라지면?

이제 여러 테넌트가 같은 테이블을 쓴다. A와 B에 각각 지출 42가 있고, 둘 다 금액 90, 상태 `PENDING`, 버전 3이다. 테넌트 A의 관리자가 한도 100으로 정책 검사를 통과했다. 그사이 다른 트랜잭션이 A의 금액만 120으로 바꾸고 버전을 4로 올렸다. 아직 커밋하지 않았다.

PostgreSQL 19.0의 `READ COMMITTED`에서 승인 요청이 다음 SQL을 실행했다. 승인할 행은 인증한 사용자의 테넌트와 지출 번호로 찾고, 상태와 버전이 검사 당시와 같은지 확인한다.

```sql
UPDATE expenses
SET status = 'APPROVED', version = version + 1
WHERE tenant_id = 'A' AND id = 42
  AND status = 'PENDING' AND version = 3
RETURNING status, version;
```

승인 요청은 금액을 수정한 트랜잭션이 끝날 때까지 기다렸다.

<details>
<summary>버전 3을 조건으로 승인하면 금액 수정이 커밋될 때와 롤백될 때 각각 몇 행이 바뀔까?</summary>
<table>
<thead><tr><th>금액 수정</th><th>승인한 행</th><th>A의 금액과 상태</th></tr></thead>
<tbody>
<tr><td>커밋</td><td>0행</td><td>120 · <code>PENDING</code></td></tr>
<tr><td>롤백</td><td>1행</td><td>90 · <code>APPROVED</code></td></tr>
</tbody>
</table>
<p><strong>두 결과 모두 버전은 4다.</strong> 수정이 커밋되면 바뀐 행에서 <code>version = 3</code>이 성립하지 않는다. 수정이 롤백되면 승인 요청이 원래 행을 갱신하면서 버전을 4로 올린다. 테넌트 B의 지출 42는 두 경우 모두 <code>PENDING</code>·버전 3으로 남았다.</p>
<p>0행은 조건을 만족한 행이 없다는 뜻이다. 이미 승인됐거나 조회 범위 밖이어도 결과는 같다. 다시 처리하려면 최신 값으로 정책을 평가한다. 금액 120이면 한도 100을 넘으므로 거절한다.</p>
</details>

이 조건부 갱신은 금액처럼 판단에 사용한 행 속성이 바뀔 때마다 버전도 올라간다는 전제가 있다. 다른 방법은 같은 트랜잭션에서 대상 행을 잠그고 최신 속성을 확인한 뒤 승인하는 것이다. 관리자의 한도·역할이나 정책 버전은 별도로 바뀔 수 있으므로 그 변경의 반영 시점도 정한다.

### 정책 판단 결과를 캐시할 때의 경계

지출 42를 승인할 수 있는지 확인한 뒤 허용 결과를 60초 동안 저장한다고 하자. 업무 종료 시각까지 2초만 남았다면 언제까지 재사용할 수 있을까?

```text
17:59:58  승인 허용
18:00:00  업무 종료 · 허용 만료
18:00:58  고정 60초라면 만료
```

이 요청의 허용 결과는 **늦어도 18:00에 만료**시킨다. 그 전에도 지출 금액이나 관리자의 역할이 바뀌면 다시 판단한다. 역할은 그대로여도 대상·동작·시각이 다르면 허용 여부가 바뀐다.

- 판단 결과를 캐시한다면 주체·자원·행위·환경과 정책 버전을 구분한다. 계정 정지뿐 아니라 문서 소유권·등급·테넌트가 바뀌어도 이전 허용 결과를 다시 쓸 수 있는지 확인한다.
- 정책 집행 지점(Policy Enforcement Point, PEP)은 정책 결정 지점(PDP)의 결과대로 실행을 허용하거나 막는다. 단건 API뿐 아니라 검색·내보내기·일괄 처리에서도 각 항목을 요청자가 볼 수 있는 범위로 제한한다.
- 정책·속성을 조회하지 못한 요청은 실행하지 않는다. 이런 기본 거부와 매 요청의 인가 검사는 OWASP의 권고다. 캐시 무효화는 사용하는 정책 엔진과 앱에서 따로 확인한다.

## 심화 Q&A

### Q. 승인 한도가 다른 관리자를 별도 역할로 나눠야 할까?
같은 직무에서 한도만 다르면 한도를 사용자 속성으로 둘 수 있다. 지출 42의 금액을 120으로 바꿨다. 같은 재무팀 관리자가 17:59에 승인할 때 한도를 바꿔 비교했다. 한도 100인 관리자는 거절됐고 200인 관리자는 승인했다. 한도 등 사용자 속성을 찾지 못한 경우에는 같은 `MANAGER`여도 승인하지 않았다.

### Q. 역할 계층(Role Hierarchy)을 도입할 때 주의할 점은?
하위 역할에 추가할 권한을 상위 역할에도 줘야 하는지 확인한다. 지출 42의 금액을 다시 **90**으로 두고 한도 100을 적용했다. Spring Security 7.2.1에서 `ROLE_ADMIN`만 직접 받은 재무팀 직원의 승인 결과다.

| 설정과 요청 시각 | 속성 검사 | 승인 |
|---|---|---|
| 계층 없음 · 17:59 | 건너뜀 | 거부 |
| 계층 적용 · 17:59 | 통과 | 실행 |
| 계층 적용 · 18:00 | 업무 시간 밖 | 거부 |

역할 이름만으로는 상하 관계가 생기지 않는다. 계층을 적용한 두 행에는 `RoleHierarchyImpl.fromHierarchy("ROLE_ADMIN > ROLE_MANAGER")`로 만든 빈을 등록했다. `ADMIN`은 `MANAGER` 권한을 물려받아도 속성 검사를 통과해야 한다.

### Q. 여러 앱이 같은 ABAC 정책을 쓰면 어디서 배포하고 평가할까?
정책을 한 곳에서 배포해도 각 앱 가까이에서 평가할 수 있다. 주문과 결제 서비스가 지출 승인 규칙을 직접 구현하는 경우와 정책 엔진인 Open Policy Agent(OPA)에 판단을 맡기는 경우를 비교해 보자.

| 배치 방식 | 규칙을 바꿀 때 | 승인 요청이 기다리는 대상 |
|---|---|---|
| 각 애플리케이션의 코드 | 코드를 바꾸고 필요한 앱을 재배포 | 같은 프로세스의 정책 코드 |
| 앱과 같은 노드에 둔 OPA | 각 인스턴스에 정책·속성을 배포하고 반영 버전 확인 | 가까운 평가 프로세스 |
| 중앙 OPA 서비스 | 중앙 서비스의 정책·데이터 반영 확인 | 네트워크 왕복과 중앙 서비스 처리 |

규칙이 적고 변경이 드물면 앱 안에서 관리할 수 있다. 규칙을 여러 팀이 공유한다면 배포한 정책 버전을 기록하고, 앱에서 사용 중인 버전까지 확인한다. 중앙 평가를 선택했다면 지연과 서비스 가용성을, 로컬 평가를 선택했다면 배포 누락과 버전 차이를 함께 본다.

### Q. 승인 버튼을 숨겨도 서버에서 역할을 다시 확인하는 이유는?
버튼을 숨겨도 다른 경로에서 같은 서비스를 호출할 수 있다. 상태를 바꾸는 서비스가 권한을 검사해야 한다. 요청 본문에 적힌 역할은 신뢰하지 않는다. 서버가 조회한 역할이나 서명·발급자·수신 대상·유효 기간을 검증한 토큰의 권한을 쓴다.

### Q. 두 테넌트에 같은 MANAGER 역할이 있으면 어디까지 승인할 수 있는가?
테넌트 A에서 부여한 `MANAGER`만으로 B의 지출까지 승인할 수 있게 해서는 안 된다. Apache Casbin의 도메인별 RBAC처럼 역할 할당을 테넌트에 묶고 대상 테넌트에서의 권한을 검사할 수 있다. 역할을 전역으로 관리한다면 요청자와 지출의 테넌트가 일치하는지도 정책에서 검사해야 한다.

### Q. 권한 회수를 즉시 반영해야 할 때도 허용 결과를 캐시할 수 있을까?
지출 승인처럼 회수를 즉시 반영해야 한다면 [[세션 기반 인증과 토큰 기반 인증 비교#Q. 권한(역할) 변경이 발생했을 때 두 방식은 각각 어떻게 반영되는가?|로그인 때 저장한 역할]]만 믿어서는 안 된다. 요청마다 최신 권한을 확인하고, 복제가 늦은 DB나 캐시의 허용 결과가 쓰이지 않는지 본다. 잠깐의 지연을 허용하는 조회는 그 범위 안에서 만료 시간을 정할 수 있다.

## 관련 개념
- [세션 기반 인증과 토큰 기반 인증 비교](세션%20기반%20인증과%20토큰%20기반%20인증%20비교.md)
- [Security Filter Chain](../../Spring/Spring%20Security/Security%20Filter%20Chain.md)
- [SSO와 SAML과 OIDC](SSO와%20SAML과%20OIDC.md)
- [JWT 인증](../../Spring/Spring%20Security/JWT%20인증.md)

## 참고 자료

- [NIST SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — 주체·자원·행위·환경 속성과 정책을 이용한 ABAC의 정의.
- [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — 요청·객체별 인가 검사와 기본 거부 원칙.
- [Apache Casbin의 도메인별 RBAC](https://casbin.apache.org/docs/rbac-with-domains/) — 테넌트마다 다른 역할을 부여하고 해당 도메인에서 권한을 검사하는 모델.
- [Spring Security 7.2 Method Security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html#activate-method-security) — `@EnableMethodSecurity`, `hasRole`, `RoleHierarchy`와 SpEL 및 인자 이름을 해석하는 조건.
- [Java SE 25 Clock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Clock.html) — `fixed`로 정책의 시각과 시간대를 지정하는 방법.
- [PostgreSQL 19 UPDATE](https://www.postgresql.org/docs/19/sql-update.html) · [Read Committed](https://www.postgresql.org/docs/19/transaction-iso.html#XACT-READ-COMMITTED) — `RETURNING` 결과와 선행 트랜잭션의 커밋·롤백에 따른 갱신 조건 재평가.
- [OPA Deployment](https://www.openpolicyagent.org/docs/deploy) — 정책 평가를 애플리케이션 가까이 배치하는 구성과 원격 배치의 운영 차이.
