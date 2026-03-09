# Backend DevOps 모니터링 핸드오프 런북

백엔드 서비스 운영 관측 기준을 DevOps에 전달하기 위한 문서.

## 범위

- 포함: 애플리케이션 레이어 지표/로그/알람 기준, 장애 대응 순서
- 제외: 클라우드 리소스 구축 절차, IaC/Terraform 설계 상세

## 1) 공통 상황 인지 기준

- API p95/p99 지연 급증
- 5xx 비율 급증
- DB 커넥션 풀 사용률 급증
- Redis 타임아웃/에러율 증가
- 메시지 큐 backlog 증가

## 2) 전달해야 하는 핵심 지표

- HTTP: `RPS`, `p95`, `p99`, `5xx rate`
- DB: `active/idle connections`, `slow query count`, `lock wait`
- Redis: `ops/sec`, `evicted keys`, `rejected connections`, `latency`
- Queue: `consumer lag`, `retry/dead letter count`
- JVM: `heap usage`, `GC pause`, `thread pool saturation`

## 3) 알람 임계치 예시

- 5분 평균 `5xx rate > 3%`
- 10분 동안 `p95 > 1.5s`
- DB active connection > 80% 5분 지속
- Redis timeout 발생률 > 1% 5분 지속

## 4) 장애 대응 핸드오프 포맷

- 장애 제목
- 사용자 영향 범위
- 최초 감지 시각 / 감지 지표
- 현재 추정 원인
- 즉시 조치 내역
- 백엔드 팀 요청 사항
- 다음 업데이트 시각

## 5) 연계 문서

- [`[BE]-Redis-캐시-장애-패턴-모니터링-런북`]([BE]-Redis-캐시-장애-패턴-모니터링-런북)
- [`[Runbook]-비동기-이벤트드리븐-관측-운영-가이드`]([Runbook]-비동기-이벤트드리븐-관측-운영-가이드)
- [`[Tech-Specs]-사용자-이벤트-수집(User-Activity)-운영-런북`]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-운영-런북)

## 6) TODO

- 서비스별 알람 임계치 수치 확정
- 대시보드 URL 정리
- 온콜 연락 체계 최신화
