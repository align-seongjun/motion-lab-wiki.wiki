# Phase 12 — 상호작용 3동사 (들기·밀기·사용)

> 최초 작성일: 2026-09-10
> 근거: [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) (본 Phase 의 설계 결정) ·
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules) (모듈·seam 규약) ·
> [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) (tier 번들)

## 목표

`motion_lab` 애드온에 **`InteractionModule`** 을 추가한다 — 노드 하나를 `Modules` 밑에 넣으면
플레이어가 앞의 물체를 **들고**(E) **밀고**(접촉) **사용**(E, `Interact` 클립)할 수 있고,
빼면 센서·상태·번들 전부가 사라진다(에러 0). [ADR-017]의 결정 7건을 구현한다.

**basic 은 무변경이어야 한다** — 모듈이 없을 때 `AnimationTree` 는 `Loco → output` 그대로이고
`Interaction` 상태도 `interaction` 라이브러리도 없다. 이걸 격리 테스트로 고정하는 것이 이
Phase 의 안전장치다.

## 착수 순서 근거

[Phase 10 M1(수직 이동)](motion-lab-plan-phase-10)보다 **먼저** 한다 — 퍼즐 장르 가정에서
먼저 필요한 동사이고, 구역 시스템을 안 가져오면 싸다([ADR-017] 배경). 마일스톤 10은 열린
채 대기한다.

## 현재 격차 (구현 전 확인된 사실)

| 항목 | 현재 | 필요 |
|---|---|---|
| 대상 탐지 | 없음 — `ZoneSensor` 는 [#76] 으로 제거 | 전방 `Area3D` 센서(모듈이 생성·메시에 부착) |
| 단발 클립 재생 | 트리 `Loco_unarmed → output`, `ActionAnim` 없음 | OneShot 슬롯 멱등 삽입 + 최소형 `ActionAnim` |
| 상호작용 클립 | `Interact` 는 풀(`assets/pool/quaternius.glb`)에만 | `interaction.glb`(1클립), 모듈이 라이브러리 등록 |
| 입력 | move 4 + walk/sprint | `interact`(E) 액션 + 플러그인 기본 등록 |
| 상태 | `Locomotion` 1개 | `Interaction`(use 클립 동안 이동 잠금) |
| 검증 씬 프롭 | Steps/Wall/Ramp | 상자(carryable)·블록(pushable)·레버+문(usable) |
| 헤드리스 게이트 | 6종 | + `test_interaction`, 번들 정합성에 `interaction.glb` |

## 의존성 · 초기화 순서

```
player_host._ready()
  1. AnimSet.build(_tree, _player)        — 트리는 basic 그대로 (Loco → output)
  2. PlayerStateMachine / PlayerBlackboard 생성, _ctx = {machine, bb}
  3. Modules 자식 bind()
  4. Modules 자식 setup()  (자식 순서 — InteractionModule 은 LocomotionModule **뒤**)
       LocomotionModule.setup()            Locomotion 등록 (기존)
       InteractionModule.setup()           ← 12-4
         a. AnimSet.ensure_action_slot(host._tree)     Loco → ActionClip/Action(OneShot) → output
         b. host._player.add_animation_library(&"interaction", bundle)
         c. ctx.anim = ActionAnim.new(host._tree, host._player)   (없을 때만; 있으면 재사용)
         d. InteractSensor(Area3D) 생성 → host._mesh.add_child()
         e. ctx.machine.add(&"Interaction", InteractionState.new(host, ctx))
  5. _machine.start(&"Locomotion")
  6. _mesh.rotation = (0, PI, 0)           — 센서는 메시 자식이라 함께 돈다

매 물리 프레임 (player_host._physics_process)
  physics_pre   InteractionModule: ctx.anim.tick(delta)(소유자만) → 센서 스캔 → target 갱신
                → Locomotion 중 E: carried 있으면 drop / carryable 이면 pick /
                  usable 이면 machine.transition_to(&"Interaction", {target, anim})
  machine       Locomotion 또는 Interaction (프레임당 1회, [ADR-014])
  physics_post  InteractionModule: carried 용접 → pushable 접촉 밀어내기
```

의존 방향(단방향, 순환 없음):

| 읽는 쪽 | 읽히는 쪽 | 무엇 |
|---|---|---|
| `InteractionModule` | `host` | `_mesh` · `_tree` · `_player` · `global_position` · `velocity` |
| `InteractionModule` | `ctx` | `machine`(전이·`current_name`) · `anim`(생성/tick) |
| `InteractionModule` | `AnimSet` | `ensure_action_slot()` |
| `InteractionState` | `host` | `get_gravity()` · `velocity` · `move_decel` · `move_and_slide()` |
| `InteractionState` | `ctx.anim` | `play()` · `playing` |
| `InteractionState` | `msg` | `target`(→ `use(host)` 호출) · `anim`(클립 이름) |
| `ActionAnim` | `AnimationTree` | `parameters/Action/request`, `ActionClip.animation` |
| 대상(레버 등) | — | 애드온을 모른다. `use(by)` 를 갖기만 하면 된다 |

`InteractionState` 는 모듈을 모른다(역참조 없음) — 필요한 건 `transition_to` 의 `msg` 로
받는다. 모듈은 `Locomotion` 상태일 때만 E 를 해석한다(`Interaction` 중 E 는 무시).

## 마일스톤

### M1 — 번들 + Action seam

blender 레포 작업이 선행이고 godot 레포가 그 산출물을 문다(Phase 11 M1 과 같은 구조).

| task | 파일 | 내용 |
|---|---|---|
| **12-1** | `blender/scripts/clips.py` | `TIERS["interaction"] = ["Interact"]`. `$BLENDER -b --python scripts/build-bundle.py -- interaction` → `godot-test/addons/motion_lab/assets/interaction.glb` |
| **12-2** | `godot/addons/motion_lab/assets/interaction.glb` + `.import` · `tests/test_bundle_parity.gd` | `.import` 를 `importer="animation_library"` 로(자동 생성은 `scene`). 정합성 테스트의 `BUNDLE` 상수를 목록(`basic.glb`, `interaction.glb`)으로 바꿔 둘 다 풀과 수치 비교 + 애드온 용량 상한(1.5 MB) 유지 |
| **12-3** | `core/action_anim.gd`(신규) · `core/anim_set.gd` · `tests/test_module_isolation.gd` | 최소형 `ActionAnim`(`class_name`, RefCounted): `play(anim: StringName)`(`ActionClip.animation` 대입 + `parameters/Action/request = FIRE`, `_time = 길이`) · `stop()`(FADE_OUT) · `tick(delta)`(카운트다운 → `stop()`) · `playing`. `AnimSet.ensure_action_slot(tree)`: `Action` 노드가 있으면 return, 없으면 `ActionClip`(AnimationNodeAnimation) + `Action`(OneShot, fadein 0.1 / fadeout 0.15) 생성, `output` 연결을 끊고 `Loco_unarmed → Action.in`, `ActionClip → Action.shot`, `Action → output`. `ALLOWED` 에 `ActionAnim` 추가 |

**검증**: `interaction.glb` 에 클립 1개 · 66 deform 본 · `bash tests/run.sh` green(기존 6 test —
`test_basic_player` 의 "Action 노드 없음" 단언이 그대로 통과해야 한다: `build()` 는 안 바뀌었다).

### M2 — 모듈 골격 + 사용(use)

| task | 파일 | 내용 |
|---|---|---|
| **12-4** | `modules/interaction_module.gd`(신규) · `motion_lab.gd` | `class_name InteractionModule extends PlayerModule`. export: `interact_action := &"interact"` · 그룹 이름 3개(`carryable_group`/`pushable_group`/`usable_group`) · `sensor_size := Vector3(1.0, 1.2, 1.0)` · `sensor_offset := Vector3(0, 0.9, 0.8)` · `sensor_mask := 1` · `use_clip := &"interaction/Interact"` · `carry_offset := Vector3(0, 1.0, 0.9)` · `push_gap := 0.4` · `push_half_extent_fallback := 0.5`. `setup()` 은 위 초기화 순서 a~e. `physics_pre()`: `_actions_ready()` 가드([#93] 패턴) → `tick` → `_scan()`(겹친 body+area 중 3그룹 소속, 수평 최근접 → `target`) → `Locomotion` 중 `is_action_just_pressed` 면 우선순위대로(이번 task 는 use 만: `transition_to(&"Interaction", {target = target, anim = use_clip})`). 관측 표면 `target: Node3D` · `carried: RigidBody3D` · `prompt_text() -> String`("[E] 사용" 등, 없으면 ""). `reset()` 이 target/carried 를 비운다. `motion_lab.gd` `_DEFAULT_ACTIONS` 에 `"interact": KEY_E` |
| **12-5** | `states/interaction_state.gd`(신규, `class_name` 없음) | `enter(msg)`: `ctx.anim.play(msg.anim)`; `msg.target` 이 `has_method("use")` 면 `target.use(host)`. `physics_process`: 중력 · 수평 속도를 `move_decel` 로 0 에 붙임 · `move_and_slide()` · `ctx.anim.playing` 이 false 면 `&"Locomotion"`. 입력은 안 읽는다 |
| **12-6** | `tests/test_interaction.gd`(신규) · `tests/run.sh` | **격리**: `player_basic.tscn` 그대로 → 트리에 `Action` 없음 · `machine.has(&"Interaction")` 아님 · `AnimationPlayer` 에 `interaction` 라이브러리 없음. **모듈 부착**(테스트가 `InteractionModule` 노드를 `Modules` 에 추가 후 씬 진입) → 위 셋 전부 있음. **use 골든패스**: 앞 0.8 m 에 `usable` StaticBody3D(스크립트 `use(by)` 호출 횟수 기록) → 2 물리 프레임 후 `target` 이 그것 · `Input.action_press("interact")` → 다음 프레임 `current_name == &"Interaction"` · `use` 1회 · 그동안 W 를 눌러도 수평 속도 ≈ 0 · 클립 길이 경과 후 `Locomotion` 복귀. 등 뒤(-Z) 같은 대상 → `target == null`. `run.sh` `TESTS` 에 추가 |

**검증**: `bash tests/run.sh` green(7 test). 모듈 없는 씬의 기존 단언 전부 무변경.

### M3 — 들기 + 밀기

| task | 파일 | 내용 |
|---|---|---|
| **12-7** | `modules/interaction_module.gd` | **들기**. E 우선순위 완성: `carried != null` → `_drop()` / `target` 이 `carryable_group` 의 `RigidBody3D` → `_pick(target)` / `usable` → use. `_pick`: `freeze = true`, `collision_layer/mask` 를 저장 후 0. `_drop`: 복원(`freeze` 원값 포함), `carried = null`. `physics_post()`: `carried.global_position = host.global_position + host._mesh.global_basis * carry_offset`, `carried.rotation.y = host._mesh.rotation.y`(레거시 `drag_carried` 카트 분기). `prompt_text()` 에 "[E] 들기" / "[E] 놓기" |
| **12-8** | `modules/interaction_module.gd` | **밀기**. `physics_post()` 에서 `target` 이 `pushable_group` 소속이면(`RigidBody3D` 는 `freeze` 일 때만, 동적 강체는 건너뜀): `flat = 대상 - 플레이어`(y 제거), `dist`, 접촉 거리 `contact = push_gap + _half_extent(target)`; `dist < contact` 이고 `Vector2(velocity.xz).dot(flat.xz) > 0`(대상 쪽으로 이동 중) 일 때 `target.global_position += flat.normalized() * (contact - dist)`. `_half_extent`: 첫 `CollisionShape3D` 가 Box → `max(size.x, size.z) / 2`, Sphere/Cylinder/Capsule → `radius`, 그 외 → `push_half_extent_fallback`. 회전 없음, 밀린 뒤 플레이어가 물러나도 제자리(레거시 `_push_box`, #46) |
| **12-9** | `tests/test_interaction.gd` | **carry 골든패스**: 앞에 `carryable` RigidBody3D → E → `carried` 지정 · `freeze` · 레이어 0 · 위치가 `carry_offset` 자리 · W 로 1 s 이동 → 상자가 따라옴(플레이어와의 수평 거리 유지) · E → `carried == null` · `freeze`/레이어 원복. 들고 있을 때 앞에 `usable` 이 있어도 E 는 놓기(`use` 0회). **push 골든패스**: 앞 1.5 m 에 `pushable` AnimatableBody3D(1 m 상자) → W 1 s → 상자 z 가 전진 · 플레이어와 상자 거리 ≥ `contact` · S 로 물러남 → 상자 위치 불변. 옆으로 스쳐 지나갈 때(D) 상자 불변 |

**검증**: `bash tests/run.sh` green.

### M4 — 검증 씬 + 마감

| task | 파일 | 내용 |
|---|---|---|
| **12-10** | `godot/scenes/training_basic.tscn` · `scenes/training_basic.gd` · `scenes/props/lever.gd`(신규) · `tests/test_training_basic.gd` | 인스턴스된 `Player/Modules` 밑에 `InteractionModule` 노드 추가(`player_basic.tscn` 은 손대지 않는다 — basic 은 basic). 프롭 3종: 상자(`RigidBody3D` + BoxShape 0.6 m, 그룹 carryable) · 블록(`AnimatableBody3D` 1.2 m, 그룹 pushable) · 레버(`StaticBody3D`, 그룹 usable, `lever.gd`: `@export var door: NodePath`, `use(_by)` 가 문 `StaticBody3D` 를 y 로 2 m 올리고/내리는 토글). HUD `Combo` 라벨 아래에 `prompt_text()` 표시(모듈이 있을 때만, 매 프레임 폴링 — 대상은 매 프레임 바뀐다). 스모크에 프롭 3종 존재 + 모듈 부착 단언 |
| **12-11** | `tests/verify_addon_import.sh` · `tests/verify_addon_walk.gd` | 반입 검증에 `InteractionModule` 부착 + `interaction/Interact` 조회 + `Action` 노드 존재 확인 — "폴더 복사만으로 동작" 계약([#96])에 상호작용 포함 |
| **12-12** | 위키 | 육안 확인 후 [ADR-017] 상태 `Accepted` · 요구사항: 새 영역 `requirements/interaction/`(FR-ML-063 전방 탐지·064 들기·065 밀기·066 사용) + FR-ML-060~062 를 "구역 기반, [ADR-017]로 개정" 표시 · 아키텍처 스냅샷(모듈 목록·트리 구조) · [Phase 10 계획] seam 표 두 행 개정 표시 · 애드온 `README.md` 모듈 절 · `progress.md` 마감 |

**검증**: `bash tests/run.sh` + `bash tests/verify_addon_import.sh` green.
**육안 2조합** — TP+MOVEMENT(상자 들고 걷기·블록 밀어 정렬·레버로 문 열기), FP+CAMERA(같은
셋을 1인칭에서 — 센서가 카메라 yaw 를 따라오는지, 손 없이 상자가 눈앞에 떠 있는 게 참을
만한지).

## 검증 기준 (Phase 완료 조건)

1. `bash tests/run.sh` — 기존 6 test + `test_interaction` 전부 green, allowlist 밖 경고 0
2. `bash tests/verify_addon_import.sh` — 빈 프로젝트 반입 green(모듈 포함)
3. **basic 무변경** — 모듈 없는 씬에서 트리·상태·라이브러리가 Phase 12 이전과 동일(격리 단언)
4. 육안 2조합 통과
5. [ADR-017] 결정 7건이 코드에 반영되고 FR-ML-063~066 이 등록됨

## 범위 밖

[ADR-017] "범위 밖" 그대로 — 구역 15종·sticky 상호작용(앉기·운전·난간)·`ZoneManifest`·
세트장, 들기/밀기 애니메이션(스탠스 seam 이후), 입력 라우터(두 번째 자유 입력 모듈 때).
여기에 더해:

- 카메라 레이 보조 탐지·대상 강조 표시 — [ADR-017] 번복 조건에 걸릴 때만
- 놓기 위치 유효성(벽 안에 놓기 방지)·들고 있는 상자의 벽 관통 — 별건
- 밀린 블록의 낙하(kinematic 이라 턱에서 떠 있음) — 별건
- `use()` 호출을 클립의 임팩트 프레임에 맞추기 — 별건
- 메시 head/body 분리(`player_host.gd` 주석이 "Phase 12" 로 지목한 건) — 이 Phase 가 아니다. 별건으로 번호를 다시 받는다
- 수직 이동 — [Phase 10 M1](motion-lab-plan-phase-10), 이 Phase 다음
