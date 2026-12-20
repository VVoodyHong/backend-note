---
category: "캐시/Redis"
tags: ["cache", "redis", "영속화", "redis-rdb", "aof"]
aliases: ["Append Only File"]
updated: 2026-12-20
---

# 영속화 RDB와 AOF

## 핵심 정의

재시작 후 Redis가 어떤 상태로 돌아올지는 디스크에 남긴 기록에 달려 있다. RDB(Redis Database)는 특정 시점의 데이터셋을 스냅샷(snapshot)으로 남긴다. [[#처리 확인한 주문이 다시 나타나면|완료된 스냅샷 이후의 변경]]은 그 파일만으로 복구할 수 없다.

AOF(Append Only File)는 쓰기로 발생한 변경을 로그에 기록하고, 복구 때 그 기록을 이용해 상태를 재구성한다. 허용할 유실 범위와 복구 시간, 파일 크기·쓰기 비용을 비교해 두 방식을 단독 또는 함께 사용한다.

## 동작 원리 / 구조

### 같은 재고를 두 파일에서 복구하면?

Redis 8.12.2에서 상품 7을 세 개 더 입고했다. 파일이 완성된 뒤 재시작하면 두 방식에서 각각 몇 개가 보일까?

1. `stock:7`이 5일 때 AOF의 기본 파일(base) 재작성을 마치고 `BGSAVE`로 RDB 저장을 시작했다.
2. 자식 프로세스가 파일을 쓰는 동안 부모가 `INCRBY stock:7 3`을 처리했다. `GET stock:7`은 8이었다.
3. RDB 저장과 AOF 동기화가 끝나자 **실습 인스턴스에서만** `SHUTDOWN NOSAVE`로 종료했다. `dump.rdb`와 AOF 파일이 함께 있는 디렉터리를 두 벌 복사하고, 외부 백업 없이 시작 설정만 바꿨다.

| 시작 설정 | 불러온 데이터 | 재고 |
|---|---|---:|
| `appendonly no` | `dump.rdb`의 5 | 5 |
| `appendonly yes` | AOF의 초기 재고 5와 이후 변경 +3 | 8 |

**RDB 작성이 끝난 시각과 RDB에 담긴 시점이 다르다.** 파일은 재고가 8이 된 뒤 완성됐지만 자식이 생긴 시점의 재고 5를 담고 있다.

`save` 조건이 켜진 상태에서 종료 명령만 `SHUTDOWN`으로 바꾸자 두 경우 모두 8이었다. 종료할 때 새 RDB를 저장해 앞서 만든 스냅샷을 교체했기 때문이다.

### RDB가 보존하는 시점

Redis는 `BGSAVE`를 받거나 `save <초> <변경수>` 조건을 충족하면 스냅샷을 만든다. Redis 8.4의 기본 저장 조건은 `3600 1`, `300 100`, `60 10000` 중 하나다.

`fork()`로 생긴 자식은 그 시점의 데이터를 파일로 쓴다. 부모가 새 요청으로 메모리를 변경하면 바뀌는 페이지를 복사한다(쓰기 시 복사, Copy-on-Write, CoW). 부모가 늘린 재고 3개는 다음 스냅샷에 반영할 수 있다. 파일 크기와 복구 시간은 데이터 양과 비교할 AOF의 형식·길이에 따라 달라진다.

#### 멈춘 동안 유효 기간이 지나면

RDB에는 키의 남은 수명(TTL)을 계산할 **절대 만료 시각**이 들어간다. Redis 8.12.0에서 독립 노드가 RDB를 읽어 재시작할 때 이미 만료 시각을 지난 키는 건너뛰고, 아직 유효한 키는 기존 만료 시각까지 남은 만큼 유지한다. 정지 중 경과 시간과 서버 시계가 복구 후 남은 TTL에 영향을 준다. [[TTL과 캐시 무효화 전략#값을 내보냈다가 가져올 때 만료 시각은 어떻게 될까?|개별 키를 DUMP로 옮기는 경우]]에는 만료 시각을 별도로 전달한다.

복제된 키는 원본에서 만료 삭제를 처리해 복제 스트림으로 보낸다. 복제본의 `GET`은 자체 시계로 이미 만료된 값을 숨길 수 있다. 원본의 삭제가 도착하기 전에는 복제본의 `DBSIZE`에 그 키가 포함될 수 있다. 복제본이 승격하면 이어받은 만료 시각으로 직접 만료를 처리한다.

#### 처리 확인한 주문이 다시 나타나면

Redis 8.12.2에서 주문 42의 이벤트 `1-0`을 소비자 그룹 G의 A가 받은 직후 RDB를 저장했다.

| 시점 | G의 미확인 건수 |
|---|---:|
| RDB를 쓸 때 | 1 |
| A가 `XACK`으로 확인한 뒤 | 0 |
| 추가 저장 없이 해당 RDB로 재시작 | 1 |

`1-0`은 이미 A가 받은 이벤트다. 새 메시지를 요청한 B의 `>` 조회는 비어 있었지만 [[Redis Pub-Sub와 Streams#그룹 생성 위치와 복구 루프|미확인 메시지를 인계하는 XAUTOCLAIM]]으로는 가져올 수 있었다. Redis만 복구하면 별도 DB에서 이미 커밋한 주문은 그대로다. 다시 처리하기 전에 [[멱등성과 메시지 순서 보장#같은 결제 이벤트를 두 번 받으면|구독과 이벤트 ID별 반영 이력]]을 확인한다.

### AOF의 기록과 재실행

AOF가 켜져 있으면 Redis는 변경 내용을 버퍼에 모아 운영체제에 쓴다. 운영체제에 쓰기를 넘긴 시점과 저장 장치 동기화(`fsync`)를 마친 시점은 다르다. Redis 8.4의 `appendfsync` 정책은 다음과 같다.

| 설정 | 동기화 시점 | 주의할 점 |
|---|---|---|
| `always` | 쓰기 묶음마다 응답 전 | 동기화가 지연되면 응답도 늦어짐 |
| `everysec` (기본) | 약 1초마다 백그라운드에서 | 지연되면 1초보다 많은 변경을 잃을 수 있음 |
| `no` | 운영체제에 위임 | 운영체제와 저장 장치에 따라 유실 범위가 달라짐 |

Redis 7.0부터 Multi-Part AOF는 기본 파일과 이후 변경을 담은 증분 파일(incremental)의 순서를 목록 파일(manifest)에 기록한다. `BGREWRITEAOF`로 재작성하면 현재 상태를 새 기본 파일로 만들어 재생할 로그를 줄인다.

```mermaid
flowchart TD
    accTitle: 기본 파일과 증분 AOF로 재고 8을 복구하는 과정
    accDescr: Redis가 manifest의 순서로 기본 파일에서 상품 7의 재고 5를 읽고 증분 파일에서 3을 더한 명령을 재생한다. 이후 stock:7을 읽으면 8이다.
    M["manifest에서 파일 순서 확인"] --> B["base 로드<br/>stock:7 = 5"]
    B --> I["incremental 재생<br/>INCRBY stock:7 3"]
    I --> S["복구 후 GET stock:7 → 8"]
```

### RDB와 AOF를 함께 쓸 때

Redis 8.4에서 AOF를 켜는 설정은 `appendonly`이며 기본값은 `no`다. AOF를 켜면 기본 설정인 `aof-use-rdb-preamble yes`에 따라 **기본 파일의 형식**으로 RDB를 쓴다. [[#같은 재고를 두 파일에서 복구하면?|재고 8을 복원한 서버]]는 manifest가 지정한 기본 파일에 증분 로그를 적용했다.

별도로 만든 `dump.rdb`의 시점은 다를 수 있다. [[#Q. 활성 AOF를 읽지 못하면 남아 있는 RDB로 자동 복구하는가?|활성 AOF를 읽지 못해도]] `dump.rdb`로 자동 복구된다는 보장은 없다.

### RDB에서 AOF로 전환하고 백업하기

**시작 설정만 바꾸면 기존 재고를 읽을 수 있을까?** Redis 8.12.2에서 `stock:7`이 5일 때 저장한 `dump.rdb`를 두 벌 복사했다. 두 디렉터리에 모두 AOF가 없는 상태로 시작했다.

| AOF를 처음 켠 시점 | `appendonly yes`로 기동 후 재고 |
|---|---|
| 첫 기동부터 설정만 바꿈 | 키 없음 |
| RDB를 읽은 서버에서 AOF를 완성한 뒤 재기동 | 5 |

첫 번째 서버에도 `dump.rdb`가 남아 있었지만 빈 데이터로 AOF가 만들어졌다. 두 번째처럼 **기존 데이터를 읽은 상태에서 AOF를 먼저 만든다.**

1. 현재 데이터의 RDB 백업을 확보한다.
2. RDB를 읽은 인스턴스의 데이터를 확인하고 `CONFIG SET appendonly yes`로 현재 데이터의 AOF 생성을 시작한다.
3. `INFO persistence`에서 진행 중인 재작성과 예약된 재작성이 모두 끝났는지 확인한다. `aof_rewrite_in_progress`와 `aof_rewrite_scheduled`는 둘 다 0이어야 하고 `aof_last_bgrewrite_status`는 `ok`여야 한다.
4. 다음 시작에도 같은 AOF 설정이 적용되도록 시작 설정을 저장하고, AOF로 복원한 데이터까지 검증한다.

Redis 7.0+ Multi-Part AOF 백업은 base 하나가 아니라 `appenddirname` 안의 manifest와 관련 파일 집합을 대상으로 한다. 일반 파일 복사 중 rewrite가 파일 집합을 바꾸면 불완전한 백업이 될 수 있어, 자동·수동 rewrite와 복사 시점을 조정하고 완료 후 기존 rewrite 설정을 복원한다.

### Redis 8.10의 BACKUP 명령

Redis Open Source 8.10부터 노드 한 대에서 `BACKUP`으로 복구 시점을 정할 수 있다. 한 번에 백업 하나만 시작하며 백업 디렉터리는 비어 있어야 한다. AOF가 꺼져 있으면 `appendonly` 설정은 유지한 채 일시적으로 AOF를 사용한다.

Redis 8.12.2에서 `stock:7`의 값과 `BACKUP LIST`가 보여 주는 파일을 함께 확인했다.

1. 재고 **5**에서 `BACKUP START`를 보냈다. `BACKUP STATUS`가 `incrementing`일 때 목록에는 이름이 `.base.rdb`로 끝나는 기본 파일만 있었다. 이후 쓰기는 증분 파일(`.incr.aof`)에 쌓인다.
2. 재고를 **8**로 늘리고 `BACKUP SEAL`로 증분 파일까지 동기화했다. 상태가 `sealed`가 되자 목록에는 기본 파일, 증분 파일, 둘을 읽을 순서를 담은 `.manifest`까지 세 파일이 있었다.
3. 원본 재고를 **12**로 늘렸다. 세 파일을 별도 위치에 복사한 뒤 `BACKUP CLEANUP`으로 정리했다. **백업이 담은 재고는 8**이다. 여러 샤드를 따로 백업하면 확정 시점도 다를 수 있다.

#### 같은 백업을 다시 불러오면

복구 서버의 시작 설정 `preload-file aof:<manifest 경로>`는 기존 `appenddirname`·`dump.rdb`보다 지정한 백업을 우선한다. 백업을 읽을 수 없으면 시작에 실패한다. 위 세 파일로 복구하자 `GET stock:7`은 8이었다. 이 서버에서 `appendonly yes`, `appendfsync always`로 **새 쓰기를 받아 재고를 18**로 늘렸다.

| 이후 재시작 설정 | `PING` | `GET stock:7` |
|---|---|---:|
| `preload-file`을 제거하고 일반 AOF 로드 | `PONG` | 18 |
| 같은 외부 매니페스트를 다시 로드 | `PONG` | 8 |

재시작 뒤에는 생존 응답과 함께 복구 이후에 기록한 값도 확인한다. 일반 AOF로 재시작하려면 `preload-file`을 제거한다.

### 저장 실패와 쓰기 거부를 구분해서 진단한다

Redis 8.4에서 `save` 조건을 하나 이상 두고 `stop-writes-on-bgsave-error=yes`(기본값)를 쓴다고 하자. 마지막 백그라운드 RDB 저장이 실패했다면 Redis는 일반 클라이언트의 쓰기를 `MISCONF`로 거부한다. AOF를 함께 켜도 이 RDB 조건이 먼저 적용된다.

이때 일반 읽기는 가능해도 `PING`은 거부될 수 있다. `PING` 실패만으로 프로세스가 멈췄다고 판단하기 어렵다.

`INFO persistence`에서 실패한 작업부터 구분한다.

- `rdb_last_bgsave_status`가 실패라면 디스크 여유·권한·저장 경로를 확인한다. `stop-writes-on-bgsave-error=no`로 바꾸면 RDB 저장 실패 중에도 쓰기를 허용하지만 저장 실패 원인은 남는다.
- `aof_last_write_status`는 AOF 쓰기 상태다. 쓰기·동기화(`fsync`) 실패로 인한 거부는 위 RDB 설정으로 풀리지 않는다.
- `aof_last_bgrewrite_status`는 AOF 재작성 상태다. 재작성이 실패해도 기존 AOF는 유효할 수 있다.

## 실무 관점

- **복구 목표를 정한다.** DB에서 재생성할 수 있는 캐시와 승인한 작업을 보존해야 하는 큐의 유실 허용량은 다르다. `appendfsync`별 쓰기 지연과 장애 후 재생 시간을 실제 데이터로 비교한다.
- **복제본에만 저장한다면 원본 재시작 순서를 본다.** [[Redis Sentinel#영속화를 끈 마스터의 자동 재시작|복제본에서도 확인한 값이 전체 동기화 뒤 사라진 경우]]에는 Sentinel이 장애를 감지하기 전에 빈 마스터가 다시 시작했다.
- **저장 도중의 메모리와 I/O를 측정한다.** `BGSAVE`·`BGREWRITEAOF` 동안 변경된 페이지의 CoW 비용을 포함한다. 테스트용 `rdb-key-save-delay`는 저장 지연을 재현할 때 쓴다.
- **자동 AOF 재작성이 시작되지 않으면** `INFO persistence`의 기준 크기(`aof_base_size`)와 현재 크기(`aof_current_size`)를 비교한다. Redis 8.12.2에서 105바이트가 488바이트로 늘어 `auto-aof-rewrite-percentage`의 100%를 넘겼다. 그래도 `auto-aof-rewrite-min-size`가 488바이트일 때는 재작성하지 않았다. 487로 낮추자 **현재 크기가 최소 크기보다 커져** 재작성이 시작됐다.
- **전체 재동기화도 고려한다.** `save ""`로 주기 저장을 꺼도 복제본에 전체 데이터를 보내려면 RDB를 만들 수 있다. 디스크를 거치는 전송과 디스크 없이 보내는 방식(diskless)을 구분한다.

## 심화 Q&A

### Q. WAIT와 WAITAOF는 영속화 보장을 어떻게 다르게 확인하는가?
`WAIT`는 같은 연결의 앞선 쓰기를 처리했다고 응답한 복제본 수를 센다. Redis 7.2+의 `WAITAOF numlocal numreplicas timeout`은 AOF의 `fsync`를 확인한 로컬과 복제본 수를 배열로 반환한다.

Redis 8.12.0에서 프라이머리 한 대와 복제본 한 대를 연결했다. AOF를 쓰는 곳은 `appendfsync always`로 설정했다. 같은 프라이머리 연결에서 `SET receipt:7 recorded`로 쓴 뒤 아래 두 확인 명령을 순서대로 보냈다. 마지막 인자는 각각의 대기 한도(밀리초)다.

| 복제본의 AOF 설정 | `WAIT 1 1500` | `WAITAOF 1 1 1800` |
| --- | ---: | --- |
| 끔 | `1` | `[1, 0]` · 로컬만 `fsync` 확인 |
| 켬 | `1` | `[1, 1]` · 로컬과 복제본 모두 확인 |

두 경우의 `GET receipt:7`은 프라이머리와 복제본 모두 `recorded`였다. `WAITAOF`는 대기 한도에 도달해도 실제 확인 수를 돌려준다. 두 숫자를 목표와 각각 비교하며, 확인 수가 부족해도 먼저 승인된 쓰기는 남을 수 있다.

반대로 [[Redis Sentinel#Q. 비동기 복제 때문에 생기는 데이터 유실을 완전히 막을 수 있는가?|쓰기 전에 복제본 수를 검사]]해 `NOREPLICAS`로 거부한 경우에는 새 키가 생기지 않았다. 복제본이 부족하다는 관측은 같아도 요청 자체가 거부됐는지, 쓰기 뒤 확인 수만 부족했는지에 따라 재시도 판단이 달라진다.

- `WAITAOF`는 프라이머리에서 실행한다. `numlocal=1`은 로컬 AOF가 필요하다. Redis 8.12.2에서 AOF를 끄고 `WAITAOF 1 0 5`를 보내자 확인 수 대신 오류가 왔다.
- `MULTI`에 쌓아 실행하거나 Lua에서 호출하면 `WAIT`(7.0+)와 `WAITAOF`(7.2+)는 현재 확인 수를 즉시 반환한다. 실제로 기다리려면 `EXEC`나 스크립트 종료 뒤 같은 연결에서 호출한다.
- 목표 수를 채워도 확인을 보낸 복제본이 승격된다는 보장은 없다. [[Redis Sentinel#Q. 승격 대상 복제본은 어떤 기준으로 선정되는가?|승격 우선순위를 0으로 둔 예]]에서는 `WAIT`에 응답한 R1이 후보에서 빠지고 이전 값을 가진 R2가 승격됐다.

### Q. 활성 AOF를 읽지 못하면 남아 있는 RDB로 자동 복구하는가?
Redis 8.10.2와 8.12.0의 일반 시작 경로에서는 활성 AOF 읽기에 실패하면 유효한 `dump.rdb`가 있어도 시작이 중단될 수 있다. RDB로 복구하려면 스냅샷 시점과 이후 유실될 변경을 확인하고 복구 설정에서 RDB를 선택한다.

### Q. `everysec`이면 최대 1초분의 변경만 잃는가?
백그라운드 `fsync`가 제때 끝나지 않으면 1초보다 많은 변경을 잃을 수 있다. Redis 8.4는 앞선 `fsync`가 진행 중이면 다음 AOF `write`를 약 2초까지 미룰 수 있다. 이후에는 앞선 동기화가 끝나기 전이라도 `write`를 시도하므로 이때 메인 스레드까지 지연될 수 있다. 이 동작은 `no-appendfsync-on-rewrite` 설정과 별개다.

### Q. BGREWRITEAOF 도중 새로 들어오는 쓰기 명령은 어떻게 처리되는가?
재작성을 시작할 때 부모가 새 증분 파일을 열고 이후 쓰기를 이어 기록한다. 자식은 시작 시점의 상태로 기본 파일을 만든다. 두 파일을 따로 만들므로 재작성 전용 버퍼에 쓰기를 다시 모을 필요가 없다. 성공하면 Redis가 manifest를 원자적으로 교체해 새 기본 파일과 증분 파일을 가리키고 이전 파일을 정리한다. 재작성 중에도 요청을 처리하지만 `fork`와 디스크 I/O 경합으로 지연이 늘 수 있다.

### Q. RDB 스냅샷 생성 중 fork로 인한 메모리 급증을 최소화하는 방법이 있는가?
스냅샷을 만드는 동안 바뀌는 페이지가 적을수록 CoW에 필요한 메모리가 줄어든다. 쓰기가 적은 시간에 `BGSAVE`를 실행하고, 스냅샷 간격을 늘릴 때는 복구 가능한 시점도 함께 확인한다. CoW·복제 버퍼·AOF 버퍼·OS 사용량을 실측해 `maxmemory` 밖의 여유를 둔다. Linux에서는 THP(Transparent Huge Pages)가 CoW 비용을 키울 수 있어 비활성화를 권장한다.

### Q. 어떤 상황에서 영속화를 완전히 끄는 것이 합리적인 선택이 되는가?
원본 DB에서 다시 채울 수 있는 순수 캐시이고 전체 재구축 부하와 복구 시간을 감당할 수 있다면 검토한다. 주기적인 저장에 드는 `fork`와 디스크 I/O가 줄어든다. 재시작 직후의 [[캐시 스탬피드]]에 대비해 자주 찾는 항목부터 [[캐시 워밍 전략|미리 채우는 방법]]도 있다.

### Q. AOF가 잘리면 어디까지 복구할 수 있을까?
마지막 명령의 끝만 잘렸다면 기본 설정인 `aof-load-truncated yes`에서 불완전한 부분을 버리고 앞의 명령까지 복구할 수 있다. 파일 중간이 깨졌다면 자동 복구를 기대할 수 없다.

Multi-Part AOF의 manifest와 관련 파일 전체를 보존하고 사본에서 `redis-check-aof`로 검사한다. `--fix`는 손상 지점 이후의 정상 기록도 잘라낼 수 있으므로, 먼저 손실 범위와 별도 백업으로 복원할 수 있는 시점을 비교한다.

Redis 8.10.2와 8.12.0에서는 `MULTI` 도중 명령을 읽다가 파일이 끝나면 첫 복구 뒤 파일에 미완료 트랜잭션의 일부가 남을 수 있다. 이 상태에서 쓰기를 재개하면 다음 재시작 시 미완료 트랜잭션을 정리하면서 이후 승인한 쓰기까지 유실될 수 있다. 원본 파일을 보존하고 쓰기를 재개하기 전에 복구본의 AOF 검사와 재시작 후 데이터 검증을 마친다.

## 관련 개념
- [Redis 자료구조](Redis%20자료구조.md)
- [싱글 스레드 모델과 이벤트 루프](싱글%20스레드%20모델과%20이벤트%20루프.md)
- [Redis Cluster](Redis%20Cluster.md)
- [Redis Sentinel](Redis%20Sentinel.md) — 쓰기를 확인한 복제본이 승격 후보에서 빠지면 새 마스터에는 어떤 값이 남을까?
- [Redis 메모리와 축출 정책](Redis%20메모리와%20축출%20정책.md)

## 참고 자료

### 스냅샷과 AOF 기록

- [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [AOF 백업](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#backing-up-aof-persistence) · [백업 복원](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#restoring-a-backup) — RDB와 AOF 사이 전환, 7.0 이상 다중 파일 백업과 8.10 이상 `preload-file` 시작 설정.
- [Redis 8.4.10 RDB 설정](https://github.com/redis/redis/blob/8.4.10/redis.conf#L435-L469) · [AOF 동기화](https://github.com/redis/redis/blob/8.4.10/redis.conf#L1412-L1474) · [AOF 파일 처리](https://github.com/redis/redis/blob/8.4.10/redis.conf#L1528-L1563) — `save`·`stop-writes-on-bgsave-error`, `appendonly`·`appendfsync`, 잘린 파일과 RDB 형식의 기본값.
- [SHUTDOWN](https://redis.io/docs/latest/commands/shutdown/) — `save` 설정과 `NOSAVE`에 따른 종료 시점의 스냅샷 저장 여부.
- [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/) — RDB의 절대 만료 시각, 복제 스트림과 승격 이후 만료 처리.
- [Redis 8.12.0 복제본 만료 처리](https://github.com/redis/redis/blob/8.12.0/src/db.c#L3154-L3205) — 복제본 조회의 논리 만료와 원본에서 전파하는 삭제.
- [Redis 8.4.10 AOF 버퍼 기록](https://github.com/redis/redis/blob/8.4.10/src/aof.c#L1183-L1206) — `flushAppendOnlyFile`이 이전 `fsync`를 기다리며 다음 `write`를 미루는 조건.

### 백업과 다시 쓰기

- [BACKUP START](https://redis.io/docs/latest/commands/backup-start/) · [STATUS](https://redis.io/docs/latest/commands/backup-status/) — Redis Open Source 8.10.0+, 임시 AOF·BASE 생성·단일 백업·빈 디렉터리.
- [BACKUP SEAL](https://redis.io/docs/latest/commands/backup-seal/) · [LIST](https://redis.io/docs/latest/commands/backup-list/) · [CLEANUP](https://redis.io/docs/latest/commands/backup-cleanup/) — Redis Open Source 8.10.0+ 파일 목록, SEAL 시점 복원과 복사 후 정리.
- [Redis BGREWRITEAOF](https://redis.io/docs/latest/commands/bgrewriteaof/) — 재작성 실패 시 기존 파일의 유효성.
- [INFO](https://redis.io/docs/latest/commands/info/) · [Redis 8.12.2 자동 재작성 조건](https://github.com/redis/redis/blob/8.12.2/src/server.c#L1772-L1787) — AOF 기준 크기·현재 크기와 최소 크기·증가율 판정, 다른 자식 프로세스와 백업이 미치는 영향.
- [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) — 주기 RDB를 꺼도 full resync 생성 가능·diskless 옵션.
- [Diagnosing Latency](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/) — fork·CoW·THP·AOF I/O 경합.

### 저장 실패와 복제 확인

- [Redis 8.4.10 저장 실패 판정](https://github.com/redis/redis/blob/8.4.10/src/server.c#L4959-L4979) · [명령 거부](https://github.com/redis/redis/blob/8.4.10/src/server.c#L4395-L4420) — `writeCommandsDeniedByDiskError()`의 RDB·AOF 분기와 쓰기·`PING` 거부 조건.
- [WAIT](https://redis.io/docs/latest/commands/wait/) — 복제 확인과 영속화·강한 일관성의 차이.
- [WAITAOF](https://redis.io/docs/latest/commands/waitaof/) — Redis 7.2+: 로컬·복제본 fsync 확인, 반환 수 검사, 트랜잭션·스크립트·페일오버 제약.

### 재시작과 불완전한 AOF

- [Redis 8.12.0 시작 시 데이터 로딩](https://github.com/redis/redis/blob/8.12.0/src/server.c#L8160-L8186) — 활성 AOF의 로드 실패와 RDB 로드 분기.
- [Redis 8.10.2 AOF 로더](https://github.com/redis/redis/blob/8.10.2/src/aof.c#L2018-L2050) — 불완전한 MULTI 처리와 명령 도중 EOF의 잘라내기 위치.
- [Redis 8.12.0 AOF 로더](https://github.com/redis/redis/blob/8.12.0/src/aof.c#L2061-L2102) — 트랜잭션 도중 정상 EOF와 짧은 읽기에서의 잘라내기 위치.
