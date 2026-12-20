---
category: "Java/예외 처리와 IO"
tags: ["java", "io", "nio", "논블로킹", "파일시스템"]
aliases: ["ByteBuffer"]
updated: 2026-12-20
---

# Java NIO

## 핵심 정의
자바의 입출력 API인 NIO(New I/O)는 데이터를 버퍼(Buffer)에 담고 채널(Channel)을 통해 읽거나 쓴다. 소켓이나 파이프처럼 선택 가능한 채널을 논블로킹(non-blocking) 모드로 등록하면, 한 스레드가 셀렉터(Selector)로 [[#Q. `Selector`는 한 스레드로 여러 연결을 어떻게 처리할까?|여러 채널의 준비 상태를 확인할 수 있다]].

## 동작 원리 / 구조

### 파일의 세 바이트가 버퍼를 지나는 과정

`Path.of()`를 쓰므로 Java 11 이상이 필요하다. 새 작업 디렉터리에서 `printf '%s' ABC > data.txt`로 줄바꿈 없는 세 바이트를 만든다. 같은 디렉터리에서 JShell을 열고 아래 블록을 실행한다. 세 바이트를 한 번에 읽으면 16진수로 `41 42 43`이 출력된다.

```java
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.file.*;

// 첫 블록의 원시 바이트를 읽는다.
try (FileChannel channel = FileChannel.open(
        Path.of("data.txt"), StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(1024);
    channel.read(buffer);
    buffer.flip(); // 쓰기 모드 -> 읽기 모드
    while (buffer.hasRemaining()) {
        System.out.printf("%02x ", buffer.get() & 0xff);
    }
    System.out.println();
}
```

첫 `read()`가 파일의 `ABC`를 모두 담으면 용량 1,024인 버퍼의 다음 쓰기 위치는 3이다. `flip()`은 그 위치를 새 `limit`으로 삼고 `position`을 0으로 되돌린다. 인자 없는 `get()`은 `position`부터 `limit` 직전까지 한 바이트씩 읽으며, 호출할 때마다 `position`을 한 칸 옮긴다.

| 호출 직후 | `position` / `limit` | 다음 동작과 결과 |
|---|---|---|
| 할당 | 0 / 1,024 | 인덱스 0부터 채운다. |
| `read()`로 3바이트 채움 | 3 / 1,024 | 인덱스 0~2에 `41 42 43`. |
| `flip()` | 0 / 3 | 읽을 범위 `[0, 3)`에 `41 42 43`. |
| 첫 `get()` | 1 / 3 | `41` 출력. 남은 `[1, 3)`에 `42 43`. |
| `get()` 두 번 더 | 3 / 3 | `42 43` 출력. `hasRemaining()`은 `false`. |

파일 전체를 읽으려면 `read()`가 파일 끝(end of file, EOF)을 뜻하는 `-1`을 반환할 때까지 반복한다. 위 `while`문을 나온 직후 `position`과 `limit`은 모두 3이다.

`try` 블록 끝에 `System.out.println(channel.read(buffer));`, `buffer.clear();`, 같은 출력문을 차례로 넣고 예제를 다시 실행한다.

<details>
<summary>파일의 세 바이트를 이미 읽었다. 두 번 모두 <code>-1</code>이 나올까?</summary>
<p>JBR 25와 Oracle JDK 27에서 차례로 <code>0</code>, <code>-1</code>이 나왔다. 처음에는 버퍼에 쓸 공간이 없었다. <code>clear()</code>로 공간을 연 뒤에야 파일 끝을 확인했다.</p>
</details>

`A`만 꺼냈다면 [[#Q. `ByteBuffer`에서 읽다 남은 바이트를 보존하려면?|남은 BC 뒤에 D를 붙이기 전에]] `compact()`를 쓴다. 같은 바이트를 다른 범위로 보려면 [[#Q. `ByteBuffer` 뷰는 바이트 순서도 공유할까?|원본과 뷰에서 인덱스 0이 가리키는 위치]]를 비교한다.

`flip()` 직후 `mark()`로 위치 0을 기억하면 `get()`으로 `41`을 읽고 `reset()`으로 돌아가 다시 읽을 수 있다. `clear()`, `flip()`, `compact()`는 기존 마크를 지운다. 그 뒤 새 마크를 만들기 전에 `reset()`을 호출하면 `InvalidMarkException`이다.

UTF-8 텍스트를 바이트별로 `char`에 캐스팅하면 다국어가 깨질 수 있다. 텍스트는 `Files.newBufferedReader()`로 읽거나, 직접 `CharsetDecoder`에 넣을 때 [[#UTF-8 한 글자가 두 번의 읽기에 걸치면|덜 읽은 바이트를 보존한다]].

`java.io`의 `InputStream`도 바이트 배열 단위로 읽을 수 있다. [[#배열을 다 채우지 못하면 항상 EOF인가?|세 바이트를 요청했는데 한 바이트만 읽은 이유]]는 반환값만으로 구별하기 어려울 수 있다.

### 경로를 복사하고 완성된 파일을 게시하기

Java 1.4에서 `java.nio`가 도입됐으며 Java 7의 NIO.2에서는 `Path`·`Files`와 `WatchService`가 추가됐다.

`Path`는 파일의 경로를 나타내고 `Files`는 그 경로의 내용을 복사하거나 속성을 읽는다.

앞서 `data.txt`를 읽은 JShell에서 같은 파일을 `data-copy.txt`에 복사한다. 복사본의 첫 줄을 담은 목록 `[ABC]`가 출력된다.

```java
Path source = Path.of("data.txt");
Path target = Path.of("data-copy.txt");
Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);
List<String> lines = Files.readAllLines(target);
System.out.println(lines); // [ABC]
```

Java SE 25의 `Files.copy`가 도중에 실패하면 불완전한 복사본이 남을 수 있다. `REPLACE_EXISTING`을 썼다면 이미 기존 내용을 덮었을 수도 있다. 따라서 [[#Q. `WatchService`의 이벤트 수만큼 파일이 바뀌었는가?|파일 변경 통지가 왔을 때]] 복사가 끝났다고 가정하면 안 된다.

완성된 파일은 같은 파일 저장소의 임시 경로에 준비하고 `Files.move(temp, target, StandardCopyOption.ATOMIC_MOVE)`로 게시한다. 이 옵션이 있으면 다른 옵션은 무시되고 이미 존재하는 대상을 교체할지는 제공자가 정한다.

예를 들어 기본 파일 시스템에서 ZIP 파일 시스템으로 옮길 때 원자 이동이 지원되지 않으면 `AtomicMoveNotSupportedException`이 발생한다. 일반 이동으로 재시도하면 원자성 요구를 충족하지 못한다.

macOS APFS의 같은 디렉터리에 내용이 `ABC`인 임시 파일과 `OLD`가 든 대상 파일을 매번 다시 만들어 이동했다. JBR 25와 Oracle JDK 27에서 결과가 같았다.

| 이동 옵션 | 대상 파일의 내용 |
|---|---|
| 없음 | `OLD` 유지 |
| `ATOMIC_MOVE` | `ABC`로 교체 |
| `ATOMIC_MOVE` + `REPLACE_EXISTING` | `ABC`로 교체 |

옵션 없는 호출은 `FileAlreadyExistsException`을 던졌고 임시 파일도 남았다. 두 원자 이동은 정상 반환했고 임시 경로는 사라졌다.

#### 텍스트 작성기를 닫은 뒤 파일을 게시한다

`Files.newBufferedWriter(temp, UTF_8)`에 `"A😀".substring(0, 2)`를 쓰면 `A`와 이모지의 앞쪽 UTF-16 코드 단위만 전달된다. JBR 25와 Oracle JDK 27에서 `flush()`는 성공했고, 임시 파일에는 `A`의 바이트 `41`만 있었다.

| `flush()` 뒤의 동작 | 닫기 | 파일의 바이트 |
|---|---|---|
| 바로 닫기 | 실패 | `41` |
| 이모지의 나머지 코드 단위를 쓰고 닫기 | 성공 | `41 f0 9f 98 80` |

첫 행에서는 `flush()`가 성공해도 `close()`에서 `MalformedInputException`이 발생했다. 인코딩 오류는 쓰기·버퍼 비우기·닫기 중에 발생할 수 있다. 임시 파일의 작성기를 `try-with-resources`로 관리하고, 블록이 정상 종료된 뒤에 `ATOMIC_MOVE`를 호출한다.

#### 출력 버퍼를 비운 뒤 파일을 동기화한다

macOS의 빈 로컬 파일에서 `FileOutputStream`을 8바이트 용량의 `BufferedOutputStream`으로 감싸고 `AB` 두 바이트를 썼다. `force(true)`는 하위 스트림의 `getChannel()`로 얻은 채널에서 호출했다. 출력 스트림을 열어 둔 채 단계마다 `Files.readAllBytes(path)`로 파일을 새로 열었다. JBR 25와 Oracle JDK 27에서 같은 결과를 얻었다.

| 호출 직후 | 파일에서 읽은 값 |
|---|---|
| 버퍼에 `AB`를 쓴 뒤 | 빈 파일 |
| 버퍼를 비우기 전 `force(true)` | 빈 파일 |
| `flush()` | `AB` |
| 버퍼를 비운 뒤 `force(true)` | `AB` |

`flush()`가 바이트를 하위 `FileOutputStream`에 전달한다. 이어 `force(true)`가 성공하면, 이 스트림을 통해 변경한 파일 내용과 메타데이터가 로컬 저장장치에 기록된다는 계약이 있다. 표에서 확인한 값은 파일을 다시 열어서 읽은 바이트다. [[파일 시스템 기초#페이지 캐시와 쓰기 경로|운영체제가 쓰기를 받아들이는 시점과 저장장치에 동기화하는 시점]]

임시 파일로 기존 이름을 교체하고 장애 뒤에도 그 이름을 남기려면 디렉터리 엔트리 동기화까지 확인한다. [[파일 시스템 기초#같은 이름에 새 파일 게시하기|Linux에서 파일 내용과 디렉터리 엔트리를 동기화하는 순서]]

## 실무 관점
- 파일에 줄 단위로 접근하거나 복사할 때는 `Files`를 쓴다. 삭제에 실패하면 `File.delete()`는 `false`를, `Files.delete()`는 원인을 담은 예외를 준다. 심볼릭 링크 자체는 `Files.isSymbolicLink(path)`로 확인한다.
- 소켓처럼 `SelectableChannel`을 구현한 채널만 논블로킹 모드로 `Selector`에 등록할 수 있다. 파일 채널은 등록할 수 없다. 한 연결의 대기가 다른 연결에 미치는 영향은 [[#Q. 서버에 `Selector`와 가상 스레드 중 무엇을 쓸까?|소켓 A와 B를 처리하는 두 방식]]에서 비교한다.
- 파일을 매핑했다면 [[#Q. 파일 채널을 닫으면 매핑도 풀릴까?|채널을 닫은 뒤에도 바이트를 읽을 수 있는지]]와 [[프로세스 간 통신#두 JVM이 같은 파일에서 보는 한 바이트|다른 프로세스에도 변경이 보이는지]]를 구별한다. 대용량 파일은 접근할 페이지를 저장장치에서 가져와야 할 때 지연이 커질 수 있다.
- `APPEND` 모드에서 `FileChannel.write(buffer)`는 파일 끝에 쓴다. 끝으로 이동하고 쓰는 동작의 원자성과 위치를 명시한 `write(buffer, position)`의 결과는 시스템에 따라 달라진다. 지정 위치에 쓰는 채널은 `WRITE`로 열고 `APPEND`를 주지 않는다. 이때 위치를 명시한 쓰기는 채널의 현재 위치를 바꾸지 않는다. [[파일 시스템 기초#지정한 위치에 쓰기와 현재 오프셋|지정 위치와 파일 끝이 다른 경우]]도 함께 본다.

### 파일 구간 잠금과 채널의 수명

파일 `ABCD`를 채널 A로 열고 첫 두 바이트 `AB`에 배타 잠금을 잡았다. 같은 JVM에서 같은 파일을 채널 B로도 열었다. macOS 26.7.3에서 JBR 25.0.3과 Oracle JDK 27.0.1.1로 `tryLock()` 요청을 비교했다.

| 잠금을 요청한 곳 | 구간 | 관찰한 결과 |
|---|---|---|
| 같은 JVM · 채널 B | `AB` | 중복 구간 예외 |
| 다른 JVM · B를 닫기 전 | `AB` | `null` |
| 다른 JVM · B를 닫기 전 | `CD` | 성공 |
| 다른 JVM · B만 닫은 뒤 | `AB` | 성공 |

첫 행의 예외는 `OverlappingFileLockException`이다. 마지막 행에서 A는 열려 있었고, A가 반환한 `FileLock`의 `isValid()`도 `true`였다. 이 환경에서는 같은 파일을 연 다른 채널을 닫으면서 OS의 구간 잠금이 풀렸다.

Java API는 이 차이가 운영체제에 따라 생길 수 있어, 한 파일에 필요한 잠금은 전용 채널 한 곳에서 관리할 것을 권한다. 잠금을 유지하는 동안에는 같은 JVM에서 그 파일을 읽고 쓰는 다른 채널의 종료도 함께 관리한다. 같은 JVM에서 스레드끼리 임계 구역을 보호하려면 자바의 락을 쓴다.

### transferTo의 부분 전송과 진행량

`FileChannel.transferTo(position, count, target)`은 요청한 `count` 중 실제 전송한 바이트 수를 반환한다. 이때 **원본 채널의 현재 위치는 그대로**다. 다음 시작점 `offset`에 반환값을 더하고 남은 `count`에서 그만큼 뺀다. 같은 시작점을 다시 넘기면 이미 보낸 바이트를 중복 전송할 수 있다.

`ABCD`가 든 파일에서 원본 채널의 `position`을 1로 두고, 별도 `offset` 0에서 4바이트를 전송하기 시작했다. 대상은 허용량만큼만 쓰고 그 양이 0이면 `write()`에서 0을 반환하는 테스트용 `WritableByteChannel`이다. JBR 25와 Oracle JDK 27에서 호출 뒤 값을 비교했다.

| 대상 허용량 | 반환 | 다음 `offset` | 원본 `position` |
|---:|---:|---:|---:|
| 2 B | 2 | 2 | 1 |
| 0 B | 0 | 2 | 1 |
| 2 B | 2 | 4 | 1 |

둘째 호출 뒤에도 대상에는 `AB`만 있다. 다시 쓸 수 있게 되면 같은 `offset` 2에서 이어서 전송해 `ABCD`를 완성한다.

반환값이 0이면 먼저 원본 파일의 크기가 바뀌었는지, 대상이 더 받을 수 있는지 확인한다. 논블로킹 소켓의 쓰기 공간이 찼다면 쓰기 가능 통지를 기다린다. 전체 시간 제한도 둔다. 진전 없이 같은 호출을 반복하면 CPU를 소모한다.

Java 25의 `transferTo`는 플랫폼의 효율적인 전송 경로를 활용할 수 있다. 모든 대상 채널에서 zero-copy가 보장되지는 않는다.

### 파일에서 BC를 읽었는데 다음 바이트가 또 B라면

`ABCD`가 든 파일을 매번 새로 열어 `channel.position(1)`로 `B` 앞에 둔다. 빈 2바이트 버퍼 `dst`에 `channel.read(dst)` 또는 `channel.read(dst, 1)`로 읽었다. JBR 25와 Oracle JDK 27에서 두 호출 모두 `BC`를 읽고 2를 반환했다. `dst.position()`도 2였다.

첫 호출 직후 **파일 위치**를 확인하고 `dst.clear().limit(1)`로 한 바이트만 받을 수 있게 했다. 이어 `channel.read(dst)`를 호출하면 무엇을 읽을까?

```text
read(dst)    → 위치 3 → D
read(dst, 1) → 위치 1 → B
```

위치를 명시한 읽기는 `channel.position()`을 바꾸지 않는다. [[파일 시스템 기초#읽은 위치를 공유하는 경우|복제한 fd에서 pread로 BC를 읽을 때]]도 다음 읽기에 쓸 오프셋은 그대로다.

### 건너뛴 위치와 실제로 읽을 수 있는 바이트 수

macOS 로컬 파일에 `AB` 두 바이트를 넣고, 매 호출마다 파일을 처음부터 다시 열었다. JBR 25와 Oracle JDK 27에서 여는 방식에 따라 결과가 달랐다.

`FileInputStream`의 생성자로 직접 연 경우와 `Files.newInputStream()`으로 연 경우를 비교한다. 이동량은 `skip(3)`의 반환값이고 마지막 열은 정확히 3바이트를 건너뛰려는 `skipNBytes(3)`의 결과다.

| 여는 방식 | 이동량 | `skipNBytes` |
|---|---:|---|
| 생성자 | 3 | 정상 반환 |
| `Files` 메서드 | 2 | 파일 끝에서 실패 |

`skipNBytes()`의 기본 구현은 같은 스트림의 `skip()`이 돌려준 이동량을 사용한다. 이 예의 `FileInputStream`은 EOF를 지나 위치 3까지 이동했고 다음 `read()`는 `-1`이었다. `Files.newInputStream()`은 파일 끝까지 2바이트만 이동해 남은 1바이트를 확인할 때 `EOFException`이 발생했다.

**3바이트 헤더가 실제로 있는지** 확인하려면 `readNBytes(3)`이 돌려준 배열의 길이를 본다. 이 파일을 처음부터 읽으면 두 방식 모두 `AB` 두 바이트만 반환했다.

#### 배열을 다 채우지 못하면 항상 EOF인가?

`InputStream`의 기본 `read(b, 0, 3)`은 단일 바이트 `read()`를 반복한다. JBR 25와 Oracle JDK 27에서 길이 3인 배열 `b`를 준비하고 `read()`만 재정의해 결과를 비교했다.

| `read()`가 차례로 돌려준 결과 | 일괄 읽기 결과 |
|---|---|
| 첫 호출에서 `IOException` | 예외 전파 |
| `A` 다음 `IOException` | 1, `b[0]`은 `A` |
| `A` 다음 `-1` | 1, `b[0]`은 `A` |

마지막 두 경우는 반환값과 배열만으로 구별할 수 없다. 일괄 읽기 자체를 재정의한 스트림은 해당 구현의 오류 처리 방식도 확인한다.

## 심화 Q&A

### Q. `Selector`는 한 스레드로 여러 연결을 어떻게 처리할까?
여러 논블로킹 채널의 관심 연산을 한 `Selector`에 등록하고 준비된 키를 골라 처리한다. `select()`가 반환하면 한 스레드가 연결 수락이나 읽기·쓰기를 차례로 시도할 수 있다.

`Selector`가 알려 주는 것은 **시도할 준비가 됐다는 신호**다. 실제로 0바이트만 읽거나 일부만 쓸 수도 있어 처리한 양과 다음에 받을 이벤트를 갱신한다. `AsynchronousSocketChannel`은 요청한 작업의 완료를 전달한다.

어떤 운영체제 기능으로 준비 상태를 알릴지는 JDK·OS·`SelectorProvider`에 따라 달라진다. Netty 4.1의 NIO 전송에서 `NioEventLoop`는 JDK 셀렉터를 쓴다. 별도 네이티브 전송은 Linux의 epoll이나 macOS/BSD의 kqueue를 직접 쓸 수 있다.

`selectedKeys()`에는 [[#Q. selectNow가 0을 반환해도 읽을 데이터가 남아 있을 수 있는가?|이전 선택에서 넣은 키가 남을 수 있다]]. 반복 중 처리한 키는 `Iterator.remove()`로 뺀다. `SelectionKey.cancel()`은 키를 즉시 무효화하고, 등록 집합에서 제거하는 일은 다음 선택에서 처리된다. 선택 대기 중 인터럽트는 `select()`를 반환시키며 인터럽트 상태와 열린 `Selector`는 유지한다.

- **연결을 받을 때** 논블로킹 `ServerSocketChannel.accept()`는 기다리는 연결이 없으면 `null`을 반환한다. 연결을 받으면 새 `SocketChannel`은 블로킹 모드로 시작한다. `Selector`에 등록하기 전에 `configureBlocking(false)`를 호출한다. [[소켓 프로그래밍 기초#Q. 리스닝 소켓이 논블로킹이면 accept 결과도 논블로킹인가?|운영체제의 네이티브 호출과 Java 채널의 초기 모드]]를 구분한다.
- **연결을 시작할 때** 논블로킹 `SocketChannel.connect()`가 `false`를 반환하면 연결이 진행 중이다. `OP_CONNECT` 준비 통지 뒤 `finishConnect()`로 완료 여부를 확인한다.

### Q. selectNow가 0을 반환해도 읽을 데이터가 남아 있을 수 있는가?

읽을 데이터가 남아 있어도 이번 선택에서 준비 연산 집합이 갱신된 키가 없으면 `selectNow()`는 0을 돌려준다. `selectedKeys().size()`에는 이전 선택에서 추가해 아직 제거하지 않은 키도 포함된다.

쓰는 끝을 열어 둔 파이프에 `AB`를 넣고, 읽는 끝은 논블로킹으로 설정해 읽기 관심 하나를 등록했다. macOS의 OpenJDK 25·27에서 다음 순서로 확인했다.

| 선택 직전의 조작 | 반환 수 | 선택 집합 크기 |
|---|---:|---:|
| 처음 두 바이트가 준비됨 | 1 | 1 |
| 키도 데이터도 그대로 두고 다시 선택 | 0 | 1 |
| 선택 집합의 키만 빼고 다시 선택 | 1 | 1 |
| 두 바이트를 읽고 키도 뺀 뒤 다시 선택 | 0 | 0 |

셋째 행에서 키를 집합에서 빼도 채널의 등록은 유지된다. 아직 `AB`가 준비돼 있어 같은 키가 다시 선택된다. 마지막 행은 쓰는 끝을 계속 열어 두어 EOF가 준비 상태를 만들지 않는 경우다.

준비 여부를 지금 한 번만 보고 반환하려면 `selectNow()`를 사용한다. Java `select(0L)`의 0은 무기한 대기다. 빈 파이프를 등록하고 호출하면 데이터·깨움·인터럽트 같은 사건을 기다릴 수 있다. Linux `epoll_wait`의 타임아웃 0과 의미가 다르다. [[I O 멀티플렉싱 select poll epoll#Level-Triggered vs Edge-Triggered|준비 통지를 다시 받는 조건]]

#### 한 소켓에서 읽기와 쓰기가 모두 준비되면

macOS의 Oracle JDK 25·27에서 [[소켓 프로그래밍 기초#Q. `accept()` 전에 보낸 데이터는 어디서 기다리는가?|세 바이트를 보낸 뒤 송신을 닫은 연결]]을 받았다. 서버는 쓰기 공간이 남은 이 채널을 논블로킹으로 바꾸고 읽기와 쓰기 관심을 함께 등록했다.

1. 첫 `select(2000)`은 **1**을 반환했다. 같은 키의 `isReadable()`과 `isWritable()`이 모두 `true`였다.
2. 키와 데이터를 그대로 두고 `selectNow()`를 호출하자 **0**이었다. 선택 집합에는 여전히 키 한 개가 있었다.

한 소켓에서 준비된 연산이 둘이어도 [[I O 멀티플렉싱 select poll epoll#Q. 소켓 하나가 읽기와 쓰기 모두 가능하면 반환값은 1인가, 2인가?|운영체제의 select와 poll이 세는 단위]]는 Java의 키와 다르다.

### Q. `ByteBuffer`에서 읽다 남은 바이트를 보존하려면?
남은 바이트에 이어 쓰려면 `compact()`를, 남은 내용을 버리고 새로 쓰려면 `clear()`를 쓴다. 쓰기를 마치면 `flip()`으로 현재 위치를 `limit`에 옮기고 `position`을 0으로 돌린다.

앞에서 읽은 `ABC`를 담은 1,024바이트 버퍼에서 `A`만 꺼냈다. 시작 상태는 `position=1`, `limit=3`이다. 아래 메서드 중 하나를 호출하고 `D`를 한 바이트 쓴 뒤 `flip()`으로 읽을 범위를 정했다.

| `D` 쓰기 전 | 직후 위치 / 한계 | `flip()` 뒤 |
|---|---|---|
| `compact()` | 2 / 1,024 | `BCD` |
| `clear()` | 0 / 1,024 | `D` |

`compact()`는 남은 `BC`를 앞으로 옮겨 다음 쓰기를 2에서 시작한다. `clear()`는 기존 바이트가 메모리에 있어도 다음 쓰기를 0에서 시작한다. `flip()`을 하면 이번에 준비한 범위만 읽게 된다. 표의 결과는 JBR 25.0.3과 Oracle JDK 27.0.1.1에서 같았다.

`flip()`을 건너뛰면 `get()`이나 채널 쓰기는 여전히 현재 위치부터 진행한다. 새 1,024바이트 버퍼에 `ABC`를 채운 직후 `get()`을 부르면 아직 쓰지 않은 3번 위치의 `00`을 읽었다. 용량 3인 버퍼를 가득 채운 같은 실험에서는 `get()`이 `BufferUnderflowException`을 던졌다. 그 상태를 채널에 넘기면 남은 바이트가 0일 수 있다.

`flip()`을 호출했는데도 아무것도 읽히지 않으면 **어떤 `put`을 썼는지** 확인한다. 새 버퍼에서 `put(0, (byte) 65)`는 인덱스 0에 `A`를 쓰되 `position`은 0으로 남긴다. 바로 `flip()`하면 `limit`도 0이다. 인덱스를 생략한 `put((byte) 65)`는 `position`을 1로 옮겨 `flip()` 뒤 한 바이트를 읽을 수 있다.

#### UTF-8 한 글자가 두 번의 읽기에 걸치면

`A가B`를 UTF-8로 읽으면 `가`는 세 바이트 `EA B0 80`이다. 4바이트짜리 입력 버퍼에 처음 세 바이트만 도착했다. `StandardCharsets.UTF_8.newDecoder()`로 디코더를 만들고, 출력 버퍼에는 네 글자를 담을 공간을 뒀다.

```text
첫 입력   41 EA B0
          A  └───┘ 가의 앞부분
다음 입력 80 42
          ↑   B
          가의 마지막 바이트
```

`decode(in, out, false)`는 `A`를 쓰고 `UNDERFLOW`를 반환했다. `false`는 뒤에 입력이 더 올 수 있다는 뜻이다. `UNDERFLOW`는 현재 입력만으로 더 쓸 문자가 없다는 뜻이다. `41`만 넣어도 같은 결과가 나오지만 **입력 버퍼에 남은 바이트 수**가 다르다.

- `41`만 넣으면 다 읽었으므로 `remaining()`은 0이다.
- `41 EA B0`를 넣으면 `position`은 1, `remaining()`은 2다. `EA B0`는 다음 바이트를 기다린다.

이제 `EA B0`가 남은 두 번째 경우를 보자. JBR 25와 Oracle JDK 27에서 다음 두 바이트를 넣기 직전의 동작만 바꿨다. 각각 이어서 `80 42`를 쓰고 `flip()`한 뒤 같은 디코더에 `decode(in, out, true)`로 마지막 입력을 알렸다.

- `compact()`를 썼다면 `EA B0 80 42`가 전달된다. 디코딩과 `flush(out)`까지 마친 출력은 `A가B`다.
- `clear()`를 썼다면 `80 42`만 전달된다. 첫 바이트부터 문자를 시작할 수 없어 `MALFORMED[1]`이 반환된다.

처음 세 바이트에서 실제로 파일이 끝났다면 첫 `decode`에 `true`를 넘긴다. 이때 `EA B0`는 불완전한 입력이라 `MALFORMED[2]`가 된다. [[String과 String Pool#키 정규화와 바이트 입력 검증|잘못된 바이트를 처리하는 정책]]도 함께 정한다.

### Q. 파일을 여는 시점과 인코딩 오류를 만나는 시점이 다른 이유는?
`Files.lines()`는 파일을 연 뒤 실제로 줄을 읽을 때까지 디코딩을 미룰 수 있다. 반환받은 `Stream<String>`은 try-with-resources로 닫는다. `Files.readAllLines()`는 호출 중 파일 전체를 읽고 닫은 뒤 `List<String>`을 돌려주므로 대용량 파일에서는 `OutOfMemoryError` 위험도 있다.

JBR 25와 Oracle JDK 27에서 잘못된 UTF-8 바이트열 `C3 28`을 담은 파일을 읽었다.

- `readAllLines()`는 호출 중 `MalformedInputException`을 던졌다.
- `Files.lines()`는 스트림을 반환했다. `findFirst()`로 읽기 시작하자 같은 예외를 원인으로 담은 `UncheckedIOException`이 발생했다.

파일이 없어 열 수 없으면 `Files.lines()` 호출 자체에서 `IOException`이 발생한다.

UTF-8 파일에서 `EF BB BF`로 쓰는 BOM(Byte Order Mark)은 인코딩을 나타내는 표식이다. 이 표식을 읽으면 첫 줄의 첫 문자 `U+FEFF`로 남을 수 있다. JBR 25·Oracle JDK 27에서 `readAllLines()`, `lines()`, [[try-with-resources#동작 원리 / 구조|리더로 첫 줄을 읽는 예제]]에 각각 같은 파일을 주었다. 두 파일 각각에서 세 방식의 첫 줄 값이 같았다.

| 파일의 바이트 | 읽은 첫 줄 | `ABC`와 같은가 |
|---|---|---|
| `41 42 43` | `"ABC"` | `true` |
| `EF BB BF 41 42 43` | `"\uFEFFABC"` | `false` |

두 파일에서 읽은 문자열이 화면에는 모두 `ABC`로 보일 수 있다. `line.equals("ABC")`는 두 번째 파일에서 `false`를 반환한다. `strip()`을 호출해도 맨 앞의 `U+FEFF`는 남는다. 입력 형식에서 BOM을 허용하면 파일 첫 위치의 표식을 따로 처리한다.

#### 첫 줄을 읽은 뒤 열린 파일 디스크립터

macOS에서 JBR 25와 Oracle JDK 27로 같은 파일 `A\nB\n`을 읽었다. `Files.readAllLines()`로 전체를 읽는 경우와 `Files.lines()`로 첫 줄만 찾는 경우를 미리 실행했다. 그 뒤 `UnixOperatingSystemMXBean`의 `getOpenFileDescriptorCount()`로 JVM 프로세스의 열린 fd 수를 재고, 읽기 직전 값과의 차이를 기록했다.

| 관찰 시점 | 열린 fd 변화 |
|---|---:|
| `readAllLines()`가 두 줄을 반환 | 0 |
| `Files.lines()`로 스트림 열기 | +1 |
| `findFirst()`가 `"A"`를 반환 | +1 |
| try-with-resources 블록 종료 | 0 |

첫 줄을 얻은 뒤에도 파일은 열려 있다. 이 예에서는 스트림을 닫을 때 열린 fd 수가 기준값으로 돌아왔다. 프로세스 전체를 세는 이 지표로는 어느 파일이 열려 있는지 알 수 없다.

### Q. 디렉터리를 순회하다 실패한 경로만 건너뛸 수 있는가?

`Files.walkFileTree()`의 방문자가 `visitFileFailed()`에서 `CONTINUE`를 반환하면 실패한 경로를 건너뛰고 순회를 이어갈 수 있다.

macOS의 임시 디렉터리에 일반 파일 `ok.txt`와 자기 디렉터리를 가리키는 심볼릭 링크 `loop -> .`를 만들었다. JBR 25와 Oracle JDK 27에서 링크를 따라갈 때(`FOLLOW_LINKS`)와 기본 설정을 비교했다.

| 탐색 방식 | 실패를 받은 곳 | 결과 |
|---|---|---|
| 기본 `walk` | 없음 | `loop`와 `ok.txt` 열거 |
| 링크를 따라가는 `walk` | 스트림의 `toList()` | 순회 중단 |
| 링크를 따라가는 방문자 | `visitFileFailed()` | `loop` 실패, `ok.txt` 방문 |

- **스트림**을 소비할 때 `UncheckedIOException`이 발생했다. `getCause()`는 `loop`의 `FileSystemLoopException`을 돌려줬다. `walk()`로 연 스트림은 try-with-resources로 닫는다.
- **방문자**는 `FileSystemLoopException`을 직접 받았다. 실패한 `loop`를 기록하고 나머지 파일을 방문했다.

### Q. 파일 채널을 닫으면 매핑도 풀릴까?
`FileChannel.map()`으로 만든 `MappedByteBuffer`는 채널을 닫은 뒤에도 쓸 수 있다. 매핑을 직접 해제하는 표준 `unmap()`이 없어 버퍼가 수거될 때까지 매핑이 남을 수 있다. 운영체제가 매핑 중인 파일의 삭제나 이동을 제한한다면 채널만 닫고 파일을 바꾸는 작업이 실패할 수 있다.

- **언제 해제할까?** Java 22부터 `FileChannel.map(MapMode, long, long, Arena)`로 만든 `MemorySegment`도 채널을 닫은 뒤에 쓸 수 있다. 닫을 수 있는 `Arena`를 선택하면 그 `Arena`를 닫을 때 매핑을 해제한다. `Arena.ofConfined()`로 만들었다면 생성한 스레드에서만 접근한다.
- **언제 저장할까?** 로컬 파일을 읽기·쓰기 모드로 매핑해 바꿨다면 `MappedByteBuffer.force()`나 `MemorySegment.force()`를 사용한다. `FileChannel.force()`가 보장하는 범위는 채널을 통해 기록한 변경이 기준이다.

macOS에서 내용이 `AB`인 `data.bin`의 두 번째 바이트를 `map(READ_ONLY, 1, 1, arena)`로 매핑했다. 파일 채널을 닫은 뒤에도 세그먼트의 오프셋 0에서 `B`를 읽을 수 있었다(JBR 25·Oracle JDK 27).

| 이어서 한 일 | 기존 매핑 | 파일의 둘째 바이트 |
|---|---|---|
| `data.bin` 삭제 | `B` | 이름 없음 |
| 같은 이름으로 `CD` 생성 | `B` | `D` |
| `arena.close()` | 접근 실패 | `D` |

arena를 닫은 뒤 기존 세그먼트에 접근하면 `IllegalStateException`이 발생한다. 새 파일은 그대로 읽을 수 있다. [[런타임 데이터 영역#^mapped-pool-alignment|같은 매핑의 JVM 집계값]]으로 매핑의 수명과 메모리 수치를 이어서 본다.

### Q. 서버에 `Selector`와 가상 스레드 중 무엇을 쓸까?
관심 연산과 부분 쓰기를 직접 관리한다면 `Selector`를, 연결마다 읽기·처리 순서를 블로킹 코드로 유지하려면 가상 스레드를 검토한다. 소켓 A는 다음 바이트를 기다리고 B에는 데이터가 있다고 하자.

- `Selector`는 준비된 B를 골라 처리한다. 그 도중 블로킹 호출을 하면 같은 루프가 A의 다음 이벤트도 처리하지 못한다.
- 가상 스레드 A가 소켓 읽기 대기로 캐리어를 내놓으면 같은 캐리어에서 가상 스레드 B를 실행할 수 있다. 두 방식 모두 많은 연결을 더 적은 수의 운영체제 스레드로 다룰 수 있다.

긴 CPU 계산은 두 모델 모두에서 코어를 점유한다. DB 연결처럼 수가 제한된 자원을 몇 개까지 빌려줄지도 따로 정한다. [[가상 스레드#실행 중 동시성과 대기 중 요청 수를 나눠 제한한다|자원을 사용 중인 작업과 기다리는 요청]]을 구분하는 이유다.

### Q. `WatchService`의 이벤트 수만큼 파일이 바뀌었는가?
수정 한 번에 이벤트가 여러 개 올 수 있다. 잠깐 생겼다 사라진 파일은 감지하지 못할 수도 있다. `WatchService`의 감지 방식·지연·순서는 플랫폼에 따라 다르다. `OVERFLOW`를 받으면 놓친 이벤트의 개수를 추측하지 말고 감시 디렉터리의 현재 상태를 다시 읽어 처리 상태와 대조한다. 원격 파일시스템의 변경 감지는 보장되지 않는다.

같은 macOS에서 `Selector`는 두 배포판 모두 kqueue를 사용했다. 파일 변경을 감지하는 `WatchService`는 JDK 배포판과 설정에 따라 달랐다.

- Oracle JDK 27.0.1.1의 기본 파일 시스템은 등록한 디렉터리를 주기적으로 확인했다.
- JetBrains Runtime 25.0.3은 기본으로 macOS의 FSEvents를 사용했다. `-Dwatch.service.polling=true`를 지정하자 주기 검사로 바뀌었다.

`ENTRY_MODIFY`는 작성 도중에도 도착할 수 있다. macOS APFS에서 JBR 25.0.3과 Oracle JDK 27.0.1.1로 `AB`를 담을 `feed.txt`를 두 방식으로 준비했다. 작성 단계는 래치로 제어했고, 감시자는 최종 이름의 이벤트를 최대 12초 기다렸다. 두 JDK에서 같은 결과를 관찰했다.

- **직접 쓰기** — 빈 `feed.txt`에 `A`를 쓰고 `flush()` 뒤 멈췄다. 감시자가 읽은 뒤 `B`를 쓰고 닫았다.
- **임시 파일 이동** — `feed.txt`가 없는 디렉터리에서 시작했다. 그 안의 `feed.part`에 `AB`를 모두 쓰고 닫은 뒤 `ATOMIC_MOVE`로 `feed.txt`에 옮겼다.

| 작성 방식 | 감시자가 본 `feed.txt` |
|---|---|
| 직접 쓰기 | `ENTRY_MODIFY` 뒤 `A`, 작성 완료 뒤 `AB` |
| 임시 파일 이동 | 이동 전 파일 없음, `ENTRY_CREATE` 뒤 `AB` |

파일 크기와 수정 시각은 작성 도중에도 바뀐다. 완성된 입력만 처리하려면 작성자와 완료 표식이나 원자적 게시 규약을 정하고, 같은 입력을 다시 받아도 안전하게 처리한다. [[#경로를 복사하고 완성된 파일을 게시하기|임시 파일을 원자적으로 게시하는 방법]]

이벤트 처리 후 `WatchKey.reset()`으로 다시 통지받을 수 있게 한다. `false`이면 등록이 무효하므로 감시 대상의 존재와 재등록 조건을 확인한다.

### Q. `ByteBuffer` 뷰는 바이트 순서도 공유할까?
새 뷰는 원본의 바이트를 공유하지만 바이트 순서는 `BIG_ENDIAN`으로 시작한다. `duplicate()`, `slice()`, `asReadOnlyBuffer()`로 만든 `ByteBuffer` 뷰는 위치·한계·마크도 각각 따로 관리한다.

`byte[] a = {10, 20, 30, 40};`에서 `ByteBuffer.wrap(a, 1, 2)`를 만든 뒤 `slice()`를 호출했다. 두 뷰를 만든 직후 `get(i)`로 읽을 수 있는 절대 인덱스 `i`를 배열 값에 맞춰 표시했다. `-`는 현재 읽을 수 없는 칸이다.

```text
배열 인덱스   0   1   2   3
배열 값      10  20  30  40
wrap의 i      0   1   2   -
slice의 i     -   0   1   -
```

`wrap`의 위치·한계·용량은 `1 / 3 / 4`다. 상대 읽기 `get()`은 위치 1에서 시작하지만 절대 읽기 `get(0)`은 10이다. 절대 인덱스도 한계인 3보다 작아야 하므로 `get(3)`은 `IndexOutOfBoundsException`을 던진다.

`slice()`는 `0 / 2 / 2`로 시작한다. 이 뷰의 `get(0)`은 20이고 그 자리에 22를 쓰면 원본도 `a[1] == 22`가 된다.

여러 바이트를 수로 읽는다면 순서도 맞춘다. JBR 25와 Oracle JDK 27에서 `01 00 00 00`을 리틀 엔디언 원본의 `getInt(0)`으로 읽으면 1이다. 세 종류의 새 뷰는 모두 첫 바이트 `01`을 가장 높은 자리로 읽어 16,777,216을 반환했다. `source.slice().order(source.order())`처럼 바이트 순서를 맞추면 다시 1이다.

`asIntBuffer()` 같은 타입별 뷰는 생성 당시 원본의 바이트 순서를 고정한다. 이후 원본의 order를 바꿔도 기존 타입별 뷰의 순서는 바뀌지 않는다. 읽기 전용 뷰도 원본을 통한 바이트 변경은 보이므로 불변 스냅샷이 아니다. 원본 재사용이나 다른 스레드의 변경과 격리하려면 실제 바이트 복사 또는 명시적인 소유권·동기화가 필요하다.

작은 직접 버퍼 뷰만 보관할 때 원본 할당이 얼마나 남는지는 [[런타임 데이터 영역#^direct-slice-retention|1바이트 뷰와 direct 버퍼 풀을 비교한 예]]에서 확인한다.

## 관련 개념
- [try-with-resources](try-with-resources.md) — 채널 사용과 닫기가 모두 실패할 때 어느 예외를 호출자가 받는지 확인한다.
- [Checked와 Unchecked 예외](Checked와%20Unchecked%20예외.md) — 파일 읽기에서 받은 `IOException`을 어느 계층으로 전파할지 정한다.
- [파일 시스템 기초](../../컴퓨터%20과학/운영체제%20심화/파일%20시스템%20기초.md) — 버퍼에서 파일로 쓴 바이트와 저장장치에 동기화한 내용을 구분한다.

## 참고 자료

### 파일 읽기와 쓰기, 게시와 잠금

- [Java SE 11 Path.of](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/nio/file/Path.html#of(java.lang.String,java.lang.String...)) — 문자열을 기본 파일 시스템의 경로로 변환.
- [Java SE 25 Buffer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/Buffer.html) · [Java SE 27 Buffer](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/nio/Buffer.html) — 상대 접근과 `flip()`·`clear()`가 `position`과 `limit`을 바꾸는 방식.
- [Java SE 25 ByteBuffer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/ByteBuffer.html) — 인덱스 지정 여부에 따른 `put`의 위치 변화, `compact()`의 남은 바이트 이동, `wrap()`의 범위, 뷰의 공유 내용·독립 위치와 바이트 순서.
- [Java SE 25 FileChannel](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileChannel.html) · [Java SE 27 위치 지정 읽기](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/nio/channels/FileChannel.html#read(java.nio.ByteBuffer,long)) — `read()`의 반환값과 파일 위치, `APPEND` 모드 위치 쓰기의 플랫폼 의존성, `transferTo`의 부분 전송·원본 위치, 매핑 수명과 `force`의 범위.
- [Java SE 27 ReadableByteChannel.read](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/nio/channels/ReadableByteChannel.html#read(java.nio.ByteBuffer)) — 읽은 바이트 수만큼 전진하는 대상 버퍼의 위치.
- [Java SE 25 Files](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html) — `readAllLines`·`lines`의 자원 수명, `copy` 실패 뒤의 대상과 `move(ATOMIC_MOVE)`의 제공자별 교체 계약.
- [Java SE 25 Files.newBufferedWriter](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html#newBufferedWriter(java.nio.file.Path,java.nio.charset.Charset,java.nio.file.OpenOption...)) — 문자 인코딩 오류가 쓰기·flush·닫기 단계에서 발생할 수 있는 범위.
- [Java SE 25 BufferedOutputStream.flush](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedOutputStream.html#flush()) — 버퍼에 남은 바이트를 하위 스트림으로 전달.
- [Java SE 25 FileLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileLock.html) · [Java SE 27 FileLock](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/nio/channels/FileLock.html) — JVM 단위의 구간 잠금과 별도 채널 종료의 영향.
- [Java SE 25 FileInputStream.skip](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/FileInputStream.html#skip(long)) · [InputStream.skipNBytes](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html#skipNBytes(long)) — EOF를 지나는 위치 이동과 기본 `skipNBytes()`의 진행량 확인.
- [Java SE 25 InputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html) — 기본 일괄 읽기의 부분 반환과 `IOException` 경계.

### 채널의 준비 상태와 연결 처리

- [Java SE 25 Selector](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/Selector.html) — 준비 상태, `selectedKeys()` 갱신·취소한 키의 등록 제거, 기다리는 스레드의 인터럽트.
- [Java SE 25 Pipe](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/Pipe.html) — 쓰는 끝과 읽는 끝이 연결된 단방향 바이트 채널.
- [Java SE 25 ServerSocketChannel.accept](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/ServerSocketChannel.html#accept()) — 논블로킹 accept와 반환 채널의 초기 모드.
- [Java SE 25 SocketChannel](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/SocketChannel.html) — 논블로킹 `connect()`와 `finishConnect()`.
- [OpenJDK 27 macOS의 DefaultSelectorProvider](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/macosx/classes/sun/nio/ch/DefaultSelectorProvider.java#L31-L38) — 기본 셀렉터의 kqueue 선택.
- [Netty 4.1 NioEventLoop](https://netty.io/4.1/api/io/netty/channel/nio/NioEventLoop.html) — NIO 채널을 셀렉터로 처리하는 이벤트 루프.
- [Netty Native Transports](https://netty.io/wiki/native-transports.html) — Linux epoll과 macOS/BSD kqueue 네이티브 전송 선택.

### 문자 복원과 파일 순회, 매핑 수명

- [Java SE 25 CharsetDecoder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/CharsetDecoder.html) · [CoderResult](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/CoderResult.html) — 입력 위치·`UNDERFLOW`, 마지막 입력의 불완전한 바이트 처리와 `flush`.
- [Unicode UTF-8과 BOM](https://www.unicode.org/faq/utf_bom.html) — UTF-8 파일 첫머리에 쓰는 `U+FEFF`의 바이트 표현과 의미.
- [Java SE 25 UnixOperatingSystemMXBean](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.management/com/sun/management/UnixOperatingSystemMXBean.html#getOpenFileDescriptorCount()) — JVM 프로세스의 열린 파일 디스크립터 수.
- [Java SE 25 Files.walk](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html#walk(java.nio.file.Path,java.nio.file.FileVisitOption...)) · [Files.walkFileTree](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html#walkFileTree(java.nio.file.Path,java.util.Set,int,java.nio.file.FileVisitor)) — 스트림 소비 중 I/O 예외와 방문 실패 콜백.
- [Java SE 25 Arena](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Arena.html) — 닫을 수 있는 arena의 수명과 confined arena의 소유 스레드 제한.
- [Java SE 25 MemorySegment.force](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/MemorySegment.html#force()) — 매핑된 세그먼트의 내용 반영.

### 디렉터리 변경 감지

- [Java SE 25 WatchService](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/WatchService.html) — 플랫폼 의존·폴링·미완료 쓰기와 OVERFLOW 이후 재조회.
- [Java SE 25 WatchKey](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/WatchKey.html) — 키의 reset·무효화·재큐잉 계약.
- [OpenJDK 27 macOS의 BsdFileSystem](https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/macosx/classes/sun/nio/fs/BsdFileSystem.java#L51-L57) · [JBR 25.0.3의 BsdFileSystem](https://github.com/JetBrains/JetBrainsRuntime/blob/aa719f98f3da/src/java.base/macosx/classes/sun/nio/fs/BsdFileSystem.java#L51-L57) — OpenJDK의 주기 검사와 JBR의 `watch.service.polling` 설정에 따른 구현 선택.
- [JBR 25.0.3의 MacOSXWatchService](https://github.com/JetBrains/JetBrainsRuntime/blob/aa719f98f3da/src/java.base/macosx/classes/sun/nio/fs/MacOSXWatchService.java#L346-L363) — macOS 파일 이벤트의 FSEvents 기반 구현.
