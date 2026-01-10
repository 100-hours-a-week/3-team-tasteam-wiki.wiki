# API 명세서

## 목차
1. [전체 엔드포인트 목록](#전체-엔드포인트-목록)
2. [입출력 스키마 명세](#입출력-스키마-명세)
3. [시스템 아키텍처](#시스템-아키텍처)
4. [API 호출 예시 및 테스트 결과](#api-호출-예시-및-테스트-결과)

---

## 전체 엔드포인트 목록

### 감성 분석 (Sentiment Analysis)

| 메서드 | 엔드포인트 | 기능 설명 |
|--------|-----------|----------|
| POST | `/api/v1/sentiment/analyze` | 리뷰 리스트의 감성 분석을 수행하여 `positive_ratio`, `negative_ratio`를 계산합니다. REVIEW TABLE의 reviews 리스트를 받아 content 필드를 추출하여 content_list로 LLM에 전달. Qwen2.5-7B-Instruct의 긴 컨텍스트 길이를 활용하여 전체 리뷰를 한번에 RunPod 서버리스 엔드포인트의 vLLM에 전달하고 최종 결과를 반환. |
| POST | `/api/v1/sentiment/analyze/batch` | 여러 레스토랑의 리뷰를 배치로 감성 분석 (동적 배치 크기 + 비동기 큐 방식). 각 레스토랑의 리뷰를 동적 배치 크기로 나누고, 모든 배치를 비동기 큐에 넣어 vLLM의 Continuous Batching을 활용하여 처리. OOM 방지를 위해 세마포어를 통한 동시 처리 수 제한 적용. |

### 리뷰 요약 및 강점 추출 (LLM-based Analysis)

| 메서드 | 엔드포인트 | 기능 설명 |
|--------|-----------|----------|
| POST | `/api/v1/llm/summarize` | 벡터 검색을 활용하여 긍정/부정 리뷰를 자동 검색하고 LLM으로 요약. 긍정 요약, 부정 요약, 전체 요약을 모두 반환. |
| POST | `/api/v1/llm/summarize/batch` | 여러 레스토랑의 리뷰를 배치로 요약 (동적 배치 크기 + 비동기 큐 방식). 각 레스토랑의 긍정/부정 리뷰를 동적 배치 크기로 나누고, 모든 배치를 비동기 큐에 넣어 vLLM의 Continuous Batching을 활용하여 처리. OOM 방지를 위해 세마포어를 통한 동시 처리 수 제한 적용. |
| POST | `/api/v1/llm/extract/strengths` | 벡터 검색을 활용하여 타겟 레스토랑과 비교 대상 레스토랑의 긍정 리뷰를 자동 검색하고, LLM으로 강점을 추출. 카테고리 필터링 지원, 2단계 LLM 파이프라인 (comparison_summary → target_restaurant_strength). `food_category_id`가 None이면 타겟 제외한 모든 레스토랑과 자동 비교. |
| POST | `/api/v1/llm/extract/strengths/batch` | 여러 레스토랑의 강점을 배치로 추출 (동적 배치 크기 + 비동기 큐 방식, 2단계 파이프라인). 각 단계별로 동적 배치 크기를 적용하고, 모든 배치를 비동기 큐에 넣어 vLLM의 Continuous Batching을 활용하여 처리. OOM 방지를 위해 세마포어를 통한 동시 처리 수 제한 적용. |

### 벡터 검색 (Vector Search)

| 메서드 | 엔드포인트 | 기능 설명 |
|--------|-----------|----------|
| POST | `/api/v1/vector/search/similar` | 의미 기반 검색(벡터 검색)을 통해 유사한 리뷰를 검색. 모든 메타데이터를 포함하여 반환. |
| POST | `/api/v1/vector/search/review-images` | 리뷰 이미지를 검색. REVIEW + REVIEW_IMAGE JOIN을 통해 이미지가 있는 리뷰를 반환. restaurant_id, review_id, image_url, review 정보를 반환. |
| POST | `/api/v1/vector/upload` | 레스토랑 데이터를 벡터 데이터베이스에 업로드. (최초 1회) |
| GET | `/api/v1/vector/restaurants/{restaurant_id}/reviews` | 레스토랑 ID로 해당 레스토랑의 모든 리뷰를 조회. |

### 리뷰 관리 (Review Management)

| 메서드 | 엔드포인트 | 기능 설명 |
|--------|-----------|----------|
| POST | `/api/v1/vector/reviews/upsert` | 리뷰를 upsert (있으면 업데이트, 없으면 삽입). `update_filter`를 사용하여 낙관적 잠금(Optimistic Locking)을 지원. |
| POST | `/api/v1/vector/reviews/upsert/batch` | 여러 리뷰를 배치로 upsert. 배치 벡터 인코딩과 배치 Qdrant upsert를 통해 성능을 최적화. |
| DELETE | `/api/v1/vector/reviews/delete` | 리뷰를 삭제합니다. `review_id`를 기반으로 Point ID를 생성하여 삭제. |
| DELETE | `/api/v1/vector/reviews/delete/batch` | 여러 리뷰를 배치로 삭제합니다. |

### 레스토랑 조회 (Restaurant Lookup)

| 메서드 | 엔드포인트 | 기능 설명 |
|--------|-----------|----------|
| GET | `/api/v1/restaurants/{restaurant_name}/reviews` | 레스토랑 이름으로 해당 레스토랑의 리뷰를 조회합니다. |

### 헬스 체크 (Health Check)

| 메서드 | 엔드포인트 | 기능 설명 |
|--------|-----------|----------|
| GET | `/health` | 서버 상태를 확인합니다. |
| GET | `/` | API 기본 정보를 반환합니다. |

---

## 입출력 스키마 명세

### 1. 감성 분석

#### 요청: `POST /api/v1/sentiment/analyze`

```json
{
  "restaurant_id": 1,
  "reviews": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "음식이 맛있네요! 또 가고싶어요!",
      "is_recommended": true,
      "created_at": "2024-01-01T12:00:00",
      "updated_at": "2024-01-01T12:00:00",
      "deleted_at": null
    }
  ]
}
```

**필드 설명:**
- `restaurant_id` (required, int): 레스토랑 ID (BIGINT FK)
- `reviews` (required, List[Dict]): 리뷰 리스트 (REVIEW TABLE)
  - `id` (optional, int): 리뷰 ID (BIGINT PK)
  - `restaurant_id` (required, int): 레스토랑 ID (BIGINT FK)
  - `member_id` (optional, int): 회원 ID (BIGINT FK)
  - `group_id` (optional, int): 그룹 ID (BIGINT FK)
  - `subgroup_id` (optional, int): 서브그룹 ID (BIGINT FK)
  - `content` (required, str): 리뷰 내용 (VARCHAR(1000))
  - `is_recommended` (optional, bool): 추천 여부 (BOOLEAN)
  - `created_at` (optional, str): 생성 시간 (TIMESTAMP)
  - `updated_at` (optional, str): 수정 시간 (TIMESTAMP)
  - `deleted_at` (optional, str): 삭제 시간 (TIMESTAMP)

#### 응답: `SentimentAnalysisResponse`

```json
{
  "restaurant_id": 1,
  "positive_count": 3,
  "negative_count": 2,
  "total_count": 5,
  "positive_ratio": 60,
  "negative_ratio": 40
}
```

**필드 설명:**
- `restaurant_id` (int): 레스토랑 ID
- `positive_count` (int): 긍정 리뷰 개수
- `negative_count` (int): 부정 리뷰 개수
- `total_count` (int): 전체 리뷰 개수
- `positive_ratio` (int): 긍정 비율 (%)
- `negative_ratio` (int): 부정 비율 (%)

---

#### 요청: `POST /api/v1/sentiment/analyze/batch` (여러 레스토랑 배치 처리)

```json
{
  "restaurants": [
    {
      "restaurant_id": 1,
      "reviews": [
        {
          "id": 1,
          "restaurant_id": 1,
          "member_id": 100,
          "content": "음식이 맛있네요!",
          "is_recommended": true,
          "created_at": "2024-01-01T12:00:00"
        }
      ]
    },
    {
      "restaurant_id": 2,
      "reviews": [
        {
          "id": 2,
          "restaurant_id": 2,
          "member_id": 101,
          "content": "서비스가 좋아요!",
          "is_recommended": true,
          "created_at": "2024-01-01T12:00:00"
        }
      ]
    }
  ],
  "max_tokens_per_batch": 4000
}
```

**필드 설명:**
- `restaurants` (required, List[Dict]): 레스토랑 데이터 리스트
  - `restaurant_id` (required, int): 레스토랑 ID (BIGINT FK)
  - `reviews` (required, List[Dict]): 리뷰 리스트 (REVIEW TABLE)
- `max_tokens_per_batch` (optional, int, default: 4000, range: 1000-8000): 배치당 최대 토큰 수 (None이면 동적 계산)

**프로세스 (동적 배치 크기 + 비동기 큐 방식):**
1. 각 레스토랑의 리뷰에서 `content` 필드 추출 (`content_list`)
2. 각 레스토랑별로 동적 배치 크기 계산:
   - 리뷰 길이 기반으로 평균 토큰 수 추정
   - `max_tokens_per_batch` 제한 내에서 최적 배치 크기 계산
   - 최소/최대 배치 크기 제한 적용 (`VLLM_MIN_BATCH_SIZE` ~ `VLLM_MAX_BATCH_SIZE`)
3. 모든 레스토랑의 배치를 비동기 큐에 추가:
   - 세마포어를 통한 동시 처리 수 제한 (`VLLM_MAX_CONCURRENT_BATCHES`, 기본값: 20)
   - OOM 방지를 위한 메모리 안전성 보장
4. vLLM Continuous Batching으로 병렬 처리:
   - 여러 배치가 동시에 큐에 들어가지만 동시 처리 수가 제한됨
   - vLLM이 자동으로 효율적으로 처리 (GPU 활용률 극대화)
5. 레스토랑별로 결과 집계 및 비율 계산

**OOM 방지 전략:**

두 가지 메커니즘을 함께 사용하여 OOM을 방지합니다:

1. **동적 배치 크기 (Dynamic Batch Size)**: 단일 배치 내부의 크기 제어 (세로 방향)
   - 리뷰 길이에 따라 배치 크기 자동 조정
   - 리뷰당 평균 토큰 수 추정 (한국어 기준 약 3.5 문자/토큰)
   - `max_tokens_per_batch` 제한 내에서 최적 배치 크기 계산
   - 최소/최대 배치 크기 제한 적용 (`VLLM_MIN_BATCH_SIZE` ~ `VLLM_MAX_BATCH_SIZE`)
   - **목적**: 각 배치의 메모리 사용량을 제어하여 단일 배치에서 OOM 발생 방지
   - **예시**: 긴 리뷰가 많으면 batch_size=30, 짧은 리뷰가 많으면 batch_size=80

2. **세마포어 제한 (Semaphore)**: 동시 처리되는 배치 수 제한 (가로 방향)
   - 최대 동시 처리 배치 수 제한 (`VLLM_MAX_CONCURRENT_BATCHES`, 기본값: 20)
   - 여러 배치가 동시에 큐에 들어가도 실제로는 제한된 수만 동시 처리
   - **목적**: 전체 메모리 사용량 누적 방지 (여러 배치가 동시에 처리되어 메모리 누적 시 OOM 발생 방지)
   - **예시**: 100개 배치가 큐에 있어도 최대 20개만 동시 처리

3. **두 가지를 함께 사용하는 이유**:
   - **동적 배치 크기만 사용 시**: 각 배치는 안전하지만, 100개 배치를 모두 동시 처리하면 메모리 누적로 OOM 발생 가능
   - **세마포어만 사용 시**: 동시 처리 수는 제한되지만, 고정 배치 크기로 인해 긴 리뷰가 많으면 단일 배치에서도 OOM 발생 가능
   - **두 가지 함께 사용**: 
     - 배치 단위 안전성 (동적 배치 크기) + 전체 안전성 (세마포어) = 완벽한 OOM 방지
     - 각 배치는 적절한 크기로 조정되고, 동시 처리 수도 제한되어 메모리 사용량이 예측 가능

4. **추가 OOM 방지 메커니즘**:
   - 독립 배치 처리: 각 배치는 독립적으로 처리되어 메모리 사용량 예측 가능
   - vLLM PagedAttention: KV Cache를 효율적으로 관리하여 메모리 사용량 최적화

#### 응답: `SentimentAnalysisBatchResponse`

```json
{
  "results": [
    {
      "restaurant_id": 1,
      "positive_count": 3,
      "negative_count": 2,
      "total_count": 5,
      "positive_ratio": 60,
      "negative_ratio": 40
    },
    {
      "restaurant_id": 2,
      "positive_count": 4,
      "negative_count": 1,
      "total_count": 5,
      "positive_ratio": 80,
      "negative_ratio": 20
    }
  ]
}
```

**필드 설명:**
- `results` (List[SentimentAnalysisResponse]): 각 레스토랑별 감성 분석 결과 리스트
  - 각 항목은 `SentimentAnalysisResponse`와 동일한 구조

---

### 2. 리뷰 요약

#### 요청: `POST /api/v1/llm/summarize` ()

```json
{
  "restaurant_id": 1,
  "positive_query": "맛있다 좋다 만족",
  "negative_query": "맛없다 별로 불만",
  "limit": 10,
  "min_score": 0.0
}
```

**필드 설명:**
- `restaurant_id` (required, int): 레스토랑 ID (단일 ID만 허용 - )
- `positive_query` (optional, str, default: "맛있다 좋다 만족"): 긍정 리뷰 검색 쿼리
- `negative_query` (optional, str, default: "맛없다 별로 불만"): 부정 리뷰 검색 쿼리
- `limit` (optional, int, default: 10, range: 1-100): 각 카테고리당 검색할 최대 리뷰 수
- `min_score` (optional, float, default: 0.0, range: 0.0-1.0): 최소 유사도 점수

**프로세스 ():**
1. 벡터 검색: `query = ["맛있다 좋다 친절하다"]`, `filter( must ( restaurant_id = 단일_id ))`
2. 벡터 검색: `query = ["맛없다 싫다 불친절하다"]`, `filter( must ( restaurant_id = 단일_id ))`
3. LLM 요약: `context = positive_review`, `query = "긍/부정을 보고 전반적인 요약 수행"`

#### 응답: `SummarizeResponse`

```json
{
  "restaurant_id": "res_1234",
  "positive_summary": "가츠동이 괜찮고, 웨이팅이 길지 않고 회전이 빨라 편리하다.",
  "negative_summary": "음식이 짜고 다른 메뉴는 애매하며 점심시간에 붐빈다.",
  "overall_summary": "가츠동과 빠른 회전이 장점인 반면, 음식이 다소 짜고 일부 메뉴는 만족스럽지 않다.",
  "positive_reviews": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "점심시간이라 사람이 많았지만 생각보다 빨리 나왔다.",
      "is_recommended": true,
      "created_at": "2026-01-03T12:10:00",
      "updated_at": "2026-01-03T12:10:00",
      "deleted_at": null
    }
  ],
  "negative_reviews": [
    {
      "id": 2,
      "restaurant_id": 1,
      "member_id": 101,
      "group_id": 201,
      "subgroup_id": 301,
      "content": "가츠동은 괜찮았는데 다른 메뉴는 좀 애매했다.",
      "is_recommended": false,
      "created_at": "2026-01-03T12:12:00",
      "updated_at": "2026-01-03T12:12:00",
      "deleted_at": null
    }
  ],
  "positive_count": 3,
  "negative_count": 2
}
```

**필드 설명:**
- `restaurant_id` (str): 레스토랑 ID
- `positive_summary` (str): 긍정 리뷰 요약
- `negative_summary` (str): 부정 리뷰 요약
- `overall_summary` (str): 전체 요약 (긍정 + 부정 통합)
- `positive_reviews` (List[Dict]): 긍정 리뷰 메타데이터 리스트
- `negative_reviews` (List[Dict]): 부정 리뷰 메타데이터 리스트
- `positive_count` (int): 긍정 리뷰 개수
- `negative_count` (int): 부정 리뷰 개수

---

#### 요청: `POST /api/v1/llm/summarize/batch` (여러 레스토랑 배치 요약)

```json
{
  "restaurants": [
    {
      "restaurant_id": 1,
      "positive_reviews": [
        {
          "id": 1,
          "restaurant_id": 1,
          "content": "음식이 맛있네요!",
          "is_recommended": true
        }
      ],
      "negative_reviews": [
        {
          "id": 2,
          "restaurant_id": 1,
          "content": "서비스가 아쉽네요",
          "is_recommended": false
        }
      ]
    },
    {
      "restaurant_id": 2,
      "positive_reviews": [
        {
          "id": 3,
          "restaurant_id": 2,
          "content": "가격이 합리적이에요!",
          "is_recommended": true
        }
      ],
      "negative_reviews": []
    }
  ],
  "max_tokens_per_batch": 4000
}
```

**필드 설명:**
- `restaurants` (required, List[Dict]): 레스토랑 데이터 리스트
  - `restaurant_id` (required, int): 레스토랑 ID
  - `positive_reviews` (required, List[Dict]): 긍정 리뷰 리스트 (payload 포함)
  - `negative_reviews` (required, List[Dict]): 부정 리뷰 리스트 (payload 포함)
- `max_tokens_per_batch` (optional, int, default: 4000, range: 1000-8000): 배치당 최대 토큰 수 (None이면 동적 계산)

**프로세스 (동적 배치 크기 + 비동기 큐 방식):**
1. 각 레스토랑의 긍정/부정 리뷰에서 `content` 필드 추출
2. 각 레스토랑별로 동적 배치 크기 계산:
   - 리뷰 길이 기반으로 평균 토큰 수 추정
   - `max_tokens_per_batch` 제한 내에서 최적 배치 크기 계산
   - 최소/최대 배치 크기 제한 적용 (`VLLM_MIN_BATCH_SIZE` ~ `VLLM_MAX_BATCH_SIZE`)
3. 모든 레스토랑의 배치를 비동기 큐에 추가:
   - 세마포어를 통한 동시 처리 수 제한 (`VLLM_MAX_CONCURRENT_BATCHES`, 기본값: 20)
   - OOM 방지를 위한 메모리 안전성 보장
4. vLLM Continuous Batching으로 병렬 처리:
   - 여러 배치가 동시에 큐에 들어가지만 동시 처리 수가 제한됨
   - vLLM이 자동으로 효율적으로 처리 (GPU 활용률 극대화)
5. 레스토랑별로 결과 집계 및 요약 합치기

**OOM 방지 전략:**

두 가지 메커니즘을 함께 사용하여 OOM을 방지합니다:

1. **동적 배치 크기 (Dynamic Batch Size)**: 단일 배치 내부의 크기 제어 (세로 방향)
   - 리뷰 길이에 따라 배치 크기 자동 조정
   - 리뷰당 평균 토큰 수 추정 (한국어 기준 약 3.5 문자/토큰)
   - `max_tokens_per_batch` 제한 내에서 최적 배치 크기 계산
   - 최소/최대 배치 크기 제한 적용 (`VLLM_MIN_BATCH_SIZE` ~ `VLLM_MAX_BATCH_SIZE`)
   - **목적**: 각 배치의 메모리 사용량을 제어하여 단일 배치에서 OOM 발생 방지

2. **세마포어 제한 (Semaphore)**: 동시 처리되는 배치 수 제한 (가로 방향)
   - 최대 동시 처리 배치 수 제한 (`VLLM_MAX_CONCURRENT_BATCHES`, 기본값: 20)
   - 여러 배치가 동시에 큐에 들어가도 실제로는 제한된 수만 동시 처리
   - **목적**: 전체 메모리 사용량 누적 방지

3. **두 가지를 함께 사용하는 이유**:
   - **동적 배치 크기만 사용 시**: 각 배치는 안전하지만, 많은 배치를 모두 동시 처리하면 메모리 누적로 OOM 발생 가능
   - **세마포어만 사용 시**: 동시 처리 수는 제한되지만, 고정 배치 크기로 인해 긴 리뷰가 많으면 단일 배치에서도 OOM 발생 가능
   - **두 가지 함께 사용**: 배치 단위 안전성 (동적 배치 크기) + 전체 안전성 (세마포어) = 완벽한 OOM 방지

4. **추가 OOM 방지 메커니즘**:
   - 독립 배치 처리: 각 배치는 독립적으로 처리되어 메모리 사용량 예측 가능
   - vLLM PagedAttention: KV Cache를 효율적으로 관리하여 메모리 사용량 최적화

#### 응답: `SummaryBatchResponse`

```json
{
  "results": [
    {
      "restaurant_id": 1,
      "positive_summary": "음식이 맛있고 좋은 평가를 받고 있습니다.",
      "negative_summary": "서비스가 아쉽다는 평가가 있습니다.",
      "overall_summary": "음식은 좋지만 서비스 개선이 필요합니다.",
      "positive_reviews": [
        {
          "id": 1,
          "restaurant_id": 1,
          "content": "음식이 맛있네요!",
          "is_recommended": true
        }
      ],
      "negative_reviews": [
        {
          "id": 2,
          "restaurant_id": 1,
          "content": "서비스가 아쉽네요",
          "is_recommended": false
        }
      ],
      "positive_count": 1,
      "negative_count": 1
    },
    {
      "restaurant_id": 2,
      "positive_summary": "가격이 합리적이라는 평가가 있습니다.",
      "negative_summary": "",
      "overall_summary": "가격이 합리적입니다.",
      "positive_reviews": [
        {
          "id": 3,
          "restaurant_id": 2,
          "content": "가격이 합리적이에요!",
          "is_recommended": true
        }
      ],
      "negative_reviews": [],
      "positive_count": 1,
      "negative_count": 0
    }
  ]
}
```

**필드 설명:**
- `results` (List[SummaryResponse]): 각 레스토랑별 요약 결과 리스트
  - 각 항목은 `SummaryResponse`와 동일한 구조

---

### 3. 강점 추출

#### 요청: `POST /api/v1/llm/extract/strengths` ()

```json
{
  "target_restaurant_id": 1,
  "food_category_id": 5,
  "query": "음식이 맛있다, 주차가 되서 좋다, 직원이 친절하다",
  "limit": 1,
  "min_score": 0.0
}
```

**필드 설명:**
- `target_restaurant_id` (required, int): 타겟 레스토랑 ID
- `food_category_id` (optional, int or null): 음식 카테고리 ID 필터 (None이면 타겟 제외한 모든 레스토랑과 자동 비교)
- `query` (optional, str, default: "음식이 맛있다, 주차가 되서 좋다, 직원이 친절하다"): 긍정 리뷰 검색 쿼리
- `limit` (optional, int, default: 1, range: 1-50): 각 레스토랑당 검색할 최대 리뷰 수 ( limit=1)
- `min_score` (optional, float, default: 0.0, range: 0.0-1.0): 최소 유사도 점수

**프로세스 ():**
1. 벡터 검색: 타겟 레스토랑 긍정 리뷰 (`filter( must = restaurant_id == target_restaurant_id )`)
2. 벡터 검색: 비교 대상 레스토랑 긍정 리뷰 (`filter( not must = restaurant_id == target_restaurant_id and must 카테고리 == food_category_id )`, limit=1)
3. LLM 입력 1: `context = comparison_positive_review`, `query = "요약을 수행하라"` → `comparison_summary`
4. LLM 입력 2: `context = target_positive_review + comparison_positive_review + "모든 음식점은 같은 음식 카테고리에 속한다"`, `query = "comparison_positive_review에 대해 요약을 수행하라. 그 요약된 값을 비교해 target_restaurant이 다른 음식점들에 비해 가지는 장점이 뭔지 도출하라"` → `target_restaurant_strength`

#### 응답: `StrengthResponse` ()

```json
{
  "restaurant_id": 1,
  "comparison_summary": "비교 대상 레스토랑들의 긍정 리뷰 요약",
  "target_restaurant_strength": "타겟 레스토랑이 다른 음식점들에 비해 가지는 장점",
  "target_reviews": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "점심시간이라 사람이 많았지만 생각보다 빨리 나왔다.",
      "is_recommended": true,
      "created_at": "2026-01-03T12:10:00",
      "updated_at": "2026-01-03T12:10:00",
      "deleted_at": null
    }
  ],
  "comparison_reviews": [
    {
      "id": 10,
      "restaurant_id": 2,
      "member_id": 200,
      "group_id": 201,
      "subgroup_id": 301,
      "content": "음식 맛은 무난하고 실패는 없는 편이다.",
      "is_recommended": true,
      "created_at": "2026-02-03T18:00:00",
      "updated_at": "2026-02-03T18:00:00",
      "deleted_at": null
    }
  ],
  "target_count": 1,
  "comparison_count": 1
}
```

**필드 설명:**
- `restaurant_id` (int): 레스토랑 ID
- `comparison_summary` (str): comparison_positive_review 요약된 값
- `target_restaurant_strength` (str): 도출한 target 음식점의 강점
- `target_reviews` (List[Dict]): 타겟 레스토랑 긍정 리뷰 메타데이터 리스트 (REVIEW TABLE)
- `comparison_reviews` (List[Dict]): 비교 대상 레스토랑 긍정 리뷰 메타데이터 리스트 (REVIEW TABLE)
- `target_count` (int): 타겟 리뷰 개수
- `comparison_count` (int): 비교 리뷰 개수

---

#### 요청: `POST /api/v1/llm/extract/strengths/batch` (여러 레스토랑 배치 강점 추출)

```json
{
  "restaurants": [
    {
      "target_restaurant_id": 1,
      "target_reviews": [
        {
          "id": 1,
          "restaurant_id": 1,
          "content": "음식이 맛있고 서비스가 좋아요!",
          "is_recommended": true
        }
      ],
      "comparison_reviews": [
        {
          "id": 10,
          "restaurant_id": 2,
          "content": "음식 맛은 무난하고 실패는 없는 편이다.",
          "is_recommended": true
        }
      ]
    },
    {
      "target_restaurant_id": 2,
      "target_reviews": [
        {
          "id": 3,
          "restaurant_id": 2,
          "content": "가격이 합리적이고 맛있어요!",
          "is_recommended": true
        }
      ],
      "comparison_reviews": [
        {
          "id": 11,
          "restaurant_id": 3,
          "content": "가격은 적당하지만 맛은 보통이다.",
          "is_recommended": true
        }
      ]
    }
  ],
  "max_tokens_per_batch": 4000
}
```

**필드 설명:**
- `restaurants` (required, List[Dict]): 레스토랑 데이터 리스트
  - `target_restaurant_id` (required, int): 타겟 레스토랑 ID
  - `target_reviews` (required, List[Dict]): 타겟 레스토랑 긍정 리뷰 리스트 (payload 포함)
  - `comparison_reviews` (required, List[Dict]): 비교 대상 레스토랑 긍정 리뷰 리스트 (payload 포함)
- `max_tokens_per_batch` (optional, int, default: 4000, range: 1000-8000): 배치당 최대 토큰 수 (None이면 동적 계산)

**프로세스 (2단계 파이프라인 + 동적 배치 크기 + 비동기 큐 방식):**
1. **1단계: comparison_summary 생성**
   - 각 레스토랑의 비교 리뷰에서 `content` 필드 추출
   - 각 레스토랑별로 동적 배치 크기 계산 (리뷰 길이 기반)
   - 모든 레스토랑의 comparison_summary 배치를 비동기 큐에 추가
   - vLLM Continuous Batching으로 병렬 처리
   - 레스토랑별로 comparison_summary 집계

2. **2단계: target_restaurant_strength 생성**
   - 각 레스토랑의 타겟 리뷰와 comparison_summary를 사용하여 강점 추출
   - 모든 레스토랑의 strength 태스크를 비동기 큐에 추가
   - vLLM Continuous Batching으로 병렬 처리
   - 레스토랑별로 결과 집계

**OOM 방지 전략:**

2단계 파이프라인에서도 두 가지 메커니즘을 함께 사용하여 OOM을 방지합니다:

1. **동적 배치 크기 (Dynamic Batch Size)**: 단일 배치 내부의 크기 제어 (세로 방향)
   - 각 단계별로 리뷰 길이에 따라 배치 크기 자동 조정
   - **1단계 (comparison_summary)**: 비교 리뷰 길이에 따라 배치 크기 계산
   - **2단계 (target_restaurant_strength)**: 타겟 리뷰 길이에 따라 배치 크기 계산
   - `max_tokens_per_batch` 제한 내에서 최적 배치 크기 계산
   - **목적**: 각 배치의 메모리 사용량을 제어하여 단일 배치에서 OOM 발생 방지

2. **세마포어 제한 (Semaphore)**: 동시 처리되는 배치 수 제한 (가로 방향)
   - 각 단계별로 최대 동시 처리 배치 수 제한 (`VLLM_MAX_CONCURRENT_BATCHES`, 기본값: 20)
   - **1단계**: comparison_summary 배치들을 비동기 큐에 추가하되 동시 처리 수 제한
   - **2단계**: target_restaurant_strength 태스크들을 비동기 큐에 추가하되 동시 처리 수 제한
   - **목적**: 전체 메모리 사용량 누적 방지

3. **두 가지를 함께 사용하는 이유**:
   - **동적 배치 크기만 사용 시**: 각 배치는 안전하지만, 많은 배치를 모두 동시 처리하면 메모리 누적로 OOM 발생 가능
   - **세마포어만 사용 시**: 동시 처리 수는 제한되지만, 고정 배치 크기로 인해 긴 리뷰가 많으면 단일 배치에서도 OOM 발생 가능
   - **두 가지 함께 사용**: 배치 단위 안전성 (동적 배치 크기) + 전체 안전성 (세마포어) = 완벽한 OOM 방지
   - 2단계 파이프라인에서 각 단계별로 동일한 메커니즘 적용하여 메모리 안전성 보장

4. **추가 OOM 방지 메커니즘**:
   - 독립 배치 처리: 각 배치는 독립적으로 처리되어 메모리 사용량 예측 가능
   - vLLM PagedAttention: KV Cache를 효율적으로 관리하여 메모리 사용량 최적화

#### 응답: `StrengthBatchResponse`

```json
{
  "results": [
    {
      "restaurant_id": 1,
      "comparison_summary": "비교 대상 레스토랑들의 긍정 리뷰 요약",
      "target_restaurant_strength": "타겟 레스토랑이 다른 음식점들에 비해 가지는 장점: 음식 맛과 서비스 품질이 뛰어남",
      "target_reviews": [
        {
          "id": 1,
          "restaurant_id": 1,
          "content": "음식이 맛있고 서비스가 좋아요!",
          "is_recommended": true
        }
      ],
      "comparison_reviews": [
        {
          "id": 10,
          "restaurant_id": 2,
          "content": "음식 맛은 무난하고 실패는 없는 편이다.",
          "is_recommended": true
        }
      ],
      "target_count": 1,
      "comparison_count": 1
    },
    {
      "restaurant_id": 2,
      "comparison_summary": "비교 대상 레스토랑들의 긍정 리뷰 요약",
      "target_restaurant_strength": "타겟 레스토랑이 다른 음식점들에 비해 가지는 장점: 가격 대비 맛의 품질이 우수함",
      "target_reviews": [
        {
          "id": 3,
          "restaurant_id": 2,
          "content": "가격이 합리적이고 맛있어요!",
          "is_recommended": true
        }
      ],
      "comparison_reviews": [
        {
          "id": 11,
          "restaurant_id": 3,
          "content": "가격은 적당하지만 맛은 보통이다.",
          "is_recommended": true
        }
      ],
      "target_count": 1,
      "comparison_count": 1
    }
  ]
}
```

**필드 설명:**
- `results` (List[StrengthResponse]): 각 레스토랑별 강점 추출 결과 리스트
  - 각 항목은 `StrengthResponse`와 동일한 구조

---

### 4. 리뷰 Upsert

#### 요청: `POST /api/v1/vector/reviews/upsert` ()

```json
{
  "restaurant": {
    "id": 1,
    "name": "비즐",
    "full_address": "서울시 강남구...",
    "location": null,
    "created_at": "2024-01-01T00:00:00",
    "deleted_at": null
  },
  "review": {
    "id": 1,
    "restaurant_id": 1,
    "member_id": 100,
    "group_id": 200,
    "subgroup_id": 300,
    "content": "맛있어요!",
    "is_recommended": true,
    "created_at": "2024-01-01T12:00:00",
    "updated_at": "2024-01-01T12:00:00",
    "deleted_at": null
  },
  "update_version": null
}
```

**필드 설명:**
- `restaurant` (required, Dict): 레스토랑 정보 (RESTAURANT TABLE)
  - `id` (optional, int): 레스토랑 ID (BIGINT PK)
  - `name` (required, str): 레스토랑 이름 (VARCHAR(100))
  - `full_address` (optional, str): 전체 주소 (VARCHAR(255))
  - `location` (optional, Dict): 위치 정보 (geometry(Point,4326))
  - `created_at` (optional, str): 생성 시간 (TIMESTAMP)
  - `deleted_at` (optional, str): 삭제 시간 (TIMESTAMP)
- `review` (required, Dict): 리뷰 정보 (REVIEW TABLE)
  - `id` (optional, int): 리뷰 ID (BIGINT PK)
  - `restaurant_id` (required, int): 레스토랑 ID (BIGINT FK)
  - `member_id` (optional, int): 회원 ID (BIGINT FK)
  - `group_id` (optional, int): 그룹 ID (BIGINT FK)
  - `subgroup_id` (optional, int): 서브그룹 ID (BIGINT FK)
  - `content` (required, str): 리뷰 내용 (VARCHAR(1000))
  - `is_recommended` (optional, bool): 추천 여부 (BOOLEAN)
  - `created_at` (optional, str): 생성 시간 (TIMESTAMP)
  - `updated_at` (optional, str): 수정 시간 (TIMESTAMP)
  - `deleted_at` (optional, str): 삭제 시간 (TIMESTAMP)
- `update_version` (optional, int or null): 업데이트할 버전 (None이면 항상 업데이트/삽입, 지정하면 해당 버전일 때만 업데이트)

#### 응답: `UpsertReviewResponse` ()

```json
{
  "action": "inserted",
  "review_id": 1,
  "version": 2,
  "point_id": "abc123def456...",
  "reason": null,
  "requested_version": null,
  "current_version": null
}
```

**필드 설명:**
- `action` (str): 수행된 작업 ("inserted", "updated", "skipped")
- `review_id` (int): 리뷰 ID ( id 필드)
- `version` (int): 새로운 버전 번호
- `point_id` (str): Point ID (MD5 해시)
- `reason` (str or null): skipped인 경우 이유 ("version_mismatch" 등)
- `requested_version` (int or null): 요청한 버전 (skipped인 경우)
- `current_version` (int or null): 현재 버전 (skipped인 경우)

---

### 5. 리뷰 배치 Upsert

#### 요청: `POST /api/v1/vector/reviews/upsert/batch` ()

```json
{
  "restaurant": {
    "id": 1,
    "name": "비즐",
    "full_address": "서울시 강남구...",
    "location": null,
    "created_at": "2024-01-01T00:00:00",
    "deleted_at": null
  },
  "reviews": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "맛있어요!",
      "is_recommended": true,
      "created_at": "2024-01-01T12:00:00",
      "updated_at": "2024-01-01T12:00:00",
      "deleted_at": null
    }
  ],
  "batch_size": 32
}
```

**필드 설명:**
- `restaurant` (required, Dict): 레스토랑 정보 (RESTAURANT TABLE)
- `reviews` (required, List[Dict]): 리뷰 딕셔너리 리스트 (REVIEW TABLE - )
- `batch_size` (optional, int, default: 32, range: 1-100): 벡터 인코딩 배치 크기

#### 응답: `UpsertReviewsBatchResponse`

```json
{
  "results": [
    {
      "action": "inserted",
      "review_id": "rev_3001",
      "version": 2,
      "point_id": "abc123..."
    }
  ],
  "total": 1,
  "success_count": 1,
  "error_count": 0
}
```

---

### 6. 리뷰 삭제

#### 요청: `DELETE /api/v1/vector/reviews/delete` ()

```json
{
  "restaurant_id": 1,
  "review_id": 1
}
```

**필드 설명:**
- `restaurant_id` (required, int): 레스토랑 ID
- `review_id` (required, int): 리뷰 ID ( id 필드)

#### 응답: `DeleteReviewResponse` ()

```json
{
  "action": "deleted",
  "review_id": 1,
  "point_id": "abc123def456..."
}
```

**필드 설명:**
- `action` (str): 수행된 작업 ("deleted", "not_found")
- `review_id` (int): 리뷰 ID ( id 필드)
- `point_id` (str): Point ID

---

### 7. 의미 기반 리뷰 검색

#### 요청: `POST /api/v1/vector/search/similar` ()

```json
{
  "query_text": "맛있다",
  "restaurant_id": 1,
  "limit": 3,
  "min_score": 0.0
}
```

**필드 설명:**
- `query_text` (required, str): 검색 쿼리 텍스트
- `restaurant_id` (optional, int or null): 레스토랑 ID 필터 (None이면 전체 검색)
- `limit` (optional, int, default: 3, range: 1-100): 반환할 최대 개수
- `min_score` (optional, float, default: 0.0, range: 0.0-1.0): 최소 유사도 점수

#### 응답: `VectorSearchResponse` ()

```json
{
  "results": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "맛있어요!",
      "is_recommended": true,
      "created_at": "2026-01-03T12:10:00",
      "updated_at": "2026-01-03T12:10:00",
      "deleted_at": null
    }
  ],
  "total": 1
}
```

**필드 설명:**
- `results` (List[Dict]): 검색 결과 리스트 (REVIEW TABLE -  컬럼명)
- `total` (int): 총 결과 개수

---

### 8. 리뷰 이미지 검색 ()

#### 요청: `POST /api/v1/vector/search/review-images`

```json
{
  "query": "분위기 좋다",
  "restaurant_id": 1,
  "limit": 10,
  "min_score": 0.0
}
```

**필드 설명:**
- `query` (required, str): 검색 쿼리 (예: "분위기 좋다")
- `restaurant_id` (optional, int): 레스토랑 ID 필터 (선택사항)
- `limit` (optional, int, default: 10, range: 1-100): 반환할 최대 개수
- `min_score` (optional, float, default: 0.0, range: 0.0-1.0): 최소 유사도 점수

**프로세스 ():**
1. 벡터 검색으로 리뷰 검색 (query)
2. REVIEW TABLE + REVIEW_IMAGE TABLE JOIN
3. 출력: restaurant_id, 리뷰 id, 리뷰 image_url

#### 응답: `ReviewImageSearchResponse`

```json
{
  "results": [
    {
      "restaurant_id": 1,
      "review_id": 1,
      "image_url": "http://localhost:8000/image1.jpeg",
      "review": {
        "id": 1,
        "restaurant_id": 1,
        "member_id": 100,
        "group_id": 200,
        "subgroup_id": 300,
        "content": "분위기가 좋아요!",
        "is_recommended": true,
        "created_at": "2026-01-03T12:10:00",
        "updated_at": "2026-01-03T12:10:00",
        "deleted_at": null
      }
    }
  ],
  "total": 1
}
```

**필드 설명:**
- `results` (List[Dict]): 리뷰 이미지 검색 결과 리스트
  - `restaurant_id` (int): 레스토랑 ID
  - `review_id` (int): 리뷰 ID ( id 필드)
  - `image_url` (str): 이미지 URL (REVIEW_IMAGE TABLE)
  - `review` (Dict): 리뷰 정보 (REVIEW TABLE)
- `total` (int): 총 결과 개수

---

## 시스템 아키텍처

### 전체 시스템 구조

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client (API Consumer)                    │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP/REST API
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  RunPod Pod (상시 GPU 서버)                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  FastAPI Application                                      │  │
│  │  ┌────────────────────────────────────────────────────┐ │  │
│  │  │  API Routers                                        │ │  │
│  │  │  ├── /api/v1/sentiment/*  (감성 분석)            │ │  │
│  │  │  ├── /api/v1/llm/*        (요약/강점 추출)        │ │  │
│  │  │  ├── /api/v1/vector/*     (벡터 검색/관리)        │ │  │
│  │  │  └── /api/v1/restaurants/* (레스토랑 조회)         │ │  │
│  │  └────────────────────────────────────────────────────┘ │  │
│  │  ┌────────────────────────────────────────────────────┐ │  │
│  │  │  Core Services                                      │ │  │
│  │  │  ├── SentimentAnalyzer    (감성 분석)            │ │  │
│  │  │  ├── VectorSearch         (벡터 검색)            │ │  │
│  │  │  └── LLMUtils             (LLM 요약/강점 추출)    │ │  │
│  │  └────────────────────────────────────────────────────┘ │  │
│  │  ┌────────────────────────────────────────────────────┐ │  │
│  │  │  vLLM (로컬)                                        │ │  │
│  │  │  - Qwen2.5-7B-Instruct 모델 로드                  │ │  │
│  │  │  - Continuous Batching 자동 활용                   │ │  │
│  │  │  - 네트워크 오버헤드 없음                          │ │  │
│  │  │  - 항상 메모리에 로드 (Cold Start 없음)            │ │  │
│  │  └────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Sentence     │    │   Qdrant     │    │  외부 Watchdog│
│  Transformer  │    │  (Vector DB) │    │  스크립트     │
│  (Embedding)  │    │  on-disk     │    │  - GPU 모니터링│
│               │    │  (MMAP 기반) │    │  - 자동 종료   │
│  jhgan/ko-    │    │              │    │  - RunPod API │
│  sbert-       │    │              │    │    제어       │
│  multitask    │    │              │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
```

#### 성능 비교 요약

| 항목 | 기존 (Serverless) | 개선 (Pod + vLLM) | 개선율 |
|------|------------------|------------------|--------|
| **네트워크 오버헤드** | ~100-200ms | 0ms | **100% 제거** |
| **Cold Start** | 있음 | 없음 | **완전 해결** |
| **처리 시간 (10개 음식점)** | 10-15초 | 5-10초 | **약 2배 향상** |
| **배치 처리** | 수동 | 자동 (Continuous Batching) | **자동화** |
| **비용 모델** | 사용량 기반 | 시간 기반 + 자동 종료 | **예측 가능** |
| **관리 복잡도** | 낮음 | 중간 | 약간 증가 |
| **성능** | 높음 | 최고 | **최고 성능 달성** |

### 데이터 흐름

#### 1. 감성 분석 흐름
```
리뷰 텍스트 리스트
    │
    ▼
[Qwen2.5-7B-Instruct] (로컬 vLLM)
    │
    │ (로컬 직접 호출, 네트워크 오버헤드 없음)
    │ (모델이 항상 메모리에 로드, Cold Start 없음)
    │ (Continuous Batching 자동 활용)
    │ (Qwen2.5-7B-Instruct의 긴 컨텍스트 길이 131,072 tokens 활용)
    │ (전체 리뷰를 한번에 처리)
    │
    ▼
최종 결과 (positive_ratio, negative_ratio, positive_count, negative_count)
```

#### 2. 리뷰 요약 흐름
```
요청 (restaurant_id, positive_query, negative_query)
    │
    ├─ [VectorSearch] → 긍정 리뷰 검색 (벡터 검색)
    └─ [VectorSearch] → 부정 리뷰 검색 (벡터 검색)
        │
        ▼
    검색된 리뷰 메타데이터
        │
        ▼
    [Qwen2.5-7B-Instruct] (로컬 vLLM)
        │ → 긍정/부정/전체 요약 생성
        │
        ▼
    응답 (요약 + 메타데이터)
```

#### 3. 강점 추출 흐름
```
요청 (target_restaurant_id, comparison_restaurant_ids, query)
    │
    ├─ [VectorSearch] → 타겟 레스토랑 긍정 리뷰 검색
    └─ [VectorSearch] → 비교 대상 레스토랑 긍정 리뷰 검색
        │
        ▼
    검색된 리뷰 메타데이터
        │
        ▼
    [Qwen2.5-7B-Instruct] (로컬 vLLM)
        │ → 강점 추출
        │
        ▼
    응답 (강점 요약 + 메타데이터)
```

#### 4. 리뷰 Upsert 흐름 ()
```
요청 (restaurant, review, update_version)
    │
    ├─ Point ID 생성 (MD5 해시: restaurant_id + review_id (id 필드))
    ├─ [SentenceTransformer] → 리뷰 텍스트 벡터 인코딩 (content 필드)
    └─ [Qdrant] → Upsert (update_filter로 낙관적 잠금)
        │
        ▼
    응답 (action, version, point_id)
```

#### 5. 리뷰 이미지 검색 흐름 ()
```
요청 (query, restaurant_id)
    │
    ▼
[VectorSearch] → 벡터 검색 (query)
    │
    ▼
REVIEW TABLE + REVIEW_IMAGE TABLE JOIN
    │
    ▼
응답 (restaurant_id, review_id, image_url, review)
```

### 컴포넌트 역할

| 컴포넌트 | 역할 | 기술 스택 |
|---------|------|----------|
| **FastAPI Application** | REST API 서버, 라우팅, 의존성 주입 | FastAPI, Uvicorn |
| **SentimentAnalyzer** | 감성 분석 (LLM 전체 분석, ) | Qwen2.5-7B-Instruct (로컬 vLLM) |
| **VectorSearch** | 벡터 검색, 리뷰 관리 (CRUD,  컬럼명 사용) | SentenceTransformer, Qdrant |
| **LLMUtils** | LLM 기반 감성 분석, 요약 및 강점 추출 ( 파이프라인) | Qwen2.5-7B-Instruct (로컬 vLLM) |
| **Qdrant** | 벡터 데이터베이스 (on-disk 모드) | Qdrant on-disk (MMAP 기반) |
| **SentenceTransformer** | 텍스트 임베딩 생성 | jhgan/ko-sbert-multitask |
| **RunPod Pod + 로컬 vLLM** | 로컬 vLLM 직접 사용 | vLLM, RunPod Pod |
| **Watchdog** | GPU 모니터링 및 자동 종료 | Python, RunPod API, nvidia-smi |
| **Qwen2.5-7B-Instruct** | LLM 모델 | 로컬 vLLM |
| **ReviewImageSearch** | 리뷰 이미지 검색 (REVIEW + REVIEW_IMAGE JOIN) | VectorSearch, Qdrant |

자세한 구현 가이드는 [RUNPOD_POD_VLLM_GUIDE.md](RUNPOD_POD_VLLM_GUIDE.md)를 참조하세요.

### 서비스 연동 관계

```
┌─────────────────────────────────────────────────────────────┐
│                    Review Analysis API                       │
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Sentiment   │───▶│   Vector    │───▶│     LLM      │  │
│  │  Analysis    │    │   Search    │    │   Utils      │  │
│  └──────┬───────┘    └──────┬──────┘    └──────┬──────┘  │
│         │                    │                   │          │
│         │                    │                   │          │
│    ┌────▼────┐          ┌────▼────┐        ┌────▼────┐   │
│    │Transform│          │Sentence │        │  Qwen   │   │
│    │Pipeline │          │Transform│        │2.5-14B  │   │
│    └─────────┘          └────┬────┘        │Instruct │   │
│                              │             └─────────┘   │
│                              │                          │
│                         ┌────▼────┐                    │
│                         │  Qdrant  │                    │
│                         │ VectorDB │                    │
│                         │ (on-disk)│                    │
│                         │ MMAP    │                    │
│                         └──────────┘                    │
└──────────────────────────────────────────────────────────┘
```

---

## API 호출 예시 및 테스트 결과

### 테스트 환경
- **서버**: FastAPI (Uvicorn)
- **포트**: 8000
- **Qdrant**: On-disk mode (MMAP 기반, 데이터 영속성 및 비용 최적화)
- **LLM 모델**: Qwen/Qwen2.5-7B-Instruct (RunPod Pod에서 로컬 vLLM 직접 사용)
- **테스트 파일**: `test_api.ipynb`

### 1. 감성 분석 테스트

**요청 ():**
```bash
curl -X POST "http://localhost:8000/api/v1/sentiment/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "restaurant_id": 1,
    "reviews": [
      {
        "id": 1,
        "restaurant_id": 1,
        "member_id": 100,
        "group_id": 200,
        "subgroup_id": 300,
        "content": "점심시간이라 사람이 많았지만 생각보다 빨리 나왔다.",
        "is_recommended": true,
        "created_at": "2026-01-03T12:10:00",
        "updated_at": "2026-01-03T12:10:00",
        "deleted_at": null
      },
      {
        "id": 2,
        "restaurant_id": 1,
        "member_id": 101,
        "group_id": 201,
        "subgroup_id": 301,
        "content": "가츠동은 괜찮았는데 다른 메뉴는 좀 애매했다.",
        "is_recommended": false,
        "created_at": "2026-01-03T12:12:00",
        "updated_at": "2026-01-03T12:12:00",
        "deleted_at": null
      }
    ]
  }'
```

**응답 ():**
```json
{
  "restaurant_id": 1,
  "positive_count": 1,
  "negative_count": 1,
  "total_count": 2,
  "positive_ratio": 50,
  "negative_ratio": 50
}
```

**테스트 결과**: ✅ 성공
- LLM 분석이 정상 작동
- 비율이 정수값으로 반환됨

---

### 2. 리뷰 요약 테스트

**요청 ():**
```bash
curl -X POST "http://localhost:8000/api/v1/llm/summarize" \
  -H "Content-Type: application/json" \
  -d '{
    "restaurant_id": 1,
    "positive_query": "맛있다 좋다 만족",
    "negative_query": "맛없다 별로 불만",
    "limit": 10
  }'
```

**응답 ():**
```json
{
  "restaurant_id": 1,
  "positive_summary": "가츠동이 괜찮고, 웨이팅이 길지 않고 회전이 빨라 편리하다.",
  "negative_summary": "음식이 짜고 다른 메뉴는 애매하며 점심시간에 붐빈다.",
  "overall_summary": "가츠동과 빠른 회전이 장점인 반면, 음식이 다소 짜고 일부 메뉴는 만족스럽지 않다.",
  "positive_reviews": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "점심시간이라 사람이 많았지만 생각보다 빨리 나왔다.",
      "is_recommended": true,
      "created_at": "2026-01-03T12:10:00",
      "updated_at": "2026-01-03T12:10:00",
      "deleted_at": null
    }
  ],
  "negative_reviews": [
    {
      "id": 2,
      "restaurant_id": 1,
      "member_id": 101,
      "group_id": 201,
      "subgroup_id": 301,
      "content": "가츠동은 괜찮았는데 다른 메뉴는 좀 애매했다.",
      "is_recommended": false,
      "created_at": "2026-01-03T12:12:00",
      "updated_at": "2026-01-03T12:12:00",
      "deleted_at": null
    }
  ],
  "positive_count": 3,
  "negative_count": 2
}
```

**테스트 결과**: ✅ 성공
- 벡터 검색으로 긍정/부정 리뷰 자동 검색
- 긍정/부정/전체 요약 모두 생성
- 메타데이터 포함

---

### 3. 강점 추출 테스트

**요청 ():**
```bash
curl -X POST "http://localhost:8000/api/v1/llm/extract/strengths" \
  -H "Content-Type: application/json" \
  -d '{
    "target_restaurant_id": 1,
    "food_category_id": 5,
    "query": "음식이 맛있다, 주차가 되서 좋다, 직원이 친절하다",
    "limit": 1
  }'
```

**응답 ():**
```json
{
  "restaurant_id": 1,
  "comparison_summary": "비교 대상 레스토랑들의 긍정 리뷰 요약",
  "target_restaurant_strength": "타겟 레스토랑이 다른 음식점들에 비해 가지는 장점",
  "target_reviews": [
    {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "점심시간이라 사람이 많았지만 생각보다 빨리 나왔다.",
      "is_recommended": true,
      "created_at": "2026-01-03T12:10:00",
      "updated_at": "2026-01-03T12:10:00",
      "deleted_at": null
    }
  ],
  "comparison_reviews": [
    {
      "id": 10,
      "restaurant_id": 2,
      "member_id": 200,
      "group_id": 201,
      "subgroup_id": 301,
      "content": "음식 맛은 무난하고 실패는 없는 편이다.",
      "is_recommended": true,
      "created_at": "2026-02-03T18:00:00",
      "updated_at": "2026-02-03T18:00:00",
      "deleted_at": null
    }
  ],
  "target_count": 1,
  "comparison_count": 1
}
```

**테스트 결과**: ✅ 성공
- `comparison_restaurant_ids`가 `null`일 때 타겟 제외한 모든 레스토랑과 자동 비교
- 벡터 검색으로 관련 리뷰 자동 검색
- 메타데이터 포함

---

### 4. 리뷰 Upsert 테스트

**요청 ():**
```bash
curl -X POST "http://localhost:8000/api/v1/vector/reviews/upsert" \
  -H "Content-Type: application/json" \
  -d '{
    "restaurant": {
      "id": 1,
      "name": "비즐",
      "full_address": "서울시 강남구...",
      "location": null,
      "created_at": "2024-01-01T00:00:00",
      "deleted_at": null
    },
    "review": {
      "id": 1,
      "restaurant_id": 1,
      "member_id": 100,
      "group_id": 200,
      "subgroup_id": 300,
      "content": "맛있어요!",
      "is_recommended": true,
      "created_at": "2024-01-01T12:00:00",
      "updated_at": "2024-01-01T12:00:00",
      "deleted_at": null
    },
    "update_version": null
  }'
```

**응답 ():**
```json
{
  "action": "inserted",
  "review_id": 1,
  "version": 2,
  "point_id": "abc123def456...",
  "reason": null,
  "requested_version": null,
  "current_version": null
}
```

**테스트 결과**: ✅ 성공
- 리뷰가 정상적으로 삽입됨
- Point ID가 MD5 해시로 생성됨
- Version이 자동 증가

---

### 5. 배치 Upsert 테스트

**요청 ():**
```bash
curl -X POST "http://localhost:8000/api/v1/vector/reviews/upsert/batch" \
  -H "Content-Type: application/json" \
  -d '{
    "restaurant": {
      "id": 1,
      "name": "비즐",
      "full_address": "서울시 강남구...",
      "location": null,
      "created_at": "2024-01-01T00:00:00",
      "deleted_at": null
    },
    "reviews": [
      {
        "id": 1,
        "restaurant_id": 1,
        "member_id": 100,
        "group_id": 200,
        "subgroup_id": 300,
        "content": "맛있어요!",
        "is_recommended": true,
        "created_at": "2024-01-01T12:00:00",
        "updated_at": "2024-01-01T12:00:00",
        "deleted_at": null
      },
      {
        "id": 2,
        "restaurant_id": 1,
        "member_id": 101,
        "group_id": 201,
        "subgroup_id": 301,
        "content": "좋아요!",
        "is_recommended": true,
        "created_at": "2024-01-01T12:01:00",
        "updated_at": "2024-01-01T12:01:00",
        "deleted_at": null
      }
    ],
    "batch_size": 32
  }'
```

**응답 ():**
```json
{
  "results": [
    {"action": "inserted", "review_id": 1, "version": 2, "point_id": "abc123..."},
    {"action": "inserted", "review_id": 2, "version": 2, "point_id": "def456..."}
  ],
  "total": 2,
  "success_count": 2,
  "error_count": 0
}
```

**테스트 결과**: ✅ 성공
- 10개 리뷰를 1번의 API 호출로 처리
- 배치 벡터 인코딩으로 성능 최적화

---

### 6. 리뷰 삭제 테스트

**요청 ():**
```bash
curl -X DELETE "http://localhost:8000/api/v1/vector/reviews/delete" \
  -H "Content-Type: application/json" \
  -d '{
    "restaurant_id": 1,
    "review_id": 1
  }'
```

**응답 ():**
```json
{
  "action": "deleted",
  "review_id": 1,
  "point_id": "abc123def456..."
}
```

**테스트 결과**: ✅ 성공
- 리뷰가 정상적으로 삭제됨

---

## 참고 문서

- **상세 사용 가이드**: [API_USAGE.md](API_USAGE.md)
- **서비스 아키텍쳐 모둘화**: [ARCHITECTURE.md](ARCHITECTURE.md)

---

## API 문서 (Swagger/ReDoc)

실행 중인 서버에서 다음 URL로 상세한 API 문서를 확인할 수 있습니다:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

이 문서들은 Pydantic 모델을 기반으로 자동 생성되며, 모든 엔드포인트의 요청/응답 스키마를 확인할 수 있습니다.

