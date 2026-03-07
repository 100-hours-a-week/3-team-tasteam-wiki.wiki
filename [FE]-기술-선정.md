# [FE] 기술 선정

현재 FE가 쓰는 기술과 판단 기준을 짧게 정리한다. 세부 버전은 `package.json`과 실제 코드가 최종 기준이다.

## 현재 스택

| 분류 | 현재 기준 | 메모 |
|---|---|---|
| 런타임 | Node.js 20 LTS 권장 | 로컬 개발 기준 |
| 프레임워크 | React 19.2 | 화면 렌더와 라우팅 중심 |
| 언어 | TypeScript 5.9 | 타입 안정성 확보 |
| 빌드 | Vite 7.2 | 빠른 개발 서버와 빌드 |
| 스타일 | Tailwind CSS 3.4, CSS Modules, Emotion 11 | 토큰 기반 + 컴포넌트 단위 스타일 |
| 서버 상태 | TanStack Query 5 | 실제 적용 상태 |
| UI 기반 | shadcn/ui, Radix UI | `shared/ui` 래퍼 기준 |
| PWA | `vite-plugin-pwa` | `injectManifest` 사용 |
| 알림 | Firebase Messaging | SW와 함께 사용 |
| 관측 | Sentry, Web Vitals | 동적 로드 + 이벤트 전송 |

## 선택 이유

- React + TypeScript 조합은 화면 단위 개발과 도메인 타입 관리에 맞는다.
- Vite는 개발 서버 반응 속도가 빠르고 PWA 플러그인과 결합이 쉽다.
- Tailwind와 shadcn 조합은 공용 UI를 빠르게 맞추기 좋고, CSS Modules로 화면 단위 캡슐화가 가능하다.
- React Query는 서버 상태 캐시와 무효화 기준을 공통화하기 좋다.
- Sentry, Web Vitals, user-activity를 함께 두면 운영 시 클라이언트 이슈를 추적하기 쉽다.

## 정합성 메모

- 원문 기술 선정 문서에는 Tailwind `4.1.x`가 적혀 있지만 실제 의존성은 `3.4.19`다.
- 상태관리 원문 문서는 도입 검토 문서지만, 실제 코드는 React Query를 이미 사용 중이다.
