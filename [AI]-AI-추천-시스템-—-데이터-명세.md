| 항목 | 내용 |
|---|---|
| 문서 제목 | AI 추천 시스템 — 데이터 명세 |
| 문서 목적 | AI 팀이 추천 모델 개발에 필요한 입력 피처, 피드백 신호, 프론트 노출 방식을 파악하기 위한 명세 |
| 작성 | Tasteam BE |
| 작성일 | 2026.02.25 |

---

# AI 추천 시스템 — 데이터 명세

---

## 필요 데이터

---

### User Feature (입력)

사용자 행동 이력을 기반으로 BE가 집계하여 제공하는 피처.

| 피처 | 타입 | 설명 | 예시 | 구현 상태 |
|---|---|---|---|---|
| `user_id` | `Long` \| `String` | 로그인 사용자 PK 또는 익명 코호트 ID | `1024` / `"anon_xK2mQ"` | ✅ 구현 |
| `preferred_categories` | `List<{category, weight}>` | 클릭·찜 기반 선호 카테고리 + 가중치 (합계 1.0) | `[{한식, 0.65}, {분식, 0.20}, {카페, 0.15}]` | ❌ 미구현 |
| `avg_price_tier` | `enum` | 방문·찜 음식점 기준 평균 가격대 | `LOW` / `MID` / `HIGH` / `PREMIUM` | ❌ 미구현 |
| `taste_preferences` | `Map<String, Float>` | 맛 선호 점수 (0.0~1.0) | `{spicy: 0.7, sweet: 0.3, savory: 0.8}` | ❌ 미구현 |
| `visit_time_distribution` | `Map<String, Float>` | 시간대별 방문 비율 (합계 1.0) | `{lunch: 0.60, dinner: 0.25, breakfast: 0.05, afternoon: 0.10}` | ❌ 미구현 |

> `user_id` 자체는 식별 가능하나, 나머지 4개 피처를 산출할 집계 파이프라인이 없음.
> 원시 데이터(`user_activity_event`)는 쌓이고 있으므로 집계 로직 개발 시 소급 적용 가능.

---

### Item Feature (입력)

음식점 메타·리뷰 데이터 기반으로 BE가 가공하여 제공하는 피처.

| 피처 | 타입 | 설명 | 예시 | 구현 상태 |
|---|---|---|---|---|
| `restaurant_id` | `Long` | 음식점 고유 식별자 | `205` | ✅ 구현 |
| `categories` | `List<String>` | 음식점 카테고리 목록 | `["한식", "분식"]` | ✅ 구현 |
| `price_tier` | `enum` | 가격대 | `LOW` / `MID` / `HIGH` / `PREMIUM` | ✅ 구현 |
| `region_gu` | `String` | 행정구 | `"강남구"` | ✅ 구현 |
| `region_dong` | `String` | 행정동 | `"역삼동"` | ✅ 구현 |
| `positive_segments` | `List<String>` | 리뷰에서 집계된 긍정 키워드 | `["혼밥 가능", "주차 편리", "웨이팅 없음"]` | 🔶 유사 구현 |
| `comparison_tags` | `List<{tag, confidence}>` | LLM이 리뷰를 분석해 추출한 비교 태그 | `[{가성비 최고, 0.92}, {직장인 점심, 0.78}]` | 🔶 유사 구현 |

> `positive_segments` → `ai_restaurant_review_analysis.category_summaries` (JSONB) 로 존재. 포맷 변환 필요.
> `comparison_tags` → `ai_restaurant_comparison.comparison_display` (JSONB) 로 존재. 포맷 변환 필요.

---

### Context Feature (입력)

사용자 요청 시점의 환경 정보. 추천 요청 시 실시간으로 함께 전달.

| 피처 | 타입 | 설명 | 예시 | 구현 상태 |
|---|---|---|---|---|
| `day_of_week` | `enum` | 요일 | `MON` / `TUE` / … / `SUN` | ❌ 미구현 |
| `time_slot` | `enum` | 시간대 버킷 | `breakfast` / `lunch` / `afternoon` / `dinner` / `late_night` | ❌ 미구현 |
| `admin_dong` | `String` | 현재 위치 행정동 | `"역삼동"` | ❌ 미구현 |
| `geohash` | `String` | 현재 위치 geohash (레벨 6, 약 1.2km 격자) | `"wydm6v"` | ❌ 미구현 |
| `distance_bucket` | `enum` | 음식점까지 거리 버킷 | `NEAR(<500m)` / `CLOSE(<2km)` / `MID(<5km)` / `FAR(5km+)` | ❌ 미구현 |
| `weather_bucket` | `enum` | 날씨 버킷 | `CLEAR` / `CLOUDY` / `RAIN` / `SNOW` | ❌ 미구현 |
| `dining_type` | `enum` | 혼밥 / 동행 여부 | `SOLO` / `GROUP` | ❌ 미구현 |

> 현재 BE는 `lat` / `lng` 좌표만 수신하여 반경 검색에만 사용 중. 나머지 Context 피처는 모두 미제공.

---

## 암묵적 피드백 신호

추천 결과 노출 이후 수집되는 사용자 행동 신호. 모델 학습 데이터로 활용.

| 신호 | 행동 | 강도 | 구현 상태 |
|---|---|---|---|
| `click` | 음식점 상세 진입 | 약 | ✅ 수집 중 (`ui.restaurant.clicked`) |
| `save` | 찜 | 중 | ✅ 수집 중 (`ui.favorite.updated`) |
| `share` | 공유 | 중 | — |
| `route` | 길찾기 | 강 | — |
| `call` | 전화 | 강 | — |
| `review` | 리뷰 작성 완료 | 최강 | ✅ 수집 중 (`ui.review.submitted`) |

> `share` / `route` / `call` 은 프론트엔드 기능 자체가 미구현. 기능 개발 후 Analytics 이벤트 추가 예정.
> 신호별 가중치(weight) 정의는 BE와 AI 팀 협의 후 확정.

---

## 프론트 노출

현재 구현된 **AI 추천 음식점 섹션** 그대로 사용.

- 위치: 홈 화면 상단 섹션
- 노출 수: 최대 10개 (협의에 따라 조정 가능)
- UI 변경 없음 — 추천 결과만 교체

---

## 기대 출력 (AI → BE)

BE가 모델로부터 받아야 하는 응답 형태.

| 필드 | 타입 | 설명 |
|---|---|---|
| `user_id` | `Long` \| `String` | 추천 대상 사용자 |
| `recommendations` | `List<{restaurant_id, score, rank}>` | 추천 결과 목록 (rank 오름차순) |
| `recommendations[].restaurant_id` | `Long` | 추천 음식점 ID |
| `recommendations[].score` | `Float` | 추천 스코어 (0.0~1.0) |
| `recommendations[].rank` | `Int` | 노출 순위 (1-indexed) |

> 결과 전달 방식(배치 파일 / API / DB 직접 쓰기)은 별도 협의.

---

## 현재 수집 중인 데이터

실제 DB에 저장되고 있는 데이터 목록.

---

### 사용자 행동 이벤트 (`user_activity_event`)

프론트엔드에서 발생하는 사용자 행동을 실시간으로 수집 중.

| 이벤트명 | 수집 내용 | 추천 활용 가능성 |
|---|---|---|
| `ui.restaurant.clicked` | 음식점 클릭 — `restaurantId`, `fromPageKey`, `position` | `click` 피드백 신호 |
| `ui.restaurant.viewed` | 음식점 상세 진입 — `restaurantId`, `fromPageKey` | `click` 피드백 보완 |
| `ui.favorite.updated` | 찜 변경 — `restaurantId`, `selectedTargetCount`, `fromPageKey` | `save` 피드백 신호 |
| `ui.review.submitted` | 리뷰 작성 완료 — `restaurantId`, `groupId`, `subgroupId` | `review` 피드백 신호 |
| `ui.search.executed` | 검색 실행 — `queryLength`, `resultRestaurantCount`, `hasFilter` | 관심 카테고리 추론 |
| `ui.page.viewed` | 페이지 조회 — `pageKey`, `pathTemplate`, `sessionId` | 탐색 패턴 분석 |
| `ui.page.dwelled` | 페이지 체류 — `dwellMs`, `exitType`, `sessionId` | 관심도 측정 |
| `ui.tab.changed` | 탭 전환 — `fromTab`, `toTab` | 사용 패턴 분석 |

공통 저장 컬럼: `member_id` (로그인), `anonymous_id` (비로그인), `session_id`, `occurred_at`, `created_at`

---

### 음식점 AI 분석 결과

BE ↔ AI 서버 간 분석 파이프라인으로 이미 생성된 음식점 단위 데이터.

| 테이블 | 저장 내용 | 추천 활용 가능성 |
|---|---|---|
| `ai_restaurant_review_analysis` | `positive_ratio`, `negative_ratio`, `overall_summary`, `category_summaries` (JSONB) | `positive_segments` 피처 원본 |
| `ai_restaurant_comparison` | `comparison_display` (JSONB 비교 문장), `category_lift` (JSONB) | `comparison_tags` 피처 원본 |
| `restaurant_review_sentiment` | 리뷰 벡터 epoch 기준 감정 비율 (`positive_count`, `negative_count`, `neutral_count`) | 감정 분석 피처 |
| `restaurant_review_summary` | 벡터 epoch 기준 요약 JSON | 리뷰 요약 피처 |
| `restaurant_comparison_analysis` | epoch 무관 비교 분석 JSON | 비교 태그 최신본 |

---

### 음식점 메타 데이터 (`restaurant` 테이블)

| 컬럼 | 내용 | 추천 활용 가능성 |
|---|---|---|
| `location` | PostGIS Point (위경도) | 거리 계산 |
| `vector_epoch` | 벡터 동기화 버전 | AI 분석 최신 여부 판단 |
| `vector_synced_at` | 마지막 벡터 동기화 시각 | AI 분석 최신 여부 판단 |
| 카테고리, 가격대, 주소 | 기본 메타 | Item Feature 직접 활용 |

---

### 현재 AI 추천 캐시 (`ai_restaurant_recommendation`)

| 컬럼 | 내용 |
|---|---|
| `restaurant_id` | 추천된 음식점 |
| `reason` | 추천 이유 텍스트 |
| `cache_key` | 캐시 식별자 (현재 `memberId + query` 형태) |
| `expires_at` | 캐시 만료 시각 (기본 생성 후 1일) |

> 현재 이 테이블은 Vector 검색 기반 추천 캐시로 사용 중. 개인화 모델 도입 시 이 테이블을 교체하거나 확장하는 방향으로 협의 필요.
