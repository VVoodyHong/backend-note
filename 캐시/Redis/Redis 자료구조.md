---
category: "캐시/Redis"
tags: ["cache", "redis", "자료구조", "캐시전략", "인메모리db"]
updated: 2026-12-01
---

# Redis 자료구조

## 핵심 정의

Redis에서는 키 하나의 값에 문자열뿐 아니라 자료구조를 저장하고, 그 구조에 맞는 연산을 서버에서 실행할 수 있다. 회원별 점수를 갱신하면서 순위를 찾으려면 Sorted Set의 점수 연산이 필요하고, 사용자 객체의 한 필드만 바꾸려면 Hash의 필드 연산이 맞는다.

기본 타입은 String, List, Hash, Set, Sorted Set(ZSet)이다. Bitmap, HyperLogLog, Geospatial, Stream은 비트 연산, 근사 집계, 위치 검색, 이벤트 로그 같은 용도를 다룬다. 타입을 고른 뒤에는 실제 메모리 배치 방식인 인코딩(encoding)을 확인한다. 같은 타입도 원소 수와 크기에 따라 메모리 사용량과 연산 비용이 달라진다.

## 동작 원리 / 구조

**주요 자료구조와 내부 인코딩 (Redis Open Source 8.4 소스 기준)**

| 자료구조 | 설명 | 소규모 인코딩 | 대규모 인코딩 | 대표 명령 |
|---|---|---|---|---|
| String | 텍스트/바이너리/정수 | int(정수) / embstr(44바이트 이하 문자열) | raw(큰 문자열 또는 변경 연산 등) | GET, SET, INCR |
| List | 순서 있는 시퀀스 | listpack | quicklist(listpack 노드들의 연결 리스트) | LPUSH, RPOP, LRANGE |
| Hash | 필드-값 집합 | listpack | hashtable | HSET, HGET, HGETALL |
| Set | 중복 없는 집합 | intset(정수만) / listpack | hashtable | SADD, SISMEMBER, SINTER |
| Sorted Set | score로 정렬된 집합 | listpack | skiplist + hashtable | ZADD, ZRANGE, ZINCRBY |

- 소규모 컬렉션은 메모리를 아끼기 위해 배열 기반의 압축 구조(listpack, 과거 ziplist)를 쓰다가, 원소 개수나 크기가 임계값(예: hash-max-listpack-entries, set-max-listpack-entries 등)을 넘으면 해시 테이블이나 skiplist 같은 일반 구조로 자동 전환(convert)된다.
- Sorted Set은 skiplist로 탐색 O(log N), M개 반환을 포함한 범위 조회 O(log N + M)을, hashtable로 O(1) member→score 조회를 동시에 제공하는 이중 구조다.

```mermaid
flowchart TD
  A["SADD myset 1 2 3"] --> B["OBJECT ENCODING myset → intset"]
  B -->|"SADD myset x<br/>현재 원소 수·크기가 listpack 제한 이내"| D["OBJECT ENCODING myset → listpack"]
  D -->|"원소 수 또는 값 크기가 listpack 제한 초과"| H["hashtable"]
  B -->|"정수만 추가해 intset 개수 제한 초과<br/>일반적인 기본 임계값 예"| H
```

**부가 자료구조**
- Bitmap: String을 비트 배열처럼 다루는 명령(SETBIT/GETBIT/BITCOUNT) 집합. 출석 체크, 플래그 집합에 사용.
- HyperLogLog: 근사 카디널리티(unique count) 추정 구조. 표준 오차 약 0.81%로 추정하며 dense 레지스터가 12 KiB이고 키·객체 등 추가 오버헤드가 있다. 오차의 절대 상한을 뜻하지 않는다.
- Geospatial: Sorted Set 위에 geohash를 얹은 구조로 위치 기반 반경 검색(GEOSEARCH) 지원.
- Stream: 로그 형태로 append되는 자료구조. Consumer Group을 지원해 메시지 큐처럼 사용 가능.

### Sorted Set의 점수 정밀도와 동점 순서

회원 b를 a보다 먼저 추가해도 점수가 같으면 멤버 값이 순서를 가른다. 점수 120인 c를 함께 넣어, 낮은 점수부터 읽는 경우와 높은 점수부터 읽는 경우를 비교할 수 있다.

```redis
ZADD leaderboard 100 b 100 a 120 c
ZRANGE leaderboard 0 -1 WITHSCORES
# a 100, b 100, c 120
ZRANGE leaderboard 0 -1 REV WITHSCORES
# c 120, b 100, a 100
```

Redis 8.4의 Sorted Set 점수(score)는 64비트 부동소수점(double)이다. 정수를 빠짐없이 정확하게 표현하는 범위는 `-2^53`부터 `2^53`까지다. 현재 시각의 Unix 나노초나 큰 64비트 ID를 그대로 점수에 넣으면 서로 다른 정수가 같은 점수로 반올림될 수 있다. 금액·정밀 시각·복합 순번을 하나의 점수로 압축할 때도 범위를 계산해야 한다.

동점인 멤버는 삽입 순서가 아니라 멤버 문자열의 바이트 사전순으로 정렬한다. 따라서 같은 실행 시각을 가진 지연 작업이 FIFO로 나온다고 가정하면 안 된다. FIFO가 필요하면 고정 폭 순번을 포함하는 멤버 인코딩 등 명시적인 동점 규칙을 설계한다. 같은 멤버를 다시 ZADD하면 별도 이벤트가 추가되는 것이 아니라 점수와 위치가 갱신되므로, 작업별 고유 ID와 업무 객체 ID도 구분한다.

### GEO 반경 검색에서 후보와 거리 판정

프랑크푸르트에 가상의 충전기 A·B·C가 있고 사용자가 `(8.6821, 50.1109)`에 있다고 하자. `GEOADD`는 **경도, 위도** 순서로 좌표를 받는다. 각 축을 26비트로 나누고 두 축의 비트를 번갈아 배치해 52비트 정수를 만든다. Sorted Set의 멤버는 충전기 ID이고 이 정수가 점수다.

```text
GEOADD chargers:fra 8.6825 50.1112 A 8.6920 50.1150 B 8.6930 50.1180 C
ZSCORE chargers:fra A
GEOSEARCH chargers:fra FROMLONLAT 8.6821 50.1109 BYBOX 2 2 km ASC WITHDIST
GEOSEARCH chargers:fra FROMLONLAT 8.6821 50.1109 BYRADIUS 1 km ASC WITHDIST
```

A의 점수 `3666672876268846`은 **공간 격자의 위치**를 나타낸다. `GEOSEARCH`는 검색 범위를 덮는 격자들의 점수 구간을 찾아 후보를 읽는다. 반경 검색에서는 후보의 좌표를 복원해 중심과의 구면거리를 계산하고 반경 안의 멤버를 반환한다. `ASC WITHDIST`는 가까운 순서와 지정한 단위의 거리를 함께 보여준다.

![검색 중심에서 A와 B는 반경 1 km 원 안에 있다. C는 원 밖이지만 가로·세로 2 km 사각형 안에 있다.](assets/geo-search-shapes.png)

그림은 입력한 좌표를 검색 중심 기준 동·북 방향 거리로 근사했다. 아래 거리는 Redis가 반환한 값이다.

| 충전기 | 중심과의 거리 | 가로·세로 2 km 사각형 | 반경 1 km 원 |
|---|---:|---|---|
| A | 0.0440 km | 포함 | 포함 |
| B | 0.8407 km | 포함 | 포함 |
| C | 1.1082 km | 포함 | 제외 |

C는 사각형의 북동쪽 모서리 부근에 있어 원 밖에 놓인다. `BYBOX`는 두 검색 모양을 비교하기 위한 별도 쿼리다. 반경 검색의 내부 후보는 격자 경계에 맞춰 읽으므로 이 사각형과 정확히 일치할 필요가 없다. 같은 위치 인덱스에 여러 중심점의 조회가 몰리는 경우는 [[Hot Key 대응 전략#GEO 인덱스와 검색 결과 캐시|GEO 핫키 사례]]에서 다룬다.

### SCAN의 종료 조건과 스냅샷 경계

`SCAN`은 반환 목록이 비었는지가 아니라 **반환 커서가 0인지**로 순회 종료를 판단한다. 특히 `MATCH`로 필터링하면 빈 목록과 0이 아닌 커서를 함께 받을 수 있다. `COUNT`는 작업량 힌트이므로 페이지 크기나 응답 크기의 엄격한 상한으로 쓰지 않는다.

```text
cursor = 0
반복:
    cursor, keys = SCAN(cursor, MATCH=pattern, COUNT=100)
    각 key를 중복 처리해도 안전한 작업으로 처리
    cursor가 0이면 종료
```

전체 순회 동안 계속 존재한 원소는 반환되지만 중복 반환이 가능하다. 순회 중 추가·삭제된 원소의 포함 여부는 보장하지 않으므로 시점 스냅샷이나 정확히 한 번 처리로 해석하면 안 된다. 키를 받은 뒤 값 조회 전에 삭제될 수도 있다. 정산·정확한 개수 산정에는 별도 기준 집합이 필요하며, 순회로 키를 삭제할 때도 같은 이름으로 재생성된 새 값을 지우지 않도록 버전·소유권 조건을 함께 확인한다.

### Redis 8.10의 Hash 인코딩 확장

위 인코딩 표는 8.4의 구현 범위다. Redis Open Source 8.10은 같은 스키마를 공유하는 Hash 키들의 필드명을 공통으로 저장하는 compact hash 인코딩과 대량 삽입용 `HIMPORT`를 추가했다. 따라서 업그레이드 후 Hash 메모리를 8.4의 listpack/hashtable 두 경우만으로 설명하면 빠지는 경로가 생긴다. 압축 효과는 필드명 공유와 데이터 형태에 따라 달라지므로 실제 키의 인코딩·메모리와 쓰기 비용을 측정하고, 새 명령의 서버·클라이언트 호환성을 확인한다.

`HIMPORT PREPARE`가 정의한 필드 집합(fieldset)은 연결 단위로 유지된다. 같은 필드 집합을 사용하는 `HIMPORT SET`은 필드의 선언 순서대로 값을 넘기며, PREPARE를 실행한 연결에서 호출해야 한다. 연결 풀이나 클러스터 라우팅을 사용하면 대상 연결에 필드 집합을 준비했는지 확인하고, 재연결이나 `RESET` 뒤에는 다시 준비한다.

## 실무 관점

- 단순 캐시라도 무조건 String을 쓰기보다, 객체의 일부 필드만 자주 갱신된다면 Hash로 모델링해 불필요한 직렬화/역직렬화 비용을 줄인다.
- List는 큐로 쓸 때 편리하지만(LPUSH+BRPOP), 중간 인덱스 접근이나 대량 데이터의 앞뒤가 아닌 위치 삽입은 O(N)이므로 대기열 이외 용도로는 주의한다.
- Set의 SINTER/SUNION은 큰 집합에서 CPU를 오래 점유할 수 있다. 교집합 원소가 아니라 개수만 필요하면 Redis 7.0+ `SINTERCARD`로 반환량을 줄일 수 있지만, 전체 계산 비용까지 사라지는 것은 아니다. `LIMIT 100`은 100개를 찾으면 계산을 멈추고 100을 반환하므로 실제 교집합이 100개인지 10만 개인지 구분하지 못한다. 임계치 도달 여부에 사용하고 정확한 총수에는 LIMIT 생략 또는 0을 사용한다. 작은 교집합은 LIMIT에 도달하지 못해 큰 입력을 계속 검사할 수 있으므로 실행 시간 상한으로 해석하지 않는다. SUNION 최적화와도 구분하며, SCAN 계열로 나눌 때는 스냅샷·중복 처리 요구를 함께 검토한다.
- Sorted Set은 실시간 랭킹, 지연 큐(score를 실행 시각으로), 슬라이딩 윈도우 rate limiter 구현에 자주 쓰인다.
- 흔한 실수: KEYS *로 운영 환경에서 전체 키를 조회하다 이벤트 루프를 장시간 블로킹시키는 장애. 운영 순회는 SCAN 계열을 우선한다. COUNT는 엄격한 결과 개수 제한이 아니고 중복·변경 중인 원소의 관찰 가능성도 처리해야 한다.
- 흔한 실수: Hash 필드 하나만 갱신하면 되는데 애플리케이션에서 객체 전체를 GET → 역직렬화 → 필드 수정 → 직렬화 → SET하는 패턴. HSET으로 필드 단위 갱신이 가능하면 네트워크 왕복과 직렬화 비용을 크게 줄일 수 있다.
- 튜닝 포인트: `hash-max-listpack-entries`, `hash-max-listpack-value`, `set-max-listpack-entries`, `set-max-intset-entries`, `zset-max-listpack-entries` 등 인코딩 전환 임계값을 데이터 특성에 맞게 조정하면 메모리와 CPU 트레이드오프를 제어할 수 있다.

## 심화 Q&A

### Q. listpack에서 hashtable로 인코딩이 자동 전환된 뒤, 원소를 다시 삭제해서 임계값 아래로 내려가면 listpack으로 되돌아가는가?
자료형·버전·연산에 따라 다르므로 모든 전환을 단방향으로 단정하면 안 된다. Redis 8.4의 List에는 원소 삭제 후 quicklist를 listpack으로 축소하는 코드가 있다. Hash/Set/ZSet 역시 삭제만으로 항상 작은 인코딩으로 되돌아온다고 기대하지 말고 `OBJECT ENCODING`과 메모리를 확인한다. 필요하면 원소를 새 키에 재삽입해 인코딩을 다시 선택하게 하되, DUMP/RESTORE가 항상 압축 인코딩 재선택을 보장하지는 않는다.

### Q. Set과 Sorted Set 중 "정렬된 유니크 목록"이 필요할 때 어떤 기준으로 선택하는가?
단순히 멤버십 여부(포함 여부)만 중요하고 순서가 필요 없다면 Set이 메모리와 연산 모두 가볍다. score 기반 정렬, 범위 조회(ZRANGEBYSCORE), 순위 조회(ZRANK)가 필요하면 Sorted Set을 쓴다. 다만 Sorted Set은 skiplist+hashtable 이중 구조라 Set보다 메모리 오버헤드가 크므로, 정렬이 필요 없는데 습관적으로 ZSet을 쓰는 것은 낭비다.

### Q. HyperLogLog로 카디널리티를 추정할 때 발생하는 오차는 어떤 상황에서 문제가 되는가?
약 0.81% 표준 오차는 대부분의 유니크 방문자 집계, 로그 중복 제거 통계에는 무해하지만, 정산이나 과금처럼 정확한 카운트가 법적/금전적 의미를 갖는 도메인에는 부적합하다. PFMERGE는 원소 집합의 합집합을 추정하도록 레지스터를 합치며, 병합 횟수만큼 오차가 계속 더해지는 구조가 아니다. 근사치가 허용되는지 정확한 표본 집계와 비교해 판단한다.

### Q. Stream과 List+Pub/Sub 조합으로 메시지 큐를 구현하는 것의 차이는 무엇인가?
List 기반 큐(LPUSH/BRPOP)는 한 번 소비되면 메시지가 사라지고, 소비자가 다운되면 처리 중이던 메시지가 유실될 수 있다. Pub/Sub은 구독 시점 이후 메시지만 받고 영속성이 전혀 없다. Stream은 메시지를 로그 자료구조에 저장하고 RDB/AOF 설정에 따라 지속화하며 Consumer Group으로 여러 소비자에게 분산하며, PEL(Pending Entries List)로 처리 확인(ack) 전 메시지를 추적할 수 있어 최소 한 번 전달(at-least-once) 보장에 가깝다. 다만 Kafka 같은 전용 메시징 시스템 대비 파티셔닝, 장기 보관, 리텐션 정책 관리 기능은 제한적이다.

### Q. Bitmap으로 대규모 사용자 플래그(예: 1억 명의 출석 여부)를 관리할 때 메모리 관점에서 주의할 점은?
Bitmap은 오프셋(offset)이 곧 메모리 위치이므로, 사용자 ID가 매우 크거나 희소(sparse)하면 실제 사용하는 비트 수보다 훨씬 큰 연속 메모리를 할당하게 된다. 예를 들어 SETBIT key 100000000 1 한 번만 호출해도 그 오프셋까지의 메모리가 즉시 확보된다. 사용자 ID를 0부터 재매핑하거나, 키를 시간/구간 단위로 분할(예: 일자별 키)해 희소성을 줄이는 설계가 필요하다.

### Q. List를 quicklist로 인코딩하는 이유는 무엇이고, 단일 listpack만으로 List를 표현하지 않는 이유는?
List는 양쪽 끝에서의 push/pop이 빈번하고 크기가 무한정 커질 수 있는 자료구조다. 단일 listpack은 연속 메모리 블록이라 커지면 재할당(realloc)·원소 이동 비용이 증가한다. 연속 배치 자체의 캐시 지역성은 장점이다. quicklist는 listpack 여러 개를 이중 연결 리스트로 묶어, 각 노드는 작게 유지하면서 전체적으로는 큰 리스트를 표현해 삽입/삭제 시 영향받는 범위를 국소화한다.

## 관련 개념
- [[싱글 스레드 모델과 이벤트 루프]]
- [[영속화 RDB와 AOF]]
- [[Redis Cluster]]
- [[NoSQL 데이터 모델 비교]]

## 참고 자료

- [Redis Data Types](https://redis.io/docs/latest/develop/data-types/) — 대표 자료형과 명령; 전체 타입 목록이 아닌 기초 자료구조 비교.
- [Redis 8.4 object.c](https://raw.githubusercontent.com/redis/redis/8.4/src/object.c) — 문자열 int/embstr/raw 및 44바이트 구현 임계값.
- [Redis 8.4 t_list.c](https://raw.githubusercontent.com/redis/redis/8.4/src/t_list.c) — listpack/quicklist 전환과 삭제 후 축소.
- [Redis 8.4 t_set.c](https://raw.githubusercontent.com/redis/redis/8.4/src/t_set.c) — intset/listpack/hashtable과 인코딩 전환.
- [Redis HyperLogLog](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/) — 표준 오차·레지스터 메모리.
- [PFMERGE](https://redis.io/docs/latest/commands/pfmerge/) — HLL 합집합 추정, 병합 오차 누적 오해.
- [SCAN](https://redis.io/docs/latest/commands/scan/) — Redis 2.8.0+: 반환 커서 0·빈 배치·COUNT 힌트·중복·변경 중 원소와 전체 순회 보장; 스냅샷이 아닌 순회.
- [SINTERCARD](https://redis.io/docs/latest/commands/sintercard/) — Redis 7.0.0+: 교집합 카디널리티, LIMIT의 조기 종료·기본 0·반환값과 O(N×M) 최악 비용.
- [Redis ZADD](https://redis.io/docs/latest/commands/zadd/) — 정수 점수 범위·바이트 사전순·기존 멤버 갱신.
- [GEOADD](https://redis.io/docs/latest/commands/geoadd/) · [GEOSEARCH](https://redis.io/docs/latest/commands/geosearch/) · [Redis 8.12 geo.c](https://github.com/redis/redis/blob/8.12.0/src/geo.c) — GEOADD 3.2+, GEOSEARCH 6.2+. 경도·위도 입력 순서, 52비트 점수, 격자별 후보 조회와 거리 판정.
- [Redis 8.4 t_zset.c](https://raw.githubusercontent.com/redis/redis/8.4/src/t_zset.c) — double score와 동일 점수의 멤버 비교.
- [Redis 8.10 What's New](https://redis.io/docs/latest/develop/whats-new/8-10/) — compact hash의 필드명 공유와 HIMPORT 추가.
- [HIMPORT PREPARE](https://redis.io/docs/latest/commands/himport-prepare/) · [HIMPORT SET](https://redis.io/docs/latest/commands/himport-set/) — Redis 8.10+ 연결별 필드 집합의 수명과 순서에 맞춘 값 삽입.
