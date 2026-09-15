# motion-lab 아키텍처

> **통합 스냅샷**: 전체 아키텍처를 한 파일에서 보는 스냅샷입니다. 세분화 원본은 [architecture-index](architecture-index)를 참조하세요.

## 기술 스택
Blender(에셋 제작) + Godot 4.7 GL Compatibility(검증) + glTF(교환 포맷) + Git LFS(바이너리 관리) + Mesh2Motion `mesh2motion-assets`(CC0 리그·메시·애니 소스, `rig-human.blend` 수제 컨트롤 릭). 애니 소스는 출처별 `blender/animations/<출처>/` 클립별 `.blend`([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files))이고, 애드온이 싣는 것은 모듈별 번들 `.glb` 하나(`locomotion.glb`, 참조 `locomotion/{클립}`) — 출처는 빌드 안쪽에서 끝나고 풀 `.glb`는 애드온 밖 `assets/pool/`에 남는다([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)). 자세히: [motion-lab-arch-tech-stack](motion-lab-arch-tech-stack)

## 멀티 레포 구조
`blender/`·`godot-test/`는 private, 위키는 별도 public carrier repo(`motion-lab-wiki`)의 Wiki로 공개한다. 컨테이너 디렉토리(`02-motion-lab/`)는 git 저장소가 아니며 네 개 remote를 나란히 두는 역할만 한다. Mesh2Motion 원본은 `blender/vendor/mesh2motion/`에 human 카테고리 CC0 파일만 벤더링(+`SOURCES.md`). 자세히: [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)

## AnimationTree 블렌드 구조
스탠스별 `BlendSpace2D`(`Loco_*`, 좌표 = 메시 로컬 수평 속도 m/s · x 우측 / y 전방) → `Transition`(Stance) → `OneShot`(Action) 구조. basic 의 `Loco_unarmed` 는 포인트 11개(전방 4 · 옆뒤 3 · 앞 대각 4)이고 좌표는 gait 속력 × 방향으로 파생한다. 볼록 껍질 반경이 방향별 속력 상한이다([ADR-015](motion-lab-adr-015-dual-pov-facing-policy)). 단발/유지 동작 전부를 OneShot 하나로 처리하고, 재생 대상은 GDScript 인자로 결정한다(ADR-001). OneShot의 shot 입력은 `ActionA`/`ActionB` + `ActionMix`(Transition, xfade 0.14s)로 물려 시작→유지 동작 전환을 크로스페이드한다(Phase 5 D2 다듬기). 클립은 출처별 라이브러리 2개 `quaternius/{클립}`·`m2m/{클립}`에서 온다(ADR-004). **현행(ADR-017, Phase 12)**: `build()` 는 `Loco_unarmed → output` 만 만들고, 단발 슬롯은 `AnimSet.ensure_action_slot()`(멱등)이 `Loco → ActionClip/Action(OneShot) → output` 으로 끼운다 — `InteractionModule` 이 `setup()` 에서 부르며 모듈이 없으면 슬롯도 없다. `ActionAnim` 은 단일 슬롯 최소형(A/B 크로스페이드·hold/sticky·next 는 그걸 쓰는 모듈이 확장). 자세히: [motion-lab-arch-animation-tree](motion-lab-arch-animation-tree)

## 캐릭터 동작 상태 관리
[ADR-010](motion-lab-adr-010-opt-in-capability-modules)로 컨트롤러를 **호스트 + 중립 공유 레이어 + opt-in 능력 모듈**(`Player/Modules` 밑 자식 `Node`, 빼면 그 능력이 없어지고 에러 0)로 재구성하고 `res://addons/motion_lab/` 애드온으로 추출한다. [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 롤아웃 전략이 바뀌어, **활성 트리에는 basic 프리셋만** 산다 — "휠체어 모델"([ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)): WASD 이동·카메라·회전·중력/접지·`move_and_slide`·`blend_position`·걸을 수 있는 경사. 계단·연석·턱은 못 넘는다(step-up 없음). [ADR-012] #76 으로 중립 레이어도 basic 실사용분(`PlayerBlackboard` 3필드 + FSM + `Loco_unarmed` 트리)까지 축소 — `PlayerConfig`·seam 라우터·`ActionAnim`·미사용 필드·스탠스 11개는 제거, 모듈이 붙을 때 다시 세운다. **첫 opt-in 모듈 `InteractionModule`([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical), Phase 12)** — E → `Interact` 단발 클립 + `Interaction` 상태(이동 잠금) + `interacted` 시그널/`interact()`. 대상 탐지·오브젝트 로직은 게임 몫. 입력 라우터 없이 `physics_pre` 에서 직접 전이(두 번째 자유 입력 모듈 때 라우터로 이관). **둘째 `StepUpModule`([ADR-018](motion-lab-adr-018-step-up-module-vertical-only), Phase 10 M1)** — 계단·연석(≤ 0.5m)을 걷는 애니메이션 그대로 넘는다: 상태 없이 `physics_pre` 에서 `velocity.y` 만 주입(수평 Locomotion 불변, 위치 쓰기 없음), 이동 중 전방 레이로 riser 를 `body_radius + hspeed × step_time` 앞에서 잡아 닿기 전에 올린다(#123). seam 은 `bb.move_wish`(writer `LocomotionState`) 하나. 검증 씬 `training_step_up.tscn`(basic 씬 불변). **셋째 `JumpModule`([ADR-019](motion-lab-adr-019-jump-module-airborne-state), Phase 10 M2)** — Space 이륙·걸어나감 낙하·착지. `Airborne` 상태를 등록하되 이유는 **경계**(공중엔 지상 전용 모듈이 `Locomotion` 가드 하나로 꺼진다)이고, 이륙/착지 판정·전이는 모듈 훅, 상태는 공중 물리(중력 + 가속 조향 `air_accel`, 상한 `max(이륙 속력, walk)`). seam 은 `bb.airborne`(writer JumpModule) + `bb.move_wish` writer 를 이동 소유 상태로 확장, 라우터 없음. 코요테 0.2 s·락아웃 0.12 s·발밑 `fall_probe` 0.6 m(연석 내려서기는 낙하 아님). Action seam 은 hold·`next`·ActionA/B 크로스페이드로 확장(`internal_active` 로 재발사 판정). 클립 `jump.glb`(Quaternius 3개 — 팔 벌림 포즈는 보류, blender #13). 검증 씬 `training_jump.tscn`(basic + Jump 만 — 모듈 검증 씬 원칙, 공용 HUD). 아래 모놀리식 서술이 가리키는 코드 — 이동모드 FSM `PlayerState` 7종(Locomotion/Airborne/Climb/Hang/Slide/Interaction/Combo) + 컴포넌트(`ActionAnim`·`LedgeSensor`·`ZoneInteractor`·`Combat`·`CameraRig`, ADR-008) — 는 `scenes/_legacy/player/`로 아카이브됐고, jump/parkour/… 를 모듈로 포팅할 때 참조할 동결 소스다. [ADR-015](motion-lab-adr-015-dual-pov-facing-policy)로 basic 이 **1인칭/3인칭 양용**을 흡수한다 — `CameraRig.camera_mode`(TP/FP, 붐 길이·피벗 높이·눈 오프셋·pitch clamp 를 블렌드 스칼라 하나로)와 `player_host.facing_policy`(MOVEMENT/CAMERA)가 **독립 파라미터**고, 1인칭 자기 몸은 `first_person_body`(HIDE_BODY/HIDE_HEAD)로 지운다(단일 메시라 "머리만 안 그리고 그림자는 온전" 이 불가능 — 결정 5). 렌더 상태는 로컬 시점 주체인 폰에만 건다. 자세히: [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) **넷째 `CrouchModule`([ADR-020](motion-lab-adr-020-crouch-stance-override), Phase 10 M3-I)** — C 로 숙이고 일어선다. 상태 없이 **스탠스 오버라이드**: `bb.applied_stance` 의 유일한 writer 로 `"crouch"` 를 쓰고 `AnimSet.request_stance()` 로 `Stance` Transition 을 넘기며, `LocomotionState` 는 무변경으로 `Loco_crouch`·gait 클램프(walk 1.6)를 읽는다. `AnimSet.STANCES` 는 이걸로 등록형(`ensure_stance()` 멱등, 첫 등록이 `Stance` 노드 삽입, `ensure_action_slot` 과 순서 독립)이 됐다. 캡슐 1.8→1.2 복제본 + 리그 `eye_offset` −0.6, 기립은 서 있는 캡슐 윗부분 프로브가 비어야 하고 가장자리(절반 이상 벗어남)는 밀려나며, 거부되면 의사 소멸(자동 기립 없음, `stand_refused`). 라우터는 안 세운다(자식 순서 + `current_name` 게이트 — 충돌 상대인 슬라이드 때 재판단). 검증 씬 `training_crouch.tscn`(통로 3개, 벽 없이 슬래브만).

## 오르기 판정 지오메트리
사전 배치 마커 없이 4단계 레이캐스트(벽 감지→높이→두께→분기)로 mantle/vault를 판정한다. hang은 `m2m/Ledge_Hang`(`custom/Hang` 대체, ADR-004), 나머지 실제 parkour 클립(`Climb_Wall`·`Land_Three_Point` 등)은 Phase 5 C8에서 `m2m`에 추가. 자세히: [motion-lab-arch-climbing-system](motion-lab-arch-climbing-system)

## 구역 메타데이터 시스템 · 훈련장 씬 (Dormant — ADR-011)
[ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 `ZoneManifest`·`playground.tscn`·동작 패밀리별 훈련장 5종 + 런타임 허브가 `scenes/_legacy/`로 아카이브됐다. [ADR-006](motion-lab-adr-006-data-driven-zone-manifest)·[ADR-009](motion-lab-adr-009-training-ground-scene-split) 결정은 Dormant 이되, **상호작용은 [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical)로 구역 시스템 없이 갔다** — 파쿠르·전투 포팅 시 되살릴지는 그때 새 ADR 로. basic 프리셋 검증은 `scenes/training_basic.tscn`(평지 + 계단·경사·벽). 아래 서술은 `_legacy/` 코드 기준.

- **구역 메타데이터**: `Area3D` + `zone` 메타(Dictionary) + 중앙 `match` 분기(17존). `ZoneManifest`(`scenes/_legacy/stage/zone_manifest.gd`)가 메타·소속(`ground`)·배치의 단일 정본이라 playground·훈련장·테스트가 같은 테이블을 읽는다. 자세히: [motion-lab-arch-zone-system](motion-lab-arch-zone-system)
- **훈련장 씬**: `scenes/_legacy/training/*.tscn` — 상속 씬 베이스(`training_ground.tscn`)를 파생해 `Ground.ground_id`만 오버라이드하면 `ground.gd`가 `GROUNDS[id]`로 단독 그라운드 + 패밀리 지형·존을 세운다. `locomotion`/`traversal`/`combat`/`props`/`poses` + `hub`. 지형 조립은 `StageKit` static 헬퍼 공유. 자세히: [motion-lab-arch-training-grounds](motion-lab-arch-training-grounds)

## 헤드리스 테스트 하네스
`SceneTree` 스크립트 모드의 순수 GDScript 검증 + `tests/run.sh` 게이트. [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 basic 프리셋 4종으로 축소 — 벤더 glb 바이트 동일성(`test_motion_lab_assets`), basic 조립·opt-out 스모크(`test_basic_player`), 모듈/상태 `class_name` 결합 차단(`test_module_isolation`), `training_basic.tscn` 보행·경사·수직장애물 막힘(`test_training_basic`, [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)). 스켈레톤 포즈 실측으로 "실제로 움직이는가"까지 본다. 이전 골든패스·클립·매니페스트·훈련장 테스트와 `clip_metrics.json` golden은 `tests/_legacy/`로 아카이브. 자세히: [motion-lab-arch-test-harness](motion-lab-arch-test-harness)

## 클립 인스펙터 (Dormant — ADR-011)
`scenes/_legacy/inspector/clip_inspector.tscn` — 클립을 블렌드 트리 없이 raw로 재생·관찰하는 전용 씬. `ClipProbe`(측정)를 공유. [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 아카이브됐으며 결정([ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe)) 자체는 유효 — 클립 품질 작업 재개 시 되살린다. 자세히: [motion-lab-arch-clip-inspector](motion-lab-arch-clip-inspector)

## ADR
| # | 제목 | 상태 |
|---|------|------|
| 001 | [단발/유지 동작을 상태 노드 나열 대신 단일 OneShot으로 처리](motion-lab-adr-001-single-oneshot-action-node) | Accepted |
| 002 | [커스텀 동작도 Blender에서 저작한다 (Godot `.tres` 직접 저작 폐지)](motion-lab-adr-002-blender-authored-custom-motions) | Superseded by ADR-003 |
| 003 | [애니메이션·리그 소스를 mesh2motion CC0 라이브러리로 일원화](motion-lab-adr-003-mesh2motion-animation-source) | Accepted (패키징은 ADR-004로 개정) |
| 004 | [애니메이션 라이브러리를 출처별 2개로 분리 (단일 `m2m.glb` 병합 폐기)](motion-lab-adr-004-provenance-split-animation-libraries) | Accepted (`quaternius` 빌드 소스는 ADR-005로, 런타임 패키징은 ADR-016으로 개정) |
| 005 | [애니메이션 클립을 `animations/<출처>/` 클립별 `.blend`로 관리](motion-lab-adr-005-quaternius-per-clip-blend-files) | Accepted |
| 006 | [구역 배치를 데이터 주도 `ZoneManifest`로 추출](motion-lab-adr-006-data-driven-zone-manifest) | Dormant (ADR-011, `_legacy/`) |
| 007 | [전용 클립 인스펙터 씬 + 공유 `ClipProbe`](motion-lab-adr-007-clip-inspector-and-clipprobe) | Dormant (ADR-011, `_legacy/`) |
| 008 | [`player.gd`를 이동모드 FSM + 재생 컴포넌트로 분해 (ADR-001 "플래그 조합" 번복)](motion-lab-adr-008-player-state-machine) | Superseded by ADR-010 |
| 009 | [검증 세트장을 동작 패밀리별 훈련장 씬으로 분리](motion-lab-adr-009-training-ground-scene-split) | Dormant (ADR-011, `_legacy/`) |
| 010 | [플레이어 이동 능력을 opt-in 모듈 레이어로 분해 + `motion_lab` 애드온 추출](motion-lab-adr-010-opt-in-capability-modules) | Accepted (롤아웃 전략은 ADR-011로 대체) |
| 011 | [basic 프리셋만 정착시키고 이전 검증 레이어 + 모놀리식을 `_legacy/`로 아카이브](motion-lab-adr-011-basic-tier-ship-legacy-archive) | Accepted |
| 012 | [basic 프리셋 = 휠체어 모델 — step-up을 basic에서 제거](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) | Accepted (ADR-010 "step-up=table-stakes" 대체) |

전체 목록: [adr-index](adr-index)
