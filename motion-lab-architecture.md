# motion-lab 아키텍처

> **통합 스냅샷**: 전체 아키텍처를 한 파일에서 보는 스냅샷입니다. 세분화 원본은 [architecture-index](architecture-index)를 참조하세요.

## 기술 스택
Blender(에셋 제작) + Godot 4.7 GL Compatibility(검증) + glTF(교환 포맷) + Git LFS(바이너리 관리) + Mesh2Motion `mesh2motion-assets`(CC0 리그·메시·애니 소스, `rig-human.blend` 수제 컨트롤 릭). 애니는 출처별 2개 `.glb`로 빌드 — `quaternius.glb` + `m2m.glb`, 둘 다 `blender/animations/<출처>/` 클립별 `.blend`에서([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)). 자세히: [motion-lab-arch-tech-stack](motion-lab-arch-tech-stack)

## 멀티 레포 구조
`blender/`·`godot-test/`는 private, 위키는 별도 public carrier repo(`motion-lab-wiki`)의 Wiki로 공개한다. 컨테이너 디렉토리(`02-motion-lab/`)는 git 저장소가 아니며 네 개 remote를 나란히 두는 역할만 한다. Mesh2Motion 원본은 `blender/vendor/mesh2motion/`에 human 카테고리 CC0 파일만 벤더링(+`SOURCES.md`). 자세히: [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)

## AnimationTree 블렌드 구조
스탠스별 `BlendSpace1D`(`Loco_*`) → `Transition`(Stance) → `OneShot`(Action) 구조. 단발/유지 동작 전부를 OneShot 하나로 처리하고, 재생 대상은 GDScript 인자로 결정한다(ADR-001). OneShot의 shot 입력은 `ActionA`/`ActionB` + `ActionMix`(Transition, xfade 0.14s)로 물려 시작→유지 동작 전환을 크로스페이드한다(Phase 5 D2 다듬기). 클립은 출처별 라이브러리 2개 `quaternius/{클립}`·`m2m/{클립}`에서 온다(ADR-004). 자세히: [motion-lab-arch-animation-tree](motion-lab-arch-animation-tree)

## 캐릭터 동작 상태 관리
`player.gd`는 `CharacterBody3D` 호스트로 노드 참조·`velocity`·공유 상태(`_stance`/`_crouching`/`_in_water`/…)와 이동 프리미티브만 쥐고, "지금 무엇을 하는가"는 **이동모드 FSM**(`PlayerStateMachine` + `PlayerState` 7종: Locomotion/Airborne/Climb/Hang/Slide/Interaction/Combo)이, 개별 클립 재생·질의는 **컴포넌트**(`ActionAnim`·`LedgeSensor`·`ZoneInteractor`·`Combat`·`CameraRig`)가 맡는다(ADR-008, "플래그 조합" 결정 번복). 감정표현·조준·구르기 등 직교 동작은 상태로 승격하지 않고 `ActionAnim`이 위에 얹어 재생한다. `AnimationTree`는 불변. 자세히: [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine)

## 오르기 판정 지오메트리
사전 배치 마커 없이 4단계 레이캐스트(벽 감지→높이→두께→분기)로 mantle/vault를 판정한다. hang은 `m2m/Ledge_Hang`(`custom/Hang` 대체, ADR-004), 나머지 실제 parkour 클립(`Climb_Wall`·`Land_Three_Point` 등)은 Phase 5 C8에서 `m2m`에 추가. 자세히: [motion-lab-arch-climbing-system](motion-lab-arch-climbing-system)

## 구역 메타데이터 시스템
`Area3D` + `zone` 메타데이터(Dictionary) + 중앙 `match` 분기로 구역(현재 17개)을 처리한다. 메타·소속(`ground`)·배치는 `ZoneManifest`(`scenes/stage/zone_manifest.gd`)가 단일 정본이라 playground·훈련장·테스트가 같은 테이블을 읽는다(ADR-006 · ADR-009). 17존은 동작 패밀리별 훈련장 5종에 파티션되고, `playground.tscn`은 6개 지형 district에 전체를 담는다. 자세히: [motion-lab-arch-zone-system](motion-lab-arch-zone-system)

## 훈련장 씬 (동작 패밀리별)
`scenes/training/*.tscn` — 상속 씬 베이스(`training_ground.tscn`, 공통 인프라)를 파생해 `Ground.ground_id`만 오버라이드하면 `ground.gd`가 `GROUNDS[id]`로 단독 컴팩트 그라운드 + 패밀리 지형·존을 세운다. `locomotion`/`traversal`/`combat`/`props`/`poses` + 런타임 전환 `hub`(`main_scene`, `H`키 복귀). 지형 조립은 `StageKit` static 헬퍼를 `playground.tscn`의 `stage.gd`와 공유. `playground.tscn`은 통합 순회용으로 유지(ADR-009). 자세히: [motion-lab-arch-training-grounds](motion-lab-arch-training-grounds)

## 헤드리스 테스트 하네스
`SceneTree` 스크립트 모드의 순수 GDScript 검증 6종 + `tests/run.sh` 게이트. 골든패스 통합 순회(`test_playground.gd`), 클립 단위 재생·측정(`test_clips.gd` + `ClipProbe` + `tests/golden/clip_metrics.json` 회귀 스냅샷), 매니페스트↔씬 정합(`test_stage.gd`), 훈련장 6씬 부팅+존 파티션(`test_training_grounds.gd`), 인스펙터·ClipProbe 스모크. 스켈레톤 포즈 실측으로 "실제로 움직이는가"까지 검증한다. 자세히: [motion-lab-arch-test-harness](motion-lab-arch-test-harness)

## 클립 인스펙터
`scenes/inspector/clip_inspector.tscn` — 클립을 블렌드 트리 없이 raw로 하나씩 재생·관찰하는 전용 씬. `ClipProbe`(측정)를 `test_clips.gd`와 공유. GL Compatibility라 `ImmediateMesh`로 본 축·스틱·궤적을 그린다. `F1`로 왕복(ADR-007). 자세히: [motion-lab-arch-clip-inspector](motion-lab-arch-clip-inspector)

## ADR
| # | 제목 | 상태 |
|---|------|------|
| 001 | [단발/유지 동작을 상태 노드 나열 대신 단일 OneShot으로 처리](motion-lab-adr-001-single-oneshot-action-node) | Accepted |
| 002 | [커스텀 동작도 Blender에서 저작한다 (Godot `.tres` 직접 저작 폐지)](motion-lab-adr-002-blender-authored-custom-motions) | Superseded by ADR-003 |
| 003 | [애니메이션·리그 소스를 mesh2motion CC0 라이브러리로 일원화](motion-lab-adr-003-mesh2motion-animation-source) | Accepted (패키징은 ADR-004로 개정) |
| 004 | [애니메이션 라이브러리를 출처별 2개로 분리 (단일 `m2m.glb` 병합 폐기)](motion-lab-adr-004-provenance-split-animation-libraries) | Accepted (`quaternius` 빌드 소스는 ADR-005로 개정) |
| 005 | [애니메이션 클립을 `animations/<출처>/` 클립별 `.blend`로 관리](motion-lab-adr-005-quaternius-per-clip-blend-files) | Accepted |
| 006 | [구역 배치를 데이터 주도 `ZoneManifest`로 추출](motion-lab-adr-006-data-driven-zone-manifest) | Accepted (단일 씬 레이아웃은 ADR-009로 분리) |
| 007 | [전용 클립 인스펙터 씬 + 공유 `ClipProbe`](motion-lab-adr-007-clip-inspector-and-clipprobe) | Accepted |
| 008 | [`player.gd`를 이동모드 FSM + 재생 컴포넌트로 분해 (ADR-001 "플래그 조합" 번복)](motion-lab-adr-008-player-state-machine) | Accepted |
| 009 | [검증 세트장을 동작 패밀리별 훈련장 씬으로 분리](motion-lab-adr-009-training-ground-scene-split) | Accepted |

전체 목록: [adr-index](adr-index)
