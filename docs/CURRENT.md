# 현재 작업 상태

> 마지막 갱신: 2026-04-06 — `wireframes/color-system-lab.html` 확장 (적용 계획 + Primitive/Semantic/Component 전후 비교 + Light/Dark UI 적용 프리뷰). 플로우 본 작업은 다음 **A4** 타임 그룹 헤더.

## 지금 하는 일

- **단계**: **플로우 1 — 참가자 세션 탐색** (`docs/FLOWS.md` 순서 1)
- **와이어**: `wireframes/1-1. 참가자_플로우_세션_탐색_화면_.html` (GNB는 **스펙** 우선)
- **보조 확인 화면**: `wireframes/color-system-lab.html` (컬러 톤 실험·비교 전용)
- **스펙**: `docs/specs/SPEC.md` §1-1
- **Figma**: Page 1 `Select` `296:263` · `Dropdown` `298:276` + `Avatar` 등, Page 2 **G-01a**, **G-01b**, **N-02**, **N-03**, **N-02m**, **WF 1-1 세션 탐색** `278:257`

## 1-1 실행 계획 (순서 고정)


| 단계     | 내용                                                                   | 상태                             |
| ------ | -------------------------------------------------------------------- | ------------------------------ |
| **0**  | Figma 인벤토리 → 갭만 제작 (Page 2 위주)                                       | 진행 중                           |
| **A1** | **G-01a/b** 네비 버튼 + **N-02**·**N-03**·**N-02m** (인스턴스·오토레이아웃·등록 스타일) | 완료                             |
| **A3** | 필터용 **Select / Dropdown** 패턴                                         | 완료                             |
| **A4** | **타임 그룹 헤더**                                                         | 대기                             |
| **B**  | PC 화면 프레임                                                            | 진행 중 (1-1 컬러 확인 와이어 `278:257`) |
| **C**  | 모바일 화면 프레임                                                           | 대기                             |
| **D**  | 프레임 옆 명세 + 검수                                                        | 대기                             |


## 다음에 할 일 (한 줄)

- **A4** 타임 그룹 헤더 컴포넌트 — **Text Style**·**Variable**·상태 베리언트
- 컬러 랩에서 확정된 웜톤 조정안을 `docs/specs/SPEC.md` 「기획·디자인 확정 로그」에 반영

## 관련 경로


| 구분       | 경로                              |
| -------- | ------------------------------- |
| 와이어 목차   | `wireframes/index.html`         |
| 플로우·화면 표 | `docs/FLOWS.md`                 |
| 스펙       | `docs/specs/SPEC.md`            |
| 디자인 원칙   | `docs/design/DESIGN.md`         |
| 에이전트 절차  | `.cursor/rules/bd-workflow.mdc` |
| 토큰·Figma | `cursorrules.md`                |


## 직전 합의 / 메모

- **Breakpoint 1000px**
- Figma 제작: **등록 Text Style** + **Variables**; 네비 항목은 **버튼** 단위·`default/hover/active/disabled` — `bd-workflow.mdc`·`cursorrules.md`·`DESIGN.md` 체크리스트
- `use_figma` 환경에서 Pretendard 로드가 실패할 수 있어, **Inter 등 대체 폰트로 바꾸지 않음** — **Variable·Local Text Style 연결**과 컴포넌트 인스턴스 위주로 두고, 문구는 인스턴스 기본값·플레이스홀더로 처리; 데스크톱 Figma에서 최종 타이포 확인
- 클로드 기준 웜톤 참고: 배경은 warm ivory, 텍스트/그레이는 warm tint, 브랜드는 clay 계열을 섞되 인터랙션 대비는 유지
- 컬러 랩에 시멘틱 그룹 조정 슬라이더(`bg/text/border/brand/status`) 및 `우리 vs Claude vs 조정안` 3열 비교 추가
- 컬러 랩에 전체 토큰 비교 루프 추가: **팔레트→시멘틱→컴포넌트** 각 레이어 전/후 시각화, 라이트/다크 UI 프리뷰(`Current/Proposed`) 4카드

## 완료 체크 (최근)

- **G-01a** `241:271` · **G-01b** `241:272` · **N-02** `241:321` · **N-03** `241:374` · **N-02m** `241:375` (Page 2, 약 y=200~)
- **WF 1-1 세션 탐색 (color check)** `278:257` (Page 2, y≈868~)
- **Select** `296:263` · **Dropdown** `298:276` (Page 1, y≈5280~)

