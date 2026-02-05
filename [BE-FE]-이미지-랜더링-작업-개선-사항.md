# 이미지 렌더링 전략 (검증·정리본)

이 문서는 제공된 초안을 **검증/보완**하여 하나의 실행 가능한 전략으로 정리한 것입니다.
목표는 **LCP 단축**, **메인 스레드 디코딩 비용 최소화**, **GPU/메모리 압박 방지**, **CLS 최소화**입니다.

---

## 0) 한 줄 요약

"작은 파일을, 필요한 해상도로, 필요한 순간에만, 레이아웃 영향 없이 로드한다."

---

## 1) 전송(Delivery) 최적화

### 1.1 최신 포맷 사용 (권장 순서)

- **사진/썸네일**: AVIF → WebP → JPEG
- **아이콘/로고**: SVG
- **JPEG XL**: **지원 환경이 제한적**이므로 일반 웹에서는 우선순위 낮음

권장 방식:

```html
<picture>
  <source srcset="hero.avif" type="image/avif" />
  <source srcset="hero.webp" type="image/webp" />
  <img src="hero.jpg" alt="Hero" />
</picture>
```

**검증/보완 포인트**

- AVIF는 압축 효율이 매우 높지만 **디코딩 비용이 더 비쌀 수 있음**. 저사양/구형 WebView에서는 WebP를 우선 고려.
- JPEG XL은 최신 브라우저에서 기본 지원이 넓지 않으므로 **실전에서 fallback 전제**가 필요.

### 1.2 압축 전략

- 도구: MozJPEG, Squoosh, Sharp
- 기법: Chroma subsampling(4:2:0)
- 품질 자동화: SSIM/Butteraugli 기반 품질 타깃팅

### 1.3 적절한 해상도 제공 (Responsive Images)

불필요한 다운스케일은 **CPU 낭비 + LCP 악화**.

```html
<img
  src="card-800.webp"
  srcset="card-400.webp 400w, card-800.webp 800w, card-1200.webp 1200w"
  sizes="(max-width: 600px) 90vw, 400px"
  alt=""
/>
```

### 1.4 CDN 최적화

- Image CDN: Cloudinary, Imgix, Akamai Image Manager
- 자동 리사이징, 포맷 변환, DPR 대응

**검증/보완 포인트**

- **Brotli는 이미지 파일에 효과가 거의 없음**(이미 압축된 바이너리). 텍스트 자산에만 의미 있음.
- HTTP/3는 네트워크 조건 개선에 도움이 될 수 있으나 **이미지 자체 최적화보다 우선순위 낮음**.

---

## 2) 로딩 전략

### 2.1 Lazy Loading

```html
<img src="img.webp" loading="lazy" decoding="async" />
```

- `loading="lazy"`: 뷰포트 근접 시 로딩
- `decoding="async"`: 렌더링 블로킹 완화 (브라우저가 지원 시)

**주의**: LCP 이미지에 `loading="lazy"`를 사용하면 LCP가 악화됨.

### 2.2 Preload (LCP 이미지)

```html
<link rel="preload" as="image" href="/hero.avif" fetchpriority="high" />
```

- LCP 개선에 직접적 영향
- **정말 LCP인 이미지에만 적용**해야 네트워크 경쟁을 피할 수 있음

### 2.3 Blur-up / LQIP

저해상도 → 고해상도 교체로 **체감 속도 개선**.

---

## 3) 렌더링 & 레이아웃 안정화

### 3.1 정확한 사이즈 지정

```html
<img src="img.webp" width="800" height="600" />
```

또는:

```css
.image {
  aspect-ratio: 4 / 3;
}
```

- CLS 방지 + 레이아웃 계산 감소

### 3.2 Sprite / Icon 전략

- SVG Sprite: 아이콘 다수
- CSS Sprite: 레거시 환경

### 3.3 Offscreen 이미지 지연 렌더

- IntersectionObserver 기반 커스텀 전략 가능
- `content-visibility: auto`는 지원 환경 확인 필요

---

## 4) GPU / 메모리 관점

### 4.1 큰 이미지 회피

- 4K 이상 이미지는 모바일 GPU 메모리에 부담
- 텍스처 업로드 비용 큼

### 4.2 애니메이션 GIF 금지

대안:

- MP4/WebM (10~20배 작음)
- APNG (투명도 필요 시)

---

## 5) 서버/백엔드 관점

### 5.1 캐싱 전략

- `Cache-Control: public, max-age=31536000, immutable`
- `ETag` / `Last-Modified`

### 5.2 HTTP/2 멀티플렉싱

- 스프라이트 의존도 감소
- 단, **이미지 요청 수가 많아도 우선순위는 여전히 이미지 자체 최적화가 더 큼**

---

## 6) 고급 기법

- Progressive JPEG: 점진적 표시
- Content-aware cropping: 핵심 영역 유지
- DPR-aware serving: Retina 대응
- Client Hints (DPR, Width, Save-Data)
  - **서버 응답에 `Accept-CH` 필요**
  - CDNs와 결합 시 효과적

---

## 7) 성능 영향도 (실무 체감 기준)

1. 포맷 전환 (AVIF/WebP)
2. Responsive images (srcset)
3. Lazy loading (LCP 제외)
4. LCP 이미지 preload
5. 정확한 width/height 지정
6. CDN 이미지 최적화
7. 압축 튜닝

---

## 8) React SPA vs 모바일 WebView

### 8.1 React SPA (웹)

**우선순위**

- LCP 이미지 preload + `fetchpriority="high"`
- srcset/sizes 제공
- CLS 방지

**주의할 점**

- `src`를 state로 늦게 설정하면 요청 지연
- 큰 이미지를 CSS background로 쓰면 preload 어려움

### 8.2 모바일 WebView

**우선순위**

- 해상도 강제 제한 (화면폭 \* DPR 이내)
- WebP 우선 (AVIF 디코딩 비용 고려)
- 화면 밖 이미지 DOM 제거(가상화)

**추가 고려**

- GPU/메모리 제한
- Chromium 버전 편차
- `content-visibility` 등 최신 속성 지원 여부

---

## 9) 실무 적용 체크리스트

- LCP 이미지는 preload + `fetchpriority=high`
- LCP 이미지는 `loading="lazy"` 금지
- 모든 이미지에 width/height 또는 aspect-ratio 지정
- srcset/sizes로 해상도 분기
- WebView는 해상도 상한 필수
- GIF는 MP4/WebM으로 대체

---

## 10) 검증/정정 사항 요약

- **Brotli는 이미지 최적화에 거의 영향 없음** (텍스트 자산 전용)
- **JPEG XL 지원 범위 제한** → 보조 포맷으로만 고려
- **AVIF는 압축 효율은 최고지만 디코딩 비용은 더 큼**
- **LCP 이미지에 Lazy Loading 적용 금지**
