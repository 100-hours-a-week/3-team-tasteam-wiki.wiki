# 장애 대응 보고서

## 개요

| 항목 | 내용 |
|---|---|
| **장애 일시** | 2026-02-10 17:56 KST (08:56 UTC) ~ 21:05 KST (12:05 UTC) |
| **장애 시간** | 약 3시간 9분 |
| **영향 범위** | development-ec2-mvp 인스턴스 전체 서비스 중단 (dev.tasteam.kr, grafana-dev.tasteam.kr) |
| **심각도** | Critical — 전체 서비스 접근 불가 |
| **인스턴스** | i-07f6629507c62f5c6 (c7i-flex.large, ap-northeast-2b) |
| **근본 원인** | SSH 브루트포스 공격으로 인한 시스템 과부하 → DHCP 갱신 실패 → 네트워크 단절 |

---

## 장애 타임라인

| 시각 (KST) | 시각 (UTC) | 이벤트 |
|---|---|---|
| 17:00 | 08:00 | Caddy 설정 reload 수행 (sudo systemctl reload caddy.service) |
| 17:00 | 08:00 | Caddy admin_limit rate limit 초과 로그 대량 발생 (Cloudflare IP: 162.159.98.49) |
| 17:45 | 08:45 | **SSH 브루트포스 공격 시작** — 홍콩 IP `156.236.75.178`에서 `admin` 계정으로 반복 접속 시도 (총 638회) |
| 17:46:26 | 08:46:26 | Spring Boot 앱 `dial tcp 127.0.0.1:8081: i/o timeout` 발생 (502 응답) |
| 17:55:33 | 08:55:33 | **`enp39s0: Could not set DHCPv4 address: Connection timed out`** — DHCP 갱신 실패 |
| 17:55:33 | 08:55:33 | **`enp39s0: Failed`** — 네트워크 인터페이스 다운 |
| 17:56 | 08:56 | EC2 Instance Status Check 실패 감지 (AWS 콘솔 기준) |
| ~18:00 이후 | ~09:00 이후 | SSH 접속 불가, 웹 서비스 접근 불가 (Cloudflare 522 에러) |
| 20:54 | 11:54 | 이전 부팅 세션 종료 (자동 또는 수동 리부팅 시도) |
| 20:59 | 11:59 | 1차 리부팅 — 37초 만에 다시 종료 |
| 21:05 | 12:05 | 2차 리부팅 — 정상 부팅 완료, 서비스 복구 |

---

## 근본 원인 분석 (Root Cause Analysis)

### 직접 원인: DHCP 갱신 실패
<img width="875" height="202" alt="DHCP_갱신_실패" src="https://github.com/user-attachments/assets/c0af7e5c-4fe1-4edd-abb5-ea284351c1d7" />

```
Feb 10 08:55:33 systemd-networkd[386]: enp39s0: Could not set DHCPv4 address: Connection timed out
Feb 10 08:55:33 systemd-networkd[386]: enp39s0: Failed
```

EC2 인스턴스는 DHCP를 통해 VPC로부터 IP를 할당받습니다. DHCP 리스 갱신이 타임아웃되면서 네트워크 인터페이스가 Failed 상태가 되었고, 이로 인해 EC2 Instance Status Check가 실패했습니다.

### 근본 원인: SSH 브루트포스 공격 + 시스템 과부하

장애 발생 전 로그를 분석하면 복합적인 원인이 확인됩니다.

**1. SSH 브루트포스 공격 (638회)**

홍콩 소재 IP `156.236.75.178`에서 존재하지 않는 `admin` 계정으로 SSH 접속을 반복 시도했습니다. 약 3~4초 간격으로 지속적으로 연결을 시도하여 sshd 프로세스가 반복 생성되었습니다.

<img width="716" height="75" alt="SSH_브루트포스_공격_638회" src="https://github.com/user-attachments/assets/5ee58757-18d8-4329-a43a-d84b77668c6d" />

```
Feb 10 08:45:07 sshd[138845]: Invalid user admin from 156.236.75.178 port 49628
Feb 10 08:45:10 sshd[138850]: Invalid user admin from 156.236.75.178 port 55706
... (638회 반복)
```

**2. Caddy Rate Limit 폭주**

Cloudflare를 통한 요청이 `admin_limit` rate limit을 초당 수십 회 초과하며 대량 로그를 생성했습니다.

**3. c7i-flex 인스턴스 특성**

c7i-flex는 burstable 네트워크 대역폭을 사용합니다. 지속적인 네트워크 부하 (SSH 공격 + 웹 트래픽)로 네트워크 크레딧이 소진되면 대역폭 쓰로틀링이 발생하며, 이 상태에서 DHCP 갱신 패킷까지 영향을 받을 수 있습니다.

### 인과관계 요약

```
SSH 브루트포스 공격 (638회) + Caddy Rate Limit 폭주
    ↓
시스템 리소스 과부하 (CPU, 네트워크)
    ↓
c7i-flex 네트워크 크레딧 소진 가능성
    ↓
DHCP 갱신 패킷 타임아웃
    ↓
네트워크 인터페이스 Failed
    ↓
EC2 Instance Status Check 실패
    ↓
전체 서비스 중단
```

---

## 복구 조치

| 순서 | 조치 내용 | 결과 |
|---|---|---|
| 1 | AWS 콘솔에서 시스템 로그 확인 | 부팅 로그 정상 — 부팅 시점 문제 아님 확인 |
| 2 | EC2 콘솔에서 인스턴스 리부팅 | 1차 리부팅 37초 만에 재종료 |
| 3 | 2차 리부팅 (Stop → Start) | 정상 부팅, 서비스 복구 |
| 4 | journalctl -b -2로 장애 시점 로그 분석 | DHCP 실패 + SSH 공격 확인 |
| 5 | 네트워크, 디스크, 메모리 상태 확인 | 리부팅 후 전체 정상 |

---

## 재발 방지 대책

### 즉시 조치 (P0 — 즉시)

#### 1. 보안 그룹 SSH 접근 제한

공격을 받았을 당시 `development-sg-main` 보안 그룹의 SSH(22) 규칙이 `0.0.0.0/0` (전체 개방)으로 설정되어 있습니다.

**변경 전 (추정)**

| 유형 | 포트 | 소스 |
|---|---|---|
| SSH | 22 | 0.0.0.0/0 |

**변경 후 (권장)**

| 유형 | 포트 | 소스 | 비고 |
|---|---|---|---|
| SSH | 22 | {회사 IP}/32 | 인프라팀 작업용 |
| SSH | 22 | {개인 IP}/32 | 개인 작업용 |

고정 IP가 없는 경우 ISP CIDR 범위로 제한하거나, AWS Systems Manager Session Manager를 통한 SSH 대체를 검토합니다.

#### 2. fail2ban 설치

```bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

기본 설정으로 SSH 로그인 5회 실패 시 해당 IP를 10분간 자동 차단합니다.

### 단기 조치 (P1 — 1주 이내)

#### 3. SSH 포트 변경 검토

기본 포트 22를 비표준 포트로 변경하면 자동화된 봇 공격을 대부분 회피할 수 있습니다.

```bash
# /etc/ssh/sshd_config
Port 2222  # 예시
```

보안 그룹에서도 해당 포트를 허용해야 합니다.

#### 4. CloudWatch 알람 설정

Instance Status Check 실패 시 즉시 알림을 받도록 설정합니다.

| 알람 | 지표 | 조건 | 액션 |
|---|---|---|---|
| Instance Status | StatusCheckFailed_Instance | >= 1 (5분) | SNS → 이메일/Slack 알림 |
| System Status | StatusCheckFailed_System | >= 1 (5분) | SNS → 이메일/Slack 알림 |
| 네트워크 크레딧 | NetworkBandwidthInAllowanceExceeded | > 0 | SNS 알림 |

#### 5. Caddy Admin API 접근 제한

현재 Caddy Admin API가 `0.0.0.0:2019`로 바인딩되어 외부 접근이 가능한 상태입니다.

```
"admin endpoint on open interface; host checking disabled"
```

Caddyfile에서 admin 바인딩을 localhost로 제한해야 합니다:

```
{
    admin localhost:2019
}
```

### 중기 조치 (P2 — 1개월 이내)

#### 6. AWS Systems Manager Session Manager 도입

SSH 포트를 완전히 닫고, Session Manager를 통해 인스턴스에 접근하는 방식으로 전환합니다. IAM 기반 접근 제어가 가능하고 SSH 관련 공격 표면을 완전히 제거할 수 있습니다.

#### 7. c7i-flex 인스턴스 타입 재검토

현재 워크로드 (Docker 컨테이너 6개 + PostgreSQL + Caddy + 모니터링)에 대해 c7i-flex.large (2vCPU, 4GB)가 적합한지 검토합니다. burstable 네트워크로 인한 쓰로틀링 위험이 있으므로, 지속적 워크로드에는 고정 대역폭 인스턴스(c7i.large 등)를 검토합니다.

---

## 보안 그룹 개선안

### 현재 구성 문제점

`development-sg-main` 보안 그룹에 대한 전체 개선안입니다.

### 권장 Inbound Rules

| 우선순위 | 유형 | 프로토콜 | 포트 | 소스 | 용도 |
|---|---|---|---|---|---|
| 1 | SSH | TCP | 22 | {관리자 IP}/32 | 서버 관리 |
| 2 | HTTPS | TCP | 443 | 0.0.0.0/0 | Cloudflare → Caddy (웹 서비스) |
| 3 | HTTP | TCP | 80 | 0.0.0.0/0 | HTTP → HTTPS 리다이렉트 |

### 제거 또는 제한해야 할 규칙

| 유형 | 포트 | 현재 소스 | 조치 |
|---|---|---|---|
| SSH | 22 | 0.0.0.0/0 | **제거** → 관리자 IP로 제한 |
| Caddy Admin | 2019 | 0.0.0.0/0 (있다면) | **제거** — localhost만 허용 |
| Prometheus | 9090 | 0.0.0.0/0 (있다면) | **제거** 또는 VPC 내부 IP로 제한 |
| Grafana | 3000 | 0.0.0.0/0 (있다면) | Caddy 리버스 프록시 경유로 통일 |

### Cloudflare 연동 시 추가 보안

Cloudflare를 사용 중이므로, HTTPS(443) 포트도 Cloudflare IP 대역으로 제한하면 Origin 서버 직접 접근을 차단할 수 있습니다.

Cloudflare IP 목록: https://www.cloudflare.com/ips/

---

## 교훈 (Lessons Learned)

1. **퍼블릭 IP에 SSH를 전체 개방하면 안 된다** — 봇에 의한 브루트포스 공격은 상시 발생하며, 이로 인한 부수적 장애가 발생할 수 있다.
2. **burstable 인스턴스의 한계를 인지해야 한다** — c7i-flex의 네트워크 크레딧 소진은 DHCP 같은 핵심 시스템 통신까지 영향을 줄 수 있다.
3. **모니터링 알람이 없으면 장애 인지가 늦어진다** — Instance Status Check 실패에 대한 CloudWatch 알람이 설정되어 있었다면 더 빠르게 대응할 수 있었다.
4. **Admin API는 반드시 내부 바인딩해야 한다** — Caddy Admin API가 외부에 노출되면 설정 변경 공격의 대상이 될 수 있다.

---

## 작성 정보

| 항목 | 내용 |
|---|---|
| 작성일 | 2026-02-10(화) 22:00 |
| 작성자 | clay.kim(김선준) |
| 프로젝트 | tasteam (dev.tasteam.kr) |
| 환경 | Development |
