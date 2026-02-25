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

## 이번 변경 파일 (Terraform)

- `v2-docker/terraform/environments/prod/main.tf`
- `v2-docker/terraform/environments/prod/outputs.tf`

## 후속 작업 (별도)

- Redis 설치/실행 방식 확정 (Docker compose / systemd / native)
- Redis persistence 설정 (`appendonly`, snapshot 정책) 결정
- 백업/복구 전략 문서화
- 모니터링(메트릭/로그/알람) 연결
- SSH 운영 정책 정리 (점프호스트에서 PEM 사용 방식 또는 SSM 전환)
