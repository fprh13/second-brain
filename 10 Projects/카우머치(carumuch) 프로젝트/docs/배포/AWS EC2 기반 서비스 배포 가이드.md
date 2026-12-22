# AWS EC2 기반 서비스 배포 가이드

---

## 📄 본문

### 1. 배포 목적 및 완료 기준

카우머치 리팩토링 이후 구현한 백엔드가 로컬 환경뿐만 아니라 실제 AWS 환경에서도 정상적으로 동작하는지 검증하기 위해 배포를 진행했다.

- Docker Compose 기반으로 애플리케이션과 의존 서비스를 4대의 EC2에 분산 배포한다.
- GitHub Actions를 이용해 애플리케이션의 이미지 빌드 및 자동 배포를 검증한다.
- OIDC 기반 AWS 인증과 배포 시점의 임시 SSH 접근 제어를 적용한다.
- Prometheus, Grafana, Loki, Alloy를 통해 메트릭과 애플리케이션 로그를 관측한다.
- Postman 및 RabbitMQ를 통해 기능과 비동기 메시지 처리 흐름을 확인한다.
- 대량의 더미 데이터를 적재하고 k6 부하 테스트를 통해 배포 환경의 성능 기준선을 확보한다.

2026년 12월 19~20일에 위 작업을 진행했으며, 검증 완료 후 EC2 등 AWS 자원을 종료했다. 이 문서는 당시의 시행착오를 반영한 **재배포용 실행 가이드**이다. 반복적인 설치 과정을 공통화하고, 배포 중 수정한 설정은 최종 형태로 정리했다. 인프라 구성 및 기술 선택 이유는 별도의 관련 노트에서 다룬다.

### 2. 전체 배포 환경

| 인스턴스 | 구성 서비스 | 인스턴스 유형 | RAM | 루트 EBS |
|---|---|---|---:|---:|
| carumuch-main | Spring Boot, Nginx, RabbitMQ, Alloy | t3.small | 2 GiB | 20 GiB |
| carumuch-db | MySQL, Redis | t3.small | 2 GiB | 20 GiB |
| carumuch-ai-worker | Spring Boot Mock AI Worker | t3.micro | 1 GiB | 15 GiB |
| carumuch-monitoring | Prometheus, Grafana, Loki | t3.small | 2 GiB | 20 GiB |

- AWS 서울 리전(ap-northeast-2), Ubuntu Server 24.04 LTS, x86_64 환경을 사용한다.
- 각 인스턴스에는 Docker Engine 및 Docker Compose와 2 GiB Swap을 구성한다.
- 서버 간 통신은 동일 VPC의 프라이빗 IPv4를 사용한다.
- 도메인 및 HTTPS는 구성하지 않았으며, 실제 AI 모델과 S3 기능은 배포 검증 대상에서 제외했다. AI 처리는 Mock Worker를 사용했다.
- 조회용 테스트 데이터 및 테스트 전용 계정만 사용한다. 외부 HTTP 접근은 내 공인 IP로 제한한다.

```mermaid
flowchart LR
    Client["Mac · Postman · k6"] -->|HTTP 80| Nginx
    subgraph Main["Main EC2"]
        Nginx["Nginx"] --> App["Spring Boot :8080"]
        App --> MQ["RabbitMQ"]
        App --> Logs["공유 로그 볼륨"]
        Logs --> Alloy["Alloy"]
    end
    subgraph Data["Data EC2"]
        MySQL["MySQL :3306"]
        Redis["Redis :6379"]
    end
    subgraph AI["AI Worker EC2"]
        Worker["Mock AI Worker"]
    end
    subgraph Mon["Monitoring EC2"]
        Prom["Prometheus"]
        Loki["Loki :3100"]
        Grafana["Grafana :3000"]
        Grafana --> Prom
        Grafana --> Loki
    end
    App --> MySQL
    App --> Redis
    Worker <-->|AMQP 5672| MQ
    Prom -->|8080| Nginx
    Prom -->|15692| MQ
    Alloy -->|로그 Push| Loki
    Actions["GitHub Actions"] -->|이미지 Push| Hub["Docker Hub"]
    Actions -->|OIDC · 임시 SSH 허용| Main
    Hub -->|이미지 Pull| App
```

**배포 설정 파일 위치**

저장소: [carumuch/carumuch-backend](https://github.com/carumuch/carumuch-backend), 배포 대상 브랜치: `develop`.

```text
infrastructure/
├── deploy/
│   ├── app/
│   │   ├── compose.yaml
│   │   ├── nginx.conf
│   │   └── config.alloy
│   ├── data/compose.yaml
│   ├── ai-worker/compose.yaml
│   └── monitoring/
│       ├── compose.yaml
│       ├── prometheus.yml
│       └── loki.yml
├── grafana/
│   ├── dashboards/service.json
│   └── provisioning/
│       ├── datasources/carumuch.yml
│       └── dashboards/carumuch.yml
└── local/
    └── docker-compose-*.yml
```

각 서버는 동일한 저장소를 Clone하되 자신의 역할에 해당하는 `infrastructure/deploy/<역할>` 디렉토리만 실행한다. 로컬 개발용 Compose는 배포 서버에서 실행하지 않는다.

### 3. EC2 인스턴스 생성

AWS 콘솔 → EC2 → 인스턴스 → 인스턴스 시작에서 위 표에 따라 4대를 생성한다. 아래는 당시 사용한 생성 기준이며, AMI와 계정 정책에 따라 화면 항목이 다를 수 있다.

| 설정 영역 | 설정 항목 | 입력값 |
|---|---|---|
| 이름 및 태그 | 이름 | 인스턴스별 이름(2절 참고) |
| AMI | OS / 아키텍처 | Ubuntu Server 24.04 LTS / 64-bit x86 |
| 인스턴스 유형 | 유형 | Main, Data, Monitoring: t3.small / Worker: t3.micro |
| 키 페어 | 유형 / 형식 | RSA / .pem (서버별 생성) |
| 네트워크 | VPC, 서브넷 | 동일한 기본 VPC 및 퍼블릭 서브넷(가능하면 동일 AZ) |
| 네트워크 | 퍼블릭 IP 자동 할당 | 활성화 |
| 네트워크 | IPv6 | 사용하지 않음 |
| 네트워크 | 보안 그룹 | 서버별 생성(4절 참고) |
| 스토리지(고급) | EBS 유형 / 크기 | gp3 / 표의 용량 |
| 스토리지(고급) | IOPS / 처리량 | 3,000 / 125 MiB/s |
| 스토리지(고급) | 스냅샷 / 장치명 / 초기화 속도 | AMI 기본값, 별도 지정하지 않음 |
| 스토리지(고급) | 암호화 / KMS | 활성화 / AWS 관리형 aws/ebs |
| 스토리지(고급) | 종료 시 삭제 | 예 |
| 스토리지(고급) | 추가 볼륨, EFS, FSx | 추가하지 않음 |
| 고급 세부 정보 | IAM 인스턴스 프로파일 | 없음(S3 제외, OIDC Role은 Runner 전용) |
| 고급 세부 정보 | 종료 동작(Shutdown behavior) | 중지(Stop) |
| 고급 세부 정보 | 중지 방지 / 종료 방지 / 최대 절전 | 비활성화 |
| 고급 세부 정보 | CPU 크레딧 | Standard(초과 크레딧 요금 방지) |
| 고급 세부 정보 | CloudWatch 상세 모니터링 | 비활성화 |
| 고급 세부 정보 | 구매 옵션 / 테넌시 | 온디맨드 / 공유 |
| 고급 세부 정보 | 용량 예약 / 배치 그룹 / Nitro Enclave | 사용하지 않음 |
| 고급 세부 정보 | 메타데이터 | IMDSv2 only, IPv6 비활성화, 홉 제한 2 |
| 고급 세부 정보 | 사용자 데이터 | 비워둠(SSH로 직접 설치) |

나머지 고급 옵션은 기본값으로 유지한다. EC2의 프리 티어 적용 여부와 크레딧 잔액은 반드시 계정에서 확인한다. EBS, 공인 IPv4 및 기타 서비스도 요금 산정 대상이며, 인스턴스 유형만 보고 무료라고 단정하지 않는다.

생성 후 각 인스턴스의 퍼블릭·프라이빗 IPv4, VPC, 가용 영역, 보안 그룹 ID를 확인한다. 이후 예시의 `MAIN_PUBLIC_IP`, `DATA_PRIVATE_IP` 등은 새로 생성한 인스턴스의 실제 주소로 치환한다.

### 4. 보안 그룹 설정

먼저 서버별 보안 그룹을 생성하고 EC2에 연결한다. 상호 참조가 필요한 인바운드 규칙은 모든 보안 그룹을 생성한 후 추가한다.

| 대상 보안 그룹 | 포트(TCP) | 소스 | 목적 |
|---|---:|---|---|
| carumuch-main-sg | 22 | 내 IP(/32) | 관리자 SSH |
| carumuch-main-sg | 80 | 내 IP(/32) | Postman 및 k6 API 요청 |
| carumuch-main-sg | 5672 | carumuch-ai-worker-sg | Worker의 AMQP 연결 |
| carumuch-main-sg | 8080 | carumuch-monitoring-sg | Spring Boot 메트릭 수집 |
| carumuch-main-sg | 15692 | carumuch-monitoring-sg | RabbitMQ 메트릭 수집 |
| carumuch-db-sg | 22 | 내 IP(/32) | SSH 및 DataGrip 터널 |
| carumuch-db-sg | 3306 | carumuch-main-sg | MySQL |
| carumuch-db-sg | 6379 | carumuch-main-sg | Redis |
| carumuch-ai-worker-sg | 22 | 내 IP(/32) | 관리자 SSH |
| carumuch-monitoring-sg | 22 | 내 IP(/32) | 관리자 SSH |
| carumuch-monitoring-sg | 3000 | 내 IP(/32) | Grafana(SSH 터널만 쓸 경우 규칙 불필요) |
| carumuch-monitoring-sg | 3100 | carumuch-main-sg | Alloy의 Loki 로그 전송 |
| carumuch-cd-sg | 없음(배포 중에만 22 추가) | Runner IP(/32) | GitHub Actions 원격 배포 |

- EC2 콘솔에서 서버 간 통신용 소스는 **사용자 지정**을 선택하고 해당 보안 그룹 ID를 지정한다.
- 일반 서비스 보안 그룹의 아웃바운드는 기본값으로 유지한다. CD 전용 그룹은 인바운드와 아웃바운드가 모두 비어 있어도 된다.
- Main EC2에는 `carumuch-main-sg`와 `carumuch-cd-sg`를 모두 연결한다.
- RabbitMQ 관리 UI(15672)는 호스트에 게시하지 않고 SSH 터널을 이용한다. Prometheus(9090)도 호스트에 게시하지 않으므로 외부 인바운드 규칙이 필요 없다.
- MySQL, Redis, Loki 및 메트릭 포트를 인터넷 전체에 개방하지 않는다.

### 5. EC2 공통 실행 환경 구축

**5-1. SSH 접속 (Mac 터미널)**

당시 PEM 파일은 Mac 바탕화면에 보관했다. 각 서버마다 실제 키 파일명과 퍼블릭 IP를 지정한다.

```bash
MAIN_PUBLIC_IP='메인 서버 공인 IP'
chmod 400 ~/Desktop/carumuch-main-key.pem
ssh -o IdentitiesOnly=yes -i ~/Desktop/carumuch-main-key.pem "ubuntu@$MAIN_PUBLIC_IP"
```

Data: `carumuch-db-key.pem`, AI Worker: `carumuch-ai-worker-key.pem`, Monitoring: `carumuch-monitoring-key.pem`을 사용한다. 최초 접속 시 표시되는 호스트 키는 신뢰할 수 있는 경로에서 확인한다.

**5-2. Ubuntu 초기 설정 (각 EC2에서 실행)**

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl wget unzip htop ca-certificates netcat-openbsd
sudo timedatectl set-timezone Asia/Seoul
sudo hostnamectl set-hostname carumuch-main
hostname
timedatectl
```

호스트 이름은 서버별 이름으로 변경한다. 패키지 업데이트 후 재부팅이 필요한 경우 서비스 배포 전에 진행한다.

**5-3. Swap 메모리 설정**

```bash
swapon --show
free -h
```

Swap이 없는 신규 서버일 때만 아래 명령어를 실행한다.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
free -h
swapon --show
```

Swap은 메모리 부족 상황을 완화하기 위한 설정으로, 실제 RAM을 대체하거나 성능 향상을 보장하지 않는다.

**5-4. Docker Engine 및 Docker Compose 설치**

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<APT
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
APT

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

SSH 연결을 종료하고 다시 접속한 후 다음 명령으로 설치를 검증한다.

```bash
docker --version
docker compose version
docker run --rm hello-world
```

Docker 그룹은 호스트에서 높은 수준의 권한을 가지므로 SSH 키와 해당 계정의 접근 권한을 안전하게 관리한다. Java, Gradle, Nginx, MySQL 등을 EC2에 직접 설치할 필요는 없다.

**5-5. Docker 로그 로테이션**

신규 Docker 환경에서 `sudo nano /etc/docker/daemon.json`으로 다음 설정을 작성한다. 기존 설정이 있다면 병합한다.

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

```bash
sudo systemctl restart docker
docker info --format '{{.LoggingDriver}}'
df -h /
```

이 설정은 컨테이너 stdout/stderr 로그에 적용된다. Spring Boot가 별도로 저장하는 파일 로그는 Logback의 보존·회전 설정을 따른다.

**5-6. 저장소 Clone 및 환경변수 관리**

각 EC2에서 공통으로 실행한다.

```bash
cd /home/ubuntu
git clone -b develop https://github.com/carumuch/carumuch-backend.git carumuch
cd ~/carumuch
git log -1 --oneline
```

이미 Clone되어 있다면 `git status --short` 확인 후 `git pull --ff-only origin develop`을 실행한다. Private 저장소라면 읽기 전용 인증 수단을 이용한다.

현재 저장소의 `.gitignore`에는 배포용 `.env` 제외 규칙이 없으므로, 각 서버에서 실제 파일을 생성하기 전에 로컬 제외 규칙을 설정한다.

```bash
cd ~/carumuch
grep -qxF '/infrastructure/deploy/*/.env' .git/info/exclude ||
  printf '%s\n' '/infrastructure/deploy/*/.env' >> .git/info/exclude
```

각 배포 디렉토리에서 `touch .env`, `chmod 600 .env`, `nano .env` 순서로 파일을 작성한다. `git check-ignore .env`를 통해 Git 관리 제외 여부를 확인하며, 이미 Git에 추적된 시크릿은 별도로 제거하고 교체해야 한다.

GitHub Secrets는 수동으로 실행하는 EC2의 Compose에 자동 전달되지 않는다. 최초 배포 시 필요한 값은 각 서버에 직접 설정한다. 아래 예시의 IP, 계정, 비밀번호 및 이미지 태그는 실제 값으로 치환한다. 백업한 env를 재사용한다면 새 IP와 정확한 이미지 태그부터 갱신한다.

### 6. Data 서버 배포

**실행 위치: carumuch-db EC2**

```bash
cd ~/carumuch/infrastructure/deploy/data
touch .env && chmod 600 .env
nano .env
```

```dotenv
DATA_PRIVATE_IP=DATA_PRIVATE_IP
MYSQL_DATABASE=carumuch
MYSQL_USER=APP_DB_USER
MYSQL_PASSWORD='APP_DB_PASSWORD'
MYSQL_ROOT_PASSWORD='MYSQL_ROOT_PASSWORD'
```

MySQL은 `mysql:8.0.33`, Redis는 `redis:7-alpine` 이미지를 사용한다. 초기 빈 MySQL 볼륨에서는 환경변수에 따라 스키마와 애플리케이션 계정이 생성되므로 별도로 수동 생성할 필요가 없다. Redis는 AOF가 활성화되어 있으며 이 테스트 구성에서는 별도 인증이 없으므로 외부에 노출하지 않는다.

```bash
git check-ignore .env
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=50 mysql
```

MySQL이 healthy 상태가 된 뒤 계정과 스키마를 확인한다.

```bash
docker compose exec mysql mysql -u root -p
```

```sql
SHOW DATABASES;
SELECT user, host FROM mysql.user;
EXIT;
```

```bash
docker compose exec redis redis-cli ping
```

Redis 응답은 `PONG`이어야 한다.

Main EC2에서 Data EC2의 프라이빗 IP를 지정하여 접근을 검증한다.

```bash
DATA_PRIVATE_IP='실제 Data 사설 IP'
nc -zv -w 5 "$DATA_PRIVATE_IP" 3306
nc -zv -w 5 "$DATA_PRIVATE_IP" 6379
```

기존 MySQL 볼륨의 계정 비밀번호는 .env만 바꾼다고 자동 변경되지 않는다. 볼륨을 삭제하는 `docker compose down -v`는 데이터 폐기가 목적일 때만 사용한다.

### 7. AI Worker 배포 준비

**실행 위치: carumuch-ai-worker EC2**

```bash
cd ~/carumuch/infrastructure/deploy/ai-worker
touch .env && chmod 600 .env
nano .env
```

```dotenv
AI_WORKER_IMAGE=fprh13/carumuch-mock-ai:0.0.1
RABBITMQ_HOST=MAIN_PRIVATE_IP
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=APP_MQ_USER
RABBITMQ_PASSWORD='APP_MQ_PASSWORD'
```

RabbitMQ 계정은 이후 Main 서버에 설정할 값과 동일해야 한다. Worker는 메인 서버의 프라이빗 IP에 있는 RabbitMQ와 연결하고 별도 외부 HTTP 포트를 노출하지 않는다.

```bash
docker compose config --quiet
docker compose pull
docker image inspect fprh13/carumuch-mock-ai:0.0.1 \
  --format '{{.Os}}/{{.Architecture}}'
```

AMD64 EC2에서는 `linux/amd64`인지 확인한다. RabbitMQ가 아직 시작되지 않았다면 Worker 실행은 보류한다.

**당시 발생한 문제: CPU 아키텍처 불일치**

M2 Mac에서 이전에 빌드했던 Mock AI 이미지가 ARM64 전용이라 x86 EC2 실행과 호환되지 않았다. 처음에는 QEMU/binfmt로 임시 해결했으나, 이후 기존 Mock AI 프로젝트에서 멀티 플랫폼 이미지를 다시 빌드하여 동일한 0.0.1 태그에 Push했다.

Mac의 Mock AI 프로젝트에서 JAR 빌드가 필요한 Dockerfile이라면 먼저 `./gradlew clean bootJar`를 실행한다.

```bash
docker login -u fprh13
docker buildx build --platform linux/amd64,linux/arm64 \
  -f Dockerfile -t fprh13/carumuch-mock-ai:0.0.1 --push .
docker buildx imagetools inspect fprh13/carumuch-mock-ai:0.0.1
```

이미 QEMU로 실행 중이라면 Worker를 중지하고 임시 `platform: linux/arm64` 설정을 제거한 뒤, 새 이미지를 명시적으로 Pull하여 재생성한다. 당시 등록했던 QEMU만 제거하려면 다른 용도로 사용하지 않는지 확인한 후 `docker run --privileged --rm tonistiigi/binfmt --uninstall qemu-aarch64`를 사용할 수 있다.

동일 태그 덮어쓰기는 당시 테스트 환경에서 선택한 방식이다. 향후 재현성과 롤백을 위해서는 새 태그 또는 이미지 digest를 사용하는 편이 낫다.

### 8. Monitoring 서버 배포

**실행 위치: carumuch-monitoring EC2**

```bash
cd ~/carumuch/infrastructure/deploy/monitoring
touch .env && chmod 600 .env
nano .env
```

```dotenv
MONITORING_PRIVATE_IP=MONITORING_PRIVATE_IP
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD='GRAFANA_ADMIN_PASSWORD'
APP_METRICS_TARGET=MAIN_PRIVATE_IP:8080
RABBITMQ_METRICS_TARGET=MAIN_PRIVATE_IP:15692
```

APP_METRICS_TARGET 및 RABBITMQ_METRICS_TARGET은 주소와 포트만 사용한다. Prometheus 설정 파일에서 메트릭 경로를 별도로 지정한다. Grafana 비밀번호는 최초 배포 시 직접 정하며 다른 서비스와 분리한다.

최종 설정은 Spring Boot의 `/actuator/prometheus`와 RabbitMQ의 `/metrics/detailed`를 15초마다 수집한다. RabbitMQ 상세 큐 메트릭의 family는 `queue_coarse_metrics`, `queue_consumer_count`로 지정되어 있다.

**Grafana Provisioning 파일을 실행 전에 반드시 확인한다.**

```bash
ls -l ../../grafana/dashboards
ls -l ../../grafana/provisioning/dashboards
ls -l ../../grafana/provisioning/datasources
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
```

Grafana에는 `Carumuch Prometheus`(`http://prometheus:9090`), `Carumuch Loki`(`http://loki:3100`) 데이터소스와 Carumuch 폴더의 대시보드가 자동 등록된다. 메인 서버가 아직 실행되지 않은 시점에는 Prometheus 대상이 DOWN인 것이 정상이다.

```bash
docker compose exec grafana ls -l /etc/grafana/carumuch
docker compose logs --tail=50 grafana
```

Grafana는 Mac에서 SSH 터널을 통해 접속한다(퍼블릭 HTTP로 관리자 비밀번호를 전송하지 않기 위한 권장 방법).

```bash
MONITORING_PUBLIC_IP='실제 Monitoring 공인 IP'
MONITORING_PRIVATE_IP='실제 Monitoring 사설 IP'
ssh -N -o ExitOnForwardFailure=yes \
  -i ~/Desktop/carumuch-monitoring-key.pem \
  -L "3000:$MONITORING_PRIVATE_IP:3000" "ubuntu@$MONITORING_PUBLIC_IP"
```

브라우저에서 `http://localhost:3000`으로 접속한다.

### 9. Main 서버 최초 배포

**9-1. 애플리케이션 이미지 준비 (Mac)**

최초 배포에서는 기존 CD가 준비되지 않은 EC2에 접근하는 상황을 피하기 위해 로컬에서 이미지를 수동으로 빌드 및 Push했다. 이후 배포는 GitHub Actions가 담당한다.

Mac의 백엔드 프로젝트에서 커밋되지 않은 변경 사항이 없는 develop 브랜치인지 확인한다.

```bash
git status --short
git branch --show-current
git pull --ff-only origin develop
./gradlew clean bootJar

DOCKERHUB_USERNAME='실제 Docker Hub 사용자명'
IMAGE_NAME="$DOCKERHUB_USERNAME/carumuch-backend"
docker login -u "$DOCKERHUB_USERNAME"
docker buildx build --platform linux/amd64 -f Dockerfile \
  -t "$IMAGE_NAME:latest" \
  -t "$IMAGE_NAME:$(git rev-parse HEAD)" --push .
```

백엔드 Dockerfile은 Gradle로 생성한 JAR를 복사하므로 bootJar 빌드가 먼저 필요하다. Docker Hub 토큰은 로그인 시 입력하고 명령어에 평문으로 저장하지 않는다.

**9-2. 배포 환경변수 설정 (Main EC2)**

```bash
cd ~/carumuch/infrastructure/deploy/app
touch .env && chmod 600 .env
nano .env
```

```dotenv
# 애플리케이션
APP_IMAGE=DOCKERHUB_USERNAME/carumuch-backend:latest
APP_PRIVATE_IP=MAIN_PRIVATE_IP
APP_HTTP_PORT=80

# MySQL
DB_URL='jdbc:mysql://DATA_PRIVATE_IP:3306/carumuch'
DB_USERNAME=APP_DB_USER
DB_PASSWORD='APP_DB_PASSWORD'

# Redis
REDIS_HOST=DATA_PRIVATE_IP
REDIS_PORT=6379

# RabbitMQ
RABBITMQ_USERNAME=APP_MQ_USER
RABBITMQ_PASSWORD='APP_MQ_PASSWORD'

# JWT
ACCESS_SECRET_KEY='ACCESS_SECRET_KEY'
REFRESH_SECRET_KEY='REFRESH_SECRET_KEY'
VERIFICATION_SECRET_KEY='VERIFICATION_SECRET_KEY'

# Mail
MAIL_ADDRESS='MAIL_ADDRESS'
MAIL_PASSWORD='MAIL_PASSWORD'
HOST_ADDRESS='HOST_ADDRESS'

# 배포 테스트에서 S3 및 CloudFront는 사용하지 않음
AWS_ACCESS_KEY=mock-access-key
AWS_SECRET_KEY=mock-secret-key
AWS_S3_BUCKET=mock-bucket
AWS_CLOUDFRONT_DOMAIN=https://mock.example.com

# Monitoring
LOKI_PUSH_URL=http://MONITORING_PRIVATE_IP:3100/loki/api/v1/push
```

기존 JDBC URL에 필요한 옵션이 있었다면 유지한다. JWT 비밀 키는 서로 다른 유효한 길이의 값을 사용하며 실제 메일 인증 정보도 필요한 경우에만 설정한다. SMTP 설정의 HOST_ADDRESS는 SMTP 도메인 구성에 사용된다. AWS Mock 값은 설정 초기화를 충족하는 용도이며 실제 AWS 서비스 호출에는 사용할 수 없다.

Main의 Compose는 Redis 주소를 `SPRING_DATA_REDIS_HOST`, RabbitMQ 주소를 `SPRING_RABBITMQ_HOST=rabbitmq`로 설정해 application.yml의 localhost 기본값을 덮어쓴다.

**9-3. 서비스 실행**

```bash
docker compose config --quiet
docker compose pull
docker compose up -d rabbitmq
docker compose ps rabbitmq
docker compose exec rabbitmq rabbitmq-diagnostics -q ping
docker compose exec rabbitmq rabbitmqctl list_users
docker compose up -d app
docker compose ps -a app
```

Spring Boot 초기화 과정에서 Flyway가 DB 스키마를 구성하고 Hibernate의 `ddl-auto: validate`가 테이블 구조를 검증한다. 부팅에 실패하면 DB 인증, 마이그레이션 및 파일 로그부터 확인한다.

```bash
docker compose logs --tail=100 app
docker compose exec app ls -lah /var/log/carumuch
docker compose exec app tail -n 100 /var/log/carumuch/server.log
```

당시에는 Spring Boot 배너 이후 콘솔 로그가 출력되지 않아 기동이 멈춘 것으로 보였으나, 애플리케이션의 주요 로그는 파일에 기록되는 구조였다. 컨테이너 상태와 파일 로그, 실제 HTTP 응답으로 정상 기동 여부를 확인한다.

```bash
docker compose up -d nginx alloy
docker compose ps
docker compose exec nginx nginx -t
docker compose logs --tail=50 alloy
curl -i http://localhost/health
```

기대 응답: HTTP 200, `{"message":"OK","data":null}`.

최종 Nginx 설정은 외부 80 포트에서 Actuator 접근을 차단하고, Main 프라이빗 IP의 8080 포트에서 `/actuator/prometheus`만 프록시한다. Docker의 내부 DNS와 `resolve` 옵션을 활용해 app 컨테이너 주소 변경을 반영하도록 구성되어 있다.

```nginx
upstream spring_boot {
    zone spring_boot 64k;
    resolver 127.0.0.11 valid=30s ipv6=off;
    server app:8080 resolve;
}

server {
    listen 8080;
    location = /actuator/prometheus {
        proxy_set_header Host $host;
        proxy_pass http://spring_boot/actuator/prometheus;
    }
    location / {
        return 404;
    }
}
```

위 코드는 메트릭 서버 블록을 설명하기 위한 발췌이며, 실제 배포에서는 80 포트 서버 블록을 포함한 저장소의 전체 nginx.conf를 사용한다.

**9-4. RabbitMQ 메트릭 및 AI Worker 연결**

Main EC2에서 RabbitMQ의 15692 포트 매핑과 플러그인을 확인한다.

```bash
docker compose port rabbitmq 15692
docker compose exec rabbitmq rabbitmq-plugins list -e
docker compose exec rabbitmq rabbitmq-diagnostics -s listeners
```

`rabbitmq_prometheus`가 비활성화되어 있는 경우에만 다음 명령을 실행한다. 재생성 이후에도 활성화되도록 관리하는 것은 후속 설정 점검 항목이다.

```bash
docker compose exec rabbitmq rabbitmq-plugins enable rabbitmq_prometheus
```

RabbitMQ와 Spring Boot가 정상 실행된 후 AI Worker EC2에서 진행한다.

```bash
cd ~/carumuch/infrastructure/deploy/ai-worker
MAIN_PRIVATE_IP='실제 Main 사설 IP'
nc -zv -w 5 "$MAIN_PRIVATE_IP" 5672
docker compose up -d
docker compose ps
docker compose logs --tail=100 ai-worker
```

Main EC2에서 `docker compose exec rabbitmq rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers`를 실행하여 요청·결과 큐와 Consumer 등록 여부를 확인한다.

### 10. GitHub Actions 자동 배포 구성

최초 수동 배포 이후, 애플리케이션만 갱신하는 기존 CD 워크플로에 OIDC 기반 임시 SSH 접근 제어를 추가했다. RabbitMQ, Nginx, Alloy 등 인프라 컨테이너는 최초에 별도로 실행되어 있어야 한다.

**10-1. AWS IAM 사전 설정**

1. `carumuch-cd-sg`를 Main EC2의 기존 보안 그룹과 함께 연결한다.
2. IAM → 자격 증명 공급자 → OpenID Connect 공급자를 추가한다.
   - URL: `https://token.actions.githubusercontent.com`
   - Audience: `sts.amazonaws.com`
3. IAM Policy `CarumuchGitHubActionsDeploymentPolicy`를 생성한다.
4. IAM Role `carumuch-github-actions-role`을 생성하고 위 정책을 연결한다.

당시 사용한 권한 정책의 구조는 다음과 같다. 계정과 보안 그룹 ID를 실제 값으로 변경한다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupIngress"
      ],
      "Resource": "arn:aws:ec2:ap-northeast-2:ACCOUNT_ID:security-group/CD_SG_ID"
    }
  ]
}
```

IAM Role의 신뢰 정책은 카우머치 저장소의 develop 브랜치로 제한한다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:carumuch/carumuch-backend:ref:refs/heads/develop"
        }
      }
    }
  ]
}
```

위 subject는 당시 실행에서 사용한 형식이다. 향후 저장소 OIDC subject 커스터마이징 또는 GitHub Environment를 적용하면 신뢰 정책도 실제 subject와 일치시켜야 한다. 정책은 CD 전용 그룹으로 대상을 제한하지만 포트 22만 변경하도록 IAM에서 강제하는 것은 아니다.

**10-2. GitHub Repository Variables / Secrets 설정**

GitHub → Settings → Secrets and variables → Actions에서 아래 값을 등록한다.

| Variables | 설정값 |
|---|---|
| DOCKERHUB_USERNAME | Docker Hub 사용자명 |
| APP_DEPLOY_DIR | /home/ubuntu/carumuch/infrastructure/deploy/app |
| APP_PRIVATE_IP | Main 프라이빗 IP |
| APP_HTTP_PORT | 80 |
| DB_URL | jdbc:mysql://DATA_PRIVATE_IP:3306/carumuch (필요한 기존 옵션 유지) |
| REDIS_HOST / REDIS_PORT | Data 프라이빗 IP / 6379 |
| HOST_ADDRESS | 메일 호스트 도메인 |
| AWS_S3_BUCKET / AWS_CLOUDFRONT_DOMAIN | 기존 Mock 값 |
| LOKI_PUSH_URL | http://MONITORING_PRIVATE_IP:3100/loki/api/v1/push |
| AWS_ROLE_ARN | 생성한 IAM Role ARN |
| AWS_REGION | ap-northeast-2 |
| EC2_CD_SECURITY_GROUP_ID | carumuch-cd-sg ID |

| Secrets | 설정값 |
|---|---|
| DOCKERHUB_TOKEN | Docker Hub Push 권한 토큰 |
| EC2_HOST | Main 퍼블릭 IP |
| EC2_SSH_KEY | 메인 서버 PEM 개인 키 파일 전체 |
| EC2_HOST_FINGERPRINT | SSH 서버 호스트 키의 SHA256 지문 |
| DB_USERNAME / DB_PASSWORD | Data 서버 애플리케이션 계정 |
| RABBITMQ_USERNAME / RABBITMQ_PASSWORD | Main과 Worker 공통 계정 |
| ACCESS_SECRET_KEY / REFRESH_SECRET_KEY / VERIFICATION_SECRET_KEY | JWT 키 |
| MAIL_ADDRESS / MAIL_PASSWORD | 메일 인증 정보 |
| AWS_ACCESS_KEY / AWS_SECRET_KEY | 애플리케이션용 Mock 값(실제 AWS 인증 아님) |

SSH 사용자는 기존 워크플로에 `ubuntu`로 지정되어 있다. 실제 계정의 시크릿 값은 이 문서에 기록하지 않는다.

**EC2_SSH_KEY 획득 (Mac)**

```bash
pbcopy < ~/Desktop/carumuch-main-key.pem
```

PEM 시작·끝 구분선을 포함한 전체 내용을 GitHub Secret에 붙여넣는다. pbcopy는 화면에 출력하지 않는다.

**EC2_HOST_FINGERPRINT 획득 (신뢰할 수 있는 Main EC2 접속에서 실행)**

```bash
ssh-keygen -E sha256 -lf /etc/ssh/ssh_host_ed25519_key.pub | awk '{print $2}'
```

출력된 `SHA256:...` 값만 등록한다. RSA, ECDSA 등의 다른 호스트 키가 협상되는 경우 실제 협상된 키와 일치하도록 지문을 검증한다. EC2 키 페어의 지문과 SSH 서버 호스트 키의 지문은 서로 다른 값이다.

**10-3. CD 워크플로 실행 및 검증**

기존 `애플리케이션 CD` 워크플로를 사용한다. 다음은 실제 적용한 실행 흐름이다.

1. develop 브랜치 Push 또는 workflow_dispatch로 실행(concurrency로 배포 직렬화).
2. JDK 17 설정, Gradle bootJar, Docker Hub 로그인.
3. Buildx로 linux/amd64 이미지 빌드 후 latest 및 Git 커밋 SHA 태그 Push.
4. Runner의 공인 IPv4 검증 및 /32 CIDR 생성.
5. deploy Job의 `id-token: write`와 `aws-actions/configure-aws-credentials`로 STS 임시 자격 증명 획득.
6. AWS CLI로 CD 전용 보안 그룹의 TCP 22 인바운드 규칙 추가, 생성된 규칙 ID를 Output에 저장.
7. 포트 연결 확인 후 appleboy/ssh-action으로 EC2 접속(개인 키 및 Host Fingerprint 검증).
8. 원격에서 배포 디렉토리 이동, Compose 구성 확인, app 이미지 갱신, Nginx reload.
9. 내부 메트릭 URL을 반복 호출하여 애플리케이션 응답 검증.
10. `always()` 조건 및 규칙 ID를 사용하여 배포 성공·실패와 관계없이 생성된 규칙 삭제 시도.

기존 원격 배포 스크립트의 핵심 작업은 다음과 같다. APP_IMAGE 등 필요한 환경변수는 워크플로에서 전달한다.

```bash
cd "$APP_DEPLOY_DIR"
docker compose config --quiet
docker compose pull app
docker compose up -d --no-deps app
docker compose exec -T nginx nginx -s reload
# 실제 워크플로는 최대 30회, 5초 간격으로 기동을 확인
curl -fsS --max-time 5 "http://${APP_PRIVATE_IP}:8080/actuator/prometheus" -o /dev/null
```

CD 성공 후 EC2에서 실행 중인 이미지 태그를 확인한다.

```bash
docker inspect "$(docker compose ps -q app)" --format '{{.Config.Image}}'
```

GitHub Actions 성공 여부, 이미지 SHA, 기동 검증, `carumuch-cd-sg` 인바운드 규칙 0개를 확인한다. 당시 여러 실패를 해결한 후 모든 단계의 성공을 확인했으며, 실패했던 실행에서도 임시 규칙 삭제 단계가 실행되는 것을 확인했다.

이 CD는 서버의 Git 저장소를 자동으로 Pull하지 않는다. 따라서 Compose, Nginx, Alloy 등의 설정 변경은 별도로 적용해야 한다. 또한 수동 .env의 APP_IMAGE는 CD가 사용한 SHA 태그로 자동 갱신되지 않는다. 수동으로 전체 Compose를 재시작하기 전 이미지 태그가 되돌아가지 않도록 주의한다.

### 11. 배포 과정에서의 트러블슈팅

실제 배포에서 발생한 문제들을 재구축 시 참고할 수 있도록 한곳에 정리한다.

| 증상 | 확인된 원인 또는 판단 | 해결 방법 |
|---|---|---|
| SSH `Permission denied (publickey)` | 사용자/개인 키 불일치 가능성 | Ubuntu는 ubuntu 계정 사용, EC2에 할당된 키 페어 및 PEM 경로·권한 확인 |
| AI Worker 플랫폼 불일치 | ARM64 이미지와 AMD64 EC2 간 불일치 | QEMU 임시 사용 후 멀티 플랫폼 이미지 재빌드 및 Pull |
| OIDC `Not authorized to perform sts:AssumeRoleWithWebIdentity` | IAM 신뢰 정책의 repository 자리에 전체 GitHub URL을 입력 | sub를 `repo:carumuch/carumuch-backend:ref:refs/heads/develop`로 수정 |
| OIDC 성공 후 SSH 포트 연결 실패 | CD 전용 보안 그룹의 EC2 연결 누락 | 보안 그룹 추가 버튼을 눌러 기존 Main SG와 함께 연결 및 저장 |
| SSH host key fingerprint mismatch | SSH 호스트 키 출력 전체를 Secret에 등록하는 등 지문 형식 문제 | SHA256 문자열만 등록하고 실제 협상된 호스트 키 확인 |
| 배포 디렉토리 이동 실패 | Clone 경로와 APP_DEPLOY_DIR 불일치 | 서버에서 pwd 확인 후 /home/ubuntu/carumuch/infrastructure/deploy/app 등록 |
| Compose 환경변수 누락 | Secrets와 Variables 등록 위치 및 참조 방식 불일치 | vars.*, secrets.* 매핑 일치, 빈 환경변수 수정 |
| Nginx 502 / Connection refused | 해당 시점에 Spring Boot 업스트림이 연결을 받지 못함(정확한 초기 기동 원인은 미확정) | app 상태·재시작 여부·파일 로그 확인, Nginx 내부에서 app:8080 직접 검증 |
| 메트릭 요청 400 / 일반 /health는 200 | Nginx 기본 Host 값으로 spring_boot 전달, Tomcat에서 유효하지 않은 Host로 거부한 것으로 분석 | 메트릭 location에 `proxy_set_header Host $host;` 추가 후 정상 응답 및 CD 성공 확인 |
| nginx.conf 변경 후 컨테이너 내부 파일 이전 상태 | 파일 단위 Bind Mount에서 파일 교체 시 이전 파일이 유지되는 현상으로 추정 | Nginx만 강제 재생성 |
| RabbitMQ 메트릭 Connection refused | Main Compose에 15692 포트 게시 누락 | 프라이빗 IP에 15692 매핑 추가 후 RabbitMQ 재생성 |
| Grafana 대시보드 미등록 | Provisioning/JSON 파일 커밋 누락, Git Pull 실패 | 관련 파일 GitHub 반영 후 권한과 로컬 변경 사항 정리 |
| Grafana 파일 Pull 권한 오류 | 없던 Bind Mount 경로가 root 소유로 생성된 것으로 분석 | 필요한 Grafana 디렉토리의 소유권을 ubuntu로 복구하고 Pull |
| Git Pull 중 로컬 변경 충돌 | 서버에서 직접 수정한 추적 파일과 원격 변경 충돌 | diff 검토 후 필요한 파일만 stash, 최신 코드 적용 |

**기동 및 프록시 오류를 구분하는 명령어**

```bash
docker compose ps -a
docker compose logs --tail=50 nginx
docker compose exec nginx wget -S -T 5 -O /dev/null \
  http://app:8080/actuator/prometheus
docker inspect "$(docker compose ps -aq app)" \
  --format 'Status={{.State.Status}} OOMKilled={{.State.OOMKilled}} RestartCount={{.RestartCount}}'
```

Spring Boot 직접 요청이 성공하고 Nginx 경유 요청만 실패한다면 프록시 설정을 추가로 확인한다. 컨테이너가 Started/Up인 것만으로 애플리케이션 기동이 완료된 것은 아니다.

**설정 갱신 및 파일 권한 문제 복구**

서버에서 임시 수정한 설정은 반드시 저장소의 최종 변경 사항과 일치시키고, 필요한 서비스만 재생성한다.

```bash
# Main: Nginx 설정 파일이 새로 마운트되도록 갱신
cd ~/carumuch/infrastructure/deploy/app
docker compose exec nginx nginx -t
docker compose up -d --no-deps --force-recreate nginx
docker compose exec nginx cat /etc/nginx/conf.d/default.conf
docker compose exec nginx nginx -t
```

RabbitMQ 포트 변경 시에는 `docker compose up -d --no-deps --force-recreate rabbitmq`를 사용한다. 재시작으로 메시징 연결이 잠시 끊길 수 있으므로 테스트 요청을 종료한 상태에서 진행하며 이후 Consumer 재연결을 확인한다.

Monitoring 서버에서 빈 Grafana 디렉토리 및 Git Pull 오류가 발생하면 다음 순서로 확인한다.

```bash
cd ~/carumuch
git status --short
git diff
git ls-files | grep -i grafana
ls -ld infrastructure/grafana infrastructure/grafana/dashboards
```

실제로 Docker가 생성한 Grafana 설정 경로의 소유자가 root인 경우에 한해 다음과 같이 조치한다.

```bash
sudo chown -R ubuntu:ubuntu infrastructure/grafana
```

당시 충돌한 두 파일은 다음과 같이 선택적으로 임시 보관했다. 변경 내용을 검토한 후 필요한 경우에만 실행한다.

```bash
git stash push -m "Monitoring EC2 로컬 변경 사항 백업" -- \
  infrastructure/deploy/app/compose.yaml \
  infrastructure/local/docker-compose-monitoring.yml
git pull --ff-only origin develop
cd infrastructure/deploy/monitoring
docker compose config --quiet
docker compose up -d --no-deps --force-recreate grafana
```

stash를 무조건 pop하거나 sudo git pull, chmod 777, 볼륨 삭제로 우회하지 않는다. Prometheus 설정까지 변경했다면 해당 서비스도 재생성한다.

### 12. 서비스 연동 및 모니터링 검증

**API 연결**: Mac의 Postman에서 BASE_URL을 `http://MAIN_PUBLIC_IP`로 등록하고 `GET /health`를 호출한다. SSH 터널이 필요한 관리 기능과 외부 API 접근을 구분한다. 평문 HTTP 테스트에는 실제 사용자 정보와 장기 운영용 비밀번호를 사용하지 않는다.

**Monitoring EC2에서 메트릭 수집 확인**

```bash
MAIN_PRIVATE_IP='실제 Main 사설 IP'
MONITORING_PRIVATE_IP='실제 Monitoring 사설 IP'
curl -fsS "http://$MAIN_PRIVATE_IP:8080/actuator/prometheus" -o /dev/null
curl -fsS "http://$MAIN_PRIVATE_IP:15692/metrics" -o /dev/null
curl -fsS "http://$MONITORING_PRIVATE_IP:3100/ready"

cd ~/carumuch/infrastructure/deploy/monitoring
docker compose exec -T prometheus wget -qO- \
  http://127.0.0.1:9090/api/v1/targets | python3 -c '
import json, sys
for target in json.load(sys.stdin)["data"]["activeTargets"]:
    print(target["labels"]["job"], target["health"], target["lastError"])
'
```

app-metrics, rabbitmq 두 Target이 UP인지 확인한다. /metrics 요청은 RabbitMQ 기본 메트릭 연결 확인용이며, 실제 상세 메트릭 수집 설정은 Prometheus Target을 통해 검증한다. Grafana에서 데이터소스 및 대시보드와 Loki의 로그(`{job="app-logs"}`)를 확인한다. Alloy는 Main의 공유 볼륨에 기록된 server.log를 읽어 Loki에 Push한다.

**DataGrip에서 MySQL 접근**

DB 포트를 공개하지 않고 Data EC2로 SSH 터널을 구성한다.

| DataGrip 설정 탭 | 항목 | 값 |
|---|---|---|
| General | Host | Data 프라이빗 IP |
| General | Port | 3306 |
| General | Database | carumuch |
| General | User / Password | MYSQL_USER / MYSQL_PASSWORD |
| SSH/SSL | Use SSH tunnel | 활성화 |
| SSH Configuration | Host / Port | Data 퍼블릭 IP / 22 |
| SSH Configuration | Username | ubuntu |
| SSH Configuration | Authentication | Key pair |
| SSH Configuration | Private key | ~/Desktop/carumuch-db-key.pem |

MySQL이 Data의 프라이빗 IP에 바인딩되어 있으므로 DB 연결 Host에 해당 주소를 입력한다. SSH 설정 및 General의 Test Connection으로 검증한다.

**RabbitMQ Management UI 확인**

Main EC2에서 RabbitMQ 컨테이너 내부 IP를 확인한다.

```bash
cd ~/carumuch/infrastructure/deploy/app
docker inspect "$(docker compose ps -q rabbitmq)" \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

Mac에서 실제 컨테이너 IP를 지정하여 SSH 터널을 열고 브라우저에서 `http://localhost:15672`로 접속한다.

```bash
MAIN_PUBLIC_IP='실제 Main 공인 IP'
MQ_CONTAINER_IP='확인한 RabbitMQ 컨테이너 IP'
ssh -N -o ExitOnForwardFailure=yes -i ~/Desktop/carumuch-main-key.pem \
  -L "15672:$MQ_CONTAINER_IP:15672" "ubuntu@$MAIN_PUBLIC_IP"
```

RABBITMQ_USERNAME 및 RABBITMQ_PASSWORD로 로그인한다. 컨테이너 재생성 시 내부 IP가 변경될 수 있다.

Postman으로 사고 신고 요청을 보내면 RabbitMQ 요청 큐 → Mock AI Worker → 결과 큐 → Main의 견적 생성 흐름을 확인한다. 실제 테스트에서 메시지가 큐에 들어왔다가 0건으로 감소하고 Consumer ACK가 발생하는 것을 관측했다. ACK뿐 아니라 생성된 견적서 및 사고 신고 상태, DLQ도 함께 확인해야 비즈니스 처리 성공을 검증할 수 있다.

### 13. 더미 데이터 적재 및 성능 테스트

DB 서버에서 Flyway 마이그레이션이 끝난 후 DataGrip Query Console을 통해 기존 쿼리 튜닝용 SQL을 1/10 규모로 축소하여 실행했다. PK를 직접 지정하는 SQL이므로 새로운 테스트 DB에서 기존 데이터 유무를 확인하고 테이블별로 적재 및 정합성을 검증한다.

| 실행 순서 | 테이블 | 데이터 수 |
|---:|---|---:|
| 1 | body_shop | 1,000 |
| 2 | users | 10,000 |
| 3 | vehicle | 30,000 |
| 4 | damage_report | 100,000 |
| 5 | estimate | 100,000 |
| 6 | estimate_repair_parts | 300,000 |
| 7 | bid | 200,000 |
| | **합계** | **741,000** |

- 일반 유저: user000001 ~ user009000, 공업사 관리자: user009001 ~ user010000.
- 공업사 ID는 1~1,000, 관리자 ID는 9000 + 공업사 ID.
- 견적 상태: OPEN 70,000 / CLOSED 20,000 / PRIVATE 10,000.

이 데이터는 조회 성능을 측정하기 위한 합성 데이터이다. 기존 applicant_count 생성 규칙과 실제 입찰 수의 차이 등 비즈니스 정합성 한계가 있으므로 API 쓰기 시나리오에는 직접 생성한 별도 테스트 데이터를 사용한다.

로컬 Mac의 k6로 Nginx를 통해 조회 API 4종을 테스트했다. 기존 스크립트는 BASE_URL, 테스트 계정 등 환경변수만 배포 환경에 맞게 조정하며 실제 실행 옵션은 기존 k6 결과 문서를 참고한다.

- Constant Arrival Rate 방식, 측정 시간 회당 120초.
- 5 → 10 → 20 → 30 → 50 RPS로 부하를 확대하고 50 RPS를 반복 검증.
- 최종 8회의 테스트 중 7회 통과, 50 RPS 테스트 3회 중 2회 통과.
- 50 RPS의 두 성공 실행에서 각각 6,000건 처리, HTTP 오류 및 Dropped Iterations 0건.
- 50 RPS 세 실행의 전체 P95 중앙값 76.48ms.

위 결과는 단기 조회 부하에서 확보한 기준선이며 최대 처리량이나 장시간 안정성을 입증하는 결과는 아니다. 상세한 지표 및 실험 한계는 관련 성능 분석 문서에서 다룬다.

### 14. 환경변수 백업 및 AWS 자원 정리

추가 성능 테스트 및 배포 검증 계획이 없었으므로 비용 발생 자원을 계속 유지하지 않고 종료하기로 결정했다.

**14-1. 종료 전 보존 대상**

- GitHub의 최종 배포 설정, 더미 데이터 생성 SQL, k6 스크립트 및 원본 결과.
- GitHub Actions 성공 이력, RabbitMQ 처리 화면, Grafana 테스트 구간 캡처.
- 실제 테스트 당시 이미지 SHA/태그, 서버 구성 및 필요한 로그.
- 각 인스턴스에 작성한 .env 파일.

Grafana/Prometheus/Loki의 과거 데이터는 서버 종료 시 삭제될 수 있다. 캡처나 필요한 결과를 미리 보존하며, 필요한 원본 데이터가 있다면 종료 전에 별도로 내보낸다.

Mac에서 파일을 직접 출력하거나 클립보드에 복사하지 않고 SCP로 백업한다. PEM 키가 바탕화면에 있는 당시 사용 환경을 기준으로 작성했다.

```bash
umask 077
BACKUP="$HOME/Desktop/carumuch-deploy-backup"
mkdir -p "$BACKUP"
chmod 700 "$BACKUP"

MAIN_PUBLIC_IP='실제 Main 공인 IP'
DATA_PUBLIC_IP='실제 Data 공인 IP'
AI_WORKER_PUBLIC_IP='실제 AI Worker 공인 IP'
MONITORING_PUBLIC_IP='실제 Monitoring 공인 IP'

scp -i ~/Desktop/carumuch-main-key.pem \
  "ubuntu@$MAIN_PUBLIC_IP:/home/ubuntu/carumuch/infrastructure/deploy/app/.env" "$BACKUP/main.env"
scp -i ~/Desktop/carumuch-db-key.pem \
  "ubuntu@$DATA_PUBLIC_IP:/home/ubuntu/carumuch/infrastructure/deploy/data/.env" "$BACKUP/data.env"
scp -i ~/Desktop/carumuch-ai-worker-key.pem \
  "ubuntu@$AI_WORKER_PUBLIC_IP:/home/ubuntu/carumuch/infrastructure/deploy/ai-worker/.env" "$BACKUP/ai-worker.env"
scp -i ~/Desktop/carumuch-monitoring-key.pem \
  "ubuntu@$MONITORING_PUBLIC_IP:/home/ubuntu/carumuch/infrastructure/deploy/monitoring/.env" "$BACKUP/monitoring.env"

chmod 600 "$BACKUP"/*.env
ls -lh "$BACKUP"
wc -l "$BACKUP"/*.env
```

네 파일이 정상적으로 복사되었는지 확인한다. 실제 비밀번호와 토큰은 Obsidian이나 GitHub에 저장하지 않는다. iCloud 바탕화면 동기화 등을 주의하며, 백업 확인 후 암호화 저장소에 보관하는 것이 좋다.

CD가 원격에 전달한 환경변수와 수동 배포용 .env 내용은 서로 다를 수 있다. 현재 app의 실제 실행 이미지 태그도 별도로 기록해야 정확한 실험을 재현할 수 있다.

**14-2. 자원 종료**

1. GitHub → Actions → 애플리케이션 CD → 메뉴 → Disable workflow. 진행 중인 배포는 종료 및 임시 SSH 규칙 정리를 확인한다.
2. 모든 테스트 종료와 백업을 확인한다.
3. EC2 → 인스턴스 → 카우머치 4대 선택 → 인스턴스 상태 → **인스턴스 종료(삭제)**.
4. 종료됨(Terminated) 상태를 확인한다.
5. EBS 볼륨, 스냅샷, 직접 생성한 AMI, 탄력적 IP, 로드 밸런서, NAT Gateway, VPC Endpoint, CloudWatch 로그/경보, S3 등 실제로 생성했던 비용 발생 자원이 남아 있는지 확인하고 불필요한 카우머치 자원만 삭제한다.
6. 보안 정리가 필요한 경우 카우머치 전용 IAM Role/Policy, 보안 그룹, 키 페어, GitHub 배포용 Secrets를 삭제한다. 공유 OIDC 공급자·기본 VPC·다른 프로젝트 자원은 제거하지 않는다. IAM 설정 및 보안 그룹 자체는 비용 절감 목적의 필수 삭제 대상이 아니다.
7. Billing and Cost Management의 Bills, Cost Explorer에서 서비스/리전별 사용량을 확인하고, 24~48시간 이후 추가 사용량 및 비용이 발생하지 않는지 재확인한다.

종료(Terminate)는 중지(Stop)와 달리 되돌릴 수 없으며, 종료 시 삭제로 설정된 EBS 데이터도 영구 삭제된다. 더미 데이터와 배포 설정은 스크립트로 다시 생성할 수 있도록 보존하되, 불필요한 AMI 또는 스냅샷으로 추가 저장 비용을 발생시키지 않는다.

사용자의 확인 기준으로 AWS 자원 정리는 완료했다. 다만 실제 최종 청구 금액 및 잔여 자원 목록을 이 문서에서 독립적으로 검증한 것은 아니다.

### 15. 재배포 시 최종 체크리스트

- [ ] EC2 4대 생성 및 퍼블릭/프라이빗 IP 확인
- [ ] 서버별 보안 그룹 및 Main CD 전용 보안 그룹 연결
- [ ] 공통 설치 및 저장소 Clone, 최종 설정 파일 확인
- [ ] 서버별 .env 복원 및 IP 주소/이미지 갱신
- [ ] Data → AI Worker 준비 → Monitoring → Main → AI Worker 실행
- [ ] GitHub Variables 및 Secrets 업데이트, OIDC Role/Policy 재구성, CD 활성화
- [ ] Health Check, 큐 Consumer, 메트릭/로그 수집 검증
- [ ] 더미 데이터 복원 및 필요에 따른 기능·성능 테스트
- [ ] 작업 종료 후 증빙 및 환경변수 백업, 사용하지 않는 유료 자원 정리

재구축 시 변경해야 하는 주요 값은 APP_PRIVATE_IP, DATA_PRIVATE_IP, MONITORING_PRIVATE_IP, DB_URL, REDIS_HOST, RABBITMQ_HOST, LOKI_PUSH_URL, APP_METRICS_TARGET, RABBITMQ_METRICS_TARGET이다. GitHub의 EC2_HOST, EC2_SSH_KEY, EC2_HOST_FINGERPRINT, EC2_CD_SECURITY_GROUP_ID와 AWS_ROLE_ARN도 새 자원에 맞게 설정한다.

---

## ✏️ 메모

- 실제 작업은 수동 설치와 배포를 통해 초기 환경을 구성하고, 이후 CD로 app만 갱신하는 방식이었다. 다음 배포에서는 이미 저장소에 반영된 Nginx Host 헤더 수정, RabbitMQ 메트릭 포트 및 Grafana Provisioning 파일을 처음부터 사용하면 된다.
- Git Pull이 성공했는지와 실제 실행 중인 컨테이너에 설정이 반영됐는지는 별개의 문제이다. Compose, 환경변수, 이미지, Bind Mount 및 실행 상태를 각각 확인해야 한다.
- 502의 정확한 초기 원인 및 Host 헤더 문제에서 협상된 세부 요청 내용은 추가 패킷 캡처 등으로 검증하지 않았다. 확인된 오류와 해결 결과를 기반으로 기술했으며 추정 원인은 구분했다.
- 현재 저장소의 최종 배포 Compose 및 설정 파일은 작성 시점에 develop 브랜치에서 확인했다. 과거 EC2의 실제 설치 패키지 버전, 모든 콘솔 옵션, 정확한 시험 커밋 SHA 및 비용은 이 문서에서 재검증할 수 없으므로 당시 설정 기준과 재배포 권장 절차로 정리했다.
- HTTP, Mock AI, Redis 무인증 등 테스트 목적의 구성이므로 실제 운영 환경에 그대로 적용하지 않는다. 장기 운영 시 HTTPS, Redis 인증, 자격 증명 수명 및 보관, 자동 롤백, 보안 그룹 잔류 규칙 감시 등을 별도로 검토한다.
- 배포 및 성능 검증 목표를 달성한 뒤 자원을 종료했다. 추가 개선 과제를 프로젝트 완료의 조건으로 삼기보다 기록한 경험을 포트폴리오와 면접에 활용하는 데 집중한다.

## 📚 참고 및 링크

- [[]]

---

## 🔗 관련 노트

- [[../../카우머치(carumuch) 프로젝트|카우머치(carumuch) 프로젝트]]
