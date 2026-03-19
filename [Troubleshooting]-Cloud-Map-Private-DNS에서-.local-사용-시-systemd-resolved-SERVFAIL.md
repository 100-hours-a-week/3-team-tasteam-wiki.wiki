| 항목 | 내용 |
|---|---|
| 문서 제목 | Cloud Map Private DNS에서 .local 사용 시 systemd resolved SERVFAIL |
| 문서 식별자 | CL-004-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Clay.Kim(@kimseonj) |
| 최초 작성일 | 2026.03.03 |
| 최종 수정일 | 2026.03.03 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Cloud Map Private DNS에서 .local 사용 시 systemd resolved SERVFAIL

작성일: 2026-03-03 (KST)

## 문제 요약

- Cloud Map Private DNS Namespace를 `internal.tasteam.local`로 사용했다
- AWS Route 53 Private Hosted Zone과 Cloud Map 레코드는 정상 생성되었다
- 하지만 Caddy 서버에서 `spring.internal.tasteam.local` 조회 시 `SERVFAIL`이 발생했다
- 결과적으로 `SPRING_UPSTREAM=spring.internal.tasteam.local:8080` 설정을 바로 사용할 수 없었다

## 증상

### 호스트 기본 resolver 조회 실패

```bash
nslookup spring.internal.tasteam.local
```

결과:

- `127.0.0.53(systemd-resolved)` 응답
- `SERVFAIL`

### Caddy에서 hostname resolve 실패

```bash
curl -v --connect-timeout 2 http://spring.internal.tasteam.local:8080/actuator/health
```

결과:

- `Could not resolve host`

### VPC resolver 직접 조회는 성공

```bash
nslookup spring.internal.tasteam.local 10.11.0.2
```

결과:

- `spring.internal.tasteam.local -> 10.11.136.49`

### Spring 자체는 정상

```bash
curl -m2 http://10.11.136.49:8080/actuator/health
```

결과:

- `{"status":"UP","groups":["liveness","readiness"]}`

## 원인 분석

핵심은 Cloud Map 미등록이 아니라 호스트 DNS resolver였다.

확인된 사실:

- Cloud Map 레코드는 존재했다
- prod VPC의 DNS 설정도 정상이었다
- `AmazonProvidedDNS(10.11.0.2)`로 직접 질의하면 레코드가 응답되었다
- 하지만 호스트 기본 resolver인 `systemd-resolved(127.0.0.53)`는 `.local` 도메인을 정상 전달하지 못했다

즉:

- AWS 쪽 DNS 데이터는 정상
- 호스트 resolver 경로에서 `.local`이 문제를 일으킴

## 왜 `.local`이 문제였나

`.local`은 일반 사설 DNS처럼 보이지만, Linux 환경에서는 mDNS와 충돌하기 쉽다.

특히 `systemd-resolved`는 `.local`을 특별 취급할 수 있어서:

- 일반 unicast DNS로 넘기지 않거나
- 적절한 네임서버를 찾지 못했다고 판단하거나
- `SERVFAIL`로 끝날 수 있다

이번 케이스가 정확히 그 패턴이었다.

## 근본 해결

Cloud Map namespace에서 `.local`을 제거했다.

변경:

- 기존: `internal.tasteam.local`
- 변경: `internal.tasteam`

최종 사용 예:

- `spring.internal.tasteam`

## Terraform 수정 지점

- namespace 이름 변경
  - `v2-docker/terraform/modules/cloud-map/main.tf`
- 출력 DNS 이름 변경
  - `v2-docker/terraform/modules/cloud-map/outputs.tf`

## 적용 시 주의점

Cloud Map namespace 이름 변경은 단순 수정이 아니라 재생성에 가깝다.

따라서:

1. 기존 namespace/service가 삭제된다
2. 새 namespace/service가 생성된다
3. 기존 service에 등록 인스턴스가 남아 있으면 삭제가 막힌다

실제로 `stg`에서는 old service에 registered instance가 남아 있어 아래 오류가 발생했다.

- `ResourceInUse: Service contains registered instances; delete the instances before deleting the service`

이 경우 old service에서 stale instance를 먼저 deregister 해야 한다.

## 왜 stale IP 정리와 DNS 해석이 핵심인가

### stale IP 정리

Cloud Map에는 인스턴스 IP가 등록된다.

문제가 되는 경우:

- 인스턴스는 이미 종료되었는데 Cloud Map에는 IP가 남아 있음
- Caddy는 여전히 그 IP를 받을 수 있음
- 그 결과 일부 요청은 timeout, 502, 연결 실패로 이어질 수 있음

즉 stale IP는 "죽은 인스턴스 주소를 계속 주는 DNS" 문제를 만든다.

### DNS 해석

Cloud Map 레코드가 정상이어도 Caddy가 그 이름을 resolve 하지 못하면 upstream으로 쓸 수 없다.

즉 다음 두 조건이 모두 필요하다.

1. Cloud Map에 현재 살아 있는 인스턴스 IP가 등록되어 있어야 한다
2. Caddy 호스트 또는 컨테이너가 그 DNS 이름을 정상 resolve 해야 한다

둘 중 하나라도 실패하면 reverse proxy는 실패한다.

## 임시 우회 방법

문제 확인 당시에는 아래 방식으로 즉시 우회 가능했다.

```env
SPRING_UPSTREAM=10.11.136.49:8080
```

이 방식은 빠른 복구에는 유용하지만, ASG 교체 시 IP 변경을 자동으로 따라가지 못한다.

## 권장 운영 방식

최종적으로는 다음 구조를 권장한다.

```env
SPRING_UPSTREAM=spring.internal.tasteam:8080
```

그리고 Caddy 컨테이너 재생성:

```bash
docker compose up -d
```

## 체크 명령

### DNS 확인

```bash
getent hosts spring.internal.tasteam
nslookup spring.internal.tasteam 10.11.0.2
```

### Spring health 확인

```bash
curl -m2 http://spring.internal.tasteam:8080/actuator/health
```

### stale 인스턴스 확인

```bash
aws --profile tasteam-v2 servicediscovery list-instances \
  --region ap-northeast-2 \
  --service-id <service-id>
```

## 결론

- 이번 장애의 핵심은 `.local` suffix와 호스트 resolver 충돌이었다
- Cloud Map 자체가 고장 난 것이 아니었다
- 앞으로는 `.local`을 피하고 `internal.tasteam` 같은 namespace를 사용한다
- 운영 안정성은 stale IP 정리와 DNS 해석 정상 여부에 달려 있다

### 상위/연관 문서
- [BE 트러블슈팅 로그](https://github.com/100-hours-a-week/3-team-Tasteam-be/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.03 | Clay.Kim - CLOUD | 트러블슈팅 문서 작성 | - |
