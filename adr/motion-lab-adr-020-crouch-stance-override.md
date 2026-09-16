# ADR-020: 크라우치는 `CrouchModule` 의 스탠스 오버라이드 — FSM 상태 없음, `STANCES` 는 모듈이 등록, 라우터 없음, 콜라이더는 줄이고 천장을 본다

> 최초 작성일: 2026-09-12
> 상태: Accepted — 구현 완료 2026-09-12 ([Phase 10 M3-I](motion-lab-plan-phase-10) 크라우치, godot
> [마일스톤 16](https://github.com/align-seongjun/motion-lab-godot/milestone/16)
> [#144](https://github.com/align-seongjun/motion-lab-godot/issues/144)~[#151](https://github.com/align-seongjun/motion-lab-godot/issues/151),
> blender [#15](https://github.com/align-seongjun/motion-lab-blender/issues/15)). 육안 통과(#151 피드백 2건 반영 —
> 아래 "구현 중 개정"), FR-ML-039.
> [ADR-023](motion-lab-adr-023-stance-layer-action-matrix)(2026-09-16)로 개정: 결정 1(writer)·4(천장 검사·캡슐·눈높이)의 **효과 적용**이 `CrouchModule` 에서 core
> `StanceLayer` 로 이관(모듈은 키 → `ctx.stance.request()` 만), `crouch_height` export → `crouch.tres.capsule_height`,
> 결정 5 의 "숙인 채 Space → 캡슐 1.2 로 뛰는 크라우치 점프" 는 **폐기** — 반동 점프(이탈 액션: 그 프레임 기립 →
> 0.1 s 뒤 6.0 m/s 이륙, 통로 안이면 거부 + `Hit_Chest`). 결정 2(등록형 STANCES)는 리소스 레지스트리로 유지.
> 개정 대상: [Phase 10 계획](motion-lab-plan-phase-10) M3 절(크라우치를 첫 항목으로 분리)과
> seam 표 두 행 — `PlayerInputRouter`(크라우치는 안 세움 → 슬라이드 때 재판단),
> `AnimSet.STANCES` 데이터 주도화(스탠스 착수 직전 → **여기서** 등록형으로 갚음).
> `PlayerBlackboard.applied_stance` 주석의 "StanceModule 이 쓴다" 는 인계 규약(결정 1)으로 개정.
> **2026-09-16 개정([ADR-023](motion-lab-adr-023-stance-layer-action-matrix))**: 결정 1(writer)·4(천장 검사)의
> 효과 적용은 스탠스 레이어로 이관, 결정 5 의 "숙인 채 Space 를 누르면 `JumpModule` 이 평소처럼 이륙하고 스탠스는
> `crouch` 로 남는다 — 캡슐 1.2 로 낮은 틈을 통과하는 크라우치 점프" 는 **폐기** — 숙인 채 Space 는 반동 점프(기립
> 검사 → 거부 또는 `unarmed` 로 빠져나가며 이륙, ADR-023 결정 5 "이탈"). 공중 스탠스 유지는 액션이 아닌 경우
> (숙인 채 턱에서 걸어 내려감)에만 남는다.
> **구현 중 개정(2026-09-12, #151 육안)**: 초안의 "거부된 기립 의사를 버리지 않고 매 프레임 재시도 →
> 통로를 벗어나는 프레임에 자동 기립" 을 **제거**했다 — 플레이어는 "못 일어나는 자리구나" 하고
> 나갈 뿐 다시 서려는 의사가 아니라서, 트리거를 인지하지 못한 채 벌떡 일어서는 상태 변화가
> 혼동을 준다는 사용자 판단. 기립은 키 이벤트 프레임에만 시도하고 거부되면 의사를 버린다(결정 4·5).
> 같은 육안 2: 슬래브 가장자리에 반쯤 걸친 채 C 를 누르면 "일부라도 겹치면 거부" 라 못 일어나던 것
> → **절반 이상 벗어났으면 옆으로 밀려나며 기립**(결정 4 의 `_stand_solution()`).

## 배경

[Phase 10 계획](motion-lab-plan-phase-10) M3(지상 이동 확장)는 enhanced movement · 라우터 복원 +
크라우치 · 슬라이드 세 항목이고, 사용자가 크라우치를 먼저 골랐다(2026-09-12). 레거시
(`git show 39cd69f:scenes/_legacy/player/player.gd`)의 크라우치는 **스탠스 오버라이드**였다 —
`C` 토글이 `_crouching` 을 뒤집고 `_apply_stance()` 가 고른 스탠스를 `"crouch"` 로 덮어
`Stance` Transition 노드가 `Loco_crouch`(`Crouch_Idle` 0 / `Crouch_Walk` 1.6, walk = run = 1.6)로
넘겼다. 콜라이더는 건드리지 않았다 — 순수 시각 스탠스. 구현 전에 정해야 할 것이 다섯이다
([#144](https://github.com/align-seongjun/motion-lab-godot/issues/144)).

**1. 상태인가 스탠스인가.** [ADR-019](motion-lab-adr-019-jump-module-airborne-state) 는 공중을
상태로 뒀는데 물리 때문이 아니라 **경계** 때문이었다 — 지상 전용 동작이 점프를 모른 채
꺼지려면 `current_name` 이 바뀌어야 했다. 크라우치는 반대다: 숙인 채로도 지상 물리(중력·
`move_and_slide`·카메라 기준 wish·facing)는 basic 과 한 줄도 다르지 않고, 숙였다고 꺼져야 할
형제 동작도 없다(E 는 숙여서도 누른다, 턱도 숙여서 넘는다). 그리고 `LocomotionState` 는 이미
`bb.applied_stance` 로 `AnimSet.loco_node()`·`gait_speed()` 를 읽는다 — 스탠스 값만 바뀌면
상태는 무변경이다.

**2. `AnimSet.STANCES` 가 `const` 다.** [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)
#76 이 `unarmed` 하나로 줄이며 `Stance` Transition 노드까지 뺐고, 계획 seam 표는 "데이터
주도화는 두 번째 stance 가 생길 때(스탠스 착수 직전)" 로 미뤄 뒀다. 크라우치가 바로 그 두 번째
stance 다 — 이 트리거가 스탠스 모듈이 아니라 여기서 당겨진다.

**3. 입력 라우터.** 계획 M3 는 "`PlayerInputRouter` 복원 + 크라우치" 로 묶었다 — 레거시
`_free_input` 의 프레임당 한 동작 early-return 사다리를 모듈 경계 너머로 재현하는 45줄
(`git show 6d7146e^:addons/motion_lab/core/player_input_router.gd`). [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical)
결정 4 와 [ADR-019] 결정 2 는 각각 "핸들러 1개면 no-op seam" 으로 안 세웠다. 크라우치의 키(`C`)와
충돌하는 상대는 슬라이드(sprint + 이동 중 `C`)뿐이고 아직 없다.

**4. 콜라이더.** 레거시는 안 줄였다. 하지만 "숙여서 이동" 이 게임에서 뜻하는 건 낮은 통로를
지나는 것이고, 캡슐이 1.8 m 그대로면 숙여도 못 들어간다. 줄이면 **일어설 수 있는지** 가 새
문제가 된다 — 천장 아래서 일어서면 캡슐이 천장에 박힌다. 1인칭이면 눈높이도 따라 내려가야
낮은 천장을 카메라가 뚫지 않는다(`CameraRig.first_person_eye_height` 1.69 · 3인칭 피벗 1.5 고정).

**5. 입력 방식과 형제 모듈.** 레거시는 토글. walk/sprint 는 `LocomotionModule` 이 HOLD/TOGGLE
export 로 고른다([#80]). 공중(`Airborne`)·상호작용 중에 `C` 를 어떻게 다룰지, 숙인 채 Space 를
누르면 어떻게 되는지.

## 결정

### 1. 크라우치는 스탠스 오버라이드다 — `CrouchModule` 이 `bb.applied_stance` 의 첫 writer, FSM 상태 없음

`CrouchModule` 은 `Modules` 자식 노드 하나이고 상태를 등록하지 않는다. 숙이면
`bb.applied_stance = "crouch"`, 일어서면 `"unarmed"` 로 되돌리고, 같은 자리에서
`AnimSet.request_stance(tree, stance)` 로 `Stance` Transition 을 넘긴다. `LocomotionState` 는
그 값으로 `loco_node()`·`gait_speed()` 를 읽으므로 **무변경** — 숙인 채 걷기·서기·1인칭
스트레이프·경사·턱 넘기(`StepUpModule` 은 `bb.move_wish` 만 본다)가 전부 그대로 돈다.

**writer 인계 규약.** [ADR-010](motion-lab-adr-010-opt-in-capability-modules) 의 "필드당 writer 1개" 는
지금 `CrouchModule` 하나로 지켜진다. 뒤에 `StanceModule`(12스탠스)이 오면 스탠스 결정자가 둘이
된다 — 그때 `applied_stance` writer 는 **`StanceModule` 로 옮기고**, 크라우치는 `bb.crouching`
(writer `CrouchModule`) 한 필드만 쓴다. 레거시 `_apply_stance()` 가 `_stance` + `_crouching`
+ `_in_water` 를 한 곳에서 합쳐 "웅크리기와 수영은 고른 스탠스를 일시적으로 덮어쓴다" 고
한 규약 그대로다. 지금 그 필드를 미리 두지 않는다 — reader 가 없다.

### 2. `AnimSet.STANCES` 는 등록형 — `ensure_stance()` 멱등, 첫 등록이 `Stance` Transition 을 만든다

`STANCES` 를 `const` 에서 등록 가능한 구조로 바꾸고, `AnimSet.ensure_stance(tree, player,
stance, def)` 를 둔다:

- 정의(`gaits`/`strafe`/`diagonals`, `build()` 의 `unarmed` 와 같은 표기)를 `STANCES` 에 등록.
  이미 있으면 그대로(멱등).
- `Loco_<stance>` BlendSpace2D 를 `build()` 와 같은 절차(루프 플래그·min/max·blend point·
  `SYNC_MODE_INDEPENDENT`)로 조립.
- **첫 호출에** `Stance`(AnimationNodeTransition, xfade 0.25 s, `allow_transition_to_self` off,
  입력 이름 = 스탠스 이름)를 만들어, 지금 `Loco_unarmed` 가 먹이던 곳(`output` 또는
  `Action.in`)에 대신 물린다. 이후 호출은 `Stance` 에 입력만 하나 더 단다.
- `ensure_action_slot()`([ADR-017] 결정 3)은 `loco_node("unarmed")` 하드코딩 대신 **"지금
  `output` 을 먹이는 노드"** 를 `in` 에 물린다 — Interaction/Jump 의 `ensure_action_slot` 과
  Crouch 의 `ensure_stance` 가 어느 순서로 불려도 트리가 `output ← Action ← Stance ← Loco_*`
  로 같다.

```
Loco_unarmed ─┐
              ├→ Stance(Transition) ─→ Action(OneShot).in ─→ output
Loco_crouch ──┘                              ↑ shot
                                  ActionA/B → ActionMix
```

모듈이 없으면 `build()` 결과 그대로(`Stance` 노드 없음)라 basic 트리는 불변이다. 구현 메모(#146):
엔진(4.7)이 BlendTree 연결 조회 API 를 스크립트에 안 내주므로 토폴로지는 `AnimSet._trunk()` 가
결정적으로 관리하고, 한 노드의 출력은 한 입력에만 물리므로 `Stance` 를 끼울 때 소비자 연결을
**먼저 끊는다**(순서를 바꾸면 엔진이 거부해 입력 0 이 비고 unarmed 복귀 시 포즈가 굳는다).
`AnimSet.request_stance()` 는 `parameters/Stance/transition_request` 한 줄이고 `Stance` 가
없으면 no-op — 트리 경로를 아는 곳은 `AnimSet` 하나다.

**`gait_speed()` 클램프.** 스탠스에 없는 gait 를 요청하면 정의된 gait 중 최고 속력을 돌려준다.
crouch 는 `idle` 0 / `walk` 1.6 뿐이라 `LocomotionState._target_speed()` 의 기본 jog·Shift run
요청이 전부 1.6 으로 잘린다 — walk/sprint 모디파이어는 숙인 동안 무효이고 `LocomotionState`
는 이걸 모른다.

### 3. 입력 라우터는 세우지 않는다 — 자식 순서 + `current_name` 게이트

[ADR-019] 결정 2 의 잣대 그대로다. `CrouchModule.physics_pre` 는 `ctx.machine.current_name ==
&"Locomotion"` 일 때만 `C` 를 읽는다. 지금 자유 입력을 읽는 모듈은 Jump(Space)·Interaction(E)·
Crouch(C)로 키가 다 달라 같은 프레임에 둘이 반응해도 충돌이 없다. 충돌 상대인 슬라이드가
붙을 때는 슬라이드가 `Modules` 자식 순서로 **앞에** 서서 sprint + 이동 중 `C` 를 잡아 `Slide`
로 전이하고, 뒤에 도는 Crouch 는 `current_name != Locomotion` 으로 그 프레임을 비켜 준다 —
[ADR-010] 의 "훅 순서 = 우선권" 이 라우터를 대신한다. 계획의 "`PlayerInputRouter` 복원" 은
슬라이드 착수 때 재판단으로 개정한다.

### 4. 콜라이더를 줄이고, 천장을 본 뒤에만 일어선다, 눈높이도 따라간다

- **캡슐**: 서 있는 높이 1.8 / 중심 y 0.9 → 숙이면 `crouch_height`(1.2) / 중심 0.6. 모듈이
  `setup()` 에서 host 의 `CollisionShape3D` 캡슐을 읽어 서 있는 값을 기억하고, 숙일 때
  **복제본**으로 갈아끼운다 — `player_basic.tscn` 의 `SubResource` 는 씬 인스턴스가 공유하므로
  원본을 고치면 다른 플레이어까지 숙는다. 일어서면 원본으로 되돌린다.
- **천장 검사**: 기립 요청이 있을 때 서 있는 캡슐 부피(서 있는 중심·높이)에 다른 콜라이더가
  겹치면 기립을 **거부**하고 숙인 채 둔다. 검사는 `PhysicsDirectSpaceState3D.intersect_shape`
  (host 자신 제외, host 의 collision mask)로 — 캡슐을 실제로 바꿔 보고 `test_move` 하는 것보다
  부작용이 없다. 프로브는 서 있는 캡슐의 **윗부분만**(높이 `(1.8 - crouch_height) + 2r`, 반경·꼭대기
  1 cm 안쪽) — 바닥은 절대 안 닿고 옆벽 접촉은 1 cm 밖이라 거짓 거부가 안 난다. 거부된 기립 의사는
  **버린다** — 재시도도 자동 기립도 없다(2026-09-12 개정). 거부 순간 `stand_refused` 시그널이 나서
  게임이 효과음·흔들림 같은 인지 큐를 걸 수 있고, `is_stand_blocked`("숙인 채 지금 일어설 수 없는
  자리", 의사와 무관)는 통로 안에 있는 동안 계속 참이라 누르기 **전에** 알 수 있다.
- **가장자리에선 빠져나오며 일어선다**(2026-09-12 개정, #151 육안 2): 프로브가 겹치면 그 접촉의
  법선(`get_rest_info` — 엔진의 최소 관통 축)의 수평 성분으로 반경의 ½·1 배 밀어 보고, 거기서
  프로브도 몸의 이동(`test_move`, 숙인 캡슐)도 비면 그만큼 `global_position` 을 옮기고 일어선다.
  법선이 수직(천장 한가운데)이거나 반경만큼 밀어도 안 비면 거부. 반경 0.3 기준 경계는 **캡슐 축이
  슬래브 끝에 오는 지점** — 절반 이상 벗어났으면 빠져나오고, 5 cm 라도 더 안쪽이면 거부(실측).
  `is_stand_blocked` 도 빠져나올 수 있는 자리에선 거짓이라 오버레이가 가장자리에서 먼저 꺼진다.
- **눈높이**: `CameraRig` 에 `eye_offset`(기본 0, m) 하나를 둔다. 1인칭 `first_person_eye_height`
  와 3인칭 피벗 y **둘 다에** 더해지고 리그가 `mode_blend_speed` 로 lerp 한다. 모듈이 숙일 때
  `-(서 있는 높이 - crouch_height)` = -0.6 을 넣고 일어설 때 0. 리그가 host/모듈을 아는 역참조는
  만들지 않는다(#106 규약 — 값은 밀어 넣고, 리그는 자기 것만 안다).

### 5. 토글 기본 + HOLD 옵션, 지상에서만 읽고, 공중에서도 스탠스는 유지

- `crouch_input_mode`: `LocomotionModule` 의 `InputMode`(HOLD 0 / TOGGLE 1) 와 같은 정수 규약,
  기본 **TOGGLE**(레거시). 요청은 **키 이벤트가 있는 프레임에만** — TOGGLE 은 탭마다 반대로,
  HOLD 는 누름 = 숙이기 · 해제 = 일어서기. 숙이기는 항상 되고, 일어서기는 결정 4 의 천장 검사를
  통과할 때만이며 거부되면 그 요청은 끝이다. HOLD 에서 천장 아래 키를 놓으면 거부돼 숙인 채
  남고, 다음 누름→해제에서 다시 시도한다(2026-09-12 개정 — 초안의 "원하는 상태" 유지 + 벗어나는
  순간 자동 기립은 폐기).
- 입력은 `current_name == Locomotion` 에서만 — 공중·상호작용 중엔 `C` 를 안 읽고(이벤트는 그
  프레임에 버려진다) `set_crouching()` 도 거부(false). 숙인 채 Space 를 누르면 `JumpModule` 이 평소처럼 이륙하고(`JumpModule`
  무변경, 크라우치를 모른다) **스탠스는 `crouch` 로 남는다** — 캡슐 1.2 로 뛰어 낮은 틈을
  통과하는 크라우치 점프가 그냥 된다. `Airborne` 도 `loco_node(applied_stance)` 로
  `blend_position` 을 쓰므로 공중 이동 포즈는 `Crouch_Walk` 위에 `Jump_*` OneShot 이 얹힌다.
- 게임의 직접 호출 `set_crouching(bool) -> bool` 은 키 경로와 같은 함수를 탄다(`JumpModule.jump()`
  와 같은 꼴 — `crouch_action` 을 비우고 이것만 부르는 모드). 지상이 아니거나 거부되면 false.
- 관측 표면: `is_crouching`·`is_stand_blocked`(의사 무관 — 숙인 채 지금 일어설 수 없는 자리),
  시그널 `crouched`/`stood_up`/`stand_refused`. 검증 씬이 `is_stand_blocked` 로 통로 안 내내
  빨간 오버레이를 얹는다(점프 씬의 코요테 표시와 같은 방식).

### 6. 클립은 tier 번들 `crouch.glb`, 옆·뒤는 `Crouch_Walk` 재사용

[ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) 규칙대로 blender
[#15](https://github.com/align-seongjun/motion-lab-blender/issues/15) 가 `crouch.glb`(`Crouch_Idle`·
`Crouch_Walk`, 둘 다 Quaternius)를 만들고 모듈이 `setup()` 에서 라이브러리 `crouch` 로 등록한다.
스탠스 정의:

```
gaits:  idle Crouch_Idle 0.0 · walk Crouch_Walk 1.6
strafe: left/right/back = Crouch_Walk × walk × 방향
```

옆·뒤에 전방 클립을 꽂는 건 `unarmed` 의 `diagonals` 와 같은 타협이다 — 안 꽂으면
`max_speed_in_dir()` 의 껍질이 전방 선분 하나뿐이라 1인칭(`CAMERA` facing)에서 옆·뒤 상한이
0 이 되어 숙인 채 스트레이프를 못 한다. 대가는 발 미끄러짐(발은 앞을 밟는데 이동은 옆).
M2M 벤더의 `walk-stealth`/`run-stealth` 는 크라우치 달리기가 필요해질 때의 후보로 남긴다.

### 7. 파라미터

| 이름 | 기본값 | 근거 |
|------|--------|------|
| `crouch_action` (`@export`) | `&"crouch"` (C) | [#93] 패턴 — `motion_lab.gd` 가 없을 때 채워 주는 이름 |
| `crouch_input_mode` (`@export`) | TOGGLE | 레거시. HOLD 는 walk/sprint 와 같은 런타임 전환 표면 |
| `crouch_height` (`@export`) | 1.2 m | `Crouch_Idle` 포즈 높이 근사. 서 있는 값(1.8)은 씬 캡슐에서 읽는다 |
| `Stance` xfade | 0.25 s | 레거시 `Stance` 노드 값(`6d7146e^` anim_set.gd). 입력별 `reset` 은 끈다 — 켜면 스탠스를 바꿀 때마다 이동 클립이 0프레임부터 다시 시작해 발이 튄다 |
| `eye_offset` (리그) | 0 → 숙이면 -(1.8 - `crouch_height`) | 캡슐이 줄어든 만큼 눈도 내려간다 |
| crouch walk 속력 | 1.6 m/s | `unarmed` walk 와 같은 값 — 클립 케이던스가 걷기 |

### 8. 검증 지형·테스트 ([#149](https://github.com/align-seongjun/motion-lab-godot/issues/149)·[#150](https://github.com/align-seongjun/motion-lab-godot/issues/150)) — basic 씬과 분리, 모듈은 basic + Crouch 만

`training_crouch.tscn` 은 [모듈 검증 씬 가이드](motion-lab-guide-module-scenes)대로 `Modules` 에
`LocomotionModule` + `CrouchModule` 만 둔다. 통로 셋 — 낮은 통로(천장 1.4 × 4 m: 서면 못 들어가고
숙이면 통과), 긴 통로(1.4 × 12 m: 안에서 C → 거부, 나와서 다시 C), 높은 통로(2.2 m, 대조군).
통로는 벽 없이 천장 슬래브만이라 옆으로 빠져 baseline(모듈 뗀 사본) 비교가 성립하고, 지형에
경사·단차가 없어 진입에 다른 모듈이 필요 없다. `test_crouch.gd` 가 격리·토글·HOLD·속력 클램프·
1인칭 스트레이프·천장 거부(자동 기립 없음)·게이트(Interaction·Airborne 중 무시, 크라우치 점프
유지)를, `test_training_crouch.gd` 가 씬 계약·통로 기하·baseline·오버레이/HUD 를 헤드리스로 고정한다.

## 근거

- **상태는 경계가 필요할 때만** — [ADR-018] 은 상태 없이(수평 소유권이 Locomotion), [ADR-019] 는
  상태로(지상 동작을 끌 경계) 갔다. 크라우치는 둘 중 전자다: 물리도 소유권도 basic 그대로고
  끌 것도 없다. 상태를 만들면 `LocomotionState` 171줄을 복제해 놓고 클립·속력만 바꾸는 꼴이다.
- **스탠스 등록형은 어차피 갚아야 할 부채** — 12스탠스 모듈이 올 때 `const` 를 풀어야 했다.
  크라우치가 먼저 왔으니 최소형(`ensure_stance` + `Stance` 노드)으로 지금 갚고, 스탠스 모듈은
  같은 함수를 12번 부르면 된다. `ensure_action_slot()` 의 순서 독립화도 그 모듈이 필요로 할
  것이었다.
- **[ADR-017]·[ADR-019] 와 같은 잣대** — 핸들러 하나짜리 라우터는 세우지 않는다. 지금 세우면
  `gather_input()` 규약을 Jump·Interaction 에도 소급해야 하고(둘은 `physics_pre` 에서 직접
  읽는다), 그 비용을 정당화할 충돌이 아직 없다.
- **콜라이더를 안 줄이면 크라우치가 아니다** — 시각 스탠스만이면 M3 항목이 아니라 감정표현과
  다를 게 없다. 천장 검사는 콜라이더를 줄이는 순간 따라오는 필수 짝이다(줄였다 못 일어서게
  막지 않으면 천장에 박혀 `move_and_slide` 가 튄다).
- **writer 1개를 지금 지키고 인계를 미리 적는다** — `applied_stance` 에 writer 가 없던 자리를
  크라우치가 채우는 건 규칙 위반이 아니다. 둘째 writer 후보(`StanceModule`)가 올 때의 이관을
  결정 1 에 적어 두어 그때 ADR 없이 옮길 수 있게 한다.

## 트레이드오프

- **숙인 채 단발 클립이 서서 재생된다** — `Interact`·`Jump_Start/Land` 는 서 있는 포즈의
  클립이라 OneShot 이 얹히는 동안 상체가 일어선다(캡슐은 1.2 그대로). 낮은 천장 아래서 E 를
  누르면 머리가 천장을 뚫는다. 크라우치 전용 상호작용/점프 클립이 생기기 전까지의 비용이고,
  낮은 통로에 상호작용 대상을 두지 않는 건 씬 설계 몫이다.
- **옆·뒤 발 미끄러짐** — 결정 6. 껍질이 마름모(1.6)라 대각은 1.13 m/s 까지만.
- **거부된 기립은 플레이어가 다시 눌러야 한다** — 통로를 나와도 숙인 채다. 초안의 자동 기립은
  "트리거 없는 상태 변화" 라서 뺐고(#151), 대신 통로 안에 있는 동안 `is_stand_blocked` 표시와
  거부 순간의 `stand_refused` 로 "여기선 못 일어선다 / 방금 거부됐다" 를 알린다. HOLD 에서
  놓았는데 거부된 경우도 같아, 그 뒤엔 누름→해제 한 번이 더 든다.
- **`STANCES` 가 더는 `const` 가 아니다** — 테스트 프로세스 안에서 등록이 누적된다(멱등이라
  무해하지만, 모듈 없는 씬을 **같은 프로세스에서 뒤에** 띄우면 `STANCES` 에 `crouch` 정의는
  남아 있다). 트리는 `build()` 가 `unarmed` 만 조립하므로 격리 단언은 트리 기준으로 한다.
- **눈높이 오프셋이 리그 파라미터로 하나 는다** — 모듈이 리그를 직접 만지는 유일한 자리.
  리그가 "누가 왜" 를 모르는 단순 덧셈이라 다른 모듈(수영·슬라이드)이 같은 노브를 써도 된다 —
  다만 그때 writer 가 둘이 되면 그 값의 소유자를 정해야 한다.

## 번복 조건

- 슬라이드 착수 때 자식 순서 + `current_name` 게이트로 `C` 의 우선순위(sprint 중 슬라이드 /
  아니면 크라우치)가 안 풀리면 슬라이드 모듈이 `PlayerInputRouter` 를 세우고 크라우치 핸들러를
  그리로 옮긴다([ADR-019] 번복 조건 첫째 항과 같은 꼴).
- 크라우치 전용 상호작용·점프 클립이 들어오면 결정 5 의 "단발은 서서" 비용이 사라진다 —
  그때 `InteractionModule`/`JumpModule` 이 `applied_stance` 를 읽어 클립을 고르는 건 reader
  추가일 뿐 이 ADR 의 개정이 아니다.
- `StanceModule` 착수 시 결정 1 의 인계 규약대로 `applied_stance` writer 이관 + `bb.crouching`
  추가. 이 ADR 은 그때 "부분 개정" 으로 표시한다.
- 육안([#151](https://github.com/align-seongjun/motion-lab-godot/issues/151))에서 `crouch_height`
  1.2 가 `Crouch_Idle` 포즈와 눈에 띄게 다르면 값만 맞춘다 — 구조는 안 바뀐다.

## 관련

- [Phase 10 계획](motion-lab-plan-phase-10) M3 — 이 ADR 의 구현. seam 표 `PlayerInputRouter`·
  `STANCES` 행 개정
- [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) — `STANCES` 를 `unarmed` 로
  줄이고 `Stance` 노드를 뺀 결정. 여기서 등록형으로 되돌린다(`const` 12개로는 안 돌아간다)
- [ADR-019](motion-lab-adr-019-jump-module-airborne-state) — 상태 여부의 기준(경계)과 라우터
  안 세움의 잣대. 결정 5 의 크라우치 점프는 `JumpModule` 무변경의 결과
- [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) — 결정 3 의
  `ensure_action_slot()` 을 순서 독립으로 개정(입력 노드 하드코딩 제거)
- [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) — `crouch.glb`
- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈 계약·blackboard writer 1개·
  훅 순서 = 우선권
- [모듈 검증 씬 가이드](motion-lab-guide-module-scenes) — `training_crouch.tscn` 의 구성 원칙
