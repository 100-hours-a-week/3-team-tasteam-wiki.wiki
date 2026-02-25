# v2 Docker Terraform VPC 인스턴스 SG 배치 정리

이 문서는 `v2-docker/terraform`의 Terraform 코드만 기준으로, 환경별 VPC 배치와 인스턴스/DB/보안그룹(SG) 구성을 정리한 문서입니다.

- 기준: 정적 코드 분석 (실제 AWS 상태와 다를 수 있음)
- 대상 환경: `shared`, `prod`, `stg`, `dev`
- 리전/가용영역: 코드 기준 `ap-northeast-2`, `ap-northeast-2a`, `ap-northeast-2c`

## 1. 공통 네트워크 구조 (VPC 모듈)

모든 환경은 공통 `modules/vpc` 모듈을 사용합니다.

- VPC 1개 생성
- Public Subnet 2개 (`2a`, `2c`)
- Private Subnet 2개 (`2a`, `2c`)
- IGW 1개
- Route Table 2개
- Public RT: `0.0.0.0/0 -> IGW`
- Private RT: 기본 상태에서는 외부 라우트 없음 (환경별 NAT/피어링으로 추가됨)

## 2. 환경별 VPC / 인스턴스 배치

### `shared` 환경

- VPC CIDR: `10.10.0.0/16`
- Public Subnets: `10.10.0.0/20`, `10.10.16.0/20`
- Private Subnets: `10.10.128.0/20`, `10.10.144.0/20`

배치 리소스:

- `ec2_monitoring` (EC2, PLG 스택)
  - 서브넷: `private_subnet_ids[0]` (Private)
  - SG: `shared-sg-monitoring`
  - Public IP: 기본값(`false`)로 보임

네트워크 특징:

- `prod`, `stg`, `dev`와 VPC Peering 구성 (모두 Private RT 기준 양방향 라우트 추가)
- `enable_monitoring=true`로 모니터링 SG 생성
- CodeDeploy artifact S3, ECR 등 공용 리소스 생성

### `prod` 환경

- VPC CIDR: `10.11.0.0/16`
- Public Subnets: `10.11.0.0/20`, `10.11.16.0/20`
- Private Subnets: `10.11.128.0/20`, `10.11.144.0/20`

배치 리소스:

- `nat` (NAT EC2)
  - 서브넷: `public_subnet_ids[0]`
  - SG: `prod-sg-nat`
  - EIP 연결됨
  - Private RT 기본 라우트(`0.0.0.0/0`)를 NAT 인스턴스로 설정

- `ec2_caddy` (Reverse Proxy)
  - 서브넷: `public_subnet_ids[0]`
  - SG: `prod-sg-app`
  - Public IP: `true`

- `asg_spring` (Spring Boot Backend ASG)
  - 서브넷: `[private_subnet_ids[0]]` (현재 1개 서브넷만 사용)
  - SG: `prod-sg-app`
  - ASG 크기: min 1 / desired 1 / max 2
  - Cloud Map + Lambda lifecycle 연동 구성

- `rds` (PostgreSQL)
  - DB Subnet Group: `private_subnet_ids` 전체(2개)
  - SG: `prod-sg-rds`
  - `publicly_accessible=false`

추가 네트워크 구성:

- S3 Gateway VPC Endpoint (Private RT 연결)
- `shared`와 Private RT 기반 VPC Peering (shared 환경에서 생성)
- `v1` 레거시 VPC와 별도 Peering
  - `prod` Private RT + Public RT 모두 v1으로 라우트 추가
  - v1 메인 RT에도 prod CIDR 라우트 추가

### `stg` 환경

- VPC CIDR: `10.12.0.0/16`
- Public Subnets: `10.12.0.0/20`, `10.12.16.0/20`
- Private Subnets: `10.12.128.0/20`, `10.12.144.0/20`

현재 Terraform에 정의된 범위:

- VPC/Subnet/IGW/RT
- 공통 SG 세트(`stg-sg-app`, `stg-sg-rds`, `stg-sg-redis`)
- SSM 파라미터 placeholder 생성

현재 미정의(코드 기준):

- EC2/ASG
- NAT 인스턴스
- RDS/Redis 실제 리소스

### `dev` 환경

- VPC CIDR: `10.13.0.0/16`
- Public Subnets: `10.13.0.0/20`, `10.13.16.0/20`
- Private Subnets: `10.13.128.0/20`, `10.13.144.0/20`

배치 리소스:

- `ec2_caddy` (Reverse Proxy)
  - 서브넷: `public_subnet_ids[0]`
  - SG: `dev-sg-app`
  - Public IP: `true`

- `ec2_spring` (Spring Boot 단일 EC2)
  - 서브넷: `private_subnet_ids[0]`
  - SG: `dev-sg-spring` (dev 전용 커스텀 SG)
  - Public IP: `false`

- `nat` (NAT EC2)
  - 서브넷: `public_subnet_ids[0]`
  - SG: `dev-sg-nat`
  - EIP 연결됨
  - Private RT 기본 라우트(`0.0.0.0/0`)를 NAT 인스턴스로 설정

추가 구성:

- 업로드용 S3 버킷
- CodeDeploy 및 EC2 IAM role/profile

## 3. 보안 그룹(SG) 정리

### 공통 SG (`modules/security`)

#### `*-sg-app` (Application SG)

- Inbound
  - `22/tcp` from `0.0.0.0/0` (SSH)
  - `80/tcp` from `0.0.0.0/0` (HTTP)
  - `443/tcp` from `0.0.0.0/0` (HTTPS)
  - 조건부(`shared_vpc_cidr` 설정 시):
    - `8080/tcp` from `shared_vpc_cidr` (Prometheus scrape - Spring Actuator)
    - `12345/tcp` from `shared_vpc_cidr` (Prometheus scrape - Alloy metrics)
- Outbound
  - All traffic to `0.0.0.0/0`

적용 예:

- `dev` Caddy (`dev-sg-app`)
- `prod` Caddy (`prod-sg-app`)
- `prod` Spring ASG 인스턴스 (`prod-sg-app`)

#### `*-sg-rds` (RDS SG)

- Inbound
  - `5432/tcp` from `*-sg-app` only
- Outbound
  - All traffic

참고:

- `prod`에서는 실제 RDS에 사용됨
- `dev/stg/shared`에서는 SG는 생성되지만 RDS 리소스는 코드상 없음

#### `*-sg-redis` (Redis SG)

- Inbound
  - `22/tcp` from `0.0.0.0/0` (SSH)
  - `6379/tcp` from `*-sg-app` only
  - 조건부(`shared_vpc_cidr` 설정 시):
    - `12345/tcp` from `shared_vpc_cidr` (Alloy metrics)
- Outbound
  - All traffic

참고:

- 현재 Terraform 코드에서 Redis 실제 인스턴스/ElastiCache 리소스는 보이지 않음 (SG만 정의됨)

#### `*-sg-monitoring` (Monitoring SG, shared만)

- 생성 조건: `enable_monitoring=true`
- Inbound
  - `22/tcp` from `0.0.0.0/0`
  - `3000/tcp` from `0.0.0.0/0` (Grafana)
  - `3100/tcp` from `0.0.0.0/0` (Loki)
  - `9090/tcp` from `0.0.0.0/0` (Prometheus)
- Outbound
  - All traffic

### 환경별 추가 SG

#### `dev-sg-spring` (dev 전용 커스텀 Spring SG)

- Inbound
  - `22/tcp` from `0.0.0.0/0`
  - `8080/tcp` from `dev-sg-app` only (Caddy -> Spring)
- Outbound
  - All traffic

#### `*-sg-nat` (NAT 인스턴스 SG, dev/prod)

- Inbound
  - All protocols/ports from 해당 VPC CIDR 전체
- Outbound
  - All traffic to `0.0.0.0/0`

## 4. 라우팅 / VPC 피어링 관점 요약

### 공통

- 각 환경은 Public/Private RT가 분리됨
- Public RT는 IGW 사용

### `dev`, `prod` NAT 경유 아웃바운드

- `nat` 모듈이 Private RT에 `0.0.0.0/0` 라우트를 추가
- Private 서브넷의 EC2(예: Spring, ASG)는 NAT EC2를 통해 외부 통신

### `shared` ↔ `dev/stg/prod` 피어링

- `shared` 환경에서 `vpc-peering` 모듈로 생성
- 양쪽 모두 Private RT에 상대 VPC CIDR 라우트 추가
- `dev/stg/prod`의 공통 SG(`*-sg-app`, `*-sg-redis`)에는 `shared_vpc_cidr` 기반 메트릭 포트 규칙이 있어, shared VPC에서 일부 메트릭 접근 경로로 쓰이도록 설계된 것으로 보임

### `prod` 추가 네트워크

- S3 Gateway Endpoint를 Private RT에 붙여 S3 접근 일부를 NAT 우회
- v1 레거시 VPC와 별도 Peering 및 라우트 구성

## 5. 빠른 구조도 (개념)

```mermaid
flowchart LR
  Internet["Internet"] --> CaddyProd["prod caddy (EC2, public subnet)"]
  CaddyProd --> SpringProd["prod spring (ASG, private subnet)"]
  SpringProd --> RDSProd["prod RDS PostgreSQL (private subnets)"]

  Internet --> CaddyDev["dev caddy (EC2, public subnet)"]
  CaddyDev --> SpringDev["dev spring (EC2, private subnet)"]

  SharedMon["shared monitoring (EC2, private subnet)"] -->|VPC Peering| ProdVpc["prod VPC internal targets"]
  SharedMon -->|VPC Peering| DevVpc["dev VPC internal targets"]

  SpringProd -->|Private RT default route| NatProd["prod NAT EC2 (public subnet + EIP)"]
  SpringDev -->|Private RT default route| NatDev["dev NAT EC2 (public subnet + EIP)"]
  NatProd --> Internet
  NatDev --> Internet
```

## 6. 확인 필요 사항 (Terraform 코드 기준)

1. `prod` 백엔드 ASG가 `prod-sg-app`을 사용하지만, `prod-sg-app`의 `8080` 인바운드는 `shared_vpc_cidr(10.10.0.0/16)`에서만 허용됩니다.
   - `prod` Caddy는 `10.11.0.0/16` 대역이므로, Terraform 외부에서 추가 SG 규칙이 없다면 `Caddy -> Spring:8080`이 차단될 가능성이 있습니다.
   - 반면 `dev`는 `dev-sg-spring`에서 `dev-sg-app -> 8080` 규칙을 별도로 정의해둔 상태입니다.

2. `shared`의 모니터링 EC2는 Private Subnet에 배치되지만, Terraform 코드상 `shared` 환경에는 NAT/VPC Endpoint가 보이지 않습니다.
   - 외부 인터넷/AWS API 접근이 필요한 동작(패키지 설치, 이미지 pull, 일부 AWS API 호출)이 있다면 경로 확인이 필요합니다.

3. `prod` ASG는 현재 `private_subnet_ids[0]` 단일 서브넷만 사용합니다.
   - 서브넷은 2개 생성되지만 ASG 자체는 단일 AZ 배치에 가깝습니다.

4. `prod-sg-app`은 `22/80/443`을 전세계(`0.0.0.0/0`)에 개방하고 있으며, 이 SG가 Caddy뿐 아니라 Spring ASG에도 재사용됩니다.
   - 의도된 설계인지(단순화) 또는 Caddy/Backend 분리 SG가 필요한지 검토 여지가 있습니다.

## 7. 참고한 주요 파일

- `v2-docker/terraform/modules/vpc/main.tf`
- `v2-docker/terraform/modules/security/main.tf`
- `v2-docker/terraform/modules/ec2/main.tf`
- `v2-docker/terraform/modules/asg/main.tf`
- `v2-docker/terraform/modules/rds/main.tf`
- `v2-docker/terraform/modules/nat/main.tf`
- `v2-docker/terraform/modules/vpc-peering/main.tf`
- `v2-docker/terraform/modules/cloud-map/main.tf`
- `v2-docker/terraform/environments/shared/main.tf`
- `v2-docker/terraform/environments/prod/main.tf`
- `v2-docker/terraform/environments/stg/main.tf`
- `v2-docker/terraform/environments/dev/main.tf`
