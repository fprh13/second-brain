# OIDC 기반 CD 파이프라인 보안 설계

---

## 📄 본문

### 1. 도입 배경 및 문제 상황

카우머치의 애플리케이션 CD는 GitHub Actions에서 Spring Boot의 Docker 이미지를 빌드하여 Docker Hub에 Push하고, EC2에 SSH로 접속하여 새로운 이미지로 컨테이너를 갱신하는 구조이다.

GitHub-hosted Runner는 실행마다 달라질 수 있는 공인 IP를 사용한다. 따라서 내 공인 IP만 SSH 접근을 허용한 EC2에는 일반적인 방식으로 자동 배포하기 어렵다.

이를 해결하기 위해 두 가지 보안 문제를 고려했다.

- **네트워크 접근 제어:** 자동 배포를 위해 SSH 포트(22)를 인터넷 전체에 상시 개방할 것인가?
- **AWS 자격 증명 관리:** 배포 시 보안 그룹을 변경하기 위해 GitHub Secrets에 AWS의 장기 Access Key를 보관할 것인가?

GitHub Actions가 AWS의 보안 그룹을 직접 변경하면 배포 시점에만 Runner의 접근을 허용할 수 있다. 그러나 변경 권한을 부여하는 과정에서 장기 AWS 자격 증명을 새롭게 보관한다면 네트워크 접근을 개선하면서 자격 증명 유출이라는 또 다른 위험을 만드는 셈이다.

따라서 **OIDC를 이용한 AWS 임시 자격 증명 발급과 배포 실행 시점의 동적 SSH 접근 제어**를 결합했다.

### 2. OIDC란 무엇인가?

OIDC(OpenID Connect)는 OAuth 2.0 위에서 동작하는 인증 표준이다. 인증을 수행하는 신뢰할 수 있는 제공자가 발급한 ID Token을 통해 다른 시스템에서 해당 주체의 신원을 확인할 수 있도록 한다.

이번 구성에서는 사용자 로그인이 아니라 GitHub Actions라는 워크로드의 신원을 AWS가 확인하는 데 사용했다. 이를 워크로드의 신원 연합(Workload Identity Federation)이라고 볼 수 있다.

GitHub Actions가 실행되면 GitHub의 OIDC 제공자는 해당 Job의 실행 정보를 포함한 서명된 JWT를 발급한다. AWS는 신뢰하는 제공자가 발급했는지, 유효한 토큰인지, IAM Role의 신뢰 정책과 토큰의 정보가 일치하는지 확인한다.

| 주요 Claim | 의미 | 이번 배포에서의 기준 |
| --- | --- | --- |
| iss (Issuer) | 토큰 발급자 | GitHub Actions OIDC 제공자 |
| aud (Audience) | 토큰의 사용 대상 | sts.amazonaws.com |
| sub (Subject) | 토큰이 나타내는 주체 | 카우머치 저장소의 develop 브랜치 실행 |
| exp (Expiration) | 토큰 유효 기간 | 만료되지 않은 토큰 |

여기서 중요한 것은 OIDC 토큰 자체가 EC2의 보안 그룹을 변경할 수 있는 AWS Access Key는 아니라는 점이다. AWS STS(Security Token Service)가 OIDC 토큰을 검증하고 IAM Role을 맡도록 허용한 후, AWS API 호출에 사용할 수 있는 임시 자격 증명을 발급한다.

즉, 장기 키 방식에서는 AWS의 자격 증명을 미리 발급받아 GitHub에 저장한다면, OIDC에서는 **GitHub가 발급한 신원 증명을 근거로 AWS가 실행 시점에 권한을 부여하는 방식**을 사용할 수 있다.

### 3. 장기 AWS 키 방식과 OIDC 방식의 비교

| 비교 항목 | IAM User의 장기 Access Key | OIDC + IAM Role |
| --- | --- | --- |
| 인증 방법 | 미리 발급한 AWS 키로 API 요청 | GitHub OIDC 토큰을 STS 임시 자격 증명으로 교환 |
| 자격 증명 보관 | GitHub Secrets에 AWS 키 저장 | 장기 AWS 키를 저장하지 않음 |
| 자격 증명 수명 | 비활성화 또는 삭제 전까지 사용 가능 | 발급 시 설정된 세션 만료 시간까지 사용 가능 |
| 접근 조건 | AWS 키를 보유한 주체 | IAM 신뢰 정책을 만족하는 GitHub 실행 주체 |
| 권한 범위 | IAM User의 권한 정책 | IAM Role 및 세션의 유효 권한 |
| 운영 관리 | 키 발급, 교체, 폐기 및 유출 대응 | 신뢰 정책, 역할 권한, 세션 수명 관리 |

장기 Access Key 또한 최소 권한으로 제한할 수 있다. 하지만 한 번 유출된 키는 폐기되기 전까지 허용된 작업에 반복적으로 사용될 수 있으며, 주기적인 교체와 안전한 보관이 필요하다.

OIDC는 지속적으로 보관해야 하는 AWS 키를 제거하고, 자격 증명의 사용 가능 기간을 줄일 수 있다는 장점이 있다. 저장소와 브랜치 등 실행 주체의 조건도 AWS의 신뢰 정책에서 검증할 수 있다.

다만 임시 자격 증명이라도 세션이 유효한 동안 유출되면 Role에 부여된 권한을 악용할 수 있다. OIDC를 사용한다고 해서 모든 배포 비밀값이나 워크플로 공급망 위험이 사라지는 것은 아니다.

카우머치에서는 S3를 제외한 상태로 배포했기 때문에 실제 애플리케이션용 AWS 키를 사용하지 않았다. 기존 `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`는 Mock 값이었으며, 배포용 AWS 인증에는 실제 장기 키를 새로 발급하는 대신 OIDC를 선택했다. 따라서 실제 장기 키 유출 사고를 해결한 사례라기보다, **장기 키에 의존하는 배포 방식을 사전에 피한 보안 설계**이다.

### 4. 최종 CD 보안 흐름

```mermaid
sequenceDiagram
    participant R as GitHub Actions Runner
    participant G as GitHub OIDC
    participant S as AWS STS
    participant E as EC2 API / Security Group
    participant M as Main EC2

    R->>G: OIDC ID Token 요청
    G-->>R: 서명된 JWT 발급
    R->>S: AssumeRoleWithWebIdentity
    Note over S: 발급자, 토큰, IAM 신뢰 정책 검증
    S-->>R: 만료 시간이 있는 AWS 임시 자격 증명
    R->>E: Runner 공인 IPv4/32의 TCP 22 허용
    E-->>R: 생성된 보안 그룹 규칙 ID
    R->>M: SSH 접속 (서버 지문 및 개인 키 확인)
    R->>M: 이미지 갱신 및 기동 검증
    R->>E: 생성한 규칙 ID로 SSH 허용 규칙 삭제
```

**세 가지 보안 계층을 서로 구분했다.**

| 계층 | 검증 대상 | 사용 기술 |
| --- | --- | --- |
| AWS API 인증·인가 | 어떤 실행 주체가 어떤 AWS 자원을 변경할 수 있는가? | OIDC, STS, IAM |
| 네트워크 접근 제어 | 어떤 출발지 IP가 EC2의 SSH 포트에 접근할 수 있는가? | Security Group |
| SSH 인증 | 접속 대상이 올바른 서버이며, 접속 주체가 허가된 계정인가? | SSH 호스트 키 지문, SSH 개인 키 |

OIDC로 AWS API를 호출할 자격을 얻었다고 해서 EC2의 운영체제에 로그인할 수 있는 것은 아니다. 보안 그룹으로 TCP 연결을 허용한 뒤에도 SSH 인증을 거쳐야 한다.

또한 Docker Hub에 이미지를 Push하는 인증과 Spring Boot의 DB, JWT, 메일 등에 사용하는 자격 증명도 위 AWS 인증과 별개이다.

### 5. IAM 설계 — 누가 무엇을 할 수 있는가?

OIDC 제공자를 등록하는 것만으로 GitHub Actions에 AWS 리소스의 변경 권한이 부여되지는 않는다.

**IAM OIDC Provider**

- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

GitHub Actions가 발급하는 OIDC 토큰의 신뢰할 수 있는 발급자를 AWS에 등록했다.

**Trust Policy (신뢰 정책)**

누가 IAM Role을 맡을 수 있는지를 정의한다. 이번에는 카우머치 팀 저장소의 develop 브랜치에 해당하는 토큰으로 제한했다.

```json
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
```

위 코드는 당시 신뢰 정책의 Statement를 발췌한 것이다. `ACCOUNT_ID`는 실제 AWS 계정 ID로 대체해야 한다.

GitHub 조직 저장소이므로 개인 GitHub 아이디가 아닌 저장소 소유자와 이름을 사용했다. 전체 GitHub URL을 입력하는 것도 올바른 subject 형식이 아니다.

이 조건은 해당 저장소의 develop 브랜치 실행 주체를 제한하는 것이지, 특정 CD 워크플로 파일 하나에만 권한을 부여하는 것은 아니다. 해당 브랜치에서 OIDC 토큰을 발급할 수 있는 작업이 조건을 만족할 수 있으므로 워크플로 수정 권한 및 브랜치 보호 역시 중요하다.

재구축 시 GitHub Environment 사용 여부, 불변 ID를 포함하는 subject 형식 또는 subject 커스터마이징이 적용되었는지 확인하고 실제 발급되는 Claim과 신뢰 정책을 일치시켜야 한다.

**Permissions Policy (권한 정책)**

Role을 맡은 주체가 어떤 AWS 작업을 수행할 수 있는지를 정의한다. 필요한 작업은 SSH 인바운드 규칙의 추가 및 삭제뿐이었다.

```json
{
  "Effect": "Allow",
  "Action": [
    "ec2:AuthorizeSecurityGroupIngress",
    "ec2:RevokeSecurityGroupIngress"
  ],
  "Resource": "arn:aws:ec2:ap-northeast-2:ACCOUNT_ID:security-group/CD_SG_ID"
}
```

권한이 필요한 EC2 API 작업뿐 아니라 대상 자원도 Main 서버에 연결한 CD 전용 보안 그룹 하나로 제한했다. 인스턴스 종료, IAM 변경 또는 다른 보안 그룹 변경 등은 이 정책에 부여하지 않았다.

단, 이 정책 자체가 변경 가능한 포트나 CIDR을 TCP 22 및 Runner의 /32로 강제하는 것은 아니다. 지정된 보안 그룹에 대한 인바운드 규칙 추가·삭제 권한이 있으므로, 구체적인 접근 범위는 워크플로에서 제어한다. Role이 탈취되거나 워크플로가 변조되었을 때 해당 그룹을 악용할 가능성은 남아 있다.

신뢰 정책은 **누가 권한을 얻을 수 있는가**, 권한 정책은 **얻은 권한으로 무엇을 할 수 있는가**를 결정한다. 두 조건을 별도로 설계함으로써 최소 권한 원칙을 적용했다.

### 6. 동적 보안 그룹 제어

Main EC2에는 일반 서비스 보안 그룹과 CD 전용 보안 그룹을 함께 연결했다.

| 보안 그룹 | 책임 | 배포 실행 전 | 배포 중 | 배포 완료 후 |
| --- | --- | --- | --- | --- |
| carumuch-main-sg | 서비스 간 통신 및 관리자 접근 | 유지 | 유지 | 유지 |
| carumuch-cd-sg | CD Runner의 SSH 접근 | 인바운드 없음 | Runner IPv4/32의 TCP 22 허용 | 추가한 규칙 삭제 |

EC2에 여러 보안 그룹을 연결하면 허용 규칙이 합쳐져 적용된다. 따라서 CD 전용 그룹에 규칙이 없더라도 일반 서비스 그룹이 허용하는 관리자 접근에는 영향을 주지 않는다.

역으로 일반 그룹에 이미 `0.0.0.0/0`의 SSH 허용 규칙이 있다면 CD 전용 그룹을 비우는 것만으로 SSH 접근을 제한할 수 없다. 두 그룹의 실제 규칙을 함께 확인해야 한다.

**Runner 실행 시점에 접근을 제어하는 방식**

1. Runner에서 `checkip.amazonaws.com`을 이용해 공인 IPv4를 확인하고, Python으로 형식과 공인 주소 여부를 검사한 후 `/32` CIDR로 변환한다.
2. OIDC로 발급받은 AWS 임시 자격 증명을 사용하여 CD 전용 그룹의 TCP 22 인바운드 규칙을 생성한다.
3. AWS가 반환한 보안 그룹 규칙 ID(`sgr-...`)를 Step Output에 저장한다.
4. SSH 포트에 연결할 수 있게 될 때까지 제한된 횟수만큼 연결을 시도한다.
5. SSH 인증 후 배포를 수행하고 애플리케이션 기동을 검증한다.
6. 이번 배포에서 생성한 규칙 ID를 이용해 해당 규칙만 삭제한다.

`/32`는 IPv4 주소 하나를 의미한다. GitHub-hosted Runner 전체 대역이나 인터넷 전체를 허용하는 것과 달리 그 시점에 관측된 출발지 IP만 열어 둘 수 있다. 다만 같은 egress IP를 여러 작업이 공유할 수도 있고 네트워크 경로가 바뀔 수도 있으므로, IP를 Runner의 고유한 신원 증명으로 사용하지는 않는다. SSH 키 인증은 여전히 필요하다.

### 7. GitHub Actions 워크플로의 설계

전체 워크플로는 이미지 빌드·Push Job과 EC2 배포 Job으로 분리했다.

**OIDC 권한을 배포 Job에 한정**

```yaml
permissions:
  contents: read

jobs:
  deploy:
    permissions:
      contents: read
      id-token: write
```

위 YAML은 워크플로 전체와 deploy Job의 권한 설정만 발췌한 것이다. 나머지 Job과 Step 설정은 생략했다.

`id-token: write`는 GitHub OIDC 토큰을 요청할 수 있는 권한이다. 이 설정만으로 AWS 자원을 수정할 수 있는 것은 아니다. AWS의 신뢰 정책과 권한 정책을 별도로 만족해야 한다.

이미지를 빌드하는 Job에는 OIDC 권한이 필요하지 않으므로 AWS 인증을 수행하는 deploy Job에만 부여했다.

**임시 자격 증명 전달 범위 제한**

`aws-actions/configure-aws-credentials`에서 다음 옵션을 사용했다.

- `role-to-assume`: 배포용 IAM Role ARN
- `role-session-name`: GitHub 실행 ID와 재시도 번호를 사용하여 세션 식별
- `output-credentials: true`: 발급받은 임시 자격 증명을 Step Output으로 사용
- `output-env-credentials: false`: AWS 자격 증명을 Job 전체의 환경변수로 자동 등록하지 않음

발급받은 `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`은 보안 그룹을 추가·삭제하는 Step의 환경변수로 전달했다. SSH 배포 Step 및 원격 Spring Boot 컨테이너에 해당 임시 자격 증명을 전달할 이유가 없기 때문이다.

이는 자격 증명의 불필요한 전달을 줄이기 위한 조치이지, 같은 Job 내의 악의적인 Action으로부터 완전히 격리하는 보안 경계는 아니다.

**실행 단위 제어**

- develop 브랜치의 변경을 배포 대상으로 지정했다.
- Concurrency Group을 적용하고 `cancel-in-progress: false`로 실행 중인 배포를 새 실행이 자동으로 취소하지 않도록 했다.
- 이미지 빌드 및 Push가 성공한 이후에만 deploy Job을 실행하여 SSH 포트를 불필요하게 열어 두지 않도록 했다.
- 배포할 이미지는 `latest`가 아니라 해당 Git 커밋 SHA 태그를 사용하고, Nginx 리로드 및 기동 검증을 수행했다.

커밋 SHA 태그는 배포 버전의 추적에 유용하지만, Docker 이미지 태그 자체는 변경될 수 있다. 이미지의 불변성을 강제하거나 서명을 검증하는 공급망 보안까지 구현한 것은 아니다.

### 8. SSH 접근과 남아 있는 자격 증명

| 항목 | 역할 | OIDC 도입 이후 |
| --- | --- | --- |
| AWS_ROLE_ARN | AWS에서 맡을 Role 식별 | GitHub Variable |
| AWS_REGION | AWS 리전 | GitHub Variable |
| EC2_CD_SECURITY_GROUP_ID | 허용 규칙을 수정할 그룹 식별 | GitHub Variable |
| EC2_SSH_KEY | SSH 클라이언트가 접속할 계정의 개인 키 | Secret 유지 |
| EC2_HOST_FINGERPRINT | SSH 서버 호스트 키 지문 검증 | Secret에 등록하여 무결성 관리 |
| DOCKERHUB_TOKEN | 이미지 Push 인증 | Secret 유지 |
| DB, RabbitMQ, JWT, Mail | 애플리케이션 운영에 필요한 인증 정보 | 기존 별도 Secret 유지 |
| AWS 세션 자격 증명 | 보안 그룹 변경을 위한 AWS API 인증 | 실행 시 STS에서 발급 |

SSH 개인 키는 클라이언트의 사용자 인증에 사용하고, SSH Host Fingerprint는 접속한 서버가 신뢰할 수 있는 서버인지 검증하는 데 사용한다. 호스트 지문은 개인 키처럼 비밀로 유지해야 하는 값은 아니지만 신뢰할 수 있는 경로로 확인하고 위조되지 않도록 관리해야 한다.

이번에는 `appleboy/ssh-action`의 `key` 및 `fingerprint`를 모두 지정했다. 단순히 IP 주소가 맞는다는 이유만으로 서버를 신뢰하지 않도록 하기 위한 조치이다.

그리고 `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`라는 애플리케이션용 Mock 변수와 STS가 발급하는 배포용 자격 증명은 서로 다르다. OIDC 도입 때문에 애플리케이션의 Mock 값을 실제 AWS 키로 변경할 필요는 없었다.

배포 계정은 Docker를 직접 실행할 수 있는 ubuntu 계정이므로 높은 수준의 호스트 권한을 가진다. OIDC 도입으로 SSH 개인 키의 위험까지 제거된 것은 아니며, 해당 키의 접근 제한과 유출 대응도 계속 필요하다.

### 9. 성공 여부와 관계없는 접근 규칙 정리

동적 접근 제어에서 가장 중요한 것은 접근 권한을 부여하는 것뿐 아니라 작업이 종료된 뒤 이를 회수하는 것이다.

배포가 실패하면 일반적인 GitHub Actions Step은 실행되지 않을 수 있다. 따라서 다음 조건을 사용했다.

```yaml
if: always() && steps.ingress.outputs.rule_id != ''
```

룰 생성에 성공하여 규칙 ID가 기록되었다면, 배포 성공 또는 실패 여부와 관계없이 해당 ID로 삭제를 시도한다. 규칙 ID를 사용하기 때문에 다른 배포나 관리자가 생성한 허용 규칙을 의도치 않게 삭제할 가능성을 줄일 수 있다.

규칙 삭제 실패 시 오류를 출력하고 Job을 실패 처리하여 수동 점검이 필요하다는 사실을 숨기지 않는다.

**그렇다고 자동 삭제가 보장되는 것은 아니다.**

- Runner가 강제 종료되거나 네트워크가 끊어지면 정리 Step 자체가 실행되지 못할 수 있다.
- AWS API가 규칙을 생성한 직후 Runner가 중단되면 생성된 규칙 ID를 기록하지 못할 수 있다.
- STS 세션이 만료되거나 EC2 API 호출이 실패하면 규칙 삭제에 실패할 수 있다.
- STS 자격 증명의 만료는 이미 변경한 보안 그룹을 원상 복구하지 않는다.
- 동일한 규칙이 남아 있어 다음 배포 시 중복 규칙 오류가 발생할 수 있다.
- 보안 그룹의 연결 추적에 따라 규칙 삭제가 이미 성립한 연결까지 즉시 종료시키는 것은 아닐 수 있다.

즉, 이번 구현은 배포 종료 시 권한을 회수하도록 설계했지만, 보안 그룹 규칙에 자동 만료 TTL을 부여한 것은 아니다. 정리 Step은 최선의 노력(Best Effort)으로 동작하며, 주기적으로 CD 전용 그룹의 잔류 규칙을 점검하는 것이 중요하다.

장기 운영 시에는 실행 식별자나 생성 시각을 추적하고, 배포 Runner와 독립된 정리·알림 작업을 통해 오래된 규칙을 탐지하는 방식도 고려할 수 있다. 이는 이번에 추가 구현한 기능은 아니다.

### 10. 대안 비교 및 선택 이유

| 방식 | 장점 | 단점 및 고려 사항 |
| --- | --- | --- |
| SSH 전체 공개 + 개인 키 | CD 설정이 단순함 | 불필요한 네트워크 접근 노출 |
| GitHub-hosted Runner IP 전체 허용 | 별도 동적 규칙 변경 불필요 | 허용 범위가 넓고 IP 대역 관리 필요 |
| 장기 AWS 키 + 동적 SSH 허용 | 현재 접근 제어 방식과 유사하게 구현 가능 | AWS 키를 지속 보관 및 교체해야 함 |
| **OIDC + 동적 SSH 허용 (선택)** | AWS 장기 키 제거, 접근 시점과 IP 및 권한 범위 제한 | IAM 및 규칙 정리 관리 필요, SSH 개인 키 유지 |
| 고정 IP Runner 또는 Self-hosted Runner | 네트워크 허용 범위 안정화 가능 | 서비스 요건, Runner 운영 및 보안 부담 |
| AWS Systems Manager Run Command | SSH 인바운드 및 SSH 개인 키 없이 원격 명령 실행 가능 | SSM Agent, 인스턴스 권한, 통신 경로, 명령 실행 권한 관리 필요 |

GitHub-hosted Runner와 기존 SSH 배포 흐름을 유지하는 조건에서 OIDC와 동적 접근 제어를 결합했다. 별도의 배포 서버나 관리형 Runner를 마련하지 않고도 AWS 자격 증명과 네트워크 접근을 분리하여 관리할 수 있었기 때문이다.

더 많은 운영 요구사항이 있는 환경이라면 OIDC 인증 이후 Systems Manager Run Command를 호출하는 구조도 검토할 만하다. 이 방식은 EC2에 대한 SSH 인바운드 및 배포용 SSH 키 자체를 제거할 수 있지만, 원격 명령 실행 권한도 강력한 권한이므로 IAM 최소 권한이 여전히 필요하다.

OIDC는 SSH 방식과 SSM 방식 중 하나를 선택하는 기술이 아니다. AWS의 API 인증을 위해 두 방식 모두에서 활용할 수 있다.

### 11. 구축 과정 및 검증 결과

2026년 12월 19~20일에 실제 배포 환경에서 위 구성을 적용했다.

| 발생한 문제 | 원인 및 해결 |
| --- | --- |
| STS Role Assume 실패 | 신뢰 정책의 repository 부분에 GitHub 전체 URL을 입력했다. 조직/저장소 이름을 사용한 subject로 수정했다. |
| OIDC 인증 후 SSH 포트 연결 실패 | CD 전용 보안 그룹을 Main EC2에 연결하지 않았다. 기존 일반 그룹과 함께 연결했다. |
| SSH Fingerprint 형식 및 검증 문제 | 호스트 키 출력 전체가 아닌 실제 SSH 호스트 키의 SHA256 지문을 확인하여 등록했다. |

최종적으로 OIDC 인증, SSH 임시 규칙 추가, 이미지 갱신, 애플리케이션 기동 확인 및 규칙 삭제의 흐름을 검증했다. 실패한 배포에서도 정리 Step이 실행되는 것을 확인했다.

실제 AWS 장기 키를 발급하여 GitHub에 저장하지 않고 CD에 필요한 EC2 API 작업을 수행할 수 있었으며, CD 전용 그룹에는 평상시 SSH 허용 규칙을 상시 유지할 필요가 없어졌다.

다만 실제 키 유출이나 Runner 강제 종료에 대한 보안 실험, 외부 침투 테스트까지 진행한 것은 아니다.

### 12. 실무적인 관점에서의 평가

이번 개선의 핵심은 OIDC라는 기술을 추가한 것 자체보다, 자동 배포에 필요한 권한을 **주체, 대상 자원, 사용 시간, 네트워크 접근 범위**로 나누어 제한했다는 점에 있다.

- 장기간 보관하는 AWS 키 대신 실행 시점에 발급하는 임시 자격 증명을 사용했다.
- 저장소 및 브랜치를 기준으로 AWS Role을 맡을 수 있는 주체를 제한했다.
- 배포용 IAM 권한을 지정된 보안 그룹의 인바운드 규칙 변경으로 한정했다.
- Runner의 SSH 접근 허용과 접속 인증을 분리했다.
- 정상 배포뿐 아니라 배포 실패 이후의 접근 권한 정리까지 고려했다.

이러한 설계는 최소 권한(Least Privilege), 신원 기반 접근 제어, 자격 증명 수명 축소, 필요한 시점에만 접근을 허용하는 JIT(Just-in-Time) 접근 제어의 취지와 맞닿아 있다.

향후 운영 환경으로 발전시킨다면 보호된 브랜치 및 GitHub Environment 승인 정책, 워크플로 수정에 대한 리뷰, 신뢰할 수 있는 외부 Action의 커밋 SHA 고정, CloudTrail 감사 기록, 잔류 보안 그룹 규칙 감시 등을 추가로 검토해야 한다. 이번 실습에서 이 모든 통제를 구현하거나 완전한 Zero Trust 구성을 달성했다고 보기는 어렵다.

---

## ✏️ 메모

- OIDC는 AWS 인증을 위한 신원 연합이며, STS는 실제 AWS API 호출에 사용할 임시 자격 증명을 발급한다.
- Trust Policy는 주체를 제한하고 Permissions Policy는 수행할 수 있는 작업과 자원 범위를 제한한다.
- OIDC 자격 증명, SSH 네트워크 접근, SSH 사용자 인증은 서로 다른 계층이다.
- AWS 임시 키가 만료되어도 SSH 개인 키나 이미 생성된 보안 그룹 규칙은 자동 폐기되지 않는다.
- 이번 배포는 장기 키를 제거한 실제 사고 대응 사례가 아니라, 실제 AWS 장기 키를 발급하지 않도록 예방적으로 설계한 사례이다.

## 📚 참고 및 링크

- [[]]

---

## 🔗 관련 노트

- [[../../카우머치(carumuch) 프로젝트|카우머치(carumuch) 프로젝트]]
