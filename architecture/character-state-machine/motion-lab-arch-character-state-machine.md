# 캐릭터 동작 상태 관리

> [ADR-008](motion-lab-adr-008-player-state-machine)로 재작성 — 이전에는 명시적 상태
> 클래스 없이 `_action_*` 플래그 조합으로 표현했다(이력은 git).
>
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules)이 ADR-008을 대체한다 —
> 아래 FSM·컴포넌트 분해는 **모듈 안에서 그대로 존속**하고, 달라지는 것은 그것들이
> 항상 켜진 한 덩어리가 아니라 자식 노드 단위로 켜고 끄는 능력 모듈이 된다는 점이다.
>
> [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 롤아웃 전략이 바뀌었다.
> 활성 트리에는 **basic 프리셋(`LocomotionModule`)만** 산다. 이 문서 본문(모놀리식 기준)이
> 서술하는 코드는 `scenes/_legacy/player/`로 아카이브됐다 — jump/parkour/
> combat/stance/swim/emote 상태·컴포넌트를 모듈로 포팅할 때 참조할 **동결 소스**이며,
> 현재 빌드에서는 Dormant다. 상호작용은 [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical)로
> 레거시 `InteractionState`(sticky 5종)·`ZoneInteractor` 를 포팅하지 않고 단발 액션만 새로 썼다.

## opt-in 모듈 레이어 (ADR-010 · ADR-011 · ADR-012)

`res://addons/motion_lab/` 애드온이 위 컨트롤러를 **호스트 + 중립 공유 레이어 +
능력 모듈**로 재구성한다. 능력 하나 = `Player/Modules` 밑 자식 `Node` 하나이고,
노드를 빼면 그 능력이 없어지되 컴파일·런타임 에러는 없다.

> **[ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) #76:** 중립 공유
> 레이어를 **basic 실사용분까지 축소**했다. `PlayerConfig`(상수 미사용), 입력·
> leave-ground 라우터 seam(핸들러 0개), `ActionAnim` + Action(OneShot) 서브트리
> (액션 클립 미재생), `PlayerBlackboard` 필드 12개, `AnimSet.STANCES` 11개는
> 제거 — **모듈이 붙을 때 그 모듈이 자기가 쓰는 config·seam·트리 노드·필드를
> `_legacy/` + git 이력을 참조해 다시 넣는다.** blackboard 필드 집합은 정적 선언이
> 아니라 활성 모듈의 합집합이다.

```
Player (CharacterBody3D, addons/motion_lab/core/player_host.gd)
  ├─ Mannequin · AnimationPlayer · AnimationTree · CamPivot(CameraRig)
  ├─ ctx.stance = StanceLayer  (core, 항상 — ADR-023: bb.applied_stance·Stance Transition·캡슐·눈높이의 유일한 writer,
  │                             stances/unarmed.tres 를 build() 전에 등록; 액션 정책 resolve/param)
  └─ Modules (Node)
       ├─ LocomotionModule     (basic 프리셋 — player_basic.tscn 에 유일; 프리셋 씬 player_explorer(Interaction→Crouch) ·
       │                         player_platformer(Jump→Crouch) 은 이 씬을 상속해 아래 모듈을 붙인 것, FR-ML-101)
       ├─ InteractionModule    (액션 모듈 UPPER, ADR-017 Phase 12 — 검증 씬·소비자가 붙인다)
       ├─ StepUpModule         (액션 모듈 NONE, ADR-018 Phase 10 M1 — training_step_up.tscn 이 붙인다)
       ├─ JumpModule           (액션 모듈 FULL, ADR-019 Phase 10 M2 — training_jump.tscn 이 붙인다, Airborne 상태 등록)
       └─ CrouchModule         (스탠스 writer, ADR-020·023 Phase 10 M3-I — training_crouch.tscn 이 붙인다, 상태 없음 · crouch.tres 등록)

   ParkourModule / SwimModule / StanceModule / CombatModule / EmoteModule
   는 ADR-011로 on-demand 포팅 대상(현재 미존재).
```

**스탠스 레이어**([ADR-023](motion-lab-adr-023-stance-layer-action-matrix)) — 모듈은 두 분류다: **액션 모듈**(Interaction · Jump · StepUp)은 `const ACTION`/
`const BODY`(`PlayerModule.Body.UPPER/FULL/NONE`)와 `action_clips()` 만 선언하고 스탠스 이름을 코드 어디에도 쓰지
않는다 — 액션 시작 지점에서 `var r := ctx.stance.resolve(ACTION, BODY, action_clips()); if not r.ok: return false`
한 줄로 답(원본/마스크/치환/이탈+`delay`/거부)을 받는다. **스탠스 writer**(Crouch)는 자기 `Stance` 리소스
(`stances/crouch.tres` — 모습·캡슐·액션 정책·수치 한 파일)를 `ctx.stance.register()` 하고 키 이벤트를
`ctx.stance.request(name)` 로 옮긴다. 레이어(`core/stance_layer.gd`)가 `bb.applied_stance` · `Stance` Transition ·
캡슐 복제본 · `CameraRig.eye_offset` 을 한 프레임에 바꾸고, 더 높은 캡슐로 갈 때만 천장 프로브(가장자리
밀어내기 포함)를 본다. `AnimSet.STANCES` 는 이제 리소스에서 채우는 런타임 레지스트리(`unarmed.tres` 는
host 가 `build()` 전에). 정책 답은 `cell()`(순수) — `test_stance_matrix` 가 애드온의 모든 스탠스 파일 × 액션
모듈 셀을 훑어 `unspecified` 를 잡는다. 이탈 액션(`exit_actions`, 첫 셀 `crouch × jump` 반동 점프)은
`resolve()` 가 `request(BASE)` 를 하고 `delay` 를 답하며, 모듈이 끝(착지)에 `action_ended()` 를 부르면
`return_to_stance` 정책이 돈다. 이탈 중 `param()` 은 빠져나온 행(6.0 m/s 는 crouch 행의 수치).

**`InteractionModule`**([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical), 액션 모듈 `UPPER`) — E(`interact`)
→ `resolve()` → `Interaction` 상태(`states/interaction_state.gd`, class_name 없음): `ctx.anim.play(r.clips[0], …, r.mask)`(숙인 채면 상체 마스크),
매 프레임 중력·감속·`move_and_slide` 만 하고 입력을 안 읽으며, 클립이 끝나면 `&"Locomotion"`.
`setup()` 이 `AnimSet.ensure_action_slot()` + `interaction.glb` 라이브러리 등록 + `ctx.anim`(`ActionAnim`,
없을 때만 생성·생성자만 `tick`) + 상태 등록을 한다. 게임 훅은 `interacted` 시그널과 `interact() -> bool`
뿐 — 대상 탐지·오브젝트 로직은 애드온 밖. 입력 라우터가 없어 `physics_pre` 에서 `Locomotion` 일 때만
직접 전이한다(두 번째 자유 입력 모듈이 오면 라우터로 이관).

**`StepUpModule`**([ADR-018](motion-lab-adr-018-step-up-module-vertical-only)) — 계단·연석(`max_step_height`
0.5 이하)을 걸어 넘는다. **상태가 없다**: 오르는 동안에도 `Locomotion` 이고 수평 경로(입력 → gait →
`_move` → facing → blend → `move_and_slide`)는 불변, 모듈은 `physics_pre` 에서 `velocity.y` 만 주입한다
(`global_position` 쓰기 없음). `physics_post` 가 이동 중 발 앞 전방 레이로 riser 면을 찾아, 면이
`body_radius + hspeed × step_time` 안이면 latch — 닿기 전에 올리기 시작해 접촉 시점에 바닥이 모서리
위라 수평이 안 멈춘다(#123). 진행 방향은 `bb.move_wish`(writer `LocomotionState`)로 읽는다 — 이 모듈이
연 seam 은 그 필드 하나. 클립 없음(Locomotion 블렌드 그대로). 촘촘한 계단(디딤판 < 선행 거리)은
레벨 쪽 램프 콜라이더 몫.

**`JumpModule`**([ADR-019](motion-lab-adr-019-jump-module-airborne-state)) — Space(`jump`) 이륙 ·
걸어나감 낙하 · 착지. `Airborne` 상태(`states/airborne_state.gd`, class_name 없음)를 등록하는데
이유는 물리가 아니라 **경계** — 공중 동안 `current_name != Locomotion` 이라 Interaction 의 E,
StepUp 의 latch, 뒤의 자유 입력 모듈이 점프를 몰라도 꺼진다. 이륙(`physics_pre`: Locomotion +
Space + 접지/코요테 창 → `velocity.y`, 락아웃, `bb.airborne`, `Jump_Start → Jump_air(hold)` 체인,
전이)·걸어나감/착지(`physics_post`: 신선한 `is_on_floor()`)는 **모듈 훅**이 내고, 상태는 공중
물리만 — 중력 + 가속 조향(`host._input_wish()` 방향으로 `air_accel`, 상한 `max(이륙 속력, walk)`,
놓으면 관성) + facing + blend + `move_and_slide`. `bb.airborne` writer 는 이 모듈 하나,
`bb.move_wish` writer 는 "이동을 소유한 상태"(Locomotion·Airborne)로 넓어졌다. 걸어나감은
코요테 창(0.2 s)이 지나고 **발밑 `fall_probe`(0.6 m) 안에 바닥이 없을 때만** — 연석·계단
내려서기는 낙하가 아니다. 라우터는 없다(핸들러 1개 — 파쿠르·수영은 훅 순서로 앞에 서고, 안
풀리면 그때 라우터). Action seam 은 [ADR-017] 최소형을 hold·`next`·ActionA/B 크로스페이드로
확장(재발사 판정은 `internal_active`). 게임 훅 `jumped`/`landed` + `jump() -> bool`, 관측
`is_airborne`/`is_coyote`.

**`CrouchModule`**([ADR-020](motion-lab-adr-020-crouch-stance-override)) — C(`crouch`) 로 숙이고
일어선다. **상태를 등록하지 않는다** — 크라우치는 스탠스 오버라이드라 지상 물리가 basic 과 같고
꺼야 할 형제 동작도 없다(경계가 필요했던 `Airborne` 과 대비). `setup()` 이 `crouch.glb` 를 등록하고
`AnimSet.ensure_stance("crouch", …)` 로 `Loco_crouch` + `Stance` Transition 을 얹으며(첫 등록이
`Stance` 를 만들어 `Loco_unarmed` 자리에 끼운다 — `ensure_action_slot` 과 순서 독립), `physics_pre`
는 `Locomotion` 중 키 **이벤트**가 있는 프레임에만 요청한다. 숙이기는 `bb.applied_stance = "crouch"`
(유일한 writer) + `request_stance()` + 캡슐 복제본 1.2/0.6 + 리그 `eye_offset` −0.6. 일어서기는
서 있는 캡슐 윗부분 프로브가 비어야 하고, 겹치면 접촉 법선 수평 성분으로 반경까지 밀어 빠질 수
있으면(절반 이상 벗어난 가장자리) 밀려나며, 아니면 거부(`stand_refused`, 의사 소멸 — 자동 기립
없음). 공중·상호작용 중엔 입력을 버리고 스탠스는 유지된다(크라우치 점프). `StanceModule` 이 오면
`applied_stance` writer 를 그리로 넘기고 `bb.crouching` 만 쓴다(ADR-020 결정 1 인계 규약).

- `player_host`가 `Modules` 자식을 **트리 순서**로 `bind → setup` → 매 프레임
  `physics_pre → machine.physics_process → physics_post` → `reset` 구동한다.
  트리 자식 순서 = 라이프사이클 훅 순서 = 우선순위.
- 모듈은 `setup()`에서 자기 `PlayerState`를 `ctx.machine.add(&"Name", …)`로 등록한다.
  자유 입력·leave-ground 판정이 필요하면 그 seam 라우터를 만들어 `ctx`에 얹고
  자신을 건다(basic 엔 그 라우터가 없다 — #76).
- **`class_name` 결합 차단** — 모듈 상태는 `class_name`이 없고(`extends PlayerState`,
  소유 모듈이 경로로 `preload()`), 전이는 문자열만(`ctx.machine.transition_to(&"Name")`).
  모듈 간 공유 런타임 값은 `PlayerBlackboard`(필드당 writer 1개).
  `tests/test_module_isolation.gd`가 형제 `class_name` 참조를 매 커밋 차단한다.
- **basic 프리셋 = `LocomotionModule` 하나 = "휠체어 모델"**([ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)) —
  WASD 이동 + 3인칭 카메라 + 진행방향 회전 + 중력/접지 + `move_and_slide` +
  `blend_position` + 걸을 수 있는 경사. **계단·연석·턱은 못 넘는다**(step-up 없음, `#43`
  되돌림). 점프·파쿠르·수영·상호작용·전투·스탠스·감정표현과 함께 수직 이동은 전부
  opt-in 모듈 — 계단·연석은 `StepUpModule`([ADR-018](motion-lab-adr-018-step-up-module-vertical-only)),
  점프·낙하는 `JumpModule`([ADR-019](motion-lab-adr-019-jump-module-airborne-state)), 크라우치는
  `CrouchModule`([ADR-020](motion-lab-adr-020-crouch-stance-override)), 나머지
  수직 이동(파쿠르·수영)은 미포팅. 배포 씬 `addons/motion_lab/scenes/player_basic.tscn` + 프리셋
  `player_explorer.tscn` · `player_platformer.tscn`(basic 상속, [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 결정 3), 검증 씬
  `scenes/training_basic.tscn`([ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)) +
  `scenes/training_step_up.tscn`(step-up 레인) + `scenes/training_jump.tscn`(점프 레인) + `scenes/training_crouch.tscn`(통로 3개) — 모듈
  검증 씬은 basic + 그 모듈만([가이드라인](motion-lab-guide-module-scenes)), 공용 HUD
  `scenes/hud/training_hud.tscn`.

배포(ADR-011): Stage A가 basic 프리셋을 애드온으로 세운 뒤, 모놀리식 `scenes/player/` +
Phase 6/8 검증 레이어는 `scenes/_legacy/`로 통째 아카이브했다. `test_playground.gd`
골든패스가 밟던 능력들은 다운스트림 수요가 확정되면 `_legacy/` 소스에서 모듈로 개별
포팅하고, 그때 검증 씬·테스트도 그 능력에 맞춰 새로 만든다. 원안(strangler Stage A–G,
G6 상속 씬 스왑, G8 `git rm`)은 폐기 — [plan/phase-9](motion-lab-plan-phase-9) 참조.

## 개요

`player.gd`는 `CharacterBody3D` **호스트**로, 노드 참조·`velocity`·`move_and_slide`·
공유 캐릭터 상태(`_stance`/`_applied_stance`/`_crouching`/`_in_water`/`_on_trampoline`)만
소유한다. "지금 무엇을 하고 있는가"는 **이동모드 유한상태기계(FSM)**가, 개별 동작
재생은 **재생/질의 컴포넌트**가 담당한다.

`AnimationTree` 구조는 이 분해와 무관하게 그대로다 —
[motion-lab-arch-animation-tree](motion-lab-arch-animation-tree)의 단일 OneShot.
바뀐 것은 그 트리를 구동하는 GDScript가 플래그 뭉치에서 상태 클래스로 옮겨간 것뿐이다.

## 레이어 구조

```
player.gd (호스트)
  _physics_process:  타이머 tick  →  zone.scan()  →  machine.physics_process(delta)

  ├─ CameraRig      (Node, CamPivot에 부착)  — 마우스룩, pivot/arm 회전, consume_click
  ├─ ActionAnim     (RefCounted)             — 클립 재생(play/stop/tick), ActionMix 슬롯, next 체이닝
  ├─ LedgeSensor    (RefCounted)             — find_ledge()(가슴 높이 부채꼴 레이 _fan_ray), CLIMB_*/HANG_* 상수
  ├─ ZoneInteractor (RefCounted)             — scan/prompt_text/interact, 자리 스냅, drag_carried(pushable=_push_box 밀기 모델·그 외=용접), spawn_thrown
  ├─ Combat         (RefCounted)             — 콤보 테이블, primary/secondary/heavy/stance_special/update_aim, strike
  └─ PlayerStateMachine (RefCounted)         — 상태 등록(add) · start · transition_to · physics_process 위임
```

컴포넌트는 호스트가 소유하고, 호스트 → 컴포넌트는 단방향이다. 컴포넌트가 호스트를
써야 할 때(예: `ZoneInteractor`가 `_set_stance` 호출)는 메서드 호출로, 순환 참조는 없다.
상태끼리는 서로의 인스턴스를 직접 참조하지 않고 `machine.transition_to(<이름>)`로만 넘긴다.

## `PlayerState` 인터페이스

```gdscript
class_name PlayerState
extends RefCounted

func _init(host: CharacterBody3D, ctx: Dictionary) -> void  # ctx = {anim, ledge, zone, combat, camera, machine, hang}
func enter(msg: Dictionary) -> void
func exit() -> void
func physics_process(delta: float) -> StringName   # &"" 유지, 아니면 전이 대상
```

`PlayerStateMachine.transition_to(name, msg := {})` → `current.exit()` →
`current = states[name]` → `current.enter(msg)`. `physics_process` 반환값이 `&""`가
아니면 같은 프레임에 한 번 더 전이(체인 전이, 최대 깊이 4). 미등록 이름으로의 전이는
`push_error` + 무시 — `tests/run.sh` 경고 게이트에 걸린다.

## 상태 목록

| 상태 | 담당 | 주요 전이 |
|------|------|-----------|
| `LocomotionState` | 지상 자유 이동, 스탠스/구역 트리거/공격 입력 라우팅, 감정표현(`_emote_input` — 이 상태 전용), `move_and_slide` + `host._try_step_up`(낮은 계단 걸어 오르기, [#43](https://github.com/align-seongjun/motion-lab-godot/issues/43)), 물속 발 안 닿을 때 `_swim_buoyancy`(낙하 대신 수면 부력, [#42](https://github.com/align-seongjun/motion-lab-godot/issues/42)) | → Airborne · Slide · Combo · Interaction · Climb/Hang |
| `AirborneState` | 점프·닌자점프·낙하·착지, 코요테 타임(점프 입력 창 포함, [#41](https://github.com/align-seongjun/motion-lab-godot/issues/41)), 점프 락아웃, 이동 착지 시 착지 클립 생략([#44](https://github.com/align-seongjun/motion-lab-godot/issues/44)), 공중 입수 시 수영 복귀([#42](https://github.com/align-seongjun/motion-lab-godot/issues/42)) | → Locomotion(착지·입수) · Climb/Hang(턱 감지) |
| `ClimbState` | mantle/vault 궤적 보간(`_advance_climb`) | → Locomotion(완료) |
| `HangState` | 턱 매달림 유지, 손 놓기/올라서기 | → Climb(점프) · Airborne(놓기) |
| `SlideState` | 슬라이드 시작·유지·종료, 관성 감쇠. 종료는 `Slide_Exit` → 정착 자세(`Idle_A`, kind `slide_settle`)로 크로스페이드([#47](https://github.com/align-seongjun/motion-lab-godot/issues/47)) | → Locomotion(감속/장애) |
| `InteractionState` | 스티키 상호작용(sit/drive/push/chop/rail) — `enter({kind})`, kind별 config. 밀기는 수평 속도로 `ActionSpeed`(TimeScale) 구동해 제자리서 발 멈춤([#46](https://github.com/align-seongjun/motion-lab-godot/issues/46)) | → Locomotion(해제) |
| `ComboState` | 검·맨손 콤보 스텝 순환, 재입력=다음 타 / 타임아웃=회수·복귀 | → Combo(재입력) · Locomotion(타임아웃) |

**상태가 아닌 동작** — 감정표현, 조준, 구르기, 던지기, 구역 단발(farm/chest/…),
방패·권총·마법·좀비의 단발 공격, 대시 공격(`Sword_Dash`/`Shield_Dash`). 해당
상태(주로 `LocomotionState`)가 `ActionAnim.play(...)`로 **위에 얹어** 재생하고, 재생 중
이동만 잠근다(`lock`). 직교하는 동작을 상태 조합으로 폭발시키지 않기 위해서다
([ADR-008](motion-lab-adr-008-player-state-machine)). 대시 공격은 이동 중 스프린트
공격이라 `ComboState`가 아니라 `LocomotionState`에 남긴다.

### 콤보만 상태로 승격한 이유

콤보는 "재입력 → 다음 타 / 시간 경과 → 회수·복귀"라는 시간 기반 분기가 있어, 상태의
`physics_process` 반환값으로 전이 규칙이 코드에 드러난다. 단발 공격은 그 분기가 없어
껍데기 상태만 늘 뿐이다.

## 재생 컴포넌트 `ActionAnim`

`ActionAnim`이 `AnimationTree`의 OneShot을 구동한다. shot 입력은 `ActionA`/`ActionB`
두 클립 노드를 `ActionMix`(Transition)로 물린 것이고, 유지 자세가 얽힌 전환은 슬롯을
번갈아 쓰며 0.14초 크로스페이드한다. 순수 콤보(`_Rec`)만 OneShot을 재발사한다. 필드
(`current`/`kind`/`hold`/`lock`), 클립 체이닝(`next`), `CHAIN_LEAD` 조기 종료가 여기 모여 있다.

## 타이밍 상수

낙하/착지 오판정을 막는 유예(`COYOTE_TIME`), 점프 직후 착지 판정을 잠그는
`JUMP_LOCKOUT` 등은 해당 상태(`AirborneState`)로 옮겨간다. `CLIMB_*`/`HANG_*`는
`LedgeSensor`, `COMBO_RESET`은 `Combat`. 값을 바꾸기 전에 상수 옆 주석(왜 이 값인지)을
먼저 읽는다.

## 관측 표면 (테스트)

`tests/test_playground.gd`가 읽는 컨트롤러의 관측 API: `player._action`(현재 클립명),
`player._airborne`/`player._hanging`(현재 상태), `player._zone`(감지된 Area3D),
`player._applied_stance`. `player.reset_state()`가 상태를 Locomotion으로 되돌린다.
테스트는 상태·컴포넌트의 사설 필드가 아니라 이 표면과 스켈레톤 포즈에만 단언을 건다.
