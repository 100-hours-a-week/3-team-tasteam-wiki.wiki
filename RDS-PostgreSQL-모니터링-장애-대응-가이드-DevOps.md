# RDS PostgreSQL 모니터링 장애 대응 가이드 (DevOps)

## 현재 상태
- 현재 증상: CloudWatch 패널은 보이지만 PostgreSQL 내부 지표(`pg_*`)는 `N/A`.
- 현재 확인값:
  - `up{job="postgres"} = 1`
  - `pg_up{job="postgres"} = 0`
  - `pg_exporter_last_scrape_error{job="postgres"} = 1`
- 판단:
  - `Prometheus <- exporter` 구간은 정상
  - `exporter -> RDS` 구간이 실패 중 (연결/인증/권한/DSN/네트워크)
- 추가 주의:
  - 실제 라벨은 `environment="shared"`, `instance="prod-rds|stg-rds"`
  - 대시보드 변수(`env=prod|stg`) 불일치 시 `No data`가 더 심해짐

---

## 즉시 확인
1. Grafana Explore
```promql
up{job="postgres"}
pg_up{job="postgres"}
pg_exporter_last_scrape_error{job="postgres"}
count by (environment, instance) (up{job="postgres"})
```

2. 모니터링 서버 로그
```bash
docker logs --since 30m alloy | rg -i "postgres|scrape|error|failed|timeout|refused|auth|password|ssl"
```

3. DSN 주입값
```bash
docker exec alloy printenv | rg '^POSTGRES_DSN_PROD=|^POSTGRES_DSN_STG=|^ENVIRONMENT=|^HOSTNAME='
```

4. RDS 연결성
```bash
nc -vz <prod-rds-endpoint> 5432
nc -vz <stg-rds-endpoint> 5432
```

---

## 판정 기준
- `up=1`, `pg_up=0`, `last_scrape_error=1`:
  - exporter가 DB scrape 실패
- `up=1`, `pg_up=1`, `pg_settings_*`/`pg_stat_*` 없음:
  - 권한/collector 범위 점검
- `pg_*` 메트릭 존재 + 대시보드만 `N/A`:
  - 변수/라벨 불일치 문제

---

## 조치 순서
1. DSN 검증
  - `POSTGRES_DSN_PROD`, `POSTGRES_DSN_STG` 값 확인
  - `CHANGE_ME` 잔존 여부 확인
  - 비밀번호 URL 인코딩 확인
2. 네트워크/SG 검증
  - shared monitoring -> RDS `5432/tcp` 허용 여부
3. DB 계정/권한 검증
  - exporter 계정 로그인 가능 여부
  - `pg_monitor` 등 필요한 조회 권한
4. Alloy 재기동 후 재확인
  - `up=1`, `pg_up=1`, `last_scrape_error=0` 확인
5. 대시보드 변수 정렬
  - `env`: 실제 라벨 기반으로 변경 (`shared` 포함)
  - `instance`: `label_values(up{job="postgres", environment=~"$env"}, instance)`

---

## 에러 메시지별 원인
| 로그 패턴 | 원인 | 조치 |
|---|---|---|
| `password authentication failed` | 계정/비밀번호/인코딩 문제 | SSM DSN 수정, 인코딩 재적용 |
| `i/o timeout` | 네트워크 차단 | SG/NACL/Route 점검 |
| `connection refused` | 호스트/포트 오기입 | DSN endpoint/port 재확인 |
| `no such host` | DNS/endpoint 오타 | DSN host 수정 |
| `sslmode` 관련 에러 | SSL 모드 불일치 | 일반적으로 `sslmode=require` 사용 |
| `permission denied` | 권한 부족 | exporter 계정 권한 보강 |

---

## 완료 기준
- `pg_up{job="postgres"} = 1`
- `pg_exporter_last_scrape_error{job="postgres"} = 0`
- `pg_settings_max_connections{job="postgres"}` 값 조회 가능
- 대시보드 `Settings/Database Stats` 패널 복구 확인

---

## 참고 파일
- [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/alloy/alloy-monitoring.alloy](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/alloy/alloy-monitoring.alloy)
- [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/docker-compose.yml](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/monitoring/docker-compose.yml)
- [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/terraform/environments/shared/main.tf](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/v2-docker/terraform/environments/shared/main.tf)
- [/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/rds-monito.json](/Users/devon.woo/Workspace/Tasteam/3-team-Tasteam-cloud/monitoring/rds-monito.json)
