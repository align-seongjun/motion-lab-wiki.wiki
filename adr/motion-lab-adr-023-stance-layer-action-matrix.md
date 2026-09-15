# ADR-023: 스탠스 레이어 — "모듈" 은 액션으로 좁히고, 스탠스는 core 의 별도 층이 갖는다

> 최초 작성일: 2026-09-15
> 상태: **Proposed** — 결정 1~8 은 2026-09-15 합의. 스파이크 S1(상체 마스크 품질)·S2(crouch × jump 클립)
> 결과로 결정 9 의 빈 칸을 채운 뒤 Accepted 로 올린다. 구현은 애드온 **v0.3.0**(breaking).
> 개정 대상(결정은 유지, 경계만 이동): [ADR-010](motion-lab-adr-010-opt-in-capability-modules) "능력 모듈" →
> 액션 모듈 + 스탠스 writer 의 두 분류; [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) 최소형
> Action seam 에 상체 마스크 추가; [ADR-020](motion-lab-adr-020-crouch-stance-override) 결정 1(writer)·4(천장
> 검사)의 **효과 적용**이 `CrouchModule` 에서 스탠스 레이어로 이관. [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 무변경 — 프리셋은 여전히 씬.

## 배경

ADR-022 뒤 "프리셋 두 개(Interaction + Crouch, Jump + Crouch)를 만들자" 는 요청에서, 지금 구조로 그 씬을
만들면 **앉은 채 E 를 누르면 벌떡 일어나 레버를 당기고 다시 앉는** 결과가 나온다는 것이 드러났다 —
`InteractionModule` 은 `current_name == Locomotion` 만 보고(크라우치는 상태가 아니라 스탠스라 통과),
`interaction/Interact` 는 서 있는 클립 한 벌뿐이며 OneShot 에 본 필터가 없어 전신이 바뀐다. 캡슐은 1.2
그대로라 낮은 천장에서 머리가 뚫린다. 코드는 안 터지고 게이트 15종은 통과한다 — **조용한 어긋남**이다.

같은 종류의 요구가 줄지어 있다: 앉은 채 제자리 점프, 앉은 채 상호작용, 엎드린 채 상호작용, 앉은 채 계단
오르기. ADR-020 이 크라우치를 FSM 상태가 아닌 **스탠스 오버라이드**(`bb.applied_stance` 값)로 만든 것은
정확히 이 조합을 위해서였는데, 그 값을 *읽는 쪽*(액션)이 아무것도 하지 않아 절반만 구현된 상태였다.

첫 답으로 "액션 모듈마다 `{"unarmed": …, "crouch": …}` export 사전 + 없으면 unarmed 폴백" 을 검토했고
**기각**했다(2026-09-15): (1) 문자열 키로 스탠스를 아는 것이라 격리 테스트가 못 잡는 결합, (2) 스탠스 S ×
액션 A 매트릭스가 A 개 파일에 흩어져 소유자가 없음, (3) 폴백 때문에 빈 칸이 *조용함* — 지금 겪는 문제
그대로, (4) 프리셋 씬이 export 값을 바꾸면 *의미*가 `.tscn` 에 숨어 프리셋끼리 갈라짐, (5) 크라우치 ↔
상호작용 규칙 하나가 두 파일로 쪼개짐.

"모듈화 자체를 철회할까" 도 검토했다. 모놀리스로 가면 매트릭스가 사라지는 게 아니라 한 파일의 `if`
체인이 된다 — Phase 9 이전 `player_full` 을 버린 이유가 그것이고, 액션 축에 대해서는 opt-in 모듈이
Phase 9~12 에서 실제로 잘 조합됐다. 문제는 모듈화가 아니라, **성격이 다른 둘(액션 · 스탠스)을 같은
평면 목록에 넣은 것**이다. 액션은 *하는 것*(순간적, 시간상 배타적, 관계 = 키 우선순위), 스탠스는
*있는 상태*(지속적, 모든 액션의 모양·수치를 바꾸는 **차원**). 평면 목록은 격자를 표현할 수 없다.

## 결정

### 1. 두 분류 — 액션 모듈과 스탠스 writer

`Player/Modules` 자식은 여전히 opt-in `PlayerModule` 이지만 역할이 둘로 나뉜다.

| 분류 | 예 | 하는 일 | 스탠스를 아는가 |
|---|---|---|---|
| **액션 모듈** | `InteractionModule` · `JumpModule` · `StepUpModule` (· `LocomotionModule`) | 상태 등록·키 처리·물리 — 지금 그대로. 추가로 자기 **종류**와 클립을 *선언*만 한다 | **모른다** — 스탠스 이름을 코드 어디에도 쓰지 않는다 |
| **스탠스 writer** | `CrouchModule` (앞으로 prone 등) | 키 → `ctx.stance.request(name)` | 자기 스탠스 하나를 `Stance` 리소스로 들고 와 등록 |

자식 순서 = 우선순위([ADR-010]) 규약은 그대로다. 두 분류 사이 순서 제약은 없다(키가 안 겹친다).

### 2. 스탠스 = 데이터 — `Stance` Resource, 스탠스당 `.tres` 하나

```gdscript
# addons/motion_lab/core/stance.gd
class_name Stance extends Resource
@export var name: StringName                    # &"unarmed" · &"crouch" · &"prone"
# 모습 — 지금 AnimSet.STANCES 행 그대로
@export var gaits: Dictionary                   # {"idle": ["locomotion/Idle_A", 0.0], "walk": [...], ...}
@export var strafe: Dictionary
@export var diagonals: Dictionary
# 몸
@export var capsule_height := 1.8               # 눈높이 offset 은 base 와의 높이 차로 레이어가 계산(지금 CrouchModule 과 같은 식)
# 액션 정책 — 매트릭스의 "이 스탠스 행"
@export var upper_body_actions := true          # 상체 액션(Body.UPPER)을 마스크로 허용
@export var full_body_actions: Dictionary       # {&"jump": {&"jump/Jump_Start": &"jump/Crouch_Jump_Start", ...}}  액션 id → {원본 클립: 이 스탠스의 클립}
@export var forbidden_actions: Array[StringName]  # [&"jump"] — 이 스탠스에서 그 액션은 시작되지 않는다
```

파일: `addons/motion_lab/stances/unarmed.tres`(basic 이 항상 실음), `stances/crouch.tres`(`CrouchModule` 이
들고 옴). `AnimSet.STANCES` 는 정의의 원본이 아니라 **레이어가 리소스에서 채우는 런타임 레지스트리**가
된다 — `unarmed` 행이 코드에서 리소스로 나간다. 한 행 = 한 파일이라 "prone 에서 뭐가 되나" 는 파일 하나에
다 보인다. 게임마다 다른 것은 이 파일과 씬이지 코드가 아니다.

### 3. 스탠스 레이어 = host 가 항상 세우는 core 객체 (`ctx.stance`)

```gdscript
# addons/motion_lab/core/stance_layer.gd
class_name StanceLayer extends RefCounted
const BASE := &"unarmed"
var current: StringName = BASE
signal changed(from: StringName, to: StringName)
signal refused(to: StringName)                    # can_request 실패

func register(def: Stance) -> void                # 멱등. AnimSet.ensure_stance(트리) + 캡슐 복제본 준비
func can_request(name: StringName) -> bool        # 더 높은 캡슐로 갈 때 천장 검사 (지금 CrouchModule._stand_solution — 가장자리 밀어내기 포함)
func request(name: StringName) -> bool            # **유일한 writer 경로**: bb.applied_stance · Stance Transition · 캡슐 shape/position · camera eye_offset · changed
func resolve(action: StringName, body: int, clips: Array[StringName]) -> Dictionary
func param(action: StringName, key: StringName, default: Variant) -> Variant   # 결정 6
```

- basic 에도 있다(`unarmed` 하나). 액션 모듈은 분기 없이 항상 `resolve()` 를 부른다.
- `request()` 는 `machine.current_name == Locomotion` 게이트를 **두지 않는다** — 그건 writer(크라우치 모듈)의
  입력 정책이다(ADR-020 결정 3·5 유지). 레이어는 "지금 이 스탠스로 갈 수 있는가(천장)" 만 판단한다.
- `PlayerBlackboard.applied_stance` 의 writer 는 이 레이어 하나다(ADR-020 결정 1 의 "writer 하나" 규약이
  모듈에서 레이어로 이동). `StanceModule`(12스탠스) 인계 규약은 더 필요 없다 — 그것도 writer 하나일 뿐이다.

### 4. 액션은 종류만 선언한다 — `Body.UPPER / FULL / NONE`

```gdscript
# core/player_module.gd
enum Body { NONE, UPPER, FULL }
```

| 모듈 | `ACTION` | `Body` | 클립 |
|---|---|---|---|
| `InteractionModule` | `&"interact"` | `UPPER` | `interaction/Interact` |
| `JumpModule` | `&"jump"` | `FULL` | `jump/Jump_Start` · `Jump_air` · `Jump_Land` |
| `StepUpModule` | `&"step_up"` | `NONE` | (물리 전용 — 스탠스별 **수치**만, 결정 6) |
| `LocomotionModule` | — | — | 스탠스의 `gaits` 자체가 이동이다. `resolve()` 안 부름 |

액션 시작 지점에서 한 줄:

```gdscript
var r := ctx.stance.resolve(ACTION, BODY, CLIPS)
if not r.ok: return false                        # 금지 또는 미기입 — 조용한 폴백 없음
ctx.machine.transition_to(&"Interaction", {anim = r.clips[0], mask = r.mask})
```

### 5. `resolve()` 의 답은 셋 중 하나 — 폴백 없음

| 조건 | 결과 |
|---|---|
| `current == BASE` | `{ok: true, clips: 원본, mask: false}` — `unarmed` 는 **저작 스탠스**라 셀이 필요 없다 |
| `forbidden_actions.has(action)` | `{ok: false, reason: &"forbidden"}` |
| `body == NONE` | `{ok: true}` |
| `body == UPPER` | `upper_body_actions` 이면 `{ok: true, clips: 원본, mask: true}`, 아니면 `{ok: false, reason: &"unspecified"}` |
| `body == FULL` | `full_body_actions[action]` 에 **모든** 원본 클립의 치환이 있으면 `{ok: true, clips: 치환, mask: false}`, 하나라도 없으면 `{ok: false, reason: &"unspecified"}` |

"이 스탠스에서도 서 있는 클립을 그대로 쓴다" 는 셀은 **항등 치환을 명시**한다(`{&"jump/Jump_Start": &"jump/Jump_Start"}`).
장황하지만, 명시와 누락이 구분되는 것이 이 ADR 의 목적이다. `reason` 은 검증 씬 HUD 와 테스트가 읽는다.

### 6. 스탠스별 수치는 스탠스 데이터에 — `param()`

`Stance.params: Dictionary` — `{&"step_up": {&"max_step_height": 0.25}, &"jump": {&"jump_velocity": 3.4}}`.
액션은 `ctx.stance.param(ACTION, &"max_step_height", max_step_height)` 로 읽고, 없으면 자기 export 기본값.
수치는 폴백을 허용한다(빈 칸이 "서 있을 때와 같다" 로 읽혀도 어긋나 보이지 않는다) — 결정 5 의 클립과
다른 이유는 클립은 **보이고** 수치는 **안 보이기** 때문이다.

### 7. 상체 마스크 — 리그 계층에서 계산, `Action` OneShot 의 filter

`AnimSet.ensure_action_slot()` 이 `Action`(OneShot) 을 끼울 때 `Skeleton3D` 계층을 읽어 **`spine_01` 서브트리**
(spine_01/02/03 · clavicle · arm · hand · finger · neck · head — 마네킹 기준 `root > pelvis > spine_01`, 다리는
`pelvis` 직속)를 filter 경로로 등록해 두고 `filter_enabled = false` 로 둔다. `ActionAnim.play(anim, mask)` 가
재생마다 `filter_enabled` 를 켜고 끈다. 본 이름 하드코딩 없음 — 리그가 바뀌어도 "첫 spine 본" 규칙만 유지.

### 8. 완결성 게이트 — `tests/test_stance_matrix.gd`

`addons/motion_lab/scenes/player_*.tscn` 마다 인스턴스해서, 등록된 **비-base 스탠스 × 붙은 액션 모듈** 셀
전부에 `resolve()` 가 `ok` 또는 `forbidden` 을 답하는지 단언한다. `unspecified` 하나라도 나오면 **실패**.
이것이 "앉은 채 E 가 벌떡 일어나는" 류를 코드 단계에서 잡는 장치다. 모듈 검증 씬(`scenes/training_*.tscn`,
basic + 모듈 하나)은 대상이 아니다 — 거기엔 스탠스와 액션이 같이 있지 않다.

### 9. 첫 매트릭스 (스파이크 뒤 확정)

| | `interact` (UPPER) | `jump` (FULL) | `step_up` (NONE) |
|---|---|---|---|
| `unarmed` | 원본 | 원본 | — |
| `crouch` | **마스크** — `upper_body_actions = true` (S1 성립 2026-09-15, 아래) | **S2** — 풀에 앉은 점프 클립이 있으면 치환, 없으면 `forbidden` 으로 시작하고 클립은 후속(blender) | `params.max_step_height` 낮춤(값은 구현 시) |

**S1 스파이크 — 성립** ([#162](https://github.com/align-seongjun/motion-lab-godot/issues/162), 2026-09-15):
`training_crouch.tscn` 에 Interaction 을 얹고 `Action` OneShot 에 `spine_01` 서브트리(54본, Interact 트랙
55개 중 45개 on / pelvis·다리 10개 통과)를 filter 로 걸어 `Crouch_Idle` 위에서 재생, 3/4 정면·측면 각 3장
육안. 골반·다리는 앉은 채 유지되고 상체만 재생 — 머리 본 높이 서 있음 1.53 / `Crouch_Idle` 0.82 /
마스크 없음(현재) **1.53**(완전 기립) / 마스크 1.01~1.03(crouch 캡슐 1.2 안, 1.4 m 통로 관통 없음) /
종료 후 0.81 복귀. 허리 경계에서 웅크린 앞기울임이 Interact 의 직립 척추로 펴지긴 하지만 실루엣은
앉은 채로 읽히고 팔·다리 관통 없음 — 판정 기준(상체 기립 · 관통) 통과. 리그 계층은 결정 7 전제
그대로(`root > pelvis > spine_01`, 다리는 `pelvis` 직속). 스크린샷은 커밋하지 않았다(스파이크 규약).
**S2 스파이크**: Quaternius 82 · M2M 7 풀에서 앉은/낮은 자세 점프 클립 유무 확인 + 현재 "선 채 점프 모션이
앉은 몸에" 상태 스크린샷.

### 10. 범위 밖 (이 ADR 이 정하지 않는 것)

- **전이 규칙**("이륙하면 일어선다", "착지하면 앉는다"). ADR-020 결정 5(공중 스탠스 유지)가 그대로다.
  들어올 자리는 정해 둔다 — `Stance` 의 필드(예: `on_airborne: KEEP/STAND`)이지 씬 export 가 아니다.
- **prone 등 새 스탠스** — `.tres` + writer 하나. 이 ADR 이 만드는 통로로 들어오고 별도 결정은 필요 없다.
- **프리셋 씬**(ADR-022 결정 3) — 이 레이어 **위에** 얹는다. 첫 두 개(Interaction + Crouch, Jump + Crouch)의
  이름은 그때 정한다.
- **키가 겹치는 액션 간 우선순위** — 자식 순서 그대로.

## 구현 계약

### 초기화 순서 — `player_host._ready()`

1. `bb` · `machine` · `camera` (지금 그대로)
2. **`_stance = StanceLayer.new(self, _tree, _player, bb, _camera)` → `_stance.register(preload("…/stances/unarmed.tres"))`** — `AnimSet.build()` 보다 **먼저**. `build()` 는 `STANCES[BASE]` 를 읽어 `Loco_unarmed` 를 만든다
3. `AnimSet.build(_tree, _player)` (시그니처 유지 — 레지스트리에서 읽음)
4. `ctx = {bb, machine, stance, …}`
5. 모듈 `bind()` → `setup()` — `CrouchModule.setup()` 이 `ctx.stance.register(crouch.tres)` → 레이어가 `AnimSet.ensure_stance()` 호출(지금 모듈이 직접 부르던 것) · `Interaction/Jump.setup()` 이 `ensure_action_slot()`(마스크 경로 등록 포함)
6. `machine.start(&"Locomotion")`

### 의존성

```
Stance (Resource)            ← 아무것도 모름
StanceLayer                  → AnimSet · PlayerBlackboard · CameraRig · host CollisionShape3D · PhysicsDirectSpaceState3D(천장 프로브)
AnimSet                      → Stance(STANCES 레지스트리 항목 형태) · Skeleton3D(마스크)
ActionAnim                   → AnimationTree (mask 토글 추가)
PlayerModule.Body            ← 액션 모듈이 상수로 선언
InteractionModule · JumpModule · StepUpModule → ctx.stance (resolve/param)   ※ 스탠스 이름 없음
CrouchModule                 → ctx.stance (register/request/can_request) + 자기 Stance 리소스
```

격리 테스트(`test_module_isolation`) 허용 목록에 `Stance` · `StanceLayer` 추가. 모듈끼리는 여전히 참조 금지.

### 인터페이스 구현 대상

| 인터페이스 | 구현/선언하는 곳 |
|---|---|
| `Body` 상수 + `ACTION` + `CLIPS` | `InteractionModule`(UPPER) · `JumpModule`(FULL) · `StepUpModule`(NONE). `LocomotionModule` 은 선언 없음 |
| `Stance` 리소스 | `stances/unarmed.tres` · `stances/crouch.tres` |
| `resolve()` 호출 | `InteractionModule.interact()` · `JumpModule`(이륙 지점) |
| `param()` 호출 | `StepUpModule`(`max_step_height`) · `JumpModule`(`jump_velocity`) |
| `request()` 호출 | `CrouchModule.physics_pre()` · `set_crouching()` |

### `CrouchModule` 이후 모습

남는 것: `stance: Stance` export(기본 `crouch.tres`) · `crouch_action` · `crouch_input_mode`(TOGGLE/HOLD) ·
`physics_pre`(Locomotion 게이트 + 키 이벤트 → `request`) · `set_crouching()` · 시그널 `crouched`/`stood_up`/
`stand_refused`(레이어 `changed`/`refused` 를 받아 재발신 — 소비자 API 유지) · 관측 `is_crouching` /
`is_stand_blocked`(레이어에 위임). **나가는 것**: `crouch_height` export(→ `crouch.tres.capsule_height`),
`_bind_collider` · `_apply` · `_stand_solution` · `_probe_params` · 캡슐 복제본 · 눈높이 계산(→ 레이어).

### 검증 기준 (Accepted → 구현 완료 조건)

- 게이트 `tests/run.sh` 15 → **17종**(`test_stance_layer` · `test_stance_matrix` 추가) 전부 통과, 경고 0
- `tests/verify_addon_import.sh` 반입 OK — 크라우치 케이스(숙이기·천장 거부·기립) 동작 동일
- `test_crouch` 의 캡슐·천장·가장자리 케이스가 레이어 테스트로 옮겨져 **삭제 없이** 통과
- `test_interaction` · `test_jump` 에 "crouch 스탠스에서 시작 → 결정 9 의 셀대로" 케이스 각 1 + `unspecified` 거부 케이스 1
- `test_action_anim` 에 마스크 on/off 케이스 1
- 스크린샷: 앉은 채 E(S1 결과대로) · 앉은 채 Space(S2 결과대로) 육안 — [godot #133](https://github.com/align-seongjun/motion-lab-godot/issues/133) 을 스탠스 × 액션 육안 씬으로 범위 조정해 그 자리에서
- `grep -rn '"crouch"\|&"crouch"' addons/motion_lab/modules/{interaction,jump,step_up}_module.gd` **0건**

### Task 분해 (파일 단위, 순서대로 — 스파이크 뒤 이슈로 미러링)

| # | task | 파일 | 게이트 |
|---|---|---|---|
| S1 | 스파이크: 상체 마스크 품질 | 임시 스크립트(커밋 안 함) + 스크린샷 → 결정 9 채움 | — |
| S2 | 스파이크: crouch × jump 클립 | 풀 조사 + 스크린샷 → 결정 9 채움 | — |
| T1 | `Stance` 리소스 + `unarmed.tres` + `AnimSet.STANCES` 를 레지스트리로 | `core/stance.gd` · `stances/unarmed.tres` · `core/anim_set.gd` · `tests/test_anim_set.gd` | 15/15 |
| T2 | `StanceLayer` register/request/can_request + host 배선 + 격리 허용 목록 | `core/stance_layer.gd` · `core/player_host.gd` · `tests/test_module_isolation.gd` · `tests/test_stance_layer.gd`(신규) | 16/16 |
| T3 | `CrouchModule` 을 writer 로 축소 + `crouch.tres` | `modules/crouch_module.gd` · `stances/crouch.tres` · `tests/test_crouch.gd` · `tests/test_training_crouch.gd` · `verify_addon_walk.gd` | 16/16 + 반입 |
| T4 | 액션 선언 + `resolve`/`param` + 마스크 | `core/player_module.gd` · `core/anim_set.gd`(필터) · `core/action_anim.gd` · `modules/{interaction,jump,step_up}_module.gd` · `states/{interaction,airborne}_state.gd` · 테스트 3종 | 16/16 |
| T5 | 완결성 게이트 + `crouch.tres` 셀(결정 9) | `tests/test_stance_matrix.gd`(신규) · `tests/run.sh` · `stances/crouch.tres` | **17/17** |
| T6 | 문서 — README · `plugin.cfg` · 위키(아키텍처 character-state-machine/animation-tree · FR 1건 · 용어 사전 "스탠스 레이어") · ADR-010/017/020 상태줄 · patch-notes v0.3.0 + QA | — | — |

T1~T5 는 브랜치 하나(`feat/stance-layer`), task 마다 커밋 + `progress.md` 한 줄. 프리셋 씬은 **별도 마일스톤**.

## 근거

- **층마다 형태가 다르다** — 액션은 코드, 스탠스는 데이터, 프리셋은 씬. 재사용 단위가 셋으로 분명해지고,
  게임마다 바뀌는 것은 데이터와 씬뿐이다.
- **N + M**, N × M 이 아니다 — 스탠스 추가 = 행(`.tres` + 클립), 액션 추가 = 열(모듈이 종류 선언). 상체
  액션은 열 하나로 모든 스탠스에서 끝난다(S1 이 성립하면).
- **빈 칸이 시끄럽다** — 결정 5·8 이 "테스트는 통과하고 눈으로만 틀린" 상태를 만들 수 없게 한다.
- **부품은 이미 있다** — `AnimSet.STANCES` 표, `ensure_stance/request_stance`, ADR-020 의 writer 하나 규약과
  천장 검사. 새로 짓는 것이 아니라 흩어진 것을 층으로 승격하는 일에 가깝다.

## 트레이드오프

- **breaking 두 번째**(v0.2.0 직후 v0.3.0) — `crouch_height` export 제거, `ActionAnim.play` 시그니처,
  `AnimSet.STANCES` 를 직접 읽던 소비자. 소비자 0 인 지금이 가장 싸다.
- **항등 치환의 장황함**(결정 5) — 스탠스 × 전신 액션마다 클립 수만큼 줄이 는다. 명시성의 값이다.
- **마스크 품질은 코드로 검증 못 한다** — S1 이 실패하면 상체 액션도 변형 클립이 필요해져 blender 작업이
  액션 수만큼 는다. 그 갈림길을 ADR 앞에 둔 이유.
- **레이어가 god object 가 될 위험** — `resolve()` 의 답을 셋(마스크/치환/금지)으로 고정한다. "이 스탠스에서
  이 액션은 특별 로직" 이 필요해지는 순간 그건 셀이 아니라 **새 액션 모듈**(예: 앉아서 슬라이드 = `SlideModule`)이다.
- `unarmed` 가 코드에서 리소스로 나가면 `AnimSet` 정적 함수는 등록 전에 비어 있다 — host 가 항상 먼저
  등록하고, 테스트는 `register(unarmed.tres)` 를 fixture 로 둔다.

## 번복 조건

- S1·S2 둘 다 실패하고(마스크 불량 + 앉은 점프 클립 없음) 클립 제작 비용이 감당 안 되면, 결정 5 를
  "비-base 스탠스에서 전신 액션은 기본 `forbidden`" 으로 좁혀 시작한다 — 구조는 유지, 매트릭스만 작게.
- 셀에 "특별 로직" 이 세 번째로 요구되면 결정 5 의 3값 고정을 재검토한다(그 전에 그것이 새 모듈이 아닌지 먼저).
- 프리셋이 서열을 갖게 되면 ADR-022 번복 조건과 함께 본다.

## 관련

- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈(두 분류로 개정)
- [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) — Action seam(마스크 추가)
- [ADR-020](motion-lab-adr-020-crouch-stance-override) — 스탠스 오버라이드(효과 적용을 레이어로)
- [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) — 프리셋(이 레이어 위에)
- [ADR-002](motion-lab-adr-002-blender-authored-custom-motions) — 변형 클립 제작 경로
- [godot #133](https://github.com/align-seongjun/motion-lab-godot/issues/133) — 스탠스 × 액션 육안 씬(범위 조정)
- [용어 사전](motion-lab-glossary) — 스탠스 · 스탠스 레이어 · 액션 모듈 · 스탠스 writer (T6 에서 추가)
