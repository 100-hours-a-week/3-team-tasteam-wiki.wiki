| 항목 | 내용 |
|---|---|
| 문서 제목 | Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit) |
| 문서 식별자 | CL-002-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Clay.Kim(@kimseonj) |
| 최초 작성일 | 2026.02.27 |
| 최종 수정일 | 2026.02.27 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)

작성일: 2026-02-26 (KST)

## 증상

- Spring 서비스에서 S3 URL 생성/Presigned URL 생성 시 다음과 같은 예외 발생
- `Unable to load AWS credentials from any provider in the chain`
- 로그 체인 마지막에 `EC2ContainerCredentialsProviderWrapper ... Unauthorized (401)` 표시

예시 로그 핵심:

```text
Unable to load AWS credentials from any provider in the chain ...
com.amazonaws.auth.EC2ContainerCredentialsProviderWrapper ... Unauthorized (Status Code: 401)
```

## 결론 (핵심)

- **S3 권한(IAM policy) 문제 아님**
- **EC2 호스트는 IAM Role 자격증명을 정상적으로 받지만, Docker 컨테이너 내부에서 IMDSv2 자격증명 조회가 실패**한 문제
- 원인: EC2 Metadata Options의 `http_put_response_hop_limit = 1`
  - Docker 컨테이너에서 IMDSv2 사용 시 일반적으로 `2` 필요

## 확인한 사실

### 1) EC2 호스트에서는 정상

호스트에서 IMDSv2 토큰 및 IAM Role 조회 성공:

```bash
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

호스트에서 STS 호출 성공:

```bash
aws sts get-caller-identity
```

### 2) 컨테이너 내부에서는 실패

- Spring 컨테이너 내부에서 IMDSv2 토큰 요청(`PUT /latest/api/token`)이 멈추거나 실패
- 환경변수(`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)가 없는 것은 정상(Instance Profile 사용 구조)

## 원인 분석

`v2-docker` 환경에서 Spring이 Docker 컨테이너로 실행되고 있었고, EC2 인스턴스의 metadata 옵션이 아래처럼 설정되어 있었음:

- `http_tokens = required` (IMDSv2 강제) ✅
- `http_put_response_hop_limit = 1` ❌

이 설정에서는 호스트는 IMDS 접근이 가능하지만, Docker 네트워크 hop을 거치는 컨테이너 내부 애플리케이션이 IMDSv2 토큰/자격증명을 정상적으로 가져오지 못할 수 있다.

## 해결

### 1) 즉시 조치 (운영 중 인스턴스 수동 수정)

로컬에서 `tasteam-v2` 프로필로 EC2 metadata 옵션 수정:

```bash
AWS_PROFILE=tasteam-v2 aws ec2 modify-instance-metadata-options \
  --instance-id <INSTANCE_ID> \
  --http-endpoint enabled \
  --http-tokens required \
  --http-put-response-hop-limit 2 \
  --region ap-northeast-2
```

적용 확인:

```bash
AWS_PROFILE=tasteam-v2 aws ec2 describe-instances \
  --instance-ids <INSTANCE_ID> \
  --region ap-northeast-2 \
  --query 'Reservations[0].Instances[0].MetadataOptions'
```

> 참고: EC2 내부에서 같은 명령을 실행하면 `UnauthorizedOperation`가 날 수 있음.  
> (`dev-backend-ec2-role`에 `ec2:ModifyInstanceMetadataOptions` 권한이 없기 때문이며, 일반적으로 앱 역할에 이 권한은 불필요함)

### 2) 영구 조치 (Terraform 반영)

아래 Terraform 모듈에서 metadata hop limit을 `1 -> 2`로 변경:

- `v2-docker/terraform/modules/ec2/main.tf`
- `v2-docker/terraform/modules/asg/main.tf`

변경 내용:

```hcl
metadata_options {
  http_endpoint               = "enabled"
  http_tokens                 = "required"
  http_put_response_hop_limit = 2
}
```

## 검증 방법

### A. 컨테이너 내부 IMDS 확인

```bash
docker exec -it <spring-container> sh

TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

기대값:
- `dev-backend-ec2-role` 또는 `prod-tasteam-asg-spring-role`

### B. 애플리케이션 기능 확인

- `getMyProfile` 등 이미지 URL 생성이 포함된 API 재호출
- S3 Presigned URL 생성 API 재호출
- `Unable to load AWS credentials...` 예외 사라졌는지 확인

## 이번 이슈에서 헷갈리기 쉬운 포인트

- IAM policy에 `s3:PutObject`, `s3:GetObject` 권한이 있어도 **자격증명 획득(IMDS)** 단계가 실패하면 S3 호출 전 단계에서 에러가 발생함
- 따라서 에러 메시지가 S3 관련으로 보이더라도, 먼저 **호스트/컨테이너별 IMDS 접근 여부**를 분리해서 확인하는 것이 빠름

### 상위/연관 문서
- [BE 트러블슈팅 로그](https://github.com/100-hours-a-week/3-team-Tasteam-be/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.27 | Clay.Kim - CLOUD | 트러블슈팅 문서 작성 | - |
