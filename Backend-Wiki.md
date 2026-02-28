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
- [\[BE\]-Code-스타일-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Code-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[BE\]-도메인-계약-테스트-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B3%84%EC%95%BD-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[BE\]-Repository-테스트-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Repository-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[BE\]-테스트-픽스처-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%94%BD%EC%8A%A4%EC%B2%98-%EC%BB%A8%EB%B2%A4%EC%85%98)

#### API
- [\[BE-‐-API\]-API-명세서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- [\[BE-‐-API\]-API-설계-문서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C)
- [\[BE-‐-API\]-API-설계-컨벤션-인터페이스-규약](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EC%84%A4%EA%B3%84-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%EA%B7%9C%EC%95%BD)

#### ADR
- [\[BE-‐-ADR\]-API-에러-예외-처리-표준화](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-ADR%5D-API-%EC%97%90%EB%9F%AC-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%ED%91%9C%EC%A4%80%ED%99%94)
- [\[BE-‐-ADR\]-이미지(파일)-도메인-설계-의사결정-문서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-ADR%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80%28%ED%8C%8C%EC%9D%BC%29-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84-%EC%9D%98%EC%82%AC%EA%B2%B0%EC%A0%95-%EB%AC%B8%EC%84%9C)

#### 설계/아키텍처
- [\[BE\]-멀티-모듈-아키택처](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%EB%A9%80%ED%8B%B0-%EB%AA%A8%EB%93%88-%EC%95%84%ED%82%A4%ED%83%9D%EC%B2%98)
- [\[BE\]-비동기-설계-테크-스펙-초안](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%84%A4%EA%B3%84-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99-%EC%B4%88%EC%95%88)
- [\[BE\]-Redis-Late-Limiter-설계](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Redis-Late-Limiter-%EC%84%A4%EA%B3%84)
- [\[BE\]-AI-리뷰-분석-배치-파이프라인-설계](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-AI-%EB%A6%AC%EB%B7%B0-%EB%B6%84%EC%84%9D-%EB%B0%B0%EC%B9%98-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EC%84%A4%EA%B3%84)
- [\[BE-FE\]-이미지-랜더링-작업-개선-사항](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-FE%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%9E%9C%EB%8D%94%EB%A7%81-%EC%9E%91%EC%97%85-%EA%B0%9C%EC%84%A0-%EC%82%AC%ED%95%AD)

#### 테스트/성능
- [\[BE\]-AI-분석-요청-부하-테스트-제안서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-AI-%EB%B6%84%EC%84%9D-%EC%9A%94%EC%B2%AD-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A0%9C%EC%95%88%EC%84%9C)
- [\[BE\]-쿼리-성능-최적화-개선-작업-대상-목록](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%EC%BF%BC%EB%A6%AC-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94-%EA%B0%9C%EC%84%A0-%EC%9E%91%EC%97%85-%EB%8C%80%EC%83%81-%EB%AA%A9%EB%A1%9D)

#### 리팩토링/작업 리스트
- [\[BE\]-리팩토링-작업-대상-리스트](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%EC%9E%91%EC%97%85-%EB%8C%80%EC%83%81-%EB%A6%AC%EC%8A%A4%ED%8A%B8)

#### 트러블슈팅/로그
- [\[BE\]-트러블-슈팅-기록](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-%EA%B8%B0%EB%A1%9D)
- [\[BE\]-트러블슈팅-로그](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

<br />

### [Tech-Specs] 도메인 테크 스펙

#### 핵심 도메인
- [\[Tech-Specs\]-인증(Auth)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%B8%EC%A6%9D%28Auth%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-회원(Member)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%ED%9A%8C%EC%9B%90%28Member%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-음식점(Restaurant)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%8C%EC%8B%9D%EC%A0%90%28Restaurant%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-리뷰(Review)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%A6%AC%EB%B7%B0%28Review%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-음식점·리뷰(Restaurant·Review)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%8C%EC%8B%9D%EC%A0%90%C2%B7%EB%A6%AC%EB%B7%B0%28Restaurant%C2%B7Review%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-추천(Recommendation)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%B6%94%EC%B2%9C%28Recommendation%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-검색(Search)-도메인-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B2%80%EC%83%89%28Search%29-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-그룹-하위그룹(그룹가입)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B7%B8%EB%A3%B9-%ED%95%98%EC%9C%84%EA%B7%B8%EB%A3%B9%28%EA%B7%B8%EB%A3%B9%EA%B0%80%EC%9E%85%29)
- [\[Tech-Specs\]-그룹‐서브그룹(Group‐Subgroup)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B7%B8%EB%A3%B9%E2%80%90%EC%84%9C%EB%B8%8C%EA%B7%B8%EB%A3%B9%28Group%E2%80%90Subgroup%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-채팅(Chat)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%B1%84%ED%8C%85%28Chat%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-알림(Notification)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%95%8C%EB%A6%BC%28Notification%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-이벤트-공지(Event-Notice)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B3%B5%EC%A7%80%28Event-Notice%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-파일(File)-도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%ED%8C%8C%EC%9D%BC%28File%29-%EB%8F%84%EB%A9%94%EC%9D%B8)
- [\[Tech-Specs\]-분석(Analytics)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%B6%84%EC%84%9D%28Analytics%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-사용자-이벤트-수집(User-Activity)-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%88%98%EC%A7%91%28User-Activity%29-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)

#### 아키텍처/플랫폼
- [\[Tech-Specs\]-비동기(Async)-아키택처-설계](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%B9%84%EB%8F%99%EA%B8%B0%28Async%29-%EC%95%84%ED%82%A4%ED%83%9D%EC%B2%98-%EC%84%A4%EA%B3%84)
- [\[Tech-Specs\]-이벤트-드리븐-아키텍처-설계](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%93%9C%EB%A6%AC%EB%B8%90-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84)
- [\[Tech-Specs\]-메시지-큐(Message-Queue)-모듈-테크-스펙](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%81%90%28Message-Queue%29-%EB%AA%A8%EB%93%88-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [\[Tech-Specs\]-Flyway-사용-가이드](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-Flyway-%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)
- [\[Tech-Specs\]-Flyway-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-Flyway-%EC%BB%A8%EB%B2%A4%EC%85%98)

<br />

### [Troubleshooting] 트러블슈팅

#### 검색/쿼리
- [\[Troubleshooting\] RestaurantQueryRepositoryImpl - Map.of() NullPointerException](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20RestaurantQueryRepositoryImpl%20-%20Map.of%28%29%20NullPointerException)
- [\[Troubleshooting\] SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20SearchService%20-%20%EA%B2%80%EC%83%89%20%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC%20%EB%B0%8F%20%EA%B7%B8%EB%A3%B9%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
- [\[Troubleshooting\]-검색-히스토리-및-그룹-검색-쿼리-트러블슈팅](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EB%B0%8F-%EA%B7%B8%EB%A3%B9-%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
- [\[Troubleshooting\] SearchService - 검색 히스토리 중복 레코드 문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20SearchService%20-%20%EA%B2%80%EC%83%89%20%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC%20%EC%A4%91%EB%B3%B5%20%EB%A0%88%EC%BD%94%EB%93%9C%20%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\]-SearchService-‐-검색-히스토리-중복-레코드-문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-SearchService-%E2%80%90-%EA%B2%80%EC%83%89-%ED%9E%88%EC%8A%A4%ED%86%A0%EB%A6%AC-%EC%A4%91%EB%B3%B5-%EB%A0%88%EC%BD%94%EB%93%9C-%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\] 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20API%20%EC%BB%A4%EB%84%A5%EC%85%98%20%ED%92%80%20%EA%B3%A0%EA%B0%88%20%28REQUIRES_NEW%EB%A1%9C%202%EB%B0%B0%20%EC%BB%A4%EB%84%A5%EC%85%98%20%EC%A0%90%EC%9C%A0%29)
- [\[Troubleshooting\]-검색-API-커넥션-풀-고갈-문제-개선](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EA%B2%80%EC%83%89-API-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C-%EA%B0%9C%EC%84%A0)
- [\[Troubleshooting\] 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도) - 2026-02-07](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%201%EB%8B%A8%EA%B3%84-2%EB%8B%A8%EA%B3%84%20%EB%B9%84%EA%B5%90%20%28TRGM%20%2B%20%EC%9C%A0%EC%82%AC%EB%8F%84%29%20-%202026-02-07)
- [\[Troubleshooting\] 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인) - 2026-02-07](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%EC%8B%A4%ED%96%89%EA%B3%84%ED%9A%8D%20%EB%B9%84%EA%B5%90%20%28%EC%84%9C%EB%B8%8C%EC%BF%BC%EB%A6%AC%20vs%20%EC%A1%B0%EC%9D%B8%29%20-%202026-02-07)
- [\[Troubleshooting\] 검색 쿼리 전략 보고서 - 2026-02-08](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EA%B2%80%EC%83%89%20%EC%BF%BC%EB%A6%AC%20%EC%A0%84%EB%9E%B5%20%EB%B3%B4%EA%B3%A0%EC%84%9C%20-%202026-02-08)
- [\[Troubleshooting\] SearchQueryRepositoryTest 트러블슈팅 로그 - 2026-02-08](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20SearchQueryRepositoryTest%20%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%20%EB%A1%9C%EA%B7%B8%20-%202026-02-08)

#### 이미지/파일
- [\[Troubleshooting\] Member 프로필 이미지 저장 후 조회 실패 문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20Member%20%ED%94%84%EB%A1%9C%ED%95%84%20%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%A0%80%EC%9E%A5%20%ED%9B%84%20%EC%A1%B0%ED%9A%8C%20%EC%8B%A4%ED%8C%A8%20%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\]-Member-프로필-이미지-저장-후-조회-실패-문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Member-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%80%EC%9E%A5-%ED%9B%84-%EC%A1%B0%ED%9A%8C-%EC%8B%A4%ED%8C%A8-%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\]-이미지-업로드-500-에러-및-상세-조회-시-URL-Null-반환-이슈-해결](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-500-%EC%97%90%EB%9F%AC-%EB%B0%8F-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C-%EC%8B%9C-URL-Null-%EB%B0%98%ED%99%98-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0)
- [\[Troubleshooting\] 이미지 정리 배치 작업](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%A0%95%EB%A6%AC%20%EB%B0%B0%EC%B9%98%20%EC%9E%91%EC%97%85)
- [\[Troubleshooting\] 이미지 최적화 배치 작업 트러블슈팅](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%B5%9C%EC%A0%81%ED%99%94%20%EB%B0%B0%EC%B9%98%20%EC%9E%91%EC%97%85%20%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)

#### DB/JPA
- [\[Troubleshooting\] Hibernate SEQUENCE 시퀀스 이름 불일치 문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20Hibernate%20SEQUENCE%20%EC%8B%9C%ED%80%80%EC%8A%A4%20%EC%9D%B4%EB%A6%84%20%EB%B6%88%EC%9D%BC%EC%B9%98%20%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\]-Hibernate-SEQUENCE-시퀀스-이름-불일치-문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Hibernate-SEQUENCE-%EC%8B%9C%ED%80%80%EC%8A%A4-%EC%9D%B4%EB%A6%84-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\] Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20Enum%20%EC%88%98%EC%A0%95%20%EC%8B%9C%20CHECK%20%EC%A0%9C%EC%95%BD%20%EC%9E%90%EB%8F%99%20%EB%B0%98%EC%98%81%EC%9D%B4%20%EC%95%88%20%EB%90%98%EB%8D%98%20%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\] JPA Auditing Bean 중복 등록 문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20JPA%20Auditing%20Bean%20%EC%A4%91%EB%B3%B5%20%EB%93%B1%EB%A1%9D%20%EB%AC%B8%EC%A0%9C)
- [\[Troubleshooting\]-JPA-Auditing-Bean-중복-등록-문제](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-JPA-Auditing-Bean-%EC%A4%91%EB%B3%B5-%EB%93%B1%EB%A1%9D-%EB%AC%B8%EC%A0%9C)

#### 테스트/빌드
- [\[Troubleshooting\] 병렬 테스트에서 Mockito Bean 충돌](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EB%B3%91%EB%A0%AC%20%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C%20Mockito%20Bean%20%EC%B6%A9%EB%8F%8C)
- [\[Troubleshooting\] Testcontainers 테스트 속도 개선](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20Testcontainers%20%ED%85%8C%EC%8A%A4%ED%8A%B8%20%EC%86%8D%EB%8F%84%20%EA%B0%9C%EC%84%A0)
- [\[Troubleshooting\]-Testcontainers-테스트-속도-개선](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Testcontainers-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0)

#### 인프라/환경/설정
- [\[Troubleshooting\] Docker 컨테이너에서 EC2 IAM Role 자격증명 조회 실패 (IMDSv2 Hop Limit)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20Docker%20%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%EC%97%90%EC%84%9C%20EC2%20IAM%20Role%20%EC%9E%90%EA%B2%A9%EC%A6%9D%EB%AA%85%20%EC%A1%B0%ED%9A%8C%20%EC%8B%A4%ED%8C%A8%20%28IMDSv2%20Hop%20Limit%29)
- [\[Troubleshooting\] S3StorageClient - AWSCredentialsProvider 빈 누락](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20S3StorageClient%20-%20AWSCredentialsProvider%20%EB%B9%88%20%EB%88%84%EB%9D%BD)
- [\[Troubleshooting\] Controller Docs Interface 구현 시 @Valid 제약 조건 충돌](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20Controller%20Docs%20Interface%20%EA%B5%AC%ED%98%84%20%EC%8B%9C%20%40Valid%20%EC%A0%9C%EC%95%BD%20%EC%A1%B0%EA%B1%B4%20%EC%B6%A9%EB%8F%8C)
- [\[Troubleshooting\]-Controller Docs Interface 구현 시 @Valid 제약 조건 충돌](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-Controller%20Docs%20Interface%20%EA%B5%AC%ED%98%84%20%EC%8B%9C%20%40Valid%20%EC%A0%9C%EC%95%BD%20%EC%A1%B0%EA%B1%B4%20%EC%B6%A9%EB%8F%8C)
- [\[Troubleshooting\] SecurityConfig CGLIB + DevTools 클래스로더 충돌](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20SecurityConfig%20CGLIB%20%2B%20DevTools%20%ED%81%B4%EB%9E%98%EC%8A%A4%EB%A1%9C%EB%8D%94%20%EC%B6%A9%EB%8F%8C)

#### 채팅/알림
- [\[Troubleshooting\]-WebSocket-STOMP-채팅에서-Principal-null-이슈-해결](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-WebSocket-STOMP-%EC%B1%84%ED%8C%85%EC%97%90%EC%84%9C-Principal-null-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0)
- [\[Troubleshooting\]-채팅-프로필-이미지-이미지-메시지-URL-만료-이슈](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D-%EC%B1%84%ED%8C%85-%ED%94%84%EB%A1%9C%ED%95%84-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%A9%94%EC%8B%9C%EC%A7%80-URL-%EB%A7%8C%EB%A3%8C-%EC%9D%B4%EC%8A%88)
- [\[Troubleshooting\] 알림 비동기 아키텍처 전환 - Spring 빈 생성 오류 2건](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTroubleshooting%5D%20%EC%95%8C%EB%A6%BC%20%EB%B9%84%EB%8F%99%EA%B8%B0%20%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%20%EC%A0%84%ED%99%98%20-%20Spring%20%EB%B9%88%20%EC%83%9D%EC%84%B1%20%EC%98%A4%EB%A5%98%202%EA%B1%B4)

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

- [\[BE\]-Code-스타일-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Code-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[Common\]-커밋-·-브랜치-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BCommon%5D-%EC%BB%A4%EB%B0%8B-%C2%B7-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[BE\]-도메인-계약-테스트-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B3%84%EC%95%BD-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[BE\]-Repository-테스트-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Repository-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [\[BE\]-테스트-픽스처-컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%94%BD%EC%8A%A4%EC%B2%98-%EC%BB%A8%EB%B2%A4%EC%85%98)

<br />

## ERD

- [\[ERD\]-ERD-설계서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-ERD-%EC%84%A4%EA%B3%84%EC%84%9C)
- [\[ERD\]-테이블-정의서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C)
- [\[ERD\]-테이블-정의서-설계-규약-및-작성-가이드](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C-%EC%84%A4%EA%B3%84-%EA%B7%9C%EC%95%BD-%EB%B0%8F-%EC%9E%91%EC%84%B1-%EA%B0%80%EC%9D%B4%EB%93%9C)

<br />

## API

- [\[BE-‐-API\]-API-명세서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- [\[BE-‐-API\]-API-설계-문서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C)
- [\[BE-‐-API\]-API-설계-컨벤션-인터페이스-규약](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE-%E2%80%90-API%5D-API-%EC%84%A4%EA%B3%84-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%EA%B7%9C%EC%95%BD)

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
