# Tasteam - Backend Wiki

### [🍽️ Tasteam 서비스 바로가기](여기에_서비스_URL_삽입)
#### [ -> Backend Repository](https://github.com/100-hours-a-week/3-team-tasteam-be)


> ### “If it’s not documented, it doesn’t exist.”
>
>“문서화되지 않았다면, 존재하지 않는 것이다.”

<br/>

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정

스프린트 | 기간 | 백엔드 개발 포커스 | 핵심 목적
-- | -- | -- | --
스프린트 1 | 2026.01.19 ~ 01.30 | 핵심 도메인 구축, 기본 API, 인증/권한 | MVP 동작 가능 상태
스프린트 2 | 2026.02.09 ~ 02.27 | 그룹 기반 추천 로직, 데이터 활용, 성능 개선 | 추천 서비스로서 가치 확보
스프린트 3 | 2026.03.09 ~ 03.20 | 개인화 추천, 반복 방지 로직, 운영 준비 | 완성도 및 확장성 확보



<br />

## 컨벤션 룰

### [ 🛠 Code 스타일 컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-Code-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%BB%A8%EB%B2%A4%EC%85%98)


###  [ 🧵 커밋 · 브랜치 컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BCommon%5D-%EC%BB%A4%EB%B0%8B-%C2%B7-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%BB%A8%EB%B2%A4%EC%85%98)

<br />

## 트러블 슈팅
### [BE 트러블 슈팅 기록](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BBE%5D-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%A1%9C%EA%B7%B8)

<br />

## ERD

### [ERD 설계 문서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-ERD-%EC%84%A4%EA%B3%84%EC%84%9C)

<br />

## API

[API 설계 문서](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C)



## 도메인 테크 스펙
 
- [인증 도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%B8%EC%A6%9D(Auth)-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [회원 도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%ED%9A%8C%EC%9B%90(Member)-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [음식점-리뷰 도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%9D%8C%EC%8B%9D%EC%A0%90%C2%B7%EB%A6%AC%EB%B7%B0(Restaurant%C2%B7Review)-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [그룹-하위그룹 도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EA%B7%B8%EB%A3%B9-%ED%95%98%EC%9C%84%EA%B7%B8%EB%A3%B9(%EA%B7%B8%EB%A3%B9%EA%B0%80%EC%9E%85))
- [채팅 도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%B1%84%ED%8C%85(Chat)-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [알림 도메인](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BTech-Specs%5D-%EC%95%8C%EB%A6%BC(Notification)-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99)
- [검색 도메인](/net/com)
- [배치 도메인](/net/com)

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