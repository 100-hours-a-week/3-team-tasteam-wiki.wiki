# [FE] 번들 최적화 가이드

원문 가이드와 현재 `vite.config.ts` 상태를 묶어서 본 문서다. 현재 FE는 이미 `manualChunks`를 일부 적용 중이고, 남은 최적화는 라우트 스플리팅과 무거운 컴포넌트 지연 로드 쪽에 가깝다.

## 현재 상태

- `manualChunks`로 `vendor-react`, `vendor-radix`, `vendor-firebase`, `vendor-utils`를 분리한다.
- Firebase SDK는 여전히 초기 번들에 영향을 줄 수 있다.
- 라우트 기반 lazy loading은 더 밀어붙일 여지가 있다.

## 우선순위

1. 라우트 기반 코드 스플리팅
2. 무거운 위젯과 차트 지연 로드
3. 번들 분석으로 중복 의존성 정리
4. 이미지, 폰트, Skeleton 개선을 기존 성능 문서와 같이 검토

## 확인 포인트

- 첫 진입 화면에서 꼭 필요한 코드만 싣는지
- `lucide-react`를 개별 import 하는지
- 차트, 캐러셀, 무거운 위젯이 첫 청크를 키우지 않는지
- Firebase, Sentry 같은 운영 도구가 초기 렌더를 지나치게 막지 않는지

## 같이 보는 문서

- [성능 최적화 전략]([FE]---성능-최적화-전략)
- [Troubleshooting-FE-Layout-Shift-문제]([Troubleshooting]-FE-Layout-Shift-문제)
