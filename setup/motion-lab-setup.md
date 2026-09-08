# 환경 설정 가이드

> 최초 작성일: 2026-09-03

## 개발 환경
- **Blender**: 5.2.1 LTS. `blender/` 아래 `.blend` 원본을 편집. 예: `/Applications/Blender.app/Contents/MacOS/Blender`
- **Godot**: 4.7 (검증됨: 4.7.2.stable), GL Compatibility 렌더러, 순정 GDScript(애드온 없음). 예: `/Applications/Godot.app/Contents/MacOS/Godot`
- `blender/`·`godot-test/`는 각각 독립 git 저장소다([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)).

## 에셋 빌드(Blender → Godot)
`blender/`의 `.blend`를 `.glb`로 내보내 `godot-test/assets/`에 반영한다. 자동 동기화는 없고 스크립트 3개를 수동 실행한다([motion-lab-guide-asset-lifecycle](motion-lab-guide-asset-lifecycle), `blender/PIPELINE.md`):

```
BLENDER=/Applications/Blender.app/Contents/MacOS/Blender
cd blender
$BLENDER -b --python scripts/build-quaternius.py                       # → godot-test/assets/animations/quaternius.glb (82 클립)
$BLENDER -b --python scripts/build-m2m.py                              # → godot-test/assets/animations/m2m.glb (4 클립)
$BLENDER -b characters/mannequin.blend --python scripts/build-character.py  # → godot-test/assets/characters/mannequin.glb
```
클립을 추가/수정하면 해당 `.glb`만 재빌드하고, 이후 헤드리스 게이트로 회귀를 확인한다.

## 헤드리스 검증 게이트
```
cd godot-test
bash tests/run.sh                 # --import + 테스트 9종 + 경고 게이트, 종료 코드 0 = 통과
GODOT=/path/to/Godot bash tests/run.sh   # Godot 경로 지정
```
- 통과: 마지막 줄 `run.sh: 전부 통과 (실패 0 / 경고 0)`, 종료 코드 0.
- 개별 실행:
  ```
  $GODOT --headless --path . --script tests/test_playground.gd        # 골든패스 순회
  $GODOT --headless --path . --script tests/test_clips.gd             # 클립 단위 (85 클립 재생·측정·golden 대조)
  $GODOT --headless --path . --script tests/test_stage.gd             # playground.tscn ↔ 매니페스트 정합
  $GODOT --headless --path . --script tests/test_training_grounds.gd  # 훈련장 6씬 부팅 + 존 파티션
  ```
- 클립 측정 golden 재생성: `$GODOT --headless --path . --script tests/test_clips.gd -- --update-golden`
- 리그·애니메이션·구역을 바꾼 뒤에는 반드시 재실행한다([motion-lab-req-validation](motion-lab-req-validation)).
- **주의**: Godot 에디터를 열어둔 채 `run.sh`/`--import`를 돌리면 락 경합으로 멈출 수 있다 — 게이트용으로는 에디터를 닫는다. `class_name`을 새로 추가한 직후엔 `--import` 1회가 필요하다.

## Godot 에디터에서 직접 확인
```
cd godot-test
/Applications/Godot.app/Contents/MacOS/Godot --path . --editor
```
- **`scenes/training/hub.tscn`**(`main_scene`, F5): 훈련장 허브 — 포털에 걸어 들어가면 그 훈련장으로, 어느 훈련장에서든 `H` 키로 허브 복귀. 동작 패밀리별 훈련장 5종(`locomotion`/`traversal`/`combat`/`props`/`poses`)을 격리해서 확인([motion-lab-arch-training-grounds](motion-lab-arch-training-grounds)).
- **`scenes/playground.tscn`**(F6): 통합 순회용 세트장 — hub → 이동 레인(경사·계단·물·밀기) → 파쿠르 코스 → 전투 아레나 → 상호작용 마을 → 상태 코너. 조작은 게임 내 `Tab` 도움말.
- **`scenes/inspector/clip_inspector.tscn`** (또는 게임 내에서 `F1`): 클립 육안 검증 — `[` `]` 이전/다음, `\` 정지, `,` `.` 스크럽, `-` `=` 속도, `F2` 축, `F3` 궤적, `F5` 루프. 86 클립을 하나씩 재생하며 터짐·프리즈·이음매·리드아웃 수치 확인([motion-lab-arch-clip-inspector](motion-lab-arch-clip-inspector)).

## 플레이어 코드 레이아웃

Phase 9([ADR-010](motion-lab-adr-010-opt-in-capability-modules))가 진행 중이라 **두 세계가 공존**한다: `scenes/player/` 모놀리식(불변, Stage G에서 은퇴)과 `res://addons/motion_lab/` opt-in 모듈 애드온. 공유 코어 5파일(`anim_set`/`camera_rig`/`action_anim`/`state_machine`/`player_state`)은 Stage A에서 애드온으로 이동했고, 모놀리식 `player.tscn`이 그 새 경로를 참조한다.

### `scenes/player/` — 모놀리식 (검증 세트장·`test_playground.gd`가 사용)

```
scenes/player/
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

### `addons/motion_lab/` — opt-in 모듈 애드온 (`plugin.cfg`로 활성)

```
addons/motion_lab/
  plugin.cfg           플러그인 매니페스트 (project.godot [editor_plugins]로 활성)
  motion_lab.gd        @tool EditorPlugin — 거의 빔(에디터 확장 없음)
  README.md            활성화법 · 모듈 추가/제거 · 3 glb CC0 provenance 표
  core/
    player_host.gd       CharacterBody3D 호스트 — 노드 refs·코어 조립·이동 프리미티브·step-up
    player_module.gd     PlayerModule    — 능력 모듈 라이프사이클 베이스
    player_blackboard.gd PlayerBlackboard — 모듈 간 공유 런타임 플래그(필드당 writer 1개)
    player_config.gd     PlayerConfig    — 여러 모듈이 참조하는 타이밍 상수만
    player_input_router.gd / leave_ground_router.gd  — _free_input·_try_leave_ground seam
    anim_set.gd / camera_rig.gd / action_anim.gd / state_machine.gd / player_state.gd  (A2 이동, 불변)
  modules/
    locomotion_module.gd  LocomotionModule — basic tier 유일 능력
  states/
    locomotion_state.gd   basic LocomotionState (class_name 없음)
  scenes/
    player_basic.tscn     Player(player_host) + Modules/LocomotionModule
  assets/
    mannequin.glb / quaternius.glb / m2m.glb   res://assets/** 의 바이트 동일 사본
    LICENSE-quaternius.txt / LICENSE-mesh2motion.txt
```

Stage B–G에서 `modules/`·`states/`에 `jump`/`parkour`/`interaction`/… 이 하나씩 추가되고 `scenes/player_full.tscn`이 생긴다.

`class_name`을 새로 추가/이동한 뒤에는 `--import` 1회가 필요하다(위 게이트 주의 참고).
