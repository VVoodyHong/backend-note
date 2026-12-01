---
category: "보안/애플리케이션 보안"
tags: ["security", "owasp", "애플리케이션보안", "취약점"]
updated: 2026-12-01
---

# OWASP Top 10

## 핵심 정의
OWASP(Open Worldwide Application Security Project) Top 10은 웹 애플리케이션에서 먼저 확인할 보안 위험 범주를 보여준다. **2025년판**은 기여 기관의 진단에서 관측된 약점 유형(CWE, Common Weakness Enumeration)의 발생률, 공개 취약점(CVE, Common Vulnerabilities and Exposures)의 악용 가능성과 영향, 실무자 설문을 종합한다.

표에서 위험 범주를 찾은 뒤 그 안의 구체적인 약점 유형을 확인하면 코드 리뷰에서 무엇을 점검할지 좁힐 수 있다.

## 동작 원리 / 구조

### OWASP Top 10:2025 전체 목록

| 2025년 범주 | 2021년판과 비교 |
|---|---|
| A01 · Broken Access Control | 1위 유지. 서버 측 요청 위조(SSRF)를 포함한다. |
| A02 · Security Misconfiguration | 보안 설정 오류가 5위에서 2위로 이동했다. |
| A03 · Software Supply Chain Failures | 취약하거나 오래된 구성 요소에서 소프트웨어 공급망 전반으로 확대했다. |
| A04 · Cryptographic Failures | 암호화 실패가 2위에서 4위로 이동했다. |
| A05 · Injection | 인젝션이 3위에서 5위로 이동했다. |
| A06 · Insecure Design | 안전하지 않은 설계가 4위에서 6위로 이동했다. |
| A07 · Authentication Failures | 7위 유지. 범주 이름에서 Identification을 뺐다. |
| A08 · Software or Data Integrity Failures | 소프트웨어·데이터 무결성 실패가 8위를 유지했다. |
| A09 · Security Logging and Alerting Failures | 9위 유지. 이름에 경보(Alerting)를 명시했다. |
| A10 · Mishandling of Exceptional Conditions | 예외 상황을 잘못 처리하는 문제를 새 범주로 다룬다. |

2021년 대비 핵심 변화는 신설 카테고리 2개(A03, A10), 통합 1건(SSRF → A01), 순위 변동 다수, 명칭 변경 3건이다. 10개 범주 중 8개는 실측 데이터(자동/수동 진단 결과) 기반이며, 나머지 2개는 커뮤니티 설문으로 선정된다.

```mermaid
flowchart TD
    accTitle: 위험 범주에서 우리 서비스의 점검 순서로
    accDescr: 진단 데이터와 실무자 설문으로 만든 범주를 서비스의 노출과 영향에 대조해 점검 우선순위를 정한다.
    A["진단 데이터<br/>CWE · CVE"] --> C["2025년판 위험 범주"]
    B["실무자 설문<br/>현장에서 본 위험"] --> C
    C --> D["우리 서비스의 노출·영향 평가"]
    D --> E["점검 우선순위 결정"]
```

### 범주별 핵심 포인트 (백엔드 관점)
- **A01 Broken Access Control**: 인가 로직 누락/우회, IDOR(Insecure Direct Object Reference), 강제 브라우징. SSRF도 여기 포함되므로 외부 URL을 서버가 대신 요청하는 기능(웹훅, 이미지 프록시 등)의 URL 검증이 중요.
- **A02 Security Misconfiguration**: 기본 계정/설정 방치, 불필요한 기능 노출, 에러 스택 트레이스 노출, 클라우드 리소스 퍼블릭 설정.
- **A03 Software Supply Chain Failures**: 의존성 라이브러리뿐 아니라 빌드 파이프라인, 배포 인프라까지 포함. 커뮤니티 설문에서 가장 높은 순위로 선정되었다. 관련 위험을 자동 진단과 CVE만으로 충분히 포착하기 어렵다는 한계도 있다.
- **A04 Cryptographic Failures**: 평문 저장/전송, 약한 알고리즘, 잘못된 키 관리. → [[대칭키와 비대칭키 암호화]], [[해시 함수와 솔팅]]
- **A05 Injection**: SQL/NoSQL/OS command/LDAP injection 등. → [[SQL Injection과 방어]]
- **A06 Insecure Design**: 구현 결함이 아니라 설계 단계에서부터 위협 모델링이 빠진 경우(예: 비밀번호 재설정 로직에 속도 제한이 애초에 설계되지 않음).
- **A07 Authentication Failures**: 자격 증명 스터핑, 세션 고정, 약한 비밀번호 정책. → [[세션 기반 인증과 토큰 기반 인증 비교]]
- **A08 Software or Data Integrity Failures**: 서명 검증 없는 업데이트, CI/CD 파이프라인 변조, 안전하지 않은 역직렬화.
- **A09 Security Logging and Alerting Failures**: 로그는 남지만 이상 징후에 대한 알림/대응 체계가 없는 경우.
- **A10 Mishandling of Exceptional Conditions**: 예외 발생 시 기본값으로 인가를 허용(fail-open)하거나, catch 블록에서 보안 검증을 건너뛰는 패턴.

## 실무 관점

### 주문 조회에서 A01을 확인했다면 무엇을 시험할까?

주문 42는 고객 가람의 주문이다. 이 API는 소유자만 읽게 하고 다른 고객에게는 주문 존재 여부를 공개하지 않는다고 정했다. ‘접근 통제 확인’이라는 항목을 다음처럼 판정 가능한 결과로 바꿀 수 있다.

| 정상 자격 증명으로 조회한 사용자 | 이 API가 약속한 결과 |
|---|---|
| 주문 소유자 가람 | 200, 주문 42의 허용된 필드만 반환 |
| 같은 역할을 가진 다른 고객 | 404, 응답에 주문 정보 없음 |

두 고객이 모두 로그인했다는 사실로는 두 번째 행을 판정할 수 없다. 어떤 주문을 읽을 수 있는지 조건을 정하고, API의 응답과 저장소의 조회 범위를 함께 확인한다. [[RBAC와 ABAC 권한 모델]]

다른 범주도 같은 방식으로 좁힌다. 배포물의 라이브러리를 조사한다면 [[의존성 취약점 관리|어떤 산출물과 버전을 검사했는지]]를 남기고, 예외 시 동작을 점검한다면 권한 확인 의존성이 응답하지 않을 때의 경로까지 정한다. OWASP ASVS 5.0.0에서 기능에 맞는 요구사항을 선택하고, 발견한 결함은 구체적인 약점 유형(CWE)과 영향을 받는 기능에 연결한다.

## 심화 Q&A

### Q. 2021년 대비 2025년판에서 Injection 순위가 3위에서 5위로 내려간 이유를 데이터 관점에서 어떻게 해석해야 하는가?
A. 기여된 애플리케이션 진단 데이터의 범위, CWE 매핑, 발생률, CVSS 기반 점수와 범주 재편을 함께 봐야 한다. 순위는 상대적이며 2021과 2025 표본도 같지 않다. PreparedStatement/ORM 확산만으로 순위 이동을 설명하는 것은 문서가 입증하지 않은 인과 추론이다. 입력과 쿼리 구조 분리의 필요성은 순위와 무관하다.

### Q. SSRF가 별도 범주에서 Broken Access Control로 흡수된 것이 실무 대응에 어떤 영향을 주는가?
A. 별도 카테고리로 분리되어 있을 때는 "외부 요청을 프록시하는 기능"만 점검 대상으로 좁게 인식하기 쉬웠다. A01로 통합되면서 SSRF를 인가 우회의 한 형태(내부망 리소스에 대한 비인가 접근 경로)로 보게 되고, 인가 정책 검토 시 서버가 사용자 입력으로 만드는 아웃바운드 요청(웹훅 URL, 이미지 다운로드, PDF 렌더링 등)을 포함시켜야 한다는 신호로 해석할 수 있다.

### Q. A10 Mishandling of Exceptional Conditions은 왜 별도 범주로 신설되었는가? 기존 범주로 커버되지 않는 이유는?
A. A10은 오류 처리·논리 오류·fail-open 등 비정상 조건의 대응을 묶어, 포괄적인 코드 품질 문제보다 구체적인 점검 지침을 주기 위한 범주다. Broken Access Control이나 Injection을 정상 흐름에만 한정한다는 의미는 아니다. 예를 들어 인가 서버 호출이 타임아웃 났을 때 기본값으로 접근을 허용(fail-open)하는 코드는 인가 실패와 예외 처리 설계가 겹치는 사례이며 별도로 분리해 가시성을 높인 것이다.

### Q. Software Supply Chain Failures(A03)의 순위를 단순 발생 건수만으로 설명할 수 없는 이유는?
A. A03은 커뮤니티 설문에서 응답자의 50%가 1위로 꼽은 범주다. 공식 페이지는 기여 데이터에서 검사·보고된 경우 평균 발생률이 5.19%로 가장 높다고 설명하므로 발생 빈도가 가장 낮다는 전제는 틀리다. 공급망 공격의 범위가 넓고 관측·CVE 매핑이 제한적인 점까지 함께 고려해야 한다.

### Q. OWASP Top 10과 CWE Top 25는 어떤 관계이고, 실무에서 어느 쪽을 더 세밀한 기준으로 써야 하는가?
A. OWASP Top 10은 "범주(카테고리)" 단위 요약이고, 하나의 범주 안에 수십 개의 CWE(구체적 결함 유형)가 매핑되어 있다(정확한 매핑 목록은 해당 판의 범주 페이지 참조). 코드 리뷰나 SAST 룰 설정처럼 구체적 패턴 매칭이 필요한 작업에는 CWE 단위가 더 실용적이고, 조직 차원의 보안 성숙도 보고나 우선순위 커뮤니케이션에는 OWASP Top 10 범주 단위가 더 적합하다.

### Q. Security Misconfiguration이 5위에서 2위로 급상승한 배경은 클라우드 환경과 어떤 관련이 있는가?
A. 클라우드의 접근 정책, 서비스 기본값, 컨테이너·웹 서버 구성은 A02에 포함될 수 있다. IaC는 같은 오류를 반복 배포할 위험과 자동 검증으로 차단할 기회를 모두 제공한다. 다만 순위 변화만으로 클라우드 확산이 직접 원인이라고 확정하지 않으며 공식 진단 데이터의 범위와 결과를 구분해 읽는다.

## 관련 개념
- [SSRF와 아웃바운드 요청 검증](SSRF와%20아웃바운드%20요청%20검증.md)
- [SQL Injection과 방어](SQL%20Injection과%20방어.md)
- [XSS와 CSRF 방어](XSS와%20CSRF%20방어.md)
- [대칭키와 비대칭키 암호화](../암호화%20기초/대칭키와%20비대칭키%20암호화.md)
- [RBAC와 ABAC 권한 모델](../인증과%20인가/RBAC와%20ABAC%20권한%20모델.md)

## 참고 자료

- [OWASP Top 10](https://top10.owasp.org/2025/) — 10개 범주 목록.
- [OWASP Top 10:2025 보안 프로그램 가이드](https://top10.owasp.org/2025/0x03_2025-Establishing_a_Modern_Application_Security_Program/) — 위험 인식 자료와 기술 검증 요구사항의 용도.
- [OWASP ASVS](https://asvs.owasp.org/) — ASVS 5.0.0 웹 애플리케이션 보안 요구사항과 검증 기준.
- [OWASP Top 10 A03](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/) — 설문1위·평균 발생률 5.19%.
- [OWASP Top 10 A05](https://top10.owasp.org/2025/A05_2025-Injection/) — Injection 상대 순위와 진단 결과.
- [OWASP Top 10 A02](https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/) — Security Misconfiguration 범위.
- [OWASP Top 10 Introduction](https://top10.owasp.org/2025/0x00_2025-Introduction/) — 진단 데이터·CWE 유병률·CVE 점수·설문 방법론.
- [OWASP Top 10 A10](https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) — A10 신설 배경·fail-open·인가/SQL Injection과 예외 처리의 관계.
