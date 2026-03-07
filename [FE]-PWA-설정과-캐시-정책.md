# [FE] PWA 설정과 캐시 정책

현재 FE PWA 동작을 위키 기준으로 다시 적은 문서다. SW는 한 개이고, 앱 셸 캐시, 이미지 캐시, Firebase 백그라운드 알림, 업데이트 토스트를 같이 처리한다.

## 현재 구조

- 플러그인: `vite-plugin-pwa`
- 전략: `injectManifest`
- SW 소스: `src/app/pwa/sw.ts`
- 업데이트 훅: `src/app/pwa/usePwaUpdatePrompt.ts`

## SW가 하는 일

- precache로 앱 셸 캐시
- navigation fallback 처리
- 오래된 precache 정리
- 일반 이미지 요청 `CacheFirst`
- 프로필 이미지 경로는 캐시 제외
- Firebase 백그라운드 알림 수신
- 알림 클릭 시 deep link 열기

## 업데이트 정책

- `staging`, `production`에서만 업데이트 토스트 표시
- 사용자가 승인하면 `updateServiceWorker(true)` 실행
- `controllerchange` 이후 새로고침

## 서버 캐시 헤더 기준

- `/index.html`: `no-store, no-cache, must-revalidate`
- `/sw.js`: `no-store, no-cache, must-revalidate`
- `/manifest.webmanifest`: `no-store, no-cache, must-revalidate`
- `/assets/*`: `public, max-age=31536000, immutable`

## 같이 보는 문서

- [[Troubleshooting]-FE-CSR-캐싱-문제]([Troubleshooting]-FE-CSR-캐싱-문제)
- [Service Worker 기반 이미지 캐싱 프록시 전략](%5BFE%5D-Service-Worker-기반-이미지-캐싱-프록시-전략)
