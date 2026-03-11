### 1. Executive Summary

S3 raw data exporter 실행 중 API 서버에서 **502 Bad Gateway**가 발생하였다.
로그 분석 결과 exporter 요청 처리 중 **애플리케이션 연결이 종료(EOF)** 되었으며 이후 **API 서버(8080)가 응답하지 않는 상태(connection refused)** 가 발생하였다.

Grafana 지표에서는 exporter 실행 시점마다 **애플리케이션 메트릭 수집 중단 및 컨테이너 메모리 급락 후 복구 패턴**이 확인되어 **애플리케이션 프로세스 종료 후 컨테이너 재시작이 발생한 것으로 판단된다.**

---

## 2. Impact

| 항목     | 내용                                 |
| ------ | ---------------------------------- |
| 서비스 영향 | exporter 실행 시 API 서버 일시 중단         |
| 사용자 영향 | 일부 요청에서 502 Bad Gateway 발생         |
| 내부 영향  | API upstream 연결 실패 및 JVM 메트릭 수집 중단 |

---

## 3. Timeline

| 시간    | 관찰된 현상                                              |
| ----- | --------------------------------------------------- |
| 13:25 | exporter 실행 → 메트릭 수집 중단 → API connection refused 발생 |
| 13:38 | exporter 요청 처리 중 EOF 발생                             |
| 13:39 | Caddy upstream connection refused 발생                |
| 13:40 | exporter 실행 → 동일 패턴 반복                              |
| 14:08 | exporter 실행 → 동일 패턴 반복                              |

---

## 4. 주요 관찰 지표

### 컨테이너 메모리

| 컨테이너       | 평균 메모리   |
| ---------- | -------- |
| tasteam-be | ~565 MiB |
| DB         | ~266 MiB |
| alloy      | ~240 MiB |
| redis      | ~21 MiB  |

exporter 실행 시 패턴

| 상태    | 메모리      |
| ----- | -------- |
| 정상    | ~565 MiB |
| 실행 직후 | ~150 MiB |
| 이후    | ~560 MiB |

→ **컨테이너 재시작 시 나타나는 전형적인 패턴**

---

### JVM 메모리

| 항목       | 사용량      |
| -------- | -------- |
| Heap     | ~160 MiB |
| Non-Heap | ~220 MiB |

Heap 및 GC 상태

* Heap 사용량 안정적
* Major GC 없음
* GC pause 정상

→ **JVM 메모리 문제 징후 없음**

---

## 5. Root Cause

로그 및 지표 분석 결과 다음 흐름이 확인되었다.

```
exporter 요청 실행
↓
애플리케이션 연결 종료 (EOF)
↓
Spring Boot 8080 포트 미청취 상태 발생
↓
Caddy upstream 연결 실패
↓
502 Bad Gateway 반환
```

Grafana 지표에서는 exporter 실행 시점마다 **메트릭 수집 중단 및 컨테이너 메모리 급락 패턴**이 반복되어 **애플리케이션 프로세스 종료 후 컨테이너 재시작이 발생한 것으로 확인된다.**

---

## 6. Action Items

**관측성 개선**

* 컨테이너 재시작 횟수 모니터링 지표 추가
* 컨테이너 마지막 종료 이유 모니터링 추가
* OOM 이벤트 모니터링 지표 추가

**애플리케이션 개선**

* exporter 작업을 비동기 배치 작업으로 분리
* 대용량 데이터 처리 시 스트리밍 방식 적용

**운영 안정성 개선**

* exporter 작업 실행 중 헬스체크 영향 최소화
* exporter 실행 중 메모리 및 실행 시간 모니터링 강화
