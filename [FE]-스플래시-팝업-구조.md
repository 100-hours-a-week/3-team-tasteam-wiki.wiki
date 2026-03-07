# [FE] 스플래시 팝업 구조

홈 진입 시 보이는 이벤트 스플래시 팝업 구조를 정리한다. 데이터는 메인 API 응답의 `splashEvent`에서 온다.

## 책임 분리

- `entities/main`: `SplashEventDto` 같은 데이터 타입
- `widgets/splash-popup`: 팝업 UI 렌더링
- `pages/home`: API 호출, 오늘 하루 보지 않기, 라우팅 처리

## 동작 흐름

1. `HomePage` 마운트
2. `GET /api/v1/main` 호출
3. 응답에 `splashEvent`가 있으면 localStorage 확인
4. `splash-popup-dismissed-date`가 오늘 날짜와 다르면 팝업 오픈
5. 사용자는 이벤트 이동, 하루 숨김, 닫기 중 하나를 선택

## localStorage 키

- 키: `splash-popup-dismissed-date`
- 값: `new Date().toDateString()`

## 메모

- 팝업이 안 뜨는 문제는 API 응답에 `splashEvent`가 없거나, localStorage가 이미 오늘 날짜로 저장된 경우가 많다.
- 공지/이벤트 API 명세와 메인 API 응답 구조를 같이 보는 편이 빠르다.
