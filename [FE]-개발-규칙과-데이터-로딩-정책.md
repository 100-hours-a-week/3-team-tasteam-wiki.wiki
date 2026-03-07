# [FE] 개발 규칙과 데이터 로딩 정책

FE 구현에서 자주 부딪히는 규칙만 남겼다. 파일을 어디 둘지, 로딩 전 상태를 어떻게 보여줄지, 더미 데이터를 써도 되는지 같은 판단 기준을 빠르게 보는 용도다.

## 레이어 분리 규칙

- `app`: 앱 부트스트랩, 라우팅, 전역 Provider
- `pages`: 라우팅 단위 화면
- `widgets`: 큰 UI 블록
- `features`: 사용자 액션 중심 기능
- `entities`: 도메인 데이터, 상태, API
- `shared`: 전역 공용 리소스

## 파일 위치 규칙

- 페이지는 `src/pages/<page>/`
- 위젯은 `src/widgets/<widget>/`
- 기능은 `src/features/<feature>/`
- 엔티티는 `src/entities/<entity>/`
- 공용 UI는 `src/shared/ui/`

## 스타일링 규칙

- 페이지, 위젯, 기능, 엔티티 스타일은 CSS Modules 우선
- 전역 스타일은 `src/shared/styles/global.css`
- 공용 UI는 토큰과 variant를 우선 사용

## 네이밍 규칙

- 폴더는 `kebab-case`
- 컴포넌트는 `PascalCase`
- 스타일 파일은 `<Component>.module.css`

## 데이터 로딩 정책

- 더미 데이터는 남기지 않는다.
- 첫 렌더는 비어 있어도 되지만 레이아웃 골조는 유지한다.
- API 성공 시 실제 데이터로 교체한다.
- API 실패 시 문맥에 맞는 기본값이나 빈 상태를 보여준다.
- 로딩 구간은 스켈레톤을 기본으로 둔다.

## CLS 기준

- 로딩 전과 로딩 후 레이아웃 높이가 크게 달라지지 않게 한다.
- 이미지, 카드, 리스트는 예약 공간을 둔다.
- 빈 상태와 에러 상태를 같은 톤으로 섞지 않는다.

## 구조 검증

- `npm run check:fsd`로 레이어 역의존과 deep import를 막는다.
- `entities`는 퍼블릭 API import만 허용한다.
- 공용 UI는 `shared/ui`를 통하고, shadcn 내부 구현 경로를 외부 레이어에서 직접 쓰지 않는다.
