# Cloud Map 기반 Caddy Upstream 해석 구조

작성일: 2026-03-03 (KST)

## 목적

- `v2` 환경에서 Caddy가 Spring Backend의 현재 private IP를 어떻게 찾는지 정리
- Auto Scaling Group 기반 Spring 운영에서 고정 IP 대신 Cloud Map을 써야 하는 이유를 문서화
- `lambda_sd_spring`이 어디에 쓰이는지와 실제 동작 흐름을 명확히 설명

## 한 줄 요약

- Caddy는 `spring.internal.tasteam:8080` 같은 DNS 이름으로 Spring을 찾는다
- Cloud Map은 ASG 자체가 아니라 실제 Spring 인스턴스의 private IP를 관리한다
- `lambda_sd_spring`이 ASG lifecycle 이벤트를 받아 Cloud Map에 인스턴스를 등록/해제한다
- 새 인스턴스는 처음에 `UNHEALTHY`로 등록되고, CodeDeploy `ValidateService` 성공 후 `HEALTHY`가 되면 그때부터 Caddy가 받는다

## 구성 요소

- Caddy
  - `SPRING_UPSTREAM` 값으로 upstream 주소를 받는다
  - 예: `spring.internal.tasteam:8080`
- Cloud Map
  - `spring` 서비스의 private DNS 이름과 현재 인스턴스 IP 목록을 관리한다
  - custom health를 켜서 healthy 인스턴스만 DNS 응답에 포함한다
- Spring ASG
  - 실제 Spring Boot 인스턴스를 생성/교체한다
- `lambda_sd_spring`
  - ASG 인스턴스 launch/terminate 이벤트를 받아 Cloud Map 등록 상태를 맞춘다
- CodeDeploy
  - 새 인스턴스에 현재 revision을 배포하고, `ValidateService` 성공 후 Cloud Map custom health를 `HEALTHY`로 올린다

## `lambda_sd_spring` 이름 뜻

- `lambda`
  - AWS Lambda 함수
- `sd`
  - `service discovery`의 약자
- `spring`
  - 등록 대상 서비스 이름

즉 `lambda_sd_spring`은 "Spring 서비스 디스커버리를 담당하는 Lambda"라는 뜻이다.

## 동작 흐름

```mermaid
flowchart LR
  ASG["ASG spring instances"] --> EV["EventBridge lifecycle event"]
  EV --> L["lambda_sd_spring"]
  L --> CM["Cloud Map service<br/>spring.internal.tasteam"]
  ASG --> CD["CodeDeploy"]
  CD --> VH["ValidateService<br/>health.sh"]
  VH --> CM
  C["Caddy"] --> DNS["VPC DNS resolve"]
  DNS --> CM
  CM --> IP["Current healthy spring private IP(s)"]
  C --> APP["Spring instance:8080"]
```

## 단계별 설명

1. ASG가 Spring 인스턴스를 새로 띄우거나 종료한다.
2. ASG lifecycle 이벤트가 EventBridge로 전달된다.
3. `lambda_sd_spring`이 호출된다.
4. Lambda가 해당 EC2 인스턴스의 private IP를 조회한다.
5. Lambda가 launch 시 Cloud Map `spring` 서비스에 그 private IP와 port `8080`을 `UNHEALTHY` 초기 상태로 등록하고, terminate 시 제거한다.
6. CodeDeploy가 새 인스턴스에 현재 revision을 배포한다.
7. `ValidateService` 단계에서 `/actuator/health`가 통과하면 인스턴스가 자기 자신을 Cloud Map `HEALTHY`로 전환한다.
8. Caddy는 요청을 받을 때 `SPRING_UPSTREAM`에 들어 있는 DNS 이름을 조회한다.
9. DNS가 현재 `HEALTHY` 상태의 Spring private IP만 응답한다.
10. Caddy는 그 IP:8080으로 reverse proxy 한다.

## Cloud Map에는 무엇이 등록되는가

- 등록 대상은 ASG 그룹 자체가 아니다
- 등록 대상은 실제 EC2 인스턴스다
- 더 정확히는 Cloud Map 레코드로 쓰일 수 있는 인스턴스의 private IP와 port다

예시:

- `i-0765d038c20ef641d`
- `10.11.136.49`
- `8080`

즉 Caddy는 "현재 살아 있고, 배포 health check까지 통과한 Spring 인스턴스 IP 목록"을 DNS를 통해 간접적으로 받는다.

## Cloud Map custom health 기준

- launch 시 Lambda는 인스턴스를 `UNHEALTHY`로 등록한다
- CodeDeploy `ValidateService`의 `health.sh`가 성공하면 인스턴스가 자기 자신을 `HEALTHY`로 변경한다
- Caddy는 `spring.internal.tasteam` 조회 시 `HEALTHY` 인스턴스만 받는다

이 구조를 쓰는 이유:

- 인스턴스가 EC2 레벨에서는 살아 있어도 Spring 앱이 아직 안 떴을 수 있다
- 새 인스턴스가 떠도 CodeDeploy가 끝나기 전에는 트래픽을 받으면 안 된다
- 배포 중 기존 인스턴스를 `UNHEALTHY`로 내려 DNS에서 먼저 제외할 수 있다

## 왜 stale IP 정리가 중요한가

stale IP는 이미 종료되었거나 더 이상 요청을 받을 수 없는 인스턴스 IP인데, Cloud Map에는 남아 있는 상태를 의미한다.

stale IP가 남아 있으면:

- Caddy가 죽은 IP를 받아 연결할 수 있다
- 일부 요청이 timeout 또는 502로 실패할 수 있다
- ASG 교체 이후에도 이전 인스턴스로 라우팅하려는 문제가 생길 수 있다

그래서 terminate 시 deregister가 중요하고, 문제가 생겼을 때는 Cloud Map의 등록 인스턴스와 custom health 상태를 같이 확인해야 한다.

## 왜 DNS 해석이 중요한가

Cloud Map 레코드가 정상이어도, Caddy 서버가 그 이름을 해석하지 못하면 upstream으로 쓸 수 없다.

예시:

- Cloud Map에는 `spring.internal.tasteam -> 10.11.136.49`가 정상 등록
- 하지만 Caddy 호스트의 resolver가 그 이름을 못 풀면
- `curl http://spring.internal.tasteam:8080/...` 자체가 실패

즉 운영에서 확인해야 할 것은 두 가지다.

1. Cloud Map에 올바른 인스턴스 IP가 등록되어 있는가
2. Caddy 호스트 또는 Caddy 컨테이너가 그 DNS 이름을 정상 resolve 하는가

둘 중 하나만 깨져도 reverse proxy는 실패한다.

custom health를 쓴 뒤에는 아래도 같이 봐야 한다.

3. 새 인스턴스가 `UNHEALTHY`에서 `HEALTHY`로 정상 승격되었는가

## 현재 Terraform 연결 지점

- Cloud Map namespace/service 생성
  - `v2-docker/terraform/modules/cloud-map`
- ASG lifecycle 이벤트 처리 Lambda
  - `v2-docker/terraform/modules/lambda-sd`
- prod/stg 환경의 모듈 호출
  - `v2-docker/terraform/environments/prod/main.tf`
  - `v2-docker/terraform/environments/stg/main.tf`

## 운영 체크리스트

### Caddy에서 DNS 확인

```bash
getent hosts spring.internal.tasteam
nslookup spring.internal.tasteam 10.11.0.2
```

### Spring health 확인

```bash
curl -m2 http://spring.internal.tasteam:8080/actuator/health
```

### Cloud Map 인스턴스 확인

```bash
aws --profile tasteam-v2 servicediscovery list-instances \
  --region ap-northeast-2 \
  --service-id <cloud-map-service-id>
```

### 새 인스턴스가 HEALTHY로 승격됐는지 확인

```bash
aws --profile tasteam-v2 servicediscovery list-instances \
  --region ap-northeast-2 \
  --service-id <cloud-map-service-id>
curl -m2 http://<spring-private-ip>:8080/actuator/health
```

## 결론

- Caddy는 Cloud Map DNS를 통해 현재 Spring private IP를 찾는다
- ASG 기반 운영에서는 고정 IP보다 Cloud Map이 더 안전하다
- 다만 Cloud Map 등록 상태, custom health, DNS 해석이 동시에 정상이어야 실제 reverse proxy가 동작한다
