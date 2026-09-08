# ADR-008: `player.gd`를 이동모드 FSM + 재생 컴포넌트로 분해

> 최초 작성일: 2026-09-03
> 상태: Superseded by [ADR-010](motion-lab-adr-010-opt-in-capability-modules) (2026-09-08)
>
> 개정 (2026-09-08): 여기서 정한 이동모드 FSM 7상태 + 컴포넌트 5개 분해는
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules)의 능력 모듈 *안에서* 그대로
> 존속한다. ADR-010이 바꾸는 것은 그 상태·컴포넌트가 **항상 켜진 한 덩어리**가 아니라
> `Player/Modules` **자식 노드 단위로 켜고 끄는 opt-in 모듈**이 된다는 점, `_free_input`이
> `PlayerInputRouter`로 해체된다는 점, `player.gd` 호스트가 `addons/motion_lab/core/`로
> 옮겨 축소되고 모놀리식은 은퇴한다는 점이다. 아래 본문의 상태 표·전이 그래프·컴포넌트
> 소유 규칙은 모듈 내부 설계로 계속 유효하다.

## 배경

`player.gd`는 약 1004줄 단일 스크립트로, 서로 독립적인 관심사 여러 개가
한 파일에 섞여 있다.

| 덩어리 | 대표 함수/필드 |
|--------|----------------|
| 카메라 | `_unhandled_input`(마우스룩) · `_process` · `_cam_yaw`/`_cam_pitch` · `_swallow_click` |
| 이동 | `_move` · `_camera_dir` · `_face` · 중력 적용 · `move_and_slide` |
| 공중 상태 | `_update_air` · `_airborne` · `_air_time` · `_jump_lock` (점프/낙하/착지) |
| 동작 재생 ([ADR-001](motion-lab-adr-001-single-oneshot-action-node)) | `_play` · `_end_action` · `_tick` · `_action_*` 9필드 · `ActionA`/`ActionB` 슬롯 |
| 전투 | `_attack_primary`/`_secondary`/`_heavy` · `_sword_combo` · `_aim_pistol` · `_strike` · 콤보 카운터 |
| 스탠스/감정표현 | `_set_stance` · `_apply_stance` · `STANCE_KEYS` · `EMOTE_KEYS` |
| 스티키 상태 | `_sticky_input`의 `match _action_kind`(sit/drive/push/chop/rail/slide) |
| 슬라이드 | `_start_slide` · `_slide_tick` |
| 오르기/매달리기 | `_find_ledge` · `_start_climb` · `_advance_climb` · `_start_hang` · `_process_hang` + `CLIMB_*` 상수 15개 |
| 구역 상호작용 | `_scan_zones` · `_prompt_text` · `_zone_interact`(거대 `match`) · `_snap_to` · `_drag_carried` · `_spawn_thrown` |

"지금 어떤 동작 중인가"는 [arch-character-state-machine](motion-lab-arch-character-state-machine)
결정대로 명시적 상태 클래스 없이 `_action`/`_action_kind`/`_action_hold`/`_action_lock`/
`_action_sticky`/`_action_next` 플래그 조합 + `_physics_process` 앞부분의 early-return
사다리(`_climb_left > 0` → `_hanging` → 지상)로 표현된다.

이 방식은 Phase 5까지는 버텼지만, 이동모드 전이(지상 → 공중 → 오르기/매달리기 →
지상)와 스티키 상태(sit/drive/push/chop/rail)의 진입·해제 조건이 세 함수
(`_update_air`, `_sticky_input`, `_physics_process`)에 흩어져 있어 "무엇 다음에
무엇이 오는가"를 한눈에 읽을 수 없다. Phase 7은 이 스크립트 레이어를 재구성한다.

## 결정

`player.gd`의 **스크립트 레이어**를 이동모드 유한상태기계(FSM) + 재생/질의
컴포넌트로 분해한다. [arch-character-state-machine](motion-lab-arch-character-state-machine)의
"별도 상태 머신 클래스 없이 플래그 조합" 결정을 **번복**한다.

### `AnimationTree`는 그대로다 ([ADR-001](motion-lab-adr-001-single-oneshot-action-node) 유지)

이 ADR은 **GDScript 재생 상태 관리**만 바꾼다. `AnimSet.build`가 만드는 트리
(`Loco_<stance>` BlendSpace × 12 → `Stance`(Transition) → `Action`(OneShot),
shot 입력에 `ActionA`/`ActionB` → `ActionMix`)는 **불변**이다. ADR-001이 피한
"상태 노드 90개를 트리에 나열"은 여전히 하지 않는다 — 트리는 OneShot 하나이고,
어떤 클립을 재생할지는 계속 GDScript가 정한다. 달라지는 것은 그 GDScript가
플래그 뭉치가 아니라 상태 클래스라는 점뿐이다.

### 레이어 구조

```
player.gd (CharacterBody3D 호스트)
  ├─ 소유: 노드 refs, velocity, move_and_slide, 공유 캐릭터 상태
  │         (_stance / _applied_stance / _crouching / _in_water / _on_trampoline)
  ├─ _physics_process: 타이머 tick → zone.scan() → machine.physics_process(delta)
  │
  ├─ CameraRig        (Node, CamPivot에 부착)   — 마우스룩, pivot/arm 회전
  ├─ ActionAnim       (RefCounted)              — _play/_end/_tick, ActionMix 슬롯, 클립 체이닝
  ├─ LedgeSensor      (RefCounted)              — find_ledge(), CLIMB_* 상수, _ray
  ├─ ZoneInteractor   (RefCounted)              — scan/prompt_text/interact, snap_to, drag_carried
  ├─ Combat           (RefCounted)              — 콤보 테이블, primary/secondary/heavy/special, _strike
  └─ StateMachine     (RefCounted)              — 상태 등록 · transition_to · 위임
       states: LocomotionState · AirborneState · ClimbState · HangState ·
               SlideState · InteractionState(파라미터화) · ComboState
```

### `PlayerState` 인터페이스

```gdscript
class_name PlayerState
extends RefCounted

func _init(host: CharacterBody3D, ctx: Dictionary) -> void  # ctx = {anim, ledge, zone, combat, camera, machine}
func enter(msg: Dictionary) -> void
func exit() -> void
func physics_process(delta: float) -> StringName   # &"" 면 유지, 아니면 전이 대상 상태 이름
```

`StateMachine.transition_to(name, msg := {})`가 `current.exit()` → `current = states[name]`
→ `current.enter(msg)` 순으로 부른다. `physics_process`의 반환값이 `&""`가 아니면
같은 프레임에 한 번 더 전이를 태운다(체인 전이 허용, 최대 깊이 가드).

### 상태 목록 (~7)

| 상태 | 흡수하는 현재 코드 | 주요 전이 |
|------|-------------------|-----------|
| `LocomotionState` | `_free_input`(sticky 제외) · `_move` · blend_position · `move_and_slide` | → Airborne(점프/걸어나감) · → Slide · → Combo(공격 입력) · → Interaction(구역) · → Climb/Hang(구역이 아니라 점프 시 턱) |
| `AirborneState` | `_update_air` · `_airborne` · `_air_time` · `_jump_lock` · 점프/낙하/착지 `_play` | → Locomotion(착지) · → Climb/Hang(`_find_ledge` 분기) |
| `ClimbState` | `_start_climb` · `_advance_climb` · `_climb_*` | → Locomotion(궤적 완료) |
| `HangState` | `_start_hang` · `_process_hang` · `_hanging` · `_hang_ledge` · `_hang_lock` | → Climb(점프) · → Airborne(손 놓기) |
| `SlideState` | `_start_slide` · `_slide_tick` | → Locomotion(감속/장애) |
| `InteractionState` | `_sticky_input`의 5개 `match` arm + `_prompt_text` sticky arm | `enter({kind})` — kind별 config(prompt·해제조건·서브액션). → Locomotion(해제) |
| `ComboState` | `_sword_combo` · 맨손 콤보 스텝 순환 · `_combo_step`/`_combo_time` 시간전이 | → Combo(재입력=다음 타) · → Locomotion(타임아웃/회수 종료) |

**상태가 아닌 것** — 감정표현, 조준(`_aim_pistol`), 구르기, 던지기, 구역 단발
(farm/chest/workshop/lever/…), 방패·권총·마법·좀비의 단발 공격, 대시 공격.
이들은 `LocomotionState`(또는 해당 상태)가 `ActionAnim.play(...)`로 **위에 얹어**
재생한다 — 이동을 잠그되(`lock`) 별도 상태로 승격하지 않는다. "이동하며 공격"처럼
직교하는 동작을 상태 조합으로 폭발시키지 않기 위해서다.

### 콤보만 상태로 승격하는 이유

콤보는 "재입력하면 다음 타 / 일정 시간 쉬면 회수·복귀"라는 **시간 기반 분기**가
있어, 상태 클래스의 `physics_process` 반환값으로 표현하면 전이 규칙이 코드에
드러난다. 단발 공격은 그런 분기가 없어(재생 → 끝 → 복귀) 껍데기 상태만 늘 뿐이다.
[ADR-001](motion-lab-adr-001-single-oneshot-action-node) 트레이드오프에 적힌
"동작마다 다른 블렌드 곡선이 필요해지면 재검토"에 부분적으로 대응한다 —
`ComboState`가 자기 타별 lead/xfade를 필드로 갖는다.

### 테스트 관측 표면

`tests/test_playground.gd`는 현재 `player._action` / `player._airborne` /
`player._applied_stance` / `player._zone` / `player._hanging` / `player._end_action()` /
`player._carried` / `player._crouching`를 읽거나 쓴다. 리팩터 후:

- `_action`(String), `_airborne`(bool), `_zone`(Area3D), `_hanging`(bool)은
  `player.gd`에 **포워딩 read 프로퍼티**로 남긴다 — 컴포넌트/머신 내부를
  가리키는 얇은 `get:`. 이것이 컨트롤러의 **관측 가능 API**다
  ([plan-phase-6](motion-lab-plan-phase-6) 리스크 "관측 가능한 결과에만 건다"와 정합).
- `_applied_stance` / `_crouching` / `_carried`는 호스트의 실제 필드로 유지.
- 테스트가 직접 쓰던 `player._hanging = false` 등 리셋 라인은 `player.reset_state()`
  헬퍼 호출로 이관한다(7-13).

## 근거

- 이동모드 전이 5개(지상↔공중↔오르기/매달리기, 지상→슬라이드)가 세 함수에
  흩어진 것을 상태별 `physics_process`로 모은다 — Phase 8 이후 이동 기능
  추가·수정 시 손댈 자리가 한 곳이다.
- 스티키 상태 해제 조건(`_sticky_input` match)이 상태 클래스 안으로 들어가
  진입(`_zone_interact`)과 해제가 같은 파일에 놓인다.
- 컴포넌트 분리(camera/action/ledge/zone/combat)는 FSM과 무관하게 그 자체로
  `player.gd`를 읽을 수 있는 크기로 줄인다 — 7-2~7-6은 **동작 불변 순수 추출**이라
  독립 롤백 가능하다.
- [Phase 6](motion-lab-plan-phase-6)이 만든 매니페스트화 골든패스 +
  `test_clips.gd` + `run.sh` 게이트가 회귀 안전망이다. 각 task 후
  `run.sh` green + `clip_metrics.json` golden diff 0을 완료 기준으로 강제한다.

## 트레이드오프

- 파일 수가 는다 — `scenes/player/`에 스크립트 1개 → 컴포넌트 5개 + 머신 1개 +
  상태 베이스 1개 + `states/` 7개 ≈ 14개. 대신 각 파일이 한 관심사만 갖는다.
- 상태 간 전이가 이제 `transition_to` 문자열 이름에 의존한다 — 오타는 런타임
  전까지 안 잡힌다. `StateMachine`이 등록되지 않은 이름으로의 전이를
  `push_error` + 무시로 처리하고, `test_playground.gd`가 전체 골든패스에서
  모든 상태를 최소 1회 밟는다.
- `ActionAnim`이 `player.gd`에서 떨어져 나오며 `_tree`/`_player` 참조를
  생성자 주입으로 받는다 — `_ready`의 초기화 순서(트리 build → 컴포넌트 생성 →
  상태 생성 → `machine.start`)가 고정된다(plan 문서에 명시).
- 순수 리팩터라 사용자 체감 기능 변화가 0이다 — 패치노트에 남길 것이 없고,
  검증은 "골든패스·클립 테스트가 이전과 바이트 동일하게 통과"로만 한다.

## 번복 조건

- 이동 상태가 계층을 필요로 할 만큼(예: 공중에서 다시 공격·대시 상태 분기) 늘면
  평면 FSM 대신 계층적 상태(HSM) 또는 Godot `AnimationNodeStateMachine` 재도입을
  검토한다.
- `ComboState` 하나로 검·맨손 콤보 스텝 테이블을 다 태우는 것이 조건문 지옥이 되면
  스탠스별 콤보 상태로 쪼갠다.
- 디자이너가 코드 밖에서 상태 전이를 편집해야 할 필요가 생기면
  [ADR-001](motion-lab-adr-001-single-oneshot-action-node) 번복 조건과 함께
  트리 기반 상태 머신을 재검토한다.
