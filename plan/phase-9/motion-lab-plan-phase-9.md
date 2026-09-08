# Phase 9 — 플레이어 컨트롤러를 opt-in 능력 모듈로 분해 + `motion_lab` 애드온 추출

> 최초 작성일: 2026-09-08
> 근거: [ADR-010](motion-lab-adr-010-opt-in-capability-modules) (ADR-008 대체) ·
> [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive) (ADR-010 롤아웃 전략 대체)

## 방향 전환 — ADR-011 (2026-09-08)

Stage A 머지 후([PR #62](https://github.com/align-seongjun/motion-lab-godot/pull/62),
godot `main@5a3bca6`) 롤아웃 전략을 바꿨다. **ADR-010의 모듈 시스템·중립 레이어·basic
tier·애드온 추출은 유효**하되, 아래는 **폐기**된다:

- Stage B–G 통합/순차 포팅 (`JumpModule`~`EmoteModule` 8모듈) → 다운스트림 수요 확정 시
  `_legacy/` 소스에서 개별 포팅하는 **on-demand 후속**으로 재정의
- `player_full.tscn`, G6 상속 씬 스왑, G8 모놀리식 `git rm` 게이트, 스테이지별 마일스톤
- strangler 전제("모놀리식·검증 레이어를 바이트 그대로 유지") — 대신 **지금 통째로
  `scenes/_legacy/`로 아카이브**

**현재 유효한 작업은 아래 "Stage L"뿐이다.** Stage A는 완료 기록으로 남기고, Stage B–G
절은 on-demand 포팅 시 참조할 소스 목록으로만 둔다.

## 목표

[Phase 7](motion-lab-plan-phase-7) / [ADR-008](motion-lab-adr-008-player-state-machine)로
정리된 이동모드 FSM 7상태 + 컴포넌트 5개를, **`Player/Modules` 자식 노드 단위로 켜고 끄는
능력 모듈**로 재구성한다. 그 결과물을 `res://addons/motion_lab/` 애드온으로 추출해 다른
Godot 프로젝트가 `basic`(이동+카메라+회전)만 가져가거나 필요한 모듈만 자식 노드로 얹을 수
있게 한다. 이 저장소는 애드온을 자기 검증 세트장에 dogfood 한다.

사용자 체감 동작은 **변하지 않는다** — `test_playground.gd` full 골든패스가 최종적으로
모듈 기반 세트장에서 그대로 통과하고 `clip_metrics.json` golden diff 0 인 것이 완료 기준.

## 선행 관계

- [Phase 8](motion-lab-plan-phase-8) 머지 + 동작 다듬기 마일스톤 #5 마감 완료 전제
  (godot `main@4dd56e0`). `bash godot-test/tests/run.sh` 게이트 green이 기준선.
- **golden 재생성 없음** — `tests/golden/clip_metrics.json`은 어떤 task에서도 diff 0.
  벤더 `.glb`는 `res://assets/**`와 바이트 동일하므로 측정값이 바뀔 이유가 없다.
- `AnimSet.build`의 `AnimationTree` 구조와 `AnimSet.STANCES` 테이블 불변
  ([ADR-001](motion-lab-adr-001-single-oneshot-action-node)).
- 게임플레이/파라미터 값 변경 없음. 훈련장 씬·`ZoneManifest` 구조·클립 인스펙터 불변.

## 전략 — strangler, 단계별

> **[ADR-011]로 폐기.** 아래는 Stage A 시점의 원안이다. `_legacy/` 아카이브 이후의
> 유효 전략은 "Stage L" 절 참조.

기존 모놀리식 `scenes/player/player.gd` + `class_name` 상태 7개 + 컴포넌트와 그 테스트
(`playground.tscn`, `test_playground.gd` 등)를 **Stage A–F 내내 바이트 그대로** 둔다.
새 모듈 세계를 `addons/motion_lab/`에 별도로 세우고, 능력을 스테이지마다 하나씩 애드온에
포팅한다. `test_playground.gd`가 완전히 모듈 기반 세트장에서 그대로 통과하고 golden diff
0 임을 확인한 뒤(G6)에만 모놀리식을 `git rm` 한다.

**모듈 상태는 `class_name`이 없다** — `extends PlayerState` + 소유 모듈이 경로로
`preload()`. 상태 간 전이는 문자열(`ctx.machine.transition_to(&"Name")`)만. 이것이
"자식 노드 빼면 능력 없음, 컴파일 안 깨짐"의 구조적 전제다.

각 스테이지 = 독립 마일스톤. **Stage A가 그 자체로 출하 가능** — basic만 활성화된 채로
새 프로젝트에 애드온을 넣고 export 할 수 있다.

## 범위

**In**

- `addons/motion_lab/core/` — `player_host.gd`(호스트, ~150줄) + `player_module.gd`
  (모듈 베이스) + `player_blackboard.gd`(중립 런타임 플래그) + `player_config.gd`
  (cross-module const) + `player_input_router.gd` + `leave_ground_router.gd`, 그리고
  Phase 7 공유 코어 이동분(`anim_set.gd`·`action_anim.gd`·`camera_rig.gd`·
  `state_machine.gd`·`player_state.gd`)
- `addons/motion_lab/modules/` — `locomotion_module.gd`(basic) + `jump_module.gd` +
  `parkour_module.gd` + `swim_module.gd` + `stance_module.gd` +
  `interaction_module.gd` + `combat_module.gd` + `emote_module.gd` + 모듈-사설
  컴포넌트(`ledge_sensor.gd`/`zone_interactor.gd`/`combat.gd`) + 모듈당 `.tscn` 1개
- `addons/motion_lab/states/` — `locomotion`/`airborne`/`climb`/`hang`/`slide`/
  `interaction`/`combo`_state.gd (전부 `class_name` 없음)
- `addons/motion_lab/scenes/` — `player_basic.tscn`(LocomotionModule만) /
  `player_full.tscn`(basic 상속 + 8모듈)
- `addons/motion_lab/assets/` — `mannequin`/`quaternius`/`m2m` `.glb` 벤더링 사본
  + `LICENSE-*` 2개
- `addons/motion_lab/` — `plugin.cfg` + `motion_lab.gd` + provenance `README.md`
  + `tests/test_motion_lab_smoke.gd`
- `godot-test/tests/` 신규 — `test_basic_player.gd`(basic 스모크) +
  `test_module_isolation.gd`(cross-module `class_name` grep) +
  `test_motion_lab_assets.gd`(glb 바이트 동일성) + `test_motion_lab_full.gd`
  (모듈 세계 full 골든패스, B–G 성장) + `run.sh` 등록
- `PlayerStateMachine.start()`에 `has()` 가드 (behavior-neutral)
- `ClipProbe.controller_src()` 스캔 루트 → `["res://scenes/player", "res://addons/motion_lab"]`
- G6 — `scenes/player/player.tscn`을 `addons/motion_lab/scenes/player_full.tscn`
  상속 씬으로 스왑
- G8 — 모놀리식 `scenes/player/{player,states/*,ledge_sensor,zone_interactor,combat}.gd`
  `git rm`
- 위키 개정 — ADR-010, `arch-character-state-machine`(전면), `arch-animation-tree`,
  `req-parkour-system`, `req-locomotion-system`, `motion-lab-architecture.md`,
  glossary, `setup`, `guidelines/asset-lifecycle`, 인덱스

**Out**

- `AnimSet.build` 트리 노드·연결, `AnimSet.STANCES` 테이블 ([ADR-001] 불변)
- `clip_metrics.json` 측정값 (golden 재생성 없음)
- 게임플레이/파라미터 값 (이동·전투·점프 수치)
- 훈련장 씬 구조 ([ADR-009]), `ZoneManifest` 구조 ([ADR-006]), 클립 인스펙터·`.glb`
  배선·전환 곡선 감(感)
- `test_playground.gd` 로직 (Stage F까지 무수정, G6 씬 스왑, G7 표면 rename만)

## 작업 항목

> task당 커밋 1개. 매 task: `run.sh` exit 0 + allowlist 밖 WARNING/ERROR 0 +
> `git -C godot-test diff --stat tests/golden/clip_metrics.json` 빈 출력 +
> `git diff --stat`이 계획 범위 내.
>
> Stage A = 마일스톤 하나(독립 출하). Stage B–G도 각각 마일스톤. GitHub Issues가
> task 단위 진행의 정본이고, 이 문서는 동결 스펙이다(체크박스 없음).

### Stage A — basic tier + 모듈 시스템 + basic 전용 export

완료 상태: `addons/motion_lab/` + `player_basic.tscn`을 새 Godot 프로젝트에 복사 →
플러그인 활성화 → 씬 인스턴스 → WASD 이동 + 3인칭 카메라 + 진행방향 회전 + 중력/접지 +
`move_and_slide` + `blend_position` + step-up. 그 외 전부 비활성. 모놀리식 +
`playground.tscn` + `test_playground.gd` + 훈련장 씬 무수정.

- **A1** — 위키(main 직접, 구현 전). ADR-010 작성, `adr-index`/ADR-008 헤더 →
  `Superseded by ADR-010`, ADR-007 헤더 개정 주석, 이 문서 + `plan-index` +
  `plan/motion-lab-plan.md` + `plan/overview` 갱신.
- **A2** — 공유 코어 이동. `git mv scenes/player/{anim_set,action_anim,camera_rig,state_machine,player_state}.gd`
  (+`.uid`) → `addons/motion_lab/core/`. `class_name` 유지 → 모놀리식 무변경 해결.
  `scenes/player/player.tscn`의 `camera_rig.gd` `ext_resource` 경로 1곳 수정.
- **A3** — `PlayerStateMachine.start()` 가드. `if not _states.has(name): push_error(...); return`.
  Behavior-neutral. Stage A 유일한 공유 FSM 편집.
- **A4** — 중립 레이어 5파일 (`player_module.gd`, `player_blackboard.gd` 전 필드 +
  기본값, `player_config.gd` const, `player_input_router.gd`, `leave_ground_router.gd`).
  참조 없음 — 클린 컴파일.
- **A5** — `ClipProbe.controller_src()` 루트 목록화. blob은 커지기만 → 커버리지 회귀
  불가. 게이트: `test_clip_probe_smoke.gd` + `test_clip_inspector.gd`.
- **A6** — `player_host.gd`. `@onready` 5 + `turn_speed` export + 코어 객체 + 4줄
  `_physics_process` + 이동 프리미티브(`_camera_dir`/`_face`/`_facing`/`_move` —
  `bb.move_walk/run` 읽음) + step-up(`_try_step_up`/`_probe`/`STEP_*`) +
  `reset_state()` + forwarding 관측 프로퍼티. `player.gd`에서 복제(G8까지). ~150줄.
- **A7** — `LocomotionModule`(`class_name`) + basic `LocomotionState`(no `class_name`,
  입력·leave-ground seam은 존재하되 등록 핸들러 0개).
- **A8** — `player_basic.tscn`. `Player`(`player_host.gd`) + `scenes/player/player.tscn`과
  **동일 이름** 자식 노드 + `Modules/LocomotionModule`.
- **A9** — glb 3개 벤더링(+`.import`, `source_file` 재지정, `uid` 줄 제거) +
  `LICENSE-*` 2개 → `addons/motion_lab/assets/`. `res://assets/**` 사본 유지.
  `tests/test_motion_lab_assets.gd` 바이트 동일성 검사, `run.sh` 등록.
- **A10** — `tests/test_basic_player.gd`. 바닥 + 0.3m 계단만 있는 트리에 `player_basic.tscn`
  로드. 단언: 인스턴스화·에러 0 / `move_forward` → 포즈 변화 + 전진 /
  `parameters/Stance/transition_request == "unarmed"` + `*/blend_position` 1개 갱신 /
  `jump` 탭 → `_action == ""` + `not _airborne`(**opt-out 증명**) / `stance_*` 탭 →
  `_applied_stance` 여전히 `"unarmed"` / 계단 진입 → `y` 상승 + `is_on_floor()`.
  헤더: 85클립 커버리지 단언 안 함 명시. `run.sh` 등록.
- **A11** — `tests/test_module_isolation.gd`. `addons/motion_lab/{states,modules}/*.gd`
  grep, 형제 모듈/상태 `class_name` 참조 시 실패. 허용: `PlayerState`, `PlayerModule`,
  `PlayerConfig`, `PlayerBlackboard`, `PlayerStateMachine`, `ActionAnim`, `AnimSet`,
  `CameraRig`. `run.sh` 등록.
- **A12** — `plugin.cfg` + `motion_lab.gd`(`@tool EditorPlugin`, 거의 빔) +
  `README.md`(provenance 표, `blender/vendor/mesh2motion/SOURCES.md` 체인 매핑) +
  `project.godot` 플러그인 활성화.
- **A13** — 위키 Stage A 마감. `arch-character-state-machine`에 "opt-in module layer
  (ADR-010)" 절, `arch-animation-tree` 한 단락, glossary, `guidelines/asset-lifecycle`
  glb 재동기화 주석, `setup` 파일 목록, `progress.md`, 인덱스.

## Stage L — 이전 검증 레이어 `_legacy/` 아카이브 + basic 훈련장 정착 (ADR-011)

> **현재 유효한 유일 작업 묶음.** task당 커밋 1개, `refs #N`. 매 task: `run.sh` exit 0
> + allowlist 밖 WARNING/ERROR 0. GitHub Issues가 진행 정본, 이 절은 동결 스펙.
> 마일스톤: `Phase 9 — basic 씬 정착 + 레거시 아카이브`.

- **L1** — 위키(master 직접, 구현 전). ADR-011 작성, `adr-index`(006/007/009 →
  Dormant, 010 롤아웃 대체 주석, 011 행), 이 문서 방향 전환 절, `progress.md`.
- **L2** — `git mv`로 `scenes/_legacy/` 아카이브:
  `scenes/player/` → `scenes/_legacy/player/` ·
  `scenes/playground.tscn` → `scenes/_legacy/playground.tscn` ·
  `scenes/stage/` → `scenes/_legacy/stage/` ·
  `scenes/inspector/` → `scenes/_legacy/inspector/` ·
  `scenes/training/` → `scenes/_legacy/training/` ·
  `scenes/ui/` → `scenes/_legacy/ui/` ·
  `tests/{test_playground,test_stage,test_training_grounds,test_clips,test_clip_probe_smoke,test_clip_inspector}.gd`
  (+`.uid`) → `tests/_legacy/` ·
  `tests/golden/clip_metrics.json` → `tests/_legacy/golden/`.
  `.tscn`/`.gd` 내부 상대 참조를 이동에 맞춰 한 번 정리(`_legacy/` 안에서 일관되게).
- **L3** — `scenes/_legacy/README.md`. 표: 파일 그룹 → 원래 위치 → Phase/ADR → 용도
  ("B–G 포팅 시 소스"). "컴파일 정합성 미보장, 게이트/​export 격리" 명시.
- **L4** — `run.sh` `TESTS` 배열을 4개로 축소(`test_motion_lab_assets` ·
  `test_basic_player` · `test_module_isolation` · `test_training_basic`). `--import`
  단계가 `_legacy/` 파싱 에러로 실패하지 않는지 확인(실패 시 ADR-011 번복 조건대로
  제외 설정 또는 확장자 변경).
- **L5** — `scenes/training_basic.tscn` 신설. `WorldEnvironment` + `DirectionalLight3D`
  + 평지 `StaticBody3D` + 계단 3단(각 ≤ 0.65m) + 경사(~20°) + step-up 거부용 벽
  (~1.2m) + `addons/motion_lab/scenes/player_basic.tscn` 인스턴스. `project.godot`
  `run/main_scene` → 이 씬.
- **L6** — `tests/test_training_basic.gd` 신설 + `run.sh` 등록. 단언: 씬 인스턴스화 +
  에러 0 / `move_forward` 몇 틱 → 위치 전진 + 포즈 변화 / `*/blend_position` ≥ 1개 갱신 /
  계단 진입 → `y` 상승 + `is_on_floor()` 유지 / 벽 진입 → `y` 불변(step-up 거부).
- **L7** — 애드온 doc 주석의 `scenes/player/` 경로 → `scenes/_legacy/player/`로 갱신
  (`core/player_host.gd`·`core/player_config.gd`·`states/locomotion_state.gd`, 동작 무관).
- **L8** — 위키 마감. `arch-character-state-machine`에 ADR-011 절(검증 레이어 교체,
  B–G Dormant), `motion-lab-architecture.md` 스냅샷, `setup` 파일 목록/실행 씬,
  glossary(`_legacy/`, `training_basic`), 인덱스, `progress.md` Phase 9 행 확인 대기.

> **[ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) (Stage L 머지 후):**
> step-up 을 basic 에서 제거("휠체어 모델"). L5 계단은 "basic 이 못 넘는 것" 시연으로
> 남고, L6 의 "계단 → y 상승" 단언은 "계단·벽 앞에서 막힘(y 불변)" + "경사는 올라감"
> 으로 교체됐다. `player_host` 의 `_try_step_up`/`_probe`/`_step_visual`/`STEP_*` 제거.

### 완료 기준 — Stage L

1. `bash godot-test/tests/run.sh` exit 0, allowlist 밖 WARNING/ERROR 0 (`TESTS` 4종).
2. `godot --headless --path godot-test $scene` 또는 에디터로 `training_basic.tscn` 실행 →
   WASD 이동 · 3인칭 카메라 추적 · 진행방향 회전 · 중력 착지 · ~20° 경사 오르내림 ·
   계단·벽 앞에서 막힘(ADR-012). `jump`/`stance_*`/`attack` 무반응.
3. `git -C godot-test grep -l "res://scenes/player\b" -- ':!scenes/_legacy' ':!tests/_legacy'`
   빈 출력(활성 트리에 모놀리식 참조 없음).
4. 새 빈 Godot 4.7 프로젝트에 `addons/motion_lab/` 복사 → 플러그인 활성화 →
   `player_basic.tscn` 인스턴스 → 위 2번 동작 재확인(애드온 자립성).

---

## (참조 전용) Stage B–G 원본 소스 목록 — ADR-011로 폐기, on-demand 포팅 시 참조

### Stage B — JumpModule

- B1 `states/airborne_state.gd`(no `class_name`) — 포팅, 상수 → `PlayerConfig`.
- B2 `modules/jump_module.gd` — `JUMP_VELOCITY`/`NINJA_JUMP_VELOCITY` const,
  `setup()`가 `&"Airborne"` 등록, `physics_pre`가 `bb.jump_lock` 감쇠.
- B3 `JumpModule.try_leave_ground` — 평 점프 + 코요테 + 걸어나감, `bb.airborne` 세팅,
  FINISH, `transition_to` 없음.
- B4 `AirborneState` 착지 프레임 Slide/Interaction 핸드오프.
- B5 `modules/jump_module.tscn` + `scenes/player_full.tscn`(`player_basic` 상속 + JumpModule).
- B6 `tests/test_motion_lab_full.gd` 신설 — 점프/착지/이동착지/코요테 (`test_playground` §5/§5b/§5c 미러). `run.sh` 등록.
- B7 위키 — `jump_module` glossary/arch, `req-*` "jump/airborne/coyote = 제거 가능".

### Stage C — ParkourModule

- C1 `modules/ledge_sensor.gd`(no `class_name`) — 포팅, `CLIMB_*`/`HANG_*` const 로컬.
- C2 `states/{climb,hang,slide}_state.gd`(no `class_name`) — 포팅, `PlayerConfig` 참조.
- C3 `modules/parkour_module.gd` — `Climb`/`Hang`/`Slide` 등록, `LedgeSensor` 생성,
  hang re-grab lock 소유 + `physics_pre` 감쇠.
- C4 `ParkourModule.try_leave_ground`(Jump보다 먼저) — ledge → `Climb` YIELD / `Hang` FINISH.
- C5 `ParkourModule.gather_input` — crouch+sprint+moving+floor → `Slide`; slide_settle 해제.
- C6 `modules/parkour_module.tscn`, `player_full.tscn`에서 `JumpModule` **앞에**.
- C7 `test_motion_lab_full.gd` 확장 — hang→mantle, 비스듬 1.2m ledge, slide 사이클.
- C8 위키 — `req-parkour-system`(제거 가능, marker-free, 부재 시 평 점프만; step-up ≠ parkour), glossary.

### Stage D — InteractionModule

- D1 `modules/zone_interactor.gd`(no `class_name`) — 포팅, `host._set_stance` → `bb.request_stance`.
- D2 `states/interaction_state.gd`(no `class_name`) — 포팅.
- D3 `modules/interaction_module.gd` — `ZoneInteractor` 빌드, `&"Interaction"` 등록,
  `physics_pre` → `zone.scan()` (`bb.in_water`/`on_trampoline`/`water_surface_y`),
  `physics_post` → `zone.drag_carried()` + `prompt_changed.emit`.
- D4 `InteractionModule.gather_input` — `interact`/`interact_alt`(구역, 소비) + `throw`.
  `InteractionState` push/drive `bb.speed_override`, `exit()`에서 clear.
- D5 `_zone` host 프로퍼티 → `interaction_module.zone`. `.tscn` + `player_full.tscn`.
- D6 `test_motion_lab_full.gd` 확장 — 전 구역 interact + 상자 밀기 + water/trampoline.
- D7 위키 — interaction zones 제거 가능; water/trampoline 센싱이 여기 딸림 →
  `SwimModule`·닌자 점프가 의존. glossary.

### Stage E — CombatModule

- E1 `modules/combat.gd`(no `class_name`) — 포팅, `bb.stance` 읽음.
- E2 `states/combo_state.gd`(no `class_name`) — 포팅.
- E3 `modules/combat_module.gd` — `Combat` 빌드, `&"Combo"` 등록, `physics_pre` → `combat.tick`.
- E4 `CombatModule.gather_input`(게이트 후) — attack 3종 + reload + `interact_alt`
  (InteractionModule 미소비 시) + `update_aim`.
- E5 `.tscn` + `player_full.tscn`.
- E6 `test_motion_lab_full.gd` 확장 — sword/unarmed/shield/pistol/zombie 콤보 + 더미 피격.
- E7 위키 — combat 제거 가능, `ComboState` glossary 경로, 콤보 승격 근거 ADR-010에 계승.

### Stage F — StanceModule

- F1 `modules/stance_module.gd` — `STANCE_KEYS`, `bb.stance`/`bb.crouching`,
  `set_stance()`, `physics_pre`가 applied 스탠스 계산 + tree 파라미터 + `stance_changed.emit`
  + `AnimSet.STANCES`에서 `bb` 시드 + `bb.request_stance` 소비.
- F2 `StanceModule.gather_input` — `STANCE_KEYS` 루프 + `crouch` 토글.
- F3 `StanceModule.reset()` → unarmed, crouching false.
- F4 `.tscn` + `player_full.tscn`(Parkour 뒤, Interaction 앞).
- F5 `test_motion_lab_full.gd` 확장 — 12스탠스 + crouch/swim 오버레이;
  `player.STANCE_KEYS` → 모듈 노드 참조.
- F6 위키 — `req-locomotion-system` FR-ML-030/031/032을 `StanceModule`/`SwimModule`
  조건부; basic = 고정 `unarmed`. glossary.

### Stage G — SwimModule + EmoteModule + 모놀리식 은퇴

- G1 `modules/swim_module.gd` — `SWIM_*` const, `physics_pre` 부력 (`bb.external_vertical`),
  `try_leave_ground`(순서 첫째) 헤엄쳐 오르기.
- G2 `modules/emote_module.gd` — `EMOTE_KEYS` + `emote_down`/`emote_hit`/`roll` +
  held-emote release, 전부 `gather_input`.
- G3 `.tscn` 2개 + `player_full.tscn`.
- G4 ADR-010 + `arch-character-state-machine`에 step-up = basic 비준.
- G5 `test_motion_lab_full.gd`를 `test_playground.gd`와 단언 대 단언 동등까지 확장.
- G6 **Parity 스왑** — `scenes/player/player.tscn`을 `player_full.tscn` 상속 씬으로
  (노드 이름 동일 → 소비 씬·테스트 무수정). `test_playground.gd` green + golden diff 0
  = 스왑 게이트.
- G7 `test_playground.gd`만 기계적 rename (`LocomotionState.SWIM_SUBMERGE` → 모듈 const,
  `player.STANCE_KEYS` → 모듈 노드, 수동 필드 poke → `reset_state()`).
  `test_motion_lab_full.gd` 고유 단언 흡수 후 삭제(또는 애드온 회귀로 유지).
- G8 **모놀리식 삭제** — `git rm scenes/player/{player,states/*,ledge_sensor,zone_interactor,combat}.gd`.
  `controller_src()` 루트에서 `res://scenes/player` 제거.
- G9 위키 마감 — `arch-character-state-machine` 전면 재작성, ADR-008 완전 Superseded,
  `motion-lab-architecture.md` 스냅샷, 전 인덱스, `setup`.

## 완료 기준 (Stage A 이력 + 폐기된 B–G)

> Stage A 게이트는 실제로 충족돼 머지됐다(이력). Stage B–F/G 게이트는 [ADR-011]로
> 폐기 — 현재 유효 게이트는 "완료 기준 — Stage L" 참조.

### Stage A (basic 출하 게이트)

1. `run.sh` green (신규 `test_basic_player.gd`·`test_module_isolation.gd`·
   `test_motion_lab_assets.gd` 포함).
2. 새 빈 Godot 4.7 프로젝트에 `addons/motion_lab/` 복사 → 플러그인 활성화 →
   `player_basic.tscn`을 바닥 있는 씬에 인스턴스 → 실행: WASD 이동·3인칭 카메라·
   진행방향 회전·중력 착지·낮은 계단 걸어오름. `jump`/`stance_*`/`attack` 무반응.
3. export 프리셋에 `res://addons/motion_lab/**`만 포함해 헤드리스 export → 산출
   바이너리 실행, 위 동작 재확인.
4. 모놀리식 `test_playground.gd` 여전히 green (Stage A가 기존 컨트롤러 무변경).

### Stage B–F 각

`run.sh` green + `test_motion_lab_full.gd`가 그 스테이지 능력을 `player_full.tscn`에서
밟음 + `player_basic.tscn`은 그 능력이 여전히 무동작 + golden diff 0.

### Stage G (모놀리식 은퇴 게이트)

`scenes/player/player.tscn`이 `player_full.tscn` 상속으로 스왑된 뒤 `test_playground.gd`
+ `test_stage.gd` + `test_training_grounds.gd` 전부 green + golden diff 0; 모놀리식
파일 삭제 후 `run.sh` green; `hub.tscn` 수동 실행으로 허브→각 훈련장 순회 육안 확인.

## 리스크

- **strangler 중복 드리프트** (기하 프리미티브가 `player.gd`·`player_host.gd` 양쪽,
  A–F) — 불변 테스트된 코드, G8에 명시적 종료, 양쪽 테스트 green이 divergence 포착.
- **`_free_input` early-return 충실도** (12 관심사) — `PlayerInputRouter`가 핸들러
  소비/`current_name` 변화에 중단, 소스 순서 그대로 포팅, D/E/G가 마지막에 착지.
- **전이 타이밍 규약** ("플래그 먼저, 전이 한 프레임 뒤") — `JumpModule`이 `bb.airborne`
  세팅 + FINISH, `transition_to(&"Airborne")` 없음.
- **`bb.in_water` writer = `InteractionModule`** — 빼면 수영·닌자 점프도 죽음. 의도된
  opt-in 결합으로 ADR-010/`req-*`에 명시.
- **G6 상속 씬 스왑** — 애드온 씬 동일 노드 이름, 게이트가 3개 테스트 green, 실패 시
  씬별 스왑.
- **`class_name` 충돌** (모듈 `LocomotionState` vs 모놀리식) — 모듈 상태 `class_name`
  없음, `test_module_isolation.gd`가 매 스테이지 강제.
- **golden 재생성 유혹** — task마다 diff 0 게이트, 벤더 glb 바이트 동일(A9).
