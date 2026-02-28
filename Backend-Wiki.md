# Tasteam - Backend Wiki

### [🍽️ Tasteam 서비스 바로가기](여기에_서비스_URL_삽입)
#### [ -> Backend Repository](https://github.com/100-hours-a-week/3-team-tasteam-be)


> ### “If it’s not documented, it doesn’t exist.”
>
>“문서화되지 않았다면, 존재하지 않는 것이다.”

<br/>

## 목차
> - [문서 맵](#문서-맵)
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 문서 맵

<details>
<summary><b>문서 맵 펼치기</b></summary>

### [BE] 문서

#### 컨벤션/규약
- [[[BE]-Code-스타일-컨벤션]]
- [[[BE]-도메인-계약-테스트-컨벤션]]
- [[[BE]-Repository-테스트-컨벤션]]
- [[[BE]-테스트-픽스처-컨벤션]]

#### API
- [[[BE-‐-API]-API-명세서]]
- [[[BE-‐-API]-API-설계-문서]]
- [[[BE-‐-API]-API-설계-컨벤션-인터페이스-규약]]

#### ADR
- [[[BE-‐-ADR]-API-에러-예외-처리-표준화]]
- [[[BE-‐-ADR]-이미지(파일)-도메인-설계-의사결정-문서]]

#### 설계/아키텍처
- [[[BE]-멀티-모듈-아키택처]]
- [[[BE]-비동기-설계-테크-스펙-초안]]
- [[[BE]-Redis-Late-Limiter-설계]]
- [[[BE]-AI-리뷰-분석-배치-파이프라인-설계]]
- [[[BE-FE]-이미지-랜더링-작업-개선-사항]]

#### 테스트/성능
- [[[BE]-AI-분석-요청-부하-테스트-제안서]]
- [[[BE]-쿼리-성능-최적화-개선-작업-대상-목록]]

#### 리팩토링/작업 리스트
- [[[BE]-리팩토링-작업-대상-리스트]]

#### 트러블슈팅/로그
- [[[BE]-트러블-슈팅-기록]]
- [[[BE]-트러블슈팅-로그]]

<br />

### [Tech-Specs] 도메인 테크 스펙

#### 핵심 도메인
- [[[Tech-Specs]-인증(Auth)-테크-스펙]]
- [[[Tech-Specs]-회원(Member)-테크-스펙]]
- [[[Tech-Specs]-음식점(Restaurant)-테크-스펙]]
- [[[Tech-Specs]-리뷰(Review)-테크-스펙]]
- [[[Tech-Specs]-음식점·리뷰(Restaurant·Review)-테크-스펙]]
- [[[Tech-Specs]-추천(Recommendation)-테크-스펙]]
- [[[Tech-Specs]-검색(Search)-도메인-테크-스펙]]
- [[[Tech-Specs]-검색-(Search)-도메인-테크-스팩]]
- [[[Tech-Specs]-그룹-하위그룹(그룹가입)]]
- [[[Tech-Specs]-그룹‐서브그룹(Group‐Subgroup)-테크-스펙]]
- [[[Tech-Specs]-채팅(Chat)-테크-스펙]]
- [[[Tech-Specs]-알림(Notification)-테크-스펙]]
- [[[Tech-Specs]-파일(File)-도메인]]
- [[[Tech-Specs]-분석(Analytics)-테크-스펙]]

#### 아키텍처/플랫폼
- [[[Tech-Specs]-비동기(Async)-아키택처-설계]]
- [[[Tech-Specs]-이벤트-드리븐-아키텍처-설계]]

<br />

### [Troubleshooting] 트러블슈팅

#### 검색/쿼리
- [[[Troubleshooting] RestaurantQueryRepositoryImpl - Map.of() NullPointerException]]
- [[[Troubleshooting] SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅]]
- [[[Troubleshooting]-검색-히스토리-및-그룹-검색-쿼리-트러블슈팅]]
- [[[Troubleshooting] SearchService - 검색 히스토리 중복 레코드 문제]]
- [[[Troubleshooting]-SearchService-‐-검색-히스토리-중복-레코드-문제]]
- [[[Troubleshooting] 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유)]]
- [[[Troubleshooting]-검색-API-커넥션-풀-고갈-문제-개선]]
- [[[Troubleshooting] 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도) - 2026-02-07]]
- [[[Troubleshooting] 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인) - 2026-02-07]]
- [[[Troubleshooting] 검색 쿼리 전략 보고서 - 2026-02-08]]
- [[[Troubleshooting] SearchQueryRepositoryTest 트러블슈팅 로그 - 2026-02-08]]

#### 이미지/파일
- [[[Troubleshooting] Member 프로필 이미지 저장 후 조회 실패 문제]]
- [[[Troubleshooting]-Member-프로필-이미지-저장-후-조회-실패-문제]]
- [[[Troubleshooting]-이미지-업로드-500-에러-및-상세-조회-시-URL-Null-반환-이슈-해결]]
- [[[Troubleshooting] 이미지 정리 배치 작업]]
- [[[Troubleshooting] 이미지 최적화 배치 작업 트러블슈팅]]

#### DB/JPA
- [[[Troubleshooting] Hibernate SEQUENCE 시퀀스 이름 불일치 문제]]
- [[[Troubleshooting]-Hibernate-SEQUENCE-시퀀스-이름-불일치-문제]]
- [[[Troubleshooting] Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제]]
- [[[Troubleshooting] JPA Auditing Bean 중복 등록 문제]]
- [[[Troubleshooting]-JPA-Auditing-Bean-중복-등록-문제]]

#### 테스트/빌드
- [[[Troubleshooting] 병렬 테스트에서 Mockito Bean 충돌]]
- [[[Troubleshooting] Testcontainers 테스트 속도 개선]]
- [[[Troubleshooting]-Testcontainers-테스트-속도-개선]]

#### 인프라/환경/설정
- [[[Troubleshooting] Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)]]
- [[[Troubleshooting] S3StorageClient - AWSCredentialsProvider 빈 누락]]
- [[[Troubleshooting] Controller Docs Interface 구현 시 @Valid 제약 조건 충돌]]
- [[[Troubleshooting]-Controller Docs Interface 구현 시 @Valid 제약 조건 충돌]]
- [[[Troubleshooting] SecurityConfig CGLIB + DevTools 클래스로더 충돌]]

#### 채팅/알림
- [[[Troubleshooting]-WebSocket-STOMP-채팅에서-Principal-null-이슈-해결]]
- [[[Troubleshooting]-채팅-프로필-이미지-이미지-메시지-URL-만료-이슈]]
- [[[Troubleshooting] 알림 비동기 아키텍처 전환 - Spring 빈 생성 오류 2건]]

<br />

</details>

## 개발 일정

스프린트 | 기간 | 백엔드 개발 포커스 | 핵심 목적
-- | -- | -- | --
스프린트 1 | 2026.01.19 ~ 01.30 | 핵심 도메인 구축, 기본 API, 인증/권한 | MVP 동작 가능 상태
스프린트 2 | 2026.02.09 ~ 02.27 | 그룹 기반 추천 로직, 데이터 활용, 성능 개선 | 추천 서비스로서 가치 확보
스프린트 3 | 2026.03.09 ~ 03.20 | 개인화 추천, 반복 방지 로직, 운영 준비 | 완성도 및 확장성 확보

<br />

## 컨벤션 룰

- [[[BE]-Code-스타일-컨벤션]]
- [[[Common]-커밋-·-브랜치-컨벤션]]
- [[[BE]-도메인-계약-테스트-컨벤션]]
- [[[BE]-Repository-테스트-컨벤션]]
- [[[BE]-테스트-픽스처-컨벤션]]

<br />

## ERD

- [[[ERD]-ERD-설계서]]
- [[[ERD]-테이블-정의서]]
- [[[ERD]-테이블-정의서-설계-규약-및-작성-가이드]]

<br />

## API

- [[[BE-‐-API]-API-명세서]]
- [[[BE-‐-API]-API-설계-문서]]
- [[[BE-‐-API]-API-설계-컨벤션-인터페이스-규약]]

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |
