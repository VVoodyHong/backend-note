---
category: "Java/예외 처리와 IO"
tags: ["java", "io", "nio", "논블로킹", "파일시스템"]
updated: 2026-12-01
---

# Java NIO

## 핵심 정의
Java NIO(New IO)는 Java가 버퍼(Buffer)에 데이터를 담고 채널(Channel)을 통해 읽거나 쓰도록 지원하는 API다. 여러 채널의 준비 상태를 함께 확인할 때는 셀렉터(Selector)를 사용한다.

Java 1.4에서 `java.nio`가 도입되었고, Java 7의 NIO.2에서 경로·파일을 다루는 `Path`·`Files`와 파일 변경을 감시하는 `WatchService`가 추가됐다.

`java.io`도 바이트 배열을 이용한 일괄 읽기를 지원한다. NIO는 명시적인 버퍼 상태와 채널을 결합하고, 선택 가능한 네트워크 채널을 논블로킹 모드로 등록하는 기능을 제공한다. 이 기능으로 하나의 스레드가 여러 채널을 동시에 감시하는 논블로킹(non-blocking) 멀티플렉싱 IO가 가능해진다.

## 동작 원리 / 구조

### 파일의 세 바이트가 버퍼를 지나는 과정

파일 채널(`FileChannel`)이 바이트를 읽어 버퍼(`ByteBuffer`)에 놓으면 `position`은 쓴 만큼 앞으로 이동한다. 이 버퍼를 읽기 전에 `flip()`을 호출하면 방금 쓴 자리가 `limit`이 되고 `position`은 0으로 돌아간다. 아래에서는 `A`, `B`, `C`가 차지한 세 칸만 읽게 된다.

새 작업 디렉터리에서 `printf '%s' ABC > data.txt`로 줄바꿈 없는 세 바이트를 만든 뒤, 같은 디렉터리에서 JShell을 열고 아래 블록을 실행한다. `Path.of()`를 사용하는 이 예제에는 Java 11 이상이 필요하다.

```java
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.file.*;

// 첫 블록의 원시 바이트를 읽는다.
try (FileChannel channel = FileChannel.open(Path.of("data.txt"), StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(1024);
    channel.read(buffer);
    buffer.flip(); // 쓰기 모드 -> 읽기 모드
    while (buffer.hasRemaining()) {
        System.out.printf("%02x ", buffer.get() & 0xff);
    }
}
```

첫 `read()`가 파일의 세 바이트를 모두 읽으면 16진수로 `41 42 43`을 출력한다. 버퍼에는 최대 1,024바이트를 담을 수 있고 이 코드는 `read()`를 한 번 호출한다.

| 호출 직후 | 위치 / 한계 | 다음 동작 |
|---|---|---|
| 할당 | 0 / 1,024 | 인덱스 0부터 채운다. |
| 3바이트 읽기 | 3 / 1,024 | 다음 쓰기 위치는 3이다. |
| `flip()` | 0 / 3 | 인덱스 0부터 세 바이트를 읽는다. |
| `get()` 3회 | 3 / 3 | 출력은 `41 42 43`이고 남은 바이트는 없다. |

`flip()` 직후 `mark()`를 호출해 위치 0을 기억해 두면, `get()`으로 `41`을 읽은 뒤 `reset()`으로 돌아가 같은 `41`을 다시 읽을 수 있다. `clear()`, `flip()`, `compact()`는 기존 mark를 지운다. 그 뒤 새 mark를 만들기 전에 `reset()`을 호출하면 `InvalidMarkException`이다.

채널의 종류와 열린 모드에 따라 읽기·쓰기·양방향이 가능하다. 파일 채널은 `Selector`에 등록할 수 없고, 논블로킹 소켓처럼 `SelectableChannel`을 구현한 채널을 등록할 수 있다.

이 예제는 한 번 읽은 바이트만 출력한다. 파일 전체는 EOF까지 반복해서 읽어야 하며 UTF-8 텍스트를 바이트별 `char` 캐스팅으로 해석하면 다국어가 깨진다. 텍스트는 `Files.newBufferedReader()`나 상태를 유지하는 `CharsetDecoder`로 디코딩한다. `FileChannel`은 `SelectableChannel`이 아니므로 Selector에 등록할 수 없다.

### 경로를 복사하고 완성된 파일을 게시하기

`Path`는 파일의 경로를 나타내고 `Files`는 그 경로의 내용을 복사하거나 속성을 읽는다. 예를 들어 `File.delete()`는 삭제 실패를 `false`로 돌려주고, `Files.delete()`는 원인을 예외로 전달한다. 심볼릭 링크 자체를 검사할 때는 `Files.isSymbolicLink(path)`를 쓴다. 파일 변경을 알리는 `WatchService`는 플랫폼에 따라 네이티브 이벤트 또는 폴링을 사용한다.

```java
Path source = Path.of("data.txt");
Path target = Path.of("data-copy.txt");
Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);
List<String> lines = Files.readAllLines(target);
System.out.println(lines); // [ABC]
```

앞 블록에서 만든 `data.txt`를 같은 작업 디렉터리에서 복사했으므로 정상 종료한 복사본의 첫 줄은 `ABC`다. Java SE 25의 `Files.copy`가 도중에 실패하면 불완전한 대상 파일이 남을 수 있다. `REPLACE_EXISTING`을 사용했으면 기존 내용이 새 파일의 일부로 바뀌었을 수도 있다.

완성된 파일은 같은 파일 저장소의 임시 경로에 준비한 뒤 `Files.move(temp, target, StandardCopyOption.ATOMIC_MOVE)`로 게시한다. 예를 들어 기본 파일 시스템에서 ZIP 파일 시스템으로 옮기는데 원자 이동이 지원되지 않으면 `AtomicMoveNotSupportedException`이 난다. 일반 이동으로 재시도하면 원자성 요구를 충족하지 못한다. `ATOMIC_MOVE`를 지정하면 다른 옵션은 무시되며, 이미 있는 대상을 교체할지는 제공자에 따른다.

장애 이후의 내구성까지 필요하면 파일 내용과 디렉터리 엔트리 동기화를 확인한다. [[파일 시스템 기초]] 참고.

## 실무 관점
- 한 스레드가 여러 소켓의 준비 상태를 기다리는 서버라면 `Selector`에 채널과 관심 연산을 등록한다. 파일의 줄을 읽거나 복사하는 작업에서는 위 예시처럼 `Files`로 바로 처리한다.
- 이벤트 루프를 쓰는 서버에서는 한 연결에서 오래 걸리는 작업이 같은 루프의 다른 연결을 얼마나 기다리게 하는지 확인한다. Netty가 사용하는 전송 구현은 JDK NIO 또는 운영체제 전용 구현일 수 있다.
- 가상 스레드에서는 블로킹 소켓 읽기를 기다릴 때 JVM이 보통 캐리어 스레드를 다른 작업에 쓸 수 있게 한다. Selector 모델은 애플리케이션이 어느 연결의 읽기·쓰기를 재개할지 직접 고른다. 두 방식 모두 많은 연결을 적은 수의 OS 스레드로 다룰 수 있다.
- 파일 채널을 닫는 시점과 메모리 매핑을 해제하는 시점은 다를 수 있다. 매핑을 해제할 시점을 직접 정하려면 닫을 수 있는 `Arena`로 매핑을 만든다.
- 매핑의 쓰기를 다른 프로세스와 공유할지는 모드에 따라 결정한다. [[프로세스 간 통신#두 JVM이 같은 파일에서 보는 한 바이트|READ_WRITE와 PRIVATE의 출력]]에서 파일과 버퍼가 언제 같은 값을 갖는지 확인할 수 있다. 대용량 파일을 매핑했을 때의 지연은 접근한 페이지가 이미 메모리에 있는지, 저장장치에서 먼저 읽어야 하는지에 따라서도 달라진다.
- `APPEND` 모드에서 `FileChannel.write(buffer)`는 파일 끝에 쓴다. 끝으로 이동하고 쓰는 동작의 원자성과 위치를 명시한 `write(buffer, position)`의 결과는 시스템에 따라 달라진다. 지정 위치에 쓰는 채널은 `WRITE`로 열고 `APPEND`를 주지 않는다. 이때 위치를 명시한 쓰기는 채널의 현재 위치를 바꾸지 않는다. [[파일 시스템 기초]] 참고.
- `FileChannel.tryLock()`에서 다른 프로세스가 겹치는 구간을 잠그고 있으면 `null`을 반환한다. 같은 JVM이 이미 겹치는 구간을 잠갔다면 채널이 달라도 `OverlappingFileLockException`이 발생한다. JVM 안의 스레드끼리 임계 구역을 보호할 때는 자바의 락을 사용한다.

### transferTo의 부분 전송과 진행량

바이트 수를 반환하는 API는 한 번에 전체 요청을 마치지 않을 수 있다. 예컨대 `InputStream`의 기본 배열 읽기 구현은 첫 바이트 이전의 `IOException`은 전파하지만, 일부를 읽은 뒤의 예외는 그 호출에서 읽은 바이트 수로 돌려준다. 짧은 반환만으로 EOF와 실패를 단정할 수 없다.
Java 25 `FileChannel.transferTo(position, count, target)`은 최대 count만큼 전송을 시도하고 실제 전송량을 반환한다. 파일이 작거나 대상이 더 받지 못하면 부분 전송 또는 0을 반환할 수 있다. 이 메서드는 원본 FileChannel의 현재 position을 바꾸지 않으므로, 반복 전송에서는 반환값만큼 별도의 offset을 전진시키고 남은 count를 줄여야 한다. 원래 position으로 반복하면 같은 바이트를 중복 전송한다.

0은 무조건 EOF라는 뜻이 아니다. 원본 파일 크기·변경 여부와 대상의 준비 상태를 구분하고, 논블로킹 소켓이라면 쓰기 가능 통지를 기다리는 등 진행 재개 조건과 전체 시간 제한을 둔다. 0을 반환하는 동안 같은 호출을 쉬지 않고 반복하면 CPU 스핀이 발생한다. 이 API는 플랫폼의 효율적인 전송 경로를 사용할 수 있다는 계약이며 모든 대상 채널에서 zero-copy를 보장하지 않는다.

## 심화 Q&A

### Q. NIO의 Selector가 어떻게 하나의 스레드로 수천 개의 커넥션을 처리할 수 있는가?
A. 스레드 하나가 여러 논블로킹 채널의 수락·읽기·쓰기 관심을 등록하고, `select()`가 반환하면 준비된 키를 처리한다. 연결마다 전용 플랫폼 스레드를 둘 필요가 줄어든다. `Selector`가 알리는 것은 준비 상태(readiness)다. `AsynchronousSocketChannel`은 작업 완료(completion)를 전달한다. 준비 통지에 쓰는 운영체제 기능은 JDK·OS·`SelectorProvider` 구현에 따라 달라진다. Netty 4.1에서도 NIO 전송의 `NioEventLoop`가 JDK 셀렉터를 사용한다. 별도 네이티브 전송을 선택하면 Linux의 epoll이나 macOS/BSD의 kqueue를 직접 쓴다. 준비 통지를 받은 뒤에도 0바이트 읽기, 부분 쓰기, 관심 이벤트 변경을 처리한다.

`selectedKeys()`에는 앞선 호출에서 넣은 키가 남을 수 있다. 반복 중 처리한 키를 `Iterator.remove()`로 빼면 같은 선택 결과를 다시 처리하는 일을 피할 수 있다. `SelectionKey.cancel()`은 키를 즉시 무효화하고, 등록 집합에서 제거하는 일은 다음 선택에서 처리된다. 선택 대기 중 인터럽트는 `select()`를 반환시키며 인터럽트 상태와 열린 `Selector`는 유지한다.

논블로킹 `ServerSocketChannel.accept()`는 대기 중인 연결이 없으면 `null`을 반환한다. 연결을 받으면 반환된 `SocketChannel`은 블로킹 모드로 시작하므로 `Selector`에 등록하기 전에 `configureBlocking(false)`를 호출한다. 논블로킹 `SocketChannel.connect()`가 `false`를 반환하면 연결은 진행 중이다. `OP_CONNECT` 준비 통지 뒤 `finishConnect()`로 완료 여부를 확인한다.

### Q. selectNow가 0을 반환해도 읽을 데이터가 남아 있을 수 있는가?

그렇다. `selectNow()`는 이번 선택에서 준비 연산 집합이 갱신된 키 수를 반환한다. `selectedKeys().size()`에는 이전 선택에서 추가해 아직 제거하지 않은 키도 포함된다.

쓰는 끝을 열어 둔 파이프에 `AB`를 넣고, 읽는 끝은 논블로킹으로 설정해 읽기 관심 하나를 등록했다. macOS의 OpenJDK 25·27에서 다음 순서로 확인했다.

| 선택 직전의 조작 | 반환 수 | 선택 집합 크기 |
|---|---:|---:|
| 처음 두 바이트가 준비됨 | 1 | 1 |
| 키도 데이터도 그대로 두고 다시 선택 | 0 | 1 |
| 선택 집합의 키만 빼고 다시 선택 | 1 | 1 |
| 두 바이트를 읽고 키도 뺀 뒤 다시 선택 | 0 | 0 |

준비 여부를 지금 한 번만 보고 반환하려면 `selectNow()`를 사용한다. Java `select(0L)`의 0은 무기한 대기다. 빈 파이프를 등록하고 호출하면 데이터·깨움·인터럽트 같은 사건을 기다릴 수 있다. Linux `epoll_wait`의 타임아웃 0과 의미가 다르다. [[I O 멀티플렉싱 select poll epoll#Level-Triggered vs Edge-Triggered|준비 통지를 다시 받는 조건]]

셋째 행에서 키를 집합에서 빼도 채널의 등록은 유지된다. 아직 `AB`가 준비돼 있어 같은 키가 다시 선택된다. 마지막 행은 쓰는 끝을 계속 열어 두어 EOF가 준비 상태를 만들지 않는 경우다.

소켓에 읽을 한 바이트가 있고 쓰기 공간도 남아 있을 때, 선택 집합을 비우고 읽기·쓰기 관심을 함께 등록하면 두 비트가 모두 준비된다. 같은 키에 대해 `isReadable()`과 `isWritable()`은 모두 `true`지만 `select()`는 1을 반환한다. [[I O 멀티플렉싱 select poll epoll#Q. 소켓 하나가 읽기와 쓰기 모두 가능하면 반환값은 1인가, 2인가?|운영체제의 select와 poll이 세는 단위]]와도 비교할 수 있다.

### Q. `ByteBuffer`에서 `flip()`, `clear()`, `compact()`의 차이와 잘못 쓸 때 생기는 버그는?
A. `flip()`은 쓰기 모드에서 읽기 모드로 전환(limit=position, position=0)하고, `clear()`는 `position=0`, `limit=capacity`로 재설정하고 `mark`를 지운다. 바이트 내용은 그대로 남는다. `compact()`는 아직 읽지 않은 데이터(position~limit)를 버퍼 앞으로 옮기고 그 이후부터 다시 쓸 수 있게 한다. `flip()` 없이 상대 읽기(`get()`)를 하면 방금 쓴 데이터 뒤의 현재 `position`부터 읽는다. 버퍼를 일부만 채웠다면 아직 쓰지 않은 영역이나 재사용 전 데이터가 읽힌다. `position == limit`까지 채웠다면 `BufferUnderflowException`이 발생한다. 채널에 쓰는 경우에도 남은 범위를 잘못 전송하거나 0바이트를 쓸 수 있다.

위 예제에서 `flip()`한 뒤 `41`만 꺼냈다면 `(position, limit)`은 `(1, 3)`이다. 이때 `compact()`는 남은 `42 43`을 인덱스 0과 1로 옮기고 상태를 `(2, 1024)`로 바꾼다. 다음 채널 읽기는 인덱스 2부터 이어 쓴다. 같은 위치에서 `clear()`를 쓰면 다음 쓰기가 인덱스 0부터 시작한다.

### Q. `Files.readAllLines()`와 `Files.lines()`의 차이는 언제 문제가 되는가?
A. `readAllLines()`는 파일 전체를 메모리에 `List<String>`으로 즉시 로드하므로 대용량 파일에서 `OutOfMemoryError` 위험이 있다. `lines()`는 `Stream<String>`을 지연 평가(lazy)로 반환해 파일을 스트리밍 처리할 수 있지만, 내부적으로 파일 핸들을 열어둔 상태이므로 반드시 try-with-resources로 감싸 스트림을 닫아야 한다. 닫지 않으면 파일 디스크립터 누수가 발생한다.

### Q. `FileChannel.map()`으로 만든 `MappedByteBuffer`는 왜 명시적으로 해제하기 까다로운가?
A. 메모리 매핑 파일은 OS 가상 메모리에 파일을 직접 매핑하는 방식이라 일반 객체처럼 `close()`로 즉시 해제되지 않고, 매핑 해제 시점이 가비지 컬렉션(garbage collection)에 의한 객체 회수 시점에 의존적이다. `MappedByteBuffer`에는 명시적 unmap API가 없어서 Windows처럼 매핑된 파일에 강한 잠금을 거는 OS에서는 GC가 늦게 일어나면 파일 삭제/이동이 실패하는 문제가 실무에서 자주 보고된다.

Java 22부터는 `FileChannel.map(MapMode, long, long, Arena)`로 `MemorySegment`를 매핑할 수 있다. `MappedByteBuffer`와 `MemorySegment` 매핑은 매핑을 생성한 `FileChannel`의 종료 이후에도 사용할 수 있다. 닫을 수 있는 `Arena`로 만든 `MemorySegment`는 해당 arena를 닫을 때 매핑이 해제된다. `Arena.ofConfined()`를 쓴 경우에는 arena를 만든 스레드에서만 이 세그먼트에 접근한다. 로컬 파일을 읽기·쓰기 모드로 매핑해 변경한 내용을 저장장치에 반영하려면 `MappedByteBuffer.force()` 또는 `MemorySegment.force()`를 사용한다. `FileChannel.force()`의 보장 범위는 채널을 통해 기록한 변경을 기준으로 한다.

### Q. Selector 기반 논블로킹 서버와 가상 스레드 기반 블로킹 서버 중 어느 쪽을 선택해야 하는가?
A. 소켓 A가 다음 바이트를 기다리고 B에는 처리할 데이터가 있다고 하자. Selector 기반 서버는 한 번의 선택에서 준비된 B를 골라 처리한다. 여기서 B 처리 중 블로킹 호출을 하면 같은 루프가 A의 다음 이벤트도 처리하지 못한다.

가상 스레드 기반 서버는 연결마다 읽기 호출의 실행 위치를 유지한다. A의 소켓 읽기가 대기하는 동안 다른 가상 스레드가 B를 처리할 수 있다. 긴 CPU 계산은 두 모델 모두에서 코어를 점유한다. 직접 관심 연산과 부분 쓰기를 관리할 필요가 있는지, 동시 요청 중 DB 연결처럼 제한된 자원은 몇 개까지 빌려줄지를 기준으로 고른다. [[가상 스레드#실행 중 동시성과 대기 중 요청 수를 나눠 제한한다|자원을 사용 중인 작업과 기다리는 요청]]도 같은 구분을 보여 준다.

### Q. `WatchService`로 파일 변경을 감시할 때 신뢰성 관련 주의점은 무엇인가?
A. `WatchService`의 감지 방식·지연·순서는 플랫폼에 의존하며, 한 번의 수정이 여러 이벤트로 보고되거나 짧게 존재한 파일이 감지되지 않을 수 있다. `OVERFLOW`를 받으면 놓친 이벤트의 개수를 추측하지 말고 감시 디렉터리의 현재 상태를 다시 읽어 처리 상태와 대조한다. 원격 파일시스템의 변경 감지는 보장되지 않는다.

`ENTRY_MODIFY`는 작성 프로세스의 쓰기 완료를 보장하지 않는다. 파일 크기나 수정 시각을 한 번 확인한 것만으로 완성된 파일이라고 판단하지 않는다. 완성된 입력만 처리해야 한다면 작성자와 완료 표식 또는 같은 파일시스템의 임시 파일→이름 교체 같은 게시 규약을 정하고, 재처리에도 안전하게 설계한다. 이벤트 처리 후 `WatchKey.reset()`으로 다시 통지받을 수 있게 하며, false이면 등록이 무효하므로 감시 대상의 존재와 재등록 조건을 확인한다.

### Q. ByteBuffer를 duplicate하거나 slice하면 바이트 순서와 데이터도 복사되는가?
A. Java SE 25의 `duplicate()`, `slice()`, `asReadOnlyBuffer()`는 바이트 내용을 공유하지만 position·limit·mark는 독립적으로 관리한다. 새 ByteBuffer의 바이트 순서(byte order)는 원본 설정과 무관하게 BIG_ENDIAN이다. LITTLE_ENDIAN 원본을 나눠 다중 바이트 값을 읽는 코드라면 `source.slice().order(source.order())`처럼 새 뷰에도 순서를 설정한다. 설정을 빠뜨리면 같은 네 바이트를 다른 정수로 해석해 프로토콜 길이·식별자 등이 조용히 잘못 읽힐 수 있다.

`byte[] a = {10, 20, 30, 40};`에서 `ByteBuffer.wrap(a, 1, 2)`의 위치·한계·용량은 `1 / 3 / 4`다. `get(0)`은 배열의 첫 바이트 `10`을 읽는다. 현재 위치가 인덱스 0인 뷰가 필요하면 `slice()`를 쓴다. 새 뷰의 `get(0)`은 `20`이고 그 위치에 `22`를 쓰면 원본 `a[1]`도 `22`가 된다.

`asIntBuffer()` 같은 타입별 뷰는 생성 당시 원본의 바이트 순서를 고정한다. 이후 원본의 order를 바꿔도 기존 타입별 뷰의 순서는 바뀌지 않는다. 읽기 전용 뷰도 원본을 통한 바이트 변경은 보이므로 불변 스냅샷이 아니다. 원본 재사용이나 다른 스레드의 변경과 격리하려면 실제 바이트 복사 또는 명시적인 소유권·동기화가 필요하다.

## 관련 개념
- [try-with-resources](try-with-resources.md) — 채널 사용과 닫기가 모두 실패할 때 어느 예외를 호출자가 받는지 확인한다.
- [Checked와 Unchecked 예외](Checked와%20Unchecked%20예외.md) — 파일 읽기에서 받은 `IOException`을 어느 계층으로 전파할지 정한다.
- [파일 시스템 기초](../../컴퓨터%20과학/운영체제%20심화/파일%20시스템%20기초.md) — 버퍼에서 파일로 쓴 바이트와 저장장치에 동기화한 내용을 구분한다.

## 참고 자료

- [Java SE 25 ServerSocketChannel.accept](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/ServerSocketChannel.html#accept()) — 논블로킹 accept와 반환 채널의 초기 모드.
- [Java SE 25 SocketChannel](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/SocketChannel.html) — 논블로킹 `connect()`와 `finishConnect()`.
- [Java SE 25 FileChannel](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileChannel.html) — `APPEND` 모드 위치 쓰기의 플랫폼 의존성, `transferTo`의 부분 전송·원본 위치, 매핑 수명과 `force`의 범위.
- [Java SE 25 Arena](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Arena.html) — 닫을 수 있는 arena의 수명과 confined arena의 소유 스레드 제한.
- [Java SE 25 MemorySegment.force](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/MemorySegment.html#force()) — 매핑된 세그먼트의 내용 반영.
- [Java SE 25 Pipe](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/Pipe.html) — 쓰는 끝과 읽는 끝이 연결된 단방향 바이트 채널.
- [Netty 4.1 NioEventLoop](https://netty.io/4.1/api/io/netty/channel/nio/NioEventLoop.html) — NIO 채널을 셀렉터로 처리하는 이벤트 루프.
- [Netty Native Transports](https://netty.io/wiki/native-transports.html) — Linux epoll과 macOS/BSD kqueue 네이티브 전송 선택.
- [Java SE 25 Selector](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/Selector.html) — 준비 상태, `selectedKeys()` 갱신·취소한 키의 등록 제거, 기다리는 스레드의 인터럽트.
- [Java SE 25 FileLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/channels/FileLock.html) — JVM 단위의 파일 구간 잠금과 해제 범위.
- [Java SE 25 WatchService](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/WatchService.html) — 플랫폼 의존·폴링·미완료 쓰기와 OVERFLOW 이후 재조회.
- [Java SE 25 Buffer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/Buffer.html) — position·limit·flip·clear 계약.
- [Java SE 11 Path.of](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/nio/file/Path.html#of(java.lang.String,java.lang.String...)) — 문자열을 기본 파일 시스템의 경로로 변환.
- [Java SE 25 Files](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html) — `readAllLines`·`lines`의 자원 수명, `copy` 실패 뒤의 대상과 `move(ATOMIC_MOVE)`의 제공자별 교체 계약.
- [Java SE 27 Buffer](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/nio/Buffer.html) — 상대 접근의 position/limit, flip·clear·compact.
- [Java SE 25 ByteBuffer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/ByteBuffer.html) — wrap의 offset·length, slice·duplicate·asReadOnlyBuffer의 BIG_ENDIAN 초기 순서, 공유 내용과 독립 위치, 타입별 뷰의 생성 시 순서 고정.
- [Java SE 25 InputStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/InputStream.html) — 기본 일괄 읽기의 부분 반환과 `IOException` 경계.
- [Java SE 25 WatchKey](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/WatchKey.html) — 키의 reset·무효화·재큐잉 계약.
