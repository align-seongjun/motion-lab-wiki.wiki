# Phase 11 — 1인칭/3인칭 양용 컨트롤러

> 최초 작성일: 2026-09-09
> 근거: [ADR-015](motion-lab-adr-015-dual-pov-facing-policy) (본 Phase 의 설계 결정) ·
> [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) (개정 대상) ·
> [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries) (m2m 라이브러리)

## 목표

`motion_lab` 애드온을 **1인칭 게임과 3인칭 게임 양쪽에 그대로 쓸 수 있게** 만든다.
[ADR-015]의 결정 4건을 구현한다: basic 이 흡수 · facing/camera 독립 파라미터 ·
BlendSpace2D · 옆뒤 walk 상한.

**3인칭 기존 동작은 무변경이어야 한다** — 2D 블렌드에서 `MOVEMENT` facing 은 전방
축에만 놓이므로 수학적으로 동일하다. 이걸 회귀 테스트로 고정하는 것이 이 Phase 의
안전장치다.

## 착수 순서 근거

[Phase 10 M1(수직 이동)](motion-lab-plan-phase-10)보다 **먼저** 한다. facing 과 이동
애니 트리는 수직 이동이 올라탈 기반이라, 순서를 뒤집으면 `climbup-1m` 통합과 오르기
중 facing 처리를 1D/turn-to-move 전제로 만들었다가 다시 손대게 된다. 마일스톤 10은
열린 채 대기한다.

## 현재 격차 (구현 전 확인된 사실)

| 항목 | 현재 | 필요 |
|---|---|---|
| 카메라 상대 입력 | `player_host._camera_dir()` 이미 있음 | 변경 없음 |
| 스트레이프 이동 물리 | `_move()` 가 이미 wish 에 속력 대입 | 변경 없음 |
| 몸 정면 | `_face(wish)` 고정 (turn-to-move) | facing policy 분기 |
| 이동 애니 | `AnimationNodeBlendSpace1D`(속력 1축) | `BlendSpace2D`(우/전 2축) |
| strafe/후진 클립 | **없음** (quaternius 82개 전부 전진) | 벤더 m2m 3개 빌드 추가 |
| 카메라 시점 | `SpringArm3D.spring_length = 4.5` 고정 | FP/TP 모드 스왑 |

## 의존성 · 초기화 순서

기존 순서는 그대로다. 이 Phase 가 끼어드는 지점만 표시한다.

```
player_host._ready()
  1. AnimSet.build(_tree, _player)        ← M2: BlendSpace2D 로 조립
  2. PlayerStateMachine / PlayerBlackboard 생성
  3. Modules 자식 bind()                   ← M3: LocomotionModule 이 facing_policy 를 host 에 실음
  4. Modules setup()                       ← LocomotionState 등록
  5. _machine.start(&"Locomotion")
  6. _mesh.rotation = (0, PI, 0)

CameraRig._ready()                         ← M4: camera_mode 에 따라 붐 길이·eye height 적용
```

의존 방향(단방향, 순환 없음):

| 읽는 쪽 | 읽히는 쪽 | 무엇 |
|---|---|---|
| `LocomotionState` | `host` | `_camera_dir()` · `_move()` · `_mesh` · `_tree` · `facing_policy` |
| `LocomotionState` | `AnimSet` | `gait_speed()` · `loco_node()` |
| `player_host` | `CameraRig` | `global_transform.basis` (yaw) — M3 에서 `rotation.y` 추가 |
| `LocomotionModule` | `LocomotionState` | setup() 시 파라미터 주입 (기존 패턴) |
| `CameraRig` | — | 없음 (자립) |

`CameraRig` 는 여전히 host 를 모른다. M4 의 head 본 숨김만 host 가 카메라 모드를 읽어
수행한다(역방향 참조 안 만듦).

## 마일스톤

### M1 — strafe 클립 파이프라인

벤더 CC0 풀에 있는 3클립을 `m2m.glb` 빌드에 넣는다. **blender 레포 작업이 선행**이고,
godot 레포는 그 산출물을 문다.

| task | 파일 | 내용 |
|---|---|---|
| **11-1** | `blender/scripts/build-m2m.py` | 벤더 3클립(`animation-human-strafe-left/right.blend`, `animation-human-walk-backwards.blend`)의 raw action 이름을 확인해 `CLIPS` 에 추가 → 내보내기 이름 `Strafe_Left` / `Strafe_Right` / `Walk_Backwards`. `animations/m2m/` 에 작업 사본 3개 생성 + `RELINK_TARGET` 적용. `m2m.glb` 4 → 7 클립 |
| **11-2** | `godot/addons/motion_lab/scenes/player_basic.tscn` | `libraries/m2m` + `ext_resource` 재연결([#95] 되돌림, 이번엔 실사용). `AnimationPlayer` 에서 3클립이 실제로 조회되는지 헤드리스 확인 |

**검증**: `m2m.glb` 에 클립 7개 · 스켈레톤이 `mannequin.glb` 와 동일한 66 deform 본 ·
`bash tests/run.sh` green (아직 2D 미적용이라 기존 5 test 그대로 통과해야 함).

### M2 — 2D 이동 블렌드

| task | 파일 | 내용 |
|---|---|---|
| **11-3** | `core/anim_set.gd` | `STANCES` 에 `strafe` 방향 클립 3개 추가. `build()` 를 `AnimationNodeBlendSpace2D` 로 — 블렌드 포인트 7개([ADR-015] 표), `loop_clip()` 을 신규 3클립에도 적용 |
| **11-4** | `states/locomotion_state.gd` | `_blend_pos` 를 `float` → `Vector2` 로. 메시 로컬 기준 수평 속도(`_mesh.basis.inverse() * velocity`)의 (x, z) 를 축별 `move_toward` 로 lerp 후 `blend_position` 에 대입 |
| **11-5** | `tests/test_basic_player.gd` | 4방향 이동 시 `blend_position` 이 기대 사분면에 놓이는지 + **`MOVEMENT` facing 에서 x 성분 ≈ 0** (3인칭 회귀 고정) |

**검증**: `bash tests/run.sh` green. 특히 기존 `gait — 무입력/sprint/walk` 단언이
그대로 통과해야 한다(3인칭 무변경 증명).

### M3 — facing policy

| task | 파일 | 내용 |
|---|---|---|
| **11-6** | `core/player_host.gd` | `enum FacingPolicy { MOVEMENT, CAMERA }` + `@export var facing_policy` + `set_facing_policy()`. `_move()` 의 `_face(wish, delta)` 를 정책 분기로 — `CAMERA` 면 목표 yaw 가 `_camera.rotation.y`(+메시 +Z 보정) |
| **11-7** | `modules/locomotion_module.gd` · `states/locomotion_state.gd` | 모듈에 `facing_policy` export 추가(기존 주입 패턴). `_target_speed()` 가 `wish` 를 받아 **`CAMERA` facing + 카메라 정면 원뿔 밖이면 walk(1.6) 상한**([ADR-015] 결정 4) |
| **11-8** | `tests/test_basic_player.gd` | `CAMERA` facing 에서 D 입력 시 — 메시 yaw 불변 · velocity 가 카메라 우측 · 속력이 walk 상한. `MOVEMENT` 에선 종전대로 몸이 돌고 3단 gait 유지 |

**검증**: `bash tests/run.sh` green. 기본값이 `MOVEMENT` 라 기존 씬·테스트 무영향.

### M4 — 카메라 모드 + 마감

| task | 파일 | 내용 |
|---|---|---|
| **11-9** | `core/camera_rig.gd` | `enum CameraMode { THIRD_PERSON, FIRST_PERSON }` + export(붐 길이 · eye height · pitch clamp · 스왑 lerp 속도) + `set_camera_mode()`. FP = `spring_length 0` + 피벗 y 를 eye height 로 + pitch clamp 확장 |
| **11-10** | `core/player_host.gd` | FP 에서 head 본 숨김(`Skeleton3D.set_bone_pose_scale` 0). 본 이름은 66본 UE식 스켈레톤에서 확인 후 상수화. 몸·그림자는 유지 |
| **11-11** | `godot/scenes/training_basic.tscn` · `tests/verify_addon_import.sh` | 검증 씬에 시점/facing 토글(InputMap 액션 신규 1개) — 육안에서 3조합을 즉시 오갈 수 있게. 반입 검증에 2D 블렌드 확인 추가 |
| **11-12** | 위키 | 육안 확인(1인칭 / 3인칭 / TP+CAMERA 조준) 후 [ADR-015] 상태 확정 · ADR-012 개정 표시 · 요구사항·아키텍처 스냅샷 · `progress.md` 마감 |

**검증**: `bash tests/run.sh` + `bash tests/verify_addon_import.sh` green.
**육안 3조합** — TP+MOVEMENT(종전과 같은 느낌인지), FP+CAMERA(스트레이프·후진 자연스러운지,
머리 안 보이는지), TP+CAMERA(조준 자세로 옆걸음).

## 검증 기준 (Phase 완료 조건)

1. `bash tests/run.sh` — 기존 5 test + 신규 단언 전부 green, allowlist 밖 경고 0
2. `bash tests/verify_addon_import.sh` — 빈 프로젝트 반입 green
3. **3인칭 회귀** — Phase 11 이전과 조작감·애니메이션이 동일(기본값 경로)
4. 육안 3조합 통과
5. [ADR-015] 결정 4건이 코드에 반영되고, ADR-012 에 개정 표시

## 범위 밖

[ADR-015] "범위 밖" 그대로 — headbob·착지 반동, 1인칭 viewmodel(팔·다리), 조준 UX·무기,
near-clip 벽 관통. 여기에 더해:

- 수직 이동(계단·턱) — [Phase 10 M1](motion-lab-plan-phase-10), 이 Phase 다음
- jog/run 속도의 strafe 클립 저작 — [ADR-015] 번복 조건에 걸릴 때만
- 게임패드 우스틱 카메라 입력 — 별건(현재 마우스 전용)
