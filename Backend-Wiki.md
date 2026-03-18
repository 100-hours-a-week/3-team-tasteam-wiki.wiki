# Tasteam - Backend Wiki

### [🍽️ Tasteam 서비스 바로가기](https://tasteam.kr)
#### [ -> Backend Repository](https://github.com/100-hours-a-week/3-team-tasteam-be)

<br />

## 목차

> - [스프린트](#스프린트)
> - [도메인 테크 스팩](#도메인-테크-스팩)
> - [트러블슈팅 문서](#트러블슈팅-문서)
> - [ERD 및 테이블 정의서](#erd-및-테이블-정의서)
> - [API](#api)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [컨벤션 룰](#컨벤션-룰)
> - [참여자](#참여자)

<br />

## 스프린트

스프린트 | 기간 | 백엔드 개발 포커스 | 핵심 목적
-- | -- | -- | --
스프린트 1 | 2026.01.19 ~ 01.30 | 핵심 도메인 구축, 기본 API, 인증/권한 | MVP 동작 가능 상태
스프린트 2 | 2026.02.09 ~ 02.27 | 그룹 기반 추천 로직, 데이터 활용, 성능 개선 | 추천 서비스로서 가치 확보
스프린트 3 | 2026.03.09 ~ 03.20 | 개인화 추천, 반복 방지 로직, 운영 준비 | 완성도 및 확장성 확보

<br />

## 도메인 테크 스팩

| 링크 | 문세 제목 |
|---|---|
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%AC%B8%EC%84%9C-%EB%A7%A4%ED%95%91%ED%91%9C%28%EC%9B%90%EB%B3%B8-%EB%B3%B5%EC%82%AC%EB%B3%B8%29) | 문서 매핑표(원본-복사본) |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%B8%EC%A6%9D%28Auth%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 인증(Auth) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%ED%9A%8C%EC%9B%90%28Member%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 회원(Member) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%8C%EC%8B%9D%EC%A0%90%28Restaurant%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 음식점(Restaurant) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%A6%AC%EB%B7%B0%28Review%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 리뷰(Review) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%8C%EC%8B%9D%EC%A0%90%C2%B7%EB%A6%AC%EB%B7%B0%28Restaurant%C2%B7Review%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 음식점·리뷰(Restaurant·Review) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%B6%94%EC%B2%9C%28Recommendation%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 추천(Recommendation) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B2%80%EC%83%89%28Search%29-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 검색(Search) 도메인 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B7%B8%EB%A3%B9-%ED%95%98%EC%9C%84%EA%B7%B8%EB%A3%B9%28%EA%B7%B8%EB%A3%B9%EA%B0%80%EC%9E%85%29) | 그룹-하위그룹(그룹가입) |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B7%B8%EB%A3%B9%E2%80%90%EC%84%9C%EB%B8%8C%EA%B7%B8%EB%A3%B9%28Group%E2%80%90Subgroup%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 그룹-서브그룹(Group-Subgroup) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%B1%84%ED%8C%85%28Chat%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 채팅(Chat) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%95%8C%EB%A6%BC%28Notification%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 알림(Notification) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B3%B5%EC%A7%80%28Event-Notice%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 이벤트-공지(Event-Notice) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%ED%8C%8C%EC%9D%BC%28File%29-%EB%8F%84%EB%A9%94%EC%9D%B8) | 파일(File) 도메인 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%B6%84%EC%84%9D%28Analytics%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 분석(Analytics) 테크 스펙 |
| [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%88%98%EC%A7%91%28User-Activity%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) | 사용자 이벤트 수집(User-Activity) 테크 스펙 |

<br />

## 트러블슈팅 문서

### 트러블슈팅 로그

- [트러블슈팅 로그](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

### 최근 추가

- [LettuceConnectionFactory is STOPPING 오류](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-LettuceConnectionFactory-is-STOPPING-%EC%98%A4%EB%A5%98)
- [검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-%EC%A0%84%EB%9E%B5-EXPLAIN-%EB%B6%84%EC%84%9D-MV-SINGLE-PASS-%EC%84%A4%EA%B3%84)
- [검색 쿼리 구현본 EXPLAIN 검증](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%EA%B5%AC%ED%98%84%EB%B3%B8-EXPLAIN-%EA%B2%80%EC%A6%9D)
- [Hibernate 파생 삭제와 INSERT 순서 역전 문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Hibernate-%ED%8C%8C%EC%83%9D-%EC%82%AD%EC%A0%9C%EC%99%80-INSERT-%EC%88%9C%EC%84%9C-%EC%97%AD%EC%A0%84-%EB%AC%B8%EC%A0%9C)
- [어드민 SPA ES 모듈 격리로 인한 크로스 파일 참조 오류](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%96%B4%EB%93%9C%EB%AF%BC-SPA-ES-%EB%AA%A8%EB%93%88-%EA%B2%A9%EB%A6%AC%EB%A1%9C-%EC%9D%B8%ED%95%9C-%ED%81%AC%EB%A1%9C%EC%8A%A4-%ED%8C%8C%EC%9D%BC-%EC%B0%B8%EC%A1%B0-%EC%98%A4%EB%A5%98)
- [Reverse Geocode 엔드포인트 성능 개선](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Reverse-Geocode-%EC%97%94%EB%93%9C%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)

### 트러블슈팅 맵

<details>
<summary>열고 닫기</summary>

| [식별번호](링크) | 트러블 슈팅 문서 제목 | 날짜 | 책임자 |
|---|---|---|---|
| [AP-012-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-findHotRestaurants-%EB%B3%91%EB%AA%A9-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%BF%BC%EB%A6%AC-%EC%B5%9C%EC%A0%81%ED%99%94) | findHotRestaurants 병목 분석 및 쿼리 최적화 | 2026.03.19 | Devon |
| [SQ-013-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-fetchGroups-%EB%B3%91%EB%AA%A9-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%B5%9C%EC%A0%81%ED%99%94) | fetchGroups 병목 분석 및 최적화 | 2026.03.18 | Devon |
| [AP-011-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-알림-아웃박스-원자성-결함-수정-및-알림-중복-경로-제거) | 알림 아웃박스 원자성 결함 수정 및 알림 중복 경로 제거 | 2026.03.15 | Devon |
| [AP-010-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-%EC%BA%90%EC%8B%9C-%EC%A0%95%EA%B5%90%ED%99%94-%EB%B0%8F-%EA%B3%A0%EB%8F%84%ED%99%94-Round-3) | 메인 섹션 캐시 정교화 트러블슈팅 로그 (Round 3) | 2026.03.14 | Devon |
| [AP-009-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-API-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-Round-2) | 메인 API 성능 최적화 로그 Round 2 | 2026.03.14 | Devon |
| [SQ-012-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-500-PostgreSQL-NULL-%EC%BB%A4%EC%84%9C-%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0-%ED%83%80%EC%9E%85-%EC%B6%94%EB%A1%A0-%EC%8B%A4%ED%8C%A8) | 검색 500 - PostgreSQL NULL 커서 파라미터 타입 추론 실패 | 2026.03.13 | Devon |
| [TS-004-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Spring-테스트-컨텍스트-분리-MockitoBean-과다-선언) | Spring 테스트 컨텍스트 분리 - @MockitoBean 과다 선언 | 2026.03.13 | Devon |
| [AP-008-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%A9%94%EC%9D%B8-API-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%A1%9C%EA%B7%B8) | 메인 API 성능 최적화 로그 | 2026.03.09 | Devon |
| [SQ-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%9D%B4%EC%8A%88-%EC%A0%95%EB%A6%AC) | 검색 API 최적화 이슈 정리 | 2026.03.08 | Devon |
| [DB-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Hibernate-6-ST_DWithin-%EC%A1%B0%EA%B1%B4%EC%8B%9D-%EC%B2%98%EB%A6%AC-%EB%AC%B8%EC%A0%9C) | Hibernate 6 ST_DWithin 조건식 처리 문제 | 2026.03.08 | Devon |
| [TS-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%B9%84%EB%8F%99%EA%B8%B0-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AF%B8%EC%BB%A4%EB%B0%8B-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A1%B0%ED%9A%8C-%EB%AC%B8%EC%A0%9C) | 비동기 테스트 미커밋 데이터 조회 문제 | 2026.03.08 | Devon |
| [CH-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%B1%84%ED%8C%85-%EA%B5%AC%EB%8F%85-%EC%8A%A4%EB%A0%88%EB%93%9C-OOM-%EB%B3%B5%EA%B5%AC) | 채팅 구독 스레드 OOM 복구 | 2026.03.08 | Devon |
| [SQ-002-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EB%B3%91%EB%AA%A9-%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EC%A0%95%EB%A6%AC) | 검색 API 병목 포인트 정리 | 2026.03.08 | Devon |
| [OB-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%8A%A4%ED%85%8C%EC%9D%B4%EC%A7%95-%EA%B4%80%EC%B8%A1-%EC%A7%80%ED%91%9C-%EC%88%98%EC%A7%91-%EC%A4%91%EB%8B%A8-%EB%B3%B5%EA%B5%AC) | 스테이징 관측 지표 수집 중단 복구 | 2026.03.07 | Devon |
| [DB-002-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-User-Activity-Outbox-%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%B3%B5%EA%B5%AC) | User Activity Outbox 스키마 불일치 복구 | 2026.03.07 | Devon |
| [AP-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Spring-%EA%B8%B0%EB%8F%99-%EC%8B%A4%ED%8C%A8-%EB%B3%B5%EA%B5%AC) | Spring 기동 실패 복구 | 2026.03.07 | Devon |
| [OB-002-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Redis-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%A7%80%ED%91%9C-%ED%95%B4%EC%84%9D-%EA%B0%80%EC%9D%B4%EB%93%9C) | Redis 모니터링 지표 해석 가이드 | 2026.03.06 | Devon |
| [AP-002-01]([Troubleshooting]-좋아요-동시성-및-타임스탬프-정합성-이슈-처리) | 좋아요 동시성 및 타임스탬프 정합성 이슈 처리 | 2026.03.02 | Devon |
| [CH-002-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%B1%84%ED%8C%85-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%A9%94%EC%8B%9C%EC%A7%80-URL-%EB%A7%8C%EB%A3%8C-%EC%9D%B4%EC%8A%88) | 채팅 프로필 이미지/이미지 메시지 URL 만료 이슈 | 2026.02.22 | Sei |
| [CH-003-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-WebSocket-STOMP-%EC%B1%84%ED%8C%85%EC%97%90%EC%84%9C-Principal-null-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0) | WebSocket/STOMP 채팅에서 Principal null 이슈 해결 | 2026.02.20 | Sei |
| [IM-001-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%B0%B0%EC%B9%98-%EC%9E%91%EC%97%85-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85) | 이미지 최적화 배치 작업 트러블슈팅 | 2026.02.15 | Devon |
| [IM-002-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%95%EB%A6%AC-%EB%B0%B0%EC%B9%98-%EC%9E%91%EC%97%85) | 이미지 정리 배치 작업 | 2026.02.15 | Devon |
| [TS-002-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EB%B3%91%EB%A0%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C-Mockito-Bean-%EC%B6%A9%EB%8F%8C) | 병렬 테스트에서 Mockito Bean 충돌 | 2026.02.15 | Devon |
| [SQ-003-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%EC%A0%84%EB%9E%B5%20%EB%B9%84%EA%B5%90%20%EB%B3%B4%EA%B3%A0%EC%84%9C) | 검색 쿼리 전략 비교 보고서 | 2026.02.15 | Devon |
| [SQ-004-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%EC%8B%A4%ED%96%89%EA%B3%84%ED%9A%8D%20%EB%B9%84%EA%B5%90%20%28%EC%84%9C%EB%B8%8C%EC%BF%BC%EB%A6%AC%20vs%20%EC%A1%B0%EC%9D%B8%29) | 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인) | 2026.02.15 | Devon |
| [SQ-005-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%201%EB%8B%A8%EA%B3%84-2%EB%8B%A8%EA%B3%84%20%EB%B9%84%EA%B5%90%20%28TRGM%20%2B%20%EC%9C%A0%EC%82%AC%EB%8F%84%29) | 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도) | 2026.02.15 | Devon |
| [AP-003-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SecurityConfig-CGLIB-%2B-DevTools-%ED%81%B4%EB%9E%98%EC%8A%A4%EB%A1%9C%EB%8D%94-%EC%B6%A9%EB%8F%8C) | SecurityConfig CGLIB + DevTools 클래스로더 충돌 | 2026.02.15 | Devon |
| [SQ-006-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SearchService-%E2%80%90-%EA%B2%80%EC%83%89-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EC%A4%91%EB%B3%B5-%EB%A0%88%EC%BD%94%EB%93%9C-%EB%AC%B8%EC%A0%9C) | SearchService - 검색 히스토리 중복 레코드 문제 | 2026.02.15 | Devon |
| [SQ-007-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SearchService---%EA%B2%80%EC%83%89-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EB%B0%8F-%EA%B7%B8%EB%A3%B9-%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85) | SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅 | 2026.02.15 | Devon |
| [SQ-008-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20SearchQueryRepositoryTest%20%EC%BF%BC%EB%A6%AC%20%ED%83%80%EC%9E%85%20%EC%98%A4%EB%A5%98%20%EC%A0%95%EB%A6%AC) | SearchQueryRepositoryTest 쿼리 타입 오류 정리 | 2026.02.15 | Devon |
| [IM-003-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-S3StorageClient---AWSCredentialsProvider-%EB%B9%88-%EB%88%84%EB%9D%BD) | S3StorageClient - AWSCredentialsProvider 빈 누락 | 2026.02.15 | Devon |
| [SQ-009-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-RestaurantQueryRepositoryImpl---Map.of%28%29-NullPointerException) | RestaurantQueryRepositoryImpl - Map.of() NullPointerException | 2026.02.15 | Devon |
| [DB-003-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Hibernate-SEQUENCE-%EC%8B%9C%ED%80%80%EC%8A%A4-%EC%9D%B4%EB%A6%84-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%AC%B8%EC%A0%9C) | Hibernate SEQUENCE 시퀀스 이름 불일치 문제 | 2026.02.15 | Devon |
| [DB-004-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Enum-%EC%88%98%EC%A0%95-%EC%8B%9C-CHECK-%EC%A0%9C%EC%95%BD-%EC%9E%90%EB%8F%99-%EB%B0%98%EC%98%81%EC%9D%B4-%EC%95%88-%EB%90%98%EB%8D%98-%EB%AC%B8%EC%A0%9C) | Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제 | 2026.02.15 | Devon |
| [AP-004-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Controller-Docs-Interface-%EA%B5%AC%ED%98%84-%EC%8B%9C-%40Valid-%EC%A0%9C%EC%95%BD-%EC%A1%B0%EA%B1%B4-%EC%B6%A9%EB%8F%8C) | Controller Docs Interface 구현 시 @Valid 제약 조건 충돌 | 2026.02.15 | Devon |
| [SQ-010-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C-%EA%B0%9C%EC%84%A0) | 검색 API 커넥션 풀 고갈 문제 개선 | 2026.02.13 | Devon |
| [SQ-011-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EA%B3%A0%EA%B0%88-%28REQUIRES_NEW%EB%A1%9C-2%EB%B0%B0-%EC%BB%A4%EB%84%A5%EC%85%98-%EC%A0%90%EC%9C%A0%29) | 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유) | 2026.02.13 | Devon |
| [TS-003-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Testcontainers-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0) | Testcontainers 테스트 속도 개선 | 2026.02.13 | Devon |
| [IM-004-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Member-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%80%EC%9E%A5-%ED%9B%84-%EC%A1%B0%ED%9A%8C-%EC%8B%A4%ED%8C%A8-%EB%AC%B8%EC%A0%9C) | Member 프로필 이미지 저장 후 조회 실패 문제 | 2026.02.13 | Devon |
| [DB-005-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-JPA-Auditing-Bean-%EC%A4%91%EB%B3%B5-%EB%93%B1%EB%A1%9D-%EB%AC%B8%EC%A0%9C) | JPA Auditing Bean 중복 등록 문제 | 2026.02.13 | Devon |
| [AP-007-01]([Troubleshooting]-개발계-리뷰-AI-분석-미실행) | 개발계 리뷰 AI 분석 미실행 | 2026.02.11 | Devon |
| [IM-005-01](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-500-%EC%97%90%EB%9F%AC-%EB%B0%8F-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C-%EC%8B%9C-URL-Null-%EB%B0%98%ED%99%98-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0) | 이미지 업로드 500 에러 및 상세 조회 시 URL Null 반환 이슈 해결 | 2026.02.10 | Sei |
| [DB-007-01]([Troubleshooting]-SQL-Init-데이터-유실-트러블-슈팅) | SQL Init 데이터 유실 트러블 슈팅 | 2026.01.30 | Jian |
| [AP-006-01]([Troubleshooting]-Swagger-UI-로그인-리다이렉트-트러블-슈팅) | Swagger UI 로그인 리다이렉트 트러블 슈팅 | 2026.01.24 | Jian |
| [DB-006-01]([Troubleshooting]-BigDecimal-정밀도-스케일-트러블-슈팅) | BigDecimal 정밀도/스케일 트러블슈팅 | 2026.01.22 | Jian |
| [DB-008-01]([Troubleshooting]-PostGIS-확장-검색-테이블-세팅) | PostGIS 확장 + 검색 테이블 세팅 | 2026.01.22 | Jian |
| [AP-005-01]([Troubleshooting]-OAuth2-인증-요청-쿠키-역직렬화-실패) | OAuth2 인증 요청 쿠키 역직렬화 실패 | 2026.01.22 | Devon |

</details>

<br />

## ERD 및 테이블 정의서

| 구분 | 문서 | 링크 |
|---|---|---|
| ERD | ERD 설계 컨벤션 / 도메인 설계 가이드 | [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBackend%5D-ERD-%EC%84%A4%EA%B3%84--%EA%B7%9C%EC%95%BD-%EB%B0%8F-%EC%BB%A8%EB%B2%A4%EC%85%98-%EB%AC%B8%EC%84%9C) |
| ERD | Tasteam ERD (ERDCloud) | [바로가기](https://www.erdcloud.com/d/TXZ3CApePpKwEyacT) |
| 테이블 정의서 | 설계 규약 및 작성 가이드 | [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%84%A4%EA%B3%84-%EA%B7%9C%EC%95%BD-%EB%B0%8F-%EC%9E%91%EC%84%B1-%EA%B0%80%EC%9D%B4%EB%93%9C) |
| 테이블 정의서 | Tasteam 테이블 정의서 (Wiki) | [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C) |
| SQL | SQL | [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-SQL) |

<br />

## API

- [API 명세서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- [API 설계 문서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C)
- [API 설계 컨벤션 인터페이스 규약](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EC%84%A4%EA%B3%84-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%EA%B7%9C%EC%95%BD)

<br />

## 배포 환경 및 CI/CD 파이프라인

- [배포 (Docker, ECR, CodeDeploy, CI-CD)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%EB%B0%B0%ED%8F%AC-%28Docker%2C-ECR%2C-CodeDeploy%2C-CI-CD%29)
- [현재 상태 기준 배포 운영 런북](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%ED%98%84%EC%9E%AC-%EC%83%81%ED%83%9C-%EA%B8%B0%EC%A4%80-%EB%B0%B0%ED%8F%AC-%EC%9A%B4%EC%98%81-%EB%9F%B0%EB%B6%81)

<br />

## 코드 품질 관리 도구

| 도구 | 적용 위치 | 용도 |
|------|-------------|------|
| Spotless | `build.gradle`, `.husky/pre-commit` | Java 포맷 강제(`spotlessApply`, `spotlessCheck`) |
| Checkstyle | `build.gradle`, `config/checkstyle/*` | 네이버 룰 기반 스타일/정적 규칙 검사 |
| JaCoCo | `build.gradle`, `app-api/build.gradle` | 테스트 커버리지 리포트 생성 + 최소 커버리지 검증 |
| SpotBugs + FindSecBugs | `app-api/build.gradle`, `.github/workflows/ci-cd-full.yml` | 잠재 버그/보안 취약 패턴 정적 분석 |
| Java Test Fixtures | `app-api/build.gradle`, `src/testFixtures/java` | 공용 테스트 픽스처 모듈화 및 재사용 |

### 로컬 점검 명령

```bash
./gradlew spotlessCheck
./gradlew checkstyleMain checkstyleTest
./gradlew test jacocoTestReport jacocoTestCoverageVerification
./gradlew :app-api:spotbugsMain
```

### CI 기준

- `ci-quick-check`: feature/hotfix 브랜치에서 `build -x test` 중심 빠른 검증
- `ci-cd-full`: PR 기준 테스트 + SpotBugs 보안 분석 + 리포트 아티팩트 업로드
- `security-daily`: CodeQL 정기 보안 스캔
<br />

## 컨벤션 룰

- [Code 스타일 컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Code-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [Common 커밋 · 브랜치 컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BCommon%5D-%EC%BB%A4%EB%B0%8B-%C2%B7-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [테스트 컨벤션 맵]([BE]-테스트-컨벤션-맵)

<br />

## 참여자

| Sei.Jang | Devon.woo | Gayeon Lee |
|---|---|---|
| <img src="https://github.com/Y0unse0.png" width="128" alt="Y0unse0" /> | <img src="https://github.com/ImGdevel.png" width="128" alt="ImGdevel" /> | <img src="https://github.com/GY102912.png" width="128" alt="GY102912" /> |
| [@Y0unse0](https://github.com/Y0unse0) | [@ImGdevel](https://github.com/ImGdevel)  | [@GY102912](https://github.com/GY102912) |
| Backend | Backend | Backend |
