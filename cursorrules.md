# Nevertheless Design System — Cursor Rules

# **원본 = 이 파일** (`BD_design/cursorrules.md`). Cursor 자동 적용용으로 동일 본문을 `.cursor/rules/nevertheless-design-system.mdc`(YAML frontmatter + alwaysApply)에 복제한다. `.cursor/rules/cursorrules.md`는 두지 않는다 — 중복·오염 방지.

# Copilot 사용 시: `.github/copilot-instructions.md`에 동일 내용 복사.

> v5.3.1 기준 | nevertheless-design-system-v5.css + nevertheless-tailwind-v5.js  
> 변경: **공식 Figma 파일 URL·fileKey 고정 반영** / v5.3: Desktop MCP 스냅샷·제작 순서·MCP 도구명

---

## 서비스 컨텍스트

- **서비스명**: Nevertheless (네버더레스) — 바디더블링 서비스
- **스택**: Next.js · React · Tailwind CSS v3 · shadcn/ui
- **타겟**: 20-30대 한국 여성, ADHD/ADD 또는 실행력에 어려움을 겪는 사람
- **브랜드 톤**: 따뜻하고, 솔직하고, 가볍다. 판단 없는 공간.
- **태그라인**: "같이 있으면 할 수 있어"
- **breakpoint**: **1000px** (mobile-first, 단일 분기점)

---

## 제작 운영 순서 (반드시 이 순서)

디자인 시스템은 Figma에 등록되어 있으나, **한 번에 모든 화면·분자 컴포넌트를 완성하려 하지 말 것.**

1. `**docs/FLOWS.md` 순서대로 화면 단위** — `1`번부터: HTML 와이어(Read) + `SPEC.md` + 기획을 맞춘 뒤, 그 화면 조합·Figma 작업을 진행한다.
2. **컴포넌트는 플로우 안에서 갭으로** — 해당 화면에 필요한데 라이브러리에 없을 때만 원자·분자를 **그때** 제작한다. (별도로 원자만 먼저 끝내는 단계는 필수 아님.)
3. **와이어프레임** — 전체 페이지를 한 번에 확정하려 하지 말고, **지금 순번 화면**의 블록과 스펙을 우선 일치시킨다.
4. **분자·템플릿** — `SessionCard` 등은 기존 컴포넌트 **조합·상태 확장**을 우선하고, 새 조각은 갭 목록에 올린 뒤 만든다.

**저장소 폴더**: 와이어는 `wireframes/`, 플로우·제작 순서는 `docs/FLOWS.md`, 세션 연속용 스냅샷은 `docs/CURRENT.md`. 사용 순서는 `docs/README.md` 참고. **BD_design에서의 작업 순서·CURRENT/SPEC 갱신 빈도·Figma 명세**는 `.cursor/rules/bd-workflow.mdc`(alwaysApply)가 단일 기준이다.

---

## Figma 소스 (MCP로 검증한 기준)

- **공식 링크**: [바디더블링 플랫폼 V1 (Figma)](https://www.figma.com/design/dXyFRq12qiPtQlDLaFOAu5/)
- **MCP `fileKey` (고정)**: `dXyFRq12qiPtQlDLaFOAu5` — URL `/design/` 뒤 세그먼트와 동일. `plugin-figma-figma`·REST·`use_figma` 호출 시 이 값을 쓴다.
- **팀**: NeverTheLess (네버더레스)
- **파일**: 바디더블링 플랫폼 V1
- **작업 캔버스**: **Page 1** — 디자인 시스템·핵심 컴포넌트가 모여 있음
- `**node-id` 파싱**: 링크에 `?node-id=88-27` 형태가 있으면 MCP용 노드 ID는 `88:27`처럼 **하이픈을 콜론으로 치환**한다.
- **Page 1 캔버스 (참고 ID)**: `88:27` — 레이어 구조를 옮기면 바뀔 수 있으니, 불일치 시 `fileKey`만 넣고 상위 페이지부터 `get_metadata`로 다시 조회한다.
- **토큰 진실 소스**: Figma Variables (`get_variable_defs`로 스냅샷 가능). 코드 토큰과 불일치하면 **Figma → CSS/JS 토큰 → 이 문서** 순으로 맞춘다.

### Page 1에 존재하는 컴포넌트 (이름 기준)

에이전트는 신규 제작 전 **이미 있는지 Figma에서 확인**한다.


| 영역    | Figma 컴포넌트·세트                                                                                                                            |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 액션    | `Button` (variant: primary, secondary, brand, live, danger-line, danger-fill, ghost / size: XL·LG·MD·SM / state: default·hover·disabled) |
| 상태    | `Status Badge` (color: success, warning, error, info, neutral / type: pill, solid / size: LG·MD·SM)                                      |
| 제품 배지 | `Badge` (color: live, host, first, female, closing, chat, **closed** / type: outlined, pill, solid, **text-only**(live) / size: MD, SM)  |
| 아바타   | `Avatar` (size: XSM, SM, MD, LG / type: initial, emoji, image)                                                                           |
| 기타 입력 | `Toggle`, `Chip`, **`Select`** (`state=default|hover|selected|disabled|error`), **`Dropdown`** (`open=no|yes`, Trigger=Select + Menu)   |
| 세션 UI | `TimeblockBar`, `SessionCard` (variant: default, live, **closed** / state: default, hover, selected)                                     |
| 호스트   | `HostSessionCard` (type: live, scheduled, ended, cancelled / Expansion, device, state)                                                   |
| 아이콘   | `icon` 섹션 내 `arrow` 등                                                                                                                    |


**입력 원자**: `Text Field` (component set, `state=default|focus|error|disabled`) — Section `Atoms — Foundation (NV)` 내.

**Page 2 (동일 fileKey, §1-1 셸)**: `G-01a / ShellNavButtonDesktop`, `G-01b / ShellNavButtonMobile` (네비 1칸·`state` 4종), `N-02 / AppHeader`, `N-03 / BottomAppNav`, `N-02m / AppHeaderMobileTop`. 제작 규칙: **Local Text Style** + **Variable** 바인딩, 항목은 **버튼 히트**·상태 베리언트 — `bd-workflow.mdc`.

Page 1 메타데이터에 없는 일반 컴포넌트(예: Modal, Textarea)는 **아직 없을 수 있음** — 페이지 작업 시 갭으로 정의 후 제작한다.

---

## 폴더 구조

```
components/
  ui/           ← shadcn/ui 기반 General 컴포넌트
  nv/           ← Nevertheless 전용 컴포넌트
    session/    ← 세션 탐색·예약 관련
    room/       ← 세션 진행 화면 관련
    host/       ← 호스트 전용
    common/     ← NV 공통 (LiveBadge, TimeblockBar 등)
```

shadcn 컴포넌트 직접 수정 금지 → `/components/nv/`에서 래핑.

---

## 절대 규칙

### 컬러

```tsx
// ❌ 절대 금지
style={{ color: '#0b0a0a' }}
className="bg-[#ffbe00]"
color: rgba(11, 10, 10, 0.1)

// ✅
className="text-text-primary bg-brand-default border-border-subtle"
color: var(--color-text-primary);
```

**토큰 계층 우선순위**

1. Component 토큰: `nv-badge-`* / `nv-session-*` / `nv-video-*` / `nv-milestone-*`
2. Semantic 토큰: `bg-*` / `text-*` / `border-*` / `brand-*` / `status-*`
3. Primitive 직접 참조: 불가피할 때만

**사용 가능한 토큰 prefix**

```
Semantic:  bg-page / bg-surface / bg-surface-hover / bg-subtle / bg-inverse / bg-overlay
           border-subtle / border-default / border-strong / border-focus / border-disable
           text-primary / text-secondary / text-tertiary / text-quaternary / text-disabled
           text-inverse / text-on-brand / text-on-live / text-link
           brand-default / brand-hover / brand-subtle / brand-text
           status-success-* / status-warning-* / status-error-* / status-info-*

NV 전용:   nv-session-live-* / nv-session-focus-* / nv-session-card-*
           nv-timeblock-{checkin|focus|break|review}
           nv-badge-{live|host|first|female|closing|chat|closed|neutral}-{outlined|pill|solid}-{bg|border|text|text-on}
           nv-milestone-hero-bg-* / nv-milestone-ring-*
           nv-banner-{yellow|blue|green|red}-*
           nv-video-*
```

**Figma Variables와 의미 매핑 (코드에서는 위 토큰으로만 표현)** — 스냅샷 예:


| Figma variable         | 예시 값 (참고용, 코드에 직접 쓰지 말 것) |
| ---------------------- | ------------------------- |
| `text/primary`         | `#0b0a0a`                 |
| `text/secondary`       | `#38342f`                 |
| `text/tertiary`        | `#6c6660`                 |
| `text/quaternary`      | `#7b7671`                 |
| `text/disabled`        | `#938d87`                 |
| `bg/page`, `bg/subtle` | `#faf9fa`                 |
| `bg/surface`           | `#ffffff`                 |
| `bg/inverse`           | `#151311`                 |
| `brand/default`        | `#ffbe00`                 |
| `brand/hover`          | `#ebab00`                 |
| `border/default`       | `#d3cec9`                 |
| `border/subtle`        | `#e4e2df`                 |


### 타이포그래피

**Figma**: 글꼴 **Pretendard Variable**; PC/Mobile별 Text Style이 변수로 구분됨 (예: `PC/text-body-md/semibold`, `Mobile/text-body-sm/medium`). 코드 클래스와 픽셀이 어긋나면 **Figma Text Style 스펙을 우선**하고 CSS/테일윈드 토큰을 갱신한다.

```tsx
// ❌
className="text-sm font-bold"
style={{ fontSize: 14, fontWeight: 700 }}

// ✅
className="text-body-md"
className="text-heading-md text-text-primary text-ko"
```


| 클래스               | 모바일  | PC   | weight | 용도      |
| ----------------- | ---- | ---- | ------ | ------- |
| `text-display`    | 38px | 52px | 800    | 마일스톤 숫자 |
| `text-heading-xl` | 24px | 32px | 700    | 페이지 타이틀 |
| `text-heading-lg` | 20px | 24px | 700    | 섹션 제목   |
| `text-heading-md` | 18px | 20px | 600    | 카드 제목   |
| `text-heading-sm` | 15px | 16px | 600    | 서브 타이틀  |
| `text-body-lg`    | 15px | 16px | 400    | 강조 본문   |
| `text-body-md`    | 14px | 15px | 400    | **기본값** |
| `text-body-sm`    | 13px | 14px | 400    | 보조 설명   |
| `text-label`      | 12px | 12px | 500    | 배지·라벨   |
| `text-caption`    | 11px | 11px | 400    | 메타      |


### 한글 / 타이머

```tsx
// 한글 텍스트: text-ko 필수
<p className="text-body-md text-ko">한글 내용</p>

// 타이머: tabular-nums 필수
<div className="text-display font-extrabold tabular-nums">08:42</div>
```

### 다크 모드

```tsx
// ✅ CSS 변수 자동 전환
<div className="bg-bg-surface text-text-primary" />

// ❌ dark: 클래스 방식 금지
<div className="bg-white dark:bg-gray-900" />
```

---

## Border Radius

Tailwind 기본 `rounded-*` 임의 사용 금지. 아래 기준 고정.


| 요소             | 클래스                | 값     |
| -------------- | ------------------ | ----- |
| 세션 카드          | `rounded-xl`       | 12px  |
| 버튼 (기본)        | `rounded-lg`       | 8px   |
| 버튼 (pill) / 배지 | `rounded-full`     | 999px |
| 입력 필드          | `rounded-lg`       | 8px   |
| 모달             | `rounded-2xl`      | 16px  |
| 바텀시트 상단        | `rounded-t-[20px]` | 20px  |
| 타임블록 바         | `rounded-full`     | 999px |
| 아바타            | `rounded-full`     | 50%   |
| 일반 컨테이너        | `rounded-xl`       | 12px  |


```tsx
// ❌
'bg-nv-session-card-bg border rounded-lg p-4'   // 카드에 rounded-lg

// ✅
'bg-nv-session-card-bg border rounded-xl p-4'   // 카드는 rounded-xl
```

---

## Transition

`transition-*` 단독 사용 금지. duration · easing 반드시 명시.


| 상황                         | 클래스 조합                                                 |
| -------------------------- | ------------------------------------------------------ |
| 기본 hover · active (카드, 버튼) | `transition-shadow duration-150 ease-in-out`           |
| 모달 열림                      | `transition-[opacity,transform] duration-200 ease-out` |
| 바텀시트 슬라이드업                 | `transition-transform duration-[280ms] ease-out`       |
| 탭 전환                       | `transition-colors duration-150 ease-in-out`           |


```tsx
// ❌
'shadow-sm hover:shadow-md transition-shadow cursor-pointer'

// ✅
'shadow-sm hover:shadow-md transition-shadow duration-150 ease-in-out cursor-pointer'
```

---

## Figma MCP 작업 규칙

### 클라이언트 구분

- **Figma Desktop MCP** (`user-Figma Desktop`): 사용자가 **해당 파일 탭을 연 상태**에서, `fileKey`·`nodeId`를 **빈 문자열**로 두면 **현재 활성 캔버스**에 대해 `get_metadata`, `get_variable_defs`, `get_design_context`, `get_screenshot`을 호출할 수 있다.
- **figma 플러그인 MCP** (`plugin-figma-figma`)·**Desktop에서 특정 파일을 URL로 지정**할 때: `fileKey` = `**dXyFRq12qiPtQlDLaFOAu5`**, `nodeId`는 위 링크의 `node-id` 또는 `get_metadata`로 얻은 ID를 사용한다. `**use_figma`(플러그인 API 스크립트)** 를 쓰기 전에는 반드시 **figma-use 스킬**을 따른다.

### Figma 제작 원칙 (에이전트·디자이너 공통)

- **Text Style**: 로컬에 등록된 스타일만 적용. 임의 타이포(수동 font/size/family)로 컴포넌트를 만들지 않는다.
- **컬러**: **Variables**에 바인딩(hex만 칠하지 않음). Paint Style이 없을 때는 Semantic·Component 변수가 기준이다.
- **네비·탭**: 항목마다 **버튼 프레임(히트 영역)** + 상태 베리언트(`default`·`hover`·`active`·`disabled`). 상위는 인스턴스 조합 + 오토레이아웃. (상세 절차는 `.cursor/rules/bd-workflow.mdc`.)

### `use_figma`(에이전트) — Pretendard·폰트

- `**use_figma` 런타임**에서는 Pretendard 등 Text Style 폰트 `**loadFontAsync` 실패가 흔함**. **중단·Inter 대체 금지**.
- **연결만으로 충분**: **Variables 바인딩** + `**textStyleId`에 Local Text Style 지정**. 사용자가 **데스크톱 Figma에서 열면** 올바른 폰트로 보임.
- 문자 편집이 막히면 **빈 문자·플레이스홀더** 또는 **인스턴스 복제**로 처리. **Variable·Text Style 연결이 폰트 선로드보다 우선**. (상세: `.cursor/rules/bd-workflow.mdc` 동명 절.)

### 읽기·구현 순서 (디자인 → 코드)

1. `**get_metadata`** — Page 1 전체 구조 파악 시 (Desktop) `nodeId`·`fileKey` **빈 문자열**로 현재 탭 사용, 또는 `**fileKey` `dXyFRq12qiPtQlDLaFOAu5`** + 해당 페이지 `nodeId`. 크기가 크면 필요한 프레임만 골라 재요청.
2. `**get_variable_defs**` — 같은 `nodeId`(페이지·캔버스)로 현재 파일 토큰 스냅샷 확보. 구현 전 값이 바뀌었는지 확인.
3. `**get_design_context**` — 구현 대상 컴포넌트·프레임 노드 ID를 지정해 코드 힌트·에셋 URL 수집.
4. `**get_screenshot**` — 시각 기준 확보; 구현 후 1:1 비교에 사용.

### 에셋 처리

- Figma MCP가 localhost URL로 이미지/SVG 반환 시 → 그 URL 그대로 사용
- 아이콘 패키지(lucide, heroicons 등) 신규 설치 금지 — 모든 에셋은 Figma 페이로드에서 가져옴
- localhost 소스가 있는 경우 placeholder 절대 생성 금지

### 구현 규칙

- Figma MCP 출력물(React + Tailwind)은 "디자인 의도"의 표현 — 최종 코드가 아님
- Figma에서 나온 Tailwind 유틸 클래스(`text-sm`, `bg-yellow-400` 등)는 반드시 NV 토큰으로 교체
- 기존 `/components/nv/` 컴포넌트 우선 재사용, 없을 때만 신규 생성
- 완료 전 스크린샷 비교 체크 필수 — 1:1 시각 일치 확인 후 완료

---

## Cursor + Figma MCP 워크플로우

### 컴포넌트 생성 프롬프트

```
파일: https://www.figma.com/design/dXyFRq12qiPtQlDLaFOAu5/ (fileKey dXyFRq12qiPtQlDLaFOAu5)
Desktop에서는 해당 파일 Page 1 탭을 연 뒤 get_metadata + get_variable_defs로 상태 확인하거나,
원격이면 동일 fileKey로 nodeId 지정해 조회한다.
[프레임/컴포넌트명]에 대해 get_design_context 후 [컴포넌트명] 구현해줘.

- cursorrules.md 전체 규칙 적용
- nevertheless-tailwind-v5.js 토큰만 사용, hex 하드코딩 금지
- 한글 텍스트 text-ko 필수
- 카드: rounded-xl / 버튼: rounded-lg / 배지: rounded-full
- transition은 duration-150 ease-in-out 명시
- /components/nv/[domain]/ 폴더에 생성
```

### 화면 생성 프롬프트

```
와이어는 레이아웃만 참고하고,
https://www.figma.com/design/dXyFRq12qiPtQlDLaFOAu5/ 의 Page 1 토큰·컴포넌트로 [화면명]을 만든다.

- 기존 /components/nv/ 컴포넌트 우선 조합
- 없는 컴포넌트만 Figma 갭 목록에 올리고 제작
- cursorrules.md 규칙 전체 적용
```

### Figma ↔ 코드 네이밍

- Figma Variable `text/primary` → `var(--color-text-primary)` → `text-text-primary`
- Figma Text Style `PC/text-body-md/semibold` 등 → 프로젝트 `text-body-md` 등과 매핑 테이블 유지 (충돌 시 Figma 우선)
- Figma Component `SessionCard` → `components/nv/session/SessionCard.tsx`

---

## 컴포넌트 레퍼런스

### General (shadcn 기반)

`Button` `Dropdown` `Badge` `Avatar` `AvatarStack` `TabBar` `Toggle` `Chip` `TextInput` `Textarea` `Modal` `BottomSheet` `Toast` `Tooltip` `Slider` `Confetti` `Shimmer` `StepIndicator` `SectionDivider` `DisabledField`

### Figma Page 1에 대응하는 기초 세트 (우선 구현·동기화)

`Button` `Status Badge`(시스템 상태) `Badge`(NV 제품 배지) `Avatar` `Toggle` `Chip` `TimeblockBar`

### NV 전용 — 세션 탐색

`DateTab` `FilterBar` `SessionCard` `SessionDetailPanel` `LiveBadge` `TimeGroupHeader`

### NV 전용 — 공통 타임블록

`TimeblockBar` `TimeblockDetailList`

### NV 전용 — 대기실

`CountdownTimer` `CameraPreview` `GoalItem` `GoalSubItem` `AIGoalGenerator` `VisibilityToggleRow` `GuestBanner`

### NV 전용 — 세션 진행

`VideoTile` `SessionStatusCard` `CurrentTaskCard` `SessionProgressBar` `MusicControl` `ControlBar` `ParticipantRow` `ChatMessage` `GoalPopup` `MiniFloatingOverlay` `ParticipantsPill`

### NV 전용 — 세션 종료

`SessionCompletionModal` `FeedbackModal`

### NV 전용 — 호스트

`HostDashboardSummary` `HostSessionCard` `SessionCreateForm` `ChoiceCard` `AutoTitlePreview` `TemplateRow` `SessionCancelModal` `SoundPanel` `TimeblocSwitchModal`

### NV 전용 — 마일스톤

`MilestoneModal`

---

## 금지 목록


| 금지                            | 대신                                                                   |
| ----------------------------- | -------------------------------------------------------------------- |
| hex 값 직접                      | CSS 변수 / Tailwind 토큰                                                 |
| `text-sm` `text-xs` `text-lg` | `text-body-sm` `text-caption` `text-body-lg`                         |
| `font-size: 14px`             | `text-body-md`                                                       |
| `font-weight: 800`            | `font-extrabold` (MilestoneHero 전용)                                  |
| `word-break: keep-all` 직접     | `text-ko`                                                            |
| `tabular-nums` 누락             | 타이머에는 필수                                                             |
| `dark:bg-*` 방식                | CSS 변수 자동 전환                                                         |
| Primitive 직접 (`yellow-400`)   | Semantic (`brand-default`)                                           |
| shadcn 직접 수정                  | `/components/nv/` 래핑                                                 |
| 카드에 `rounded-lg`              | `rounded-xl` (12px)                                                  |
| `transition-shadow` 단독        | `transition-shadow duration-150 ease-in-out`                         |
| 메타데이터 없이 Figma 구현 시작          | `get_metadata` → `get_variable_defs` → `get_design_context` (+ 스크린샷) |
| 아이콘 패키지 신규 설치                 | Figma 페이로드 에셋 그대로 사용                                                 |
| localhost 에셋 대신 placeholder   | localhost URL 그대로 사용                                                 |
| 모든 페이지·분자 컴포넌트를 한 번에 완성       | `**FLOWS.md` 순서·화면별 루프 + 갭일 때만 컴포넌트** (「제작 운영 순서」)                   |


