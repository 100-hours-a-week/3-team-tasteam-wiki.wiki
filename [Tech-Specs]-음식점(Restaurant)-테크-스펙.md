## 문서 메타 정보

| 항목 | 내용 |
| --- | --- |
| 문서 제목 | 음식점(Restaurant) 도메인 테크 스펙 |
| 문서 목적 | 음식점 도메인의 요구사항·데이터 모델·위치 기반 조회 규약·AI 연계·배치 정책을 정의하여 구현/리뷰/테스트의 기준 문서로 활용한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.16 |
| 최종 수정일 | 2026.01.17 |
| 문서 버전 | **v1.1** |

---

# [1] 배경 (Background)

### [1-1] 프로젝트 목표 (Objective)

### 기능적 목표 (Functional Objectives)

- **사용자 위치 기준 반경 내 음식점 탐색 제공**
    - 사용자의 현재 위치를 기준으로 지정된 반경 내 음식점을 조회한다.
    - 조회 결과는 **거리 오름차순 정렬**을 기본으로 하며, 
    필요 시 음식 카테고리 필터링을 함께 적용할 수 있어야 한다.
- **음식점 상세 화면을 위한 통합 조회 흐름 제공**
    - 음식점 상세 화면에서는 기본 정보, 이미지, 카테고리, 리뷰 요약, AI 분석 결과를
        
        **단일 조회 흐름**으로 제공한다.
        
    - 각 데이터는 조회 시점 기준의 스냅샷으로 결합된다.
- **운영자 입력을 전제로 한 음식점 데이터 관리**
    - 음식점 데이터는 일반 사용자 생성이 아닌, 운영자(내부 사용자)에 의해 관리된다.
    - 단건 등록뿐만 아니라 **엑셀 파일 기반의 대량 등록**을 통해 음식점 정보를 일괄적으로 수집할 수 있어야 한다.
- **주소 기반 음식점 데이터의 좌표 자동 보정**
    - 음식점 데이터 입력 시 좌표(latitude/longitude)는 필수 입력값이 아니다.
    - 주소 정보를 기반으로 외부 지도 API를 활용하여 **좌표를 비동기적으로 조회·보정**한다.
    - 좌표가 정상적으로 확보된 음식점만 위치 기반 조회 대상에 포함된다.
- **음식점 생성 이후 AI 분석 및 추천 파이프라인 연계**
    - 음식점 생성 이후, AI 서버를 통해 음식점 강점 분석을 수행하고 결과를 저장한다.
    - 주기적인 배치 작업을 통해 AI 추천 음식점 데이터를 생성하여
        
        실시간 조회 요청의 계산 부담을 최소화한다.
        

---

### 비기능적 목표 (Non-Functional Objectives)

- **KR-1 (성능)**
    - 위치 기반 음식점 목록 조회 API `GET /api/v1/restaurants`의 p95 응답 시간은
        
        운영 환경 기준 TBD ms 이하를 유지한다.
        
- **KR-2 (안정성)**
    - 음식점 목록 및 상세 조회 API의 5xx 에러 비율을 TBD% 이하로 유지한다.
    - 외부 지도 API, AI 서버 장애가 **핵심 조회 경로에 전파되지 않도록 격리**한다.
- **KR-3 (운영 가시성)**
    - 음식점 조회 API의 4xx 에러 분포(400/403/404)를 지속적으로 관측한다.
    - 좌표 보정 실패, AI 분석 실패 건수는 별도 지표로 수집하여 운영자가 인지 가능하도록 한다.
- **KR-4 (확장성)**
    - 음식점 데이터가 대량으로 증가하더라도 위치 기반 반경 검색은 
    **PostGIS 공간 인덱스를 전제로 선형 확장 가능**하도록 설계한다.
    - 엑셀 기반 대량 입력, 좌표 보정, AI 분석, 추천 배치는 **조회 API와 독립적으로 확장 가능**해야 한다.

> ※ 성능 및 안정성 임계값(TBD)은 운영 환경과 부하 테스트 결과를 기준으로 확정한다.
> 

---

### [1-2] 문제 정의 (Problem)

- **위치 기반 조회 정책의 불명확성**
    - 기준 좌표, 거리 단위, 반경 포함 규칙, 정렬 기준이 명시되지 않으면 
    동일한 요청이라도 구현자·쿼리별로 서로 다른 결과가 반환될 수 있다.
- **운영자 입력 환경에서의 데이터 수집 한계**
    - 음식점 데이터는 초기 단계에서 **수십~수백 건 단위로 일괄 입력**되는 경우가 많다.
    - 단건 API 호출 중심의 입력 방식은 운영 효율이 낮고 오류 가능성이 높다.
- **주소 기반 데이터의 좌표 품질 문제**
    - 운영자가 입력하는 음식점 데이터는 주소 문자열 중심이며, 
    좌표를 수동으로 입력하거나 보정하는 것은 현실적으로 어렵다.
    - 좌표 품질이 보장되지 않으면 반경 검색 결과의 정확성과 일관성이 크게 저하된다.
- **도메인 간 책임 혼재 위험**
    - 좌표 조회, 위치 계산, AI 분석, 추천 로직이 음식점 도메인 내부에 무분별하게 섞일 경우 
    도메인 책임이 흐려지고 변경 비용이 급격히 증가한다.

---

### [1-3] 가설 (Hypothesis)

- 음식점 데이터를 운영자 입력(단건·대량)을 전제로 수집하고,
주소 기반 데이터에 대해 **좌표 보정을 비동기 파이프라인으로 분리**하면
초기 데이터 적재 과정에서의 운영 부담과 좌표 품질 문제를 동시에 해결할 수 있다.
- 위치 기반 조회에 필요한 기준 좌표, 거리 단위, 반경 포함 규칙, 정렬 기준을
**음식점 도메인 차원의 조회 규약으로 명시**하면,
구현자·쿼리·도메인별 해석 차이로 인한 결과 불일치를 방지할 수 있다.
- 음식점 생성 이후의 좌표 보정, AI 분석, 추천 데이터 생성 작업을
**핵심 트랜잭션과 분리된 비동기/배치 처리로 구성**하면,
외부 시스템 장애나 지연이 사용자 핵심 조회 경로에 전파되지 않도록 할 수 있다.
- 음식점 도메인의 책임을 “식별·조회·상태 관리”로 한정하고,
지도 API·AI 분석·추천 알고리즘을 **도메인 외부 책임으로 명확히 분리**하면,
기능 확장 및 정책 변경 시 변경 영향 범위를 국소화할 수 있다.

---

## [2] 목표가 아닌 것 (Non-goals)

- 음식점 사진 업로드/검증(S3, presigned URL)
- 사용자 주도 음식점 생성 및 수정
- 외부 지도 API 연동(카카오/네이버 지도)
- 지도 UI 및 지도 상 상호작용
- 대량 데이터 입력 UI 및 포맷 검증 상세
- AI 분석 및 추천 알고리즘의 내부 로직
- 캐시 전략의 세부 구현

---

## [3] 설계 및 기술 자료 (Architecture and Technical Documentation)

### [3-1] 음식점 도메인 모델 개요

도메인 책임 범위

- 음식점 기본 정보(이름, 위치, 주소)의 식별 및 조회
- 사용자 위치를 기준으로 한 **반경 내 음식점 검색**
- 음식점–음식 카테고리 관계 관리
- 음식점 대표 이미지 및 정렬 순서 관리

조회 특성

- 음식점 도메인은 홈 화면, 검색 결과, 상세 페이지 진입 시 반복 호출되는 **Read-heavy 도메인**이다.
- 조회 API는 쓰기 트랜잭션보다 빈도가 높으며, 조회 성능과 결과 일관성이 핵심 품질 속성이다.

---

### [3-2] 위치 기반 조회 모델

- 좌표계: WGS84 (SRID 4326)
- 기준 좌표: 사용자 현재 위치
- 거리 단위: meter
- 반경 검색 정의
- 거리 계산 책임: DB(PostGIS)

---

### [3-3] 위치 기반 조회 정책

- 최대 반경 제한
    - 최대 반경은 3,000m로 제한한다.
- 음식 카테고리 필터 적용 방식
    - 음식 카테고리 필터는 OR 조건으로 적용한다.
    - 예: ["KOREAN", "JAPANESE"] → 두 카테고리 중 하나라도 포함된 음식점 반환
    - 단일 카테고리 요청 시에도 동일한 로직을 따른다.
    - 존재하지 않는 카테고리 ID 요청 시 INVALID_REQUEST (400) 반환
- 정렬 우선순위
    - 결과는 거리 오름차순으로 정렬하며, 거리가 동일한 경우 음식점 이름 오름차순으로 정렬한다.
- 페이징 기준
    - 페이징은 반경 검색, 필터링, 정렬 결과에 대하여 생성일 기준 cursor 방식으로 수행한다.
- 잘못된 좌표 처리
    - 위도/경도 범위를 벗어나거나 위도/경도 중 하나라도 누락된 요청은 
    INVALID_LOCATION, HTTP 상태 코드 **400 (Bad Request)**로 처리한다.
    - latitude (위도)
        - 범위: **90.0 ≤ latitude ≤ 90.0**
    - longitude (경도)
        - 범위: **180.0 ≤ longitude ≤ 180.0**

---

### [3-3] AI 연계 설계

음식점 강점 AI 분석 

- 트리거 시점
    - **음식점 생성 트랜잭션 커밋 이후**
- 호출 방식
    - **비동기 이벤트 기반 호출**
- 트리거 이벤트
    - `RestaurantCreatedEvent(restaurantId)`
- AI 서버 호출 실패 시
    - 음식점 생성의 성공 여부에 영향을 주지 않음
    - AI 분석은 메세지 큐를 통해 **최대 1회 재시도**

---

### [3-5] AI 추천 음식점 배치 설계

- 실행 주기
    - 기본: **1일 1회**
- 대상 데이터
    - 삭제되지 않은 음식점
- 입력 데이터
    - 음식점 위치
    - 카테고리
    - AI 분석 결과
    - 리뷰 요약 정보
- 배치 실패 시
    - 이전 성공 결과를 유지
- 배치 결과는 create **방식**으로 갱신

---

### [3-6] 데이터베이스 스키마 (ERD)
<img width="711" height="358" alt="스크린샷 2026-01-16 오후 9 44 56" src="https://github.com/user-attachments/assets/1e4fbd03-4eba-48af-a005-4322f4344fb2" />



---

### [3-7] 테이블 정의서

**restaurant**

| **컬럼명** | **데이터 타입** | **NULL 허용** | **Key (PK/FK/-)** | **UNIQUE** | **기본값 / IDENTITY** | **ENUM / 제약 / 비고** |
| --- | --- | --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | Y | IDENTITY |  |
| name | VARCHAR(100) | N | - | N |  | 빈 문자열 불가 |
| full_address | VARCHAR(255) | N | - | N |  |  |
| location | geometry(Point,4326) | N | - | N |  | WGS84 |
| created_at | TIMESTAMP | N | - | N |  |  |
| updated_at | TIMESTAMP | N | - | N |  |  |
| deleted_at | TIMESTAMP | Y | - | N |  | 소프트 삭제 |

**restaurant_image**

| **컬럼명** | **데이터 타입** | **NULL 허용** | **Key (PK/FK/-)** | **UNIQUE** | **기본값 / IDENTITY** | **ENUM / 제약 / 비고** |
| --- | --- | --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | Y | IDENTITY |  |
| restaurant_id | BIGINT | N | FK | N |  | [restaurant.id](http://restaurant.id/) |
| image_url | VARCHAR(500) | N | - | N |  | 빈 문자열 불가 |
| sort_order | INT | N | - | N |  | 양의 정수 |
| created_at | TIMESTAMP | N | - | N |  |  |
| deleted_at | TIMESTAMP | Y | - | N |  |  |

**restaurant_food_category**

| **컬럼명** | **데이터 타입** | **NULL 허용** | **Key (PK/FK/-)** | **UNIQUE** | **기본값 / IDENTITY** | **ENUM / 제약 / 비고** |
| --- | --- | --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | Y | IDENTITY |  |
| restaurant_id | BIGINT | N | FK | N |  | [restaurant.id](http://restaurant.id/) |
| food_category_id | BIGINT | N | FK | N |  | food_category.id |

**food_category**

| **컬럼명** | **데이터 타입** | **NULL 허용** | **Key (PK/FK/-)** | **UNIQUE** | **기본값 / IDENTITY** | **ENUM / 제약 / 비고** |
| --- | --- | --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | Y | IDENTITY | SEQUENCE |
| name | VARCHAR(20) | N | - | N |  | 빈 문자열 불가 |

**restaurant_address**

| **컬럼명** | **데이터 타입** | **NULL 허용** | **Key (PK/FK/-)** | **UNIQUE** | **기본값 / IDENTITY** | **ENUM / 제약 / 비고** |
| --- | --- | --- | --- | --- | --- | --- |
| id | BIGINT | N | PK | Y | IDENTITY |  |
| restaurant_id | BIGINT | N | FK | N |  | restaurant.id |
| sido | VARCHAR(20) | Y | - | N |  | 시/도 |
| sigungu | VARCHAR(30) | Y | - | N |  | 시/군/구 |
| eupmyeondong | VARCHAR(30) | Y | - | N |  | 읍/면/동 |
| postal_code | VARCHAR(16) | Y | - | N |  | 우편번호 |
| created_at | TIMESTAMP | N | - | N |  |  |
| updated_at | TIMESTAMP | N | - | N |  |  |

---

### [3-8] API 명세 (API Specifications)

[3-8-1] 음식점 목록 조회 (GET /restaurants)

- **권한**
    - PUBLIC
- **요청/응답**
    - 요청
        - Query Parameters
            - latitude (number, 필수): 사용자 기준 위도(WGS84)
            - longitude (number, 필수): 사용자 기준 경도(WGS84)
            - cursor (string, 선택): cursor 기반 페이징 토큰
            - size (number, 선택, 기본값 10, 최대 100)
            - category (string, 선택): 음식 카테고리 필터
    - 응답
        - 200 OK
        - 음식점 요약 목록과 page 정보 반환
        - 결과가 없는 경우 빈 배열 반환
- **처리 로직**
    - latitude/longitude 좌표 형식 및 범위를 검증한다.
    - 위치 기반 조회 정책([3-4])에 따라 반경 조건을 적용한다.
    - 거리 → 이름 순으로 정렬한다.
    - cursor 기반 페이징 조건을 적용하여 결과를 조회한다.
    - 조회 결과를 요약 DTO로 변환하여 반환한다.
- **트랜잭션 범위**
    - 없음 (Read-only)
- **동시성/멱등성**
    - Read API로서 멱등
    - 동일 조건 요청은 동일 의미의 결과를 반환한다.
- **에러 코드**
    - INVALID_LOCATION (400)
    - INTERNAL_SERVER_ERROR (500)

---

[3-8-2] 음식점 상세 조회 (GET /restaurants/{restaurantId})

- **권한**
    - USER
- **요청/응답**
    - 요청
        - Path Parameters
            - restaurantId (number, 필수)
    - 응답
        - 200 OK
        - 음식점 기본 정보 + 이미지 + 카테고리 + 리뷰/AI 조회 결과 포함
- **처리 로직**
    - restaurantId 유효성을 검증한다.
    - 음식점 기본 정보를 조회한다.
    - 음식점이 존재하지 않으면 오류를 반환한다.
    - 이미지 및 음식 카테고리 정보를 조회한다.
    - 리뷰 및 AI 분석 결과를 읽기 전용으로 결합한다.
    - 상세 DTO를 구성하여 반환한다.
- **트랜잭션 범위**
    - 없음 (Read-only)
- **동시성/멱등성**
    - Read API로서 멱등
    - 외부 도메인 데이터는 조회 시점 기준 스냅샷이다.
- **에러 코드**
    - UNAUTHORIZED (401)
    - RESTAURANT_NOT_FOUND (404)
    - INTERNAL_SERVER_ERROR (500)

---

[3-8-3] 음식점 리뷰 목록 조회 (GET /restaurants/{restaurantId}/reviews)

- **권한**
    - PUBLIC
- **요청/응답**
    - 요청
        - Path Parameters
            - restaurantId (number, 필수)
        - Query Parameters
            - cursor (string, 선택)
            - size (number, 선택, 기본값 10, 최대 100)
    - 응답
        - 200 OK
        - 리뷰 요약 목록과 page 정보 반환
- **처리 로직**
    - restaurantId 유효성을 검증한다.
    - 음식점 존재 여부를 확인한다.
    - 리뷰 데이터를 페이징 조건에 따라 조회한다.
- **트랜잭션 범위**
    - 없음 (Read-only)
- **동시성/멱등성**
    - Read API로서 멱등
    - 리뷰 생성/삭제와 동시 발생 시 조회 시점 기준 결과를 반환한다.
- **에러 코드**
    - RESTAURANT_NOT_FOUND (404)
    - INTERNAL_SERVER_ERROR (500)

---

[3-8-4] 음식점 생성(내부) (POST /restaurants)

- **권한**
    - USER (내부 운영 사용자)
- **요청/응답**
    - 요청
        - 음식점 주소를 포함한 기본 정보
        - 음식 카테고리 ID 목록
        - 이미지 ID 목록
        - 영업 시간 정보
    - 응답
        - 200 OK
        - 생성된 음식점 ID 반환
- **처리 로직**
    - 요청 Body 필수 필드를 검증한다.
    - 위치 좌표 유효성을 검증한다.
    - 음식점 엔티티를 생성한다.
    - 음식 카테고리 및 이미지 연관 정보를 저장한다.
- **트랜잭션 범위**
    - 단일 트랜잭션
    - 음식점 및 연관 데이터 생성은 원자적으로 처리된다.
- **동시성/멱등성**
    - 멱등하지 않음
    - 동일 요청 반복 시 중복 음식점이 생성될 수 있다.
- **에러 코드**
    - INVALID_REQUEST (400)
    - INVALID_LOCATION (400)
    - UNAUTHORIZED (401)
    - FORBIDDEN (403)
    - INTERNAL_SERVER_ERROR (500)

---

[3-8-5] 음식점 수정(내부) (PATCH /restaurants/{restaurantId})

- **권한**
    - USER (내부 운영 사용자)
- **요청/응답**
    - 요청
        - Path Parameters
            - restaurantId (number, 필수)
        - 수정할 음식점 정보(부분 수정 허용)
    - 응답
        - 200 OK
        - 음식점 ID 및 수정 시각 반환
- **처리 로직**
    - restaurantId 유효성을 검증한다.
    - 음식점 존재 여부를 확인한다.
    - 요청 내용을 검증한 뒤 음식점 정보를 갱신한다.
- **트랜잭션 범위**
    - 단일 트랜잭션
- **동시성/멱등성**
    - 멱등하지 않음
    - 동일 요청이라도 수정 시각은 갱신된다.
- **에러 코드**
    - INVALID_REQUEST (400)
    - INVALID_LOCATION (400)
    - UNAUTHORIZED (401)
    - FORBIDDEN (403)
    - RESTAURANT_NOT_FOUND (404)
    - INTERNAL_SERVER_ERROR (500)

---

[3-8-6] 음식점 삭제(내부) (DELETE /restaurants/{restaurantId})

- **권한**
    - USER (내부 운영 사용자)
- **요청/응답**
    - 요청
        - Path Parameters
            - restaurantId (number, 필수)
    - 응답
        - 204 No Content
- **처리 로직**
    - restaurantId 유효성을 검증한다.
    - 음식점 존재 여부를 확인한다.
    - 음식점을 소프트 삭제 처리한다.
- **트랜잭션 범위**
    - 단일 트랜잭션
- **동시성/멱등성**
    - 멱등
    - 이미 삭제된 음식점에 대한 재요청도 동일하게 처리된다.
- **에러 코드**
    - UNAUTHORIZED (401)
    - FORBIDDEN (403)
    - RESTAURANT_NOT_FOUND (404)
    - INTERNAL_SERVER_ERROR (500)

---

### [3-9] 도메인 에러 코드

| **code** | **status** | **의미(요약)** | **retryable** | **비고** |
| --- | --- | --- | --- | --- |
| `INVALID_LOCATION` | 400 | 유효하지 않은 위경도 좌표 | no | `INVALID_RANGE`, `INVALID_VALUE` 로 대체 가능한지 논의 필요 |
| `FORBIDDEN` | 403 | 권한 없음(예: ADMIN 전용) | no | 공통 |
| `RESTAURANT_NOT_FOUND` | 404 | 존재하지 않는 음식점 | no |  |

---

### [3-10] 기술 스택 (Technology Stack)

- Backend: Spring Boot 3, JPA, QueryDSL
- Database: PostgreSQL + PostGIS
- Cache: Redis
- Infra: AWS

---

## [4] 이외 고려사항들 (Other Considerations)

### [4-1] 고려사항 체크리스트

- N+1 방지
- Soft delete 데이터 증가 영향
- 음식점 데이터 증가 영향

---

### [4-2] 리스크 및 대응

| 리스크 | 대응 |
| --- | --- |
| AI 서버 지연/장애 | 비동기 처리 및 실패 격리 |
| 위치 쿼리 성능 저하 | PostGIS 인덱스 및 반경 제한 |

---

## [5] 테스트 (Testing)

- 반경 경계값 테스트
- 좌표 null/이상값
- 페이징 일관성

---

## [6] 함께 논의하고 싶은 내용 (Open Questions)

- 캐시 적용 가능 지점

---

## [7] 용어 정의 (Glossary)

- 음식점 강점 분석: AI 서버가 해당 음식점이 다른 음식점과 차별화되는 특징을 분석하는 것을 의미한다.

---

## **[8] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
| --- | --- | --- | --- | --- |
| v1.0 | 2026.01.16 | Backend Team | 최초 작성 |  |
| **v1.1** | 2026.01.17 | Backend Team | 카테고리 정책, AI 연계, 배치 정책 추가 |  |