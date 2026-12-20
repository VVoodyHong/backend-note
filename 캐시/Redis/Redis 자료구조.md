---
category: "캐시/Redis"
tags: ["cache", "redis", "자료구조", "캐시전략", "인메모리db"]
aliases: ["Sorted Set", "ZSet"]
updated: 2026-12-20
---

# Redis 자료구조

## 핵심 정의

Redis에서는 값 전체를 앱으로 가져오지 않고 서버에 연산을 요청할 수 있다. [[#Sorted Set의 점수 정밀도와 동점 순서|회원의 점수를 고쳐 순위를 구하려면]] 정렬 집합(Sorted Set, ZSet)을, 상품의 재고 필드 하나만 바꾸려면 해시(Hash)를 쓴다.

## 동작 원리 / 구조

### Redis 8.4의 자료형과 내부 인코딩

원하는 연산으로 자료형을 고른 뒤 `OBJECT ENCODING 키`로 메모리 안의 표현 방식(인코딩, encoding)을 확인한다. 같은 자료형도 원소 수, 값의 크기, 최근 쓰기 연산에 따라 인코딩이 달라질 수 있다.

| 타입 | 주로 하는 일 | 내부 표현 예 |
|---|---|---|
| String | 값 읽기·쓰기, 카운터 증가 (`GET`, `SET`, `INCR`) | 정수 `int`, 짧은 문자열 `embstr`, 그 밖에 `raw` |
| List | 양 끝에서 넣고 빼기 (`LPUSH`, `RPOP`), 구간 읽기 (`LRANGE`) | 작은 목록은 listpack, 큰 목록은 listpack 노드들을 연결한 quicklist |
| Hash | 필드별 읽기·쓰기 (`HGET`, `HSET`), 전체 조회 (`HGETALL`) | listpack 또는 hashtable |
| Set | 중복 없는 집합 추가·조회·교집합 (`SADD`, `SISMEMBER`, `SINTER`) | 작은 정수 집합은 intset, 그 밖에 listpack 또는 hashtable |
| Sorted Set | 점수로 정렬·범위 조회 (`ZADD`, `ZRANGE`, `ZINCRBY`) | listpack 또는 skiplist와 hashtable의 조합 |

8.4에서 `embstr`로 만들 수 있는 문자열 길이는 44바이트 이하다. 짧은 값도 변경 연산을 거치면 `raw`가 될 수 있다.

소규모 컬렉션은 메모리를 아끼려고 연속된 공간에 여러 원소를 저장한다. 작은 Sorted Set은 listpack 안에서 멤버를 순차 탐색한다. Redis 8.4에서 크기 제한을 넘겨 `skiplist` 인코딩으로 전환하면 멤버로 점수를 찾는 해시 테이블과 정렬된 위치를 찾는 skiplist를 함께 쓴다. 이때 멤버로 점수를 찾는 비용은 평균 O(1), 점수 범위에서 M개를 읽는 비용은 O(log N + M)이다.

Redis 8.12는 쓰기 중 한도를 넘긴 listpack Sorted Set을 B+ 트리(`btree`)로 바꾼다. [[#Q. 원소를 다시 지우면 listpack으로 돌아가는가?|4번째 랭킹 멤버를 다시 지운 뒤의 인코딩]]을 비교할 수 있다.

Set에 정수만 넣었다가 문자열을 추가한 경우와 정수 개수만 늘린 경우를 비교한다.

```mermaid
flowchart TD
    accTitle: 정수만 있던 Redis Set이 다른 내부 인코딩으로 전환되는 조건
    accDescr: 1·2·3을 담은 Set은 intset을 쓴다. 문자열 x를 추가하고 작은 집합의 제한 안이면 listpack으로 바뀐다. 크기 제한을 넘거나 기본 설정에서 정수만 넣어 intset 한도를 넘으면 해시 테이블을 쓴다.
  A["SADD myset 1 2 3"] --> B["intset"]
  B -->|"SADD myset x<br/>listpack 제한 이내"| D["listpack"]
  D -->|"원소 수나 크기<br/>제한 초과"| H["hashtable"]
  B -->|"정수만 추가<br/>intset 개수 초과<br/>기본 설정 예"| H
```

### 비트·근사 집계·위치·로그 연산

- **Bitmap**은 `SETBIT`, `GETBIT`, `BITCOUNT`로 출석이나 플래그 집합을 다룬다. 기본 표현은 String이며 Redis 8.12부터 [[#Q. 출석 비트를 다시 끄면 비트맵 길이도 줄어드는가?|압축된 Roaring 표현]]도 선택할 수 있다.
- **HyperLogLog**는 [[#Q. HyperLogLog로 센 방문자 수를 과금에 써도 될까?|고유 원소 수를 근사]]한다. 표준 오차는 약 0.81%다. 밀집형(dense) 레지스터 12 KiB 외에 키·객체 관리 비용도 든다.
- **Geospatial**은 위치를 Sorted Set의 점수로 바꿔 저장하고 `GEOSEARCH`로 반경 안의 지점을 찾는다.
- **Stream**은 이벤트를 로그에 추가한다. 여러 소비자가 이벤트를 나눠 처리하는 과정은 [[Redis Pub-Sub와 Streams#Streams|주문 42의 인계 예제]]에서 다룬다.

### Sorted Set의 점수 정밀도와 동점 순서

빈 `leaderboard`에 회원 `b`와 `a`를 100점으로 차례로 추가하고, `c`를 120점으로 추가한다. 연습용 Redis 8.12.2의 `redis-cli`에서 동점자의 순서를 비교한다.

```redis
ZADD leaderboard 100 b 100 a 120 c
ZRANGE leaderboard 0 -1 WITHSCORES
ZRANGE leaderboard 0 -1 REV WITHSCORES
```

낮은 점수부터 읽으면 `a 100, b 100, c 120`이다. 동점이면 멤버 이름의 바이트 사전순으로 정렬하므로 나중에 넣은 `a`가 먼저 나온다. `REV`는 동점자의 순서까지 뒤집어 `c 120, b 100, a 100`을 돌려준다.

`ZADD`의 기본 반환값은 **추가된 멤버 수**다. Redis 8.12.2에서 이어서 `ZADD leaderboard 130 b`를 실행하자 `0`이 돌아왔지만 역순 첫 멤버는 `b 130`으로 바뀌었다.

`CH`를 붙이면 점수가 바뀐 기존 멤버도 센다. `b`를 100점으로 되돌린 뒤 `ZADD leaderboard CH 130 b`를 두 번 실행하자 처음에는 `1`, 두 번째는 `0`이었다. 두 번째에는 이미 130점이었다.

점수(score)는 64비트 부동소수점(double)이다. `-2^53`부터 `2^53`까지의 정수는 모두 정확하게 표현된다. 빈 `jobs`에 경계값과 그보다 1 큰 값을 넣어 보자.

```redis
ZADD jobs 9007199254740992 z 9007199254740993 a
ZRANGE jobs 0 -1 WITHSCORES
```

반환된 멤버·점수 쌍은 `a 9007199254740992, z 9007199254740992`다.

두 번째 숫자 `2^53 + 1`이 첫 번째와 같은 점수로 저장된다. 그래서 숫자가 컸던 작업 a가 멤버 이름 순으로 먼저 나온다. Unix 나노초나 큰 64비트 ID를 순서 값으로 사용할 때도 같은 정밀도 경계를 확인한다.

지연 작업을 접수 순서대로 처리하려면 동점 규칙을 따로 둔다. 예를 들어 멤버 이름 앞에 자릿수를 맞춘 접수 순번을 붙인다. 업무 객체 ID만 쓰면 같은 객체의 다음 작업이 앞선 점수를 덮으므로 별도로 실행할 작업마다 고유 ID를 쓴다.

### GEO 반경 검색에서 후보와 거리 판정

프랑크푸르트에 가상의 충전기 A·B·C가 있고 사용자가 `(8.6821, 50.1109)`에 있다고 하자. `GEOADD`는 **경도, 위도** 순서로 좌표를 받는다. 각 축을 26비트로 나누고 두 축의 비트를 번갈아 배치해 52비트 정수를 만든다. Sorted Set의 멤버는 충전기 ID이고 이 정수가 점수다.

연습용 Redis에서 `chargers:fra` 키가 없는 상태로 세 지점을 등록한다. 이미 같은 키에 다른 지점이 있으면 그 지점도 검색 대상에 남는다.

```redis
GEOADD chargers:fra 8.6825 50.1112 A 8.6920 50.1150 B 8.6930 50.1180 C
ZSCORE chargers:fra A
GEOSEARCH chargers:fra FROMLONLAT 8.6821 50.1109 BYBOX 2 2 km ASC WITHDIST
GEOSEARCH chargers:fra FROMLONLAT 8.6821 50.1109 BYRADIUS 1 km ASC WITHDIST
```

A의 점수 `3666672876268846`은 **공간 격자의 위치**를 나타낸다. `GEOSEARCH`는 검색 범위를 덮는 격자들의 점수 구간을 찾아 후보를 읽는다. 반경 검색에서는 후보의 좌표를 복원해 중심과의 구면거리를 계산하고 반경 안의 멤버를 반환한다. `ASC WITHDIST`는 가까운 순서와 지정한 단위의 거리를 함께 보여준다.

표의 거리는 Redis가 반환한 값이다.

| 충전기 | 중심과의 거리 | 가로·세로 2 km 사각형 | 반경 1 km 원 |
|---|---:|---|---|
| A | 0.0440 km | 포함 | 포함 |
| B | 0.8407 km | 포함 | 포함 |
| C | 1.1082 km | 포함 | 제외 |

C는 사각형의 북동쪽 모서리 부근에 있어 원 밖에 놓인다. `BYBOX`는 두 검색 모양을 비교하기 위한 별도 쿼리다. 반경 검색의 내부 후보는 격자 경계에 맞춰 읽으므로 이 사각형과 정확히 일치할 필요가 없다. 같은 위치 인덱스에 여러 중심점의 조회가 몰리는 경우는 [[Hot Key 대응 전략#GEO 인덱스와 검색 결과 캐시|GEO 핫키 사례]]에서 다룬다.

### SCAN의 종료 조건과 스냅샷 경계

`SCAN`은 다음 호출에서 이어갈 위치를 커서(cursor)로 돌려준다. `MATCH`로 필터링하면 일치하는 키가 없어도 순회가 남을 수 있다. `COUNT`는 한 번에 살펴볼 작업량의 힌트다.

Redis 8.12.2에서 `demo:0`부터 `demo:99`까지 100개 키와 `sku:42` 한 개를 넣었다. `SCAN 0 MATCH sku:* COUNT 1`로 시작했고, 이후에는 직전 응답의 커서를 그대로 넘겼다.

```text
입력     반환     일치한 키
0        32       없음
32       40       없음
…        …        sku:42
…         0       없음
```

첫 빈 목록에서 멈추면 뒤에 나오는 `sku:42`를 놓친다. 커서 값과 반환 순서는 실행마다 달라질 수 있다. **응답의 키를 처리하고, 반환 커서가 0일 때만 멈춘다.**

이제 `sku:42`가 없는 별도 연습용 DB에서 작은 Hash를 순회한다. 여기서는 마지막 응답에 값이 있다.

```redis
HSET sku:42 name tea stock 5 color green
OBJECT ENCODING sku:42
HSCAN sku:42 0 COUNT 1
```

인코딩은 `listpack`이었고, 첫 `HSCAN` 응답에 세 필드와 값이 모두 들어왔다. 한 덩어리로 압축된 작은 Hash를 한 번에 읽었기 때문이다. 반환 커서 `0`부터 검사하고 바로 종료하면 세 필드를 모두 놓친다.

전체 순회 동안 계속 존재한 원소도 여러 번 나올 수 있다. 순회 중 추가·삭제된 원소는 반환 여부가 보장되지 않는다. 정산처럼 한 시점의 정확한 집합이 필요하면 별도로 확보한다. `SCAN` 뒤 삭제할 때는 같은 이름으로 다시 생긴 키를 지우지 않도록 버전이나 소유권을 검사한다.

### Redis 8.10의 Hash 인코딩 확장

Redis Open Source 8.10은 여러 Hash 키가 필드명을 공유하는 compact hash 인코딩과 대량 삽입용 `HIMPORT`를 추가했다. 업그레이드 후에는 위 8.4 표에 더해 필드명 공유에 따른 메모리 절감과 쓰기 비용, 서버와 클라이언트의 새 명령 지원 여부를 확인한다.

`HIMPORT PREPARE`는 필드 집합(fieldset)을 **현재 연결에** 등록한다. `HIMPORT SET`은 등록한 순서대로 값을 받는다. Redis 8.12.2 한 노드에 연결 A·B를 열고 `product:7`이 없는 상태에서 시작한다.

| 순서·연결 | 실행한 명령 | 결과 |
|---|---|---|
| 1 · A | `HIMPORT PREPARE product name stock` | A가 필드 순서 `name, stock`을 준비 |
| 2 · B | `HIMPORT SET product:7 product tea 5` | B에 필드 집합이 없어 오류. 키도 생성되지 않음 |
| 3 · A | 같은 `HIMPORT SET` | 성공 |
| 4 · B | `HMGET product:7 name stock` | `tea`, `5` |

생성된 Hash 키는 B에서도 보인다. 연결별로 준비할 대상은 필드 집합이다. 연결 풀에서 다른 연결을 꺼내거나 `RESET`·재연결을 거쳤다면 쓸 연결에 다시 준비한다.

### MGET의 nil 응답과 기존 키의 타입

Redis 8.12.2의 빈 연습용 DB에서 `HSET product:7 name tea stock 5`로 Hash를 만들고 `SET product:8 ""`로 빈 문자열을 썼다. `product:missing`은 없는 키다.

| 조회 | 응답 |
|---|---|
| `GET product:7` | `WRONGTYPE` |
| `MGET product:7 product:missing product:8` | `[nil, nil, ""]` |

`MGET`의 첫 `nil`은 **키는 있지만 타입이 Hash**인 경우다. 둘째는 키가 없고, 마지막 빈 문자열은 실제로 저장한 값이다.

없는 키에만 쓰는 `SET product:7 serialized NX`는 `nil`을 반환하고 Hash를 유지했다. 첫 `nil`을 일반 미스로 여겨 `SET product:7 serialized`를 실행하자 기존 Hash가 String으로 바뀌었다.

## 실무 관점

- 객체의 필드 하나만 바꾼다면 Hash의 `HSET`으로 그 필드만 전송할 수 있다. String에 객체 전체를 저장하면 같은 변경에도 전체 값을 읽고 역직렬화한 뒤 다시 직렬화해 써야 한다. 필드에 만료를 설정했다면 [[TTL과 캐시 무효화 전략#Hash 키와 필드의 TTL을 따로 확인하기|가격 갱신 후 키와 필드의 만료 시각]]을 확인한다.
- List는 `LPUSH`로 넣은 작업을 `BRPOP`으로 꺼내자마자 목록에서 지운다. [[#Q. 워커가 멈추면 List와 Stream에 무엇이 남을까?|워커가 도중에 멈추면]] 이 목록에서 다시 꺼낼 수 없다. `LINDEX`로 중간을 읽거나 `LINSERT`로 특정 값 옆에 넣을 때는 탐색한 원소 수 N에 비례하는 O(N) 시간이 든다.
- 큰 Set의 교집합(`SINTER`)이나 합집합(`SUNION`)을 구할 때는 CPU를 오래 점유할 수 있다. 순회로 나눌 때는 중복과 변경 중인 입력을 어떻게 처리할지도 정한다. 교집합에서 임계치만 확인하는 경우는 [[#교집합에서 두 명 이상인지 확인하기]]를 본다.
- Sorted Set은 실시간 순위, 지연 큐, 슬라이딩 윈도우를 이용한 요청 수 제한에 쓰인다. 지연 큐에서 실행 시각을 점수로 쓰면 [[#Sorted Set의 점수 정밀도와 동점 순서|시각이 같은 두 작업의 순서와 같은 멤버를 다시 넣을 때의 결과]]를 확인한다.
- 전체 키를 한 번에 훑는 `KEYS *`는 다른 명령을 오래 기다리게 할 수 있다. 운영 중 목록을 수집할 때는 [[#SCAN의 종료 조건과 스냅샷 경계|커서로 나누어 순회하는 방법]]을 검토한다.
- 작은 인코딩을 유지하는 한도를 높이면 순차 탐색 비용도 커질 수 있다. 변경 전후의 메모리와 명령 지연을 비교한다. 원소 수 기준은 `hash-max-listpack-entries`, `set-max-listpack-entries`, `set-max-intset-entries`, `zset-max-listpack-entries` 등이며 Hash는 `hash-max-listpack-value`로 개별 값의 크기도 제한한다.

### 교집합에서 두 명 이상인지 확인하기

`SINTER`는 교집합의 원소를, Redis 7.0부터 제공하는 `SINTERCARD`는 그 개수를 돌려준다. Redis 8.12.0에서 A는 `{1, 2, 3}`으로 고정하고, B의 원소를 바꿔 같은 두 집합을 조회했다.

| B의 원소 | `SINTER` 결과 | `LIMIT 0` | `LIMIT 2` |
| --- | --- | ---: | ---: |
| `{2, 3, 4}` | `{2, 3}` | 2 | 2 |
| `{1, 2, 3, 4}` | `{1, 2, 3}` | 3 | 2 |

`SINTERCARD`의 `LIMIT 2`는 공통 원소를 두 개 찾으면 2를 돌려준다. 교집합에 두 명 이상 있는지 확인할 때 쓸 수 있다. 정확한 총수에는 `LIMIT 0`을 쓰거나 생략한다. 공통 원소가 적으면 입력을 끝까지 검사할 수 있으므로, `LIMIT`은 실행 시간의 상한으로 쓸 수 없다.

## 심화 Q&A

### Q. 원소를 다시 지우면 listpack으로 돌아가는가?
Redis 8.12.2에서 Hash의 필드 네 개 중 하나를 지워도 `hashtable`이 유지됐다. Sorted Set의 큰 인코딩은 `btree`이며 이 경우도 삭제만으로 돌아오지 않았다.

연습용 서버의 `hash-max-listpack-entries`와 `zset-max-listpack-entries`를 각각 3으로 뒀다. [[#SCAN의 종료 조건과 스냅샷 경계|상품 Hash]]에는 `name`, `stock`, `color`를, [[#Sorted Set의 점수 정밀도와 동점 순서|랭킹 Sorted Set]]에는 `a 100`, `b 100`, `c 120`을 넣었다. 각각 필드 `country`와 멤버 `d 130`을 추가한 뒤 `HDEL`과 `ZREM`으로 지우면서 `OBJECT ENCODING`을 읽었다.

| 원소 수와 변경 | Hash | Sorted Set |
|---|---|---|
| 처음 3개 | `listpack` | `listpack` |
| 4개로 늘림 | `hashtable` | `btree` |
| 다시 3개로 줄임 | `hashtable` | `btree` |
| 새 키에 처음 3개만 삽입 | `listpack` | `listpack` |

마지막 두 경우는 원소와 값이 같아도 인코딩이 다르다. Redis 8.4.10에서 같은 랭킹을 3개 → 4개 → 3개로 바꾸면 `listpack` → `skiplist` → `skiplist`가 된다. List는 삭제 뒤 `quicklist`에서 `listpack`으로 줄어들 수도 있다. 메모리를 추정할 때는 원소 수와 함께 인코딩과 키 크기를 본다.

### Q. 회원 목록에는 Set과 Sorted Set 중 무엇을 쓰는가?
가입 여부만 묻는다면 Set의 `SISMEMBER`로 충분하다. 현재 순위까지 필요하면 Sorted Set을 쓴다. `ZRANK`는 낮은 점수부터 0으로 시작한다. 위 `leaderboard`에서 `ZRANK leaderboard b`는 **100점일 때 1, 130점으로 바꾼 뒤 2**였다. 점수 구간은 `ZRANGE ... BYSCORE`로 읽는다. Redis 8.12 이상에서 Set 멤버별 수명(TTL)을 정한다면 [[TTL과 캐시 무효화 전략#Redis Set 멤버에 따로 설정하는 TTL|만료된 좌석의 존재 여부와 집합 크기가 달라지는 예]]도 확인한다.

### Q. HyperLogLog로 센 방문자 수를 과금에 써도 될까?
**방문자 수로 과금**할 때 추정치를 쓰면 청구 금액이 틀릴 수 있다. 아래 예에서는 실제 1,500명을 1,497명으로 추정해 3명분이 빠진다. 고유 방문자 추세처럼 근삿값을 허용할 때는 HyperLogLog를 쓸 수 있다.

Redis 8.12.2에서 첫날은 `u1`~`u1000`, 둘째 날은 `u501`~`u1500`을 각각 문자열로 넣었다. 각 날짜를 Set과 HyperLogLog에 똑같이 저장한 결과다.

| 집계 범위 | Set의 정확한 인원 | HyperLogLog 추정 |
|---|---:|---:|
| 첫날 | 1,000 | 992 |
| 둘째 날 | 1,000 | 1,005 |
| 양일 중 한 번이라도 방문 | 1,500 | 1,497 |

두 날짜의 방문자 중 겹치는 500명을 빼면 `1,000 + 1,000 − 500 = 1,500명`이다. `PFCOUNT day1 day2`는 두 날의 레지스터를 합쳐 1,497명으로 추정했다. 이번에는 실제보다 `3 ÷ 1,500 = 0.2%` 적게 셌다. 개별 집계에서는 표준 오차인 0.81%보다 차이가 클 수도 있다.

**처음 방문한 사람인지**도 `PFADD`로는 판별할 수 없다. 빈 키에 첫날 ID를 순서대로 넣자 새 ID `u183`에서 `SADD`는 1, `PFADD`는 0이었다. `PFADD`의 0은 내부 레지스터에 변화가 없었다는 뜻이다.

#### 병합 대상 키를 재사용할 때

Redis 8.12.2에서 같은 `day1`과 `day2`로 두 번 비교했다. `PFMERGE two_days day1 day2`를 실행한 뒤 `PFCOUNT two_days`로 추정 인원을 읽었다.

| 병합 전 대상 키 | 실제 인원 | 추정 인원 |
|---|---:|---:|
| 키 없음 | 1,500 | 1,497 |
| `u1501`~`u2000` 기록 | 2,000 | 2,006 |

두 번 모두 `PFMERGE`는 `OK`를 반환했다. 기존 대상 키도 합집합에 포함되므로 이전 기간의 기록이 남을 수 있다. 두 날짜의 인원만 추정하려면 `PFCOUNT day1 day2`를 쓰거나 새 키에 병합한다.

### Q. 워커가 멈추면 List와 Stream에 무엇이 남을까?
List의 `BRPOP`은 작업을 건넬 때 목록에서 지우지만 Stream은 이벤트를 로그에 남긴다. 수동 확인을 쓰는 Stream 소비자 그룹에서는 받은 작업도 미확인 목록(Pending Entries List, PEL)에서 찾을 수 있다. Pub/Sub은 현재 구독 중인 소비자에게만 이벤트를 보낸다.

Redis 8.12.0에서 `ready`에 `order-42`를 하나 넣었다. 소비자 A가 이 값을 받은 뒤 작업을 시작하기 전에 연결을 닫았다. 그 직후 소비자 B가 두 목록을 확인했다.

| A가 작업을 받은 방식 | B가 본 `ready` | B가 본 `processing` |
|---|---|---|
| `BRPOP`으로 꺼냄 | 비어 있음 | 비어 있음 |
| `BLMOVE`로 처리 목록으로 옮김 | 비어 있음 | `order-42` |

두 번째 경우는 다른 작업자가 `LMOVE`로 `order-42`를 `ready`로 다시 옮기자 재수신할 수 있었다. 처리가 끝난 뒤에는 `LREM`으로 처리 목록에서 완료한 항목을 지웠다. 복구 시점과 처리 중복 방지는 애플리케이션이 맡는다.

Stream은 [[Redis Pub-Sub와 Streams#그룹 생성 위치와 복구 루프|그룹의 미확인 항목을 찾아 다시 할당하는 절차]]를 제공한다. 서버 재시작 뒤 남는 데이터는 [[영속화 RDB와 AOF#처리 확인한 주문이 다시 나타나면|처리 확인을 디스크에 남긴 시점]]에 달려 있다. 장기 보관이나 여러 파티션이 필요하면 Kafka 같은 전용 브로커의 기능도 비교한다.

### Q. 출석 비트를 다시 끄면 비트맵 길이도 줄어드는가?
String 비트맵에서 `SETBIT`으로 비트를 꺼도 문자열은 줄어들지 않는다. 새 키에 `SETBIT`만 실행했다면 지금까지 쓴 가장 큰 오프셋을 8로 나눈 몫에 1을 더한 값이 바이트 길이다. 사용자 ID가 크고 드문드문 있으면 ID 재매핑이나 일자·구간별 키 분할을 검토한다.

Redis 8.12.2의 기본 설정에서 빈 키 `ascii`에 차례로 쓰고 매번 `STRLEN ascii`를 읽었다.

| 실행한 명령 | 길이 |
|---|---:|
| `SETBIT ascii 7 1` | 1바이트 |
| `SETBIT ascii 8 1` | 2바이트 |
| `SETBIT ascii 8 0` | 2바이트 |
| `SETBIT ascii 16 0` | 3바이트 |

마지막 쓰기는 새 위치에 `0`을 쓰는데도 문자열을 늘렸다. 키와 객체, 메모리 할당 비용은 이 길이 외에 추가로 든다.

Redis 8.12.0에서 새 키의 오프셋 100,000,000 하나를 켰다. `bitmap-default-roaring`의 기본값은 `no`다. `yes`로 변경한 뒤 기존 키를 읽거나 같은 비트를 다시 쓰는 경우를 비교했다.

| 같은 키에서 확인한 시점 | `TYPE` | `STRLEN` |
|---|---|---|
| 기본 설정에서 `SETBIT` 직후 | `string` | 12,500,001바이트 |
| `yes`로 변경하고 `GETBIT` | `string` | 12,500,001바이트 |
| `yes`에서 같은 비트를 다시 `SETBIT` | `bitmap` | `WRONGTYPE` |

세 경우 모두 그 위치에서 `GETBIT`으로 읽은 값은 1이었다. 기존 String 비트맵은 설정만 바꿔서는 그대로였다. 같은 비트를 다시 쓰자 타입이 바뀌었다. 반면 `yes`에서 새 키에 `SETBIT`을 쓰면 처음부터 `bitmap-roaring`으로 저장한다.

용량은 `MEMORY USAGE`로 측정한다. 비트맵을 다루는 코드가 `GET`·`STRLEN` 같은 String 명령에 의존하는지도 확인한다.

### Q. 큰 List를 여러 listpack으로 나누는 이유는?
목록이 커져도 양쪽 끝에서 넣고 뺄 때 복사할 범위를 줄이기 위해서다. 단일 listpack은 연속된 메모리에서 이웃 원소를 읽기에 좋다. 크기가 커지면 공간을 다시 할당하거나 많은 원소를 밀어야 할 수 있다. quicklist는 여러 작은 listpack을 이중 연결 리스트로 묶어 끝부분의 변경을 작은 블록 안에서 처리할 수 있다.

## 관련 개념
- [싱글 스레드 모델과 이벤트 루프](싱글%20스레드%20모델과%20이벤트%20루프.md)
- [영속화 RDB와 AOF](영속화%20RDB와%20AOF.md)
- [Redis Cluster](Redis%20Cluster.md)
- [Redis Pub-Sub와 Streams](Redis%20Pub-Sub와%20Streams.md)

## 참고 자료

### 기본 자료형과 인코딩

- [Redis Data Types](https://redis.io/docs/latest/develop/data-types/) — 기초 자료형과 대표 명령.
- [Redis GET](https://redis.io/docs/latest/commands/get/) · [MGET](https://redis.io/docs/latest/commands/mget/) · [SET](https://redis.io/docs/latest/commands/set/) — String 조회의 타입별 응답과 기존 키를 덮어쓰는 조건.
- [Redis 8.4.10 문자열 생성](https://github.com/redis/redis/blob/8.4.10/src/object.c#L324-L337) · [정수 변환](https://github.com/redis/redis/blob/8.4.10/src/object.c#L863-L891) — 44바이트를 기준으로 한 `embstr`·`raw` 선택과 정수 표현으로 바꾸는 조건.
- [Redis 8.4.10 List 변환](https://github.com/redis/redis/blob/8.4.10/src/t_list.c#L23-L126) — 원소 추가와 삭제에서 `listpack`·`quicklist` 전환에 쓰는 서로 다른 기준.
- [Redis 8.4.10 Set 생성](https://github.com/redis/redis/blob/8.4.10/src/t_set.c#L25-L52) · [원소 추가](https://github.com/redis/redis/blob/8.4.10/src/t_set.c#L142-L211) — `intset`·`listpack`·`hashtable` 선택과 변경 조건.

### 비트와 근사 집계

- [SETBIT](https://redis.io/docs/latest/commands/setbit/) · [STRLEN](https://redis.io/docs/latest/commands/strlen/) · [Redis Roaring-compressed bitmaps](https://redis.io/docs/latest/develop/data-types/strings/bitmaps/#roaring-compressed-bitmaps) — String 비트맵 확장, Redis 8.12의 설정 기본값, 기존 키의 변환 시점과 String 명령 호환성.
- [Redis HyperLogLog](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/) · [PFADD](https://redis.io/docs/latest/commands/pfadd/) · [PFCOUNT](https://redis.io/docs/latest/commands/pfcount/) — 표준 오차, 레지스터 변화의 반환값, 여러 키의 합집합 추정.
- [PFMERGE](https://redis.io/docs/latest/commands/pfmerge/) — 결과 키를 포함한 합집합, 병합 결과의 저장과 반환값.

### 점수 정렬과 위치 검색

- [ZADD](https://redis.io/docs/latest/commands/zadd/) · [ZRANK](https://redis.io/docs/latest/commands/zrank/) · [ZRANGE](https://redis.io/docs/latest/commands/zrange/) — 정수 점수 범위·바이트 사전순·`CH` 반환값·0부터 세는 순위와 Redis 6.2+의 `REV`·`BYSCORE`.
- [Redis 8.4.10 동점 비교](https://github.com/redis/redis/blob/8.4.10/src/t_zset.c#L137-L155) · [삽입](https://github.com/redis/redis/blob/8.4.10/src/t_zset.c#L1497-L1511) · [삭제](https://github.com/redis/redis/blob/8.4.10/src/t_zset.c#L1609-L1626) — `double` 점수가 같은 멤버의 비교 순서와 `skiplist` 전환 뒤 삭제 경로.
- [Redis 8.12.0 릴리스](https://github.com/redis/redis/releases/tag/8.12.0) · [Redis 8.12.0 t_zset.c](https://github.com/redis/redis/blob/8.12.0/src/t_zset.c#L1771-L2005) — B+ 트리 인코딩 추가와 Sorted Set 삽입·삭제의 전환 경계.
- [GEOADD](https://redis.io/docs/latest/commands/geoadd/) · [GEOSEARCH](https://redis.io/docs/latest/commands/geosearch/) · Redis 8.12.0 [점수 생성](https://github.com/redis/redis/blob/8.12.0/src/geo.c#L506-L513) · [격자 범위](https://github.com/redis/redis/blob/8.12.0/src/geo.c#L361-L379) · [거리 판정](https://github.com/redis/redis/blob/8.12.0/src/geo.c#L219-L246) — GEOADD 3.2+, GEOSEARCH 6.2+. 경도·위도 입력 순서, 52비트 점수, 격자별 후보 조회와 거리 판정.

### 순회와 Hash 저장 방식

- [SCAN](https://redis.io/docs/latest/commands/scan/) — Redis 2.8.0+: 반환 커서 0·빈 배치·COUNT 힌트·압축된 작은 컬렉션의 일괄 응답과 순회 보장.
- [Redis 8.10 What's New](https://redis.io/docs/latest/develop/whats-new/8-10/) — compact hash의 필드명 공유와 HIMPORT 추가.
- [HIMPORT PREPARE](https://redis.io/docs/latest/commands/himport-prepare/) · [HIMPORT SET](https://redis.io/docs/latest/commands/himport-set/) — Redis 8.10+ 연결별 필드 집합의 수명과 순서에 맞춘 값 삽입.
- [Redis 8.12.2 Hash 필드 추가](https://github.com/redis/redis/blob/8.12.2/src/t_hash.c#L2335-L2337) · [필드 삭제](https://github.com/redis/redis/blob/8.12.2/src/t_hash.c#L2736-L2740) — 개수 한도 초과 시 `hashtable` 전환과 `HDEL` 뒤의 인코딩.

### 집합 연산과 목록 처리

- [SINTERCARD](https://redis.io/docs/latest/commands/sintercard/) — Redis 7.0.0+: 교집합 카디널리티, LIMIT의 조기 종료·기본 0·반환값과 O(N×M) 최악 비용.
- [LINDEX](https://redis.io/docs/latest/commands/lindex/) · [LINSERT](https://redis.io/docs/latest/commands/linsert/) — 인덱스와 기준값을 찾는 데 드는 순회 비용.
- [Redis LMOVE 큐 패턴](https://redis.io/docs/latest/commands/lmove/#pattern-reliable-queue) · [BLMOVE](https://redis.io/docs/latest/commands/blmove/) · [BRPOP](https://redis.io/docs/latest/commands/brpop/) — 꺼내면서 제거하는 방식과 처리 목록으로 원자적으로 옮기는 방식.
