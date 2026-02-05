# Service Worker 기반 이미지 캐싱/프록시 전략

이 문서는 Service Worker(SW)를 활용해 이미지 렌더링 성능을 개선하는 전략을 정리합니다.
핵심은 **캐시 전략**, **요청 재작성**, **프리패칭**입니다.

---

## 1) 캐싱 전략 (가장 큰 효과)

### 1.1 Cache First (정적/버전된 이미지)

```js
self.addEventListener('fetch', (event) => {
  const req = event.request
  if (req.destination === 'image') {
    event.respondWith(
      caches.open('img-v1').then((cache) =>
        cache.match(req).then(
          (cached) =>
            cached ||
            fetch(req).then((res) => {
              cache.put(req, res.clone())
              return res
            }),
        ),
      ),
    )
  }
})
```

- 재방문 시 네트워크 제거 → LCP 감소
- 스크롤 시 재다운로드 방지

### 1.2 Stale-While-Revalidate (피드/썸네일)

```js
async function staleWhileRevalidate(req) {
  const cache = await caches.open('img-feed')
  const cached = await cache.match(req)
  const fetchPromise = fetch(req).then((res) => {
    cache.put(req, res.clone())
    return res
  })
  return cached || fetchPromise
}
```

- UX: 즉시 표시 + 백그라운드 업데이트

---

## 2) 요청 재작성 (이미지 최적화 프록시 역할)

### 2.1 해상도 자동 다운스케일

```js
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url)

  if (url.pathname.endsWith('.jpg') || url.pathname.endsWith('.png')) {
    const dpr = self.devicePixelRatio || 1
    const width = Math.min(1200, 360 * dpr)
    url.searchParams.set('w', width)
    event.respondWith(fetch(url.toString()))
  }
})
```

- 저사양 기기 GPU/메모리 보호
- WebView에서 특히 유용

### 2.2 포맷 자동 변환

```js
if (event.request.destination === 'image') {
  const accept = event.request.headers.get('accept') || ''
  if (accept.includes('image/webp')) {
    url.searchParams.set('format', 'webp')
  }
}
```

- CDN과 결합 시 효과적

---

## 3) 프리패칭 (스크롤 UX 개선)

```js
self.addEventListener('message', async (event) => {
  if (event.data.type === 'PREFETCH_IMAGES') {
    const cache = await caches.open('img-prefetch')
    event.data.urls.forEach((url) => cache.add(url))
  }
})
```

```js
navigator.serviceWorker.controller.postMessage({
  type: 'PREFETCH_IMAGES',
  urls: nextImages,
})
```

- 스크롤 시 즉시 표시 체감

---

## 4) 만료/용량 관리 (필수)

```js
async function trimCache(cacheName, maxItems) {
  const cache = await caches.open(cacheName)
  const keys = await cache.keys()
  if (keys.length > maxItems) {
    await cache.delete(keys[0])
    return trimCache(cacheName, maxItems)
  }
}
```

- 모바일 WebView는 스토리지 한도가 낮음
- 캐시 무한 증가 방지

---

## 5) 주의사항

- SW는 **scope** 내 요청만 처리 가능
- cross-origin 이미지는 **opaque response**로 캐시될 수 있음
- 최신 기능(`content-visibility`, `fetchpriority` 등) 지원은 환경별 확인 필요

---

# Presigned URL 이미지 캐싱 전략

Presigned URL은 **만료되는 인증 토큰**이므로 일반 캐시 전략이 깨집니다.
핵심은 **"URL이 아니라 리소스 ID 기준"으로 캐시**하는 것입니다.

---

## 1) 권장 아키텍처 (백엔드 프록시)

흐름:

```
React -> /api/image/123
  -> 서버에서 presigned 생성
  -> S3 fetch 후 스트리밍
  -> SW cache (/api/image/123 기준)
```

Node 예시:

```js
app.get('/api/image/:id', async (req, res) => {
  const key = getS3Key(req.params.id)
  const url = await getPresignedUrl(key)

  const s3Res = await fetch(url)
  res.set('Cache-Control', 'public, max-age=31536000')
  s3Res.body.pipe(res)
})
```

SW 캐싱:

```js
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url)
  if (url.pathname.startsWith('/api/image/')) {
    event.respondWith(cacheFirst(event.request))
  }
})
```

효과:

- presigned 만료와 무관하게 캐시 히트
- LCP 개선, 스크롤 성능 개선

---

## 2) 대안 (백엔드 수정 불가 시)

SW가 presigned URL을 발급받아 직접 fetch:

```js
async function handleProtectedImage(url) {
  const cache = await caches.open('img-auth')
  const cached = await cache.match(url.pathname)
  if (cached) return cached

  const presign = await fetch(`/api/presign?key=${url.pathname}`)
  const { signedUrl } = await presign.json()

  const res = await fetch(signedUrl)
  cache.put(url.pathname, res.clone())
  return res
}
```

- 구현 복잡도 증가
- CORS/보안 고려 필요

---

## 3) 보안/운영 주의

- 민감 이미지면 캐시 암호화/보안 정책 필요
- 로그아웃 시 `caches.delete()`
- WebView는 스토리지 한도 낮음 (대략 50~100MB 수준)

---

## 4) 요약

- Presigned URL은 **전송 경로**일 뿐
- 캐시는 **리소스 ID 기준**으로 설계
- 백엔드 프록시 경유가 가장 안정적
