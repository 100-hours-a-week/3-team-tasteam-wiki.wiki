# [FE] 사용자 이벤트 수집 테크 스펙

현재 FE는 `entities/user-activity`를 통해 페이지 이벤트와 핵심 액션 이벤트를 수집한다. 이 문서는 런타임 구조와 운영 포인트만 남긴 압축본이다.

## 목적

- 페이지 방문과 체류 시간을 공통 방식으로 수집
- 핵심 액션을 화면마다 제각각 보내지 않게 통일
- 네트워크 실패나 오프라인에서도 유실을 줄이기

## 구조

- `types.ts`: 공개 타입 계약
- `eventCatalog.ts`: 이벤트 allowlist
- `session.ts`: sessionId, pageKey 해석
- `activityQueue.ts`: 메모리 + localStorage 큐
- `activityDispatcher.ts`: 배치 flush, 재시도, 폐기 정책
- `userActivityIngestApi.ts`: ingest 호출
- `UserActivityProvider.tsx`: 라우트 기준 자동 수집
- `useUserActivity.ts`: 화면에서 쓰는 진입점

## 수집되는 대표 이벤트

- `ui.page.viewed`
- `ui.page.dwelled`
- `ui.restaurant.clicked`
- `ui.restaurant.viewed`
- `ui.review.write_started`
- `ui.review.submitted`
- `ui.search.executed`
- `ui.group.clicked`
- `ui.favorite.updated`
- `ui.tab.changed`

## 전송 정책

- 저장 키: `activity:queue:v1`
- 배치 크기: 기본 20
- 큐 최대: 기본 500
- 실패 시 429, 5xx, 네트워크 오류는 재시도
- 정책 오류 계열 4xx는 폐기
- `visibilitychange`, `pagehide`, `beforeunload`, `online`에서 flush를 시도

## 운영 포인트

- 검색어 원문 같은 PII는 수집하지 않는다.
- FE는 단순 UI 계층이 아니라 운영 관측 이벤트 생산자다.
- 백엔드 ingest allowlist와 FE 이벤트 이름은 같이 맞춰야 한다.
