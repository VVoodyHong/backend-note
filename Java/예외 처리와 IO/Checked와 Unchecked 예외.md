---
category: "Java/예외 처리와 IO"
tags: ["java", "예외처리", "exception", "설계원칙"]
updated: 2026-12-01
---

# Checked와 Unchecked 예외

## 핵심 정의
파일의 첫 줄을 읽는 메서드가 `IOException`을 던질 수 있다면, 호출 코드는 이를 잡거나 자기 `throws` 절에 선언해야 컴파일된다. 컴파일러가 이런 처리를 확인하는 예외를 **checked 예외**라고 한다.

`RuntimeException`과 `Error`, 그리고 그 하위 타입은 **unchecked**여서 같은 선언 의무가 없다. 예외 타입은 호출 코드의 처리 의무를 정한다. 읽기를 재시도할 수 있는지는 원인에 달려 있다. 권한이 없는 파일은 같은 요청을 반복해도 열리지 않는다.

## 동작 원리 / 구조

`IOException`과 `SQLException`은 보통 만나는 checked 예외다. `Throwable` 계층에서 `RuntimeException`·`Error` 계열을 제외한 타입이 여기에 속하며, 사용자 정의 checked 예외는 대개 `Exception`을 상속한다. `UncheckedIOException`은 같은 `IOException`을 unchecked로 감싸 전달하므로 외부 I/O 실패가 항상 checked 타입으로 보이는 것은 아니다.

```text
Throwable
├─ Error (unchecked)
│  ├─ OutOfMemoryError
│  └─ StackOverflowError
└─ Exception
   ├─ RuntimeException (unchecked)
   │  └─ NullPointerException
   ├─ IOException (checked)
   └─ SQLException (checked)
```

- `Error`, `RuntimeException` 및 각각의 하위 클래스는 unchecked이고, `Throwable` 자체와 나머지 하위 클래스는 checked이다. 이 구분은 상속 계층으로 결정되며 별도 마커 인터페이스가 있는 게 아니다.
- 컴파일러는 메서드 호출과 `throw` 문 등에서 전파될 수 있는 checked 예외에 `throws` 선언 또는 `catch` 처리를 요구한다. 이는 JLS(Java Language Specification)의 "definite assignment" 검사와 유사하게 컴파일 타임에만 존재하는 규칙이며, JVM은 checked 예외의 선언·처리 의무를 검사하지 않는다(바이트코드 레벨에서는 동일하게 `athrow` 명령어로 처리됨).
- 제네릭과 결합 시 checked 예외를 우회하는 "sneaky throw" 기법이 존재한다. 제네릭 타입 소거(type erasure)를 이용해 checked 예외를 unchecked처럼 던질 수 있지만, 컴파일러를 속이는 방식이라 팀 컨벤션상 지양하는 경우가 많다.

```java
// checked 예외: 호출자가 처리 강제됨
public List<String> readFile(String path) throws IOException {
    return Files.readAllLines(Path.of(path));
}

// unchecked 예외: 호출자가 catch나 throws를 작성할 의무는 없음
public void setAge(int age) {
    if (age < 0) throw new IllegalArgumentException("age must be >= 0");
}
```

파일이 실제로 있는지는 실행할 때 안다. 그래도 호출자가 `readFile(path)`만 호출하고 바깥 메서드에 `throws IOException`도, `catch`도 없으면 컴파일되지 않는다. 반대로 `setAge(-1)`는 처리 선언 없이 컴파일되고, 그 줄을 실행할 때 `IllegalArgumentException`이 전파된다.

## 실무 관점

- 파일 조회 API에서는 호출자가 ‘설정 파일 없음’과 ‘읽기 실패’를 구분해 기본 설정으로 계속할지 결정할 수 있다. 이때 원래 예외 타입을 보존할 이유가 있다. 저장 방식이 바뀌어도 서비스 호출자는 ‘설정을 불러올 수 없음’ 하나만 처리한다면 서비스 예외로 변환하고 원래 예외를 원인으로 담는다. Spring의 `DataAccessException` 계층도 기술별 데이터 접근 실패를 공통 타입으로 전달한다.
- **잡은 예외의 처리** — `catch (Exception e) {}`처럼 비워 두면 호출자는 실패를 알 수 없다. 복구하거나 대체 결과를 제공할 수 없으면 원인을 담아 전파한다(`throw new CustomException(e)`). 로그를 남기고 정상 결과를 반환하는 경로도 실패를 성공으로 보이게 할 수 있다.
- Spring의 기본 `@Transactional`은 `RuntimeException`과 `Error`에서 롤백을 시도한다. checked 예외에도 적용하려면 `rollbackFor`에 해당 타입을 적는다. Spring Framework 6.2부터 `@EnableTransactionManagement`의 `rollbackOn`을 `ALL_EXCEPTIONS`로 설정해 전역 기본값을 바꿀 수도 있다. 실제 커밋 여부는 트랜잭션 전파와 rollback-only 상태, 개별 롤백 규칙에도 좌우된다.
- **로깅/모니터링**: unchecked 예외 중에서도 `Error` 계열(`OutOfMemoryError`, `StackOverflowError`)은 애플리케이션이 정상적으로 복구하기 어려운 심각한 상황을 의미하므로 일반 예외 처리 로직과 분리해서 다뤄야 한다(예: `catch (Exception e)`는 `Error`를 잡지 않음).

## 심화 Q&A

### Q. Spring 계열 프레임워크가 checked 예외 대신 unchecked 예외 중심으로 설계된 이유는?
A. 서비스가 `SQLException` 같은 구현별 예외를 그대로 노출하면 호출자도 저장 기술의 예외 타입을 알아야 한다. Spring은 자신이 변환하는 데이터 접근 실패를 공통 unchecked 계층인 `DataAccessException`으로 전달한다. 도메인 수준의 checked 예외로 실패를 표현해도 저장 기술을 숨길 수 있다. 차이는 호출자에게 그 예외를 잡거나 선언하도록 컴파일러가 요구하는지다.

### Q. checked 예외를 unchecked로 감쌀 때 원본 예외 정보가 유실되지 않도록 하려면?
A. 새 예외를 생성할 때 원인(cause)을 반드시 함께 전달해야 한다. `throw new ServiceException("메시지", e)`처럼 원인 체이닝을 하지 않으면 스택 트레이스에서 원본 checked 예외의 발생 지점이 사라져 장애 원인 분석이 어려워진다. `Throwable(String message, Throwable cause)` 생성자를 활용하는 것이 표준 관행이다.

### Q. try 블록 안에서 발생한 예외를 finally 블록에서 새로운 예외로 덮어쓰면 어떤 문제가 생기는가?
A. finally 블록에서 예외가 발생하면 try 블록에서 발생한 원본 예외가 자동으로 cause/suppressed에 보존되지 않고 finally의 예외만 전파된다. 이는 checked/unchecked 여부와 무관하게 발생하는 문제로, 원인 파악이 어려운 장애의 흔한 원인이다. 이 문제를 구조적으로 해결한 것이 try-with-resources의 "suppressed exception" 메커니즘이다.

### Q. Unchecked 예외인데도 명시적으로 문서화(Javadoc `@throws`)해야 하는 이유는?
A. 컴파일러가 처리를 강제하지 않을 뿐 호출자가 알아야 할 계약은 동일하게 존재한다. 예를 들어 `Optional.get()`이 값이 없을 때 `NoSuchElementException`을 던진다는 사실을 문서화하지 않으면 호출자는 사전조건을 알 수 없다. API 설계 시 unchecked 예외라도 발생 조건과 의미를 명확히 문서화하는 것이 좋은 관례다.

### Q. 커스텀 예외를 만들 때 checked와 unchecked 중 무엇을 상속할지 판단 기준은?
A. 호출자가 정상적인 대안을 선택해야 하며 그 처리를 API에서 강제할 가치가 있으면 checked를 검토한다. 계약 위반이나 계층 공통 오류 처리기로 전달할 실패에는 unchecked가 적합할 수 있다. 어느 쪽이든 발생 조건·원인·재시도 가능성을 문서화한다. 복구 가능성을 타입 선택의 판단 기준으로 삼을 수는 있지만, 이미 받은 예외가 checked라는 이유만으로 재시도하거나 unchecked라는 이유로 복구를 포기하지 않는다.

### Q. multi-catch(`catch (IOException | SQLException e)`)와 예외 계층 설계는 어떤 관계가 있는가?
A. multi-catch는 공통 상위 타입으로 잡으면 의도하지 않은 다른 예외까지 잡게 되는 경우, 필요한 예외 타입만 하나의 catch 블록에서 처리할 때 쓴다. multi-catch의 매개변수 타입은 나열한 타입들의 최소 상위 경계(least upper bound)로 계산되며 매개변수는 암묵적으로 `final`이다. 두 예외 클래스가 같은 인터페이스를 구현했다면 이 매개변수로 인터페이스의 메서드도 호출할 수 있다. `IOException | FileNotFoundException`처럼 한 타입이 다른 타입의 하위 타입이면 컴파일 오류가 발생한다. 예외 계층을 설계할 때 이런 카탈로그성 나열을 줄이려면 공통 의미를 갖는 상위 checked/unchecked 예외를 도메인 계층에 두는 것이 낫다.

### Q. `catch (Exception e)`에서 `throw e`를 하면 호출부가 항상 `Exception`을 처리해야 하는가?
A. `e`가 `final`이거나 재대입되지 않는 사실상 final(effectively final) 매개변수이면, 컴파일러는 `try`에서 전파될 수 있고 이 `catch`에서 잡히는 예외 타입으로 범위를 좁힌다(정밀한 재던지기, precise rethrow). `try`에서 발생할 수 있는 checked 예외가 `IOException`과 `SQLException`뿐이라면 둘만 `throws`에 선언할 수 있다. `e`에 다시 대입하면 선언 타입인 `Exception`을 기준으로 검사한다.

### Q. finally에서 return하면 try에서 발생한 예외는 전파되는가?
A. 전파되지 않는다. JLS 25의 finally가 return 또는 새 throw로 급작스럽게 완료하면 이전 try/catch의 완료 이유를 대체한다. 원래 예외가 자동으로 suppressed에 보존되는 것도 아니다. finally는 정리 작업에만 사용하고 결과 반환을 두지 않는다. 정리 과정의 실패도 보존해야 하면 try-with-resources의 예외 결합 계약을 사용한다.

### Q. InterruptedException을 도메인 unchecked 예외로 바꾸기만 하면 충분한가?
A. 인터럽트 가능한 대기 API는 InterruptedException을 던지며 상태를 지우는 경우가 있으므로, 상위에 예외를 그대로 전파할 수 없다면 취소 정책에 맞춰 인터럽트 상태를 복원한 뒤 변환하거나 작업을 종료한다. 무조건 로그만 남기고 루프를 계속하면 취소 요청을 잃는다. checked/unchecked 분류는 복구·재시도 여부를 자동으로 결정하지 않는다.

## 관련 개념
- [try-with-resources](try-with-resources.md)
- [Java NIO](Java%20NIO.md)

## 참고 자료

- [JLS 25 §11](https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html) — checked·unchecked 분류, 컴파일 시점 검사와 정밀한 재던지기.
- [JLS 25 §14.20](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20) — multi-catch·finally·suppressed 예외.
- [Spring Framework: Rolling Back](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — 기본 롤백 규칙과 6.2+ ALL_EXCEPTIONS.
- [Spring DataAccessException](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/dao/DataAccessException.html) — 저장 API에 독립적인 unchecked 예외 계층.
- [Java SE 25 Thread](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html) — 인터럽트와 대기 API의 상태 처리.
- [Java SE 25 UncheckedIOException](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/UncheckedIOException.html) — I/O 실패의 unchecked 예외 포장.
