## 1. 배경 / 문제 상황

WebSocket + STOMP 기반 채팅 기능 구현 중,

STOMP `CONNECT` 단계에서 ChannelInterceptor를 통해 JWT 인증 후 `Principal`을 세팅했으나,

`@MessageMapping` 메시지 핸들러 단계에서 `principal == null` 이 되는 이슈가 발생했습니다.

### 원인 요약

- ChannelInterceptor 내부에서는 `accessor.setUser(principal)`로 Principal이 정상 세팅됨
- 하지만 Spring 메시징 파이프라인에서 `MessageHeader`가 immutable 상태로 생성되어
    
    Interceptor에서 수정한 user 정보가 실제 메시지 핸들러까지 전달되지 않음
    
- 그 결과 SEND 시점에 `Principal` 유실 → 메시지 전송 거부

---

## 2. 개선 방안 후보

현재 구조를 기준으로 아래 2가지 방안을 고민 중입니다.

---

### 2-1. MessageHeader를 mutable로 유지 (단기 해결책)

### 개요

ChannelInterceptor에서 Header를 mutable 상태로 유지하여

Interceptor에서 설정한 `Principal`이 실제 MessageHeader에 반영되도록 처리

```java
accessor.setLeaveMutable(true);
accessor.setUser(principal);
```

### 장점

- 구조 변경 최소화 (WebSocket 설정 변경 없음)
- 기존 STOMP CONNECT 기반 인증 로직 그대로 유지 가능
- 빠른 문제 해결 가능 (개발 일정 영향 최소)

### 단점 / 리스크

- Spring 메시징 파이프라인의 immutable 설계 의도를 우회
- Header 변조 가능성 증가 (유지보수/확장 시 사이드 이펙트 우려)
- 구조적으로 기술 부채가 남음
- 프레임워크 내부 동작을 잘 모르는 팀원이 수정 시 리스크

---

### 2-2. Handshake 단계에서 Principal 확정

### 개요

WebSocket Handshake 단계에서 JWT 인증을 수행하고,

HandshakeHandler에서 `Principal`을 확정하여 이후 모든 STOMP 메시지에 자동 주입되도록 구조 변경

```java
@Overrideprotected PrincipaldetermineUser(...) {return memberPrincipal;
}
```

### 장점

- Spring이 의도한 WebSocket 인증 구조와 일치
- MessageHeader immutable 정책과 충돌 없음
- `@MessageMapping`에서 Principal null 구조적으로 방지
- 장기적으로 구조 안정성/유지보수성 우수
- 멀티 인스턴스/브로커(Kafka/Redis) 확장 시 구조 변경 최소

### 단점 / 트레이드오프

- WebSocketConfig 수정 필요 (HandshakeInterceptor / HandshakeHandler 추가)
- 연결 단위 인증 → 토큰 만료 시 기존 연결 유지 문제
- 인증 실패 시 WebSocket 연결 자체가 실패 → 세밀한 에러 핸들링 어려움
- 구현 난이도 및 리팩토링 비용 발생

---

## 3. PL 피드백 요청 사항

---

1. 단기 일정 상 방안 A 적용 후 추후 리팩토링 전략이 괜찮을지,
    
    혹은 지금 단계에서 방안 B로 구조를 바로 가져가는 것이 더 나을지 피드백 받고싶습니다. 
    
2. 해당 트러블 슈팅을 포폴에 가져갈 수 있도록 자세히 문서화 해보는 것이 유의미할 지,
    
    트러블 슈팅에만 집중하는 것이 나을지 궁금합니다.