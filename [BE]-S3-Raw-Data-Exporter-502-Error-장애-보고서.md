### 1. Executive Summary

S3 raw data exporter 실행 시 API 서버에서 **502 Bad Gateway**가 발생하였다.
Grafana 지표 분석 결과 exporter 실행 시점마다 **애플리케이션 컨테이너 재시작 패턴**이 확인되었으며, 대용량 데이터 처리 과정에서 **JVM 외부(native) 메모리 증가로 인한 OOMKill**이 발생했을 가능성이 높다.

---

## 2. Impact

| 항목     | 내용                                    |
| ------ | ------------------------------------- |
| 서비스 영향 | exporter 실행 시 API 서버 일시 중단            |
| 사용자 영향 | 일부 요청에서 502 Bad Gateway 발생            |
| 내부 영향  | JVM 메트릭 수집 중단 및 connection refused 발생 |

---

## 3. Timeline

| 시간    | 관찰된 현상                                            |
| ----- | ------------------------------------------------- |
| 13:25 | exporter 실행 → 컨테이너 메모리 급감 → JVM 메트릭 중단 → API connection refused |
| 13:40 | exporter 실행 → 동일 패턴 반복                                          |
| 14:08 | exporter 실행 → 동일 패턴 반복                                          |

---

## 4. 주요 관찰 지표

### 컨테이너 메모리 사용량

| 컨테이너       | 평균 메모리  |
| ---------- | ------- |
| tasteam-be | 565 MiB |
| DB         | 266 MiB |
| alloy      | 240 MiB |
| redis      | 21 MiB  |

**exporter 실행 시 패턴**

| 상태             | 메모리      |
| -------------- | -------- |
| 정상 상태          | ~565 MiB |
| exporter 실행 직후 | ~150 MiB |
| 이후             | ~560 MiB |

해당 패턴은 **컨테이너 restart 시 나타나는 전형적인 형태**이다.

---

### JVM 메모리 vs 컨테이너 메모리

| 항목            | 메모리      |
| ------------- | -------- |
| JVM Heap      | ~120 MiB |
| JVM Non-Heap  | ~200 MiB |
| JVM 합계        | ~320 MiB |
| 컨테이너 메모리      | ~565 MiB |
| JVM 외부 메모리 추정 | ~250 MiB |

**가능한 JVM 외부 메모리**

* Native memory
* Direct buffer
* Thread stack
* JNI
* 파일 버퍼

---

## 5. Root Cause (추정)

| 단계 | 내용                           |
| -- | ---------------------------- |
| 1  | exporter 실행                  |
| 2  | 대용량 DB query 수행              |
| 3  | CSV 생성 과정에서 native buffer 증가 |
| 4  | 컨테이너 memory limit 초과         |
| 5  | OOMKill 발생                   |
| 6  | 컨테이너 restart                 |
| 7  | API connection refused       |
| 8  | Caddy에서 502 Bad Gateway 반환   |

---

## 6. 결론

Exporter 실행 시 대용량 데이터 처리로 인해 **JVM 외부 메모리 사용량이 증가**하고, 이로 인해 **컨테이너 메모리 제한 초과 → OOMKill → 컨테이너 재시작**이 발생한 것으로 추정된다.
컨테이너 재시작 동안 API 서버 연결이 불가능해지면서 **502 Bad Gateway**가 발생한 것으로 판단된다.
