# Phase 12 — 상호작용 액션 (레버·버튼 단발 클립)

> 최초 작성일: 2026-09-10
> 근거: [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) (본 Phase 의 설계 결정) ·
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules) (모듈·seam 규약) ·
> [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) (tier 번들)
> 2026-09-10 범위 정정: 초안의 들기·밀기(M3)와 대상 탐지·프롭은 뺐다([ADR-017] 상단 참조).

## 목표

`motion_lab` 애드온에 **`InteractionModule`** 을 추가한다 — 노드 하나를 `Modules` 밑에 넣으면
E 로 **`Interact` 클립이 이동 위에 재생되고 그동안 이동이 잠기며 `interacted` 시그널이
난다.** 빼면 OneShot 슬롯·상태·번들 전부가 사라진다(에러 0). [ADR-017]의 결정 6건을 구현한다.

이 Phase 의 실체는 **Action seam** 이다 — [#76] 이 걷어낸 OneShot 서브트리 + `ActionAnim` 을
최소형으로 되살리고, 그걸 처음 쓰는 모듈 하나를 얹는다. 감정표현·전투·점프가 뒤에 같은
seam 을 쓴다.

**basic 은 무변경이어야 한다** — 모듈이 없을 때 `AnimationTree` 는 `Loco → output` 그대로이고
`Interaction` 상태도 `interaction` 라이브러리도 없다. 이걸 격리 테스트로 고정하는 것이 이
Phase 의 안전장치다.

## 착수 순서 근거

[Phase 10 M1(수직 이동)](motion-lab-plan-phase-10)보다 **먼저** 한다 — 퍼즐 장르 가정에서
먼저 필요한 동작이고, 구역 시스템을 안 가져오면 싸다([ADR-017] 배경). 마일스톤 10은 열린
채 대기한다.

## 현재 격차 (구현 전 확인된 사실)

| 항목 | 현재 | 필요 |
|---|---|---|
| 단발 클립 재생 | 트리 `Loco_unarmed → output`, `ActionAnim` 없음([#76]) | OneShot 슬롯 멱등 삽입 + 최소형 `ActionAnim` |
| 상호작용 클립 | `Interact` 는 풀(`assets/pool/quaternius.glb`)에만 | `interaction.glb`(1클립), 모듈이 라이브러리 등록 |
| 입력 | move 4 + walk/sprint | `interact`(E) 액션 + 플러그인 기본 등록 |
| 상태 | `Locomotion` 1개 | `Interaction`(클립 동안 이동 잠금) |
| 게임 쪽 훅 | 없음 | `interacted` 시그널 + `interact()` 메서드 |
| 검증 씬 | 시점/facing 토글 | 모듈 노드 + HUD 에 액션 상태 표시 |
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
         d. ctx.machine.add(&"Interaction", InteractionState.new(host, ctx))
  5. _machine.start(&"Locomotion")

매 물리 프레임 (player_host._physics_process)
  physics_pre   InteractionModule: ctx.anim.tick(delta)(소유자만)
                → Locomotion 중 E(또는 interact() 호출) → interacted.emit()
                  + machine.transition_to(&"Interaction", {anim = use_clip})
  machine       Locomotion 또는 Interaction (프레임당 1회, [ADR-014])
  physics_post  (없음)
```

의존 방향(단방향, 순환 없음):

| 읽는 쪽 | 읽히는 쪽 | 무엇 |
|---|---|---|
| `InteractionModule` | `host` | `_tree` · `_player` |
| `InteractionModule` | `ctx` | `machine`(전이·`current_name`) · `anim`(생성/tick) |
| `InteractionModule` | `AnimSet` | `ensure_action_slot()` |
| `InteractionState` | `host` | `get_gravity()` · `velocity` · `move_decel` · `move_and_slide()` |
| `InteractionState` | `ctx.anim` | `play()` · `playing` |
| `InteractionState` | `msg` | `anim`(클립 이름) |
| `ActionAnim` | `AnimationTree` | `parameters/Action/request`, `ActionClip.animation` |
| 게임(레벨 스크립트) | `InteractionModule` | `interacted` 시그널 · `interact()` |

`InteractionState` 는 모듈을 모른다(역참조 없음) — 필요한 건 `transition_to` 의 `msg` 로
받는다. 모듈은 `Locomotion` 상태일 때만 E 를 해석한다(`Interaction` 중 E 는 무시 —
연타해도 클립이 재발사되지 않는다).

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

### M2 — 모듈 + 상태 + 테스트

| task | 파일 | 내용 |
|---|---|---|
| **12-4** | `modules/interaction_module.gd`(신규) · `motion_lab.gd` | `class_name InteractionModule extends PlayerModule`. `signal interacted`. export: `interact_action := &"interact"`(빈 값이면 키 입력 안 읽음 — 게임이 `interact()` 만 부르는 모드) · `use_clip := &"interaction/Interact"`. `setup()` 은 위 초기화 순서 a~d(`bundle` 은 `preload("res://addons/motion_lab/assets/interaction.glb")`). `physics_pre()`: 소유자면 `ctx.anim.tick(delta)` → `interact_action` 이 비어 있지 않고 `_actions_ready()`([#93] 패턴, 미등록이면 `push_error` 1회) 이고 `is_action_just_pressed` 면 `interact()`. `interact() -> bool`: `ctx.machine.current_name == &"Locomotion"` 일 때만 `interacted.emit()` + `transition_to(&"Interaction", {anim = use_clip})`, 그 외 false. 관측 표면 `is_interacting: bool`(`current_name == &"Interaction"`). `motion_lab.gd` `_DEFAULT_ACTIONS` 에 `"interact": KEY_E` |
| **12-5** | `states/interaction_state.gd`(신규, `class_name` 없음) | `enter(msg)`: `ctx.anim.play(msg.anim)`. `physics_process`: 중력 · 수평 속도를 `host.move_decel` 로 0 에 붙임 · `move_and_slide()` · `ctx.anim.playing` 이 false 면 `&"Locomotion"`. 입력은 안 읽는다. `exit()`: 클립이 아직 돌면(테스트 `reset_state()` 경로) `ctx.anim.stop()` |
| **12-6** | `tests/test_interaction.gd`(신규) · `tests/run.sh` | **격리**: `player_basic.tscn` 그대로 → 트리에 `Action` 없음 · `machine.has(&"Interaction")` 아님 · `AnimationPlayer` 에 `interaction` 라이브러리 없음. **모듈 부착**(테스트가 `InteractionModule` 노드를 `Modules` 에 추가 후 씬 진입) → 위 셋 전부 있음 + `interaction/Interact` 조회됨. **골든패스**: `Input.action_press("interact")` → 다음 물리 프레임 `current_name == &"Interaction"` · `interacted` 1회 · `parameters/Action/active` true · 그동안 W 를 눌러도 수평 속도 ≈ 0 · `Interaction` 중 E 재입력 → 시그널 추가 없음 · 클립 길이 경과 후 `Locomotion` 복귀 + W 로 다시 움직임. `interact()` 직접 호출도 같은 경로. `interact_action` 을 비운 모듈은 E 에 반응하지 않음. `run.sh` `TESTS` 에 추가 |

**검증**: `bash tests/run.sh` green(7 test). 모듈 없는 씬의 기존 단언 전부 무변경.

### M3 — 검증 씬 + 마감

| task | 파일 | 내용 |
|---|---|---|
| **12-7** | `godot/scenes/training_basic.tscn` · `scenes/training_basic.gd` · `tests/test_training_basic.gd` | 인스턴스된 `Player/Modules` 밑에 `InteractionModule` 노드 추가(`player_basic.tscn` 은 손대지 않는다 — basic 은 basic). HUD `Combo` 라벨에 줄 추가: `[E] 상호작용 — 횟수 N · 상태 (대기/재생 중)` — `interacted` 를 씬이 연결해 세고, 상태는 `is_interacting` 폴링. 스모크에 모듈 부착 + `Action` 노드 존재 단언 |
| **12-8** | `tests/verify_addon_import.sh` · `tests/verify_addon_walk.gd` | 반입 검증에 `InteractionModule` 부착 + `interaction/Interact` 조회 + E → `Interaction` 진입 확인 — "폴더 복사만으로 동작" 계약([#96])에 상호작용 포함 |
| **12-9** | 위키 | 육안 확인 후 [ADR-017] 상태 `Accepted` · 요구사항: 새 영역 `requirements/interaction/`(FR-ML-063 단발 상호작용 액션 + 게임 훅) + FR-ML-060~062 를 "구역 기반, [ADR-017]로 개정" 표시 · 아키텍처 스냅샷(모듈 목록·트리 구조 `Loco → Action → output`) · [Phase 10 계획] seam 표 두 행 개정 표시 · 애드온 `README.md` 모듈 절 · `progress.md` 마감 |

**검증**: `bash tests/run.sh` + `bash tests/verify_addon_import.sh` green.
**육안 2조합** — TP+MOVEMENT(걷다 E → 손 뻗는 동작 · 그동안 제자리 · 끝나면 다시 걸음 ·
연타 무시), FP+CAMERA(1인칭에서 같은 것 — 몸이 `HIDE_BODY` 라 동작이 안 보이는 게 맞는지,
`HIDE_HEAD` 면 팔이 보이는지).

## 검증 기준 (Phase 완료 조건)

1. `bash tests/run.sh` — 기존 6 test + `test_interaction` 전부 green, allowlist 밖 경고 0
2. `bash tests/verify_addon_import.sh` — 빈 프로젝트 반입 green(모듈 포함)
3. **basic 무변경** — 모듈 없는 씬에서 트리·상태·라이브러리가 Phase 12 이전과 동일(격리 단언)
4. 육안 2조합 통과
5. [ADR-017] 결정 6건이 코드에 반영되고 FR-ML-063 이 등록됨

## 범위 밖

[ADR-017] "범위 밖" 그대로 — 대상 탐지(전방 센서·그룹)·오브젝트 로직(레버→문)·들기·밀기·
구역 15종·sticky 상호작용·`ZoneManifest`·세트장, 입력 라우터(두 번째 자유 입력 모듈 때).
여기에 더해:

- 레버/버튼 전용 클립 저작 — 풀에 없음, M2M 저작 경로로 별건
- `interacted` 를 클립의 임팩트 프레임에 맞추기 · 종료 시그널 — 게임 쪽 요구가 생기면
- `ActionAnim` 확장(A/B 크로스페이드·hold·sticky·next 체인) — 점프·감정표현·앉기가 올 때
- 메시 head/body 분리(`player_host.gd` 주석이 "Phase 12" 로 지목한 건) — 이 Phase 가 아니다. 별건으로 번호를 다시 받는다
- 수직 이동 — [Phase 10 M1](motion-lab-plan-phase-10), 이 Phase 다음
