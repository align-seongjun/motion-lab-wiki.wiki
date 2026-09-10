# 상호작용 액션

> 최초 작성일: 2026-09-10

## 개요
`InteractionModule`([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical), Phase 12)이 제공하는
**캐릭터 쪽 단발 상호작용 동작** — 레버 내리기·버튼 누르기처럼 E 한 번에 클립 하나가 이동 위에
재생되고 그동안 이동이 잠긴다. 무엇을 눌렀는지(대상 탐지)·그래서 무슨 일이 생기는지(레버 → 문)는
게임 쪽 레이어의 요구사항이며 이 영역에 없다. 구역 기반의 옛 요구사항 FR-ML-060~062
([motion-lab-req-interaction-zones](motion-lab-req-interaction-zones))는 ADR-017 로 개정됐다.

## 기능 요구사항

### FR-ML-063: 단발 상호작용 액션 + 게임 훅
- **우선순위**: P0
- **설명**: `Player/Modules` 밑에 `InteractionModule` 노드를 두면 `interact` 액션(기본 E)에 `Interact`
  클립이 이동 위에 재생되고, 클립이 도는 동안 이동 입력이 무시되며(수평 속도 0, 중력·접지 유지),
  클립이 끝나면 `Locomotion` 으로 돌아온다. 재생 중의 재입력은 무시한다. 모듈은 액션 시작 시
  `interacted` 시그널을 내고, 키 대신 게임이 부를 수 있는 `interact() -> bool` 을 제공한다.
  `interact_action` 을 비우면 키 입력을 읽지 않는다. 클립은 tier 번들 `interaction.glb`
  (참조 `interaction/Interact`)에서 오며 모듈이 `setup()` 에서 등록한다([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)).
- **수용 기준**: `tests/test_interaction.gd` — 모듈 없는 `player_basic.tscn` 은 트리·상태·라이브러리가
  Phase 12 이전과 동일(격리) · 모듈 부착 시 E → `Interaction` 진입, `interacted` 1회, OneShot 활성,
  W 를 눌러도 수평 속도 < 0.01 m/s, 연타·`interact()` 무시, 클립 길이 후 `Locomotion` 복귀 및
  재이동 · `interact()` 직접 호출 · `interact_action = &""` 에서 E 무시. `tests/verify_addon_import.sh`
  — 빈 프로젝트 반입에서 같은 골든패스 통과.

## 제약사항
- 애드온은 대상을 탐지하지 않는다 — E 는 어디서든 액션을 낸다. 게이팅이 필요하면 게임이
  `interact_action` 을 비우고 조건부로 `interact()` 를 부른다.
- 클립은 `Interact` 하나다(레버·버튼 공용). 전용 클립은 M2M 저작 경로로 추가하고 `use_clip` export 로 갈아끼운다.
- 입력 라우터가 없어 모듈이 `Locomotion` 상태일 때만 직접 전이한다 — 두 번째 자유 입력 모듈이
  오면 라우터로 옮긴다([Phase 10 계획](motion-lab-plan-phase-10) seam 표).
