---
created: <% tp.file.creation_date("YYYY-MM-DD") %>
tags:
  - resource
---
# Promtail 지원 종료와 Grafana Alloy 마이그레이션

---

## 📄 본문

### 1. Promtail이란?

Promtail은 Grafana Labs에서 개발한 로그 수집 에이전트(Log Collector)로, 애플리케이션이나 시스템에서 발생하는 로그를 수집하고 Loki로 전송하는 역할을 수행한다.

일반적으로 Spring Boot 애플리케이션에서 Logback을 통해 로그 파일을 생성하면 Promtail이 해당 파일을 지속적으로 감시하고, 새롭게 추가되는 로그를 Loki로 전송한다.

```
Spring Boot
    ↓
Logback
    ↓
Log File
    ↓
Promtail
    ↓
Loki
    ↓
Grafana
```

Promtail의 주요 기능은 다음과 같다.

- 로그 파일 탐색 및 실시간 수집
    
- 로그 파싱 및 필터링
    
- 로그 라벨(Label) 설정
    
- 로그 파일의 읽기 위치(Position) 관리
    
- Loki로 로그 전송
    

Promtail은 로그를 직접 저장하거나 시각화하지 않는다. 로그 수집과 전송만 담당하며, 저장 및 검색은 Loki, 시각화는 Grafana가 담당한다.

### 2. Promtail 지원 종료(EOL)

Grafana Labs는 Promtail의 기능과 코드를 Grafana Alloy로 통합하면서 Promtail의 지원 종료를 결정하였다.

|날짜|내용|
|---|---|
|2025.02.13|LTS(Long-Term Support) 단계 진입|
|2026.03.02|EOL(End of Life), 공식 지원 종료|
|EOL 이후|신규 기능, 보안 업데이트 및 버그 수정 지원 종료|

2026년 3월 2일 이후에도 기존 Promtail 이미지와 프로그램을 실행할 수는 있다.

하지만 신규 취약점이 발견되거나 운영 환경의 변화로 호환성 문제가 발생하더라도 공식적인 수정 및 지원을 기대할 수 없다.

따라서 신규 프로젝트에서는 Promtail을 사용하는 것을 지양하고, 기존 프로젝트에서도 Grafana Alloy 또는 다른 지원 중인 로그 수집 에이전트로 마이그레이션하는 것이 권장된다.

### 3. Promtail의 지원이 종료된 이유

Promtail 자체의 기술적 결함 때문에 서비스가 종료된 것은 아니다.

핵심적인 이유는 Grafana Labs가 개별 관측 데이터 수집 도구를 하나의 통합된 Observability Collector로 통합하는 전략을 선택했기 때문이다.

기존에는 관측 데이터의 종류에 따라 여러 수집 도구를 사용해야 했다.

```
Application
    ├── Promtail → 로그 수집
    ├── Prometheus → 메트릭 수집
    └── OpenTelemetry Collector → 트레이싱 등 수집
```

이러한 구조에서는 수집 대상이 증가할수록 관리해야 하는 프로그램과 설정 파일이 증가할 수 있다.

- 각 수집 도구의 버전을 별도로 관리해야 한다.
    
- 설정 방식과 배포 방식이 서로 다를 수 있다.
    
- 각각의 프로세스 또는 컨테이너를 운영해야 한다.
    
- 수집 도구별 장애 및 리소스를 관리해야 한다.
    
- 여러 종류의 관측 데이터를 통합적으로 처리하기 어렵다.
    

Grafana Labs는 이러한 운영 복잡성을 줄이고, 여러 종류의 관측 데이터를 하나의 에이전트에서 처리할 수 있도록 Grafana Alloy에 개발 역량을 집중하였다.

```
Application
    ↓
Grafana Alloy
    ├── Logs → Loki
    ├── Metrics → Prometheus / Mimir
    ├── Traces → Tempo
    └── Profiles → Pyroscope
```

즉, Promtail의 로그 수집 기능을 제거한 것이 아니라 Alloy라는 더 확장된 수집 플랫폼으로 통합한 것이다.

### 4. Grafana Alloy란?

Grafana Alloy는 Grafana Labs에서 제공하는 오픈소스 통합 관측 데이터 수집 에이전트이다.

OpenTelemetry Collector를 기반으로 하는 배포판이며, Prometheus 및 Grafana 생태계와 연동할 수 있는 다양한 데이터 수집 및 처리 기능을 제공한다.

Alloy는 다음과 같은 관측 데이터를 처리할 수 있다.

|관측 데이터|설명|대표 저장소|
|---|---|---|
|Logs|애플리케이션 및 시스템 로그|Loki|
|Metrics|CPU, 메모리, 요청 수, 응답 시간 등의 수치 데이터|Prometheus, Mimir|
|Traces|분산 시스템의 요청 처리 흐름|Tempo, Jaeger|
|Profiles|CPU 사용, 메모리 할당 등 코드 실행 특성|Pyroscope|

Alloy는 데이터를 직접 장기간 저장하는 데이터베이스가 아니다.

관측 데이터를 수집하고, 가공하고, 적절한 외부 저장소로 전달하는 Collector 역할을 수행한다.

### 5. Promtail과 Grafana Alloy 비교

|비교 항목|Promtail|Grafana Alloy|
|---|---|---|
|주요 목적|로그 수집|통합 관측 데이터 수집|
|로그 수집|지원|지원|
|메트릭 수집|제한적|지원|
|분산 트레이싱 수집|주 용도가 아님|지원|
|프로파일링 데이터 수집|미지원|지원|
|OpenTelemetry 데이터 처리|범용 수집 미지원|지원|
|Loki 연동|지원|지원|
|설정 방식|YAML|컴포넌트 기반 Alloy 설정|
|데이터 처리 파이프라인|로그 중심|다양한 관측 데이터 지원|
|공식 유지보수|종료|지원 중|
|신규 프로젝트 도입|비권장|권장|

### 6. Grafana Alloy의 장점

#### 공식 유지보수 및 보안 업데이트

Promtail의 지원이 종료되었으므로 운영 환경에서 지속적으로 사용하는 것은 유지보수 측면에서 위험하다.

Alloy를 사용하면 신규 기능, 버그 수정, 보안 업데이트 및 호환성 개선을 지속적으로 제공받을 수 있다.

#### 통합 데이터 수집

Alloy는 로그뿐만 아니라 메트릭, 트레이싱, 프로파일링 데이터를 수집할 수 있다.

현재 프로젝트에서 로그 수집 용도로만 사용하더라도 향후 분산 트레이싱이나 서버 메트릭 수집이 필요한 경우 별도의 수집 에이전트를 추가하지 않고 Alloy의 기능을 확장할 수 있다.

#### OpenTelemetry 지원

OpenTelemetry는 다양한 애플리케이션의 로그, 메트릭, 트레이싱 데이터를 표준화된 방식으로 수집하고 전달하기 위한 오픈소스 프로젝트이다.

Alloy는 OTLP(OpenTelemetry Protocol)를 지원하므로 특정 모니터링 도구에 대한 의존성을 줄이고 다른 관측 시스템과의 연동을 확장할 수 있다.

#### 컴포넌트 기반 파이프라인

Alloy는 기능별 컴포넌트를 정의하고, 컴포넌트 간 데이터를 전달하는 방식으로 동작한다.

```
로그 파일 탐색
    ↓
로그 읽기
    ↓
로그 파싱 및 가공
    ↓
로그 전송
```

각 단계의 책임이 분리되어 있으므로 필요한 기능만 구성하거나 중간에 새로운 처리 단계를 추가할 수 있다.

#### 운영 복잡성 감소

여러 관측 데이터 수집 도구를 Alloy로 통합하면 관리해야 할 프로세스, 컨테이너, 설정 파일을 줄일 수 있다.

다만 Alloy가 Promtail보다 무조건 CPU나 메모리를 적게 사용하는 것은 아니다.

실제 리소스 사용량은 활성화한 컴포넌트, 로그 발생량, 수집 주기 및 데이터 처리 방식에 따라 달라지므로 별도의 성능 측정이 필요하다.

#### 수평 확장 대응

애플리케이션 서버가 여러 대로 증가하더라도 각 서버에 Alloy를 배치하여 중앙 모니터링 서버로 로그를 전송할 수 있다.

```
flowchart LR
    subgraph SERVER1["Application Server 1"]
        A1[Spring Boot] --> B1[Alloy]
    end

    subgraph SERVER2["Application Server 2"]
        A2[Spring Boot] --> B2[Alloy]
    end

    subgraph SERVER3["Application Server 3"]
        A3[Spring Boot] --> B3[Alloy]
    end

    subgraph MONITORING["Monitoring Server"]
        L[Loki]
        G[Grafana]
        G -->|Query| L
    end

    B1 --> L
    B2 --> L
    B3 --> L
```

개별 서버에 직접 접속하지 않아도 중앙 Grafana에서 여러 서버의 로그를 통합 조회할 수 있다.

### 7. Grafana Alloy의 단점 및 고려사항

- Promtail과 설정 문법이 달라 학습이 필요하다.
    
- 다양한 기능을 제공하는 만큼 복잡한 파이프라인에서는 설정 난도가 증가할 수 있다.
    
- 기존 Promtail의 설정이 완벽하게 자동 변환된다는 보장이 없다.
    
- 기존 로그 라벨, 파싱 방식, 대시보드 및 알림 설정을 검증해야 한다.
    
- 불필요한 수집 기능을 활성화하면 서버의 리소스 사용량이 증가할 수 있다.
    

따라서 마이그레이션 초기에는 기존 Promtail의 로그 수집 기능만 Alloy로 대체하고, 이후 필요한 기능을 점진적으로 확장하는 것이 좋다.

### 8. Grafana Alloy의 주요 컴포넌트

|컴포넌트|역할|
|---|---|
|`local.file_match`|수집 대상 파일 탐색|
|`loki.source.file`|파일 기반 로그 수집|
|`loki.source.docker`|Docker 컨테이너 로그 수집|
|`loki.process`|로그 파싱, 필터링 및 가공|
|`loki.relabel`|로그 라벨 변경|
|`loki.write`|Loki로 로그 전송|
|`prometheus.scrape`|Prometheus 형식의 메트릭 수집|
|`prometheus.remote_write`|외부 메트릭 저장소로 전송|
|`otelcol.receiver.otlp`|OTLP 데이터 수신|

기존 Promtail을 대체하기 위해서는 우선 다음 컴포넌트를 이해하면 된다.

```
flowchart LR
    A[Log File]
    B[local.file_match]
    C[loki.source.file]
    D[loki.process]
    E[loki.write]
    F[Loki]

    A --> B --> C --> D --> E --> F
```

`loki.process`는 로그 가공이 필요한 경우에만 추가하면 된다.

최신 Alloy에서는 `loki.source.file` 내부의 `file_match` 블록을 사용하여 별도의 `local.file_match` 컴포넌트 없이 파일을 탐색할 수도 있다.

### 9. Promtail에서 Alloy로 마이그레이션하는 방법

Grafana Alloy는 기존 Promtail 설정 파일을 Alloy 설정 파일로 자동 변환하는 CLI 기능을 제공한다.

#### 9-1. 기존 Promtail 설정 확인

기존 `promtail.yml`에 정의된 다음 항목을 확인한다.

- 로그 수집 경로
    
- Loki 서버 주소
    
- 로그 라벨
    
- 로그 파싱 및 필터링 규칙
    
- 멀티라인 로그 처리 규칙
    
- Positions 파일 경로
    
- 환경 변수 및 실행 옵션
    

다음은 파일 기반 로그 수집을 위한 Promtail 설정 예시이다.

```
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: carumuch
    static_configs:
      - targets:
          - localhost
        labels:
          job: carumuch
          __path__: /var/log/app/*.log
```

#### 9-2. Alloy 설정 파일 자동 변환

Alloy CLI가 설치되어 있다면 다음 명령어를 사용할 수 있다.

```
alloy convert \
  --source-format=promtail \
  --output=config.alloy \
  promtail.yml
```

Docker 환경에서도 변환할 수 있다.

프로젝트 루트 디렉터리에서 다음 명령어를 실행한다.

```
docker run --rm \
  -v "$PWD/infrastructure:/config" \
  grafana/alloy:latest \
  convert \
  --source-format=promtail \
  --output=/config/config.alloy \
  /config/promtail.yml
```

변환 결과에 경고나 오류가 발생할 경우 진단 보고서를 생성할 수 있다.

```
alloy convert \
  --source-format=promtail \
  --report=migration-report.txt \
  --output=config.alloy \
  promtail.yml
```

자동 변환은 기존 설정을 기반으로 작업 시간을 단축하기 위한 기능이며, 실제 동작의 완전한 일치까지 보장하지는 않는다.

변환된 설정을 직접 검토하고 검증해야 한다.

#### 9-3. Grafana Alloy 설정 파일 작성

`infrastructure/config.alloy`

```
local.file_match "carumuch" {
  path_targets = [{
    "__path__" = "/var/log/app/*.log",
    "job"      = "carumuch",
  }]
}

loki.source.file "carumuch" {
  targets    = local.file_match.carumuch.targets
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = sys.env("LOKI_URL")
  }
}
```

각 컴포넌트의 동작은 다음과 같다.

**local.file_match**

`/var/log/app/` 디렉터리에서 `.log` 확장자를 가진 파일을 탐색한다.

**loki.source.file**

탐색된 파일을 읽고 새롭게 추가되는 로그를 다음 컴포넌트로 전달한다.

**loki.write**

수집된 로그를 지정된 Loki 서버로 전송한다.

**sys.env**

환경 변수를 읽는 Alloy 내장 함수이다. 로컬 환경과 운영 환경의 Loki 주소를 분리하기 위해 사용한다.

### 10. Docker Compose 구성

애플리케이션 서버와 모니터링 서버의 분리 배포를 고려하여 Alloy를 독립적인 Docker Compose 파일로 관리한다.

#### 10-1. Collector Compose 작성

`infrastructure/docker-compose-collector.yml`

```
services:
  alloy:
    image: grafana/alloy:${ALLOY_VERSION:-latest}
    container_name: carumuch-alloy
    restart: unless-stopped

    command:
      - run
      - --server.http.listen-addr=0.0.0.0:12345
      - --storage.path=/var/lib/alloy/data
      - /etc/alloy/config.alloy

    environment:
      LOKI_URL: ${LOKI_URL:-http://loki:3100/loki/api/v1/push}

    volumes:
      - ./config.alloy:/etc/alloy/config.alloy:ro
      - ../log:/var/log/app:ro
      - alloy-data:/var/lib/alloy/data

    ports:
      - "127.0.0.1:12345:12345"

volumes:
  alloy-data:
```

주요 설정은 다음과 같다.

|설정|설명|
|---|---|
|`--storage.path`|Alloy 컴포넌트의 상태 저장 경로|
|`LOKI_URL`|Loki 로그 전송 API 주소|
|`config.alloy:ro`|Alloy 설정 파일 읽기 전용 마운트|
|`../log:/var/log/app:ro`|애플리케이션 로그 읽기 전용 마운트|
|`alloy-data`|로그 읽기 위치 등의 상태 영속화|
|`12345`|Alloy 상태 확인 및 디버깅 UI|
|`restart: unless-stopped`|비정상 종료 및 Docker 재시작에 대한 재실행 정책|

Alloy는 로그 파일을 수정할 필요가 없으므로 로그 디렉터리는 읽기 전용으로 마운트한다.

운영 환경에서는 이미지 태그를 `latest`로 사용하지 않고 검증된 특정 버전으로 고정하는 것이 좋다.

#### 10-2. Monitoring Compose 변경

기존 `docker-compose-monitoring.yml`에서 Promtail 서비스를 제거한다.

```
services:
  grafana:
    image: grafana/grafana:12.3
    container_name: carumuch-grafana
    volumes:
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
      - loki

  prometheus:
    image: prom/prometheus:v3.7.3
    container_name: carumuch-prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  loki:
    image: grafana/loki:3.5.8
    container_name: carumuch-loki
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "3100:3100"

volumes:
  grafana-data:
```

기존 Grafana, Prometheus, Loki의 역할과 구성은 유지하고 로그 수집 에이전트만 분리한다.

위 설정은 기존 구성을 유지한 예시이며, 실제 운영 환경에서는 Loki와 Prometheus의 데이터 영속화, 접근 제어 및 보안 설정을 별도로 구성해야 한다.

#### 10-3. Spring Boot Docker Compose 설정 변경

`application.yml`

```
spring:
  docker:
    compose:
      start:
        skip: never
      file:
        - infrastructure/docker-compose-db.yml
        - infrastructure/docker-compose-ai.yml
        - infrastructure/docker-compose-monitoring.yml
        - infrastructure/docker-compose-collector.yml
```

로컬 개발 환경에서는 Spring Boot 실행 시 필요한 인프라를 함께 시작하도록 구성한다.

`start.skip: never`는 일부 컨테이너가 이미 실행 중이더라도 Docker Compose 시작 명령을 수행하도록 하는 설정이다.

실제 운영 환경에서는 Spring Boot가 모든 인프라의 실행 및 종료를 관리하지 않도록 Docker Compose 자동 연동을 비활성화하고, 서버별 배포 과정에서 필요한 인프라를 독립적으로 실행하는 것이 적절하다.

```
spring:
  docker:
    compose:
      enabled: false
```

### 11. 로컬 및 운영 환경의 Loki 연결 방식

#### 로컬 개발 환경

로컬에서는 Monitoring과 Collector Compose를 동일한 Compose 프로젝트 및 네트워크에서 실행한다.

```
Spring Boot
    ↓
Log File
    ↓
Alloy
    ↓
Loki (Docker 내부 네트워크)
```

Loki 주소는 Docker Compose 서비스 이름을 사용할 수 있다.

```
LOKI_URL=http://loki:3100/loki/api/v1/push
```

#### 운영 환경

운영 환경에서 애플리케이션 서버와 모니터링 서버를 별도의 EC2 인스턴스로 구성할 경우 Alloy는 애플리케이션 서버에 배치한다.

```
flowchart LR
    subgraph MAIN["Application EC2"]
        S[Spring Boot]
        R[RabbitMQ]
        F[Log File]
        A[Grafana Alloy]

        S --> R
        S --> F --> A
    end

    subgraph MONITORING["Monitoring EC2"]
        P[Prometheus]
        L[Loki]
        G[Grafana]

        G --> P
        G --> L
    end

    A -->|Push Logs| L
    P -->|Pull Metrics| S
```

Alloy가 애플리케이션 서버에 배치되는 이유는 해당 서버의 로컬 로그 파일을 직접 읽어야 하기 때문이다.

Prometheus는 네트워크를 통해 Spring Boot의 `/actuator/prometheus` 엔드포인트에 접근하므로 별도의 모니터링 서버에 존재해도 된다.

서로 다른 EC2 인스턴스에서는 Docker Compose 서비스 이름만으로 상대 서버에 접근할 수 없으므로 모니터링 서버의 Private IP 또는 내부 DNS를 사용해야 한다.

```
LOKI_URL=http://monitoring.internal:3100/loki/api/v1/push
```

여기서 `monitoring.internal`은 실제 내부 DNS로 대체해야 하는 예시 주소이다.

운영 환경에서는 다음 사항을 고려한다.

- Loki의 3100 포트를 인터넷에 직접 노출하지 않는다.
    
- 애플리케이션 서버에서 모니터링 서버로 접근할 수 있도록 Security Group을 설정한다.
    
- Prometheus에서 Spring Boot Actuator에 접근할 수 있도록 네트워크를 설정한다.
    
- Grafana에는 인증 및 접근 제어를 적용한다.
    
- 필요에 따라 TLS 및 인증 프록시를 구성한다.
    
- 서로 다른 서버의 Compose 서비스에는 `depends_on`을 사용하지 않는다.
    

### 12. 로그 수집 위치(Position)의 영속화

로그 수집 에이전트는 로그 파일의 어느 위치까지 읽었는지 기록한다.

예를 들어 1,000개의 로그 중 800번째 로그까지 읽은 상태에서 Alloy가 재시작되었다면, 기존 읽기 위치를 활용하여 이후 로그부터 수집을 재개할 수 있다.

이를 위해 Alloy의 상태 저장 경로를 Docker Volume으로 관리한다.

```
volumes:
  - alloy-data:/var/lib/alloy/data
```

```
command:
  - run
  - --storage.path=/var/lib/alloy/data
  - /etc/alloy/config.alloy
```

Positions 데이터가 유실되면 기존 로그를 다시 읽어 중복 전송하거나, 설정에 따라 일부 로그를 읽지 못하는 문제가 발생할 수 있다.

Promtail에서 Alloy로 최초 전환할 때도 기존 읽기 위치가 자동으로 유지된다고 가정해서는 안 된다.

- 기존 Promtail Positions 파일 백업
    
- Positions 파일 형식 및 이관 가능 여부 확인
    
- 기존 로그 재수집에 따른 중복 발생 여부 확인
    
- 마이그레이션 전후 로그 누락 여부 확인
    
- Alloy 재시작 이후 수집 위치 유지 확인
    

또한 Positions 데이터는 파일을 읽은 위치를 기록하는 것이므로 Loki에 모든 로그가 성공적으로 저장되었음을 보장하지 않는다.

네트워크 장애나 Loki 장애에 대한 로그 전송 내구성이 중요하다면 재시도 정책, 버퍼링, 지원되는 버전의 WAL(Write-Ahead Log) 기능 등을 추가로 검토해야 한다.

### 13. 마이그레이션 검증 방법

#### 13-1. Docker Compose 설정 검증

프로젝트 루트에서 다음 명령어를 실행한다.

```
docker compose \
  -f infrastructure/docker-compose-monitoring.yml \
  -f infrastructure/docker-compose-collector.yml \
  config
```

Compose 파일의 문법, 환경 변수 및 서비스 구성을 확인한다.

#### 13-2. Alloy 설정 검증

```
docker run --rm \
  -v "$PWD/infrastructure:/config:ro" \
  -e LOKI_URL=http://loki:3100/loki/api/v1/push \
  grafana/alloy:latest \
  validate /config/config.alloy
```

#### 13-3. 컨테이너 실행

```
docker compose \
  -f infrastructure/docker-compose-monitoring.yml \
  -f infrastructure/docker-compose-collector.yml \
  up -d
```

#### 13-4. Alloy 실행 로그 확인

```
docker logs -f carumuch-alloy
```

로그 파일에 정상적으로 접근하고 있는지, Loki 전송 과정에서 오류가 발생하지 않는지 확인한다.

#### 13-5. Alloy 관리 UI 확인

```
http://localhost:12345
```

Alloy의 관리 UI를 통해 다음 항목을 확인할 수 있다.

- 컴포넌트 실행 상태
    
- 컴포넌트 간 데이터 전달 관계
    
- 설정 오류
    
- 로그 수집 대상
    
- 컴포넌트별 디버깅 정보
    

#### 13-6. Grafana 로그 조회

Grafana의 Explore 메뉴에서 Loki 데이터 소스를 선택하고 다음 LogQL을 실행한다.

```
{job="carumuch"}
```

ERROR 로그만 검색하려면 다음과 같이 실행한다.

```
{job="carumuch"} |= "ERROR"
```

Spring Boot에서 테스트 로그를 발생시킨 후 해당 로그가 Grafana에서 정상적으로 조회되는지 확인한다.

#### 13-7. 재시작 검증

```
docker restart carumuch-alloy
```

Alloy 재시작 이후에도 로그가 정상적으로 수집되며, 기존 로그 전체를 불필요하게 다시 수집하지 않는지 확인한다.

#### 13-8. 최종 검증 체크리스트

- Alloy 설정 파일 문법 검증
    
- Spring Boot 로그 파일 접근 확인
    
- Loki 로그 전송 확인
    
- 기존 로그 라벨 및 파싱 방식 유지 확인
    
- Java Exception Stack Trace의 멀티라인 처리 확인
    
- Grafana 기존 대시보드 정상 동작 확인
    
- Alloy 재시작 이후 로그 수집 연속성 확인
    
- 로그 중복 및 누락 여부 확인
    
- Loki 연결 장애 발생 시 동작 확인
    
- 기존 Prometheus 메트릭 수집 정상 동작 확인
    
- 기존 Promtail 컨테이너 및 설정 파일 제거
    

동일한 로그를 Promtail과 Alloy가 동시에 운영 Loki로 전송하면 중복 수집이 발생할 수 있으므로, 병행 검증이 필요한 경우 테스트 환경이나 별도 라벨 및 전송 대상을 사용한다.

### 14. 카우머치 프로젝트 적용 방향

카우머치 프로젝트에서는 Promtail의 로그 수집 기능을 Alloy로 대체하고, 운영 환경에서의 서버 분리 배포를 고려하여 Docker Compose 구성을 개선한다.

변경 전:

```
infrastructure/
├── docker-compose-db.yml
├── docker-compose-ai.yml
├── docker-compose-monitoring.yml
├── prometheus.yml
└── promtail.yml
```

변경 후:

```
infrastructure/
├── docker-compose-db.yml
├── docker-compose-ai.yml
├── docker-compose-monitoring.yml
├── docker-compose-collector.yml
├── prometheus.yml
└── config.alloy
```

각 기술의 배포 위치는 다음과 같이 구성한다.

|기술|배포 위치|
|---|---|
|Spring Boot|애플리케이션 서버|
|RabbitMQ|애플리케이션 서버|
|Grafana Alloy|애플리케이션 서버|
|Grafana|모니터링 서버|
|Prometheus|모니터링 서버|
|Loki|모니터링 서버|

이번 마이그레이션에서는 기존 Promtail의 로그 수집 기능을 Alloy로 대체하는 것에 집중한다.

기존 Prometheus의 메트릭 수집 구조는 유지하고, 향후 분산 트레이싱이나 추가적인 서버 모니터링이 필요할 경우 Alloy의 기능을 확장한다.

### 15. 마이그레이션을 통한 기대 효과

- 지원이 종료된 기술에 대한 의존성 제거
    
- 지속적인 보안 업데이트 및 유지보수 가능
    
- 애플리케이션과 모니터링 인프라의 배포 환경 분리
    
- 애플리케이션 수평 확장에 대응하는 중앙 집중식 로그 수집 구조 마련
    
- OpenTelemetry 기반 관측 데이터 수집 확장 가능
    
- 향후 분산 트레이싱 및 프로파일링 도입 기반 마련
    

단순히 Promtail을 새로운 기술로 교체하는 것이 아니라, 기술의 수명 주기와 운영 안정성, 배포 환경 및 향후 확장성을 고려하여 관측 데이터 수집 아키텍처를 개선하는 작업이라는 점에 의의가 있다.

---

## ✏️ 메모

- Promtail은 2026년 3월 2일 공식 지원이 종료되었다.
    
- Promtail의 기능과 코드는 Grafana Alloy로 통합되었다.
    
- EOL은 프로그램의 실행이 불가능해진다는 의미가 아니라 공식 유지보수가 종료되었다는 의미이다.
    
- Alloy는 Promtail의 대체재이면서 통합 Observability Collector이다.
    
- Alloy를 도입하더라도 기존 Grafana, Loki, Prometheus를 제거할 필요는 없다.
    
- Alloy는 로그 수집 대상 서버에 배치하고, Loki는 중앙 모니터링 서버에 배치하는 구조를 사용할 수 있다.
    
- Docker Compose의 `version` 속성은 최신 Docker Compose에서 필수가 아니므로 제거할 수 있다.
    
- `traceId`, `requestId`, `userId`처럼 값의 종류가 많은 데이터를 Loki 인덱스 라벨로 설정하면 높은 카디널리티 문제가 발생할 수 있으므로 주의한다.
    
- 운영 환경에서는 Docker 이미지 버전을 고정한다.
    
- 새로운 기술을 도입할 때는 단순히 최신 기술인지 여부뿐만 아니라 LTS, EOL, 보안 업데이트, 생태계의 발전 방향을 함께 고려해야 한다.
    
- 본 문서의 `config.alloy`는 기본 파일 로그 수집 예시이다. 실제 마이그레이션 시 기존 `promtail.yml` 및 Logback 설정을 기준으로 파싱, 라벨, 로그 경로, 멀티라인 처리 규칙을 이관해야 한다.
    

## 📚 참고 및 링크

- [[]]

---

## 🔗 관련 노트

- [[../02 MOCs/Infra|Infra]]