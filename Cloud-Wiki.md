# 설계
[[Big Bang 방식 & 수작업 배포 설계]]

[[CI(지속적 통합) 파이프라인 구축 설계]]

[[CD(지속적 배포) 파이프라인 구축 설계]]

[[Docker 컨테이너화 배포]]

[[K8s기반 오케스트레이션 설계]]

# 구축

## v1

[[단일 인스턴스 배포]]

[[인프라스펙]]

[[Terraform IaC]]

[[Service Level Objective]]

[[무중단 마이그레이션]]

## v2
[&#91;Troubleshooting&#93; Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)](%5BTroubleshooting%5D%20Docker%20%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%EC%97%90%EC%84%9C%20EC2%20IAM%20Role%20%EC%9E%90%EA%B2%A9%EC%A6%9D%EB%AA%85%20%EC%A1%B0%ED%9A%8C%20%EC%8B%A4%ED%8C%A8%20%28IMDSv2%20Hop%20Limit%29)

[&#91;Troubleshooting&#93; CodeDeploy AfterInstall - docker pull no space left on device](%5BTroubleshooting%5D%20CodeDeploy%20AfterInstall%20-%20docker%20pull%20no%20space%20left%20on%20device)

[아키텍처 구성도](인프라스펙#구성도)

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

[[1단계 - 동일 인스턴스 실험]]

[[2단계 - 다른 인스턴스 실험]]

# 장애 대응

## v1
[[HikariCP 커넥션 풀 고갈 장애|hikaricp-connection-pool-exhaustion]]

[[외부 보안 공격에 따른 네트워크 서비스(DHCP) 중단 및 인스턴스 접근 불가 장애 분석]]

## v2

[&#91;Troubleshooting&#93; Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)](%5BTroubleshooting%5D%20Docker%20%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%EC%97%90%EC%84%9C%20EC2%20IAM%20Role%20%EC%9E%90%EA%B2%A9%EC%A6%9D%EB%AA%85%20%EC%A1%B0%ED%9A%8C%20%EC%8B%A4%ED%8C%A8%20%28IMDSv2%20Hop%20Limit%29)

[&#91;Troubleshooting&#93; CodeDeploy AfterInstall - docker pull no space left on device](%5BTroubleshooting%5D%20CodeDeploy%20AfterInstall%20-%20docker%20pull%20no%20space%20left%20on%20device)

[&#91;Troubleshooting&#93; Cloud Map Private DNS에서 .local 사용 시 systemd-resolved SERVFAIL](%5BTroubleshooting%5D-Cloud-Map-Private-DNS%EC%97%90%EC%84%9C-.local-%EC%82%AC%EC%9A%A9-%EC%8B%9C-systemd-resolved-SERVFAIL)
[&#91;Troubleshooting&#93; prod-ec2-caddy 인스턴스 상태 검사 실패 (snapd hang 연쇄 장애)](%5BTroubleshooting%5D%20prod-ec2-caddy%20%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4%20%EC%83%81%ED%83%9C%20%EA%B2%80%EC%82%AC%20%EC%8B%A4%ED%8C%A8%20%28snapd%20hang%20%EC%97%B0%EC%87%84%20%EC%9E%A5%EC%95%A0%29)

[[정리]]
