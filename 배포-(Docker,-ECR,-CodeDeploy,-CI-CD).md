# Dockerfile

현재 백엔드 배포는 `app-api/Dockerfile`로 이미지를 빌드하고, GitHub Actions에서 ECR로 push한 뒤 CodeDeploy가 EC2에서 `docker compose`로 실행하는 구조입니다.

## 위치
- `app-api/Dockerfile`
- 런타임 compose: `deploy/codedeploy/backend/docker-compose.backend.yml`
- dev 인프라 compose: `deploy/codedeploy/backend/docker-compose.dev-infra.yml`

## 현재 Dockerfile 구성 (백엔드)
- **멀티 스테이지 빌드**
  - Build stage: `gradle:9.2.1-jdk21`
  - Runtime stage: `amazoncorretto:21`
- 빌드 단계에서 `git` 설치
  - `build.gradle` 내부 git 명령 실행 대응
- 빌드 대상
  - `./gradlew :app-api:bootJar --no-daemon`
- 런타임
  - JAR 복사 후 `java -jar /app/app.jar`
  - `EXPOSE 8080`

## 배포 시 컨테이너 실행 방식
- CodeDeploy 훅에서 `deploy.sh`가 ECR 이미지 pull 후 `docker-compose.backend.yml`로 `backend` 서비스 기동
- 기본 컨테이너명: `tasteam-be`
- 기본 포트: `8080`
- 헬스체크 경로: `/actuator/health`

## dev 환경 추가 동작
- `ENV_NAME=dev`인 경우 `docker-compose.dev-infra.yml`로 DB/Redis를 먼저 기동
  - DB 컨테이너: `tasteam-dev-db` (PostGIS)
  - Redis 컨테이너: `tasteam-dev-redis`
- 이후 백엔드 컨테이너를 기동

# ECR

## 역할
- GitHub Actions가 빌드한 백엔드 이미지를 저장하는 레지스트리
- CodeDeploy 실행 중 EC2가 ECR에서 이미지 pull

## 현재 이미지 태깅 전략 (`.github/workflows/codedeploy-dev-test.yml`)
- SHA 태그: `${{ github.sha }}`
- latest 태그: `latest`
- push 대상
  - `${ECR_REGISTRY}/${ECR_REPOSITORY_BACKEND}:${IMAGE_TAG_SHA}`
  - `${ECR_REGISTRY}/${ECR_REPOSITORY_BACKEND}:${IMAGE_TAG_LATEST}`

## Terraform 관리 위치 (공통/shared)
- 경로: `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-cloud/v2-docker/terraform/environments/shared`
- 주요 리소스
  - `aws_ecr_repository.backend`
  - `aws_iam_role.github_actions_deploy` (GitHub OIDC 배포 Role)
  - `aws_s3_bucket.codedeploy_artifacts` (CodeDeploy 아티팩트 버킷)

## Terraform 기본값 (shared)
- `github_repository`: `100-hours-a-week/3-team-Tasteam-be`
- `codedeploy_artifact_bucket_name`: `tasteam-v2-codedeploy-artifacts`
- `ecr_repository_backend_name`: `tasteam-be`

## ECR 리포지토리 설정 (Terraform)
- 태그 변경 가능: `image_tag_mutability = "MUTABLE"`
- Push 시 이미지 스캔: `scan_on_push = true`
- 암호화: `AES256`

## Terraform 출력값 (shared)
- `github_actions_deploy_role_arn`
- `codedeploy_artifact_bucket_name`
- `ecr_repository_backend_name`
- `ecr_repository_backend_url`

# CodeDeploy

## 현재 배포 방식 (백엔드)
- **단일 인스턴스(Server) 기반 CodeDeploy**
- Blue/Green(ALB 트래픽 제어) 미적용
- CodeDeploy가 EC2에서 훅 스크립트를 실행하고, 실제 앱 기동은 `deploy.sh`가 담당

## 배포 아티팩트 루트 (`deploy/codedeploy/backend`)
- `appspec.yml`
- `deploy.sh`
- `stop.sh`
- `health.sh`
- `docker-compose.backend.yml`
- `docker-compose.dev-infra.yml`
- `.env.deploy` (워크플로우에서 생성)
- 기타 준비 스크립트: `traffic.sh`, `switch.sh`, `rollback.sh` (현재 훅 미연결)

## appspec 훅 순서 (`deploy/codedeploy/backend/appspec.yml`)
1. `ApplicationStop` -> `stop.sh`
2. `AfterInstall` -> `deploy.sh`
3. `ValidateService` -> `health.sh`

## EC2 배포 동작 (`deploy.sh`)
1. `.env.deploy` 로드 (`ENV_NAME`, `AWS_REGION`, `ECR_REGISTRY`, `ECR_REPO_BACKEND`, `IMAGE_TAG`)
2. SSM Parameter Store에서 backend env 조회
   - 경로: `/${ENV_NAME}/tasteam/backend`
   - 저장 위치: `/opt/tasteam/backend.env`
3. `SPRING_PROFILES_ACTIVE=${ENV_NAME}` 주입
4. 필수 키 검증
   - `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `REDIS_HOST`, `REDIS_PORT`
   - `LOG_MAX_FILE_SIZE`, `LOG_MAX_HISTORY`
5. (dev만) DB/Redis compose 기동 및 헬스 확인
6. 배포 전 `docker image prune -af`로 **unused image만 정리**
7. ECR 로그인 및 이미지 pull
8. 기존 백엔드 컨테이너 정리
9. `docker-compose.backend.yml`로 재기동
10. 기동 후 다시 `docker image prune -af` 실행
11. `health.sh`가 `/actuator/health` 반복 검사

## 로컬 Docker 이미지 정리 정책

- 목적: EC2 루트 디스크 부족으로 `docker pull`이 `no space left on device`로 실패하는 문제 방지
- 기본 동작: `deploy.sh`가 pull 전/기동 후 `docker image prune -af` 실행
- 제어 변수: `DOCKER_PRUNE_UNUSED_IMAGES`
  - 기본값: `true`
  - 필요 시 일시 비활성화: `DOCKER_PRUNE_UNUSED_IMAGES=false`
- 정리 범위: **unused image만 정리**
- 제외 범위: volume 정리 미수행
  - dev 환경 DB/Redis 데이터 보호 목적

## 로컬 이미지 보존 전략

- EC2 로컬 이미지는 캐시로 취급한다.
- 롤백 기준은 로컬 이전 이미지가 아니라 다음 두 항목이다.
  - CodeDeploy `revision.s3Location` (배포 아티팩트 zip)
  - ECR의 SHA tag 이미지
- 따라서 로컬 unused 이미지는 정리해도 운영 기준상 문제 없다.

## 관련 장애 사례

- [[[Troubleshooting] CodeDeploy AfterInstall - docker pull no space left on device]]

## Terraform 관리 위치 (dev)
- 경로: `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-cloud/v2-docker/terraform/environments/dev`
- 주요 리소스
  - `aws_codedeploy_app.backend`
  - `aws_codedeploy_deployment_group.backend_dev`
  - `aws_iam_role.codedeploy_service`
  - `aws_iam_instance_profile.dev_backend_ec2`

## Terraform 기본값 (dev)
- `codedeploy_app_name`: `tasteam-backend-dev`
- `codedeploy_deployment_group_name`: `tasteam-backend-dev-dg`
- Deployment Group 기본 설정: `CodeDeployDefault.OneAtATime`
  - 참고: GitHub Actions `create-deployment`에서 현재 `CodeDeployDefault.AllAtOnce`를 명시해 override 중

## IAM / 네트워크 핵심 요구사항 (요약)
- GitHub Actions OIDC Role
  - ECR push
  - S3(CodeDeploy artifact) 업로드
  - CodeDeploy 배포 생성/조회
- EC2 Instance Profile Role
  - ECR pull
  - S3 artifact 다운로드
  - SSM 파라미터 조회
  - `kms:Decrypt`
  - `codedeploy-commands-secure:*` (필요 범위)
- 네트워크
  - ECR / S3 / SSM / CodeDeploy Agent 통신 경로 필요 (NAT 또는 VPC Endpoint)

## 운영 확인 포인트
- CodeDeploy 콘솔에서 훅 성공 여부 확인
  - `ApplicationStop`, `AfterInstall`, `ValidateService`
- EC2 로그
  - CodeDeploy hook 로그: `/opt/codedeploy-agent/deployment-root/.../logs/scripts.log`
  - Agent 로그: `/var/log/aws/codedeploy-agent/codedeploy-agent.log`
  - 앱 로그: `docker logs tasteam-be`
- 디스크/이미지 사용량
  - `df -h`
  - `docker system df`
- 헬스체크
  - `curl http://127.0.0.1:8080/actuator/health`

# CI/CD

## 현재 워크플로우 (dev 테스트용)
- 파일: `.github/workflows/codedeploy-dev-test.yml`
- 이름: `Backend Deploy (CodeDeploy Dev Test)`

## 트리거
- `push`
  - 제외 브랜치: `deploy-prod`, `**/deploy-prod`
  - 경로 필터:
    - `deploy/codedeploy/backend/**`
    - `.github/workflows/codedeploy-dev-test.yml`
- `workflow_dispatch`

## 워크플로우 권한/실행 제어
- `permissions`
  - `id-token: write` (OIDC)
  - `contents: read`
- `concurrency`
  - 그룹: `codedeploy-dev-test`
  - `cancel-in-progress: false`

## 주요 단계
1. `actions/checkout@v4`
2. `aws-actions/configure-aws-credentials@v4`
   - `AWS_DEPLOY_ROLE_ARN`으로 OIDC AssumeRole
3. `aws-actions/amazon-ecr-login@v2`
4. `docker/setup-buildx-action@v3`
5. `docker/build-push-action@v6`
   - `app-api/Dockerfile` 빌드
   - ECR push
   - GHA cache 사용
6. CodeDeploy 아티팩트 패키징
   - `deploy/codedeploy/backend` 기준 zip 생성
   - `.env.deploy` 생성/포함
7. S3 업로드
   - `s3://<CODEDEPLOY_ARTIFACT_BUCKET>/backend/<artifact>.zip`
8. `aws deploy create-deployment`
9. `aws deploy wait deployment-successful`

## 필수 GitHub Secrets
- `AWS_DEPLOY_ROLE_ARN`
- `ECR_REGISTRY`
- `ECR_REPOSITORY_BACKEND`
- `CODEDEPLOY_ARTIFACT_BUCKET`
- `CODEDEPLOY_APP_NAME`
- `CODEDEPLOY_DEPLOYMENT_GROUP`

## 자주 헷갈리는 포인트 (운영 메모)
- `AWS_DEPLOY_ROLE_ARN`에는 **계정 ID가 아니라 Role ARN 전체 문자열**을 넣어야 함
- GitHub Actions의 `env`는 EC2에서 자동으로 보이지 않음
  - 배포용 값은 `.env.deploy` 파일로 아티팩트에 포함해야 함
- 아티팩트 zip 루트에 `appspec.yml`, `deploy.sh` 등 필수 파일이 빠지면 배포 실패
- OIDC Trust Policy `sub`는 실제 저장소(`repo:100-hours-a-week/3-team-Tasteam-be:*`)와 일치해야 함

## 참고 문서 / 구현 파일
- 운영 문서: `docs/spec/tech/deploy/README.md`
- 배포 런북: `deploy/codedeploy/backend/RUNBOOK.md`
- 워크플로우: `.github/workflows/codedeploy-dev-test.yml`
- 테라폼(shared): `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-cloud/v2-docker/terraform/environments/shared`
- 테라폼(dev): `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-cloud/v2-docker/terraform/environments/dev`
