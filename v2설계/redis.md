# V2 Prod Redis EC2 배치 기록

작성일: 2026-02-25 (KST)

## 목적

- `v2-docker`의 `prod` 환경에 Redis 전용 EC2를 추가하는 현재 배치 방식을 기록
- 운영 요구사항 반영
  - Private Subnet 배치
  - Public IP / EIP 미사용
  - PEM 키 자동 생성
  - Redis `6379`는 Spring 앱 서버만 허용
  - SSH `22`는 점프호스트(Caddy) 경유로 제한

## 배치 요약 (현재 결정)

- Redis EC2는 `private subnet`에 배치
- `associate_public_ip_address = false`
- `EIP` 없음
- Redis EC2용 PEM 키 자동 생성 (`manage_key_pair = true`)
- Redis 접속 포트 `6379/tcp`는 Spring ASG 인스턴스만 허용
- SSH `22/tcp`는 Caddy EC2(점프호스트)만 허용

## 점프호스트란?

- 점프호스트는 운영자가 먼저 SSH로 접속하는 **퍼블릭 EC2**를 의미함
- 이 구성에서는 `Caddy EC2`를 점프호스트로 사용
- 경로 예시
  1. 운영자 PC -> Caddy EC2 (public)
  2. Caddy EC2 -> Redis EC2 (private, SSH)

주의:
- "앱서버만 들어올 수 있다"는 표현은 **Redis 서비스 포트(6379)** 기준
- SSH(22)는 운영 접속용이므로 **점프호스트(Caddy)** 기준으로 따로 제한

## 왜 source-marker SG를 추가했는가

`prod`에서 기존 `app_sg`는 Caddy와 Spring ASG가 함께 사용 중이라, Redis SG에서 `app_sg`만 허용하면 Caddy도 Redis `6379` 접근이 가능해진다.

이를 피하기 위해 Redis용 보안 규칙에서 참조할 **source-marker SG**를 추가로 도입했다.

- `caddy_jump_source` SG: Caddy EC2에만 추가 부착 (Redis SSH 22 source 식별용)
- `spring_redis_source` SG: Spring ASG 인스턴스에만 추가 부착 (Redis 6379 source 식별용)

Redis SG는 위 두 marker SG만 참조한다.

## 네트워크/보안 구성 (Prod Redis)

- Redis EC2
  - Subnet: `module.vpc.private_subnet_ids[0]`
  - Public IP: 없음
  - EIP: 없음
- Redis SG (`prod` 전용)
  - Ingress `6379/tcp`: `spring_redis_source` SG만 허용
  - Ingress `22/tcp`: `caddy_jump_source` SG만 허용
  - Egress: 전체 허용 (기본 운영 편의)

## 키(PEM) 생성 방식

- `v2-docker/terraform/modules/ec2`의 `manage_key_pair = true` 사용
- Terraform apply 시
  - AWS Key Pair 등록
  - 로컬 PEM 파일 생성 (`0600`)

파일명 규칙:
- `~/.ssh/{env}-tasteam-{purpose}.pem`
- Redis 예시: `~/.ssh/prod-tasteam-redis.pem`

## 런타임 디렉토리 / Docker Compose 배치

- 운영 경로(권장): `/opt/tasteam/redis`
  - `docker-compose.yml`, `.env`, 운영 스크립트(필요 시)를 이 경로에서 관리
- Alloy 설정 파일 경로(권장): `/opt/tasteam/redis/alloy/alloy-redis.alloy`
- 영속 데이터 경로(권장): `/opt/tasteam/redis/data`
  - 컨테이너 `/data`에 바인드 마운트하여 재시작/재배포 후에도 데이터 유지

참고:
- Spring 운영 패턴과 맞추기 위해 Redis도 `/opt` 기준으로 통일
- 계정 홈 디렉토리(`/home/ubuntu`) 의존을 줄여 운영 표준화/인수인계에 유리

## SSM Parameter Store 연동 (자동)

Redis EC2 생성 후 아래 파라미터를 Terraform에서 자동 관리하도록 구성

- `/${env}/tasteam/backend/REDIS_HOST` -> Redis private IP
- `/${env}/tasteam/backend/REDIS_PORT` -> `6379`

참고:
- 기존 `module.ssm` placeholder 리소스에서 `REDIS_HOST/PORT`를 분리하고,
  `moved` 블록으로 상태 이전을 처리하도록 구성함 (기존 state 충돌 방지 목적)

## 운영 접속 예시 (점프호스트 경유)

### 1) Caddy 점프호스트 접속

```bash
ssh -i ~/.ssh/prod-tasteam-caddy.pem ubuntu@<caddy_public_ip>
```

### 2) Caddy에서 Redis EC2 접속

```bash
ssh -i ~/.ssh/prod-tasteam-redis.pem ubuntu@<redis_private_ip>
```

주의:
- Redis PEM 파일은 운영자 로컬에 생성됨
- 점프호스트에서 2단계 SSH를 하려면 PEM 전달 방식(복사/에이전트포워딩 등) 운영 규칙을 정해야 함
- 더 단순한 운영을 원하면 추후 `SSM Session Manager` 전환 검토 가능

## Redis Compose 실행 경로 (권장)

```bash
sudo mkdir -p /opt/tasteam/redis/data
sudo chown -R 999:999 /opt/tasteam/redis/data

cd /opt/tasteam/redis
docker compose up -d
```

Alloy 환경 변수(`.env`) 예시:

```bash
LOKI_HOST=<shared-monitoring-private-ip>
PROMETHEUS_HOST=<shared-monitoring-private-ip>
ENVIRONMENT=prod
HOSTNAME=prod-redis
```

## systemd 등록 / 운영 절차 (권장)

목적:
- EC2 재부팅 후 Redis를 자동으로 다시 올리기 위해 `docker compose up -d`를 `systemd` 서비스로 관리

레포 템플릿 파일:
- `v2-docker/redis/systemd/tasteam-redis.service`

### 1) 사전 준비

```bash
# docker-compose.yml이 /opt/tasteam/redis 에 있어야 함
ls -l /opt/tasteam/redis/docker-compose.yml

# ubuntu 계정이 docker 명령을 사용할 수 있도록 (권장)
sudo usermod -aG docker ubuntu
```

### 2) systemd 유닛 등록

```bash
sudo cp /opt/tasteam/redis/systemd/tasteam-redis.service /etc/systemd/system/tasteam-redis.service
sudo systemctl daemon-reload
sudo systemctl enable --now tasteam-redis.service
```

참고:
- 서버에 `systemd` 디렉토리까지 업로드하지 않았다면 `tee`로 직접 생성해도 됨
- 유닛 파일은 `docker-compose.yml` 기준으로 작성되어 있음

### 3) 상태 확인

```bash
sudo systemctl status tasteam-redis.service
docker ps
docker exec redis redis-cli ping
```

정상 기준:
- `systemctl status`에 `active (exited)` 표시 (`Type=oneshot` 이므로 정상)
- `docker ps`에 `redis` 컨테이너가 `Up` 상태
- `redis-cli ping` 결과 `PONG`

### 4) 운영 명령 (systemd 기준)

```bash
sudo systemctl start tasteam-redis.service
sudo systemctl stop tasteam-redis.service
sudo systemctl restart tasteam-redis.service
sudo systemctl status tasteam-redis.service
journalctl -u tasteam-redis.service -f
```

운영 규칙(권장):
- `systemd` 등록 후에는 가능하면 수동 `docker compose up/down` 대신 `systemctl`로 관리
- 수동 실행과 `systemd`를 섞어 쓰면 컨테이너 이름/compose 프로젝트 충돌이 발생할 수 있음

## 이번 변경 파일 (Terraform)

- `v2-docker/terraform/environments/prod/main.tf`
- `v2-docker/terraform/environments/prod/outputs.tf`
- `v2-docker/redis/docker-compose.yml`
- `v2-docker/redis/alloy/alloy-redis.alloy`
- `v2-docker/redis/systemd/tasteam-redis.service`

## 후속 작업 (별도)

- Redis 운영 자동화 개선 (예: unit 파일 배포 자동화, CodeDeploy 연동)
- Redis persistence 설정 (`appendonly`, snapshot 정책) 결정
- 백업/복구 전략 문서화
- 모니터링(메트릭/로그/알람) 연결
- SSH 운영 정책 정리 (점프호스트에서 PEM 사용 방식 또는 SSM 전환)
