## 목차

---

## 1. 문서 목적

본 문서는 Tasteam 서비스의 AI 벡터 업로드 및 분석 파이프라인 구조를 정의한다.

목표는 다음과 같다:

* 현재 서비스 규모에 적합한 단순하고 안정적인 구조 확립
* 과부하 방지 및 장애 격리
* 증분 동기화 기반 비용 최소화
* 향후 확장을 고려한 구조적 유연성 확보
* 분석 결과 저장 전략(정규 컬럼 + JSONB 혼합)의 명확한 기준 수립

---

## 2. 설계 철학

### 2.1 단순성 우선

현재 서비스는:

* 트래픽이 크지 않음
* 리뷰 증가 빈도가 낮음
* 실시간 분석 요구가 높지 않음 (1시간 지연 허용)

따라서:

> 복잡한 실시간 스트림 기반 아키텍처 대신
> 주기적 배치 + 증분 동기화 구조를 채택한다.

---

### 2.2 책임 분리 원칙

벡터 업로드와 분석은 서로 다른 문제이다.

| 구분     | 성격          | 책임                |
| ------ | ----------- | ----------------- |
| 벡터 업로드 | 인프라 동기화 문제  | 데이터 → 벡터 DB 반영    |
| 분석     | 비즈니스 스냅샷 생성 | 벡터 기반 요약/감정/비교 생성 |

두 단계를 명확히 분리함으로써:

* 장애 격리
* 재시도 정책 분리
* 코드 복잡도 감소
* 테스트 용이성 확보

---

## 3. 전체 처리 흐름

```
[리뷰/음식점 변경]
        ↓
(1) 1시간 주기 벡터 업로드 스케줄러
        ↓
(2) VECTOR_UPLOAD Job 생성
        ↓
(3) 벡터 업로드 실행 (원자적)
        ↓ (성공 시)
(4) ANALYSIS_BATCH Job 생성
        ↓
(5) 분석 실행
        ↓
(6) Snapshot 갱신
```

---

## 4. 데이터 모델

---

### 4.1 Restaurant

| 필드               | 목적          |
| ---------------- | ----------- |
| vector_synced_at | 벡터 DB 반영 시각 |
| vector_epoch     | 벡터 상태 논리 버전 |
| last_changed_at  | 변경 감지용(선택)  |

**의사결정 근거**

* 글로벌 datasetVersion 모델은 과도함
* 레스토랑 단위 증분 처리 구조에 적합하도록 vector_epoch 채택
* 분석 무효화(B 전략)를 위해 최소 단위 버전 필요

---

### 4.2 Review

| 필드               | 목적                   |
| ---------------- | -------------------- |
| vector_synced_at | 해당 리뷰가 벡터 DB에 반영된 시각 |

**의사결정 근거**

* 글로벌 커서 테이블 대신 엔티티 자체가 커서 역할 수행
* 이미 업로드된 데이터 재업로드 방지
* 병렬성 및 확장성 확보

---

### 4.3 AI Job 테이블

| 필드            | 설명                                                                          |
| ------------- | --------------------------------------------------------------------------- |
| job_type      | VECTOR_UPLOAD / ANALYSIS_BATCH                                              |
| status        | PENDING / RUNNING / COMPLETED / FAILED_RETRYABLE / FAILED_PERMANENT / STALE |
| restaurant_id | 작업 단위                                                                       |
| base_epoch    | 업로드 Job 생성 시 관측 epoch                                                       |
| target_epoch  | 분석 Job 목표 epoch                                                             |
| attempt_count | 재시도 횟수                                                                      |
| next_retry_at | 다음 재시도 시각                                                                   |

### 의사결정 근거

* 단일 Job 테이블로 관리하여 운영 단순화
* 영구 실패 상태 명시적으로 관리
* epoch 기반 무효화 지원

---

## 4.4 통합 Snapshot 테이블 설계 (정규 + JSONB 혼합)

### 4.4.1 구조

```sql
restaurant_ai_snapshot
-----------------------------------------
restaurant_id      BIGINT PK
vector_epoch       BIGINT NOT NULL
analysis_version   BIGINT NOT NULL DEFAULT 0

-- 감정 분석 (정규 컬럼)
positive_count     INT NOT NULL
negative_count     INT NOT NULL
neutral_count      INT NOT NULL
total_count        INT NOT NULL

positive_ratio     NUMERIC(5,2) NOT NULL
negative_ratio     NUMERIC(5,2) NOT NULL
neutral_ratio      NUMERIC(5,2) NOT NULL

-- 요약 분석 (JSONB)
summary_json       JSONB

-- 비교 분석 (JSONB)
comparison_json    JSONB

status             VARCHAR(32) NOT NULL
analyzed_at        TIMESTAMP
updated_at         TIMESTAMP
```

---

### 4.4.2 JSONB 사용 범위

**JSONB 사용 대상**

* overall_summary
* categories 구조
* 비교 결과 리스트
* 설명 문장 배열
* 향후 모델 출력 확장 필드

**정규 컬럼 유지 대상**

* count 집계 값
* ratio 값
* 정렬/필터링 가능성 있는 값
* 통계에 사용될 가능성이 있는 값

---

### 4.4.3 의사결정 근거

1) 감정 분석은 정형 데이터

* 집계 수치
* 정렬/필터링 가능성 높음
* 통계 계산 가능성 있음

→ JSON 저장 부적합

---

2) 요약/비교는 비정형 모델 출력

* 모델 구조 변경 가능성 있음
* 카테고리 확장 가능
* 부분 필드 변경 가능

→ JSONB가 적합

---

3) 통합 테이블 선택 근거

현재 설계는:

* 동일 epoch 기준 스냅샷
* 하나의 ANALYSIS_BATCH가 모든 결과 생성
* 부분 노출 허용 안 함

따라서:

> 하나의 Snapshot 테이블에 통합하는 것이 정합성과 단순성 측면에서 가장 적합

기능별 분리 테이블은:

* 주기 분리
* 독립 롤백
* 부분 재계산
* 기능별 생명주기 분리

가 필요할 때 적합하나, 현재 요구사항에는 해당하지 않음.

---

### 4.4.4 조회 정책

* snapshot.vector_epoch == restaurant.vector_epoch → 최신 결과
* 불일치 시 이전 결과 + “최신 분석중” 표시

---

## 5. 벡터 업로드 설계

### 5.1 실행 주기

* 1시간마다 실행

**의사결정 근거**

* 서비스 규모 작음
* 1시간 지연 허용
* threshold 조건은 과설계

---

### 5.2 업로드 대상 판단

```
review.updated_at > review.vector_synced_at
OR
restaurant.updated_at > restaurant.vector_synced_at
```

**의사결정 근거**

* unsynced 데이터 1개라도 있으면 업로드
* 누락 리스크 제거
* 단순성 유지

---

### 5.3 업로드 성공 처리

* restaurant.vector_epoch++
* restaurant.vector_synced_at 갱신
* 해당 리뷰 vector_synced_at 갱신
* ANALYSIS_BATCH Job 생성

---

## 6. 분석 설계

### 6.1 단위

* 음식점 단위

### 6.2 내부 처리

* 요약 / 감정 / 비교 병렬 가능
* 모두 성공 시 Snapshot 반영

---

### 6.3 B 전략 (무효화)

* 실행 중 벡터 업로드 발생 시 작업 interrupt하지 않음
* 저장 직전 epoch 비교
* 불일치 시 STALE 처리

**의사결정 근거**

* 안전한 스레드 중단 어려움
* AI 호출 중단 불가 가능성
* 무효화 전략이 가장 안정적

---

## 7. 동시성 및 과부하 방지

### 7.1 Restaurant 단위 락

* 동일 restaurantId RUNNING 1개만 허용

### 7.2 전역 실행 제한

* Executor 풀 크기 = 전역 동시 실행 수
* 초기 3~5 (부하 테스트 기반 조정)

### 7.3 재시도도 동일 큐 사용

**의사결정 근거**

* 재시도 폭주 방지
* 시스템 안정성 확보
* 작업 간 공정성 유지

---

## 8. 재시도 정책

### 8.1 지수 백오프

1m → 2m → 4m → 8m → 15m cap

### 8.2 영구 실패 기준

* 총 실패 시간 6분 초과 시 FAILED_PERMANENT

**의사결정 근거**

* AI 서버 최대 재배포 시간 3분
* 2배 초과 시 장애 판단
* 무한 재시도 방지

---

## 9. 트랜잭션 경계

| 단계             | 트랜잭션         |
| -------------- | ------------ |
| Job RUNNING 표시 | REQUIRES_NEW |
| AI 호출          | TX 없음        |
| 결과 반영          | REQUIRES_NEW |
| 실패 처리          | REQUIRES_NEW |

**의사결정 근거**

* 외부 호출 중 커넥션 점유 방지
* 장애 격리
* 롤백 범위 최소화

---

## 10. 시스템 특성 요약

본 설계는 다음을 보장한다:

* 증분 동기화 기반 비용 최소화
* 레스토랑 단위 정합성 유지
* 과부하 방지
* 무효화 전략으로 안전성 확보
* 단순한 선형 파이프라인
* JSONB + 정규 컬럼 혼합으로 유연성과 성능 균형 확보
* 현재 규모에 최적화
* 향후 트래픽 증가 시 threshold/주기 조정 가능

---

## 최종 아키텍처 한 줄 요약

> 벡터 업로드는 엔티티 단위 증분 동기화로 수행하고,
> 업로드 성공 후 레스토랑 단위 분석을 실행하며,
> 분석 결과는 정규 컬럼과 JSONB를 혼합한 통합 Snapshot 테이블에 저장하는
> 단순하고 안정적인 선형 파이프라인 구조를 채택한다.