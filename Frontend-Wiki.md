# 프로젝트 이름 Frontend Wiki

<br />

# Frontend Wiki

### [서비스 바로가기](https://tasteam.kr)
### [Frontend Repository](https://github.com/100-hours-a-week/3-team-Tasteam-fe)

팀/조직 단위 식사 의사결정을 지원하는 모바일 중심 PWA 프론트엔드. <br />
이 문서는 2026-03-06 기준 FE 코드 구조를 우선 반영한다.

<br />

## 목차

- [문서 맵](#문서-맵)
- [현재 구조](#현재-구조)
- [구축 방식](#구축-방식)
- [운영/품질](#운영품질)
- [문서 작성 기준과 사용한 스킬](#문서-작성-기준과-사용한-스킬)
- [트러블슈팅](#트러블슈팅)
- [정합성 메모](#정합성-메모)

<br />

## 문서 맵

### FE 레포 내부 문서

- [docs/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/README.md): FE 문서 입구를 잡을 때.
- [docs/QUICK-START.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/QUICK-START.md): 새로 합류했을 때 먼저 볼 순서를 잡을 때.
- [docs/기술-선정/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/기술-선정/README.md): 기술 스택과 선정 배경을 확인할 때.
- [docs/디렉토리-구조/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/디렉토리-구조/README.md): FSD 레이어와 폴더 책임을 다시 볼 때.
- [docs/개발-규칙/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/개발-규칙/README.md): 파일 위치 규칙과 FSD 경계를 확인할 때.
- [docs/디자인-시스템/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/디자인-시스템/README.md): `shared/ui` 운영 기준과 디자인 토큰 방향을 볼 때.
- [docs/PWA/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/PWA/README.md): SW, 캐시, 업데이트 정책을 다시 맞출 때.
- [docs/환경-변수/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/환경-변수/README.md): 환경 변수와 도메인 기준을 볼 때.
- [docs/spec/tech/user-activity/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/spec/tech/user-activity/README.md): FE 이벤트 수집 구조와 전송 정책을 볼 때.
- [docs/트러블-슈팅/layout-shift.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/트러블-슈팅/layout-shift.md): CLS 원인과 화면 예약 공간 정책을 다시 볼 때.
- [docs/트러블-슈팅/csr-caching-problem.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/트러블-슈팅/csr-caching-problem.md): 배포 후 갱신이 안 붙는 문제를 추적할 때.

### 기존 FE 위키 문서

- [Service Worker 기반 이미지 캐싱 프록시 전략](%5BFE%5D-Service-Worker-기반-이미지-캐싱-프록시-전략): 이미지 캐시 정책이나 프록시 설계를 다시 볼 때.
- [성능 최적화 전략](%5BFE%5D---성능-최적화-전략): 번들, 폰트, 이미지, 쿼리 최적화 우선순위를 잡을 때.
- [BE-FE 이미지 랜더링 작업 개선 사항](%5BBE-FE%5D-이미지-랜더링-작업-개선-사항): API 응답과 렌더링 경계 이슈를 같이 볼 때.

<br />

## 현재 구조

| 항목 | 현재 기준 |
|---|---|
| 스택 | React 19, TypeScript 5.9, Vite 7, Tailwind CSS 3.4, Emotion 11, TanStack Query 5, Firebase Messaging, Sentry, `vite-plugin-pwa` |
| 구조 스타일 | FSD 기반. `app`에서 시작하고 `pages`, `widgets`, `features`, `entities`, `shared`로 책임을 나눈다. |
| 스타일링 | Tailwind, CSS Modules, shadcn 기반 `shared/ui`, 일부 Emotion 조합 |
| 데이터 접근 | `shared/api/http.ts` + React Query + 엔티티별 API 모듈 |
| 관측 | Sentry, Web Vitals, `entities/user-activity` |

### 레이어

| 레이어 | 역할 | 대표 예시 |
|---|---|---|
| `app` | 부트스트랩, Provider, 라우터, PWA | `bootstrap`, `providers`, `router`, `pwa` |
| `pages` | 라우트 엔트리 | `home`, `search`, `restaurant-detail`, `write-review`, `notifications`, `today-lunch` |
| `widgets` | 페이지 블록 조합 | `app-shell`, `bottom-tab-bar`, `hero-recommendation`, `pull-to-refresh`, `location-header` |
| `features` | 사용자 액션 단위 묶음 | `auth`, `groups`, `subgroups`, `search`, `upload` |
| `entities` | 도메인 단위 API, 모델, UI | `auth`, `member`, `group`, `subgroup`, `restaurant`, `review`, `notification`, `chat`, `user-activity` |
| `shared` | 전역 공용 리소스 | `api`, `config`, `lib`, `styles`, `types`, `ui` |

### 아키텍처 개요

```mermaid
flowchart LR
  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

  M["main.tsx"] --> R["BrowserRouter"]
  R --> P["AppProviders"]
  P --> AR["AppRouter"]
  AR --> PG["pages"]
  PG --> WG["widgets"]
  WG --> FT["features"]
  FT --> EN["entities"]
  FT --> SH["shared"]
  EN --> SH
  SH --> HTTP["shared/api/http.ts"]
  HTTP --> BE["Backend API"]
  P --> FCM["Firebase Messaging"]
  M --> OBS["Sentry <br /> Web Vitals"]
  FT --> ACT["user-activity"]
  ACT --> BE
  N["FSD 의존 방향은 상위 레이어에서 하위 레이어로만 내려간다."]:::note
  N --> PG

  class M,R,P,AR,PG,WG,FT,EN,SH,HTTP,ACT primary
  class BE,FCM,OBS accent
```

<br />

## 구축 방식

### 앱 부트스트랩

기준 파일: [main.tsx](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/main.tsx), [App.tsx](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/App.tsx), [AppProviders.tsx](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/app/providers/AppProviders.tsx)

- `main.tsx`에서 `initSentry()`와 `reportWebVitals()`를 시작한 뒤 `BrowserRouter`, `AppProviders`, `ErrorBoundary`로 루트를 감싼다.
- `App.tsx`는 `useBootstrap()`이 끝날 때까지 `SplashPage`를 먼저 보여준다.
- 전역 Provider 체인은 `QueryClientProvider -> AuthProvider -> UserActivityProvider -> FcmProvider -> MemberGroupsProvider -> LocationProvider` 순서다.
- 런타임 에러가 터지면 `ErrorBoundary`가 `ErrorPage` fallback으로 넘긴다.

### 인증/세션 처리

기준 파일: [http.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/shared/api/http.ts), [shared/api/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/shared/api/README.md)

- access token은 `shared/lib/authToken.ts` 인메모리 저장을 쓴다.
- refresh token은 httpOnly cookie로 관리하고 프론트에서 직접 읽지 않는다.
- `axios` 요청 인터셉터가 public 엔드포인트를 제외하고 `Authorization` 헤더를 붙인다.
- 401이 오면 refresh를 1회만 재시도하고, 동시 요청은 `refreshPromise`로 합친다.
- 로그인 복귀 경로는 `sessionStorage`에 남기고, 세션이 끊기면 `LoginRequiredModal`로 다시 로그인 흐름을 태운다.

### 서버 상태와 클라이언트 상태

기준 파일: [queryClient.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/app/providers/queryClient.ts)

- 현재 FE는 React Query 도입 검토 단계가 아니라 이미 실제 적용 단계다.
- 기본 쿼리 정책은 `staleTime`, `gcTime`, `retry`, `refetchOnWindowFocus`를 `QueryClient`에서 공통으로 묶는다.
- `GroupDetailPage`, `RestaurantDetailPage`, `WriteReviewPage`, `FavoritesPage`, `ProfilePage` 같은 화면이 이미 `useQuery`, `useMutation`, `useQueryClient`를 사용한다.
- `docs/상태-관리/README.md`는 도입 가이드 성격이 남아 있고, 실제 구현은 그 문서보다 앞서 있다.

### PWA / 알림 / 캐시

기준 파일: [vite.config.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/vite.config.ts), [sw.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/app/pwa/sw.ts), [usePwaUpdatePrompt.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/app/pwa/usePwaUpdatePrompt.ts)

- `vite-plugin-pwa`를 `injectManifest` 전략으로 붙이고 SW 소스는 `src/app/pwa/sw.ts`를 쓴다.
- SW는 `skipWaiting`, `clientsClaim`, precache, navigation fallback을 같이 처리하는 단일 구조다.
- 이미지 요청은 `CacheFirst`를 쓰되 프로필 이미지 패턴은 캐시 대상에서 뺀다.
- Firebase 백그라운드 알림은 SW에서 받아 브라우저 알림을 띄우고, 열려 있는 탭에는 `notifications:refresh` 메시지를 보낸다.
- 새 버전 토스트는 `staging`, `production`에서만 켜고, 사용자가 승인하면 SW를 갱신한 뒤 페이지를 다시 연다.

### 관측/분석

기준 파일: [sentry.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/shared/lib/sentry.ts), [webVitals.ts](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/src/shared/lib/webVitals.ts), [docs/spec/tech/user-activity/README.md](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/spec/tech/user-activity/README.md)

- Sentry는 DSN과 플래그가 있을 때만 동적으로 로드한다.
- Web Vitals는 `onCLS`, `onINP`, `onLCP`, `onFCP`, `onTTFB`를 받아 Sentry event로 넘긴다.
- `entities/user-activity`는 page view, dwell, 주요 액션 이벤트를 큐잉하고 배치 전송한다.
- 지금 FE는 화면만 그리는 계층이 아니라 운영 관측 이벤트를 같이 만드는 클라이언트다.

### 런타임 흐름

```mermaid
sequenceDiagram
  participant B as Browser
  participant M as "main.tsx"
  participant AP as AppProviders
  participant AU as AuthProvider
  participant QC as QueryClient
  participant SW as "Service Worker"
  participant BE as "Backend API"
  participant FB as Firebase

  B->>M: 앱 로드
  M->>SW: 앱 셸 등록
  M->>AP: BrowserRouter와 함께 루트 렌더
  AP->>AU: 인증 Provider 마운트
  AU->>BE: 토큰 복원 시도
  BE-->>AU: accessToken 또는 미인증 상태
  AP->>QC: 공통 Query 정책 주입
  QC->>BE: 화면 데이터 조회
  AP-->>B: 라우트 렌더
  AP->>BE: user-activity 이벤트 배치 전송
  SW->>FB: 백그라운드 메시지 수신
  SW-->>B: 알림 표시 또는 업데이트 신호 전달
```

<br />

## 운영/품질

| 항목 | 실제 역할 | 언제 보는지 |
|---|---|---|
| `npm run dev` | Vite 개발 서버 실행 | 로컬 화면 개발 |
| `npm run build` | `tsc -b`와 Vite build를 같이 실행 | 배포 전 빌드 확인 |
| `npm run lint` | ESLint 검사 | 규칙 위반이나 누락 확인 |
| `npm run format` | Prettier 일괄 정리 | 스타일 정리나 문서 정리 |
| `npm run check:fsd` | 레이어 역의존과 deep import 위반 검사 | 구조 변경 후 |
| Husky + lint-staged | staged 파일에 ESLint, Prettier 자동 적용 | 커밋 직전 |
| `ErrorBoundary` | 런타임 예외 fallback 제공 | 사용자 에러 노출 최소화 |
| Sentry / Web Vitals | 클라이언트 오류와 성능 지표 수집 | 운영 중 문제 추적 |

<br />

## 문서 작성 기준과 사용한 스킬

- `wiki-write`: 위키 루트 문서 기준으로 정리하고, 허브 역할이 먼저 보이게 구성했다.
- `wiki-doc-humanize`: 설명문보다 다시 볼 위치와 판단 포인트가 먼저 보이게 문장을 짧게 정리했다.
- `module-tech-doc`: 실제 코드 기준으로 구조, 런타임 흐름, 관측 경로를 묶어 적었다.

### 이번 문서에서 지킨 기준

- 템플릿 빈칸 채우기 방식 대신 FE 허브 문서로 재구성
- 과장형 표현, 강의형 문장 제거
- 백틱은 명령, 경로, 설정키에만 사용
- Mermaid는 2개만 사용
- 줄바꿈은 `<br />`만 사용
- 충돌 가능성이 있는 내용은 문서보다 코드 기준을 우선

<br />

## 트러블슈팅

- [CSR 캐싱 문제 진단 및 해결](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/트러블-슈팅/csr-caching-problem.md): 배포 후 최신 화면이 안 붙을 때 먼저 본다. SW 설정과 서버 캐시 헤더를 같이 확인해야 한다.
- [Layout Shift 문제와 해결 방법](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/develop/docs/트러블-슈팅/layout-shift.md): CLS가 튀거나 화면이 밀릴 때 본다. 이미지 크기, 스켈레톤, 비동기 섹션 높이부터 다시 잡는다.
- [Service Worker 기반 이미지 캐싱 프록시 전략](%5BFE%5D-Service-Worker-기반-이미지-캐싱-프록시-전략): 이미지 캐시를 단순 재사용이 아니라 프록시 설계까지 포함해 검토할 때 본다.
- [성능 최적화 전략](%5BFE%5D---성능-최적화-전략): 초기 번들, 폰트, 이미지, React Query 체감 성능을 묶어서 개선 순서를 잡을 때 본다.

<br />

## 정합성 메모

- `docs/상태-관리/README.md`는 도입 제안 문서 성격이 남아 있지만, 실제 FE는 TanStack Query를 이미 사용 중이다.
- `docs/기술-선정/README.md`에는 Tailwind CSS `4.1.x`가 적혀 있지만 현재 `package.json` 기준 버전은 `3.4.19`다.
- 위키 상단 서비스 링크는 `tasteam.kr`인데 FE 예시 환경 변수는 운영 기준으로 `tasteam.com`, `api.tasteam.com`을 사용하고 있어 도메인 기준 정리가 더 필요하다.
- 그래서 이 문서는 링크 허브 역할을 하되, 충돌이 있으면 현재 FE 코드를 우선 기준으로 본다.

<br />

## 변경 이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v2.0 | 2026.03.06 | Tasteam FE Team | Frontend Wiki를 FE 코드 기준 허브 문서로 재정리 | - |
