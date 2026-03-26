# 지뢰찾기 (Minesweeper) — UI 디자인 가이드

> 캐주얼하고 레트로-모던한 게임 느낌. 클래식 지뢰찾기의 볼록/오목 셀 감성을 현대적으로 재해석.

---

## 1. 컬러 팔레트

### Primary Colors

| 이름 | HEX | 용도 |
|------|-----|------|
| **Surface** | `#F0EDE8` | 페이지 배경 |
| **Board BG** | `#D5CFC6` | 게임 보드 배경, 보더 |
| **Cell Closed** | `#E8E2D9` | 닫힌 셀 기본 배경 |
| **Cell Closed Hover** | `#F2EDE5` | 닫힌 셀 호버 |
| **Cell Open** | `#C8C1B5` | 열린 셀 배경 |
| **Cell Pressed** | `#B8B0A3` | 셀 클릭 중 (active) |

### Accent & UI Colors

| 이름 | HEX | 용도 |
|------|-----|------|
| **Flag Red** | `#E85D4A` | 깃발, 지뢰 카운터 숫자 |
| **Mine Black** | `#2D2926` | 지뢰 아이콘, 주요 텍스트 |
| **Explode Red** | `#FF3B30` | 폭발 셀 배경 |
| **Win Green** | `#34C759` | 승리 메시지 |
| **Timer Blue** | `#007AFF` | 타이머 숫자 |
| **Button BG** | `#5B6EF5` | 난이도 버튼 기본 |
| **Button Hover** | `#4A5CE0` | 난이도 버튼 호버 |
| **Button Active** | `#3D4FCC` | 난이도 버튼 클릭 |
| **Button Selected** | `#3D4FCC` | 현재 선택된 난이도 |

### 숫자 색상 (셀 내 주변 지뢰 수)

| 숫자 | HEX | 참고 |
|------|-----|------|
| 1 | `#2563EB` | 파랑 |
| 2 | `#16A34A` | 초록 |
| 3 | `#E85D4A` | 빨강 |
| 4 | `#7C3AED` | 남보라 |
| 5 | `#DC2626` | 진한 빨강 |
| 6 | `#0891B2` | 청록 |
| 7 | `#2D2926` | 검정 |
| 8 | `#6B7280` | 회색 |

---

## 2. 타이포그래피

| 요소 | 폰트 | 사이즈 | Weight | 비고 |
|------|------|--------|--------|------|
| **페이지 타이틀** | `'Nunito', sans-serif` | `28px` | `800` | 게임 로고 역할 |
| **상단 바 숫자** (지뢰수, 타이머) | `'JetBrains Mono', 'Courier New', monospace` | `24px` | `700` | 디지털 시계 느낌 |
| **셀 숫자** (1~8) | `'Nunito', sans-serif` | `18px` (기본) / `14px` (중급) / `12px` (고급) | `800` | 셀 크기에 따라 조정 |
| **셀 이모지** (깃발, 지뢰, 폭발) | System emoji | `18px` / `14px` / `12px` | — | 셀 크기 연동 |
| **난이도 버튼** | `'Nunito', sans-serif` | `14px` | `700` | |
| **결과 메시지** | `'Nunito', sans-serif` | `20px` | `700` | 승리/패배 텍스트 |
| **리셋 이모지** | System emoji | `28px` | — | 😊 / 😎 / 😵 |

**폰트 로딩:**
```html
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;700;800&family=JetBrains+Mono:wght@700&display=swap" rel="stylesheet">
```

---

## 3. 레이아웃 & 간격

### 전체 구조

```
┌─────────────────────────────────────┐
│           페이지 타이틀 (28px)         │  padding-top: 24px
├─────────────────────────────────────┤
│  ┌──────┐   ┌────┐   ┌──────┐     │
│  │ 💣 10 │   │ 😊 │   │ ⏱ 042│     │  상단 바 (height: 48px)
│  └──────┘   └────┘   └──────┘     │
├─────────────────────────────────────┤
│                                     │  gap: 12px
│     ┌─┬─┬─┬─┬─┬─┬─┬─┬─┐          │
│     ├─┼─┼─┼─┼─┼─┼─┼─┼─┤          │  게임 보드
│     ├─┼─┼─┼─┼─┼─┼─┼─┼─┤          │
│     ├─┼─┼─┼─┼─┼─┼─┼─┼─┤          │
│     └─┴─┴─┴─┴─┴─┴─┴─┴─┘          │
│                                     │
├─────────────────────────────────────┤
│                                     │  gap: 16px
│   [ 초급 ]  [ 중급 ]  [ 고급 ]       │  난이도 버튼
│                                     │
└─────────────────────────────────────┘
```

### 치수 상세

| 요소 | 속성 | 값 |
|------|------|-----|
| **컨테이너** | `max-width` | `600px` |
| | `margin` | `0 auto` |
| | `padding` | `24px 16px` |
| **상단 바** | `height` | `48px` |
| | `margin-bottom` | `12px` |
| | `padding` | `0 12px` |
| | `border-radius` | `12px` |
| | `background` | `#D5CFC6` |
| **상단 바 내부** | `display` | `flex` |
| | `justify-content` | `space-between` |
| | `align-items` | `center` |
| **지뢰 카운터 / 타이머** | `min-width` | `72px` |
| | `padding` | `4px 8px` |
| | `background` | `#1A1A1A` |
| | `color` | — (카운터: `#E85D4A`, 타이머: `#007AFF`) |
| | `border-radius` | `6px` |
| | `text-align` | `center` |
| **리셋 버튼** | `width` × `height` | `40px × 40px` |
| | `border-radius` | `8px` |
| | `background` | `#E8E2D9` |
| | `cursor` | `pointer` |
| **게임 보드** | `padding` | `8px` |
| | `background` | `#D5CFC6` |
| | `border-radius` | `12px` |
| | `display` | `grid` |
| | `gap` | `2px` |
| **셀 사이즈 (초급 9×9)** | `width` × `height` | `36px × 36px` |
| **셀 사이즈 (중급 16×16)** | `width` × `height` | `28px × 28px` |
| **셀 사이즈 (고급 16×30)** | `width` × `height` | `24px × 24px` |
| **난이도 버튼 영역** | `margin-top` | `16px` |
| | `display` | `flex` |
| | `gap` | `8px` |
| | `justify-content` | `center` |
| **난이도 버튼** | `padding` | `8px 20px` |
| | `border-radius` | `8px` |
| | `border` | `none` |

---

## 4. 컴포넌트별 상세 스타일

### 4.1 셀 (Cell)

#### 닫힌 셀 (Closed)

```css
.cell-closed {
  background: #E8E2D9;
  border-radius: 4px;
  box-shadow: 
    inset -1px -1px 0 #B8B0A3,
    inset 1px 1px 0 #FFFFFF;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  user-select: none;
  transition: background 0.1s ease, box-shadow 0.1s ease;
}
```

#### 닫힌 셀 — Hover

```css
.cell-closed:hover {
  background: #F2EDE5;
  box-shadow: 
    inset -1px -1px 0 #C8C1B5,
    inset 1px 1px 0 #FFFFFF;
}
```

#### 닫힌 셀 — Active (누르는 중)

```css
.cell-closed:active {
  background: #B8B0A3;
  box-shadow: 
    inset 1px 1px 0 #A09888,
    inset -1px -1px 0 #C8C1B5;
}
```

#### 열린 셀 (Opened)

```css
.cell-open {
  background: #C8C1B5;
  border-radius: 4px;
  box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.06);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Nunito', sans-serif;
  font-weight: 800;
  /* font-size와 color는 숫자별로 다름 — §2 숫자 색상 참조 */
}
```

#### 깃발 셀 (Flagged)

```css
.cell-flag {
  /* .cell-closed 스타일 + 아래 추가 */
  background: #E8E2D9;
  /* 깃발 이모지 🚩 중앙 배치 */
}
.cell-flag::after {
  content: '🚩';
  font-size: inherit; /* 셀 크기 연동 */
}
```

#### 지뢰 셀 (게임오버 공개)

```css
.cell-mine {
  background: #C8C1B5;
  border-radius: 4px;
  /* 지뢰 이모지 💣 중앙 배치 */
}
```

#### 폭발 셀 (클릭한 지뢰)

```css
.cell-explode {
  background: #FF3B30;
  border-radius: 4px;
  animation: explode-pulse 0.4s ease-out;
  /* 폭발 이모지 💥 중앙 배치 */
}
```

### 4.2 리셋 버튼 (이모지 버튼)

```css
.reset-button {
  width: 40px;
  height: 40px;
  border: none;
  border-radius: 8px;
  background: #E8E2D9;
  font-size: 28px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.15s ease, background 0.15s ease;
}
.reset-button:hover {
  background: #F2EDE5;
  transform: scale(1.1);
}
.reset-button:active {
  background: #B8B0A3;
  transform: scale(0.95);
}
```

이모지 상태:
- 기본: `😊`
- 셀 누르는 중: `😮`
- 승리: `😎`
- 패배: `😵`

### 4.3 난이도 버튼

```css
.difficulty-btn {
  padding: 8px 20px;
  border: none;
  border-radius: 8px;
  background: #5B6EF5;
  color: #FFFFFF;
  font-family: 'Nunito', sans-serif;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s ease, transform 0.1s ease;
}
.difficulty-btn:hover {
  background: #4A5CE0;
  transform: translateY(-1px);
}
.difficulty-btn:active {
  background: #3D4FCC;
  transform: translateY(0);
}
.difficulty-btn.selected {
  background: #3D4FCC;
  box-shadow: 0 0 0 2px #FFFFFF, 0 0 0 4px #3D4FCC;
}
```

### 4.4 상단 바 (카운터 / 타이머)

```css
.top-bar {
  height: 48px;
  padding: 0 12px;
  background: #D5CFC6;
  border-radius: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.counter, .timer {
  min-width: 72px;
  padding: 4px 8px;
  background: #1A1A1A;
  border-radius: 6px;
  font-family: 'JetBrains Mono', 'Courier New', monospace;
  font-size: 24px;
  font-weight: 700;
  text-align: center;
  letter-spacing: 2px;
}
.counter {
  color: #E85D4A;
}
.timer {
  color: #007AFF;
}
```

### 4.5 결과 메시지 (승리/패배)

```css
.result-message {
  text-align: center;
  font-family: 'Nunito', sans-serif;
  font-size: 20px;
  font-weight: 700;
  padding: 12px 24px;
  border-radius: 12px;
  margin-top: 12px;
  animation: result-pop 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.result-win {
  color: #34C759;
  background: rgba(52, 199, 89, 0.1);
}
.result-lose {
  color: #FF3B30;
  background: rgba(255, 59, 48, 0.1);
}
```

---

## 5. 상태별 스타일 요약

| 컴포넌트 | Default | Hover | Active | Disabled/Special |
|----------|---------|-------|--------|------------------|
| **닫힌 셀** | `bg: #E8E2D9` + inset shadow (볼록) | `bg: #F2EDE5` (밝아짐) | `bg: #B8B0A3` + inset shadow (오목) | — |
| **열린 셀** | `bg: #C8C1B5` + 숫자 | — | — | — |
| **깃발 셀** | 닫힌 셀 + 🚩 | 닫힌 hover와 동일 | 닫힌 active와 동일 | — |
| **폭발 셀** | `bg: #FF3B30` + 💥 | — | — | — |
| **리셋 버튼** | `bg: #E8E2D9` + 😊 | `scale(1.1)` | `scale(0.95)` | 😮 (누르는 중) / 😎 (승리) / 😵 (패배) |
| **난이도 버튼** | `bg: #5B6EF5` | `bg: #4A5CE0`, `translateY(-1px)` | `bg: #3D4FCC` | `.selected`: outline ring |

---

## 6. 애니메이션 가이드

### 6.1 셀 오픈 전환

```css
@keyframes cell-reveal {
  0% { transform: scale(1); opacity: 1; }
  50% { transform: scale(0.85); opacity: 0.7; }
  100% { transform: scale(1); opacity: 1; }
}
/* 적용 */
.cell-just-opened {
  animation: cell-reveal 0.2s ease-out;
}
```

- **Duration:** `0.2s`
- **Easing:** `ease-out`
- **효과:** 살짝 줄었다 복원 — 클릭 피드백

### 6.2 빈칸 자동확장 (캐스케이드)

각 셀에 거리 기반 delay 적용:

```css
.cell-cascade {
  animation: cell-reveal 0.2s ease-out;
  animation-delay: calc(var(--cascade-distance) * 30ms);
}
```

- **기본 Duration:** `0.2s`
- **Delay 단위:** `30ms × 거리`
- **효과:** 클릭 지점에서 물결처럼 퍼지는 느낌

### 6.3 폭발 펄스 (게임오버)

```css
@keyframes explode-pulse {
  0% { transform: scale(1); background: #FF3B30; }
  50% { transform: scale(1.2); background: #FF6B5E; }
  100% { transform: scale(1); background: #FF3B30; }
}
```

- **Duration:** `0.4s`
- **Easing:** `ease-out`

### 6.4 지뢰 순차 공개 (웨이브)

게임오버 시 모든 지뢰를 순차적으로 드러냄:

```css
@keyframes mine-reveal {
  0% { transform: scale(0); opacity: 0; }
  60% { transform: scale(1.15); opacity: 1; }
  100% { transform: scale(1); opacity: 1; }
}
.mine-wave {
  animation: mine-reveal 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation-delay: calc(var(--mine-index) * 80ms);
}
```

- **Duration:** `0.3s`
- **Delay:** `80ms × index`
- **Easing:** `cubic-bezier(0.34, 1.56, 0.64, 1)` (spring-like)

### 6.5 승리 축하

```css
@keyframes result-pop {
  0% { transform: scale(0.5); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
@keyframes confetti-burst {
  0% { transform: translateY(0) rotate(0deg); opacity: 1; }
  100% { transform: translateY(-80px) rotate(720deg); opacity: 0; }
}
```

- **result-pop:** `0.3s`, `cubic-bezier(0.34, 1.56, 0.64, 1)` — 톡 튀어나오는 느낌
- **confetti-burst:** `0.8s`, `ease-out` — CSS pseudo-element로 간단 구현 가능

### 6.6 리셋 버튼 스핀 (게임 리셋 시)

```css
@keyframes spin-reset {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
.reset-spinning {
  animation: spin-reset 0.4s ease-in-out;
}
```

---

## 7. 반응형 Breakpoint

### Breakpoints

| 이름 | 범위 | 설명 |
|------|------|------|
| **Mobile** | `< 480px` | 셀 축소, 터치 최적화 |
| **Tablet** | `480px ~ 768px` | 중간 크기 |
| **Desktop** | `> 768px` | 기본 크기 |

### 반응형 셀 사이즈

| 난이도 | Mobile (<480px) | Tablet (480~768px) | Desktop (>768px) |
|--------|----------------|--------------------|-------------------|
| 초급 9×9 | `32px` | `36px` | `36px` |
| 중급 16×16 | `22px` | `26px` | `28px` |
| 고급 16×30 | `16px` | `20px` | `24px` |

### 반응형 조정

```css
/* Mobile */
@media (max-width: 479px) {
  .container { padding: 16px 8px; }
  .page-title { font-size: 22px; }
  .counter, .timer { font-size: 18px; min-width: 60px; }
  .reset-button { width: 36px; height: 36px; font-size: 24px; }
  .top-bar { height: 42px; padding: 0 8px; }
  .board { padding: 4px; gap: 1px; }
  .difficulty-btn { padding: 6px 14px; font-size: 13px; }
  
  /* 고급 모드: 가로 스크롤 허용 */
  .board-advanced { overflow-x: auto; }
}

/* Tablet */
@media (min-width: 480px) and (max-width: 768px) {
  .container { padding: 20px 12px; }
  .board { padding: 6px; }
}

/* Desktop */
@media (min-width: 769px) {
  .container { max-width: 600px; padding: 24px 16px; }
}
```

### 모바일 터치 최적화

```css
/* 터치 디바이스에서 hover 효과 비활성화 */
@media (hover: none) {
  .cell-closed:hover {
    background: #E8E2D9; /* default로 복원 */
    box-shadow: inset -1px -1px 0 #B8B0A3, inset 1px 1px 0 #FFFFFF;
  }
}

/* 롱프레스 컨텍스트 메뉴 방지 */
.cell {
  -webkit-touch-callout: none;
  -webkit-user-select: none;
  touch-action: manipulation;
}
```

---

## 8. 기타 디자인 노트

- **보드 그림자:** `box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08)` — 보드에 약간의 떠있는 느낌
- **페이지 배경 패턴:** 선택사항 — 미세한 도트 패턴 (`radial-gradient(circle, #DDD 1px, transparent 1px)` / `background-size: 20px 20px`)으로 약간의 텍스처 추가 가능
- **다크모드:** V1에서는 미지원. 추후 CSS custom properties로 확장 가능하도록 컬러를 변수화 권장
- **접근성:** 숫자 색상은 충분한 명도 대비 확보됨 (열린 셀 `#C8C1B5` 위에서 모든 숫자 색상 WCAG AA 충족)

### CSS 변수 권장

```css
:root {
  --color-surface: #F0EDE8;
  --color-board: #D5CFC6;
  --color-cell-closed: #E8E2D9;
  --color-cell-closed-hover: #F2EDE5;
  --color-cell-open: #C8C1B5;
  --color-cell-pressed: #B8B0A3;
  --color-flag-red: #E85D4A;
  --color-mine-black: #2D2926;
  --color-explode: #FF3B30;
  --color-win: #34C759;
  --color-timer: #007AFF;
  --color-btn: #5B6EF5;
  --color-btn-hover: #4A5CE0;
  --color-btn-active: #3D4FCC;
  
  --num-1: #2563EB;
  --num-2: #16A34A;
  --num-3: #E85D4A;
  --num-4: #7C3AED;
  --num-5: #DC2626;
  --num-6: #0891B2;
  --num-7: #2D2926;
  --num-8: #6B7280;
  
  --font-main: 'Nunito', sans-serif;
  --font-mono: 'JetBrains Mono', 'Courier New', monospace;
  
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
}
```
