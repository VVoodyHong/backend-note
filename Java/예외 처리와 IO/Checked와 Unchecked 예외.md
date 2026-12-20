---
category: "Java/예외 처리와 IO"
tags: ["java", "예외처리", "exception", "설계원칙"]
aliases: ["Checked Exception", "Unchecked Exception"]
updated: 2026-12-20
---

# Checked와 Unchecked 예외

## 핵심 정의
파일을 읽는 메서드가 `IOException`을 던질 수 있다면, 호출 코드는 이를 잡거나 자기 `throws` 절에 선언해야 컴파일된다. 직접 `throw`로 던질 때도 마찬가지다. 컴파일러가 이런 처리를 확인하는 예외를 **checked 예외**라고 한다.

`RuntimeException`과 `Error`, 그리고 그 하위 타입은 **unchecked**여서 같은 선언 의무가 없다. 읽기를 재시도할 수 있는지는 원인에 달려 있다. 권한이 없는 파일은 같은 요청을 반복해도 열리지 않는다.

## 동작 원리 / 구조

`Throwable`과 그 하위 타입 가운데 `RuntimeException`·`Error` 계열을 제외한 타입이 checked다. 같은 파일 읽기 실패라도 메서드가 `IOException`을 그대로 전달하는지, `UncheckedIOException`으로 감싸는지에 따라 호출자에게 요구되는 처리가 달라진다. 감쌀 때도 [[#Q. checked 예외를 감쌀 때 메시지만 복사해도 원인을 찾을 수 있는가?|메시지만 넘긴 경우와 원래 예외를 넘긴 경우]]에 호출자가 얻는 정보가 다르다.

```text
Throwable
├─ Error (unchecked)
│  └─ VirtualMachineError
│     ├─ OutOfMemoryError
│     └─ StackOverflowError
└─ Exception
   ├─ RuntimeException (unchecked)
   │  ├─ NullPointerException
   │  └─ UncheckedIOException
   ├─ IOException (checked)
   └─ SQLException (checked)
```

사용자 정의 checked 예외는 대개 `Exception`을 상속한다. JVM에서 예외를 던지는 바이트코드 명령은 두 계열 모두 `athrow`다. JVM은 선언·처리 의무를 다시 검사하지 않는다.

같은 파일 읽기 실패를 두 방식으로 전달한다. Java 11 이상에서 아래 코드를 `FileReads.java`로 저장한다. 두 메서드를 호출할 때는 빈 임시 디렉터리의 `missing.txt` 경로를 넘긴다.

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

class FileReads {
    static List<String> readFile(String path)
            throws IOException {
        return Files.readAllLines(Path.of(path));
    }

    static List<String> readUnchecked(String path) {
        try {
            return readFile(path);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

`FileReads.java`와 같은 디렉터리에 아래 `ReadDemo.java`를 둔다. 그곳에 `missing.txt`가 없는지 확인한다. 다음 세 경우 모두 `javac FileReads.java ReadDemo.java`로 다시 컴파일하고, 성공했을 때만 `java ReadDemo`로 실행한다.

```java
class ReadDemo {
    public static void main(String[] args) {
        FileReads.readFile("missing.txt");
    }
}
```

1. 그대로 컴파일하면 `IOException`을 잡거나 선언하지 않아 컴파일이 실패한다. 파일을 열기 전에 확인되는 차이다.
2. `main`의 닫는 괄호 뒤에 `throws java.io.IOException`을 추가하면 컴파일된다. 실행하면 `NoSuchFileException`이 전파된다.
3. `throws`를 다시 지우고 호출만 `FileReads.readUnchecked("missing.txt")`로 바꾸면 컴파일된다. 실행하면 `UncheckedIOException`이 전파되고 `getCause()`에서 원래 `NoSuchFileException`을 읽을 수 있다.

같은 두 메서드에 `"bad\0name"`처럼 문자 코드가 0인 NUL을 포함한 문자열을 넘기면 어떻게 될까? macOS의 기본 파일 시스템에서는 파일을 열기 전에 `Path.of(path)`가 `InvalidPathException`을 던졌다. 이 예외는 `IllegalArgumentException`의 하위 타입이라 `catch (IOException e)`를 지나 두 호출 모두에서 그대로 전파됐다.

## 실무 관점

- 파일 조회 API에서는 호출자가 ‘설정 파일 없음’과 ‘읽기 실패’를 구분해 기본 설정으로 계속할지 결정할 수 있다. 이때 원래 예외 타입을 보존할 이유가 있다. 저장 방식이 바뀌어도 서비스 호출자는 ‘설정을 불러올 수 없음’ 하나만 처리한다면 서비스 예외로 변환하고 원래 예외를 원인으로 담는다. Spring의 `DataAccessException` 계층도 기술별 데이터 접근 실패를 공통 타입으로 전달한다.
- **잡은 예외의 처리** — `catch (Exception e) {}`처럼 비워 두면 호출자는 실패를 알 수 없다. 복구하거나 대체 결과를 제공할 수 없으면 원인을 담아 전파한다(`throw new CustomException(e)`). 로그를 남기고 정상 결과를 반환하는 경로도 실패를 성공으로 보이게 할 수 있다.
- Spring의 기본 `@Transactional`은 `RuntimeException`과 `Error`에서 롤백을 시도한다. checked 예외에도 적용하려면 `rollbackFor`에 해당 타입을 지정한다.
- Spring Framework 6.2부터 `@EnableTransactionManagement`의 `rollbackOn`을 `ALL_EXCEPTIONS`로 설정하면 전역 기본값을 바꿀 수 있다.
- [[Spring 테스트 트랜잭션과 커밋 검증#Q. 서비스의 체크 예외 롤백 규칙은 어떻게 검증하는가?|영수증 42를 저장한 뒤 IOException이 난 사례]]에서 테스트가 마지막에 롤백하면 기본 설정과 `rollbackFor` 지정 모두 0행이다. 서비스가 직접 트랜잭션을 시작하고 끝내면 기본 설정에서는 1행, `IOException`을 롤백 대상으로 지정하면 0행이 남는다.
- `catch (Exception e)`는 `OutOfMemoryError`나 `StackOverflowError`를 잡지 않는다. `Error`는 `Exception`과 별개의 계층이므로 일반적인 업무 실패로 처리해 정상 결과를 돌려주지 않는다.

## 심화 Q&A

### Q. Spring은 DB 예외를 왜 변환할까?
저장 기술이 달라도 호출자가 같은 기준으로 실패를 처리할 수 있게 한다. Spring이 `SQLException` 등을 변환하면 서비스는 공통 unchecked 예외 계층인 `DataAccessException`으로 실패를 전달할 수 있다.

도메인 수준의 checked 예외로도 저장 기술을 숨길 수 있다. 이 경우에는 호출자가 예외를 잡거나 선언하도록 컴파일러가 요구한다.

### Q. checked 예외를 감쌀 때 메시지만 복사해도 원인을 찾을 수 있는가?
메시지만 복사하면 `getCause()`에서 원본을 찾을 수 없다. 위 `readUnchecked()`의 `catch`에서 같은 `IOException e`를 두 방식으로 감싸 보자.

- `new UncheckedIOException(e)`의 `getCause()`는 `e`를 그대로 돌려준다. 파일을 열다 실패한 지점까지 추적할 수 있다.
- `new IllegalStateException(e.getMessage())`의 `getCause()`는 `null`이다. 새 예외의 스택에는 감싼 지점이 보인다.

원인을 받는 생성자가 있으면 원본 예외를 넘긴다. 원인이 아직 초기화되지 않은 `Throwable`에는 `initCause(e)`로 한 번 설정할 수도 있다.

### Q. `try`와 `finally`가 모두 예외를 던지면 무엇이 남는가?
일반 `finally`에서 새 예외를 던지면 호출자는 그 예외만 받는다. `try`의 실패는 원인(`cause`)이나 억제된 예외(`suppressed`)로 자동 보존되지 않는다. 자원을 닫다가 실패한다면 [[try-with-resources#본문과 `close()`가 함께 실패할 때 컴파일러가 만드는 흐름|본문과 정리 실패가 함께 남는 조건]]을 확인한다.

### Q. unchecked 예외도 `@throws`에 적는 이유는?
호출자가 피하거나 처리할 수 있는 실패 조건을 알리기 위해서다. 예를 들어 `Optional.get()`의 Javadoc에는 값이 없으면 `NoSuchElementException`이 발생한다고 나와 있다. 컴파일러가 처리를 강제하지 않아도 호출자는 빈 경우를 고려할 수 있다.

### Q. 직접 만든 예외는 언제 checked로 둘까?
호출자가 대안을 선택할 수 있고 API에서 예외를 잡거나 선언하도록 요구할 필요가 있으면 checked를 검토한다. 계약 위반이나 공통 오류 처리기로 전달할 실패에는 unchecked가 적합할 수 있다. 타입만으로 복구나 재시도 여부를 정할 수 없으므로 발생 조건과 원인, 재시도 가능성을 문서화한다.

### Q. 여러 예외를 같은 `catch`에서 처리할 수 있는 조건은?
한 목록의 예외끼리 상속 관계가 없고 같은 방식으로 처리한다면 `catch (IOException | SQLException e)`처럼 묶을 수 있다. `IOException | FileNotFoundException`은 앞의 타입에 뒤의 타입이 이미 포함돼 컴파일되지 않는다. `catch (Exception e)`로 넓히면 의도하지 않은 예외까지 잡는다.

여러 타입을 받는 `e`는 암묵적으로 `final`이고 타입은 나열한 예외의 최소 상위 경계(least upper bound)로 정한다. 예외들이 같은 인터페이스를 구현했다면 `e`로 해당 메서드를 호출할 수 있다. 여러 계층이 같은 예외 목록을 반복한다면 업무상 공통된 원인을 나타내는 상위 예외가 필요한지 검토한다.

### Q. `throw e`로 다시 던지면 항상 `throws Exception`이 필요한가?
`catch` 매개변수 `e`에 다시 대입하지 않으면 더 좁은 예외만 선언할 수 있다. 컴파일러가 `try`에서 전파돼 이 `catch`에 잡히는 타입을 따지는 **정밀한 재던지기**(precise rethrow)다. `e`가 명시적 또는 사실상 `final`이어야 한다.

아래 메서드를 클래스 안에 넣는다. 파일과 DB의 실패를 각각 흉내 내며 `throws`에는 두 예외만 선언했다.

```java
static void load(boolean fromFile)
        throws java.io.IOException, java.sql.SQLException {
    try {
        if (fromFile) throw new java.io.IOException("파일");
        throw new java.sql.SQLException("DB");
    } catch (Exception e) {
        System.out.println(e.getMessage());
        throw e;
    }
}
```

그대로 컴파일하면 `load(true)`에서 `IOException`, `load(false)`에서 `SQLException`이 전파된다. `throw e` 바로 위에 `e = new Exception(e);`를 추가하면 `e`는 재대입된 `Exception`이 된다. 그때는 현재 `throws`에 `Exception`이 포함되지 않아 컴파일이 실패한다.

### Q. `finally`에서 `return 42`를 실행하면 앞의 예외는 어디로 가는가?
`try`에서 `IllegalStateException`을 던져도 `finally`의 `return 42`가 실행되면 호출자는 42를 받는다. JLS 25 §14.20에서 `finally`가 반환으로 끝나면 앞의 예외 전파를 대체하기 때문이다. 실패가 정상 결과처럼 보일 수 있으므로 `finally`에는 정리만 두고 반환을 피한다.

### Q. `InterruptedException`을 감싸면 중단 요청도 보존되는가?
예외를 원인으로 남겨도 스레드의 인터럽트 상태가 자동으로 복원되지는 않는다. `Thread.sleep()`이 `InterruptedException`을 던지면서 지운 상태는 새 예외에 원본을 넘겨도 여전히 `false`다. 그대로 전파할 수 없다면 취소 정책에 따라 작업을 끝내거나 `Thread.currentThread().interrupt()`로 상태를 복원한 뒤 변환한다.

### Q. 제네릭으로 checked 예외를 선언 없이 던지면 실제 타입도 바뀌는가?
`sneaky throw`로 던진 `IOException`은 원래 객체 그대로라 `catch (RuntimeException e)`에 잡히지 않는다. 앞의 `readUnchecked()`가 던지는 `UncheckedIOException`은 이 절에서 잡히며, 원본은 `getCause()`로 얻는다.

`<E extends Throwable>`인 메서드가 `Throwable` 인자를 `(E)`로 캐스팅해 `throws E`로 던진다고 하자.

- 컴파일할 때 `E`를 `RuntimeException`으로 추론할 수 있다. `javac -Xlint:unchecked`는 확인할 수 없는 캐스트에 경고한다.
- 실행할 때 `E`는 `Throwable`로 소거된다. 캐스트가 원래 예외를 다른 예외로 바꾸지 않는다.

호출자에게 실패 유형을 드러내려면 `throws`로 선언하거나 원인을 보존한 예외로 변환한다.

## 관련 개념
- [try-with-resources](try-with-resources.md)
- [Java NIO](Java%20NIO.md)

## 참고 자료

- [JLS 25 §11](https://docs.oracle.com/javase/specs/jls/se25/html/jls-11.html) — checked·unchecked 분류, 컴파일 시점 검사와 정밀한 재던지기.
- [JLS 25 §14.20](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.20) — multi-catch·finally·suppressed 예외.
- [Java SE 25 Throwable](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Throwable.html) — 생성자와 `initCause()`를 통한 원인 설정 및 `getCause()`의 반환값.
- [JLS 25 §18.4](https://docs.oracle.com/javase/specs/jls/se25/html/jls-18.html#jls-18.4)와 [§4.6](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.6) — `throws` 타입 변수의 추론과 상한에 따른 소거.
- Java SE 25 [Path.of](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html#of(java.lang.String,java.lang.String...))와 [InvalidPathException](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/InvalidPathException.html) — 경로 해석 실패와 예외 계층.
- [Java SE 25 UncheckedIOException](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/UncheckedIOException.html) — I/O 실패의 unchecked 예외 포장.
- [Java SE 25 Thread](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html) — 인터럽트와 대기 API의 상태 처리.
- [Java SE 25 VirtualMachineError](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/VirtualMachineError.html) — `OutOfMemoryError`와 `StackOverflowError`의 공통 상위 클래스.
- [Spring DataAccessException](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/dao/DataAccessException.html) — 저장 API에 독립적인 unchecked 예외 계층.
- [Spring Framework: Rolling Back](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — 기본 롤백 규칙과 6.2+ ALL_EXCEPTIONS.
