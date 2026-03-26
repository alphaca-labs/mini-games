# 사다리타기 (Ladder Game) — UI 디자인 가이드

> 파티 게임 느낌! 밝고 활기찬 컬러. 친구들과 둘러앉아 폰으로 하는 분위기.

---

## 1. 컬러 팔레트

### Primary Colors

| 이름 | HEX | 용도 |
|------|-----|------|
| **Surface** | `#FAFBFF` | 페이지 배경 |
| **Card BG** | `#FFFFFF` | 카드/패널 배경 |
| **Border Light** | `#E5E7EB` | 구분선, 입력 필드 테두리 |
| **Text Primary** | `#1F2937` | 주요 텍스트 |
| **Text Secondary** | `#6B7280` | 보조 텍스트, 플레이스홀더 |

### Accent Colors (참가자 컬러 — 최대 8명)

| 인덱스 | 이름 | HEX | 밝은 배경 (0.12 opacity) |
|--------|------|-----|--------------------------|
| 1 | **Coral** | `#FF6B6B` | `rgba(255,107,107,0.12)` |
| 2 | **Ocean** | `#4ECDC4` | `rgba(78,205,196,0.12)` |
| 3 | **Sunny** | `#FFD93D` | `rgba(255,217,61,0.12)` |
| 4 | **Lavender** | `#A78BFA` | `rgba(167,139,250,0.12)` |
| 5 | **Mint** | `#34D399` | `rgba(52,211,153,0.12)` |
| 6 | **Peach** | `#FB923C` | `rgba(251,146,60,0.12)` |
| 7 | **Sky** | `#38BDF8` | `rgba(56,189,248,0.12)` |
| 8 | **Rose** | `#F472B6` | `rgba(244,114,182,0.12)` |

> 참가자별 컬러는 이름 태그, 경로 하이라이트, 결과 카드에 사용

### UI Action Colors

| 이름 | HEX | 용도 |
|------|-----|------|
| **Primary Button** | `#6C5CE7` | "사다리 만들기", "전체 결과 보기" |
| **Primary Hover** | `#5A4BD6` | |
| **Primary Active** | `#4C3FC5` | |
| **Secondary Button** | `#F3F4F6` | "다시 만들기", 보조 액션 |
| **Secondary Text** | `#4B5563` | |
| **Secondary Hover** | `#E5E7EB` | |
| **Ladder Line** | `#CBD5E1` | 사다리 세로줄/가로줄 기본 |
| **Ladder Active** | (참가자 컬러 사용) | 경로 하이라이트 |
| **Result Hidden BG** | `#F3F4F6` | 결과 가림 배경 |

---

## 2. 타이포그래피

| 요소 | 폰트 | 사이즈 | Weight | 비고 |
|------|------|--------|--------|------|
| **페이지 타이틀** | `'Nunito', sans-serif` | `32px` | `800` | |
| **섹션 제목** (설정 단계) | `'Nunito', sans-serif` | `18px` | `700` | "참가자 설정", "결과 입력" |
| **참가자 이름 태그** | `'Nunito', sans-serif` | `14px` | `700` | 사다리 위/아래 표시 |
| **입력 필드** | `'Nunito', sans-serif` | `15px` | `600` | |
| **버튼 텍스트** | `'Nunito', sans-serif` | `15px` | `700` | |
| **결과 텍스트** | `'Nunito', sans-serif` | `16px` | `700` | 결과 카드 안 |
| **스테퍼 숫자** | `'Nunito', sans-serif` | `24px` | `800` | 참가자 수 표시 |
| **안내 텍스트** | `'Nunito', sans-serif` | `13px` | `600` | 작은 힌트 텍스트 |

**폰트 로딩:**
```html
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;700;800&display=swap" rel="stylesheet">
```

---

## 3. 레이아웃 & 간격

### 3.1 설정 화면

```
┌──────────────────────────────────────┐
│            🪜 사다리타기               │  padding-top: 32px
│                                      │
│  ┌──────────────────────────────┐   │
│  │  참가자 수        [ - ] 4 [ + ]│   │  스테퍼
│  └──────────────────────────────┘   │
│                                      │  gap: 20px
│  ┌──────────────────────────────┐   │
│  │  참가자 이름                    │   │
│  │  ┌────────┐ ┌────────┐       │   │  2열 그리드
│  │  │ 참가자1  │ │ 참가자2  │       │   │
│  │  ├────────┤ ├────────┤       │   │
│  │  │ 참가자3  │ │ 참가자4  │       │   │
│  │  └────────┘ └────────┘       │   │
│  └──────────────────────────────┘   │
│                                      │  gap: 20px
│  ┌──────────────────────────────┐   │
│  │  결과 입력                      │   │
│  │  ┌────────┐ ┌────────┐       │   │  2열 그리드
│  │  │ 당첨    │ │ 꽝      │       │   │
│  │  ├────────┤ ├────────┤       │   │
│  │  │ 커피 사기│ │ 설거지   │       │   │
│  │  └────────┘ └────────┘       │   │
│  └──────────────────────────────┘   │
│                                      │
│  ☐ 결과 숨기기                       │  toggle
│                                      │  gap: 24px
│  ┌──────────────────────────────┐   │
│  │       🪜 사다리 만들기!          │   │  CTA 버튼
│  └──────────────────────────────┘   │
└──────────────────────────────────────┘
```

### 3.2 사다리 화면

```
┌──────────────────────────────────────┐
│                                      │
│   [철수]  [영희]  [민수]  [지은]      │  참가자 이름 태그
│     │      │      │      │          │
│     ├──────┤      │      │          │  사다리 본체 (SVG/Canvas)
│     │      ├──────┤      │          │  (세로줄 + 가로줄)
│     │      │      ├──────┤          │
│     ├──────┤      │      │          │
│     │      │      ├──────┤          │
│     │      ├──────┤      │          │
│     │      │      │      │          │
│   [????] [????] [????] [????]       │  결과 (가려진 상태)
│                                      │
│  [ 전체 결과 보기 ]  [ 다시 만들기 ]    │  하단 버튼
│                                      │
└──────────────────────────────────────┘
```

### 치수 상세

| 요소 | 속성 | 값 |
|------|------|-----|
| **컨테이너** | `max-width` | `520px` |
| | `margin` | `0 auto` |
| | `padding` | `32px 20px` |
| **페이지 타이틀** | `margin-bottom` | `28px` |
| | `text-align` | `center` |
| **섹션 카드** | `padding` | `20px` |
| | `background` | `#FFFFFF` |
| | `border-radius` | `16px` |
| | `box-shadow` | `0 2px 8px rgba(0,0,0,0.06)` |
| | `margin-bottom` | `20px` |
| **스테퍼** | `height` | `48px` |
| | 버튼 크기 | `36px × 36px` |
| | 버튼 `border-radius` | `50%` |
| | 숫자 `min-width` | `48px` |
| **입력 필드 그리드** | `display` | `grid` |
| | `grid-template-columns` | `1fr 1fr` |
| | `gap` | `10px` |
| **입력 필드** | `height` | `44px` |
| | `padding` | `0 14px` |
| | `border` | `1.5px solid #E5E7EB` |
| | `border-radius` | `10px` |
| | `font-size` | `15px` |
| **사다리 영역** | `min-height` | `400px` (모바일: `320px`) |
| | `padding` | `0 16px` |
| **사다리 세로줄 간격** | — | 균등 분할 (`100% / (참가자수 - 1)`) |
| **사다리 선 두께 (기본)** | `stroke-width` | `3px` |
| **사다리 선 두께 (하이라이트)** | `stroke-width` | `5px` |
| **참가자 이름 태그** | `padding` | `6px 14px` |
| | `border-radius` | `20px` |
| | `min-width` | `52px` |
| | `text-align` | `center` |
| **결과 카드** | `padding` | `8px 14px` |
| | `border-radius` | `10px` |
| | `min-width` | `52px` |
| | `text-align` | `center` |
| **CTA 버튼** | `width` | `100%` |
| | `height` | `52px` |
| | `border-radius` | `14px` |
| **하단 버튼 영역** | `display` | `flex` |
| | `gap` | `10px` |
| | `margin-top` | `20px` |

---

## 4. 컴포넌트별 상세 스타일

### 4.1 입력 필드 (Input)

```css
.input-field {
  height: 44px;
  padding: 0 14px;
  border: 1.5px solid #E5E7EB;
  border-radius: 10px;
  background: #FFFFFF;
  font-family: 'Nunito', sans-serif;
  font-size: 15px;
  font-weight: 600;
  color: #1F2937;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}
.input-field::placeholder {
  color: #9CA3AF;
  font-weight: 600;
}
.input-field:focus {
  border-color: #6C5CE7;
  box-shadow: 0 0 0 3px rgba(108, 92, 231, 0.12);
}
.input-field:hover:not(:focus) {
  border-color: #D1D5DB;
}
```

### 4.2 스테퍼 (참가자 수 선택)

```css
.stepper {
  display: flex;
  align-items: center;
  gap: 4px;
}
.stepper-btn {
  width: 36px;
  height: 36px;
  border: none;
  border-radius: 50%;
  background: #F3F4F6;
  color: #4B5563;
  font-size: 20px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s ease, transform 0.1s ease;
}
.stepper-btn:hover {
  background: #E5E7EB;
}
.stepper-btn:active {
  background: #D1D5DB;
  transform: scale(0.92);
}
.stepper-btn:disabled {
  background: #F9FAFB;
  color: #D1D5DB;
  cursor: not-allowed;
  transform: none;
}
.stepper-value {
  min-width: 48px;
  text-align: center;
  font-family: 'Nunito', sans-serif;
  font-size: 24px;
  font-weight: 800;
  color: #1F2937;
}
```

### 4.3 토글 스위치 (결과 숨기기)

```css
.toggle-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  user-select: none;
}
.toggle-track {
  width: 44px;
  height: 24px;
  border-radius: 12px;
  background: #D1D5DB;
  position: relative;
  transition: background 0.25s ease;
}
.toggle-track.active {
  background: #6C5CE7;
}
.toggle-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #FFFFFF;
  position: absolute;
  top: 2px;
  left: 2px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
  transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}
.toggle-track.active .toggle-thumb {
  transform: translateX(20px);
}
.toggle-label {
  font-family: 'Nunito', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #4B5563;
}
```

### 4.4 버튼

#### Primary (CTA)

```css
.btn-primary {
  width: 100%;
  height: 52px;
  border: none;
  border-radius: 14px;
  background: #6C5CE7;
  color: #FFFFFF;
  font-family: 'Nunito', sans-serif;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s ease, transform 0.1s ease, box-shadow 0.15s ease;
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.25);
}
.btn-primary:hover {
  background: #5A4BD6;
  box-shadow: 0 6px 16px rgba(108, 92, 231, 0.35);
  transform: translateY(-1px);
}
.btn-primary:active {
  background: #4C3FC5;
  box-shadow: 0 2px 8px rgba(108, 92, 231, 0.2);
  transform: translateY(0);
}
.btn-primary:disabled {
  background: #C4B5FD;
  box-shadow: none;
  cursor: not-allowed;
  transform: none;
}
```

#### Secondary

```css
.btn-secondary {
  flex: 1;
  height: 44px;
  border: 1.5px solid #E5E7EB;
  border-radius: 10px;
  background: #FFFFFF;
  color: #4B5563;
  font-family: 'Nunito', sans-serif;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease;
}
.btn-secondary:hover {
  background: #F9FAFB;
  border-color: #D1D5DB;
}
.btn-secondary:active {
  background: #F3F4F6;
}
```

### 4.5 참가자 이름 태그 (사다리 상단)

```css
.name-tag {
  padding: 6px 14px;
  border-radius: 20px;
  font-family: 'Nunito', sans-serif;
  font-size: 14px;
  font-weight: 700;
  text-align: center;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  /* background와 color는 참가자 인덱스별 컬러 사용 */
  /* 예: 참가자1 → bg: rgba(255,107,107,0.12), color: #FF6B6B */
}
.name-tag:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}
.name-tag:active {
  transform: translateY(0);
}
.name-tag.completed {
  opacity: 0.5;
  cursor: default;
  transform: none;
  box-shadow: none;
}
```

### 4.6 결과 카드

#### 가려진 상태

```css
.result-card-hidden {
  padding: 8px 14px;
  border-radius: 10px;
  background: #F3F4F6;
  font-family: 'Nunito', sans-serif;
  font-size: 16px;
  font-weight: 700;
  color: #D1D5DB;
  text-align: center;
  min-width: 52px;
  /* "????" 텍스트 표시 */
}
```

#### 공개 상태 (플립 후)

```css
.result-card-revealed {
  padding: 8px 14px;
  border-radius: 10px;
  font-family: 'Nunito', sans-serif;
  font-size: 16px;
  font-weight: 700;
  text-align: center;
  min-width: 52px;
  /* background와 color는 매칭된 참가자의 accent color 사용 */
  /* 예: bg: rgba(255,107,107,0.12), color: #FF6B6B */
  animation: card-flip 0.5s ease-out;
}
```

### 4.7 사다리 (SVG/Canvas)

```css
/* SVG 기반 권장 */
.ladder-svg {
  width: 100%;
  min-height: 400px;
}

/* 세로줄 (기본) */
.ladder-vertical {
  stroke: #CBD5E1;
  stroke-width: 3;
  stroke-linecap: round;
}

/* 가로줄 (기본) */
.ladder-horizontal {
  stroke: #CBD5E1;
  stroke-width: 3;
  stroke-linecap: round;
}

/* 경로 하이라이트 */
.ladder-path-highlight {
  stroke-width: 5;
  stroke-linecap: round;
  /* stroke 색상은 참가자의 accent color */
  filter: drop-shadow(0 0 4px currentColor);
  opacity: 0;
}
.ladder-path-highlight.active {
  opacity: 1;
}
```

---

## 5. 상태별 스타일 요약

| 컴포넌트 | Default | Hover | Active | Disabled/Special |
|----------|---------|-------|--------|------------------|
| **입력 필드** | `border: #E5E7EB` | `border: #D1D5DB` | — | `focus: border #6C5CE7 + glow` |
| **스테퍼 버튼** | `bg: #F3F4F6` | `bg: #E5E7EB` | `bg: #D1D5DB, scale(0.92)` | `bg: #F9FAFB, color: #D1D5DB` |
| **Primary 버튼** | `bg: #6C5CE7` + shadow | `bg: #5A4BD6, translateY(-1px)` | `bg: #4C3FC5` | `bg: #C4B5FD, no shadow` |
| **Secondary 버튼** | `bg: #FFF, border: #E5E7EB` | `bg: #F9FAFB` | `bg: #F3F4F6` | — |
| **이름 태그** | accent bg + color | `translateY(-2px)` + shadow | `translateY(0)` | `.completed: opacity 0.5` |
| **결과 카드 (가림)** | `bg: #F3F4F6, color: #D1D5DB` | — | — | — |
| **결과 카드 (공개)** | accent bg + color + flip anim | — | — | — |
| **토글** | track `#D1D5DB` | — | — | `.active: track #6C5CE7` |

---

## 6. 애니메이션 가이드

### 6.1 경로 추적 (사다리 타기)

SVG `stroke-dashoffset` 애니메이션을 활용:

```css
.ladder-path-highlight {
  stroke-dasharray: var(--path-length);
  stroke-dashoffset: var(--path-length);
  transition: none;
}
.ladder-path-highlight.animating {
  animation: draw-path var(--duration, 2s) ease-in-out forwards;
}

@keyframes draw-path {
  to {
    stroke-dashoffset: 0;
  }
}
```

- **Duration:** `2s` (참가자 수에 따라 `1.5s ~ 2.5s` 조절)
- **Easing:** `ease-in-out`
- **효과:** 출발점에서 도착점까지 선이 그려지며 내려감
- **구현:** JS로 경로 total length 계산 → CSS custom property `--path-length` 설정

### 6.2 결과 카드 플립

```css
@keyframes card-flip {
  0% {
    transform: rotateX(90deg) scale(0.8);
    opacity: 0;
  }
  60% {
    transform: rotateX(-10deg) scale(1.05);
    opacity: 1;
  }
  100% {
    transform: rotateX(0deg) scale(1);
    opacity: 1;
  }
}
```

- **Duration:** `0.5s`
- **Easing:** `ease-out`
- **효과:** Y축 기준 플립 + 살짝 바운스

### 6.3 이름 태그 바운스 (선택 시)

```css
@keyframes tag-bounce {
  0% { transform: translateY(0); }
  30% { transform: translateY(-8px); }
  50% { transform: translateY(-4px); }
  70% { transform: translateY(-6px); }
  100% { transform: translateY(0); }
}
.name-tag.selected {
  animation: tag-bounce 0.5s ease-out;
}
```

- **Duration:** `0.5s`
- **효과:** 톡톡 튀는 느낌

### 6.4 화면 전환 (설정 → 사다리)

```css
@keyframes slide-out-left {
  to {
    transform: translateX(-30px);
    opacity: 0;
  }
}
@keyframes slide-in-right {
  from {
    transform: translateX(30px);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}
.screen-exit {
  animation: slide-out-left 0.3s ease-in forwards;
}
.screen-enter {
  animation: slide-in-right 0.3s ease-out forwards;
  animation-delay: 0.15s;
}
```

- **Duration:** exit `0.3s` + enter `0.3s` (overlap `0.15s`)
- **총 전환 시간:** `~0.45s`

### 6.5 전체 결과 동시 공개

모든 경로를 동시에 애니메이션 + 결과 카드 순차 플립:

```css
.result-card-revealed.staggered {
  animation: card-flip 0.5s ease-out forwards;
  animation-delay: calc(var(--index) * 150ms);
  opacity: 0;
}
```

- **경로 애니메이션:** 동시 시작 (`2s`)
- **결과 카드 플립:** 경로 완료 후 `150ms` 간격으로 순차 공개

### 6.6 사다리 생성 (가로줄 드로잉)

```css
@keyframes draw-rung {
  from {
    stroke-dashoffset: var(--rung-length);
    opacity: 0;
  }
  to {
    stroke-dashoffset: 0;
    opacity: 1;
  }
}
.ladder-horizontal.building {
  stroke-dasharray: var(--rung-length);
  animation: draw-rung 0.15s ease-out forwards;
  animation-delay: calc(var(--rung-index) * 40ms);
}
```

- **개별 Duration:** `0.15s`
- **Delay:** `40ms × index`
- **효과:** 사다리가 위에서 아래로 조립되는 느낌

---

## 7. 반응형 Breakpoint

### Breakpoints

| 이름 | 범위 | 설명 |
|------|------|------|
| **Mobile** | `< 480px` | 기본 (모바일 우선) |
| **Tablet** | `480px ~ 768px` | 넉넉한 간격 |
| **Desktop** | `> 768px` | 최대 너비 제한, 중앙 정렬 |

### 반응형 조정

```css
/* === Base (Mobile First) === */
.container {
  max-width: 520px;
  margin: 0 auto;
  padding: 24px 16px;
}

.input-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.page-title {
  font-size: 26px;
}

.ladder-svg {
  min-height: 320px;
}

/* === Mobile small (< 380px) === */
@media (max-width: 379px) {
  .container { padding: 20px 12px; }
  .page-title { font-size: 22px; }
  .section-card { padding: 16px; }
  .input-grid { grid-template-columns: 1fr; } /* 참가자 6명 이상일 때 1열 */
  .name-tag { font-size: 12px; padding: 4px 10px; }
  .result-card-hidden, .result-card-revealed { font-size: 13px; padding: 6px 10px; }
}

/* === Tablet (480px~) === */
@media (min-width: 480px) {
  .container { padding: 32px 20px; }
  .page-title { font-size: 32px; }
  .ladder-svg { min-height: 400px; }
}

/* === Desktop (769px~) === */
@media (min-width: 769px) {
  .container { max-width: 520px; padding: 40px 24px; }
  .ladder-svg { min-height: 450px; }
}
```

### 참가자 수별 사다리 레이아웃 조정

| 참가자 수 | 이름 태그 font-size | 사다리 최소 높이 (모바일) | 세로줄 간격 |
|-----------|---------------------|--------------------------|-------------|
| 2~3명 | `14px` | `280px` | 넉넉 |
| 4~5명 | `13px` | `320px` | 기본 |
| 6~8명 | `12px` | `360px` | 좁아짐 — 가로 스크롤 고려 |

```css
/* 참가자 6명 이상 모바일에서 가로 스크롤 */
@media (max-width: 479px) {
  .ladder-container.participants-6,
  .ladder-container.participants-7,
  .ladder-container.participants-8 {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
  }
  .ladder-svg.many-participants {
    min-width: 480px; /* 최소 가로 보장 */
  }
}
```

---

## 8. 기타 디자인 노트

### 그림자 체계

| 레벨 | 값 | 용도 |
|------|-----|------|
| **sm** | `0 1px 3px rgba(0,0,0,0.06)` | 입력 필드 focus |
| **md** | `0 2px 8px rgba(0,0,0,0.06)` | 섹션 카드 |
| **lg** | `0 4px 12px rgba(108,92,231,0.25)` | CTA 버튼 |
| **xl** | `0 8px 24px rgba(0,0,0,0.1)` | 결과 모달 (옵션) |

### 이모지 사용

결과 입력 시 이모지가 포함될 수 있으므로:
- 결과 카드 `font-size: 16px` 기준, 이모지는 자연스럽게 표시
- 이모지만 있는 결과는 `font-size: 24px`로 키울 수 있음
- 입력 필드에서 이모지 입력 허용

### CSS 변수 권장

```css
:root {
  --color-surface: #FAFBFF;
  --color-card: #FFFFFF;
  --color-border: #E5E7EB;
  --color-text-primary: #1F2937;
  --color-text-secondary: #6B7280;
  --color-primary: #6C5CE7;
  --color-primary-hover: #5A4BD6;
  --color-primary-active: #4C3FC5;
  --color-primary-disabled: #C4B5FD;
  --color-ladder-line: #CBD5E1;

  /* 참가자 컬러 */
  --player-1: #FF6B6B;
  --player-2: #4ECDC4;
  --player-3: #FFD93D;
  --player-4: #A78BFA;
  --player-5: #34D399;
  --player-6: #FB923C;
  --player-7: #38BDF8;
  --player-8: #F472B6;

  --font-main: 'Nunito', sans-serif;
  
  --radius-sm: 10px;
  --radius-md: 14px;
  --radius-lg: 16px;
  --radius-pill: 20px;
  
  --shadow-card: 0 2px 8px rgba(0, 0, 0, 0.06);
  --shadow-btn: 0 4px 12px rgba(108, 92, 231, 0.25);

  --transition-fast: 0.15s ease;
  --transition-normal: 0.25s ease;
  --anim-path-duration: 2s;
}
```

### 접근성

- 참가자 컬러 8종은 서로 색각 이상 시에도 구분 가능하도록 명도 차이 확보
- 이름 태그 클릭 영역 최소 `44px × 44px` (touch target)
- 경로 하이라이트는 색상 + 두께(`3→5px`) + `drop-shadow`로 다중 힌트 제공
- 결과 가림 상태에서 키보드 접근 가능 (`tabindex`, `aria-label`)
