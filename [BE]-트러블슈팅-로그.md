| 항목 | 내용 |
|---|---|
| 문서 제목 | [BE] 트러블슈팅 로그 |
| 문서 목적 | 백엔드 트러블슈팅 문서를 빠르게 찾고 요약 정보를 확인하기 위한 인덱스다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.10 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.5 |

<br>

---

<br>

## 아카이브: 2026.02.15 이전 트러블슈팅

### OAuth2 인증 요청 쿠키 역직렬화 실패

* 해결 일자 : 26.01.22
* 작성자 : devon
* 관련 커밋 : 

#### 문제
`oauth2_auth_request` 쿠키를 Jackson으로 역직렬화할 때  
`Serialization failed` (또는 `Deserialization failed`) 예외가 발생했습니다.

Spring Security의 `OAuth2AuthorizationRequest`는  
Java `Serializable`을 구현한 객체이므로  
**Jackson 대신 Java 직렬화/역직렬화 방식**을 사용해야 합니다.

#### 적용된 변경
`SerializationUtil`에서 Jackson `ObjectMapper`를 제거하고  
`SerializationUtils.serialize()` / `SerializationUtils.deserialize()`  
(Java 직렬화) 방식으로 교체했습니다.

이를 통해 쿠키에 저장된 바이트 배열을 안정적으로 복원할 수 있습니다.

#### 주의
기존 방식(Jackson 직렬화)으로 저장된 쿠키는 더 이상 읽을 수 없습니다.  
→ 브라우저의 `oauth2_auth_request`, `redirect_uri` 쿠키 삭제 후 재시도 필요

---

### BigDecimal 정밀도/스케일 트러블 슈팅

* 해결 일자 : 26.01.22
* 작성자 : jian
* 관련 커밋 : #20

#### 문제

긍정 리뷰 비율과 같은 도메인 값에 double 타입을 사용하면서 precision, scale을 함께 지정해 스키마를 정의하려 했고, 이로 인해
scale has no meaning for SQL floating point types 오류가 발생했습니다.
DOUBLE/FLOAT 계열은 고정 소수점 개념이 없어 scale을 적용할 수 없으며, 값의 허용 범위 또한 DB 차원에서 보장되지 않는 문제가 있었습니다.

#### 적용된 변경

* 비율/점수처럼 **정확한 자릿수와 범위를 가진 값**의 타입을 double → BigDecimal로 변경
* DB 컬럼을 NUMERIC(precision, scale)로 정의해 **도메인 허용 범위**를 스키마에서 강제

#### 주의

* new BigDecimal(double) 생성자는 부동소수점 오차를 그대로 가져오므로 사용 금지
  (BigDecimal.valueOf() 또는 문자열 생성자 사용)
* 값 비교 시 equals()는 scale까지 비교하므로 사용 주의
  (의미적 값 비교는 compareTo() 사용)

---

### PostGIS 확장 + 검색 테이블 세팅

* 해결 일자 : 26.01.22
* 작성자 : devon
* 관련 커밋 : #20

#### 문제
- ERROR: type "geometry" does not exist
- ERROR: relation "restaurant" does not exist

검색 도메인에서는 PostGIS가 활성화된 PostgreSQL과 restaurant, member_serach_history 같은 테이블이 필요하지만, 
Docker Compose로 띄운 postgres:17에는 PostGIS가 기본 포함되어 있지 않고 데이터베이스가 비어 있습니다.

#### 해결 절차
1. 로컬 PostgreSQL 컨테이너에 접속
   ```bash
   docker-compose -f docker-compose.local.yml exec db psql -U tasteam -d tasteam
   ```
2. PostGIS 확장 활성화
   ```sql
   CREATE EXTENSION IF NOT EXISTS postgis;
   ```
3. 테이블 생성
   - `app-api`에서 사용하는 마이그레이션(Flyway/Liquibase 또는 SQL) 명령을 실행하거나, 수동 SQL(DDL)을 먼저 적용해서 `restaurant`, `member_serach_history` 등 테이블을 생성합니다.
   - 예: `./gradlew -p app-api flywayMigrate` (프로젝트에 flyway 설정이 있는 경우)
4. 애플리케이션 재시작

#### 참고
- docker-compose.local.yml의 DB는 외부 포트 5432로 노출되므로, 직접 psql로 접속하거나 DBeaver 등 툴로 접속해도 무방합니다.
- 이 과정을 README.md나 운영 문서에 기록해두면 새로운 개발자가 동일한 문제를 피할 수 있습니다.

---

### Swagger UI 로그인 리다이렉트 트러블 슈팅

* 해결 일자 : 26.01.24
* 작성자 : jian
* 관련 커밋 :

#### 문제

API 서버를 **Docker로 실행**하면
`/swagger-ui/index.html` 접근 시 **즉시 `/login`으로 302 리다이렉트**되며
Swagger UI가 표시되지 않았습니다.
동일한 코드로 **로컬 실행 시에는 정상 동작**했습니다.

#### 분석

* `GET /swagger-ui/index.html` 요청 자체가 302
  * Response Header: `Location: /login`
* Swagger OAuth2 `SecurityScheme` 미설정
* `/swagger-ui/**`, `/v3/api-docs/**` 는 `permitAll` 설정이지만, Docker 환경에서만 리다이렉트가 발생

---

### SQL Init 데이터 유실 트러블 슈팅

* 해결 일자 : 26.01.30
* 작성자 : jian
* 관련 커밋 : 

#### 문제

`spring.sql.init.mode=always` 설정에도 불구하고
`data.sql` / `data-local.sql`에 정의된 초기 데이터가 애플리케이션 재시작 후 DB에 남아있지 않는 문제가 발생했습니다.

Spring Boot 실행 순서:
1. SQL initializer (`data.sql`) 실행
2. Hibernate `ddl-auto=create` 수행

기존 테이블 DROP → 재생성 순으로 새로 삽입한 seed 데이터가 즉시 삭제됩니다.

#### 적용된 변경

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: create
    defer-datasource-initialization: true

  sql:
    init:
      mode: always
```

* `spring.jpa.defer-datasource-initialization: true` 옵션 추가
* Hibernate 스키마 생성 후 `data.sql`이 실행되도록 순서 조정

---

### 개발계 리뷰 AI 분석 미실행

* 해결 일자 : 26.02.11
* 작성자 : devon
* 로그 샘플:
```
{
  "@timestamp": "2026-02-11T02:12:07.429527032Z",
  "message": "AI summarize timeout. requestId=6d52e9ff-8e35-4f94-9d1e-2f3c8f9b75dd, message=I/O error on POST request for \"http://localhost:8001/api/v1/llm/summarize\": finishConnect(..) failed with error(-111): Connection refused: localhost/127.0.0.1:8001",
  "logger_name": "com.tasteam.infra.ai.AiClient",
  "thread_name": "ai-analysis-1",
  "level": "ERROR"
}
{
  "@timestamp": "2026-02-11T02:12:07.430020097Z",
  "message": "Summary/Sentiment AI analysis failed. restaurantId=8010",
  "logger_name": "com.tasteam.domain.restaurant.service.analysis.RestaurantReviewAnalysisService",
  "thread_name": "ai-analysis-1",
  "level": "WARN"
}
```

#### 조치
* AI 서버 의존성 점검: `localhost:8001` 연결 상태 및 종속 서비스 상태 확인
* 요약/감정 분석 실패 경로에 대한 재시도/예외 처리 정책 명확화
* 장애 시 알림 경고 채널에 이벤트 이력을 남기도록 모니터링 룰 보강

---

<br>

## 트러블슈팅 문서 목록

### 메인 섹션 캐시 정교화 및 고도화 Round 3 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-%EC%BA%90%EC%8B%9C-%EC%A0%95%EA%B5%90%ED%99%94-%EB%B0%8F-%EA%B3%A0%EB%8F%84%ED%99%94-Round-3)
- Geo 캐시 키 셀 크기 과대(11km), geo hit 후에도 매 요청 ST_Distance 실행, TTL 5m 동시 만료 문제를 각각 111m 셀 truncation·restaurant-location 좌표 캐시+Haversine·JitterExpiry로 해결한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-14)

### 검색 500 - PostgreSQL NULL 커서 파라미터 타입 추론 실패 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-500-PostgreSQL-NULL-%EC%BB%A4%EC%84%9C-%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0-%ED%83%80%EC%9E%85-%EC%B6%94%EB%A1%A0-%EC%8B%A4%ED%8C%A8)
- `cursor`가 없는 첫 페이지 요청에서 PostgreSQL `42P18`로 500이 발생하던 문제를 native SQL `CAST`로 해결한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-13)

### 메인 API 성능 최적화 로그 Round 2 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-API-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-Round-2)
- 1차 최적화 후에도 home 14.9s / ai-recommend 10.8s 지연 지속. @Transactional + CompletableFuture 조합의 커넥션 낭비, getAiRecommend 동기 실행 누락, group_member 인덱스 미존재, 반경 확장 쿼리 최악 5회를 발견·개선.
- 책임자: Devon.woo(@ImGdevel) (2026-03-14)

### 메인 API 성능 최적화 로그 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-API-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%A1%9C%EA%B7%B8)
- `/api/v1/main/home`, `/api/v1/main/ai-recommend` 경로에서 위치 해석, 리뷰 집계, 섹션 병렬화, 캐시 적용으로 병목을 줄인 내용을 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-09)

### 검색 API 최적화 이슈 정리 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%9D%B4%EC%8A%88-%EC%A0%95%EB%A6%AC)
- Hibernate 6 Spatial 함수 처리와 병렬 트랜잭션 테스트 이슈를 한 문서로 정리한 트러블슈팅 기록.
- 책임자: Devon.woo(@ImGdevel) (2026-03-08)

### Hibernate 6 ST_DWithin 조건식 처리 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Hibernate-6-ST_DWithin-%EC%A1%B0%EA%B1%B4%EC%8B%9D-%EC%B2%98%EB%A6%AC-%EB%AC%B8%EC%A0%9C)
- Hibernate 6 JPQL이 `ST_DWithin(geography(...))` 를 boolean predicate로 인식하지 못하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-08)

### 비동기 테스트 미커밋 데이터 조회 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%B9%84%EB%8F%99%EA%B8%B0-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AF%B8%EC%BB%A4%EB%B0%8B-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A1%B0%ED%9A%8C-%EB%AC%B8%EC%A0%9C)
- `CompletableFuture.supplyAsync` 병렬 실행이 `@Transactional` 테스트의 미커밋 데이터를 읽지 못하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-08)

### 채팅 구독 스레드 OOM 복구 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%B1%84%ED%8C%85-%EA%B5%AC%EB%8F%85-%EC%8A%A4%EB%A0%88%EB%93%9C-OOM-%EB%B3%B5%EA%B5%AC)
- ChatStreamSubscriber 부팅 시 OOM: unable to create native thread 이슈의 원인과 복구 조치를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-08)

### 검색 API 병목 포인트 정리 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EB%B3%91%EB%AA%A9-%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EC%A0%95%EB%A6%AC)
- 검색 API의 본문 쿼리와 검색어 기록 경로에서 병목이 생기는 지점을 빠르게 확인하려는 인덱스 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-08)

### 스테이징 관측 지표 수집 중단 복구 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%8A%A4%ED%85%8C%EC%9D%B4%EC%A7%95-%EA%B4%80%EC%B8%A1-%EC%A7%80%ED%91%9C-%EC%88%98%EC%A7%91-%EC%A4%91%EB%8B%A8-%EB%B3%B5%EA%B5%AC)
- Grafana 대시보드에 주요 패널이 비어 보이던 스테이징 관측 연동 문제를 복구한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-07)

### User Activity Outbox 스키마 불일치 복구 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-User-Activity-Outbox-%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%B3%B5%EA%B5%AC)
- User Activity Dispatch Outbox 스키마 불일치로 메트릭 수집 예외가 반복되던 문제를 복구한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-07)

### Spring 기동 실패 복구 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Spring-%EA%B8%B0%EB%8F%99-%EC%8B%A4%ED%8C%A8-%EB%B3%B5%EA%B5%AC)
- 앱 컨테이너가 빈 충돌과 순환 의존으로 기동 직후 종료되던 문제를 복구한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-07)

### Redis 모니터링 지표 해석 가이드 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Redis-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%A7%80%ED%91%9C-%ED%95%B4%EC%84%9D-%EA%B0%80%EC%9D%B4%EB%93%9C)
- Redis 대시보드 패널별 지표를 어떻게 읽고 어떤 장애 신호로 해석할지 정리한 가이드.
- 책임자: Devon.woo(@ImGdevel) (2026-03-06)

### PR #453 - 좋아요 동시성, 타임스탬프 이슈 처리 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-PR-%23453---%EC%A2%8B%EC%95%84%EC%9A%94-%EB%8F%99%EC%8B%9C%EC%84%B1%2C-%ED%83%80%EC%9E%84%EC%8A%A4%ED%83%AC%ED%94%84-%EC%9D%B4%EC%8A%88-%EC%B2%98%EB%A6%AC)
- 좋아요 동시성 처리와 타임스탬프 정합성 이슈를 함께 정리한 PR 후속 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-03-02)

### 채팅 프로필 이미지/이미지 메시지 URL 만료 이슈 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%B1%84%ED%8C%85-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%A9%94%EC%8B%9C%EC%A7%80-URL-%EB%A7%8C%EB%A3%8C-%EC%9D%B4%EC%8A%88)
- 채팅 화면에서 프로필 이미지와 이미지 메시지 URL이 만료되어 재진입 시 깨지던 문제를 정리한 문서.
- 책임자: Sei.Jang(@Y0unse0) (2026-02-22)

### WebSocket/STOMP 채팅에서 Principal null 이슈 해결 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-WebSocket-STOMP-%EC%B1%84%ED%8C%85%EC%97%90%EC%84%9C-Principal-null-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0)
- WebSocket/STOMP 채팅 연결에서 인증 주체가 전달되지 않아 Principal이 null로 들어오던 문제를 해결한 문서.
- 책임자: Sei.Jang(@Y0unse0) (2026-02-20)

### 이미지 최적화 배치 작업 트러블슈팅 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B0%B0%EC%B9%98-%EC%9E%91%EC%97%85-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
- 기존 이미지를 스캔해 리사이즈와 WebP 변환을 수행하는 배치 작업 중 발생한 이슈를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### 이미지 정리 배치 작업 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%95%EB%A6%AC-%EB%B0%B0%EC%B9%98-%EC%9E%91%EC%97%85)
- 만료되었거나 삭제 대상인 이미지를 S3에서 정리하는 배치 작업의 동작과 주의점을 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### 병렬 테스트에서 Mockito Bean 충돌 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%B3%91%EB%A0%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C-Mockito-Bean-%EC%B6%A9%EB%8F%8C)
- 병렬 테스트 환경에서 공유된 Mockito Bean 스텁이 충돌하며 예외가 발생하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### 검색 쿼리 전략 비교 보고서 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%EC%A0%84%EB%9E%B5%20%EB%B9%84%EA%B5%90%20%EB%B3%B4%EA%B3%A0%EC%84%9C)
- 검색 정확도와 거리 정렬을 함께 맞추기 위한 검색 쿼리 전략을 비교하고 정리한 보고서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인) [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%EC%8B%A4%ED%96%89%EA%B3%84%ED%9A%8D%20%EB%B9%84%EA%B5%90%20%28%EC%84%9C%EB%B8%8C%EC%BF%BC%EB%A6%AC%20vs%20%EC%A1%B0%EC%9D%B8%29)
- 검색 쿼리에서 서브쿼리 방식과 조인 방식의 실행계획 차이를 비교한 기록.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도) [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%201%EB%8B%A8%EA%B3%84-2%EB%8B%A8%EA%B3%84%20%EB%B9%84%EA%B5%90%20%28TRGM%20%2B%20%EC%9C%A0%EC%82%AC%EB%8F%84%29)
- TRGM과 유사도 기반 검색에서 1단계와 2단계 전략의 성능 차이를 비교한 기록.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### SecurityConfig CGLIB + DevTools 클래스로더 충돌 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SecurityConfig-CGLIB-%2B-DevTools-%ED%81%B4%EB%9E%98%EC%8A%A4%EB%A1%9C%EB%8D%94-%EC%B6%A9%EB%8F%8C)
- DevTools 클래스 로더와 SecurityConfig 프록시가 충돌해 애플리케이션이 시작되지 않던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### SearchService - 검색 히스토리 중복 레코드 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SearchService-%E2%80%90-%EA%B2%80%EC%83%89-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EC%A4%91%EB%B3%B5-%EB%A0%88%EC%BD%94%EB%93%9C-%EB%AC%B8%EC%A0%9C)
- 검색 히스토리 upsert 경쟁으로 중복 레코드와 NonUniqueResultException이 발생하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SearchService---%EA%B2%80%EC%83%89-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EB%B0%8F-%EA%B7%B8%EB%A3%B9-%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
- 검색 히스토리 저장과 그룹 검색 쿼리 구현 중 함께 만난 핵심 이슈를 묶어 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### SearchQueryRepositoryTest 쿼리 타입 오류 정리 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20SearchQueryRepositoryTest%20%EC%BF%BC%EB%A6%AC%20%ED%83%80%EC%9E%85%20%EC%98%A4%EB%A5%98%20%EC%A0%95%EB%A6%AC)
- SearchQueryRepositoryTest 작성 중 만난 함수 인자 타입과 쿼리 구성 오류를 정리한 로그.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### S3StorageClient - AWSCredentialsProvider 빈 누락 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-S3StorageClient---AWSCredentialsProvider-%EB%B9%88-%EB%88%84%EB%9D%BD)
- S3StorageClient 생성에 필요한 인증 빈이 없어 애플리케이션 기동이 실패하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### RestaurantQueryRepositoryImpl - Map.of() NullPointerException [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-RestaurantQueryRepositoryImpl---Map.of%28%29-NullPointerException)
- Map.of에 null 값이 들어가면서 NullPointerException이 발생하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### Hibernate SEQUENCE 시퀀스 이름 불일치 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Hibernate-SEQUENCE-%EC%8B%9C%ED%80%80%EC%8A%A4-%EC%9D%B4%EB%A6%84-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%AC%B8%EC%A0%9C)
- Hibernate가 기대하는 시퀀스 이름과 실제 PostgreSQL 시퀀스 이름이 달라 기동이 실패한 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Enum-%EC%88%98%EC%A0%95-%EC%8B%9C-CHECK-%EC%A0%9C%EC%95%BD-%EC%9E%90%EB%8F%99-%EB%B0%98%EC%98%81%EC%9D%B4-%EC%95%88-%EB%90%98%EB%8D%98-%EB%AC%B8%EC%A0%9C)
- enum 값 변경 후 DB CHECK 제약이 자동 반영되지 않아 INSERT와 UPDATE가 실패하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### Controller Docs Interface 구현 시 @Valid 제약 조건 충돌 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Controller-Docs-Interface-%EA%B5%AC%ED%98%84-%EC%8B%9C-%40Valid-%EC%A0%9C%EC%95%BD-%EC%A1%B0%EA%B1%B4-%EC%B6%A9%EB%8F%8C)
- Controller와 Docs interface에 @Valid 제약을 중복 선언해 Bean Validation 충돌이 나던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-15)

### 검색 API 커넥션 풀 고갈 문제 개선 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C-%EA%B0%9C%EC%84%A0)
- 검색 API 호출 시 커넥션 풀 고갈로 429와 504가 발생하던 문제를 분석하고 완화한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-13)

### 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유) [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EA%B3%A0%EA%B0%88-%28REQUIRES_NEW%EB%A1%9C-2%EB%B0%B0-%EC%BB%A4%EB%84%A5%EC%85%98-%EC%A0%90%EC%9C%A0%29)
- REQUIRES_NEW로 요청당 커넥션을 2개씩 점유해 검색 API에서 풀 고갈이 발생하던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-13)

### Testcontainers 테스트 속도 개선 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Testcontainers-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0)
- ServiceIntegrationTest 실행 시 30초 이상 걸리던 Testcontainers 초기화 시간을 줄인 기록.
- 책임자: Devon.woo(@ImGdevel) (2026-02-13)

### Member 프로필 이미지 저장 후 조회 실패 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Member-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%80%EC%9E%A5-%ED%9B%84-%EC%A1%B0%ED%9A%8C-%EC%8B%A4%ED%8C%A8-%EB%AC%B8%EC%A0%9C)
- 프로필 이미지를 저장한 뒤 다시 조회하면 이미지가 보이지 않던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-13)

### JPA Auditing Bean 중복 등록 문제 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-JPA-Auditing-Bean-%EC%A4%91%EB%B3%B5-%EB%93%B1%EB%A1%9D-%EB%AC%B8%EC%A0%9C)
- ServiceIntegrationTest 실행 시 JPA Auditing 관련 빈이 중복 등록되던 문제를 정리한 문서.
- 책임자: Devon.woo(@ImGdevel) (2026-02-13)

### 이미지 업로드 500 에러 및 상세 조회 시 URL Null 반환 이슈 해결 [링크](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-500-%EC%97%90%EB%9F%AC-%EB%B0%8F-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C-%EC%8B%9C-URL-Null-%EB%B0%98%ED%99%98-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0)
- 이미지 업로드 API 연동 중 발생한 DB 제약 조건 오류와 상세 조회 시 URL 누락 문제를 함께 정리한 문서.
- 책임자: Sei.Jang(@Y0unse0) (2026-02-10)

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.5 | 2026.03.16 | Devon.woo - BE | 2026-02-15 이전 기록(트러블 슈팅 기록 페이지) 아카이브 섹션으로 통합 | - |
| v1.4 | 2026.03.14 | Devon.woo - BE | 메인 섹션 캐시 정교화 Round 3 문서 추가 | - |
| v1.3 | 2026.03.14 | Devon.woo - BE | 메인 API 성능 최적화 Round 2 문서 추가 | - |
| v1.2 | 2026.03.14 | Devon.woo - BE | 검색 500 NULL 커서 파라미터 타입 추론 실패 문서 추가 | - |
| v1.1 | 2026.02.10 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
