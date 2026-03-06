# RDS PostgreSQL 모니터링 장애 대응 가이드 (DevOps)

## 1. 목적
- Grafana RDS 대시보드에서 CloudWatch 패널은 보이는데 PostgreSQL 내부 지표(`pg_*`)가 `N/A`로 표시되는 문제를 빠르게 분류/복구한다.
- 대상 스택: `Grafana -> Prometheus -> Alloy(prometheus.exporter.postgres) -> AWS RDS PostgreSQL`

---

## 2. 현재 케이스 요약 (이번 장애 패턴)
- `up{job="postgres"} = 1` : Prometheus가 exporter 엔드포인트 scrape 자체는 성공
- `pg_up{job="postgres"} = 0` : exporter가 DB 연결/조회 실패
- `pg_exporter_last_scrape_error{job="postgres"} = 1` : 마지막 scrape 에러

해석:
- Grafana 문제 아님
- Prometheus 다운 문제 아님
- 핵심 원인: `Alloy postgres exporter -> RDS` 구간 실패

---

## 2-1. 현재까지 확인된 진행 내역 (인계용)
- 대시보드 구조 확인:
  - CloudWatch 패널(`CPUUtilization`, `FreeableMemory`, `FreeStorageSpace`)은 정상 표시
  - Prometheus 기반 PostgreSQL 패널(`pg_settings_*`, `pg_stat_*`)은 `N/A` 또는 `No data`
- Grafana Explore 검증 결과:
  - `up{job="postgres"}`: `prod-rds`, `stg-rds` 모두 `1`
  - `pg_up{job="postgres"}`: `prod-rds`, `stg-rds` 모두 `0`
  - `pg_exporter_last_scrape_error{job="postgres"}`: `prod-rds`, `stg-rds` 모두 `1`
  - `pg_settings_max_connections{job="postgres"}`: `No data`
- 라벨 매칭 확인:
  - 실제 라벨 `environment="shared"`, `instance in (prod-rds, stg-rds)`
  - 기존 대시보드 변수값 `env=prod|stg`와 불일치 시 추가적으로 `No data` 발생 가능
- 결론:
  - 수집 파이프라인 중 `Prometheus <- Alloy exporter` 구간은 살아있음
  - `Alloy exporter -> RDS` 구간 실패(연결/권한/DSN/네트워크)로 분류

---

## 3. 빠른 분류 절차 (5분)

### 3-1. Grafana Explore (Prometheus)
아래 순서대로 실행:

```promql
up{job="postgres"}
```

```promql
pg_up{job="postgres"}
```

```promql
pg_exporter_last_scrape_error{job="postgres"}
```

```promql
pg_settings_max_connections{job="postgres"}
```

판정:
- `up=0` 또는 시계열 없음: exporter 자체 비정상/미배포
- `up=1` + `pg_up=0` + `last_scrape_error=1`: DB 연결/권한/DSN 문제
- `pg_up=1`인데 일부 지표만 없음: collector/권한 범위 문제

### 3-2. 대시보드 변수 매칭 확인
실제 라벨값 확인:

```promql
count by (environment, instance) (up{job="postgres"})
```

현재 운영 라벨 예시:
- `environment="shared"`
- `instance="prod-rds"`, `instance="stg-rds"`

주의:
- 대시보드 `env=prod/stg`처럼 실제 라벨과 불일치하면 쿼리 매칭 실패

---

## 4. 설정 기준 (대시보드/쿼리)

## 4-1. Prometheus 패널 필터 표준
권장 필터:

```promql
{job="postgres", environment=~"$env", instance=~"$instance"}
```

권장 변수:
- `env`: `label_values(up{job="postgres"}, environment)`
- `instance`: `label_values(up{job="postgres", environment=~"$env"}, instance)`
- `datname`: `label_values(pg_stat_database_numbackends{job="postgres", environment=~"$env", instance=~"$instance"}, datname)`
- `mode`: `label_values(pg_locks_count{job="postgres", environment=~"$env", instance=~"$instance"}, mode)`

### 4-2. CloudWatch 변수와 분리
- `rds_instance`는 CloudWatch 패널 전용
- Prometheus 패널은 `instance` 라벨로 필터

---

## 5. DevOps 점검 포인트 (우선순위)

### 5-1. Alloy 로그 확인
```bash
docker logs --since 30m alloy | rg -i "postgres|scrape|error|failed|timeout|refused|auth|password|ssl"
```

### 5-2. 런타임 환경변수 확인
```bash
docker exec alloy printenv | rg '^POSTGRES_DSN_PROD=|^POSTGRES_DSN_STG=|^ENVIRONMENT=|^HOSTNAME='
```

확인 항목:
- DSN 값 비어있지 않은지
- `CHANGE_ME` 잔존 여부
- 비밀번호 URL 인코딩 적용 여부

### 5-3. 네트워크 확인 (모니터링 서버 -> RDS)
```bash
nc -vz <prod-rds-endpoint> 5432
nc -vz <stg-rds-endpoint> 5432
```

### 5-4. RDS 보안그룹 확인
- shared monitoring 대역에서 RDS `5432/tcp` 인바운드 허용 여부
- 환경(prod/stg) 모두 확인

### 5-5. DB 계정/권한 확인
- exporter 계정 로그인 가능 여부
- 필요한 통계 뷰 조회 권한(`pg_monitor` 등) 보유 여부

---

## 6. 에러 메시지별 원인/조치

| 로그 패턴 | 원인 | 조치 |
|---|---|---|
| `password authentication failed` | 계정/비밀번호 불일치, URL 인코딩 누락 | SSM DSN 수정, 비밀번호 인코딩 재적용 |
| `i/o timeout`, `connect: connection timed out` | 네트워크 차단(SG/NACL/Route) | 5432 접근 경로 점검/허용 |
| `connection refused` | 대상 호스트/포트 오기입, RDS endpoint 오류 | DSN host/port 재검증 |
| `no such host` | DNS/endpoint 오타 | DSN endpoint 수정 |
| `SSL is not enabled` / `sslmode` 오류 | sslmode 불일치 | RDS는 일반적으로 `sslmode=require` 사용 |
| `permission denied for relation` / `pg_*` 조회 실패 | exporter 계정 권한 부족 | 권한 부여(`pg_monitor` 등), 필요한 확장/뷰 확인 |

---

## 7. DSN 운영 기준

SSM 파라미터:
- `/shared/tasteam/monitoring/POSTGRES_DSN_PROD`
- `/shared/tasteam/monitoring/POSTGRES_DSN_STG`

형식:
```text
postgresql://<user>:<url-encoded-password>@<rds-endpoint>:5432/tasteam?sslmode=require
```

주의:
- 비밀번호 특수문자 URL 인코딩 필수
- Terraform 초기값(`CHANGE_ME`)이 운영값으로 남지 않게 관리

---

## 8. 배포/반영 체크리스트

1. SSM DSN 값 검증 (`prod`, `stg`)
2. 모니터링 서버에서 최신 `.env` 반영 확인
3. `docker compose up -d` 또는 alloy 재시작
4. `up{job="postgres"} == 1` 확인
5. `pg_up{job="postgres"} == 1` 확인
6. `pg_exporter_last_scrape_error{job="postgres"} == 0` 확인
7. `pg_settings_max_connections{job="postgres"}` 값 확인
8. Grafana 대시보드에서 `env/instance` 변수 매칭 확인

---

## 9. 관련 파일
- Alloy postgres scrape 설정: [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/alloy/alloy-monitoring.alloy](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/alloy/alloy-monitoring.alloy)
- 모니터링 compose: [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/docker-compose.yml](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/docker-compose.yml)
- SSM/DSN IaC: [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/terraform/environments/shared/main.tf](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/terraform/environments/shared/main.tf)
- 대시보드 JSON: [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/rds-monito.json](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/rds-monito.json)
