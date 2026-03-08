# 설계
[[Big Bang 방식 & 수작업 배포 설계]]

[[CI(지속적 통합) 파이프라인 구축 설계]]

[[CD(지속적 배포) 파이프라인 구축 설계]]

[[Docker 컨테이너화 배포]]

[[K8s기반 오케스트레이션 설계]]

# 구축

## v1

[[단일 인스턴스 배포]]

[[Terraform IaC]]

[[Service Level Objective]]

[[무중단 마이그레이션]]

## v2
[[[Troubleshooting] Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)]]

[[[Troubleshooting] CodeDeploy AfterInstall - docker pull no space left on device]]

[[아키텍처 구성도]]

[[Cloud Map 기반 Caddy Upstream 해석 구조]]

[[배포 (Docker, ECR, CodeDeploy, CI/CD)]]

[[현재 상태 기준 배포 운영 런북]]

[[v2 프론트 배포 변경점 정리]]

[S3 이관 정리 및 정책](S3-이관-정리-및-정책)

[[CodeDeploy 롤백 정책]]

[[v2 Docker Terraform VPC 인스턴스 SG 배치 정리]]

[[무중단 마이그레이션]]

[[DB 무중단 마이그레이션]]

[[리허설 진행 상태]]

[[인프라스펙]]

[[1단계 - 동일 인스턴스 실험]]

[[2단계 - 다른 인스턴스 실험]]

# 장애 대응

## v1
[[HikariCP 커넥션 풀 고갈 장애|hikaricp-connection-pool-exhaustion]]

[[외부 보안 공격에 따른 네트워크 서비스(DHCP) 중단 및 인스턴스 접근 불가 장애 분석]]

## v2

[[[Troubleshooting] Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)]]

[[[Troubleshooting] CodeDeploy AfterInstall - docker pull no space left on device]]

[[[Troubleshooting] Cloud Map Private DNS에서 .local 사용 시 systemd-resolved SERVFAIL]]
[[[Troubleshooting] prod-ec2-caddy 인스턴스 상태 검사 실패 (snapd hang 연쇄 장애)]]
