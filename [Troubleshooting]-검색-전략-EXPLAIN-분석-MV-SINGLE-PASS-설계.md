| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계 |
| 문서 식별자 | - |
| 문서 목적 | 검색 전략 후보 중 `MV_SINGLE_PASS` 전략의 EXPLAIN 성능 특성과 도입 조건을 정리한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계

## 1. 배경

동시 부하 환경에서 검색 쿼리 지연과 CPU 사용량이 증가하면서
기존 전략(`ONE_STEP`, `TWO_STEP`, `JOIN_AGGREGATE`, `HYBRID_SPLIT_CANDIDATES` 등)의 실제 실행 계획을 비교했다.

`restaurant_search_mv` 기반 `MV_SINGLE_PASS`를 대상으로 JIT/스캔/조인 비용을 측정해 설계 결론을 정리했다.

## 2. 테스트 조건

- DB: `tasteam-db-loadtest`, 데이터: `restaurant_search_mv` 기준 10,000건
- 키워드:
  - `강남`(위치 포함)
  - `치킨`(위치 없음)
- 위치: `lat=33.153`, `lng=126.037`, `radius=3000`
- 주요 GUC:
  - `work_mem = '64MB'`
  - `jit = on`, `jit_above_cost = 0`, `jit_inline_above_cost = 0`, `jit_optimize_above_cost = 0`
  - `track_io_timing = on`, `effective_cache_size = '4GB'`, `random_page_cost = 1.0`
  - `max_parallel_workers_per_gather = 4`

## 3. 핵심 결과 요약

| 전략 | 키워드 | location | Execution Time | JIT Functions | Seq Scan | 비고 |
|---|---|---|---:|---:|---|---|
| S4 HYBRID_SPLIT_CANDIDATES | 강남 | ON | 2384ms | 81 | ✅ | 4 CTE UNION + dedup |
| S5 READ_MODEL_TWO_STEP | 강남 | ON | 2302ms | 60 | ✅ | MV 활용하나 구조 중복 비용 존재 |
| S3 GEO_FIRST_HYBRID | 치킨 | ON | 1807ms | 46 | ❌ | geo 제한 적으면 상대적으로 유리 |
| S6 MV_SINGLE_PASS | 강남 | ON | 1402ms | 12 | ❌ | GIS 단일 패스 + 선계산 score |
| S6 MV_SINGLE_PASS | 치킨 | OFF | 1379ms | 8 | ✅(OR 조건 유발) | seqscan=off 시 bitmap으로 변경 |

## 4. MV_SINGLE_PASS 핵심 관찰 포인트

### 개선 요소

- 단일 CTE(`candidates`) 구조로 UNION/dedup 단계 축소
- `category_names @> ARRAY[...]`로 correlated subquery 제거
- 후보 집합 내 score 선계산으로 재계산 중복 축소
- 위치 기반에서는 `restaurant_search_mv` GIS Index를 통한 후보 제한이 유리

### 한계

- 위치가 없을 때는 OR 조건으로 인해 seq scan이 그대로 발생할 수 있다.
- 반경이 매우 넓으면 GIS 기반 후보가 커져 후보 제한 효과가 감소할 수 있다.

## 5. 권장 적용 기준

1. 위치 기반 검색이 기본 시나리오라면 `MV_SINGLE_PASS` 우선 적용
2. 위치 없는 전체 검색은 `READ_MODEL_TWO_STEP` 또는 기존 `TWO_STEP`와 성격 비교 후 유지
3. `MV_SINGLE_PASS`는 REFRESH 전략과 100K+ 데이터에서 재검증 필요

## 6. 적용 파일

- `3-team-Tasteam-be/app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
- `3-team-Tasteam-cloud/loadtest/suites/search-stress/explain-search-plan.sh`
- 관련 성능 지표 결과 로그(실행일 기준 저장본):  
  `3-team-Tasteam-cloud/loadtest/results/search-explain/search-explain-20260310-111852.log`

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 7. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.10 | Devon.woo - BE | 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계 문서 최초 등록 | - |
