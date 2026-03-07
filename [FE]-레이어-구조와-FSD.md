# [FE] 레이어 구조와 FSD

현재 FE는 FSD를 기준으로 레이어를 나눈다. 다만 처음부터 과하게 잘게 쪼개기보다 `pages` 중심으로 출발했고, 규모가 커지면서 `features`, `entities`, `widgets`, `shared`를 채운 상태다.

## 현재 레이어

| 레이어 | 역할 | 대표 폴더 |
|---|---|---|
| `app` | 앱 시작, Provider, 라우터, PWA | `bootstrap`, `providers`, `router`, `pwa` |
| `pages` | 라우트 엔트리 | `home`, `search`, `restaurant-detail`, `write-review`, `notifications` |
| `widgets` | 페이지를 구성하는 중대형 블록 | `app-shell`, `bottom-tab-bar`, `hero-recommendation`, `location-header` |
| `features` | 사용자 액션 단위 기능 | `auth`, `groups`, `subgroups`, `search`, `upload` |
| `entities` | 도메인 API, 모델, UI | `auth`, `member`, `group`, `restaurant`, `review`, `notification`, `chat`, `user-activity` |
| `shared` | 전역 공통 리소스 | `api`, `config`, `lib`, `styles`, `types`, `ui` |

## 레이어별 메모

### app

- `main.tsx`와 `App.tsx`가 진입점이다.
- `AppProviders.tsx`에서 Query, Auth, FCM, Location, user-activity를 묶는다.
- `pwa`에는 SW와 업데이트 토스트 로직이 있다.

### pages

- 라우팅 단위 파일이다.
- 화면 비즈니스 로직은 여기서 시작하지만 도메인 처리 자체는 `entities`, `features`로 내려간다.
- `home`, `search`, `group-detail`, `restaurant-detail`, `write-review`, `today-lunch`, `notifications`가 실제 사용자 흐름 중심이다.

### widgets

- 페이지 중간을 채우는 큰 UI 블록이다.
- `app-shell`, `bottom-tab-bar`, `pull-to-refresh`, `hero-recommendation` 같은 재사용 블록이 여기 있다.
- 화면 배치와 공통 섹션을 담당하지만, 도메인 규칙은 여기서 끝내지 않는다.

### features

- 사용자의 액션을 하나의 흐름으로 묶는 레이어다.
- `RequireAuth`, 소셜 로그인 버튼, 그룹 참여 폼, 업로드 훅 같은 조합 로직이 여기에 있다.
- 재사용 범위는 `pages`보다 넓고 `shared`보다는 좁다.

### entities

- 도메인 API, DTO, 상태 훅, 전용 UI를 모은다.
- 바깥 레이어는 `@/entities/<slice>` 퍼블릭 API로만 접근하는 것이 원칙이다.
- 현재 FE는 인증, 알림, 위치, 멤버-그룹, 업로드, user-activity 같은 도메인 상태를 이미 엔티티 레이어로 끌어올린 상태다.

### shared

- `shared/api/http.ts`는 공통 HTTP 진입점이다.
- `shared/ui`는 shadcn 기반 공용 UI 세트다.
- `shared/lib`에는 인증 토큰, 로거, 포맷터, 위치 권한 같은 범용 유틸이 모여 있다.
- `shared/config/env.ts`는 `VITE_*` 설정을 한곳에서 감싼다.

## 처음 구조와의 차이

원문에는 `components`, `services`, `lib` 위주의 단순 구조 제안이 남아 있다. 현재 코드는 그 단계를 지나 FSD 기준으로 정리된 상태다.

- `components` 성격은 `shared/ui`, `widgets`로 나뉘었다.
- `services` 성격은 `shared/api`와 `entities/*/api`로 내려갔다.
- 화면별 로직은 `pages`에 남기되, 도메인 판단은 `entities`와 `features`로 분리했다.

## 읽는 순서

1. [Frontend-Wiki](Frontend-Wiki)
2. [[FE]-개발-규칙과-데이터-로딩-정책]([FE]-개발-규칙과-데이터-로딩-정책)
3. [[FE]-디자인-시스템-운영-가이드]([FE]-디자인-시스템-운영-가이드)
