| 항목 | 내용 |
|---|---|
| 문서 제목 | [FE] 성능 최적화 전략 |
| 문서 목적 | React 19 + Vite 7 PWA의 Core Web Vitals 및 번들 성능 병목을 분석하고, 실행 가능한 최적화 전략을 정의한다 |
| 작성 및 관리 | Tasteam FE Team |
| 최초 작성일 | 2026.02.28 |
| 최종 수정일 | 2026.02.28 |
| 문서 버전 | v1.0 |

<br>

---

# [FE] 성능 최적화 전략

---

## 목차

1. [현황 요약 (AS-IS)](#1-현황-요약-as-is)
2. [목표 지표 (TO-BE)](#2-목표-지표-to-be)
3. [Core Web Vitals 개선 전략](#3-core-web-vitals-개선-전략)
4. [번들 최적화](#4-번들-최적화)
5. [이미지 / 에셋 최적화](#5-이미지--에셋-최적화)
6. [폰트 최적화](#6-폰트-최적화)
7. [렌더링 최적화](#7-렌더링-최적화)
8. [서버 상태 관리 (TanStack Query)](#8-서버-상태-관리-tanstack-query)
9. [캐싱 전략](#9-캐싱-전략)
10. [모니터링 & 측정](#10-모니터링--측정)
11. [우선순위 로드맵](#11-우선순위-로드맵)

---

## 1. 현황 요약 (AS-IS)

| 항목 | 현재 상태 | 영향 지표 | 파일 위치 |
|------|----------|----------|----------|
| 메인 JS 청크 | **711KB** (manualChunks 미설정, Vite 기본 청킹) | LCP, TTI | `vite.config.ts` |
| 배경 이미지 | **444KB JPG** (WebP 미변환) | LCP | `shared/assets/side-background.jpg` |
| Pretendard 폰트 | CDN `<link rel="stylesheet">` **렌더-블로킹** | LCP, FCP | `index.html:8-12` |
| Google Fonts | CSS `@import url(...)` **최악의 로드 방식** | LCP, FCP | `global.css:1` |
| Skeleton 컴포넌트 | `bg-transparent` — 시각적 피드백 없음 | CLS | `shared/ui/skeleton.tsx:5` |
| Suspense fallback | `<div className="min-h-screen bg-background" />` — 빈 div | CLS | `AppRouter.tsx:156` |
| Service Worker 캐시 | 이미지 `CacheFirst`만 설정, API 응답 캐싱 없음 | TTFB | `vite.config.ts:33-45` |
| Firebase SDK | 정적 import — 초기 번들에 포함 | LCP, TTI | - |
| 서버 상태 관리 | `MemberGroupsProvider` — `isLoading/isLoaded/error` + sessionStorage 수동 캐싱 | TTFB (체감) | `entities/member/model/` |
| `registerSW.js` | vite-plugin-pwa 자동 주입 — 렌더-블로킹 `<script>` (0.6 KiB, 300ms) | LCP, FCP | `vite.config.ts` |
| Unsplash 배너 이미지 | **131.5 KiB JPG** (`?w=800`), 표시 크기(494×329) 대비 과대 서빙, WebP 미사용 | LCP | `pages/home/HomePage.tsx:316` |
| 미사용 JS (초기 로드) | 메인 shared 청크 153.5 KiB 중 **66.8 KiB** 미사용 (Lighthouse 측정) | TTI | `assets/index-[hash].js` |

### 번들 구성 추정 (manualChunks 미설정 기준)

```
index-[hash].js  ≈ 711KB
  ├── react + react-dom         ~145KB
  ├── @radix-ui/* (26개 패키지) ~180KB
  ├── recharts                  ~120KB
  ├── firebase                  ~150KB
  ├── react-hook-form           ~25KB
  └── 기타 (router, sentry...)  ~91KB
```

---

## 2. 목표 지표 (TO-BE)

| 지표 | 현재 (추정) | 목표 | 기준 |
|------|-----------|------|------|
| LCP | > 3.0s | **< 2.0s** | Good 기준 |
| CLS | > 0.1 | **< 0.05** | Good 기준 |
| INP | 측정 필요 | **< 200ms** | Good 기준 |
| TTFB | 측정 필요 | **< 800ms** | Good 기준 |
| 최대 JS 청크 | 711KB | **< 200KB** | gzip 기준 |
| 배경 이미지 | 444KB JPG | **< 80KB** | WebP + 압축 |
| Lighthouse 성능 점수 | 측정 필요 | **≥ 90** | Mobile 기준 |

---

## 3. Core Web Vitals 개선 전략

### 3.1 LCP (Largest Contentful Paint)

LCP의 주 원인은 렌더-블로킹 폰트 + 큰 JS 청크. 아래 순서로 개선.

**① 폰트 비블로킹 처리** (→ [6. 폰트 최적화](#6-폰트-최적화))

**② `<link rel="preconnect">` 추가** — 외부 도메인 DNS 선(先) 연결

```html
<!-- index.html -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin />
```

**③ 배경 이미지 WebP 변환** (→ [5. 이미지 최적화](#5-이미지--에셋-최적화))

**④ JS 번들 분리** (→ [4. 번들 최적화](#4-번들-최적화))

---

### 3.2 CLS (Cumulative Layout Shift)

**① Skeleton 컴포넌트 수정**

현재 `bg-transparent`는 배경색이 없어 콘텐츠 로드 시 레이아웃 쉬프트 발생.

```tsx
// AS-IS: shared/ui/skeleton.tsx
<div className={cn('bg-transparent rounded-md', className)} />

// TO-BE
<div className={cn('bg-muted animate-pulse rounded-md', className)} />
```

**② Suspense fallback에 구조 일치 Skeleton 사용**

```tsx
// AS-IS: AppRouter.tsx
<Suspense fallback={<div className="min-h-screen bg-background" />}>

// TO-BE: 페이지별 Skeleton fallback 컴포넌트 분리
<Suspense fallback={<PageSkeleton />}>
```

`PageSkeleton`은 실제 페이지 레이아웃과 동일한 구조(헤더 높이, 카드 배치)를 갖도록 설계.

**③ 이미지 치수 명시**

```tsx
<img width={430} height={240} src={...} alt={...} />
// 또는 aspect-ratio CSS로 예약 공간 확보
```

**④ 폰트 CLS 방지**

`font-display: optional` 또는 `font-display: swap` 설정으로 fallback 폰트 → 웹폰트 전환 시 레이아웃 변화 최소화.

---

### 3.3 INP (Interaction to Next Paint)

**① 무거운 상태 업데이트에 `startTransition` 적용**

```tsx
import { startTransition } from 'react'

// 검색 입력 등 즉각 반응이 필요한 곳
const handleSearch = (query: string) => {
  setInputValue(query)                    // urgent: 즉시 반영
  startTransition(() => {
    setSearchResults(filter(query))       // non-urgent: 지연 처리 가능
  })
}
```

**② 긴 목록에 `useDeferredValue` 적용**

```tsx
const deferredQuery = useDeferredValue(searchQuery)
// deferredQuery를 필터링 연산에 사용 → 입력 반응성 보장
```

**③ 긴 목록 가상화 (TanStack Virtual)**

```bash
npm install @tanstack/react-virtual
```

```tsx
import { useVirtualizer } from '@tanstack/react-virtual'

const rowVirtualizer = useVirtualizer({
  count: restaurants.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 80,
})
```

---

### 3.4 TTFB (Time to First Byte)

- Service Worker NetworkFirst 전략으로 API 응답 캐싱 (→ [9. 캐싱 전략](#9-캐싱-전략))
- Backend CDN / 응답 압축 (gzip/br) 확인

---

## 4. 번들 최적화

### 4.1 manualChunks 설정

`vite.config.ts`에 `rollupOptions.output.manualChunks`를 추가해 벤더 번들을 분리.

```ts
// vite.config.ts
export default defineConfig(({ command }) => {
  return {
    // ... 기존 설정 ...
    build: {
      rollupOptions: {
        output: {
          manualChunks: {
            'vendor-react': ['react', 'react-dom', 'react-router-dom'],
            'vendor-radix': [
              '@radix-ui/react-dialog',
              '@radix-ui/react-dropdown-menu',
              '@radix-ui/react-select',
              '@radix-ui/react-tabs',
              '@radix-ui/react-tooltip',
              '@radix-ui/react-popover',
              '@radix-ui/react-accordion',
              '@radix-ui/react-alert-dialog',
              '@radix-ui/react-checkbox',
              '@radix-ui/react-radio-group',
              '@radix-ui/react-switch',
              '@radix-ui/react-slot',
              '@radix-ui/react-label',
              '@radix-ui/react-separator',
              '@radix-ui/react-avatar',
              '@radix-ui/react-scroll-area',
              '@radix-ui/react-progress',
              '@radix-ui/react-slider',
              '@radix-ui/react-collapsible',
              '@radix-ui/react-context-menu',
              '@radix-ui/react-hover-card',
              '@radix-ui/react-menubar',
              '@radix-ui/react-navigation-menu',
              '@radix-ui/react-toggle',
              '@radix-ui/react-toggle-group',
              '@radix-ui/react-aspect-ratio',
            ],
            'vendor-charts': ['recharts'],
            'vendor-firebase': ['firebase'],
            'vendor-form': ['react-hook-form', '@hookform/resolvers'],
            'vendor-query': ['@tanstack/react-query'],
            'vendor-sentry': ['@sentry/react'],
            'vendor-utils': ['lucide-react', 'embla-carousel-react', 'react-day-picker'],
          },
        },
      },
    },
  }
})
```

**예상 효과**:
- 초기 로드 시 필요한 청크만 다운로드
- 벤더 번들은 배포 후 장기 캐시 가능 (콘텐츠 해시 변경 없음)
- 각 청크 200KB 이하 달성 가능

---

### 4.2 Firebase Dynamic Import

Firebase는 초기 렌더에 필수적이지 않은 경우 지연 로드.

```ts
// AS-IS: 정적 import (초기 번들 포함)
import { getMessaging } from 'firebase/messaging'

// TO-BE: 필요 시점에 동적 import
const initMessaging = async () => {
  const { getMessaging } = await import('firebase/messaging')
  return getMessaging(app)
}
```

FCM 초기화는 사용자가 알림 권한을 허용한 시점에 수행.

---

### 4.3 Tree-shaking 확인

```bash
# 번들 시각화로 불필요한 의존성 확인
npm install -D rollup-plugin-visualizer
```

```ts
// vite.config.ts (개발/분석용)
import { visualizer } from 'rollup-plugin-visualizer'

plugins: [
  // ...
  visualizer({ open: true, gzipSize: true, filename: 'bundle-stats.html' }),
]
```

빌드 후 `bundle-stats.html`에서 청크별 크기 시각적 확인.

---

## 5. 이미지 / 에셋 최적화

### 5.1 side-background.jpg → WebP 변환

```bash
# cwebp 사용 (brew install webp)
cwebp -q 80 src/shared/assets/side-background.jpg \
      -o src/shared/assets/side-background.webp

# 결과 목표: 444KB → ~60-80KB (80-85% 감소)
```

CSS에서 WebP 우선, JPG fallback 적용:

```css
/* global.css */
:root {
  /* WebP 지원 브라우저: 모던 브라우저 95%+ */
  --app-side-bg-image: url('../assets/side-background.webp');
}
```

브라우저 호환성이 우려된다면 `<picture>` 요소 사용:

```tsx
<picture>
  <source srcSet="/assets/side-background.webp" type="image/webp" />
  <img src="/assets/side-background.jpg" alt="" loading="lazy" />
</picture>
```

---

### 5.2 공통 `<OptimizedImage>` 컴포넌트 설계

레스토랑 썸네일 등 반복적으로 사용되는 이미지에 적용할 공통 컴포넌트.

```tsx
// src/shared/ui/optimized-image.tsx
interface OptimizedImageProps {
  src: string
  alt: string
  width: number
  height: number
  className?: string
  priority?: boolean   // LCP 후보 이미지: fetchpriority="high" + loading="eager"
}

export function OptimizedImage({
  src,
  alt,
  width,
  height,
  className,
  priority = false,
}: OptimizedImageProps) {
  const webpSrc = src.replace(/\.(jpg|jpeg|png)$/i, '.webp')

  return (
    <picture>
      <source srcSet={webpSrc} type="image/webp" />
      <img
        src={src}
        alt={alt}
        width={width}
        height={height}
        className={className}
        loading={priority ? 'eager' : 'lazy'}
        fetchPriority={priority ? 'high' : 'auto'}
        decoding="async"
        style={{ aspectRatio: `${width}/${height}` }}
      />
    </picture>
  )
}
```

---

### 5.3 Vite 빌드 시 이미지 자동 최적화 (선택)

```bash
npm install -D vite-plugin-image-optimizer sharp
```

```ts
// vite.config.ts
import { ViteImageOptimizer } from 'vite-plugin-image-optimizer'

plugins: [
  ViteImageOptimizer({
    jpg: { quality: 80 },
    png: { quality: 80 },
    webp: { lossless: false, quality: 80 },
  }),
]
```

---

## 6. 폰트 최적화

### 6.1 현재 문제

| 폰트 | 로드 방식 | 문제 |
|------|---------|------|
| Pretendard | `<link rel="stylesheet">` (jsdelivr CDN) | 렌더-블로킹 |
| Alegreya SC, Montserrat | `@import url(google fonts)` | 렌더-블로킹, 직렬 요청 |

`@import`는 CSS 파싱 → 외부 CSS 요청 → 폰트 파일 요청의 3단계 직렬 체인이 발생해 성능상 최악.

---

### 6.2 Google Fonts: `@import` → `<link>` 이전

```css
/* AS-IS: global.css:1 */
@import url('https://fonts.googleapis.com/css2?family=Alegreya+SC:wght@700&family=Montserrat:wght@700&display=swap');
```

```html
<!-- TO-BE: index.html (preconnect + link로 교체) -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Alegreya+SC:wght@700&family=Montserrat:wght@700&display=swap"
  media="print"
  onload="this.media='all'"
/>
<noscript>
  <link
    rel="stylesheet"
    href="https://fonts.googleapis.com/css2?family=Alegreya+SC:wght@700&family=Montserrat:wght@700&display=swap"
  />
</noscript>
```

`media="print" onload="this.media='all'"` 패턴은 비동기 폰트 로드의 표준 기법.

---

### 6.3 Pretendard: 렌더-블로킹 해제

**방법 A: 동일한 비블로킹 패턴 적용**

```html
<!-- index.html -->
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/gh/fonts-archive/Pretendard/Pretendard.css"
  media="print"
  onload="this.media='all'"
/>
<noscript>
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/gh/fonts-archive/Pretendard/Pretendard.css"
  />
</noscript>
```

**방법 B: 로컬 호스팅 (CDN 의존도 제거, 권장)**

```bash
# Pretendard subset WOFF2 다운로드 (한글 서브셋, ~300KB → ~80KB)
# https://github.com/orioncactus/pretendard 에서 subset 버전 사용
```

```css
/* global.css */
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/PretendardVariable.woff2') format('woff2-variations');
  font-weight: 100 900;
  font-display: swap;
}
```

Variable 폰트 사용 시 단일 파일로 모든 weight 커버.

---

## 7. 렌더링 최적화

### 7.1 Skeleton 컴포넌트 수정

```tsx
// AS-IS: src/shared/ui/skeleton.tsx
function Skeleton({ className, ...props }: React.ComponentProps<'div'>) {
  return (
    <div className={cn('bg-transparent rounded-md', className)} {...props} />
  )
}

// TO-BE
function Skeleton({ className, ...props }: React.ComponentProps<'div'>) {
  return (
    <div
      data-slot="skeleton"
      className={cn('bg-muted animate-pulse rounded-md', className)}
      {...props}
    />
  )
}
```

`bg-muted`는 Tailwind CSS 변수 기반 색상으로 라이트/다크 모드 모두 대응.

---

### 7.2 페이지별 Skeleton 컴포넌트 설계

`Suspense fallback`에 빈 div 대신 페이지 구조를 모방한 Skeleton 사용.

```tsx
// src/pages/home/ui/HomePageSkeleton.tsx
export function HomePageSkeleton() {
  return (
    <div className="flex flex-col gap-4 p-4">
      {/* 헤더 영역 */}
      <Skeleton className="h-12 w-full" />
      {/* 카드 목록 */}
      {Array.from({ length: 5 }).map((_, i) => (
        <Skeleton key={i} className="h-20 w-full rounded-xl" />
      ))}
    </div>
  )
}

// AppRouter.tsx
const HomePage = lazy(() => import('@/pages/home').then((m) => ({ default: m.HomePage })))

// 라우트별 Suspense로 분리
<Route
  path="/"
  element={
    <Suspense fallback={<HomePageSkeleton />}>
      <HomePage ... />
    </Suspense>
  }
/>
```

단일 최상위 `<Suspense>`는 최소 fallback으로 유지하고, 라우트 단위로 세분화.

---

### 7.3 `startTransition` / `useDeferredValue`

```tsx
// 검색 페이지: 입력 즉각 반응 + 결과 렌더링 지연
import { startTransition, useDeferredValue, useState } from 'react'

function SearchPage() {
  const [query, setQuery] = useState('')
  const deferredQuery = useDeferredValue(query)

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value)                       // 즉시 입력값 반영
    startTransition(() => {
      // 무거운 필터링/정렬은 지연 처리
    })
  }

  // deferredQuery로 API 호출 또는 필터링
  const results = useRestaurantSearch(deferredQuery)

  return (
    <div>
      <input value={query} onChange={handleChange} />
      <RestaurantList data={results} isPending={query !== deferredQuery} />
    </div>
  )
}
```

---

### 7.4 긴 목록 가상화 (TanStack Virtual)

```tsx
import { useVirtualizer } from '@tanstack/react-virtual'

function VirtualRestaurantList({ items }: { items: Restaurant[] }) {
  const parentRef = useRef<HTMLDivElement>(null)

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 80,    // 카드 높이 추정값
    overscan: 5,
  })

  return (
    <div ref={parentRef} className="overflow-auto h-[calc(100vh-120px)]">
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            <RestaurantCard restaurant={items[virtualItem.index]} />
          </div>
        ))}
      </div>
    </div>
  )
}
```

적용 우선 대상: 검색 결과, 홈 레스토랑 목록, 즐겨찾기 목록.

---

## 8. 서버 상태 관리 (TanStack Query)

### 8.1 현재 문제 — 서버 상태를 클라이언트 상태처럼 관리

`MemberGroupsProvider`가 전형적인 안티패턴을 보여준다. 동일한 패턴이 각 feature마다 반복될 가능성이 높다.

```ts
// entities/member/model/MemberGroupsProvider.tsx (현재)
const [summaries, setSummaries] = useState([])
const [isLoading, setIsLoading]  = useState(false)
const [isLoaded, setIsLoaded]    = useState(false)
const [error, setError]          = useState(null)

// sessionStorage 수동 캐싱
// refresh() 콜백 수동 노출
// 인증 상태 변경 시 수동 새로고침 처리
// 컴포넌트 간 캐시 미공유 → 동일 API 중복 호출
```

**발생 문제**:
- 같은 API를 여러 컴포넌트가 각자 호출 (request deduplication 없음)
- 탭 이동 후 돌아와도 stale 데이터 그대로 (background refetch 없음)
- 낙관적 업데이트 직접 구현 필요
- Provider 5단계 중첩으로 앱 진입점 복잡도 증가

---

### 8.2 설치 및 QueryClient 설정

```bash
npm install @tanstack/react-query
npm install -D @tanstack/react-query-devtools
```

```ts
// src/app/providers/queryClient.ts
import { QueryClient } from '@tanstack/react-query'

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,   // 5분: 재마운트 시 재요청 억제
      gcTime: 1000 * 60 * 10,     // 10분: 언마운트 후 캐시 보존
      retry: 1,
      refetchOnWindowFocus: true,  // 탭 복귀 시 자동 갱신
    },
  },
})
```

```tsx
// src/app/providers/AppProviders.tsx
import { QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { queryClient } from './queryClient'

export function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <UserActivityProvider>
          <FcmProvider>
            {/* MemberGroupsProvider 제거 — useQuery로 대체 */}
            <LocationProvider>
              {children}
            </LocationProvider>
          </FcmProvider>
        </UserActivityProvider>
      </AuthProvider>
      {import.meta.env.DEV && <ReactQueryDevtools initialIsOpen={false} />}
    </QueryClientProvider>
  )
}
```

---

### 8.3 queryKey 컨벤션

FSD 레이어 기준으로 각 entity의 `api/` 디렉토리에 queryKey factory를 정의한다.

```ts
// entities/restaurant/api/queries.ts
export const restaurantKeys = {
  all:    () => ['restaurants']                              as const,
  detail: (id: number) => ['restaurants', id]               as const,
  list:   (params: object) => ['restaurants', 'list', params] as const,
  reviews:(id: number) => ['restaurants', id, 'reviews']    as const,
}

// entities/group/api/queries.ts
export const groupKeys = {
  all:     () => ['groups']                                   as const,
  detail:  (id: number) => ['groups', id]                    as const,
  members: (id: number) => ['groups', id, 'members']         as const,
}

// entities/member/api/queries.ts
export const memberKeys = {
  groupSummaries: () => ['member', 'groups', 'summaries'] as const,
  me:             () => ['member', 'me']                  as const,
}
```

> **규칙**: `[도메인, ...식별자]` 순서. invalidation 시 배열 앞부분만 지정하면 하위 키 전체 무효화.

---

### 8.4 useQuery — 기본 패턴

```ts
// entities/member/api/queries.ts
import { useQuery } from '@tanstack/react-query'
import { getMyGroupSummaries } from './memberApi'
import { memberKeys } from './queryKeys'

export function useMemberGroupSummaries() {
  return useQuery({
    queryKey: memberKeys.groupSummaries(),
    queryFn:  getMyGroupSummaries,
    staleTime: 1000 * 60 * 5,
  })
}
```

```tsx
// 사용 측 (기존 MemberGroupsContext useContext 대체)
function GroupListWidget() {
  const { data: summaries, isLoading, error } = useMemberGroupSummaries()

  if (isLoading) return <GroupListSkeleton />
  if (error)     return <ErrorMessage />

  return <GroupList items={summaries} />
}
```

기존 `MemberGroupsContext`를 삭제하고 훅 하나로 대체된다. Provider 계층 1단계 감소.

---

### 8.5 useInfiniteQuery — 커서 기반 무한 스크롤

기존 `CursorPageResponse<T>` 타입과 연동.

```ts
// entities/restaurant/api/queries.ts
import { useInfiniteQuery } from '@tanstack/react-query'
import { getGroupReviewRestaurants } from './restaurantApi'
import { restaurantKeys } from './queryKeys'

export function useGroupReviewRestaurants(
  groupId: number,
  location: { latitude: number; longitude: number },
) {
  return useInfiniteQuery({
    queryKey: restaurantKeys.list({ groupId, ...location }),
    queryFn: ({ pageParam }) =>
      getGroupReviewRestaurants(groupId, { ...location, cursor: pageParam }),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (lastPage) =>
      lastPage.pagination.hasNext ? lastPage.pagination.nextCursor : undefined,
  })
}
```

```tsx
function RestaurantInfiniteList({ groupId }: { groupId: number }) {
  const { location } = useAppLocation()
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useGroupReviewRestaurants(groupId, location)

  const restaurants = data?.pages.flatMap((p) => p.items) ?? []

  return (
    <>
      <VirtualRestaurantList items={restaurants} />
      {hasNextPage && (
        <button onClick={() => fetchNextPage()} disabled={isFetchingNextPage}>
          더 보기
        </button>
      )}
    </>
  )
}
```

---

### 8.6 useMutation — 쓰기 작업 패턴

```ts
// features/favorites/api/mutations.ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { toggleFavorite } from './favoritesApi'
import { restaurantKeys } from '@/entities/restaurant/api/queryKeys'

export function useToggleFavorite(restaurantId: number) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: () => toggleFavorite(restaurantId),
    // 낙관적 업데이트
    onMutate: async () => {
      await queryClient.cancelQueries({ queryKey: restaurantKeys.detail(restaurantId) })
      const prev = queryClient.getQueryData(restaurantKeys.detail(restaurantId))
      queryClient.setQueryData(restaurantKeys.detail(restaurantId), (old: Restaurant) => ({
        ...old,
        isFavorite: !old.isFavorite,
      }))
      return { prev }
    },
    onError: (_err, _vars, ctx) => {
      // 실패 시 롤백
      queryClient.setQueryData(restaurantKeys.detail(restaurantId), ctx?.prev)
    },
    onSettled: () => {
      // 서버 최신 상태로 갱신
      queryClient.invalidateQueries({ queryKey: restaurantKeys.detail(restaurantId) })
    },
  })
}
```

---

### 8.7 Auth 연계 — 로그아웃 & 401 처리

```ts
// entities/user/model/AuthProvider.tsx
import { queryClient } from '@/app/providers/queryClient'

const logout = async () => {
  await logoutApi()
  clearAccessToken()
  queryClient.clear()   // 모든 캐시 초기화 — 다른 사용자 데이터 오염 방지
}
```

```ts
// shared/api/http.ts — 기존 401 인터셉터에 추가
http.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (status === 401 && !originalRequest._retry && ...) {
      try {
        const newToken = await refreshAccessToken(...)
        setAccessToken(newToken)
        return http.request(originalRequest)
      } catch {
        clearAccessToken()
        queryClient.clear()   // 리프레시 실패 시 캐시 초기화
        return Promise.reject(error)
      }
    }
    return Promise.reject(error)
  },
)
```

---

### 8.8 점진적 마이그레이션 전략

전체를 한 번에 교체하지 않고, **신규 기능부터 TanStack Query를 적용**하고 기존 Context는 순차 제거한다.

| 단계 | 작업 | 제거 대상 |
|------|------|----------|
| 1단계 | `QueryClientProvider` 추가, DevTools 설치 | - |
| 2단계 | 신규 feature API 호출부터 `useQuery` 사용 | - |
| 3단계 | `MemberGroupsProvider` → `useMemberGroupSummaries` 교체 | `MemberGroupsContext`, sessionStorage 캐싱 코드 |
| 4단계 | 나머지 Context 중 서버 상태 부분 교체 | 각 Provider의 loading/error/data 보일러플레이트 |

> **주의**: `AuthProvider`의 `accessToken`, `user`, `showLogin`은 **클라이언트 상태**이므로 TanStack Query 대상이 아니다.

---

### 8.9 번들 임팩트

| 패키지 | 크기 (gzip) | 비고 |
|--------|-----------|------|
| `@tanstack/react-query` | ~13KB | 기능 대비 매우 작음 |
| `@tanstack/react-query-devtools` | ~60KB | dev 빌드에서만 포함 |

`manualChunks`에 별도 청크로 분리:

```ts
// vite.config.ts — manualChunks에 추가
'vendor-query': ['@tanstack/react-query'],
```

---

## 9. 캐싱 전략

### 8.1 PWA Service Worker — API 응답 NetworkFirst

현재 `vite.config.ts`의 `runtimeCaching`은 이미지만 설정. API 응답 캐싱 추가.

```ts
// vite.config.ts - workbox.runtimeCaching 배열에 추가
runtimeCaching: [
  {
    // 이미지 (기존)
    urlPattern: /\.(png|jpg|jpeg|webp|svg)$/,
    handler: 'CacheFirst',
    options: {
      cacheName: 'images',
      expiration: { maxEntries: 100, maxAgeSeconds: 30 * 24 * 60 * 60 },
    },
  },
  {
    // API 응답 - NetworkFirst (네트워크 우선, 실패 시 캐시)
    urlPattern: ({ url }) => url.pathname.startsWith('/api/'),
    handler: 'NetworkFirst',
    options: {
      cacheName: 'api-cache',
      networkTimeoutSeconds: 3,
      expiration: {
        maxEntries: 50,
        maxAgeSeconds: 5 * 60,    // 5분
      },
      cacheableResponse: {
        statuses: [0, 200],
      },
    },
  },
  {
    // 정적 에셋 (JS/CSS) - StaleWhileRevalidate
    urlPattern: /\.(js|css)$/,
    handler: 'StaleWhileRevalidate',
    options: {
      cacheName: 'static-resources',
    },
  },
],
```

---

### 8.2 HTTP 캐싱 헤더 가이드

Backend/Nginx에서 설정할 캐싱 헤더:

| 리소스 | Cache-Control | 비고 |
|--------|-------------|------|
| HTML | `no-cache` | 항상 최신 확인 |
| JS/CSS (해시 포함) | `public, max-age=31536000, immutable` | 1년 캐시 |
| 이미지 (해시 포함) | `public, max-age=31536000, immutable` | 1년 캐시 |
| API 응답 | `private, max-age=300` | 5분 (엔드포인트별 조정) |
| 폰트 파일 | `public, max-age=31536000, immutable` | 로컬 호스팅 시 |

---

## 10. 모니터링 & 측정

### 9.1 Lighthouse CI (GitHub Actions)

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI

on:
  pull_request:
    branches: [develop]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build
        working-directory: 3-team-Tasteam-fe
      - name: Run Lighthouse CI
        uses: treosh/lighthouse-ci-action@v12
        with:
          urls: |
            http://localhost:3000/
          budgetPath: ./lighthouse-budget.json
          uploadArtifacts: true
```

```json
// lighthouse-budget.json
[
  {
    "path": "/*",
    "timings": [
      { "metric": "largest-contentful-paint", "budget": 2000 },
      { "metric": "cumulative-layout-shift", "budget": 0.05 }
    ],
    "resourceSizes": [
      { "resourceType": "script", "budget": 500 },
      { "resourceType": "image", "budget": 200 }
    ]
  }
]
```

---

### 9.2 bundlesize2 회귀 방지

```bash
npm install -D bundlesize2
```

```json
// package.json
{
  "bundlesize": [
    { "path": "./dist/assets/vendor-react-*.js", "maxSize": "50 kB" },
    { "path": "./dist/assets/vendor-radix-*.js", "maxSize": "70 kB" },
    { "path": "./dist/assets/vendor-charts-*.js", "maxSize": "60 kB" },
    { "path": "./dist/assets/vendor-firebase-*.js", "maxSize": "60 kB" },
    { "path": "./dist/assets/index-*.js", "maxSize": "80 kB" }
  ],
  "scripts": {
    "bundlesize": "bundlesize"
  }
}
```

PR 머지 전 번들 크기 초과 시 CI 실패.

---

### 9.3 web-vitals → Sentry RUM 연동

프로젝트에 이미 `@sentry/react`가 포함되어 있으므로 web-vitals 측정값을 Sentry로 전송.

```bash
npm install web-vitals
```

```ts
// src/app/providers/analytics.tsx (또는 main.tsx)
import { onCLS, onINP, onLCP, onFCP, onTTFB } from 'web-vitals'
import * as Sentry from '@sentry/react'

function sendToSentry({ name, value, id }: { name: string; value: number; id: string }) {
  Sentry.addBreadcrumb({
    category: 'web-vitals',
    message: `${name}: ${Math.round(value)}`,
    level: 'info',
  })
  // 또는 Custom Measurement
  Sentry.getCurrentScope().setTag(`cwv.${name.toLowerCase()}`, Math.round(value))
}

onCLS(sendToSentry)
onINP(sendToSentry)
onLCP(sendToSentry)
onFCP(sendToSentry)
onTTFB(sendToSentry)
```

---

## 11. 우선순위 로드맵

### 난이도 / 효과 매트릭스

| 우선순위 | 항목 | 난이도 | 효과 | 개선 지표 | 예상 작업량 |
|---------|------|--------|------|----------|------------|
| **P0** | Google Fonts `@import` → `<link>` 이전 | 🟢 낮음 | 🔴 높음 | LCP, FCP | 30분 |
| **P0** | Pretendard 비블로킹 처리 | 🟢 낮음 | 🔴 높음 | LCP, FCP | 30분 |
| **P0** | Skeleton `bg-muted animate-pulse` 수정 | 🟢 낮음 | 🟠 중간 | CLS | 15분 |
| **P1** | `manualChunks` 번들 분리 | 🟡 중간 | 🔴 높음 | LCP, TTI | 2시간 |
| **P1** | `<link rel="preconnect">` 추가 | 🟢 낮음 | 🟠 중간 | LCP | 15분 |
| **P1** | `registerSW.js` script-defer 처리 | 🟢 낮음 | 🟠 중간 | LCP, FCP | 15분 |
| **P1** | Unsplash 배너 이미지 WebP + 크기 최적화 | 🟢 낮음 | 🔴 높음 | LCP | 30분 |
| **P1** | side-background.jpg → WebP 변환 | 🟢 낮음 | 🟠 중간 | LCP | 1시간 |
| **P1** | Suspense fallback Skeleton 컴포넌트 | 🟡 중간 | 🟠 중간 | CLS | 1일 |
| **P2** | 미사용 JS 67KB — 번들 분석 후 dynamic import 전환 | 🔴 높음 | 🟠 중간 | TTI | 1일 |
| **P2** | TanStack Query 도입 (`QueryClientProvider` + 신규 feature 적용) | 🟡 중간 | 🔴 높음 | TTFB(체감), DX | 4시간 |
| **P2** | `MemberGroupsProvider` → `useQuery` 마이그레이션 | 🟡 중간 | 🟠 중간 | Provider 복잡도 | 2시간 |
| **P2** | Service Worker API NetworkFirst 캐싱 | 🟡 중간 | 🟠 중간 | TTFB | 2시간 |
| **P2** | Firebase dynamic import | 🟡 중간 | 🟠 중간 | LCP, TTI | 2시간 |
| **P2** | web-vitals → Sentry RUM 연동 | 🟢 낮음 | 🔴 높음 | 모니터링 | 1시간 |
| **P2** | Lighthouse CI 파이프라인 구축 | 🟡 중간 | 🟠 중간 | 회귀 방지 | 4시간 |
| **P3** | 긴 목록 가상화 (TanStack Virtual) | 🔴 높음 | 🟠 중간 | INP | 2일 |
| **P3** | Pretendard 로컬 호스팅 | 🟡 중간 | 🟢 낮음 | LCP | 4시간 |
| **P3** | `OptimizedImage` 공통 컴포넌트 | 🟡 중간 | 🟢 낮음 | LCP, CLS | 1일 |
| **P3** | CSS 렌더블로킹 — Critical CSS 추출 (`vite-plugin-critical`) | 🔴 높음 | 🟠 중간 | LCP, FCP | 1일 |
| **P3** | bundlesize2 회귀 방지 CI | 🟢 낮음 | 🟢 낮음 | 회귀 방지 | 1시간 |

### 스프린트별 제안

**즉시 적용 (1일 내)**
- P0 항목 전체: 폰트 로드 방식 수정 + Skeleton 수정 + preconnect 추가

**이번 스프린트**
- P1 항목: manualChunks + WebP 변환 + 페이지별 Skeleton

**다음 스프린트**
- P2 항목: TanStack Query 도입 + MemberGroupsProvider 마이그레이션 + 캐싱 전략 + Firebase 최적화 + 모니터링 구축

**추후 개선**
- P3 항목: 가상화 + 로컬 폰트 호스팅 + OptimizedImage 컴포넌트화

<br>

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.28 | Tasteam FE Team | 문서 초안 작성 | - |
| v1.1 | 2026.02.28 | Tasteam FE Team | TanStack Query 서버 상태 관리 섹션 추가 | - |
| v1.2 | 2026.02.28 | Tasteam FE Team | Lighthouse 제안 반영: registerSW defer / Unsplash WebP / 미사용 JS / CSS 렌더블로킹 추가 | - |
