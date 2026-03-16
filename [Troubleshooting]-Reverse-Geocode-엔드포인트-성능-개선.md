| 항목 | 내용 |
|---|---|
| 문서 제목 | Reverse Geocode 엔드포인트 성능 개선 — Caffeine 캐시 + Virtual Thread |
| 문서 식별자 | - |
| 문서 목적 | `GET /api/v1/geocode/reverse`에서 발생한 중복 외부 호출과 스레드 점유 문제 대응 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.09 |
| 최종 수정일 | 2026.03.09 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Reverse Geocode 엔드포인트 성능 개선 — Caffeine 캐시 + Virtual Thread

## 1. 문제

- 동일 좌표 반복 요청에도 `Nominatim` 외부 호출이 매번 발생했다.
- `RestClient` 동기 호출 대기 동안 Tomcat 스레드가 블로킹되어 처리량이 떨어졌다.
- 클라이언트가 전달하는 좌표가 소수점 3자리 수준으로 반복되는 구간이 많았다.

## 2. 원인

1. 캐시 부재
   - 동일 좌표 재호출 시 `reverse geocode` 결과를 재사용하지 못해 중복 호출이 반복됐다.
2. 스레드 점유 구조
   - 동기 HTTP 호출이 반환될 때까지 스레드가 점유되어 있었다.
3. 캐시 키 부정합 가능성
   - `double` 부동소수점 값은 미세한 차이가 생겨 논리적으로 같은 좌표라도 다른 키로 조회될 수 있다.

## 3. 조치

### 3.1 `@Cacheable` 적용

`GeocodeService.reverseGeocode()`에 Caffeine 캐시를 적용하고 캐시 키를 문자열 포맷으로 고정했다.

```java
@Cacheable(cacheNames = "reverse-geocode", key = "T(String).format('%.3f_%.3f', #lat, #lon)")
public ReverseGeocodeResponse reverseGeocode(double lat, double lon) { ... }
```

### 3.2 `reverse-geocode` TTL 추가

`application.yml`에서 기존 local cache 구조를 그대로 재활용해 reverse-geocode TTL을 추가했다.

```yaml
tasteam:
  local-cache:
    ttl:
      presigned-url:
        ttl: ${LOCAL_CACHE_PRESIGNED_URL_TTL:240s}
      reverse-geocode:
        ttl: ${LOCAL_CACHE_REVERSE_GEOCODE_TTL:24h}
```

### 3.3 Virtual Thread 활성화

Spring Boot 3.2+ 설정만으로 Tomcat 처리 스레드를 가상 스레드로 전환했다.

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

## 4. 결과

| 항목 | 개선 전 | 개선 후 |
|---|---|---|
| 동일 좌표 Nominatim 호출 | 매 요청마다 1회 | 최초 1회 후 24h 캐시 |
| Nominatim 대기 중 요청 처리 | 블로킹 스레드 유지 | Virtual Thread로 carrier thread 반납 |
| 외부 호출 인프라 변경 | 필요 | 없음(Caffeine 재사용) |

## 5. 한계

- Caffeine은 프로세스 로컬 캐시라 인스턴스 수가 늘면 각 인스턴스별로 워밍업이 필요하다.
- 캐시 갱신 주기 전에 주소 변경이 반영되지 않을 수 있다. 실제 주소 성격상 24h TTL로 수용 가능했다.
- `spring.threads.virtual.enabled`는 서버 전체 설정이므로, Virtual Thread와의 호환성을 확인했다.

## 6. 적용 파일

- `app-api/src/main/java/com/tasteam/domain/location/service/GeocodeService.java`
- `app-api/src/main/resources/application.yml`

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 7. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.09 | Devon.woo - BE | Reverse Geocode 성능 개선 트러블슈팅 문서 최초 등록 | - |
