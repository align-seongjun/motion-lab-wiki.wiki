# 환경 설정 가이드

> 최초 작성일: 2026-09-03

## 개발 환경
- **Blender**: 5.2.1 LTS. `blender/` 아래 `.blend` 원본을 편집. 예: `/Applications/Blender.app/Contents/MacOS/Blender`
- **Godot**: 4.7 (검증됨: 4.7.2.stable), GL Compatibility 렌더러, 순정 GDScript(애드온 없음). 예: `/Applications/Godot.app/Contents/MacOS/Godot`
- `blender/`·`godot-test/`는 각각 독립 git 저장소다([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)).

## 에셋 빌드(Blender → Godot)
`blender/`의 `.blend`를 `.glb`로 내보내 `godot-test/`에 직접 쓴다. 자동 동기화는 없고 스크립트 4개를 수동 실행한다([motion-lab-guide-asset-lifecycle](motion-lab-guide-asset-lifecycle), `blender/PIPELINE.md`). 출력은 두 층이다([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)) — **애드온이 싣는 것**(`addons/motion_lab/assets/`)과 **풀**(`assets/pool/`, 참고·정합성 비교용):

```
BLENDER=/Applications/Blender.app/Contents/MacOS/Blender
cd blender
$BLENDER -b --python scripts/build-bundle.py -- basic                  # → godot-test/addons/motion_lab/assets/basic.glb (7 클립, 애드온)
$BLENDER -b characters/mannequin.blend --python scripts/build-character.py  # → godot-test/addons/motion_lab/assets/mannequin.glb (메시)
$BLENDER -b --python scripts/build-quaternius.py                       # → godot-test/assets/pool/quaternius.glb (82 클립, 풀)
$BLENDER -b --python scripts/build-m2m.py                              # → godot-test/assets/pool/m2m.glb (7 클립, 풀)
```
클립을 손질하면 그 클립이 속한 **풀과 번들 둘 다** 재빌드하고(정합성 테스트가 둘을 비교한다), 이후 헤드리스 게이트로 회귀를 확인한다. 어떤 클립이 어느 번들에 들어가는지는 `blender/scripts/clips.py`의 `TIERS`가 단일 소스다.

## 헤드리스 검증 게이트
```
cd godot-test
bash tests/run.sh                 # --import + 테스트 6종 + 경고 게이트, 종료 코드 0 = 통과
GODOT=/path/to/Godot bash tests/run.sh   # Godot 경로 지정
```
- 통과: 마지막 줄 `run.sh: 전부 통과 (실패 0 / 경고 0)`, 종료 코드 0.
- 게이트 6종(ADR-011로 basic tier 전용으로 축소; `tests/run.sh`의 `TESTS` 배열이 정본):
  ```
  $GODOT --headless --path . --script tests/test_state_machine.gd      # FSM 전이 시맨틱
  $GODOT --headless --path . --script tests/test_basic_player.gd       # basic tier 조립·opt-out 스모크 + 옆·뒤 클립 반입
  $GODOT --headless --path . --script tests/test_module_isolation.gd   # 모듈/상태 class_name 결합 차단
  $GODOT --headless --path . --script tests/test_training_basic.gd     # training_basic.tscn 보행·경사·수직장애물 막힘 + 격리(모듈 없음)
  $GODOT --headless --path . --script tests/test_camera_rig.gd         # 카메라 리그 캡처 opt-out·시점 모드
  $GODOT --headless --path . --script tests/test_bundle_parity.gd      # basic.glb ↔ assets/pool 원본 본 트랙 수치 일치 + 애드온 용량 상한 (ADR-016)
  ```
- 반입 검증: `bash tests/verify_addon_import.sh` — 빈 프로젝트에 `addons/motion_lab/` 폴더만 복사해 걷기·2D 블렌드까지 확인(#96).
- 이전 검증 레이어의 테스트(`test_playground`/`test_stage`/`test_training_grounds`/`test_clips`/`test_clip_probe_smoke`/`test_clip_inspector`)와 `tests/golden/clip_metrics.json`은 `tests/_legacy/`로 아카이브됐다([ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)). 게이트에서 제외이며 유지보수 대상이 아니다.
- 리그·애니메이션·구역을 바꾼 뒤에는 반드시 재실행한다([motion-lab-req-validation](motion-lab-req-validation)).
- **주의**: Godot 에디터를 열어둔 채 `run.sh`/`--import`를 돌리면 락 경합으로 멈출 수 있다 — 게이트용으로는 에디터를 닫는다. `class_name`을 새로 추가한 직후엔 `--import` 1회가 필요하다.

## Godot 에디터에서 직접 확인
```
cd godot-test
/Applications/Godot.app/Contents/MacOS/Godot --path . --editor
```
- **`scenes/training_basic.tscn`**(`main_scene`, F5): basic tier("휠체어 모델", [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)) 검증 씬. 60×60 평지 + x=0 계단·x=-8 벽 = "basic이 못 넘는 것"(앞에서 막힘), x=8 경사 ~20° = "basic이 하는 것". WASD 이동·3인칭 카메라·중력·경사 오르내림·수직 장애물 막힘 확인. 모듈은 basic 뿐, 루트 스크립트 없음. I/O 시점·정면 토글([ADR-015](motion-lab-adr-015-dual-pov-facing-policy))은 공용 `scenes/hud/training_pov_toggles.tscn` 이 4개 씬 전부에 붙는다(#139) — HUD 처럼 인스턴스 노드, 애드온 계약 밖.
- **`scenes/training_interaction.tscn`**: `InteractionModule` 검증 씬([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical), basic + Interaction 만 — #135 로 basic 씬에서 분리, #137 로 오브젝트) — 평지 + 레버 A/B(`scenes/props/lever.tscn`, 파란 원 = `Area3D` 범위) + 문 A/B(`props/door.tscn`). **씬 로컬 게임 레이어 예시**(ADR-017 결정 2): 모듈은 `interact_action = ""` 로 키를 안 읽고, 씬이 범위 안 레버가 있을 때만 `interact()` → `interacted` 뒤 `use_delay`(0.6 s) 에 그 레버 `use()` → 문이 올라감. 범위 밖 E 는 무시. 공용 HUD 에 `대상`·`상호작용` 행.
- **`scenes/training_step_up.tscn`**: `StepUpModule` 검증 씬([ADR-018](motion-lab-adr-018-step-up-module-vertical-only)) — x=-8 연석 0.15→0.3·x=0 계단 0.5×3(파랑, 넘음) / x=8 턱 0.7·x=16 벽 1.2(빨강, 막힘). basic 씬은 불변.
- **`scenes/training_jump.tscn`**: `JumpModule` 검증 씬([ADR-019](motion-lab-adr-019-jump-module-airborne-state), basic + Jump 만) — x=-8 경사로→덱 1.0→낙하(코요테, 마네킹 노란 오버레이) · x=0 단 0.8(점프로 오름) · x=8 단 1.5(막힘) · x=16 경사로→덱→간격 1.5 m→덱(Shift 달리기 점프). 장애물 위 `Label3D` 라벨 + 공용 HUD(`scenes/hud/training_hud.tscn` — 조작·모듈·시점·상태·범례).
- **이전 세트장** — `scenes/_legacy/playground.tscn`(통합 순회), `scenes/_legacy/training/hub.tscn`(훈련장 허브 5종), `scenes/_legacy/inspector/clip_inspector.tscn`(클립 육안 검증)은 [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 아카이브. 능력 모듈 on-demand 포팅 시 참조([motion-lab-arch-training-grounds](motion-lab-arch-training-grounds) · [motion-lab-arch-clip-inspector](motion-lab-arch-clip-inspector)).

## 플레이어 코드 레이아웃

[ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 활성 트리에는 **`res://addons/motion_lab/` 애드온만** 남는다. 모놀리식 컨트롤러는 `scenes/_legacy/player/`로 아카이브됐고([ADR-010](motion-lab-adr-010-opt-in-capability-modules) 롤아웃 전략 대체), 능력 모듈(jump/parkour/interaction/combat/stance/swim/emote)은 다운스트림 수요 확정 시 그 소스에서 on-demand 포팅한다.

### `scenes/_legacy/player/` — 모놀리식 (아카이브, 포팅 소스)

```
scenes/_legacy/player/        ← 동결. scenes/_legacy/README.md 참조
  player.gd            호스트 — _physics_process가 tick → zone.scan → machine.physics_process
  ledge_sensor.gd      LedgeSensor    — find_ledge() + CLIMB_*/HANG_* 상수
  zone_interactor.gd   ZoneInteractor — scan/prompt_text/interact/drag_carried/spawn_thrown
  combat.gd            Combat         — 스탠스별 공격·조준·strike
  states/
    locomotion_state.gd  지상 자유 이동·입력 라우팅·감정표현(_emote_input)
    airborne_state.gd    점프·낙하·착지·코요테 타임
    climb_state.gd       mantle/vault 궤적 보간
    hang_state.gd        턱 매달림 유지
    slide_state.gd       슬라이드 시작·유지·종료
    interaction_state.gd 스티키 상호작용(sit/drive/push/chop/rail) — INTERACTIONS config
    combo_state.gd       검·맨손 콤보 스텝 순환
```

### `addons/motion_lab/` — opt-in 모듈 애드온 (`plugin.cfg`로 활성, 활성 트리의 유일 컨트롤러)

```
addons/motion_lab/
  plugin.cfg           플러그인 매니페스트 (project.godot [editor_plugins]로 활성)
  motion_lab.gd        @tool EditorPlugin — 거의 빔(에디터 확장 없음)
  README.md            활성화법 · 모듈 추가/제거 · 3 glb CC0 provenance 표
  core/                  ([ADR-012] #76 로 basic 실사용분까지 축소)
    player_host.gd       CharacterBody3D 호스트 — 노드 refs·FSM 조립·수평 이동 프리미티브(휠체어: step-up 없음)
    player_module.gd     PlayerModule    — 능력 모듈 라이프사이클 베이스
    player_blackboard.gd PlayerBlackboard — 공유 런타임 값(basic = applied_stance/move_walk/move_run 3필드)
    state_machine.gd / player_state.gd   — 이동모드 FSM + 상태 베이스
    anim_set.gd          Loco_unarmed BlendSpace → output 트리 조립 + STANCES(unarmed)
    camera_rig.gd        CamPivot 3인칭 카메라
  modules/
    locomotion_module.gd  LocomotionModule — basic tier 유일 능력
    interaction_module.gd InteractionModule — opt-in, E → 단발 클립 + 이동 잠금 (ADR-017)
    step_up_module.gd     StepUpModule — opt-in, 계단·연석 수직 성분만 주입, 상태 없음 (ADR-018)
    jump_module.gd        JumpModule — opt-in, Space 이륙/걸어나감/착지 훅, Airborne 등록, jump.glb (ADR-019)
  states/
    locomotion_state.gd   basic LocomotionState (class_name 없음)
    airborne_state.gd     Airborne — 공중 물리(중력·가속 조향·blend), 전이는 JumpModule 몫 (ADR-019)
  scenes/
    player_basic.tscn     Player(player_host) + Modules/LocomotionModule
  assets/
    mannequin.glb / basic.glb   blender 빌드 산출물 (풀 quaternius.glb·m2m.glb 는 애드온 밖 res://assets/pool/)
    LICENSE-quaternius.txt / LICENSE-mesh2motion.txt
```

능력 모듈은 [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 on-demand 포팅 — 다운스트림이 jump/parkour/… 을 요구할 때 `scenes/_legacy/player/` + git 이력을 참조해 `modules/`·`states/`에 새로 작성하고, 그 모듈이 쓰는 config 상수·seam 라우터(옛 `player_input_router.gd`/`leave_ground_router.gd`)·`ActionAnim`·blackboard 필드·트리 노드도 같이 되살린다([ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) #76). `class_name` 결합 차단 규약은 [ADR-010](motion-lab-adr-010-opt-in-capability-modules).

`class_name`을 새로 추가/이동한 뒤에는 `--import` 1회가 필요하다(위 게이트 주의 참고).

---

## 프로젝트 셋업 상태

> 마지막 점검: 2026-09-12 19:52 — `project-setup-check` 스킬(`scripts/project-setup-check.sh --md`). ❗ = 체크리스트 위반, ❓ = 사용자 결정/웹 확인 — 결정은 그 줄에 적고 체크한다.

### 대상
- [x] 프로젝트: ~/01-projects/02-motion-lab
- [x] 레포 3개: blender godot-test motion-lab-wiki 
- [x] 위키: motion-lab-wiki.wiki
- [x] CLAUDE.md: ~/01-projects/02-motion-lab/CLAUDE.md
- [x] owner: align-seongjun  Projects: 4  원격 검사: on

### 1. 위키
- [x] TODO 잔존 없음
- [x] 캐리어 repo align-seongjun/motion-lab-wiki README 있음

### 2. 코드 저장소
- [x] blender: PRIVATE, 기본 브랜치 main
- [x] godot-test: PRIVATE, 기본 브랜치 main
- [x] motion-lab-wiki: PUBLIC, 기본 브랜치 main
- [x] CLAUDE.md 가 컨테이너에 있음 — 어느 레포에도 안 들어가므로 gitignore 규칙 해당 없음
- [x] CLAUDE.md 섹션 0 있음
- [x] 섹션 0 경로 7개 전부 실재

### 3. 마일스톤
- [x] blender: 마일스톤 5개
- [x] ❓ blender #5 제목이 위키 어디에도 없음(계획 문서와 문구 불일치?): Phase 10 M3 — 지상 이동 확장 I: 크라우치 — **결정:** 계획 문서는 `M3-I — 크라우치` 로 세분 — 마일스톤은 blender PR #16 머지 후 닫히므로 그대로 둠
- [x] godot-test: 마일스톤 16개
- [x] motion-lab-wiki: 마일스톤 없음

### 4. Projects 보드
- [x] 보드 'motion-lab' — 아이템 156개
- [x] Status 옵션 4단계 OK
- [x] Workflow 'Item added to project' = True OK
- [x] Workflow 'Item closed' = True OK
- [x] Workflow 'Pull request merged' = True OK
- [x] Workflow 'Pull request linked to issue' = True OK
- [x] Workflow 'Auto-add to project' = True OK
- [ ] ❗ Workflow 'Auto-close issue' = True (기대 False)
- [ ] ❓ 기대 목록 밖 Workflow 가 켜져 있음: 'Auto-add sub-issues to project' — 방침과 맞는지 확인(예: sub-issues 자동 추가는 보통 끈다) — **결정:** 
- [x] ❓ 'Pull request linked to issue' 의 target 이 In Review 인지는 API 로 못 읽음 — 웹 .../projects/4/workflows 에서 확인 — **결정:** 2026-09-12 PR #152 링크 시 #144~#151 이 In Review 로 자동 전환된 것을 확인 — target = In Review 맞음

### 5. VSCode 워크스페이스
- [x] folders 6개 — 첫 두 항목 OK
- [x] ~/Desktop/workspaces/motion-lab.code-workspace 링크 OK

### 6. 커밋 훅 연결
- [x] blender: 로컬 hooksPath 없음 — 글로벌 훅 적용
- [x] godot-test: 로컬 hooksPath 없음 — 글로벌 훅 적용
- [x] motion-lab-wiki: 로컬 hooksPath 없음 — 글로벌 훅 적용
- [x] CLAUDE.md 커밋 항목: 'type: 설명 (refs #N)' + commit-message 스킬 명시 OK

- 규칙 드리프트(워크플로우 단계 수 · patch-notes/qa)는 `drift-check.sh <프로젝트>` 로 따로 본다
