## 1. 스크랩 대상 정보

- **메트릭 엔드포인트**
    
    ```
    GET /actuator/prometheus
    ```
    
- **내부 포트/도메인**
    - `tasteam-api-1:8080`
    - `tasteam-api-2:8080`
- **스크랩 주기 권장**
    - `15초`
- **Prometheus 라벨**
    - `service="tasteam-api"`
    - `environment="dev" | "stg" | "prod"`

---

## 2. 노출 메트릭 목록

| 메트릭 | 타입 | 설명 |
| --- | --- | --- |
| `ws_connections_active` | gauge | 현재 활성 WebSocket 연결 수 |
| `ws_connect_total` | counter | WebSocket 연결 누적 횟수 |
| `ws_disconnect_total` | counter | WebSocket 연결 해제 누적 횟수 |
| `ws_disconnect_by_reason_total{reason}` | counter | 사유별 연결 해제 누적 횟수 |
| `ws_heartbeat_timeout_total` | counter | Heartbeat timeout 발생 횟수 |
| `ws_reconnect_total` | counter | 같은 memberId가 최근 1분 내 다시 연결된 경우를 서버가 재연결로 감지한 횟수 |
| `ws_session_lifetime_seconds_*` | histogram | 세션 유지 시간 분포 |
| `ws_session_lifetime_seconds_count` | histogram count | 세션 개수 |
| `ws_session_lifetime_seconds_sum` | histogram sum | 세션 유지 시간 합계 |

> `ws_session_lifetime_seconds_*`는 summary가 아닌 **histogram 기반 메트릭**입니다.
> 

---

## 3. Disconnect reason 라벨 정의

고정 라벨 값:

- `heartbeat_timeout`
- `client_close`
- `server_shutdown`
- `proxy_timeout`
- `network_error`
- `unknown`

---

## 4. Grafana 기본 패널 구성

- Active connections (활성 연결 수)
- Connect / Disconnect rate
- Disconnect by reason (사유별 분포)
- Heartbeat timeout rate
- Reconnect rate
- Session lifetime p95
- 인스턴스별 timeout 편차

---

## 5. 알림 기준

### 🔹 Production (`environment="prod"`)

### 5.1 Heartbeat timeout 비율

**Warning (5분 지속)**

```
(
  (
    sum(rate(ws_disconnect_by_reason_total{
      service="tasteam-api",
      environment="prod",
      reason="heartbeat_timeout"
    }[5m]))
    /
    clamp_min(
      sum(rate(ws_disconnect_total{
        service="tasteam-api",
        environment="prod"
      }[5m])),
      1
    )
  ) > 0.10
)
AND
sum(increase(ws_disconnect_total{
  service="tasteam-api",
  environment="prod"
}[5m])) >= 10
```

**Critical (5분 지속)**

```
(
  (
    sum(rate(ws_disconnect_by_reason_total{
      service="tasteam-api",
      environment="prod",
      reason="heartbeat_timeout"
    }[5m]))
    /
    clamp_min(
      sum(rate(ws_disconnect_total{
        service="tasteam-api",
        environment="prod"
      }[5m])),
      1
    )
  ) > 0.20
)
AND
sum(increase(ws_disconnect_total{
  service="tasteam-api",
  environment="prod"
}[5m])) >= 10
```

---

### 5.2 Reconnect rate (5분 총량)

**Warning (5분 지속)**

```
sum(increase(ws_reconnect_total{service="tasteam-api",environment="prod"}[5m])) > 20
```

**Critical (3분 지속)**

```
sum(increase(ws_reconnect_total{service="tasteam-api",environment="prod"}[5m])) > 50
```

---

### 5.3 인스턴스별 Heartbeat timeout 집중

**Warning (5분 지속)**

```
max by (instance) (
  increase(ws_disconnect_by_reason_total{
    service="tasteam-api",
    environment="prod",
    reason="heartbeat_timeout"
  }[5m])
) > 5
```

**Critical (5분 지속)**

```
max by (instance) (
  increase(ws_disconnect_by_reason_total{
    service="tasteam-api",
    environment="prod",
    reason="heartbeat_timeout"
  }[5m])
) > 10
```

---

### 5.4 활성 연결 급감

**Warning (5분 지속)**

```
(
  avg_over_time(
    (
      sum by (service, environment)
      (ws_connections_active{service="tasteam-api",environment="prod"})
    )[5m]
  )
  -
  sum(ws_connections_active{service="tasteam-api",environment="prod"})
)
/
clamp_min(
  avg_over_time(
    (
      sum by (service, environment)
      (ws_connections_active{service="tasteam-api",environment="prod"})
    )[5m]
  ),
  1
)
> 0.30
```

**Critical (3분 지속)**

```
(
  avg_over_time(
    (
      sum by (service, environment)
      (ws_connections_active{service="tasteam-api",environment="prod"})
    )[5m]
  )
  -
  sum(ws_connections_active{service="tasteam-api",environment="prod"})
)
/
clamp_min(
  avg_over_time(
    (
      sum by (service, environment)
      (ws_connections_active{service="tasteam-api",environment="prod"})
    )[5m]
  ),
  1
)
> 0.50
```

---

### 5.5 Disconnect rate 급증 (5분 총량)

**Warning (5분 지속)**

```
sum(increase(ws_disconnect_total{service="tasteam-api",environment="prod"}[5m])) > 30
```

**Critical (5분 지속)**

```
sum(increase(ws_disconnect_total{service="tasteam-api",environment="prod"}[5m])) > 80
```

---

### 🔹 Development (`environment="dev"`)

- Alert 비활성화
- Dashboard는 유지 (설정 검증 및 실험용)

---

## 6. 접근 및 보안 정보

- `/actuator/prometheus` 접근 가능한 네트워크 경로
- IP allowlist 적용 여부
- 인증 필요 여부 및 방식

---

## 7. 운영 컨텍스트

- WebSocket Heartbeat 기본값:
    - server → client: **15초**
    - client → server: **15초**