# 훈련장 씬 (동작 패밀리별)

> 근거: [motion-lab-adr-009-training-ground-scene-split](motion-lab-adr-009-training-ground-scene-split)
>
> **Dormant** — [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 이
> 씬들(`playground.tscn` · 훈련장 5종 + 허브 · `ZoneManifest`)이 `scenes/_legacy/`로
> 아카이브됐다. ADR-009 결정은 유효하며, 구역 상호작용·파쿠르·전투 능력을 모듈로
> 포팅할 때 되살린다. basic tier 검증은 `scenes/training_basic.tscn`. 아래 서술과
> 경로는 `_legacy/` 기준.

## 개요
검증 세트장은 두 갈래다. `scenes/playground.tscn`은 17개 존을 한 맵에 모아 두는
통합 순회용(유지). 그와 별개로 `scenes/training/`에 **동작 패밀리별 전용 훈련장**
5종 + 전환 허브가 있다 — 각 훈련장은 자기만의 단독 컴팩트 그라운드 + 그 패밀리의
지형·존만 담아, 특정 동작 그룹을 격리해 반복 확인하는 작업대다.

## 상속 씬 베이스
`scenes/training/training_ground.tscn` — `playground.tscn`의 공통 인프라만 추출:
`WorldEnvironment` + `DirectionalLight3D` + `Player`(instance) + `HUD` + `Ground`
(빈 `Node3D`, 스크립트 `scenes/training/ground.gd`).

훈련장 6종은 이 씬을 **Godot 상속 씬**으로 파생하고 두 가지만 오버라이드한다:
`Ground.ground_id`(`StringName`) + `Player` 스폰 transform.

## `ground.gd`
```
@export var ground_id: StringName
_ready():
    cfg = ZoneManifest.GROUNDS[ground_id]      # title/scene/size/spawn
    _build_ground_plane(cfg.size)               # 원점 중심 단독 평면
    match ground_id: _terrain_<family>()        # 지형 + 존을 로컬 좌표로
```
- 지형·프롭은 `StageKit`(`scenes/stage/stage_kit.gd`, `class_name`) static 헬퍼로
  세운다 — playground의 `stage.gd`와 **같은 조립 키트**(박스/실린더/사인/존/더미).
- 존은 `_zone(id, local_pos, local_rot)` — 메타·크기는 `ZoneManifest.zones_for()`,
  위치·회전은 빌더가 지형 피처에 맞춰 준다(`ZONES.pos`는 playground 전용).

## 훈련장 5종

| `ground_id` | 패밀리 | 그라운드 | 존 | 커버 동작 |
|---|---|---|---|---|
| `locomotion` | 지상 이동·수영 | 40×24 | `water` · `push` | LocomotionState, SlideState, 발 고정, 수영 |
| `traversal` | 공중·등반 | 24×52 | `trampoline` | AirborneState, ClimbState, HangState, 점프 |
| `combat` | 전투 | 34×30 | `dojo` · `range` · `spellcircle` | Combat, ComboState, 조준, 더미 피격 |
| `props` | 오브젝트 상호작용 | 34×30 | `lever` · `farm` · `tree` · `chest` · `workshop` · `drive` · `throw` | InteractionState(push/drive/chop), 단발 조작 |
| `poses` | 고정 포즈·감정표현 | 30×24 | `bench` · `rail` · `graveyard` · `stage` | InteractionState(sit/rail), 감정표현·구르기·웅크리기 |

17존 파티션(합집합 == 전체, 교집합 없음)은 `ZoneManifest`가 데이터로 강제하고
`tests/test_training_grounds.gd`가 단언한다.

## 런타임 허브
`scenes/training/hub.tscn`(`ground_id = hub`) — `ground.gd._terrain_hub`가
`ZoneManifest.training_ids()`를 순회해 색 패드 + 라벨 + `Area3D` 포털을 원형 배치.
포털 `body_entered`(그룹 `player`) → `get_tree().change_scene_to_file(GROUNDS[id].scene)`.
`application/run/main_scene`은 `hub.tscn`. 어느 훈련장에서든 `hud.gd`의 입력 액션
`ground_hub`(`H` 키) → 허브로 복귀(클립 인스펙터 `F1` 왕복과 같은 패턴).

## 제약
- `playground.tscn`과 훈련장 씬이 공존하며 지형 배치 리터럴은 두 벌이다
  (`stage.gd._district_*` vs `ground.gd._terrain_*`) — `StageKit` 공유로 헬퍼
  중복만 없앴다. `playground.tscn` 통합 테스트장 재구성 후속에서 정리 예정.
- 훈련장 간 이동에 씬 전환 로딩이 끼어, 끊김 없는 연속 동선 검증은 `playground.tscn`
  몫이다.
- 상속 씬에서 export 오버라이드가 `_ready` 순서에 걸리지 않도록 `test_training_grounds.gd`
  부팅 스모크로 방어한다.

## 번복 조건
훈련장이 3개 이하로 줄거나 훈련장마다 고유 스크립트 로직이 붙기 시작하면 상속 씬 +
`ground_id` export 방식을 재검토한다. `playground.tscn`을 훈련장 씬 인스턴스 조합으로
재구성하면 `stage.gd`는 폐지되고 새 ADR로 기록한다.
