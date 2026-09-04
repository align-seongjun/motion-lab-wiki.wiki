# Phase 7 — `player.gd` FSM 분해

> 최초 작성일: 2026-09-03
> 근거: [ADR-008](motion-lab-adr-008-player-state-machine)

## 목표

약 1004줄 단일 스크립트 `godot-test/scenes/player/player.gd`를, 관심사별 컴포넌트 +
이동모드 유한상태기계(FSM)로 분해한다. 사용자 체감 기능은 **변하지 않는다** —
[Phase 6](motion-lab-plan-phase-6)이 만든 골든패스 + `test_clips.gd` + `run.sh`
게이트가 회귀 안전망이고, 각 task는 "이전과 동일하게 통과"를 완료 기준으로 한다.

FSM 형태는 **ADR-008 = 이동모드 FSM + 재생 컴포넌트, 콤보만 상태로 승격**이다.
전면 동작별 FSM(공격·감정표현마다 상태 클래스)은 채택하지 않는다.

## 선행 관계

- [Phase 6](motion-lab-plan-phase-6) 머지 완료 전제(godot `main@1b5593b`). `run.sh`
  게이트 green이 기준선.
- [ADR-001](motion-lab-adr-001-single-oneshot-action-node)의 단일 OneShot 트리는
  **유지**한다. 이 Phase는 `AnimSet.build`가 만드는 트리 구조를 건드리지 않는다 —
  `scenes/player/anim_set.gd`는 불변(단, `_action_clip` 노드 참조 획득 코드가
  `player.gd` → `ActionAnim`으로 이동).
- 클립 이음매 실수정(마일스톤 `클립 품질 — 루프 이음매`, godot #7/#8/#9)과 독립.
  이 Phase는 `clip_metrics.json` golden을 **바꾸지 않는다** — 리팩터가 golden에
  diff를 내면 그것은 회귀다.

## 범위

**In**
- `player.gd`에서 카메라 / 동작 재생 / 턱 탐지 / 구역 상호작용 / 전투를 별도
  스크립트로 추출(동작 불변).
- `StateMachine` + `PlayerState` 베이스 + 상태 7개(`Locomotion` / `Airborne` /
  `Climb` / `Hang` / `Slide` / `Interaction` / `Combo`).
- `player.gd`를 CharacterBody3D 호스트(노드 refs + 공유 캐릭터 상태 + 포워딩
  관측 표면)로 축소.
- `tests/test_playground.gd`의 내부 필드 직접 쓰기를 `player.reset_state()`로 이관.
- 위키: ADR-008, `arch-character-state-machine` 재작성, `arch-animation-tree`
  주석, 통합 스냅샷, `setup` 파일 목록, glossary.

**Out**
- `AnimSet.build` 트리 구조 / `anim_set.gd`의 `STANCES` 테이블 / `clip_metrics.json`.
- `scenes/stage/*` · `scenes/inspector/*` · `scenes/ui/hud.gd` — Phase 6 산출물 불변.
- 감(感) 조정(xfade/fadein/CHAIN_LEAD 재튜닝), 클립 이음매 수정.
- 새 게임플레이 기능. 이동/전투 파라미터 값 변경.
- 전면 동작별 상태 승격(단발 공격·감정표현·구역 단발은 `ActionAnim` 재생 유지).

## 초기화 순서 (`player.gd::_ready`)

구현 시 이 순서를 지킨다 — 컴포넌트는 생성자 주입으로 의존을 받으므로 순서가 고정이다.

1. `add_to_group("player")`
2. `AnimSet.build(_tree, _player)` — 트리 조립(먼저).
3. `_anim := ActionAnim.new(_tree, _player)` — 생성자 안에서 `tree_root`의
   `ActionA`/`ActionB` 노드 참조를 잡는다(현재 `player.gd::_ready` 3~4행).
4. `_ledge := LedgeSensor.new(self)`
5. `_zone := ZoneInteractor.new(self, _sensor, _anim)`
6. `_combat := Combat.new(self, _anim)`
7. `_camera`(CamPivot에 부착된 `CameraRig` 노드) 참조 획득 + `mouse_sensitivity` 전달.
8. `ctx := {anim = _anim, ledge = _ledge, zone = _zone, combat = _combat, camera = _camera, machine = _machine}`
9. `_machine := StateMachine.new()` → 상태 7개를 `_machine.add(name, State.new(self, ctx))`로 등록 → `_machine.start(&"Locomotion")`
10. `_mesh.rotation = Vector3(0, PI, 0)` · `_apply_stance()` · `Input.mouse_mode = CAPTURED`

## 컴포넌트 의존 그래프

```
CameraRig     → Input                         (독립; 노드 자체 _ready/_process)
ActionAnim    → _tree, _player, AnimSet
LedgeSensor   → world_3d.direct_space_state
ZoneInteractor→ _sensor, host(_apply_stance/_set_stance), ActionAnim, scene groups(pushable/cart)
Combat        → host(_stance/_mesh facing), ActionAnim
StateMachine  → states
PlayerState   → host, ctx{anim, ledge, zone, combat, camera, machine}
```

순환 없음. 상태는 `ctx.machine.transition_to()`로만 서로를 참조한다(직접 상태 인스턴스 참조 금지).

## 검증 기준 (모든 task 공통)

각 task 커밋 전:

1. `bash godot-test/tests/run.sh` 종료 코드 0, allowlist 밖 WARNING/ERROR 0
   (= 골든패스 실패 0, `test_clips`/`test_stage`/인스펙터 스모크 통과).
2. `tests/golden/clip_metrics.json` **diff 0** — 리팩터가 클립 측정값을 바꾸면 회귀.
3. `git diff --stat`로 그 task가 건드린 파일이 계획된 범위 안인지 확인.

기능 완성(전체 Phase) 기준: 위 + `player.gd`가 400줄 이하 + `scenes/player/`의
어떤 파일도 한 관심사만 가짐 + `test_playground.gd`가 상태 7개를 전부 최소 1회 밟음.

## 작업 항목 (파일 단위 · 각 = 독립 커밋)

> 7-2~7-6은 **동작 불변 순수 추출**(FSM 없이 먼저). 7-7~7-12가 FSM 카브.
> 7-1/7-14가 문서 북엔드.

> **이 목록은 진행 추적기가 아니다** — 착수 시점에 확정한 동결 스펙이다. 완료
> 여부는 GitHub 이슈([#11](https://github.com/align-seongjun/motion-lab-godot/issues/11)–[#24](https://github.com/align-seongjun/motion-lab-godot/issues/24))와
> `progress.md` 변경로그가 정본. 이 문서는 스펙 자체가 바뀔 때만 고친다.

### 7-1. ADR-008 + arch 개정 (`motion-lab-wiki`, main 직접 커밋 — 구현 전 선행)

- 7-1a. [ADR-008](motion-lab-adr-008-player-state-machine) 작성 + `adr-index` 행 추가.
- 7-1b. `arch-character-state-machine` 재작성(플래그 조합 → FSM + 컴포넌트,
  상태 7개 표, `PlayerState` 인터페이스). `arch-animation-tree`에 "스크립트 레이어만
  FSM화, `AnimSet.build` 트리 불변" 한 문단. `architecture-index` 갱신.
- 7-1c. [ADR-001](motion-lab-adr-001-single-oneshot-action-node) 상태를
  `Accepted (스크립트 상태 관리는 ADR-008로 개정 — 트리는 유지)`로. ADR 본문은 불변.
- 7-1d. `plan/phase-7/` + `plan-index` + `motion-lab-plan.md` + `plan-overview` 행 추가.

### 7-2. `CameraRig` 추출 (`godot-test`, 브랜치 `feat/phase-7-player-fsm`)

- `scenes/player/camera_rig.gd` 신설. `player.tscn`의 `CamPivot`에 스크립트 부착.
  `_unhandled_input`(마우스룩 + mouse_mode 토글 + `_swallow_click`) · `_process`
  (pivot.y / arm.x) · `_cam_yaw` / `_cam_pitch` / `mouse_sensitivity` 이동.
- `player.gd`는 `_camera` 참조만 보유. `Combat`이 클릭 삼킴 여부를 물어야 하면
  `_camera.consume_click() -> bool` 노출.

### 7-3. `ActionAnim` 추출

- `scenes/player/action_anim.gd` (`class_name ActionAnim extends RefCounted`).
  `_play` → `play()`, `_end_action` → `stop()`, `_tick`의 액션 타이머부 → `tick(delta)`,
  `_anim_length`. `_action`/`_action_kind`/`_action_hold`/`_action_lock`/`_action_sticky`/
  `_action_time`/`_action_next`/`_action_clip`/`_action_slot` 이동. `CHAIN_LEAD` 이동.
- `current`/`kind`/`hold`/`lock`/`sticky` getter 노출. `player.gd`에 `_action`(String)
  포워딩 프로퍼티 + `_end_action()` 위임 유지(테스트 표면).
- `_ready`의 `bt.get_node(&"ActionA"/&"ActionB")`를 `ActionAnim` 생성자로 이동.
- **동작 동일** — 골든패스 diff 0, `test_playground.gd`의 콤보/조준/슬라이드 클립명
  단언 전부 통과.

### 7-4. `LedgeSensor` 추출

- `scenes/player/ledge_sensor.gd` (`class_name LedgeSensor extends RefCounted`).
  `_find_ledge` → `find_ledge()`, `_ray`, `CLIMB_REACH`/`CLIMB_MANTLE_MAX`/`CLIMB_HANG_MAX`/
  `CLIMB_MIN`/`CLIMB_DEPTH_*`/`CLIMB_MANTLE_MIN_DEPTH`/`CLIMB_STAND_INSET`/
  `CLIMB_VAULT_CLEARANCE` 이동. `HANG_DROP`/`HANG_WALL_GAP`도 함께(hang 진입이 쓴다).
- `player.gd`는 `_ledge.find_ledge(global_position, _facing())` 호출로 대체.

### 7-5. `ZoneInteractor` 추출

- `scenes/player/zone_interactor.gd` (`class_name ZoneInteractor extends RefCounted`).
  `_scan_zones` → `scan()`, `_prompt_text`(구역 부분), `_zone_interact` → `interact(alt)`
  거대 `match`, `_snap_to`, `_nearest_in_group`, `_drag_carried`, `_spawn_thrown`.
  `_zone`/`_zone_data`/`_farm_step`/`_chest_open`/`_carried`/`_carry_offset` 이동.
- `player.gd::_physics_process`가 `_zone.scan()` 호출 후 `prompt_changed` 재방출.
  `_zone`(Area3D) 포워딩 프로퍼티 유지(테스트 표면). `interact`의 sit/rail/push/drive
  분기는 **7-11 완료 전까지** 기존 `_play(...)` 그대로(스티키 플래그 경로), 7-11에서
  `machine.transition_to(&"Interaction", {kind=...})`로 전환.

### 7-6. `Combat` 추출

- `scenes/player/combat.gd` (`class_name Combat extends RefCounted`).
  `_attack_primary`/`_attack_secondary`/`_attack_heavy`/`_sword_combo`/`_aim_pistol`/
  `_stance_special`/`_strike`. `_combo_step`/`_combo_time`/`_heavy_step`/`COMBO_RESET` 이동.
  콤보 테이블(`["quaternius/Punch_Jab", ...]` 등)을 `const` 로 정리.
- `player.gd`의 공격 입력 라우팅(`_free_input`의 attack/attack_alt/attack_heavy/
  reload/interact_alt)은 `_combat.primary(moving)` 등 호출로. `_aim_pistol`의 종료
  조건(현재 `_free_input` 312행)도 `Combat`으로.

### 7-7. `StateMachine` + `PlayerState` + `LocomotionState`

- `scenes/player/state_machine.gd` (`class_name PlayerStateMachine extends RefCounted`) —
  `add(name, state)` / `start(name)` / `transition_to(name, msg := {})` / `physics_process(delta)` /
  `current_name`. 미등록 이름 전이는 `push_error` + 무시. 체인 전이 최대 깊이 4.
- `scenes/player/player_state.gd` (`class_name PlayerState extends RefCounted`) —
  `_init(host, ctx)` / `enter(msg)` / `exit()` / `physics_process(delta) -> StringName` 스텁.
- `scenes/player/states/locomotion_state.gd` — 현재 `_physics_process`의
  지상 경로(`_free_input` sticky 제외 + `_update_air` 호출 + `_move` + blend_position +
  `move_and_slide` + `_drag_carried`)를 **그대로** 옮긴다. 이 시점 등록 상태 1개.
- `player.gd::_physics_process` → `_tick timers → _zone.scan() → _machine.physics_process(delta)`.
  골든패스 green.

### 7-8. `AirborneState` 분리

- `scenes/player/states/airborne_state.gd` — `_update_air` 본문 · `_airborne` ·
  `_air_time` · `_jump_lock` · `COYOTE_TIME` · `JUMP_LOCKOUT` · 점프/걸어나감/낙하/착지
  `_play` 호출. 중력 적용 + `move_and_slide`.
- `LocomotionState`: 점프키(턱 없음) / 발판에서 걸어나감 → `transition_to(&"Airborne")`.
  `AirborneState`: 착지 → `&"Locomotion"`, `_find_ledge` 성공 → `&"Climb"`/`&"Hang"`.
- `player.gd`에 `_airborne`(bool) 포워딩 프로퍼티(`= _machine.current_name in [&"Airborne"]`).

### 7-9. `ClimbState` + `HangState` 분리

- `scenes/player/states/climb_state.gd` — `_start_climb` → `enter(msg)`,
  `_advance_climb` → `physics_process`. `_climb_from`/`_climb_to`/`_climb_kind`/
  `_climb_edge_y`/`_climb_left`/`_climb_total` · `CLIMB_VAULT_*`/`CLIMB_RISE_PORTION`.
  완료 → `&"Locomotion"`.
- `scenes/player/states/hang_state.gd` — `_start_hang` → `enter`, `_process_hang` →
  `physics_process`. `_hanging`/`_hang_ledge`/`_hang_lock`. 점프 → `&"Climb"`,
  뒤로 → `&"Airborne"`.
- `player.gd::_physics_process` 앞부분의 `if _climb_left > 0` / `if _hanging`
  early-return 사다리 삭제(상태로 흡수). `_hanging`(bool) 포워딩 프로퍼티.

### 7-10. `SlideState` 분리

- `scenes/player/states/slide_state.gd` — `_start_slide` → `enter`, `_slide_tick` →
  `physics_process`. 감속/속도<1.5/공중/재입력 → `Slide_Exit` 후 `&"Locomotion"`.
- `LocomotionState`의 crouch + sprint + moving 트리거 → `transition_to(&"Slide")`.
  `_move`의 `_action_kind == "slide"` 특례(관성만) 삭제 — SlideState가 소유.

### 7-11. `InteractionState` (파라미터화) 분리

- `scenes/player/states/interaction_state.gd` — `enter({kind, ...})`. `kind` ∈
  {sit, drive, push, chop, rail}. kind별 config `const INTERACTIONS := {...}`:
  prompt 텍스트, 해제 조건(`interact`/`jump`/`moving`/`interact_alt`), 서브 액션
  (sit의 `Sitting_Talking`, rail의 `Idle_Rail_Call`). `_sticky_input`의 5개 `match`
  arm + `_prompt_text`의 sticky arm 흡수.
- `ZoneInteractor.interact`의 bench/rail/push/drive → `machine.transition_to(&"Interaction", {kind=...})`.
  `_action_sticky` 플래그 경로 삭제. `ActionAnim`에서 `sticky` 필드 제거 가능하면 제거
  (아니면 `Interaction`이 소유하는 것으로 격하).

### 7-12. `ComboState` 분리 (콤보 승격)

- `scenes/player/states/combo_state.gd` — `enter({stance, step})`. `Combat`의 콤보
  테이블을 읽어 현재 타 재생 → `physics_process`가 재입력(`attack`)이면 다음 타로
  `enter` 재진입, 타임아웃(`_combo_time <= 0`)이면 회수 클립 후 `&"Locomotion"`.
  검(`Sword_Regular_A/B/C` + `_Rec` + `Sword_Regular_Combo`) · 맨손(`Punch_Jab`/
  `Punch_Cross`/`Melee_Hook` + `Melee_Hook_Rec`) 스텝 순환.
- `Combat.primary`/`_sword_combo`가 첫 타에서 `machine.transition_to(&"Combo", {...})`.
  단발 공격(방패/권총/마법/좀비/대시/특수)은 `Combat`이 `ActionAnim.play`로 유지 —
  `LocomotionState`가 재생 중 이동만 잠근다.

### 7-13. `player.gd` 잔여 정리 + 테스트 이관

- `player.gd`에 남는 것: 노드 `@onready` refs, `_stance`/`_applied_stance`/
  `_crouching`/`_in_water`/`_on_trampoline`, `_set_stance`/`_apply_stance`/`STANCE_KEYS`/
  `EMOTE_KEYS`(스탠스는 호스트 유지 — 여러 컴포넌트가 읽음), `_camera_dir`/`_face`/
  `_facing`(이동 프리미티브), 포워딩 read 표면(`_action`/`_airborne`/`_zone`/`_hanging`),
  `reset_state()`, `_physics_process` 3줄. 목표 400줄 이하.
- `EMOTE_KEYS` 처리(`_free_input`의 감정표현 루프)는 `LocomotionState`로.
- `tests/test_playground.gd`: `player._hanging = false` / `player._carried = null` /
  `player._crouching = false` / `player._end_action()` 리셋 라인 →
  `player.reset_state()` 한 줄로. `_check` 단언은 포워딩 표면 그대로 통과해야 함.
- `run.sh` green + golden diff 0 + `player.gd` 줄 수 확인.

### 7-14. 위키 마감 (`motion-lab-wiki`, 머지 후)

- `arch-character-state-machine` 최종본(구현과 대조) · `arch-animation-tree`
  주석 확정 · `architecture-index`.
- 통합 스냅샷 `motion-lab-architecture.md`(캐릭터 상태 관리 절 재작성 + ADR-008 행).
- `req-*` — 신규 FR 있으면(예: "컨트롤러는 이동모드 FSM으로 구성한다") 추가,
  없으면 생략. `requirements-index`.
- `setup/motion-lab-setup.md` — `scenes/player/` 파일 목록 실제화.
- `glossary` — `PlayerState` · `PlayerStateMachine` · `ActionAnim` · `LedgeSensor` ·
  `ZoneInteractor` · `Combat` · `ComboState`.
- `progress.md` Phase 7 대응 `[x]` + `godot@<merge>`. [ADR-008](motion-lab-adr-008-player-state-machine)
  상태 확정(이미 Accepted).

## 완료 기준

`bash godot-test/tests/run.sh` 종료 코드 0 + allowlist 밖 WARNING/ERROR 0 +
`clip_metrics.json` golden diff 0 (= Phase 6 기준선과 바이트 동일하게 통과) +
`player.gd` ≤ 400줄 + `test_playground.gd`가 상태 7개를 전부 최소 1회 밟음.

남은 것: 사용자 육안 패스(재설계 세트장에서 이동 전이·전투·구역 상호작용이
리팩터 전과 동일한지) + godot 브랜치 PR·머지 → `progress.md` 대응 `[x]`.

## 리스크

- **`test_playground.gd` 강결합** — 내부 필드 8종을 읽고/쓴다. 포워딩 read 표면 +
  `reset_state()` 이관(7-13)으로 흡수하되, 7-3(ActionAnim)·7-8(Airborne)·7-9(Hang)
  각 시점에 해당 단언이 바로 깨질 수 있으니 그 task 안에서 포워딩 프로퍼티를 같이 낸다.
- **`ActionMix` 슬롯 상태가 `ActionAnim`으로 이사** — `_action_slot` 토글, `blend`
  판정(`os_active and (hold or was_hold or next_hold)`), `CHAIN_LEAD` 조기 종료가
  한 세트로 움직여야 한다. 7-3에서 로직을 **그대로** 옮기고 골든패스로 크로스페이드
  결과(이음매 프레임당 변화)가 Phase 5 D2 수준인지 확인.
- **`ZoneInteractor` ↔ 스탠스** — `_zone_interact`가 `_set_stance`를 부른다
  (dojo/range/graveyard/spellcircle/workshop-carry). 스탠스는 호스트에 남으므로
  `ZoneInteractor`가 `host._set_stance()` 호출. 순환 아님(호스트 → 컴포넌트 단방향
  소유, 컴포넌트 → 호스트는 메서드 호출).
- **상태 전이 이름 오타** — 컴파일 타임에 안 잡힌다. `StateMachine`이 미등록 전이를
  `push_error`(→ `run.sh` allowlist 밖 → 게이트 fail)로 만들고, 골든패스가 7개 상태를
  전부 밟는다.
- **7-11 파라미터화 vs 5클래스** — `INTERACTIONS` config dict가 sit의 하위 분기
  (`Sitting_Talking` 재생, `Sitting_Exit` 후 종료)까지 담기 버거우면 `SitState`만
  따로 빼고 나머지 4개는 파라미터화 유지. 7-11 착수 시 재판단.
- **콤보 승격 경계** — `ComboState`는 검·맨손만. `Sword_Dash`/`Shield_Dash`(이동 중
  스프린트 공격)는 콤보 아님 — `Combat`이 `ActionAnim.play`로, `LocomotionState`
  유지. 이 경계가 흐려지면 ADR-008 번복 조건 검토.
- **Phase 8 대비** — 7-x 테스트가 `player.gd`/컴포넌트 사설 필드에 새 단언을 늘리지
  않는다. 관측 표면(`_action` 클립명, `_machine.current_name`, 스켈레톤 포즈)에만 건다.
