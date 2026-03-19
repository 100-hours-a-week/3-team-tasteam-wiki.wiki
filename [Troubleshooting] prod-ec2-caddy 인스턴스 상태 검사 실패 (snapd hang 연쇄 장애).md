| 항목 | 내용 |
|---|---|
| 문서 제목 | 리소스 포화 여부 확인 |
| 문서 식별자 | CL-003-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Clay.Kim(@kimseonj) |
| 최초 작성일 | 2026.03.07 |
| 최종 수정일 | 2026.03.07 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 리소스 포화 여부 확인

## 1) 장애 개요
- 대상 인스턴스: `i-02c0c6c9320441d0a` (`prod-ec2-caddy`)
- AWS 상태:
  - System status check: pass
  - EBS status check: pass
  - Instance status check: fail
- 최초 실패 시각: `2026-03-06 23:52 KST`

## 2) 현장 점검에 사용한 명령어
```bash
df -h
df -i
free -h

# 부팅 이력 및 직전 부팅 로그 확인
sudo journalctl --list-boots
sudo journalctl -b -1 -n 300 --no-pager

# 키워드 기반 오류 추출
sudo journalctl -b -1 --no-pager \
| grep -Ei "oom|out of memory|killed process|panic|i/o error|ext4|xfs|segfault|readonly|caddy|failed" \
| tail -n 200

# 장애 시간대 정밀 조회
sudo journalctl -b -1 --since "2026-03-06 23:40:00" --until "2026-03-07 00:20:00" -o short-iso --no-pager

# snapd/네트워크 원인 추적
sudo snap changes --abs-time
sudo journalctl -b -1 -u snapd --since "2026-03-06 21:00:00" --until "2026-03-07 00:30:00" --no-pager
sudo journalctl -b -1 -u systemd-networkd --since "2026-03-06 21:00:00" --until "2026-03-07 00:30:00" --no-pager

# 커널 레벨 에러 키워드 확인
sudo journalctl -b -1 -k --since "2026-03-06 21:00:00" --until "2026-03-07 00:30:00" --no-pager \
| grep -Ei "watchdog|lockup|hung task|rcu|BUG:|oops|panic|nvme|I/O error|EXT4-fs|XFS"
```

## 3) 핵심 로그 증거
### 3.1 리소스 포화 아님
- `df -h`: `/` 사용률 `36%` (20G 중 6.9G 사용)
- `df -i`: inode 사용률 `8%`
- `free -h`: 메모리 부족 증거 없음, 스왑 `0B`

### 3.2 snapd 장애가 시작점
`2026-03-06 21:13:12 KST`
```text
snapd.service: Watchdog timeout (limit 5min)!
systemd[1]: Killing process 443 (snapd) with signal SIGABRT.
snapd[443]: SIGABRT: abort
snapd[443]: runtime.futex(...)
snapd[443]: runtime.futexsleep(...)
```

이후 동일 패턴으로 재시작 실패 반복:
```text
snapd.service: Failed with result 'timeout'
Failed to start Snap Daemon.
Scheduled restart job, restart counter is at 13.
```

### 3.3 연쇄 불안정 신호
`2026-03-06 21:52:28 KST`
```text
dockerd: Failed to get event ... containerd.sock ... connection reset by peer
```

`2026-03-06 22:52:05~22:52:12 KST`
```text
systemd-networkd: ens5: Could not set DHCPv4 address: Connection timed out
systemd-networkd: ens5: Failed
```

이후 `dbus/pam/systemd` 타임아웃성 메시지 관측 후 `23:52 KST` 인스턴스 상태 검사 실패.

## 4) 왜 이 원인으로 판단했는가
### 4.1 배제된 가설
- OOM: `Out of memory`, `Killed process` 증거 없음
- 커널 패닉: `panic`, `BUG`, `oops` 증거 없음
- 디스크/파일시스템 포화: 용량/inode 여유 충분
- EBS 문제: AWS EBS status check pass

### 4.2 채택된 가설
- 최초 비정상 이벤트가 `snapd watchdog timeout`이며, 같은 부팅 세션에서 지속 반복
- snapd의 `SIGABRT + futexsleep` 패턴은 프로세스 내부 hang/락 대기와 정합
- 이후 docker/containerd/networkd까지 타임아웃/연결 리셋이 전파되어 OS userspace 제어면이 불안정해진 흐름과 일치

## 5) 최종 결론 (RCA)
이번 건의 1차 트리거는 **`snapd` hang(Watchdog timeout 반복)**이며,  
그 결과 시스템 서비스 계층(systemd/dbus/networkd/container runtime) 불안정이 연쇄되어  
최종적으로 EC2 `Instance status check failed`(`2026-03-06 23:52 KST`)로 이어졌다.

## 6) 한계와 후속 조치
- `coredumpctl` 미설치로 core 기반 함수 단위 원인 확정은 불가.
- 후속 권장:
  - Caddy 노드에서 불필요 snap 제거(예: `lxd` 미사용 시 제거)
  - Caddy 단일 인스턴스 구조 해소(이중화)
  - SSM/Bastion 분리로 운영 경로와 서비스 경로 분리
  - 상태 검사/헬스체크 알람 자동화

### 상위/연관 문서
- [BE 트러블슈팅 로그](https://github.com/100-hours-a-week/3-team-Tasteam-be/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.07 | Clay.Kim - CLOUD | 트러블슈팅 문서 작성 | - |
