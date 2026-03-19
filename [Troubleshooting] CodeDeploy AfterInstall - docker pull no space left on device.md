| 항목 | 내용 |
|---|---|
| 문서 제목 | CodeDeploy AfterInstall - docker pull no space left on device |
| 문서 식별자 | CL-001-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Clay.Kim(@kimseonj) |
| 최초 작성일 | 2026.03.01 |
| 최종 수정일 | 2026.03.01 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# CodeDeploy AfterInstall - docker pull no space left on device

## 증상

CodeDeploy `AfterInstall` 단계에서 `deploy.sh`가 ECR 이미지를 pull 하던 중 아래 오류로 배포가 실패했다.

```text
failed to extract layer ... /app/app.jar: no space left on device
```

배포 로그 위치:

- `/opt/codedeploy-agent/deployment-root/.../logs/scripts.log`

## 원인

원인은 애플리케이션 코드가 아니라 EC2 루트 디스크 부족이었다.

- `/dev/root`: `20G` 중 `19G` 사용, 여유 `228M`
- `docker system df`: 이미지 `50개`, 총 `16.1GB`
- `/var/lib/containerd`: `15GB`
  - `io.containerd.content.v1.content`: `6.7GB`
  - `io.containerd.snapshotter.v1.overlayfs`: `8.4GB`

즉, 이전 배포에서 누적된 Docker 이미지/레이어 때문에 새 이미지 레이어를 `/var/lib/containerd`에 풀지 못했다.

## 영향

- CodeDeploy `AfterInstall` 실패
- 새 backend 컨테이너 기동 불가
- dev 환경에서는 local DB/Redis 컨테이너까지 함께 사용하므로 루트 볼륨 `20GB`에서 재발 가능성이 높다

## 장애 당시 확인 내용

용량 주범이 아닌 항목도 함께 확인했다.

- `/opt/codedeploy-agent/deployment-root`: `1.5M`
- `/var/log/journal`: `193M`

즉 CodeDeploy 아티팩트나 journald 로그가 아니라 Docker/containerd 이미지 캐시가 핵심 원인이었다.

## 즉시 대응

사용하지 않는 Docker 이미지를 정리해서 공간을 확보했다.

```bash
docker image prune -af
df -h
docker system df
```

정리 결과:

- reclaimed space: `6.721GB`
- `/dev/root`: `20G` 중 `5.6G` 사용, `14G` 여유

## 영구 대응

`deploy/codedeploy/backend/deploy.sh`에 아래 정책을 반영했다.

1. 이미지 pull 전에 `docker image prune -af`
2. 새 backend 컨테이너 기동 후 다시 `docker image prune -af`
3. 기본값은 실행(`DOCKER_PRUNE_UNUSED_IMAGES=true`)
4. 필요 시 일시적으로만 비활성화 가능

```bash
DOCKER_PRUNE_UNUSED_IMAGES=false
```

## 왜 이미지 정리만 하고 볼륨 정리는 하지 않는가

- 이번 장애의 원인은 Docker **image/layer cache** 누적이다.
- dev 환경은 DB/Redis 데이터를 사용하므로 공격적인 `docker system prune --volumes`는 위험하다.
- 따라서 운영 기본값은 `docker image prune -af`만 수행한다.

## 롤백 관점 정리

로컬 EC2에 이전 이미지를 남겨두는 것을 롤백 전략으로 사용하지 않는다.

- 배포 기준: CodeDeploy `revision.s3Location` (배포 아티팩트 zip)
- 실행 이미지 기준: ECR의 immutable SHA tag

즉 로컬 unused 이미지 정리는 허용하고, 롤백 기준은 CodeDeploy + ECR에 둔다.

## 후속 권장 사항

1. dev backend EC2 루트 볼륨을 `20GB`에서 `30~50GB`로 증설
2. 정기적으로 `docker system df` 확인
3. ECR lifecycle 정책은 로컬 이미지 정리와 별개로 관리

## 관련 문서

- [[배포 (Docker, ECR, CodeDeploy, CI/CD)]]
- [[CodeDeploy 롤백 정책]]

### 상위/연관 문서
- [BE 트러블슈팅 로그](https://github.com/100-hours-a-week/3-team-Tasteam-be/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.01 | Clay.Kim - CLOUD | 트러블슈팅 문서 작성 | - |
