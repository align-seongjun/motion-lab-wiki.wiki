# 구역 메타데이터 시스템

## 개요
씬에 배치된 `Area3D` 노드에 `zone` 메타데이터(Dictionary)를 달아두고, 플레이어의 `ZoneSensor`(Area3D)가 겹치는 구역 중 가장 가까운 하나를 활성 구역으로 추적한다.

## 단일 정본 — `ZoneManifest`
구역의 **배치(좌표·크기·회전)와 메타데이터**는 `scenes/stage/zone_manifest.gd`(`class_name ZoneManifest`)의 `const ZONES` 한 곳에 데이터로 모여 있다([motion-lab-adr-006-data-driven-zone-manifest](motion-lab-adr-006-data-driven-zone-manifest)). `stage.gd`는 이 테이블을 순회해 `_zone()` 헬퍼로 씬을 세우고, `tests/test_playground.gd`·`tests/test_stage.gd`는 같은 테이블을 읽어 단언한다 — 세트장과 테스트가 어긋날 수 없다. `ZoneManifest.meta(row)`가 배치 필드를 떼고 `set_meta("zone", …)`에 넣을 페이로드만 돌려주므로, 아래 "데이터 형태"와 `player.gd`의 처리는 그대로다. 파쿠르·도장처럼 테스트가 매직 오프셋으로 짚던 좌표는 `ZoneManifest.ANCHORS`로 이름이 붙었다.

## district 배치
세트장은 검증 목적으로 6개 district(`Hub`/`Locomotion`/`Parkour`/`Arena`/`Village`/`StateCorner`)로 묶는다. district 노드는 원점에 있고 `ZONES` 행의 `pos`가 곧 월드 좌표다. 순회 동선(hub→이동 레인→파쿠르→아레나→마을→상태 코너)이 헤드리스 골든패스의 검증 순서와 같다.

## 데이터 형태
각 구역의 `zone` 메타데이터는 최소 `id`(구역 종류), `title`(표시용 이름)을 가지며, 상호작용이 있으면 `e`(주 상호작용 설명)·`q`(보조 상호작용 설명)를 추가로 갖는다. `water`/`trampoline`처럼 상태만 바꾸는 구역은 `e`/`q` 없이 `id`만으로 처리된다.

## 처리 흐름
1. `_scan_zones()`가 매 물리 프레임 `ZoneSensor`가 겹치는 모든 `Area3D`를 훑어 `water`/`trampoline`은 상태 플래그(`_in_water`, `_on_trampoline`)로 즉시 반영하고, 나머지는 거리 비교로 가장 가까운 구역을 `_zone`으로 선정한다.
2. `_prompt_text()`가 `_zone_data`를 바탕으로 HUD에 표시할 안내 문구를 조립한다(`farm`/`chest`처럼 진행 단계에 따라 문구가 바뀌는 구역 포함).
3. `_zone_interact()`가 구역 `id`별 `match` 분기로 실제 애니메이션을 재생한다([motion-lab-req-interaction-zones](motion-lab-req-interaction-zones)의 구역 목록, 현재 17개).

## 설계 결정
**왜 구역마다 별도 스크립트/클래스가 아니라 메타데이터 + 중앙 `match` 분기인가**: 구역 수가 17개로 많지만 각각의 로직은 "애니메이션 하나 재생 + 상태 몇 개 갱신" 수준이라, 개별 클래스로 쪼개면 보일러플레이트만 늘어난다. 다만 이 방식은 구역이 이 이상으로 늘거나 로직이 복잡해지면(예: 구역마다 별도 진행 상태 저장이 필요해지면) `_zone_interact()`의 `match` 블록이 비대해지는 트레이드오프가 있다 — 그 시점이 오면 구역별 핸들러 분리를 재검토하고, `ZoneManifest`는 핸들러 등록 테이블로 확장된다.

## 제약
- 구역을 추가/이동하려면 씬 빌더 한 곳이 아니라 `zone_manifest.gd`의 `ZONES`와 해당 district 빌더(프롭 배치) 양쪽을 손댄다. 새 인터랙티브 id는 `player.gd`의 `_zone_interact` 분기도 필요하다.
- `ZONES`가 배치와 메타를 한 Dictionary에 섞어 담아 필드 오타는 런타임에 드러난다 — `tests/test_stage.gd`가 매니페스트 ↔ 빌드된 씬 1:1을 방어한다.
