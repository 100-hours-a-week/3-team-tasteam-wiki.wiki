# CodeDeploy 롤백 정책

## 목적
- v2 백엔드(`develop`, `main`) 배포 실패 또는 배포 직후 장애 발생 시, CodeDeploy 배포 이력 기준으로 이전 정상 리비전을 재배포하는 운영 기준을 정의합니다.
- 롤백 기준을 GitHub Actions Run Number/JAR 아티팩트가 아니라 CodeDeploy `Deployment ID` + `S3 revision(zip)`으로 통일합니다.

## 적용 범위
- 배포 워크플로우: `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/.github/workflows/ci-cd-full.yml`
- 롤백 워크플로우: `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/.github/workflows/rollback.yml`
- 배포 방식: ECR 이미지 push -> S3(CodeDeploy artifact zip) 업로드 -> CodeDeploy `create-deployment`

## 용어 정리 (중요)
- CodeDeploy 롤백(이 문서의 대상): 이전에 성공한 배포의 S3 리비전을 다시 `create-deployment` 하여 재배포
- `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/deploy/codedeploy/backend/rollback.sh`: Caddy 트래픽 슬롯(blue/green) 전환 래퍼 스크립트
  - 현재 `appspec.yml` 훅에는 연결되어 있지 않음
  - 따라서 GitHub Actions `rollback.yml`의 롤백 정책과 동일 개념이 아님

## 기본 정책
### 1. 롤백 기준 단위
- Deployment ID를 기준으로 롤백합니다.
- 실제 재배포는 해당 Deployment가 사용했던 `revision.s3Location`(아티팩트 zip)을 사용합니다.
- `latest` Docker 태그는 가변 태그이므로 롤백 기준으로 사용하지 않습니다.

### 2. 기본 롤백 모드 (권장)
- `previous_successful`
- 동작 원칙:
  - 최신 배포가 `Succeeded`이면 직전 성공 배포를 롤백 대상으로 선택
  - 최신 배포가 실패/중단 상태이면 가장 최근 성공 배포를 롤백 대상으로 선택

### 3. 명시적 롤백 모드
- `deployment_id`
- 운영자가 특정 CodeDeploy Deployment ID를 직접 지정하여 해당 리비전을 재배포합니다.
- 연속 핫픽스 배포 등으로 자동 선택이 애매할 때 사용합니다.

### 4. 실행 원칙
- 롤백은 `workflow_dispatch` 기반 수동 실행을 원칙으로 합니다.
- 자동 롤백은 사용하지 않습니다.
  - 이유: DB 마이그레이션/환경 설정 변경/외부 장애 상황에서는 자동 롤백이 오히려 장애를 키울 수 있음

## 롤백 실행 절차 (운영)
### GitHub Actions 실행
1. `Backend Rollback (CodeDeploy)` 워크플로우 실행
2. `environment` 선택
   - `develop` -> dev 서버
   - `main` -> prod 서버
3. `rollback_mode` 선택
   - 기본: `previous_successful`
   - 필요 시: `deployment_id`
4. `deployment_id` 모드일 때 `target_deployment_id` 입력 (`d-XXXXXXXXX`)
5. 워크플로우가 새 CodeDeploy 배포를 생성하고 완료까지 대기

### 워크플로우 내부 검증/동작
- OIDC 기반 AWS 인증
- 롤백 대상 Deployment 상태 검증 (`Succeeded`)
- 현재 환경의 CodeDeploy App / Deployment Group 일치 여부 검증
- `revisionType == S3` 검증
- 대상 Deployment의 `revision.s3Location` 추출
- 동일 리비전으로 새 `create-deployment` 실행
- 완료 대기 + Discord 알림 전송

## 롤백 판단 기준 (언제 롤백할지)
다음 조건 중 하나에 해당하면 롤백을 우선 검토합니다.

- CodeDeploy `ValidateService` 실패 (`health.sh` 실패)
- 배포 직후 주요 API 5xx 급증 또는 헬스체크 불안정
- 인증/DB/Redis 연결 오류 등으로 핵심 기능 사용 불가
- 핫픽스보다 롤백이 더 빠르고 안전한 경우

다음 경우는 즉시 롤백보다 원인 확인을 우선합니다.

- DB 스키마가 이미 비가역적으로 변경된 경우
- SSM 파라미터/시크릿 변경이 동시에 반영된 경우
- 외부 인프라 장애(RDS/Redis/네트워크/SSM/ECR)로 코드 문제가 아닌 경우

## DB/마이그레이션 관련 운영 원칙
- 애플리케이션 롤백이 가능하도록 DB 변경은 Backward-compatible 원칙을 우선합니다.
- 파괴적 변경(컬럼 삭제/타입 변경/데이터 삭제)은 단계 배포 또는 별도 복구 절차를 준비한 뒤 진행합니다.
- 앱 롤백만으로 복구되지 않는 변경은 배포 전에 명시합니다.

## 롤백 후 확인 포인트
- CodeDeploy 콘솔에서 새 롤백 Deployment 상태가 `Succeeded`인지 확인
- EC2에서 `tasteam-be` 컨테이너 상태/로그 확인
- `curl http://127.0.0.1:8080/actuator/health` 확인
- 장애 발생 시점의 핵심 사용자 시나리오 재점검

## 운영 커뮤니케이션 메모
- Discord 알림에는 다음 정보가 포함됩니다.
  - 롤백 모드 (`previous_successful` / `deployment_id`)
  - 롤백 기준 배포 ID
  - 새로 생성된 롤백 배포 ID
- 사후 분석 문서에는 원인, 탐지 시점, 롤백 시작 시점, 복구 완료 시점을 기록합니다.

## 제한사항 및 주의사항
- CodeDeploy 배포 이력과 S3 아티팩트가 보존되어 있어야 동작합니다.
- 롤백은 EC2 로컬 이전 이미지 보존에 의존하지 않습니다.
  - 기준은 CodeDeploy의 `revision.s3Location`과 ECR의 해당 이미지 tag입니다.
  - 따라서 `deploy.sh`에서 unused local Docker image를 정리해도 롤백 기준은 유지됩니다.
- 환경 시크릿/SSM 값이 달라졌다면 동일 리비전 재배포 후에도 동작 차이가 발생할 수 있습니다.
- 트래픽 전환용 `traffic.sh`/`rollback.sh`는 별도 도구이며, 현재 기본 복구 수단은 CodeDeploy 재배포 롤백입니다.

## 참고 파일
- `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/.github/workflows/ci-cd-full.yml`
- `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/.github/workflows/rollback.yml`
- `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/deploy/codedeploy/backend/appspec.yml`
- `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/deploy/codedeploy/backend/deploy.sh`
- `/Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be/deploy/codedeploy/backend/rollback.sh`
- [[[Troubleshooting] CodeDeploy AfterInstall - docker pull no space left on device]]
