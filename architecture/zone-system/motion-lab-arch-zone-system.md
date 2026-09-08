# 구역 메타데이터 시스템

> **Dormant** — [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로
> `ZoneManifest`·`playground.tscn`·훈련장이 `scenes/_legacy/`로 아카이브됐다.
> [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) 결정은 유효, 능력 포팅 시
> 재활성화. 경로는 `scenes/_legacy/stage/…` 기준.

## 개요
씬에 배치된 `Area3D` 노드에 `zone` 메타데이터(Dictionary)를 달아두고, 플레이어의 `ZoneSensor`(Area3D)가 겹치는 구역 중 가장 가까운 하나를 활성 구역으로 추적한다.

## 단일 정본 — `ZoneManifest`
구역의 **메타데이터와 소속(어느 훈련장)**, 그리고 playground 배치는 `scenes/stage/zone_manifest.gd`(`class_name ZoneManifest`)의 `const ZONES` 한 곳에 데이터로 모여 있다([motion-lab-adr-006-data-driven-zone-manifest](motion-lab-adr-006-data-driven-zone-manifest) · [motion-lab-adr-009-training-ground-scene-split](motion-lab-adr-009-training-ground-scene-split)). `ZONES` 각 행은 `id`/`title`/`e?`/`q?`(메타 페이로드) + `ground`(동작 패밀리 훈련장 id) + `pos`/`size`/`rot`(playground 월드 좌표)를 담는다.

- `scenes/stage/stage.gd`(playground)는 `ZONES` 전체를 순회해 `ground` 이름의 노드 밑에 `StageKit.zone()`으로 세운다.
- `scenes/training/ground.gd`(훈련장)는 `ZoneManifest.zones_for(ground_id)`로 그 훈련장 존만 받아, 지형 피처 옆 **로컬 좌표**로 세운다(`ZONES.pos`는 playground용이라 안 씀).
- `tests/test_stage.gd`·`tests/test_playground.gd`·`tests/test_training_grounds.gd`가 같은 테이블을 읽어 단언한다 — 세트장·훈련장·테스트가 어긋날 수 없다.

`ZoneManifest.meta(row)`가 배치 필드를 떼고 `set_meta("zone", …)` 페이로드만 돌려주므로 아래 "데이터 형태"와 `player.gd` 처리는 그대로다. 조회 헬퍼: `zones_for(ground)`, `ground_ids()`(hub 포함), `training_ids()`(hub 제외), `ids()`(전체 존 id). 테스트 훅 좌표는 playground용 `ANCHORS`(월드)와 훈련장용 `GROUND_ANCHORS`(로컬, `traversal`/`combat`)로 나뉜다.

## 훈련장 파티션 ([ADR-009](motion-lab-adr-009-training-ground-scene-split))
17개 존은 동작 패밀리별 훈련장 5종에 **파티션**된다(합집합 == 전체, 교집합 없음):

| 훈련장 | 존 |
|---|---|
| `locomotion` | `water` · `push` |
| `traversal` | `trampoline` |
| `combat` | `dojo` · `range` · `spellcircle` |
| `props` | `lever` · `farm` · `tree` · `chest` · `workshop` · `drive` · `throw` |
| `poses` | `bench` · `rail` · `graveyard` · `stage` |

각 훈련장은 상속 씬 베이스(`scenes/training/training_ground.tscn`)를 파생해 `Ground.ground_id`만 오버라이드하고, `ground.gd`가 `GROUNDS[ground_id]`로 단독 컴팩트 그라운드 + 패밀리 지형·존을 세운다. 상세는 [motion-lab-arch-training-grounds](motion-lab-arch-training-grounds).

기존 `scenes/playground.tscn`은 유지된다 — 6개 지형 district(`Hub`/`Locomotion`/`Parkour`/`Arena`/`Village`/`StateCorner`)에 17존 전체를 한 맵에 배치하는 통합 순회용. 존은 `ground` 이름 노드 밑에 담긴다.

## 데이터 형태
각 구역의 `zone` 메타데이터는 최소 `id`(구역 종류), `title`(표시용 이름)을 가지며, 상호작용이 있으면 `e`(주 상호작용 설명)·`q`(보조 상호작용 설명)를 추가로 갖는다. `water`/`trampoline`처럼 상태만 바꾸는 구역은 `e`/`q` 없이 `id`만으로 처리된다.

## 처리 흐름
1. `_scan_zones()`가 매 물리 프레임 `ZoneSensor`가 겹치는 모든 `Area3D`를 훑어 `water`/`trampoline`은 상태 플래그(`_in_water`, `_on_trampoline`)로 즉시 반영하고, 나머지는 거리 비교로 가장 가까운 구역을 `_zone`으로 선정한다.
2. `_prompt_text()`가 `_zone_data`를 바탕으로 HUD에 표시할 안내 문구를 조립한다(`farm`/`chest`처럼 진행 단계에 따라 문구가 바뀌는 구역 포함).
3. `_zone_interact()`가 구역 `id`별 `match` 분기로 실제 애니메이션을 재생한다([motion-lab-req-interaction-zones](motion-lab-req-interaction-zones)의 구역 목록, 현재 17개).

## 설계 결정
**왜 구역마다 별도 스크립트/클래스가 아니라 메타데이터 + 중앙 `match` 분기인가**: 구역 수가 17개로 많지만 각각의 로직은 "애니메이션 하나 재생 + 상태 몇 개 갱신" 수준이라, 개별 클래스로 쪼개면 보일러플레이트만 늘어난다. 다만 이 방식은 구역이 이 이상으로 늘거나 로직이 복잡해지면(예: 구역마다 별도 진행 상태 저장이 필요해지면) `_zone_interact()`의 `match` 블록이 비대해지는 트레이드오프가 있다 — 그 시점이 오면 구역별 핸들러 분리를 재검토하고, `ZoneManifest`는 핸들러 등록 테이블로 확장된다.

## 제약
- 구역을 추가/이동하려면 `zone_manifest.gd`의 `ZONES`(메타·`ground`·playground 좌표), 해당 훈련장의 `ground.gd` 지형 빌더(로컬 배치), playground의 `stage.gd` district 빌더(프롭 배치)를 손댄다. 새 인터랙티브 id는 `player.gd`의 `_zone_interact` 분기도 필요하다.
- 존의 로컬 위치는 훈련장 빌더가 소유하고 `ZONES.pos`와 별개다 — `test_training_grounds.gd`는 존의 런타임 `global_position` 아래 바닥·소속·파티션만 단언하고 정확한 좌표는 육안 확인 몫이다.
- `ZONES`가 배치와 메타를 한 Dictionary에 섞어 담아 필드 오타는 런타임에 드러난다 — `tests/test_stage.gd`가 매니페스트 ↔ 빌드된 씬 1:1을 방어한다.
