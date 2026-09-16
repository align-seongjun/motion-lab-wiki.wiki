# ADR-010: 플레이어 이동 능력을 opt-in 모듈 레이어로 분해 + `motion_lab` 애드온 추출 (ADR-008 대체)

> 최초 작성일: 2026-09-08
> 상태: Accepted — [ADR-023](motion-lab-adr-023-stance-layer-action-matrix)(2026-09-16)로 개정: "능력 모듈" 은 **액션 모듈**(종류만 선언, 스탠스 이름 모름)과
> **스탠스 writer**(자기 `.tres` 를 core 스탠스 레이어에 등록)의 두 분류가 되고, 스탠스 정의는 코드가 아니라
> `stances/*.tres` 다. 모듈의 opt-in 규약 자체는 그대로.
>
> [ADR-008](motion-lab-adr-008-player-state-machine)을 대체(Superseded)한다. ADR-008이 도입한
> 이동모드 FSM + 재생 컴포넌트 분해 자체는 이 ADR의 모듈 *안에서* 그대로 존속한다 —
> 달라지는 것은 그 상태·컴포넌트가 **항상 켜져 있는 한 덩어리**가 아니라 **자식 노드
> 단위로 켜고 끄는 능력 모듈**이 된다는 점이다.

## 배경

[Phase 7](motion-lab-plan-phase-7) / [ADR-008](motion-lab-adr-008-player-state-machine)로
`player.gd`(약 1004줄)는 이동모드 FSM 7상태(`LocomotionState` / `AirborneState` /
`ClimbState` / `HangState` / `SlideState` / `InteractionState` / `ComboState`) +
컴포넌트 5개(`CameraRig` / `ActionAnim` / `LedgeSensor` / `ZoneInteractor` / `Combat`) +
342줄 호스트로 정리됐다. 구조는 읽을 수 있게 됐지만 **능력이 전부 항상 켜져 있고 끌 수
없다** — `player.gd._ready`가 7상태를 모두 등록하고, 상태 파일끼리 `class_name`을 26곳
직접 참조하며(`AirborneState.COYOTE_TIME`을 5개 상태가 참조 → `airborne_state.gd`를 지우면
씬 전체가 컴파일 실패), `_free_input` 한 함수에 스탠스·크라우치·구역·구르기·던지기·공격·
조준·감정표현이 뭉쳐 있다.

이 프로젝트의 존재 이유는 "3D 게임을 위한 **재사용 가능한** 캐릭터·애니메이션 기반"이다.
그런데 다운스트림 게임이 전부 파쿠르·전투·12스탠스·구역 상호작용을 원하지는 않는다.
파쿠르 없는 탑다운, 전투 없는 워킹 시뮬처럼 **일부 능력만 필요한 프로젝트**가 이 컨트롤러를
가져다 쓰려면 지금은 안 쓰는 상태·컴포넌트를 통째로 들고 가거나 손으로 뜯어내야 한다.

ADR-008의 번복 조건은 이미 이 영역을 가리킨다 — *"이동 상태가 계층을 필요로 할 만큼
늘면 평면 FSM 대신 계층적 상태(HSM) … 재도입을 검토한다"*. "basic → +jump → +parkour"
가산 계층은 그 territory다.

## 결정

**능력 하나 = `Player/Modules` 노드 밑 자식 `Node` 하나.** 노드를 빼면 그 능력이 없어지고
에러도 없다. 컨트롤러의 GDScript 레이어를 **호스트 + 중립 공유 레이어 + 능력 모듈**로
재구성하고, 결과물을 `res://addons/motion_lab/` 애드온으로 추출한다. 이 저장소는 그 애드온을
자기 검증 세트장에 dogfood 한다.

ADR-001의 `AnimationTree`(단일 OneShot) 구조와 `AnimSet.STANCES` 테이블은 **불변**이다 —
이 ADR은 ADR-008과 마찬가지로 **재생 상태를 관리하는 GDScript**만 바꾼다.

### 모듈 시스템

```
Player (CharacterBody3D, player_host.gd)
  ├─ Mannequin · AnimationPlayer · AnimationTree · CamPivot(CameraRig) · ZoneSensor
  └─ Modules (Node)
       ├─ LocomotionModule     (basic tier — 유일)
       ├─ ParkourModule        (JumpModule 앞 — jump/crouch 키 우선권)
       ├─ JumpModule
       ├─ SwimModule · StanceModule · InteractionModule · CombatModule · EmoteModule
```

- `player_host`가 자식 순서로 `bind(host, ctx)` → `setup()` → 매 프레임
  `physics_pre(delta)` → `machine.physics_process(delta)` → `physics_post(delta)`,
  그리고 `reset()`을 구동한다.
- 모듈은 `setup()`에서 자기 `PlayerState`를 `ctx.machine.add(&"Name", …)`로 등록하고,
  필요하면 입력 seam(`ctx.input.add(self)`)과 leave-ground seam(`ctx.leave_ground.add(self)`)에
  자신을 등록한다.
- **자식 없음 = 능력 없음, 에러 0.** `PlayerStateMachine.transition_to`는 미등록 이름을
  `push_error` + 무시하고, `start()`도 같은 `has()` 가드를 갖는다.
- **트리 자식 순서 = 라이프사이클 훅 순서 = 입력/leave-ground 라우터 순서 = 우선순위.**
  `ParkourModule`이 `JumpModule` 위에 있어야 점프키가 턱 오르기로 먼저 해석된다.

### `basic` tier = `LocomotionModule` 하나

WASD 이동 + 카메라 + 진행방향 회전 + 중력/접지 + `move_and_slide` +
`blend_position` 쓰기 + **낮은 계단 걸어 오르기(step-up ≤ 0.65m)**. 그 외 전부 —
점프·파쿠르·수영·스탠스 전환·구역 상호작용·전투·감정표현 — 은 제거 가능한 모듈이다.

step-up이 basic에 남는 이유: `CharacterBody3D` + `ActionAnim`(코어)만 필요하고 다른
모듈과 결합이 없다. Godot `CharacterBody3D`에 내장 step 처리가 없는 것을 메우는
table-stakes("문턱·연석에 안 걸림")지 게임이 opt-out 하는 능력이 아니다. 무거운 ledge
작업(부채꼴 레이 mantle/vault/hang)이 `ParkourModule`이다. 경계: **step-up ≤ 0.65m =
basic, ledge/mantle/vault/hang = ParkourModule.**

### 중립 공유 레이어 — `class_name` 결합 차단

모듈끼리 `class_name`을 parse 타임에 참조하면 파일을 지웠을 때 씬 전체가 컴파일
실패한다(애드온에선 치명적). 그래서:

- **`PlayerBlackboard`** (`RefCounted`) — 모듈 간 공유 런타임 플래그(`airborne`,
  `air_time`, `ninja_air`, `jump_lock`, `in_water`, `on_trampoline`,
  `water_surface_y`, `external_vertical`, `applied_stance`, `move_walk`/`move_run`,
  `stance`, `crouching`, `speed_override`, `request_stance`). **필드당 writer 1개.**
  전 필드를 처음부터 선언하고, 모듈이 없으면 그 필드는 기본값에 머문다(예: `StanceModule`
  부재 → `applied_stance`는 `unarmed` 고정).
- **`PlayerConfig`** (const) — 여러 모듈이 참조하는 타이밍 상수만: `COYOTE_TIME`,
  `JUMP_LOCKOUT`, `WATER_GRAVITY`. 단일 모듈 상수(`jump_velocity`, `SWIM_*`,
  `CLIMB_*`/`HANG_*`, `turn_speed`, `STEP_*`)는 그 모듈/호스트에 남는다.
- **모듈 상태는 `class_name`이 없다.** `extends PlayerState`(공유 코어 `class_name`)이고
  소유 모듈이 경로로 `preload()` 한다. 상태 간 전이는 문자열만:
  `ctx.machine.transition_to(&"Name")` + `current_name` 확인.
- 공유 `ctx`는 `{machine, anim, input, leave_ground, bb, config}`만. `ledge`/`zone`/
  `combat`/`hang`은 소유 모듈이 자기 상태에 생성자 인자로만 넘긴다. ADR-008의
  `ctx.camera`(아무 상태도 안 읽음)는 삭제한다.
- `ZoneInteractor` → `host._set_stance()` 같은 cross-module 호출은 `bb.request_stance`
  메일박스로 대체한다(`StanceModule`이 다음 `physics_pre`에 소비, 1프레임 defer).

`tests/test_module_isolation.gd`가 `addons/motion_lab/{states,modules}/*.gd`를 grep 해
형제 모듈/상태의 `class_name` 참조를 매 커밋 차단한다.

### 입력 seam — `_free_input` 해체

`_free_input`/`_emote_input`은 사라진다. `PlayerInputRouter`(`ctx.input`)가 등록 핸들러를
자식 순서로 돌며, 핸들러가 소비를 반환하거나 `current_name`이 바뀌면 중단 — 모놀리식의
프레임당 "한 동작" early-return 사다리를 재현한다. 라우터는 `free_input()`이 `true`인
상태(`Locomotion`/`Airborne`/`Combo`) *안에서* 호출되므로 `Hang`/`Slide`/`Climb`/
`Interaction`은 자유 입력을 안 본다(기존과 동일). `_free_input`의 관심사들은 소스 순서를
지켜 `StanceModule`·`ParkourModule`·`InteractionModule`·`CombatModule`·`EmoteModule`의
`gather_input` 핸들러로 나뉜다.

### leave-ground seam

`LocomotionState`가 옛 `_try_leave_ground` 호출 지점에서 `LeaveGroundRouter`(`ctx.leave_ground`)를
한 번 호출한다. 핸들러는 자식 순서: `SwimModule`(물에서 점프 = 헤엄쳐 오르기, 뒤 차단) →
`ParkourModule`(턱 있으면 `Climb`/`Hang` 전이) → `JumpModule`(평 점프 / 걸어나감).
`JumpModule`은 `transition_to(&"Airborne")`를 부르지 않고 `bb.airborne`만 세운다 —
"플래그가 한 프레임 앞서고 전이가 뒤따른다"는 ADR-008 이전부터의 규약을 유지한다. 핸들러
0개(순수 basic) → 발판에서 걸어나가면 그냥 중력 낙하.

### 애드온 추출 (`res://addons/motion_lab/`)

`core/`(호스트·중립 레이어·`anim_set.gd`·`action_anim.gd`·`camera_rig.gd`·
`state_machine.gd`·`player_state.gd`) + `modules/` + `states/` + 벤더링한 `.glb` 3개
(`mannequin`/`quaternius`/`m2m`, CC0, `res://assets/**`의 자족적 사본) + provenance
`README.md` + 헤드리스 스모크. 배포 씬 2개: `player_basic.tscn`(LocomotionModule만) /
`player_full.tscn`(basic 상속 + 8모듈). 이 저장소의 `scenes/player/player.tscn`은
`player_full.tscn`의 **상속 씬**이 되어(노드 이름 동일) 검증 세트장·기존 테스트가
무수정으로 애드온을 dogfood 한다.

`ClipProbe.controller_src()`(커버리지 blob)는 `res://scenes/player`에 더해
`res://addons/motion_lab`를 스캔한다 —
[ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) 한 줄 개정.

### 단계별 배포 (strangler)

- **Stage A** — 중립 레이어 + 모듈 시스템 + `LocomotionModule` + `player_basic.tscn` +
  basic 스모크 + 벤더 `.glb` + 플러그인/README. **그 자체로 출하 가능한 마일스톤**:
  basic만 활성화된 채로 새 Godot 프로젝트에 애드온을 넣고 export 할 수 있다.
- **Stage B–G** — `JumpModule` → `ParkourModule` → `InteractionModule` →
  `CombatModule` → `StanceModule` → `SwimModule`/`EmoteModule`. 각 스테이지가 능력
  하나를 추가하고 독립적으로 활성화·검증된다.
- 기존 모놀리식 `player.gd` + 7상태 + 컴포넌트는 Stage A–F 동안 **바이트 그대로** 두고,
  능력별로 애드온에 새로 포팅한다. `test_playground.gd`(full 골든패스)가 완전히
  모듈 기반 세트장에서 그대로 통과하고 `clip_metrics.json` golden diff 0 임을 확인한
  뒤(G6)에만 모놀리식을 `git rm` 한다.

### 범위 밖 (이번에 건드리지 않음)

- `AnimSet.build`가 만드는 `AnimationTree` 노드·연결, `AnimSet.STANCES` 테이블
  ([ADR-001](motion-lab-adr-001-single-oneshot-action-node) 불변).
- `tests/golden/clip_metrics.json` 측정값 — 어떤 task에서든 diff 0. golden 재생성 없음.
- 게임플레이/파라미터 값 변경(이동·전투·점프 수치).
- 훈련장 씬 구조([ADR-009](motion-lab-adr-009-training-ground-scene-split)),
  `ZoneManifest` 구조([ADR-006](motion-lab-adr-006-data-driven-zone-manifest)),
  클립 인스펙터.

## 근거

- **재사용성이 존재 이유** — 다운스트림이 basic만 가져가거나 필요한 모듈만 자식 노드로
  얹을 수 있어야 "재사용 가능한 기반"이 실질이 된다. 지금 구조는 all-or-nothing이다.
- **자식 노드 = Godot 관용** — ability를 자식 노드로 조립하는 건 Godot 개발자에게 가장
  익숙한 패턴이다. 인스펙터에서 눈으로 보이고, 캐릭터별 변형은 씬만 다르게 하면 되고,
  트리 순서가 곧 우선순위라 파일명 접두 같은 해킹이 필요 없다.
- **`class_name` 결합 차단이 opt-in의 전제** — 파일을 지웠을 때 컴파일이 깨지지 않아야
  "노드 빼면 능력 없음"이 성립한다. blackboard + config + no-`class_name` 상태 + 문자열
  전이가 그걸 구조적으로 보장하고 `test_module_isolation.gd`가 회귀를 막는다.
- **strangler로 회귀 위험 격리** — `test_playground.gd`는 7상태를 다 밟으며 내부 필드
  ~8개에 결합한다. 살아 있는 컨트롤러를 in-place로 뜯으면 모든 준비 task가 7상태 + 그
  테스트를 동시에 green 유지해야 한다. 모놀리식을 그대로 두고 옆에 새로 세우면 각
  스테이지가 "모듈 추가 + 그 스테이지 테스트"로 좁혀지고 단계별 롤백이 가능하다.
- **Stage A 독립 출하** — basic이 스스로 서고 export 되는 것을 먼저 확정하면, 이후
  모듈은 순수 가산이라 언제 멈춰도 그때까지가 쓸 수 있는 산출물이다.
- **`AnimationTree` 불변 계승** — ADR-001이 피한 "상태 노드 90개 나열"은 여전히 하지
  않는다. 트리는 OneShot 하나, 재생 클립은 계속 GDScript가 정한다. 달라지는 건 그
  GDScript가 한 덩어리 FSM이 아니라 켜고 끄는 모듈이라는 점뿐이다.

## 트레이드오프

- **파일 표면이 크게 는다** — 호스트 + 중립 레이어 5 + 모듈 8(+ 각 `.tscn`) + 상태 7 +
  격리/스모크/에셋 테스트 3. 게임플레이 가치가 아니라 재사용성·검증을 위한 확장이다(이
  프로젝트는 그게 존재 이유이므로 수용).
- **Stage A–F 동안 모놀리식과 모듈 세계가 공존** — `player.gd`의 기하 프리미티브
  (`_camera_dir`/`_face`/`_facing`/`_move`/`_try_step_up`/`_probe`, ~90줄)가
  `player_host.gd`에 중복 존재한다. 잘 테스트된 불변 코드이고 G8에서 모놀리식 삭제 시
  소멸하지만, 그 구간 동안 두 벌을 함께 유지해야 한다.
- **`bb.in_water` writer가 `InteractionModule`** — `ZoneInteractor.scan`이 물/발판
  플래그를 쓰므로 `InteractionModule`을 빼면 `SwimModule`과 닌자 점프도 죽는다. 의도된
  opt-in 결합으로 문서화하고, 향후 물 감지를 마이크로 모듈로 떼는 것은 별건으로 둔다.
- **G6 상속 씬 스왑 취약성** — `scenes/player/player.tscn`을 애드온 씬 상속으로 바꿀 때
  6개 소비 씬 + `unique_id`가 걸린다. 애드온 씬이 동일 노드 이름을 쓰고, 스왑 게이트가
  `test_playground` + `test_stage` + `test_training_grounds` 전부 green이라 깨지면 즉시
  드러난다. 실패 시 씬별로 나눠 스왑한다.
- **stringly-typed 전이** — 상태 이름 오타는 컴파일에 안 잡히고 `push_error` + 무시로
  런타임에만 드러난다(ADR-008에서 이미 수용한 트레이드오프). 골든패스 테스트가 전 상태를
  최소 1회 밟아 잡는다.

## [ADR-008]·[ADR-001]·[ADR-007]과의 관계

- **[ADR-008](motion-lab-adr-008-player-state-machine)**: **이 ADR로 대체(Superseded)된다.**
  ADR-008의 핵심(이동모드 FSM + 재생 컴포넌트, "플래그 조합" 번복, 콤보만 상태로 승격)은
  계승한다 — 7상태와 컴포넌트는 모듈 *안에* 그대로 있다. 개정되는 것은 그것들이 항상 켜진
  한 덩어리에서 자식 노드 단위 opt-in 모듈로 바뀐다는 점, `_free_input`이 라우터로
  해체된다는 점, `player.gd` 호스트가 `addons/motion_lab/core/player_host.gd`로 옮겨
  ~150줄로 줄고 모놀리식은 은퇴한다는 점이다.
- **[ADR-001](motion-lab-adr-001-single-oneshot-action-node)**: **불변(Accepted 유지).**
  `AnimationTree`의 단일 OneShot 구조도, 재생 클립을 GDScript가 정한다는 원칙도 그대로다.
- **[ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe)**: **한 줄 개정.**
  `ClipProbe.controller_src()`의 스캔 루트에 `res://addons/motion_lab`를 추가한다(모듈
  스크립트의 클립 리터럴이 커버리지 blob에 들어오도록). `ClipProbe` 자체와 클립 인스펙터
  씬은 불변.
- [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) /
  [ADR-009](motion-lab-adr-009-training-ground-scene-split): 무영향.

## 번복 조건

- 모듈 간 blackboard 필드가 20개를 넘거나 "writer 1개" 규칙이 자주 깨지면, 공유 상태를
  모듈 소유 서브객체 + 명시적 pub/sub로 재설계한다.
- 이동 상태가 서로 계층을 필요로 하면(예: 공중에서 다시 대시·공격 상태 분기) 평면
  라우터 대신 계층적 상태(HSM) 또는 Godot `AnimationNodeStateMachine` 재도입을 검토한다
  (ADR-008에서 이미 명시한 escalation).
- 다운스트림이 모듈을 코드 밖에서(에디터 GUI로) 재조립·재정렬해야 하는 요구가 강해지면,
  자식 노드 배열 대신 리소스 기반 로드아웃 또는 `EditorPlugin` 커스텀 인스펙터를 얹는
  것을 재검토한다.
