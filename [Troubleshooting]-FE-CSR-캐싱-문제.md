
배포했는데 예전 화면이 계속 보일 때 먼저 보는 문서다.

## 증상

- 배포 후에도 이전 UI가 계속 남음
- Hard Reload나 캐시 비활성화 후에는 정상

## 주로 보는 지점

- Service Worker 설정
- 서버 캐시 헤더
- `index.html`, `sw.js`, `manifest.webmanifest`, `assets/*` 응답 헤더

## 원인 요약

- SW 설정이 운영 기준과 안 맞음
- 새 SW가 바로 활성화되지 않음
- `index.html` 캐시 제어가 약함

## 현재 기준

- FE는 `injectManifest` 기반 SW를 쓴다.
- 앱 셸과 업데이트 정책은 [[FE]-PWA-설정과-캐시-정책]([FE]-PWA-설정과-캐시-정책)을 같이 본다.
- 서버는 `index.html`, `sw.js`, `manifest.webmanifest`를 `no-store` 기준으로 관리해야 한다.
### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)
- [BE 트러블 슈팅 기록]([BE]-트러블-슈팅-기록)
