# Design System of Nevertheless (NV)

> **v2.0** — Toss TDS Mobile 분석 + Figma DS 전수 스냅샷 기반 통합 재정리
> Figma fileKey: `dXyFRq12qiPtQlDLaFOAu5` · 토큰 진실 소스: Figma Variables
> 코드 규칙 전체는 `cursorrules.md` 참조 · 브랜드 톤 판단 기준은 이 문서

---

## 1. Visual Theme & Atmosphere

Nevertheless(네버더레스)는 20~30대 한국 여성, 그리고 ADHD/ADD나 실행력에 어려움을 겪는 사람들을 위한 **바디더블링(Body Doubling) 서비스**다. "혼자서는 안 되지만 같이 있으면 할 수 있어"라는 핵심 명제를 UI 언어로 옮긴 결과물이 이 디자인 시스템이다.

디자인의 기반은 **Warm Neutral Canvas**다. 차가운 청회색(Tailwind slate/gray)을 철저히 배제하고, 노란기와 미세한 올리브 잔향이 섞인 독자적인 크림톤으로 페이지를 깐다. 고급 종이나 아늑한 조명 아래에 있는 듯한 질감 — 생산성 도구의 차가움도, 감성 다이어리의 흐릿함도 아닌 그 중간이다.

브랜드 모먼트는 **Brand Yellow(`#ffbf0a`)** 하나로 집중된다. 한 화면에 강조색은 반드시 하나여야 하고, 나머지는 모두 Warm Neutral 계열로 억제된다. 이 **포인트 컬러 1개 원칙**이 ADHD 유저의 주의 분산을 막는 핵심 방어선이다.

Toss TDS에서 배운 설계 원칙: 컬러 용도의 이중 레이어(**Fill / Weak**). TDS는 동일 색조를 Fill(진한 배경)과 Weak(연한 틴트)로 분리해 정보 밀도를 다르게 처리한다. NV는 이를 `solid` / `pill(tinted)` / `outlined` 3단계로 더 세밀하게 구현한다.

**Key Characteristics:**
- 노란기·올리브기 혼합의 독자적 Warm Neutral 스케일 — 차갑고 쨍한 회색 완전 배제
- `bg/page` Light `#faf9fa` + `bg/surface` Light `#ffffff` 의 2레이어 캔버스 구조
- Brand Yellow(`#ffbf0a`) 단일 강조 — 포인트 컬러 1개 원칙 절대 준수
- 모든 요소에 넉넉하고 부드러운 곡률 (카드 12px · 버튼 8px · 배지 full)
- Pretendard Variable — 한글 최적화, 서비스 전용 자간·줄높이 스케일
- 서비스 전용 컬러 레이어: Timeblock 4색, Video 오버레이, Milestone 링, Session Live
- 브랜드 캐릭터: 별(Star) + 펭귄(Buddy) / 태그라인: "같이 있으면 할 수 있어"

**레퍼런스 무드**

| 레퍼런스 | 참고할 요소 |
|---------|-----------|
| Ready 앱 | 크림 배경, 세리프 로고, 컬러 블록 카드, 인간적인 느낌 |
| 밀리의서재 | 오프화이트, 여백 감각, 세리프+산세리프 혼용 |
| Headspace | 따뜻하고 심플, ADHD 친화적 정보 밀도 |
| Toss (TDS) | 색상 Fill/Weak 이중 레이어, 시스템적 배지 체계, 깔끔한 위계 |

---

## 2. Color Palette & Roles

그레이스케일은 두 축으로 분리된다. 감성과 배경을 담당하는 **Warm Gray**와 시스템 안정성(텍스트·보더)을 담당하는 **Neutral Gray** 기본 축. 모든 컬러에 Light / Dark 반응형 값을 부여해 다크 모드를 CSS 변수로 자동 처리한다.

### 2-1. Brand

| 역할 | Token | Light (Alias) | Dark (Alias) | 설명 |
|------|-------|---------------|--------------|------|
| 브랜드 기본 | `brand/default` | `yellow/300` | `yellow/350` | 주요 CTA 버튼, GNB 활성 탭 |
| 브랜드 Hover | `brand/hover` | `yellow/400` | `yellow/250` | 인터랙션 피드백 |
| 브랜드 Active | `brand/active` | `yellow/450` | `yellow/200` | 눌렸을 때 |
| 브랜드 텍스트 | `brand/text` | `yellow/550` | `yellow/150` | Yellow 배경 위 텍스트 |
| 브랜드 Subtle | `brand/subtle` | `yellow/100` | `yellow/700` | Yellow 영역의 연한 틴트 배경 |

### 2-2. Background Semantic

| Token | Light (Alias) | Dark (Alias) | 용도 |
|-------|---------------|--------------|------|
| `bg/page` | `warm-gray/50` | `warm-gray/800` | 서비스 최하단 캔버스 |
| `bg/surface` | `commom/white` | `warm-gray/750` | 카드, 모달, 드롭다운 |
| `bg/surface-hover` | `warm-gray/0` | `warm-gray/700` | Surface Hover |
| `bg/subtle` | `warm-gray/0` | `warm-gray/700` | 구분이 필요한 옅은 면 |
| `bg/subtle-hover` | `warm-gray/100` | `warm-gray/650` | Subtle Hover |
| `bg/muted` | `warm-gray/100` | `warm-gray/650` | 비활성 배경 등 |
| `bg/muted-hover`| `warm-gray/200` | `warm-gray/550` | Muted Hover |
| `bg/strong` | `warm-gray/150` | `warm-gray/600` | 강조된 배경 |
| `bg/strong-hover` | `warm-gray/250` | `warm-gray/500` | Strong Hover |
| `bg/inverse` | `warm-gray/800` | `warm-gray/50` | 반전 배경 (다크 버튼 등) |

### 2-3. Text Semantic

| Token | Light (Alias) | Dark (Alias) | 용도 |
|-------|---------------|--------------|------|
| `text/primary` | `neutral-gray/800` | `neutral-gray/50` | 제목, 주요 본문 |
| `text/secondary` | `neutral-gray/700` | `neutral-gray/150` | 보조 설명 |
| `text/tertiary` | `neutral-gray/500` | `neutral-gray/200` | 메타데이터, 시간 |
| `text/quaternary` | `neutral-gray/400` | `neutral-gray/300` | 플레이스홀더 보조 |
| `text/disabled` | `neutral-gray/350` | `neutral-gray/350` | 비활성 텍스트 |
| `text/placeholder`| `neutral-gray/300` | `neutral-gray/400` | 입력 플레이스홀더 |
| `text/inverse` | `commom/white` | `neutral-gray/800` | 반전 위 텍스트 |
| `text/on-brand` | `neutral-gray/800` | `warm-gray/800` | Yellow 버튼 위 텍스트 |
| `text/on-live` | `commom/white` | `warm-gray/0` | Live(Green) 버튼 위 텍스트 |
| `text/link` | `blue/550` | `blue/200` | 링크, 텍스트 버튼 |

### 2-4. Border Semantic

| Token | Light (Alias) | Dark (Alias) | 용도 |
|-------|---------------|--------------|------|
| `border/subtle` | `neutral-gray/100` | `neutral-gray/700` | 카드 기본 테두리 (아주 연함) |
| `border/default` | `neutral-gray/200` | `neutral-gray/650` | 입력 필드, 기능적 구분선 |
| `border/emphasis` | `neutral-gray/250` | `neutral-gray/600` | 강조 테두리 보조 |
| `border/strong` | `neutral-gray/300` | `neutral-gray/500` | 강조 테두리 |
| `border/focus` | `neutral-gray/350` | `neutral-gray/50` | 포커스 링 |
| `border/disable` | `neutral-gray/100` | `neutral-gray/800` | 비활성 테두리 |
| `border/inverse` | `warm-gray/0` | `warm-gray/800` | 반전 테두리 |

### 2-5. Status (Functional)

| 상태 | bg | border | solid | text |
|------|----|--------|-------|------|
| Success / Live | `green/50` (`650`) | `green/200` (`550`) | `green/400` (`450`) | `green/450` (`200`) |
| Info / Focus | `blue/50` (`700`) | `blue/150` (`650`) | `blue/400` (`350`) | `blue/500` (`200`) |
| Warning / Host | `amber/50` (`980`) | `amber/100` (`700`) | `amber/650` (`650`) | `amber/700` (`200`) |
| Error / Closing | `red/50` (`600`) | `red/150` (`450`) | `red/300` (`400`) | `red/300` (`200`) |

### 2-6. NV 서비스 전용 — Timeblock 4색

Timeblock 바에서만 사용. Light = Dark 동일 고정색.

| 타입 | Token | Alias (Light=Dark) | 의미 |
|------|-------|--------------------|------|
| Focus | `timeblock/focus` | `blue/150` | 집중 작업 블록 |
| Break | `timeblock/break` | `peach/250` | 휴식 블록 |
| Check-in | `timeblock/checkin` | `green/250` | 체크인 블록 |
| Review | `timeblock/review` | `purple/150` | 리뷰·회고 블록 |

### 2-7. NV 서비스 전용 — Video Room

화상 룸 고정 오버레이. 배경과 무관하게 고정값 사용.

| Token | HEX | 용도 |
|-------|-----|------|
| `video/bg` | `#0b0a0aff` | 화상 룸 배경 |
| `video/bar-bg` | `#0d0c0bd9` | 컨트롤 바 (85% 불투명) |
| `video/ctrl-bg` | `#ffffff1f` | 컨트롤 버튼 (12% 흰색) |
| `video/ctrl-mute-bg` | `#d52929cc` | 음소거 버튼 (80% 레드) |
| `video/nameplate-bg` | `#0d0c0b8c` | 이름 플레이트 (55% 불투명) |
| `video/speaking-ring` | `#5ab771ff` | 발언 중 링 |

---

## 3. Typography Rules

### 3-1. Font Family

- **Primary**: `Pretendard Variable` — 한글/영문 공통, 가변 폰트(100–900)
- **Fallback**: `system-ui, Apple SD Gothic Neo, Malgun Gothic, sans-serif`
- **로고 전용 세리프**: UI 제목에 절대 사용 금지

> Toss TDS는 자체 제작 "Toss Product Sans"를 사용. NV는 Pretendard Variable로 동일 수준의 한글 가독성과 자간 정밀도 구현. 두 폰트 모두 자간을 크기별로 세밀하게 조정하는 점이 공통.

### 3-2. Typography Scale

PC와 Mobile이 별도 스케일을 가짐 (Figma Text Style 기준, 52개 전수).

| 클래스 | Mobile | PC | Weight | Line-Height | Letter-Spacing (M / PC) | 용도 |
|--------|--------|-----|--------|-------------|------------------------|------|
| `text-display` | 38px | 52px | ExtraBold(800) | 120% | −2.8% / −3% | 마일스톤 숫자 전용 |
| `text-heading-xl` | 24px | 32px | Bold·SemiBold | 135% | −2.3% / −2.5% | 페이지 타이틀 |
| `text-heading-lg` | 20px | 24px | Bold·SemiBold | 135% | −1.2% / −2.3% | 주요 섹션 제목 |
| `text-heading-md` | 18px | 20px | Bold·SemiBold·Medium | 140% | 0% / −1.2% | 카드 제목, 서브 타이틀 |
| `text-heading-sm` | 16px | 18px | Bold·SemiBold·Medium | 140% | −0.6px / 0% | 작은 블록 제목 |
| `text-body-lg` | 15px | 16px | SemiBold·Medium·Regular | 165% | +1.0% / −0.6px | 강조 본문 |
| `text-body-md` | 14px | 15px | SemiBold·Medium·Regular | 165% | +1.3% / +1.0% | **기본 본문 (Default)** |
| `text-body-sm` | 13px | 14px | SemiBold·Medium·Regular | 160% | +1.8% / +1.3% | 보조 설명, 짧은 안내 |
| `text-label` | 12px | 12px | SemiBold·Medium·Regular | 150% | +2.3% / +2.3% | 배지, 버튼 라벨, 태그 |
| `text-caption` | 11px | 11px | SemiBold·Medium·Regular | 145% | +1~3% / +1% | 최하위 메타데이터 |

### 3-3. 자간 설계 원칙

Toss TDS와 동일한 철학: **Heading은 크기가 클수록 자간을 좁혀 무게감**, **Body부터는 가독성을 위해 양수 자간**.

- `text-display` ~ `text-heading-md`: 음수 자간 (압축감, 시각적 강조)
- `text-body-md` ~ `text-caption`: 양수 자간 (읽기 편안함, 호흡감)

### 3-4. 한글 & 숫자 특수 규칙

```tsx
// 한글 텍스트: text-ko 필수 (word-break: keep-all)
<p className="text-body-md text-text-primary text-ko">한글 내용</p>

// 타이머·변동 숫자: tabular-nums 필수
<div className="text-display font-extrabold tabular-nums">08:42</div>
```

**금지 패턴:**
```tsx
// ❌ Tailwind 기본 유틸
className="text-sm font-bold"
style={{ fontSize: 14, fontWeight: 700 }}

// ✅ NV 전용 클래스
className="text-body-md font-semibold"
className="text-heading-md text-text-primary text-ko"
```

---

## 4. Component Stylings

### 4-1. Buttons

7 variant × 4 size × 3 state = 84개 조합. Figma: `node-id 95:170`

**Variant 스펙**

| Variant | Background | Text Color | Border | 용도 |
|---------|-----------|-----------|--------|------|
| `primary` | `bg/inverse` | `text/inverse` | — | 최우선 CTA, 다크 계열 |
| `secondary` | `bg/surface` | `text/primary` | `border/default` | 보조 액션 |
| `brand` | `brand/default` | `text/on-brand` | — | 브랜드 CTA (세션 입장, 예약) |
| `live` | `status/success/solid` | `text/on-live` | — | 진행 중 세션 입장 |
| `danger-line` | transparent | `status/error/solid` | `status/error/solid` 1px | 위험 경고 (선택적) |
| `danger-fill` | `status/error/solid` | white | — | 위험 확정 (삭제, 강제 종료) |
| `ghost` | transparent | `text/primary` | — | 최소 존재감 텍스트 버튼 |

**Size 스펙**

| Size | Height | Padding H | Font | 최소 너비 |
|------|--------|-----------|------|---------|
| XL | 56px | 24px | `text-body-lg/semibold` | — (full-width) |
| LG | 48px | 20px | `text-body-md/semibold` | 120px |
| MD | 40px | 16px | `text-body-sm/semibold` | 80px |
| SM | 32px | 12px | `text-label/medium` | 60px |

**공통 규칙:**
- Radius: `rounded-lg` (8px) — pill 버튼은 `rounded-full`
- Transition: `transition-colors duration-150 ease-in-out`
- Disabled: `opacity-40 cursor-not-allowed` (이벤트 차단)
- 최소 터치 타깃: 44×44px (padding으로 히트 영역 확보)

### 4-2. Badges (NV 서비스 시맨틱)

Figma `node-id 101:161`. 7가지 서비스 의미를 가진 배지.
`live`, `host`, `first`, `female`, `closing`, `chat`, `closed`, `neutral`

**Type별 형태:**
- `solid`: 진한 단색 배경 + 흰/어두운 텍스트
- `pill`: 틴트 배경 + 색상 텍스트 (Toss의 Weak 개념)
- `outlined`: 틴트 배경 + 테두리 + 색상 텍스트

**공통 규칙:** `rounded-full` (999px) · `text-label` · Size: MD / SM

### 4-3. Cards

**SessionCard** — Figma `node-id 119:93`
- Variant: `default`, `live`, `closed`
- State: `default`, `hover`, `selected`
- Radius `rounded-xl` (12px), Padding `16px`

**HostSessionCard** — Figma `node-id 139:1411`
- type: `live` / `scheduled` / `ended` / `cancelled`
- Expansion: `collapsed` / `expanded`
- Device: `pc` (사이드 패널) / `mobile` (바텀시트)

### 4-4. Inputs & Forms

**Select / Dropdown**
- State: `Default`, `Hover`, `Selected`, `Disabled`, `Open`, `Error`
- Radius: `rounded-lg` (8px)

### 4-5. Navigation

**PC (≥1000px):** `ShellNavButtonDesktop`, `AppHeader` (PC)
- 활성: `brand/default` 컬러

**Mobile (<1000px):** `ShellNavButtonMobile`, `BottomAppNav`, `AppHeader` (Mobile)
- 하단 탭바 (Bottom Tab Bar)
- 활성: `brand/default`
- 비활성: `text/tertiary`

### 4-6. Status Badge (시스템)

Figma `node-id 98:50`. 시스템 상태 표시 (서비스 배지와 구분).
- color: `success` / `warning` / `error` / `info` / `neutral`
- type: `pill` / `solid`
- size: LG / MD / SM

### 4-7. Avatar & Toggle & Chip

**Avatar** — size: XSM / SM / M / LG / XLG / type: initial / emoji / image / `rounded-full`

**Toggle** — off / on / disabled. 컬러: default, yellow, blue.

**Chip (Filter Chip)** — Default, Hover, Open, Selected, Disabled. `rounded-full`

---

## 5. Layout Principles

### 5-1. Spacing Scale

Base unit: **4px**

| 토큰 | 값 | 주요 용도 |
|------|----|---------|
| `space-1` | 4px | 아이콘-텍스트 간격, 극소 간격 |
| `space-2` | 8px | 카드 내 요소 간격, 배지 간 간격 |
| `space-3` | 12px | Compact 패딩, 칩 내부 패딩 |
| `space-4` | 16px | **카드 내부 패딩 기본**, 버튼 H 패딩 LG |
| `space-5` | 20px | LG 버튼 패딩, 섹션 내 요소 간격 |
| `space-6` | 24px | 섹션 간 마진, XL 버튼 패딩 |
| `space-8` | 32px | 대형 섹션 여백 |
| `space-10` | 40px | 페이지 상단 패딩 |
| `space-12` | 48px | 섹션 구분자 |
| `space-16` | 64px | 랜딩 섹션 대형 여백 |

### 5-2. Grid & Breakpoint

**단일 분기점: 1000px (Mobile-first)**

| 환경 | 폭 조건 | 레이아웃 | 내비게이션 | 다이얼로그 |
|------|--------|---------|---------|---------|
| Mobile | < 1000px | 1열 스택 | 하단 탭바 | Bottom Sheet |
| PC | ≥ 1000px | 2~4열 그리드 / 사이드 패널 | 상단 GNB | Modal (중앙) |

### 5-3. Border Radius 표준

| 요소 | 클래스 | 값 |
|------|--------|-----|
| 세션 카드, 일반 컨테이너 | `rounded-xl` | 12px |
| 버튼 (기본), 입력 필드, Select | `rounded-lg` | 8px |
| Pill 버튼 / 배지 / 칩 / 타임블록 바 / 아바타 | `rounded-full` | 999px |
| 모달 | `rounded-2xl` | 16px |
| 바텀시트 상단 | `rounded-t-[20px]` | 20px |

### 5-4. 정보 밀도 원칙

- 한 카드에 담는 정보: **최대 5가지**
- 초과 시: 아코디언 또는 상세 패널로 분리
- 텍스트가 빽빽하면 ADHD 유저는 읽기를 포기한다 → 여백은 예산보다 넉넉하게

---

## 6. Depth & Elevation

그림자는 차갑고 탁한 검정이 아닌 **웜톤 세피아 투명 브라운** — `rgba(21, 14, 7, α)` — 을 사용해 배경의 따뜻한 크림톤과 자연스럽게 어울린다.

| 레벨 | 클래스 | Light 스펙 | Dark 스펙 | 용도 |
|------|--------|-----------|---------|------|
| Level 0 | `shadow-none` | — | — | 기본 평면, 배경 |
| Level 1 | `shadow-sm` | `rgba(21,14,7,0.08)` y:1 blur:3 | `rgba(0,0,0,0.30)` y:1 blur:3 | 토글, 칩, 미세 버튼 |
| Level 2 | `shadow-md` | `rgba(21,14,7,0.12)` y:2 blur:10 | `rgba(0,0,0,0.40)` y:2 blur:10 | **카드 Hover**, 드롭다운 |
| Level 3 | `shadow-lg` | `rgba(21,14,7,0.16)` y:8 blur:32 | `rgba(0,0,0,0.50)` y:8 blur:32 | **모달**, 바텀시트 |
| Level 4 | `shadow-xl` | `rgba(21,14,7,0.22)` y:16 blur:48 | `rgba(0,0,0,0.60)` y:16 blur:48 | 툴팁, 플로팅 버튼 |

### Surface 계층 구조 (Light 기준)

```
bg/page        #faf9fa  ← 캔버스 최하단 (Warm cream)
  └─ bg/subtle   #faf9fa  ← 구분 필요 시 (미세 차이, 배경 구역)
       └─ bg/surface  #ffffff  ← 카드, 모달 (White)
            └─ bg/surface-hover  #efeeed  ← Hover 반응면
```

**그림자 철학:**
- 카드 기본 상태: `shadow-none` + `border/subtle` 테두리로 구분
- 카드 Hover: `shadow-md` 등장 (인터랙션 피드백)
- 모달·바텀시트: `shadow-lg` (공간적 분리)
- Video Room: 반투명 검정 패널, 그림자 없이 불투명도로만 처리

---

## 7. Do's and Don'ts

### Do ✅

- **Semantic 토큰 우선**: `text/primary`, `bg/surface`, `border/subtle` 등 항상 토큰으로
- **포인트 컬러 1개 원칙**: Yellow가 보이는 화면에 다른 강조색 절대 동시 사용 금지
- **Radius 3원칙 고수**: 카드 `rounded-xl` / 버튼 `rounded-lg` / 배지 `rounded-full`
- **Transition 명시**: `transition-{property} duration-150 ease-in-out` — duration·easing 항상 포함
- **text-ko + tabular-nums**: 한글 블록에 `text-ko`, 타이머에 `tabular-nums` 누락 없이
- **여백 넉넉하게**: 정보 밀도를 낮게 유지, ADHD 유저 이탈 방지
- **상태 삼중 표현**: 색 + 텍스트 + 아이콘 조합 (색만으로 상태 전달 금지)
- **Figma Variables 바인딩**: hex 직접 입력 금지

### Don't ❌

- `dark:bg-gray-900` 등 Tailwind `dark:` 유틸 하드코딩 — CSS 변수 자동 전환 사용
- `text-sm`, `text-lg` 등 Tailwind 기본 타이포 유틸 — NV 전용 클래스만
- `#ffbf0a`, `#0b0a0a` 등 HEX 직접 입력 — 반드시 토큰으로
- `rounded-md`, `rounded-3xl` 등 비표준 radius — 3원칙 외 금지
- 차가운 블루-그레이 (Tailwind `slate`, `gray`, `zinc`) — Warm Neutral만
- 한 화면에 강조색 2개 이상 — 주의 분산 유발
- `transition-shadow` 단독 — duration·easing 없는 transition 금지
- 카드 기본 상태에 shadow — border로 구분, shadow는 hover 전용
- `font-weight: 800` 직접 — `font-extrabold`이며 `text-display` 전용
- shadcn 컴포넌트 직접 수정 — `/components/nv/`에서 래핑
- 세리프 폰트를 UI 제목에 사용 — 로고 전용
- "성과를 올려야 한다"는 압박감을 주는 UI 패턴 — 도움 도구, 압박 도구가 아님

---

## 8. Responsive Behavior

### 8-1. Breakpoint 전략

**단일 분기점 1000px — Mobile-first. 중간 태블릿 분기 없음.**

```css
/* Mobile default */
.container { padding: 0 16px; }
.session-grid { grid-template-columns: 1fr; gap: 8px; }

/* PC override */
@media (min-width: 1000px) {
  .container { padding: 0 32px; }
  .session-grid { grid-template-columns: repeat(2, 1fr); gap: 12px; }
}
```

### 8-2. 컴포넌트별 반응 규칙

| 컴포넌트 | Mobile (<1000px) | PC (≥1000px) |
|---------|----------------|-------------|
| Navigation | 하단 탭바 | 상단 GNB / 좌측 사이드바 |
| Dialog | Bottom Sheet (하단 슬라이드) | Modal (중앙 페이드) |
| Session 목록 | 1열 세로 리스트 | 2~3열 그리드 |
| HostSessionCard | collapsed (축약) | expanded (확장) |
| Typography | Mobile 스케일 | PC 스케일 (display 52px) |
| 여백 padding | 16px | 32px |

### 8-3. 터치 타깃 & 접근성

- 모든 인터랙티브 요소: **최소 44×44px** 터치 히트 영역
- 버튼이 시각적으로 작더라도 padding으로 히트 영역 확보
- 네비 탭 항목: min-height 44px · min-width 48px
- 색 + 텍스트 + 아이콘 삼중 상태 표현 필수

### 8-4. 애니메이션 스펙

| 상황 | transition | timing |
|------|-----------|--------|
| 기본 Hover / Active (카드, 버튼) | `transition-shadow` | `duration-150 ease-in-out` |
| 탭 전환 | `transition-colors` | `duration-150 ease-in-out` |
| Modal 열림 | `transition-[opacity,transform]` | `duration-200 ease-out` |
| Bottom Sheet 슬라이드업 | `transition-transform` | `duration-[280ms] ease-out` |
| Bottom Sheet 슬라이드다운 | `transition-transform` | `duration-[240ms] ease-in` |

**ADHD 원칙**: 과도한 애니메이션은 산만함 유발 → 목적이 명확할 때만 사용. 화려한 이펙트보다 자연스러운 상태 전환.

---

## 9. Agent Prompt Guide

### 9-1. 색상 빠른 참조 (토큰 → 역할)

```
배경:     bg/page        → 최하단 캔버스 (warm-gray/50)
          bg/surface     → 카드, 모달 (commom/white)
          bg/inverse     → 반전/다크 배경 (warm-gray/800)

텍스트:   text/primary   → 본문, 강조 (neutral-gray/800)
          text/secondary → 보조 설명 (neutral-gray/700)
          text/tertiary  → 메타, 시간 (neutral-gray/500)
          text/disabled  → 비활성 (neutral-gray/350)

테두리:   border/subtle  → 카드 기본 선 (neutral-gray/100)
          border/default → 입력 기본 선 (neutral-gray/200)
          border/focus   → 포커스 링 (neutral-gray/350)

브랜드:   brand/default  → Yellow CTA 버튼 (yellow/300)
          brand/text     → Yellow 텍스트 포인트 (yellow/550)

상태:     status/success → Live/진행 (green/50)
          status/info    → Focus타임/정보 (blue/50)
          status/warning → Host/주의 (amber/50)
          status/error   → 마감/에러 (red/50)

NV 전용:  timeblock/focus|break|checkin|review → Timeblock 바 전용
          session/live/bg|border|dot|text → Live 세션 표시
          video/bg|bar-bg|ctrl-bg → 화상 룸 오버레이
```

### 9-2. Figma 작업 순서

```
1. get_metadata      → 페이지 구조 파악
                       fileKey: dXyFRq12qiPtQlDLaFOAu5
2. get_variable_defs → 현재 토큰 스냅샷 확인 (Figma Desktop에서 레이어 선택 후)
3. get_design_context→ 구현 대상 코드 힌트·에셋 URL 수집
4. get_screenshot    → 시각 기준 확보, 구현 후 1:1 비교
```

### 9-3. 즉시 사용 가능한 컴포넌트 프롬프트

**SessionCard**
```
SessionCard 컴포넌트를 만들어줘.
- bg: bg-nv-session-card-bg (white)
- border: 1px border-nv-session-card-border rounded-xl
- 제목: text-heading-md font-bold text-text-primary text-ko
- 메타(시간): text-body-sm text-text-tertiary text-ko
- hover: hover:shadow-md transition-shadow duration-150 ease-in-out
- live 상태: bg-nv-session-live-bg, border-nv-session-live-border border-[1.5px]
- 배지들: rounded-full text-label
```

**Brand CTA 버튼**
```
Primary Brand 버튼 (XL)을 만들어줘.
- bg-brand-default text-text-on-brand
- rounded-lg h-[56px] px-6
- hover: bg-brand-hover, transition-colors duration-150 ease-in-out
- disabled: opacity-40 cursor-not-allowed pointer-events-none
- font: text-body-lg font-semibold
```

**타임블록 바**
```
TimeblockBar 컴포넌트를 만들어줘.
- Focus: bg-nv-timeblock-focus
- Break: bg-nv-timeblock-break
- Checkin: bg-nv-timeblock-checkin
- Review: bg-nv-timeblock-review
- rounded-full, 높이 4-8px (variant별)
- 텍스트: text-nv-timeblock-text, text-caption
```

**마일스톤 카운터**
```
세션 완료 수 표시를 만들어줘.
- text-display font-extrabold tabular-nums text-text-primary
- 숫자 자릿수 바뀔 때 레이아웃 흔들림 없이 (tabular-nums 필수)
- bg: milestone/hero-bg/p100 등 진행률에 따라
```

**Video 컨트롤 바**
```
화상 룸 하단 컨트롤 바를 만들어줘.
- 바 배경: bg-nv-video-bar-bg (#0d0c0b at 85% opacity)
- 버튼: bg-nv-video-ctrl-bg (white 12%)
- 음소거: bg-nv-video-ctrl-mute-bg (red 80%)
- 발언 링: ring-nv-video-speaking-ring (#5ab771)
```

### 9-4. 디자인 판단 기준 3가지

1. **"여기는 안전하다"** — 첫인상이 따뜻하고 압박 없는가?
2. **"눈이 어디로 가야 할지 스스로 안내되는가"** — 정보 위계가 명확한가?
3. **"한 화면에 강조색 1개인가"** — 포인트 컬러 원칙 지키는가?

---

*Token 진실 소스: Figma Variables (fileKey `dXyFRq12qiPtQlDLaFOAu5`)*
*코드 토큰과 불일치 시 Figma → CSS 토큰 → 이 문서 순으로 갱신*
*Toss TDS 참조 파일: `DXV2c3Z7nHoezz5E9cZi2N` (Badge 구조·컬러 레이어 설계 참고)*