---
category: "인프라와 운영/모니터링과 로깅"
tags: ["operations", "elk", "elasticsearch", "prometheus", "grafana", "logging"]
updated: 2026-12-01
---

# ELK와 Prometheus Grafana

## 핵심 정의
장애 당시 어떤 이벤트가 발생했는지 찾을 때는 로그를, 시간대별 오류율이나 지연이 어떻게 변했는지 볼 때는 메트릭(metrics)을 사용한다. ELK 스택은 Logstash로 로그를 가공하고 Elasticsearch에 저장해 Kibana에서 검색·시각화하는 구성이다. Elastic Stack은 여기에 Beats·Elastic Agent 같은 수집 구성 요소까지 포함한다. Prometheus는 메트릭을 시계열로 수집·저장하고 Grafana는 그 값을 대시보드로 보여준다.

두 스택은 기능이 일부 겹치지만 로그와 메트릭 수집을 나누어 상호 보완적으로 구성할 수 있다. ELK는 비정형/반정형 로그 텍스트를 전문 검색(full-text search) 가능한 형태로 저장하는 데 강하고, Prometheus는 숫자형 시계열을 저비용으로 수집해 임계치 기반 알림(alerting)을 걸기에 적합하다. 실무에서는 로그는 ELK(또는 Loki), 메트릭은 Prometheus+Grafana, 두 데이터를 한 화면에서 보기 위해 Grafana가 Elasticsearch를 데이터 소스로 추가하는 구조를 흔히 쓴다.

## 동작 원리 / 구조

### ELK 스택 데이터 흐름

```mermaid
flowchart LR
    App[애플리케이션 로그 파일] --> FB[Filebeat]
    FB --> LS[Logstash]
    LS -->|파싱/필터/변환| ES[(Elasticsearch)]
    ES --> KB[Kibana]
```

- **Filebeat**: 로그 파일을 tail 하며 저비용으로 전송하는 경량 에이전트. Logstash보다 리소스 사용이 적어 애플리케이션 서버에 상주시키기 적합하다.
- **Logstash**: input(수집) → filter(grok 패턴 등으로 파싱, 필드 추출) → output(전송) 파이프라인. CPU/메모리 사용량이 커서 별도 노드로 분리 운영하는 경우가 많다.
- **Elasticsearch**: 역색인(inverted index) 기반 검색 엔진. 로그를 인덱스(index)에 저장하며 시계열 로그에는 data stream의 backing index와 rollover를 활용하고, 샤드(shard)/레플리카(replica)로 분산·복제한다.
- **Kibana**: Elasticsearch 데이터를 쿼리하고 대시보드로 시각화. Discover 화면에서 로그 원문 검색, Dashboard에서 집계 시각화를 담당한다.

### Prometheus + Grafana 데이터 흐름

```mermaid
flowchart LR
    Prom[Prometheus: 수집 · 저장 · 규칙 평가] -->|scrape 요청, 예: 15s| App2[애플리케이션 /actuator/prometheus]
    App2 -->|메트릭 응답| Prom
    Graf[Grafana] -->|PromQL 쿼리| Prom
    Prom -->|조회 결과| Graf
    Prom -->|발화한 경보 전달| AM[Alertmanager]
    AM --> Notify[Slack/Email/PagerDuty]
```

Prometheus는 **Pull 방식**이 기본이다. 대상 애플리케이션이 `/metrics`(Spring Boot의 경우 Micrometer가 노출하는 `/actuator/prometheus`) 엔드포인트를 열어두면, Prometheus 서버가 주기적으로 스크래핑(scraping)한다. 서비스 수준의 단명 배치 결과에는 Pushgateway를 쓸 수 있다. 남은 시계열을 자동 만료하지 않으므로 삭제 수명주기를 관리해야 한다.

```yaml
# prometheus.yml 스크랩 설정 예시
scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['app-host:8080']
```

Grafana는 Prometheus를 데이터 소스로 등록하고 PromQL(Prometheus Query Language)로 쿼리해 그래프를 그린다. 동일한 Grafana 인스턴스에 Elasticsearch, Loki, Tempo 등을 데이터 소스로 함께 등록하면 메트릭·로그·트레이스를 한 화면에서 볼 수 있다.

### 두 스택 비교

| 구분 | ELK | Prometheus + Grafana |
|---|---|---|
| 주 대상 데이터 | 로그(텍스트, 반정형) | 메트릭(시계열 숫자) |
| 수집 방식 | Push (Filebeat/Logstash가 전송) | Pull (서버가 스크랩) 기본 |
| 저장 방식 | 역색인 기반 문서 저장 | 시계열 DB(TSDB), 압축된 chunk |
| 강점 | 원문 전문 검색, 임의 필드 탐색 | 저비용 장기 추세, 알림 규칙 |
| 약점 | 저장 비용 큼, 카디널리티 높은 집계 비효율 | 원문 텍스트/상세 컨텍스트 부적합 |
| 대표 대안 | OpenSearch, Grafana Loki | Datadog, VictoriaMetrics |

설정의 15s는 예시이며 Spring Boot는 prometheus registry 의존성과 actuator endpoint 노출 설정이 필요하다. Elasticsearch force merge는 인덱스 안의 segment 수를 줄이며 shard 수를 줄이는 shrink와 다르다. Loki의 비용·검색 성능 우위는 데이터량·라벨 선택·쿼리 패턴에 따라 달라진다.

## 실무 관점
- 로그 전량을 Elasticsearch에 넣으면 저장 비용과 인덱싱 부하가 빠르게 커진다. 보존 기간(retention) 정책을 인덱스 라이프사이클 관리(ILM, Index Lifecycle Management)로 자동화해 오래된 인덱스를 warm/cold/삭제 단계로 이동시키는 것이 표준적인 운영 방식이다.
- Logstash의 grok 필터는 정규식 기반이라 파싱 실패(_grokparsefailure) 태그가 누적되기 쉽다. 가능하면 애플리케이션에서 JSON 등 구조화 로그를 직접 출력해 Logstash/Filebeat의 파싱 부담을 줄이는 편이 안정적이다.
- Elasticsearch/Logstash 조합은 리소스 사용량(특히 JVM 힙)이 크므로, 로그 볼륨이 매우 크거나 비용에 민감한 환경에서는 Logstash 대신 Fluent Bit, Elasticsearch 대신 OpenSearch나 Grafana Loki(라벨 기반 색인이라 저장 비용이 낮음)로 대체하는 경우가 늘고 있다.
- Prometheus는 기본적으로 단일 노드 로컬 저장이라 장기 보관과 고가용성(HA)에 한계가 있다. 장기 보관이 필요하면 Thanos, Mimir, VictoriaMetrics 같은 원격 저장소(remote storage)를 연동한다.
- 규칙 평가는 Grafana Alerting 또는 Prometheus가 수행하고 Alertmanager는 알림 중복 제거·그룹화·라우팅을 담당한다. 두 경로를 함께 운영하면, 알림 규칙과 라우팅(silencing, grouping, inhibition)을 이원화하면 관리 포인트가 늘어나므로 팀 내에서 하나로 통일하는 것이 유지보수에 유리하다.
- 흔한 장애 패턴: 라벨 카디널리티가 급증해 Prometheus 메모리가 OOM(Out Of Memory)으로 죽거나, Elasticsearch에서 샤드 할당 실패가 발생하는 경우다. yellow는 replica 미할당, red는 primary 미할당이며 용량 부족 외에도 노드 장애·할당 정책이 원인일 수 있다.

### 카디널리티 폭증을 수집 경계에서 막는다

라벨 카디널리티(label cardinality)는 개별 라벨 값의 개수만이 아니라 전체 라벨 조합이 만드는 시계열 수로 평가한다. 사용자·요청·주문 ID나 원본 URL을 메트릭 라벨에 넣지 않고 `/orders/{id}` 같은 제한된 경로 템플릿을 사용한다. 상세 식별자는 로그·트레이스로 연결한다. 수집 뒤 PromQL로 합쳐도 이미 만든 시계열의 저장 비용을 없애지는 못한다.

Prometheus 3.5.0 설정 계약에서 `metric_relabel_configs`는 저장 직전 샘플을 제외할 수 있으며 자동 생성되는 `up`에는 적용하지 않는다. `sample_limit`은 relabel 이후 한 scrape의 샘플 수 제한이고 초과분만 버리는 대신 **해당 scrape 전체를 실패**로 처리한다. 따라서 급증 방어와 동시에 수집 누락을 감시해야 한다. 이 제한은 애플리케이션 내부에서 이미 생성한 계측 객체의 메모리를 회수해 주지도 않는다.

높은 카디널리티 라벨만 `labeldrop`하면 해결된다고 가정하지 않는다. 서로 다른 시계열이 같은 라벨 집합으로 충돌할 수 있으며 이 처리는 합산 연산이 아니다. 원천 계측에서 집계 단위를 고치거나 불필요한 메트릭 전체를 제외하고, 라벨 제거 후에도 시계열 식별이 유일한지 확인한다. Prometheus 3.5.0의 단순 gauge 시험에서는 식별 라벨 제거 뒤 값 하나만 남아도 `up=1`이었다. 수집 성공 지표만으로 모든 샘플의 보존이나 올바른 집계를 보증하지 않는다.

### 수집 실패와 시계열 누락의 경보를 분리한다

Prometheus 3.16.0에서 `up{job="api"} == 0`은 수집 실패를 잡는다. 파일 기반 서비스 디스커버리에서 정상 대상이 제거되면 `up`은 `0`을 거치지 않고 현재 쿼리에서 사라질 수 있다. 수집이 성공해 `up=1`이어도 이전에 있던 업무 메트릭만 누락될 수 있다. 대상과 업무 메트릭의 존재 여부를 각각 확인한다.

일반 샘플은 누락이나 수집 실패로 만료 표식(staleness marker)이 기록되면 즉시 벡터에서 빠진다. 구간 함수는 조회 범위에 남아 있는 이전 샘플을 계속 사용할 수 있다. exporter가 직접 찍은 시각을 `honor_timestamps`로 보존하면, 기본 `track_timestamps_staleness: false`에서는 마지막 값이 룩백(lookback) 범위 안에 있는 동안 즉시 벡터에 남을 수 있다. 기본 룩백은 5분이다. 시각을 보존하면서 누락을 즉시 반영해야 하면 대상 수집 설정에서 `track_timestamps_staleness: true`를 검토한다.

예를 들어 `absent_over_time(http_requests_total{job="api"}[10m])`은 해당 범위에 일치하는 샘플이 하나도 없을 때만 결과를 반환한다. 한 복제본의 메트릭만 사라지는 경우까지 감지하려면 기대하는 대상 집합과 관측된 대상을 비교해야 한다. 트래픽이 있어야 처음 생성되는 메트릭은 무트래픽과 계측 누락을 구별할 수 있도록 초기화된 counter나 별도의 상태 지표를 사용한다. 대시보드에서 누락값을 일괄 0으로 채우면 이 차이가 사라진다.

Grafana 13.3.2의 Grafana 관리형 경보에서 일부 라벨 조합만 사라지면 기본적으로 첫 누락 평가에 직전 상태를 유지하고, 두 번째 연속 누락에서 해당 인스턴스를 `Normal (MissingSeries)`로 종료한다. `MissingSeries`의 해소는 측정값 회복과 구분한다. 모든 시계열이 사라진 경우에는 규칙의 `No Data` 설정이, 쿼리 자체가 실패한 경우에는 `Error` 설정이 적용된다. 개별 대상의 누락을 경보 조건으로 삼으려면 기대하는 라벨 집합을 별도로 정의한다.

### 히스토그램은 버킷을 합산한 뒤 백분위수를 계산한다

서비스 전체의 p99가 필요하면 인스턴스별 p99를 평균 내는 대신 요청 지연 분포를 먼저 합산한다. 클래식 히스토그램(classic histogram)은 `le`가 버킷 상한을 나타내므로 합산할 때 남겨야 한다. 네이티브 히스토그램(native histogram)은 샘플 자체에 버킷이 들어 있어 집계에 `le`가 필요 없다.

```promql
histogram_quantile(0.99, sum by (job, le) (rate(http_request_duration_seconds_bucket[5m])))
histogram_quantile(0.99, sum by (job) (rate(http_request_duration_seconds[5m])))
```

두 표현식은 각각 클래식과 네이티브 데이터를 전제로 한다. Prometheus 3.16.0에서 `scrape_native_histograms`의 기본값은 `false`다. `true`로 바꾸면 별도 프로토콜 순서를 지정하지 않은 대상에서 `PrometheusProto`를 우선 협상한다. 대상이 두 형식을 함께 노출하고 기존 `_bucket` 쿼리를 유지해야 하면 `always_scrape_classic_histograms`도 설정한다. 네이티브 형식만 보내는 대상에는 이 설정으로 기존 버킷이 생기지 않는다. `scrape_protocols`를 따로 지정했다면 대상이 실제로 선택한 응답의 `Content-Type`도 확인한다. 텍스트 응답에 클래식 버킷만 있는 경우 `convert_classic_histograms_to_nhcb`로 해당 버킷 경계를 가진 네이티브 표본을 만들 수 있다. 이 변환으로 원래 버킷 안의 분포 정보가 추가되지는 않는다.

전환 중 같은 시계열의 한 조회 구간에 실수(float) 샘플과 네이티브 히스토그램 샘플이 섞이면 `rate()`가 그 시계열을 결과에서 제외하고 경고를 반환한다. 또한 하나의 `sum` 집계 그룹에 사용자 정의 버킷(NHCB)과 표준 지수 버킷의 네이티브 샘플이 함께 들어오면 그 그룹도 제외될 수 있다. 전환 직후 결과 수가 줄면 수집 프로토콜과 저장된 샘플 형식·버킷 유형, 쿼리 경고를 함께 확인한다.

## 심화 Q&A

### Q. Prometheus의 Pull 방식이 Push 방식보다 갖는 구조적 장점은 무엇인가?
Pull 방식은 Prometheus 서버가 스크랩 대상 목록(서비스 디스커버리 포함)을 직접 관리하므로 대상이 살아있는지 여부(up 메트릭)를 자연스럽게 판단할 수 있고, 수집 주기·타임아웃을 중앙에서 통제할 수 있다. 또한 애플리케이션은 메트릭을 엔드포인트에 노출만 하면 되므로 수집 서버 주소를 알 필요가 없어 결합도가 낮다. 방화벽 문제에는 네트워크 배치·에이전트 remote write 등을 검토한다. Pushgateway는 일반적인 모든 대상의 Push 대체 수단이 아니다.

### Q. Elasticsearch 로그를 시간·크기 기준 인덱스로 나누는 이유는?
로그처럼 시간이 지나면 조회 빈도가 급격히 낮아지는 데이터는 오래된 인덱스를 통째로 삭제하거나 저비용 노드로 옮기는 것이 개별 문서를 삭제하는 것보다 훨씬 효율적이다. 또한 인덱스 단위로 샤드 수를 조정할 수 있어 최근 데이터에는 샤드를 더 배분하고 과거 데이터는 병합(force merge)해 세그먼트 수를 줄이는 식의 최적화가 가능하다. ILM 정책이 바로 이 흐름을 자동화한다.

### Q. Grafana Loki가 Elasticsearch 대비 저장 비용이 낮은 이유는 무엇이며, 어떤 트레이드오프가 있는가?
Loki는 로그 원문 전체를 역색인하지 않고 레이블(label)만 색인한 뒤 로그 본문은 압축된 청크(chunk)로 저장한다. 그래서 색인 크기가 Elasticsearch보다 훨씬 작고 저장 비용이 낮다. 대신 레이블에 없는 임의 텍스트로 전문 검색을 하면 관련된 청크를 순차적으로 스캔(grep과 유사)해야 해서 Elasticsearch만큼 유연한 자유 텍스트 검색 성능은 나오지 않는다. 즉 "저장은 싸게, 검색은 레이블 기반으로 좁혀서"라는 설계 철학의 차이다.

### Q. Prometheus에서 counter 타입 메트릭이 재시작 후 0으로 리셋되면 대시보드에 어떤 왜곡이 생기고, 어떻게 대응하는가?
A. 원시 값의 단순 차분은 리셋 때 음수가 될 수 있지만 rate()/increase()는 감소를 reset으로 처리해 보정한다. 증가율은 rate(), 구간 증가량은 increase()로 표현한다. 여러 인스턴스를 합칠 때는 먼저 각 시계열에 rate()를 적용한 뒤 sum()해야 개별 reset을 식별할 수 있다. 누적값 자체의 확인이 목적이면 counter 원시 값을 표시해도 된다.

### Q. 로그(ELK)와 메트릭(Prometheus)을 동시에 갖췄는데도 장애 원인 파악이 느리다면 무엇을 점검해야 하는가?
가장 흔한 원인은 두 시스템 간 상관관계 식별자(trace ID, 요청 ID)가 공유되지 않아 "메트릭에서 이상 구간을 확인 → 그 시간대 로그를 텍스트로 다시 검색"하는 수작업이 필요하기 때문이다. Grafana에서 메트릭 그래프의 특정 지점을 클릭하면 해당 시간대의 관련 로그로 바로 이동하는 explore 연동, 또는 애플리케이션 로그에 trace ID를 남기고 Grafana Tempo/Jaeger와 연계하는 구조를 갖추면 조사 시간이 크게 줄어든다.

### Q. Logstash 대신 Filebeat만으로 파이프라인을 구성할 수 있는가? 어떤 경우에 Logstash가 필요한가?
Filebeat도 자체 필터(ingest node processor 연계 등)로 간단한 파싱은 가능하지만, 복잡한 grok 파싱, 다중 소스 조건 분기, 외부 조회(lookup) 등 무거운 변환 로직이 필요하면 Logstash의 필터 파이프라인이 유리하다. 단순히 로그를 있는 그대로(혹은 애플리케이션이 이미 JSON으로 구조화해 출력) 전달만 하면 되는 경우에는 Filebeat가 Elasticsearch ingest pipeline과 직접 연동해 Logstash 없이 구성하는 것도 충분히 가능하며, 이는 인프라 구성 요소를 줄여 운영 부담을 낮추는 선택이 된다.

## 관련 개념
- [[관측 가능성 3요소]]
- [[분산 트레이싱]]
- [[SLI SLO와 에러 버짓]]

## 참고 자료

- [Prometheus v3.5.0 Query functions](https://github.com/prometheus/prometheus/blob/v3.5.0/docs/querying/functions.md) — `rate`·`increase`의 리셋 보정과 집계 순서, `absent_over_time`의 부재 조건, `histogram_quantile`의 클래식·네이티브 집계와 혼합 샘플 처리.
- [Prometheus Jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/) — 대상별 `up`의 수집 성공·실패 의미.
- [Grafana Stale alert instances](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/stale-alert-instances/) — 13.3의 일부 시계열 누락과 `MissingSeries` 해소 기준.
- [Grafana No Data and Error states](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/) — 13.3의 경보 규칙 전체 누락과 데이터 소스 오류 처리.
- [Prometheus Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness) — 3.16.0의 만료 표식과 기본 룩백, exporter 자체 시각의 예외.
- [Prometheus Instrumentation](https://prometheus.io/docs/practices/instrumentation/#avoid-missing-metrics) — 알려진 계측 시계열의 기본값 초기화.
- [Prometheus Pushgateway](https://prometheus.io/docs/practices/pushing/) — service-level batch와 stale series 삭제.
- [Elasticsearch Data streams](https://www.elastic.co/docs/manage-data/data-store/data-streams) — append-only 로그·rollover.
- [Grafana Loki Overview](https://grafana.com/docs/loki/latest/get-started/overview/) — label index·chunk 저장.
- [Prometheus naming 지침](https://prometheus.io/docs/practices/naming/#labels) — 라벨 조합별 시계열과 무제한 ID 라벨의 위험.
- [Prometheus v3.5.0 고정 configuration 문서](https://raw.githubusercontent.com/prometheus/prometheus/v3.5.0/docs/configuration/configuration.md) — Prometheus 3.5.0의 metric_relabel_configs·sample_limit·labeldrop 제약.
- [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) — 3.16.0의 명시적 샘플 시각 처리, 네이티브 히스토그램 수집·프로토콜 협상·클래식 버킷 병행과 NHCB 변환.
- [Prometheus Native Histograms](https://prometheus.io/docs/specs/native_histograms/) — 표준 지수 버킷과 NHCB의 집계 호환성.
- [Prometheus v3.5.0 공식 배포](https://github.com/prometheus/prometheus/releases/tag/v3.5.0) — Prometheus 3.5.0 배포본; 수집 동작의 적용 버전.
- [v3.5.0 scrape 소스](https://raw.githubusercontent.com/prometheus/prometheus/v3.5.0/scrape/scrape.go) — Prometheus 3.5.0의 중복 timestamp 샘플 오류 처리; labeldrop을 합산으로 해석하지 않는 근거.
