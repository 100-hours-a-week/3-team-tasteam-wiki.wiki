# [FE] 환경 변수와 런타임 설정

FE에서 실제로 쓰는 `VITE_*` 설정과 기본값을 정리한다. 코드 기준 파일은 `src/shared/config/env.ts`다.

## 핵심 변수

| 키 | 기본값 또는 예시 | 역할 |
|---|---|---|
| `VITE_APP_ENV` | `local`, `development`, `staging`, `production` | 현재 실행 환경 |
| `VITE_APP_URL` | `http://localhost:3000` | 프론트 앱 주소 |
| `VITE_API_BASE_URL` | `http://localhost:8080` | API 기본 주소 |
| `VITE_SENTRY_DSN` | 빈 값 가능 | Sentry DSN |
| `VITE_SENTRY_ENABLED` | `false` 또는 환경별 설정 | Sentry 활성화 |
| `VITE_FIREBASE_*` | 프로젝트별 값 | Firebase Messaging 구성 |
| `VITE_ACTIVITY_ENABLED` | `true` | user-activity 수집 활성화 |
| `VITE_ACTIVITY_FLUSH_INTERVAL_MS` | `10000` | 이벤트 flush 주기 |
| `VITE_ACTIVITY_MAX_BATCH_SIZE` | `20` | 배치 크기 |
| `VITE_ACTIVITY_MAX_QUEUE_SIZE` | `500` | 로컬 큐 크기 |

## 환경별 메모

- 로컬 예시는 `localhost:3000`, `localhost:8080`
- 원문 환경 변수 문서는 운영 예시를 `tasteam.com`, `api.tasteam.com`으로 적고 있다.
- 위키 Home은 `tasteam.kr`를 쓰고 있어 도메인 정합성 점검이 더 필요하다.

## 코드에서 쓰는 값

- `APP_ENV`
- `APP_URL`
- `API_BASE_URL`
- `SENTRY_DSN`, `SENTRY_ENABLED`
- `FIREBASE_*`
- `ACTIVITY_*`

## 주의

- 브라우저 코드에서 쓰는 값은 `VITE_` 접두사가 있어야 한다.
- 환경 문서보다 `env.ts`와 실제 배포 환경이 최종 기준이다.
