# Design System of Nevertheless (NV)

## 1. Visual Theme & Atmosphere

Nevertheless(네버더레스)는 20~30대 한국 여성, 그리고 ADHD/ADD나 실행력에 어려움을 겪는 사람들을 위한 "바디더블링(Body Doubling)" 서비스입니다. 
우리의 디자인은 차가운 생산성 도구가 아닌, **"판단 없는 따뜻한 공간(Judgement-free zone)"**을 지향합니다.

디자인의 핵심은 노란기(Warm)와 미세한 올리브(Olive) 잔향이 섞인 **Warm Neutral** 캔버스입니다. 순백색의 눈부심이나 차가운 푸른빛 도는 회색을 철저히 배제하고, 질 좋은 종이나 아늑한 조명 아래 있는 듯한 편안함을 제공합니다. 브랜드 태그라인인 *"같이 있으면 할 수 있어"*라는 메시지가 시각적으로도 전달되도록, 모든 UI 요소는 둥글고(rounded) 부드러우며, 강렬한 대비보다는 톤온톤(Tone-on-Tone)의 깊이감을 활용합니다.

**Key Characteristics:**
- 노란기와 올리브기가 미세하게 섞인 독자적인 Warm Neutral 스케일 (차갑고 쨍한 회색 배제)
- 눈이 편안한 `bg/page` (Light: #f8f6f2) 와 부드러운 `bg/surface` (Light: #ffffff) 의 조화
- 친근하고 에너지를 주는 Brand Yellow (#ffc800) 모먼트
- 모든 요소에 적용된 넉넉하고 부드러운 곡률 (카드는 12px, 버튼은 8px, 배지는 완전한 알약 형태)
- 명확한 한글 가독성을 위한 Pretendard 폰트 시스템 및 타이머용 `tabular-nums` 적용

## 2. Color Palette & Roles

우리의 그레이스케일은 2개의 축으로 나뉩니다. 감성을 담당하는 **Warm Gray**와 시스템 안정성을 담당하는 **Neutral Gray(미세 올리브 믹스)**입니다.

### Primary & Brand
- **Brand Default** (`yellow/300` `#ffc800`): 네버더레스의 핵심 노란색. 무겁지 않고 경쾌한 에너지를 줍니다.
- **Brand Hover** (`yellow/400` `#ebab00`): 인터랙션 시 사용되는 약간 더 깊은 노란색.
- **Brand Text** (`yellow/550` `#a66d00`): 노란색 배경 위에 쓰이거나, 텍스트 포인트로 쓰이는 가독성 높은 앰버.

### Neutrals (The Foundation)
**Warm Gray (감성 축)**
- **Page Canvas** (`warm-gray/50` `#f8f6f2`): 서비스의 기본 배경색. 차갑지 않은 따뜻한 크림톤.
- **Subtle Surface** (`warm-gray/100` `#f2efe9`): 구분감이 필요한 옅은 면.
- **Card Border** (`warm-gray/150` `#ece8e2` ~ `200` `#e4e0d9`): 면과 면을 나누는 부드러운 경계.
- **Dark Page Canvas** (`warm-gray/800` `#0c0a09`): 다크 모드의 깊고 아늑한 배경.

**Neutral Gray (시스템 축)**
- **Primary Text** (`neutral-gray/800` `#141310`): 완전한 퓨어 블랙(#000000)이 아닌, 미세한 웜-올리브 톤이 가미된 다크 텍스트.
- **Secondary Text** (`neutral-gray/700` `#302e27`): 보조 설명, 본문 텍스트.
- **Subtle Border** (`neutral-gray/100` `#ece9e4`): 입력 필드나 기능적 컴포넌트의 명확한 테두리.

### Functional Status
- **Live / Success** (`green/400` `#17ae38`): 세션 진행 중(Live)이거나 긍정적 피드백. (초록)
- **Info / Focus** (`blue/400` `#077fd5`): 정보 전달 및 포커스 타임. (파랑)
- **Error / Closing** (`red/300` `#e8403e`): 세션 마감 임박 또는 에러 상태. (따뜻한 크림슨 레드)
- **Warning / Host** (`amber/600` `#c47800`): 호스트 표시 또는 주의. (오렌지 앰버)


### Full Semantic Tokens (Light / Dark)
| Token | Light | Dark |
|-------|-------|------|
| `bg/inverse` | #151311ff | #faf9faff |
| `bg/page` | #faf9faff | #151311ff |
| `bg/subtle-hover` | #e4e2dfff | #2e2b28ff |
| `bg/subtle` | #faf9faff | #262320ff |
| `bg/surface-hover` | #efeeecff | #262320ff |
| `bg/surface` | #ffffffff | #1c1a18ff |
| `border/default` | #d3cec9ff | #333333ff |
| `border/disable` | #efeeecff | #171717ff |
| `border/focus` | #7b7671ff | #faf9faff |
| `border/inverse` | #ffffffff | #0b0a0aff |
| `border/strong` | #aaa49fff | #4a4540ff |
| `border/subtle` | #e4e2dfff | #242424ff |
| `brand/active` | #cd8f00ff | #ffe080ff |
| `brand/default` | #ffbf0aff | #ffbf0aff |
| `brand/hover` | #eaa800ff | #ffd033ff |
| `brand/subtle` | #ffeebdff | #342000ff |
| `brand/text` | #a46b00ff | #ffe080ff |
| `interactive/bg-inverse-hover` | #38342fff | #e4e2dfff |
| `interactive/track-border` | #aaa49fff | #6c6660ff |
| `interactive/track-disabled` | #d3cec9ff | #38342fff |
| `interactive/track-off` | #c8c2bcff | #4a4540ff |
| `status/error/bg` | #fff2f1ff | #3c1210ff |
| `status/error/border-strong` | #e03838ff | #cf2424ff |
| `status/error/border` | #ffc4c1ff | #901515ff |
| `status/error/icon` | #b91818ff | #ffa699ff |
| `status/error/solid` | #e03838ff | #b91818ff |
| `status/error/text` | #b91818ff | #ffa699ff |
| `status/info/bg` | #e0f5fdff | #002a3eff |
| `status/info/border-strong` | #006086ff | #008bb3ff |
| `status/info/border` | #9dd5ecff | #00374fff |
| `status/info/solid` | #008bb3ff | #008bb3ff |
| `status/info/text` | #006086ff | #76c4e3ff |
| `status/success/bg` | #e3f8e8ff | #072c12ff |
| `status/success/border-strong` | #187732ff | #248d47ff |
| `status/success/border` | #a5e0b4ff | #014213ff |
| `status/success/solid` | #248d47ff | #248d47ff |
| `status/success/text` | #187732ff | #94d5a3ff |
| `status/warning/bg` | #fffbeaff | #342000ff |
| `status/warning/border-strong` | #c47800ff | #a86200ff |
| `status/warning/border` | #fff0c0ff | #8a5200ff |
| `status/warning/solid` | #a86200ff | #a86200ff |
| `status/warning/text` | #8a5200ff | #ffd97aff |
| `text/disabled` | #938d87ff | #938d87ff |
| `text/inverse` | #ffffffff | #0b0a0aff |
| `text/link` | #006086ff | #76c4e3ff |
| `text/on-brand` | #151311ff | #151311ff |
| `text/on-live` | #ffffffff | #ffffffff |
| `text/placeholder` | #aaa49fff | #7b7671ff |
| `text/primary` | #0b0a0aff | #faf9faff |
| `text/quaternary` | #7b7671ff | #aaa49fff |
| `text/secondary` | #38342fff | #e4e2dfff |
| `text/tertiary` | #6c6660ff | #c8c2bcff |

### Full Component Tokens (Light / Dark)
| Token | Light | Dark |
|-------|-------|------|
| `badge/chat/outlined-bg` | #e0f5fdff | #002a3eff |
| `badge/chat/outlined-border` | #9dd5ecff | #004b6cff |
| `badge/chat/outlined-text` | #006086ff | #76c4e3ff |
| `badge/chat/pill-bg` | #e0f5fdff | #002a3eff |
| `badge/chat/pill-text` | #006086ff | #76c4e3ff |
| `badge/chat/solid-bg` | #40a6c8ff | #40a6c8ff |
| `badge/chat/solid-text-on` | #ffffffff | #ffffffff |
| `badge/closing/outlined-bg` | #fff0e6ff | #3c1210ff |
| `badge/closing/outlined-border` | #ffd5a8ff | #6a0408ff |
| `badge/closing/outlined-text` | #f06700ff | #ffc4c1ff |
| `badge/closing/pill-bg` | #fff0e6ff | #3c1210ff |
| `badge/closing/pill-text` | #f06700ff | #ffc4c1ff |
| `badge/closing/solid-bg` | #f06700ff | #cf2424ff |
| `badge/closing/solid-text-on` | #ffffffff | #ffffffff |
| `badge/female/outlined-bg` | #eee8ffff | #221632ff |
| `badge/female/outlined-border` | #d0c0f5ff | #3b2254ff |
| `badge/female/outlined-text` | #7743abff | #bca4ebff |
| `badge/female/pill-bg` | #eee8ffff | #221632ff |
| `badge/female/pill-text` | #7743abff | #bca4ebff |
| `badge/female/solid-bg` | #7743abff | #7743abff |
| `badge/female/solid-text-on` | #ffffffff | #ffffffff |
| `badge/first/outlined-bg` | #e0f5fdff | #002a3eff |
| `badge/first/outlined-border` | #76c4e3ff | #006086ff |
| `badge/first/outlined-text` | #006086ff | #9dd5ecff |
| `badge/first/pill-bg` | #e0f5fdff | #002a3eff |
| `badge/first/pill-text` | #006086ff | #9dd5ecff |
| `badge/first/solid-bg` | #76c4e3ff | #55b4d6ff |
| `badge/first/solid-text-on` | #151311ff | #151311ff |
| `badge/host/outlined-bg` | #ffeebdff | #262320ff |
| `badge/host/outlined-border` | #ffd033ff | #a46b00ff |
| `badge/host/outlined-text` | #a46b00ff | #ffe080ff |
| `badge/host/pill-bg` | #fff9e6ff | #2e2b28ff |
| `badge/host/pill-text` | #a46b00ff | #ffe080ff |
| `badge/host/solid-bg` | #ffd033ff | #a46b00ff |
| `badge/host/solid-text-on` | #151311ff | #ffeebdff |
| `badge/live/outlined-bg` | #e3f8e8ff | #072c12ff |
| `badge/live/outlined-border` | #a5e0b4ff | #0a5a23ff |
| `badge/live/outlined-text` | #187732ff | #82ca93ff |
| `badge/live/pill-bg` | #e3f8e8ff | #072c12ff |
| `badge/live/pill-text` | #187732ff | #82ca93ff |
| `badge/live/solid-bg` | #38a457ff | #38a457ff |
| `badge/live/solid-text-on` | #ffffffff | #ffffffff |
| `badge/neutral/outlined-bg` | #efeeecff | #2e2b28ff |
| `badge/neutral/outlined-border` | #d3cec9ff | #4a4540ff |
| `badge/neutral/outlined-text` | #5a544fff | #c8c2bcff |
| `badge/neutral/pill-bg` | #efeeecff | #2e2b28ff |
| `badge/neutral/pill-text` | #5a544fff | #c8c2bcff |
| `badge/neutral/solid-bg` | #4a4540ff | #6c6660ff |
| `badge/neutral/solid-text-on` | #ffffffff | #faf9faff |
| `banner/blue/bg` | #e0f5fdff | #002a3eff |
| `banner/blue/border` | #9dd5ecff | #004b6cff |
| `banner/blue/desc` | #006086ff | #76c4e3ff |
| `banner/blue/title` | #004b6cff | #9dd5ecff |
| `banner/green/bg` | #f5fdf7ff | #072c12ff |
| `banner/green/border` | #a5e0b4ff | #014213ff |
| `banner/green/desc` | #187732ff | #82ca93ff |
| `banner/green/title` | #0a5a23ff | #a5e0b4ff |
| `banner/red/bg` | #fff2f1ff | #3c1210ff |
| `banner/red/border` | #ffc4c1ff | #6a0408ff |
| `banner/red/desc` | #b91818ff | #ffa699ff |
| `banner/red/title` | #901515ff | #ffc4c1ff |
| `banner/yellow/bg` | #fff9e6ff | #342000ff |
| `banner/yellow/border` | #ffe080ff | #8a5200ff |
| `banner/yellow/desc` | #a46b00ff | #e8a000ff |
| `banner/yellow/title` | #7a4c00ff | #ffe080ff |
| `milestone/hero-bg/p100` | #ffeebdff | #342000ff |
| `milestone/hero-bg/p10` | #e3f8e8ff | #072c12ff |
| `milestone/hero-bg/p50` | #e0f5fdff | #002a3eff |
| `milestone/ring/p100` | #ffe080ff | #7a4c00ff |
| `milestone/ring/p10` | #a5e0b4ff | #0a5a23ff |
| `milestone/ring/p50` | #9dd5ecff | #004b6cff |
| `session/card/bg` | #ffffffff | #1c1a18ff |
| `session/card/border` | #d3cec9ff | #38342fff |
| `session/focus/bg` | #e0f5fdff | #002a3eff |
| `session/focus/border` | #9dd5ecff | #00374fff |
| `session/focus/dot` | #159cc1ff | #159cc1ff |
| `session/focus/text` | #006086ff | #76c4e3ff |
| `session/live/bg` | #e3f8e8ff | #072c12ff |
| `session/live/border-strong` | #187732ff | #5ab771ff |
| `session/live/border` | #38a457ff | #187732ff |
| `session/live/cta` | #187732ff | #6dbf82ff |
| `session/live/dot` | #187732ff | #a5e0b4ff |
| `session/live/text` | #187732ff | #a5e0b4ff |
| `timeblock/break` | #ffb56fff | #ffb56fff |
| `timeblock/checkin` | #82ca93ff | #82ca93ff |
| `timeblock/focus` | #76c4e3ff | #76c4e3ff |
| `timeblock/review` | #bca4ebff | #bca4ebff |
| `timeblock/text` | #151311ff | #1c1a18ff |
| `video/bar-bg` | #0d0c0bd9 | #0d0c0bd9 |
| `video/bg` | #0b0a0aff | #0b0a0aff |
| `video/ctrl-bg` | #ffffff1f | #ffffff1f |
| `video/ctrl-mute-bg` | #d52929cc | #d52929cc |
| `video/nameplate-bg` | #0d0c0b8c | #0d0c0b8c |
| `video/speaking-ring` | #5ab771ff | #5ab771ff |
| `video/tile-bg` | #1c1a18ff | #1c1a18ff |
| `video/tile-border` | #262320ff | #262320ff |


## 3. Typography Rules

### Font Family
- **Primary**: `Pretendard Variable` (한글/영문 공통)
- **Fallback**: `system-ui`, `Apple SD Gothic Neo`, `sans-serif`

### Hierarchy & Rules (PC 기준)

| Role | Size (PC) | Weight | Line Height | Notes |
|------|-----------|--------|-------------|-------|
| **Display** | 52px | ExtraBold | 120% | 마일스톤 등 거대한 숫자 강조 |
| **Heading XL** | 32px | Bold / SemiBold | 135% | 페이지 타이틀 |
| **Heading LG** | 24px | Bold / SemiBold | 135% | 주요 섹션 제목 |
| **Heading MD** | 20px | Bold / Semi / Medium | 140% | 카드 제목, 서브 타이틀 |
| **Heading SM** | 18px | Bold / Semi / Medium | 140% | 작은 블록 제목 |
| **Body LG** | 16px | Semi / Medium / Regular | 165% | 강조 본문 |
| **Body MD** | 15px | Semi / Medium / Regular | 165% | **기본 본문 (Default)** |
| **Body SM** | 14px | Semi / Medium / Regular | 160% | 보조 설명, 짧은 안내 |
| **Label** | 12px | Semi / Medium / Regular | 150% | 배지, 버튼 라벨, 태그 |
| **Caption** | 11px | Semi / Medium / Regular | 145% | 최하위 메타데이터 |

**타이포그래피 핵심 원칙:**
1. **`text-ko` 필수**: 한글 타이포그래피의 올바른 줄바꿈(Keep-all)과 자간을 위해 한글이 포함된 텍스트 요소에는 반드시 `text-ko` 클래스를 적용합니다.
2. **`tabular-nums` 필수**: 타임블록, 카운트다운 타이머 등 숫자가 변하는 곳에는 반드시 `tabular-nums`를 적용해 너비가 흔들리지 않게 합니다.

## 4. Component Stylings

### Buttons
- **Primary (Brand)**: 배경 `brand/default`, 텍스트 `text/on-brand` (보통 다크 톤). 모서리 `rounded-lg` (8px). 
- **Secondary**: 배경 `bg/surface` (White), 테두리 `border/default`, 텍스트 `text/secondary`.
- **States**: Hover 시 `duration-150 ease-in-out` 트랜지션을 주며, `brand/hover`나 미세한 shadow 추가로 반응성을 줍니다.

### Cards (SessionCard, FeatureCard)
- **Background**: `bg/surface` (#ffffff) on light, `bg/inverse` on dark.
- **Border**: 1px solid `border/subtle` (#ece9e4).
- **Radius**: `rounded-xl` (12px) - 편안하고 부드러운 느낌 강조.
- **Hover**: 클릭 가능한 카드는 `hover:shadow-md` 및 미세한 위쪽 이동(`-translate-y-[2px]`).

### Badges & Tags
- **Type**: Outlined, Pill(틴트 배경), Solid.
- **Radius**: `rounded-full` (완전한 원형).
- **Size**: MD(기본), SM(작은 영역). Label 텍스트 스타일 적용.

### Inputs & Forms
- **Radius**: `rounded-lg` (8px).
- **Border**: 기본 `border/default`, 포커스 시 `border/focus`로 명확한 시각적 피드백.
- **States**: Error 시 붉은 계열 테두리와 에러 텍스트 표시.

## 5. Layout Principles

### Spacing System
- Base unit: 4px
- Scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64px
- 컴포넌트 내부 여백(Padding)은 주로 12px, 16px, 20px, 24px을 사용.

### Grid & Breakpoints
- **Mobile First**: 기본 디자인은 모바일을 기준으로 설계합니다.
- **Single Breakpoint**: `1000px`을 기준으로 모바일 뷰와 PC(데스크톱) 뷰가 나뉩니다.
  - `< 1000px`: 모바일 UI (Bottom Sheet, Stacked layout)
  - `>= 1000px`: PC UI (Modal, Side Panel, Grid layout)

## 6. Depth & Elevation

그림자는 차갑고 탁한 검은색이 아닌, 웜톤의 투명한 브라운/블랙을 섞어 부드럽게 씁니다.

| Level | Class | Use Case |
|-------|-------|----------|
| Level 0 | `shadow-none` | 기본 평면, 배경 |
| Level 1 | `shadow-sm` | 약간의 떠오름 (토글, 칩, 미세한 버튼) |
| Level 2 | `shadow-md` | 클릭 가능한 카드 Hover 상태, 드롭다운 메뉴 |
| Level 3 | `shadow-lg` | 모달(Modal), 바텀시트(Bottom Sheet) |
| Level 4 | `shadow-xl` | 툴팁, 플로팅 액션 버튼, 강한 팝업 |

## 7. Do's and Don'ts

### Do
- 텍스트에는 반드시 Semantic 토큰(`text/primary`, `text/secondary`)을 사용하세요.
- 모든 버튼과 인터랙티브 요소에는 `transition-colors duration-150 ease-in-out`을 명시하세요.
- 카드는 항상 `rounded-xl`(12px), 버튼은 `rounded-lg`(8px)를 지켜주세요.
- 한글 텍스트 블록에는 `text-ko`, 타이머에는 `tabular-nums`를 반드시 추가하세요.
- 웜 뉴트럴 톤의 위계를 지키세요 (Page Canvas -> Surface -> Subtle Hover 등).

### Don't
- `dark:bg-gray-900` 등 `dark:` 유틸리티 클래스를 하드코딩하지 마세요. CSS 변수(`var(--bg-surface)`)를 통해 자동 전환되게 설계되어 있습니다.
- `text-sm`, `text-lg` 등 Tailwind 기본 타이포 유틸리티를 쓰지 마세요. `text-body-md` 등 NV 전용 타이포 클래스를 사용하세요.
- HEX 코드(`#ffc800`, `#141310`)를 직접 입력하지 마세요.
- `rounded-md` 등 규정에 없는 임의의 라운드 값을 남용하지 마세요.
- 차가운 블루-그레이 톤(예: Tailwind 기본 `slate`나 `gray`)을 사용하지 마세요.

## 8. Responsive Behavior

- **Navigation**: 모바일에서는 하단 탭바(Tab Bar) 또는 햄버거 메뉴, PC에서는 상단 또는 좌측 사이드바.
- **Dialogs**: 모바일 환경(`<1000px`)에서는 화면 하단에서 올라오는 `BottomSheet`를, PC 환경에서는 중앙에 뜨는 `Modal`을 사용합니다.
- **Grids**: 모바일에서는 1열(1-column) 리스트, PC에서는 2~4열(Multi-column) 그리드로 확장됩니다.

## 9. Agent Prompt Guide

### Quick Token Reference
- **배경**: `bg/page` (가장 바닥), `bg/surface` (카드, 모달 등)
- **텍스트**: `text/primary` (본문, 강조), `text/secondary` (보조 문구), `text/tertiary` (메타데이터)
- **테두리**: `border/subtle` (연한 구분선), `border/default` (입력칸 등 기본 테두리)
- **브랜드**: `brand/default` (노란색 버튼)

### Example Prompts for Agents
- "Create a SessionCard component. Use `bg-surface` with `rounded-xl` and `border-subtle`. The title should be `text-heading-md text-primary text-ko`. Add a live badge using `nv-badge-live-solid`."
- "Build a primary CTA button. It needs `bg-brand-default` and `text-on-brand`. Apply `rounded-lg` and `text-body-md font-semibold`. Don't forget the hover state transition."
- "Make a countdown timer. Use `text-display font-extrabold tabular-nums` to ensure the numbers don't shift. The color should be `text-primary`."
- "Design a modal wrapper. Apply `shadow-lg`, `bg-surface`, and `rounded-2xl`. Include a `text-heading-lg` title at the top."