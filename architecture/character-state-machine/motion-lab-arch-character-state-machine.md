# 캐릭터 동작 상태 관리

> [ADR-008](motion-lab-adr-008-player-state-machine)로 재작성 — 이전에는 명시적 상태
> 클래스 없이 `_action_*` 플래그 조합으로 표현했다(이력은 git).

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
