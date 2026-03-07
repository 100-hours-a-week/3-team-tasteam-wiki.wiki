# [FE] 디자인 시스템 컴포넌트 레지스트리

컴포넌트를 어디서 가져오고 어떻게 프로젝트 안으로 들여오는지 정리한다. 이 페이지는 전체 목록을 그대로 복제하는 대신, 실제 사용 규칙과 찾는 경로를 남기는 데 집중한다.

## shadcn/ui

- 공식 문서: [shadcn components](https://ui.shadcn.com/docs/components)
- 프로젝트 사용 원칙: `shared/ui` 래퍼만 외부에 노출
- FE에서 많이 쓰는 계열:
  - 폼: `button`, `input`, `textarea`, `select`, `checkbox`, `radio-group`, `switch`, `input-otp`
  - 레이아웃: `dialog`, `sheet`, `drawer`, `tabs`, `accordion`, `popover`, `dropdown-menu`
  - 데이터 표시: `card`, `badge`, `table`, `pagination`, `skeleton`, `progress`, `tooltip`, `sonner`
- 추가할 때는 바로 화면에서 쓰지 않고 `shared/ui` 표준 API를 먼저 만든다.

## React Bits

- 외부 레지스트리: `@react-bits/*`
- 역할: 애니메이션, 배경 효과, 모션 컴포넌트
- 사용 원칙:
  - 기본 선택은 `TS-TW`
  - 내부 구현 경로에 두고 `shared/ui` 래퍼를 거친다.
  - 과한 모션보다 정보 위계, 피드백, 진입 전환에 필요한 정도만 쓴다.
  - `transform`, `opacity` 중심으로 잡고 레이아웃 리플로우를 피한다.

## 실제 선택 기준

- 기본 UI와 접근성은 shadcn/ui 우선
- 특수 모션이나 배경 효과는 React Bits 보조
- 도메인에 묶이는 화면 컴포넌트는 `shared/ui`가 아니라 `features`, `widgets`, `entities`로 보낸다.

## 원문 위치

- `docs/디자인-시스템/shadcn-컴포넌트-목록.md`
- `docs/디자인-시스템/react-bits-컴포넌트-목록.md`

원문에는 더 긴 목록이 있고, 이 위키 페이지는 실제 선택 기준만 남긴다.
