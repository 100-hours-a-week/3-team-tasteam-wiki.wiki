## 목차

- [1. 문서 목적](#1-문서-목적)
- [2. 설계 철학](#2-설계-철학)
- [3. 전체 처리 흐름](#3-전체-처리-흐름)
  - [3.1 벡터 업로드 흐름 (24시간)](#31-벡터-업로드-흐름-24시간)
  - [3.2 리뷰 감정/요약 분석 흐름](#32-리뷰-감정요약-분석-흐름)
  - [3.3 음식점 비교 분석 흐름 (1주일)](#33-음식점-비교-분석-흐름-1주일)
- [4. 데이터 모델](#4-데이터-모델)
  - [4.1 Restaurant](#41-restaurant)
  - [4.2 Review](#42-review)
  - [4.3 AI Job 테이블](#43-ai-job-테이블)
  - [4.4 리뷰 감정 분석 테이블](#44-리뷰-감정-분석-테이블)
  - [4.5 리뷰 요약 테이블](#45-리뷰-요약-테이블)
  - [4.6 음식점 비교 분석 테이블](#46-음식점-비교-분석-테이블)
- [5. 벡터 업로드 설계](#5-벡터-업로드-설계)
  - [5.1 실행 주기](#51-실행-주기)
  - [5.2 업로드 대상 판단](#52-업로드-대상-판단)
  - [5.3 업로드 성공 처리](#53-업로드-성공-처리)
- [6. 분석 설계](#6-분석-설계)
  - [6.1 리뷰 감정 분석](#61-리뷰-감정-분석)
  - [6.2 리뷰 요약 분석](#62-리뷰-요약-분석)
  - [6.3 음식점 비교 분석](#63-음식점-비교-분석)
  - [6.4 무효화 전략 (Epoch 기반)](#64-무효화-전략-epoch-기반)
- [7. 동시성 및 실행 제어](#7-동시성-및-실행-제어)
  - [7.1 Restaurant 단위 실행 제한](#71-restaurant-단위-실행-제한)
  - [7.2 전역 실행 제한](#72-전역-실행-제한)
- [8. 실패 처리 전략](#8-실패-처리-전략)
- [9. 트랜잭션 경계](#9-트랜잭션-경계)
- [10. 옵저버빌리티 및 리포트 정책](#10-옵저버빌리티-및-리포트-정책)
- [11. 시스템 특성 요약](#11-시스템-특성-요약)
- [12. 확장 고려사항](#12-확장-고려사항)
- [최종 아키텍처 한 줄 요약](#최종-아키텍처-한-줄-요약)

---

# 1. 문서 목적

본 문서는 Tasteam 서비스의 AI 벡터 업로드 및 분석 파이프라인의 확정 아키텍처를 정의한다.

분석 작업은 다음 세 가지로 구성된다.

1. 리뷰 감정 분석 (긍정/부정/중립 비율)
2. 리뷰 요약
3. 음식점 비교 분석

---

# 2. 전체 아키텍처 개요

## 2.1 처리 단계 요약

시스템은 다음 3단계로 구성된다.

1. 벡터 업로드 (24시간 주기)
2. 벡터 갱신 음식점 대상 감정/요약 분석
3. 음식점 비교 분석 (1주일 주기)

---

## 2.2 전체 처리 흐름

```mermaid
flowchart TD
    A[24시간 스케줄러] --> B[VECTOR_UPLOAD_JOB 생성]
    B --> C[벡터 업로드 실행]
    C --> D[vector_epoch++]

    D --> E[REVIEW_SENTIMENT_JOB 생성]
    D --> F[REVIEW_SUMMARY_JOB 생성]

    E --> G[감정 분석 실행]
    F --> H[요약 분석 실행]

    I[1주일 스케줄러] --> J[RESTAURANT_COMPARISON_JOB 생성]
    J --> K[음식점 비교 분석 실행]
```

---

# 3. 실행 모델

## 3.1 Job 단위

* 모든 Job은 레스토랑 단위
* `restaurant_id` 포함
* 동일 restaurant_id RUNNING 1개만 허용

---

## 3.2 Job 종류

| job_type              | 설명       | 주기      |
| --------------------- | -------- | ------- |
| VECTOR_UPLOAD         | 벡터 업로드   | 24시간    |
| REVIEW_SENTIMENT      | 리뷰 감정 분석 | 벡터 갱신 시 |
| REVIEW_SUMMARY        | 리뷰 요약    | 벡터 갱신 시 |
| RESTAURANT_COMPARISON | 음식점 비교   | 1주일     |

---

# 4. 데이터 모델

---

## 4.1 Restaurant

| 필드               | 타입        | 설명         |
| ---------------- | --------- | ---------- |
| id               | BIGINT    | PK         |
| vector_epoch     | BIGINT    | 벡터 버전      |
| vector_synced_at | TIMESTAMP | 마지막 업로드 시각 |

### 원칙

* 업로드 성공 시 `vector_epoch++`
* 실패 시 증가 없음
* 벡터 갱신된 음식점만 감정/요약 수행

---

## 4.2 Review

| 필드               | 타입        | 설명       |
| ---------------- | --------- | -------- |
| id               | BIGINT    | PK       |
| restaurant_id    | BIGINT    | FK       |
| vector_synced_at | TIMESTAMP | 벡터 반영 시각 |

---

## 4.3 AI Job 테이블

| 필드            | 설명                                             |
| ------------- | ---------------------------------------------- |
| job_type      | 4종                                             |
| restaurant_id | 작업 단위                                          |
| status        | PENDING / RUNNING / COMPLETED / FAILED / STALE |
| base_epoch    | 생성 시점 epoch                                    |
| attempt_count | 실행 횟수                                          |
| created_at    | 생성 시각                                          |

즉시 재시도는 수행하지 않는다.

---

# 5. 분석 결과 저장 구조

기존 통합 Snapshot 테이블은 제거한다.

분석 작업별 별도 행으로 저장한다.

---

## 5.1 리뷰 감정 분석 테이블

```sql
restaurant_review_sentiment
-----------------------------------------
restaurant_id      BIGINT
vector_epoch       BIGINT
model_version      BIGINT

positive_count     INT
negative_count     INT
neutral_count      INT
total_count        INT

positive_ratio     NUMERIC(5,2)
negative_ratio     NUMERIC(5,2)
neutral_ratio      NUMERIC(5,2)

analyzed_at        TIMESTAMP
```

---

## 5.2 리뷰 요약 테이블

```sql
restaurant_review_summary
-----------------------------------------
restaurant_id      BIGINT
vector_epoch       BIGINT
model_version      BIGINT

summary_json       JSONB

analyzed_at        TIMESTAMP
```

---

## 5.3 음식점 비교 테이블

```sql
restaurant_comparison_analysis
-----------------------------------------
restaurant_id      BIGINT
model_version      BIGINT

comparison_json    JSONB

analyzed_at        TIMESTAMP
```

### 비교 분석 특징

* vector_epoch 기준 아님
* 1주일 주기 실행
* 최신 모델 기준 저장

---

# 6. 벡터 업로드 설계

## 6.1 실행 주기

* 24시간 주기
* 증분 업로드

## 6.2 성공 처리

```sql
UPDATE restaurant
SET vector_epoch = vector_epoch + 1,
    vector_synced_at = NOW()
WHERE id = ?
```

---

# 7. 분석 실행 조건

## 7.1 감정/요약 분석

조건:

```text
restaurant.vector_epoch 변경된 경우
```

* base_epoch 기록
* 저장 직전 epoch 재검증

---

## 7.2 비교 분석

* 1주일 주기
* 벡터 갱신 여부와 무관
* 모든 레스토랑 대상 실행 가능

---

# 8. 무효화 전략

```mermaid
flowchart TD
    A[ANALYSIS 시작] --> B[base_epoch 기록]
    B --> C[AI 호출]
    C --> D{vector_epoch 동일?}
    D -- No --> E[STALE]
    D -- Yes --> F[결과 저장]
```

비교 분석은 epoch 무효화 대상이 아님.

---

# 9. 트랜잭션 전략

| 단계             | 트랜잭션         |
| -------------- | ------------ |
| Job RUNNING 표시 | REQUIRES_NEW |
| AI 호출          | 없음           |
| 결과 저장          | REQUIRES_NEW |
| 실패 처리          | REQUIRES_NEW |

---

# 10. 실패 처리

* 즉시 재시도 없음
* 다음 배치에서 재처리
* 동일 epoch 2회 실패 시 표시

---

# 11. 시스템 특성

* 벡터 업로드와 분석 책임 분리
* 분석 작업 간 완전 독립
* 작업별 데이터 독립 저장
* 정합성은 epoch 기반으로 보장
* 비교 분석은 비동기 독립 주기 운영

---

# 12. 확장 고려사항

* 멀티 인스턴스 진입 시 MQ 도입 검토
* AI 서버 처리량 기반 동시성 조정
* 모델 변경 시 수동 전체 재분석 전략
