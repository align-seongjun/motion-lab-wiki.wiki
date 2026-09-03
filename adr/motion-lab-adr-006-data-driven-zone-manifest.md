# ADR-006: 구역 배치를 데이터 주도 `ZoneManifest`로 추출

> 최초 작성일: 2026-09-03
> 상태: Accepted

## 배경

세트장의 구역 배치는 `godot-test/scenes/stage/stage.gd`의 20개 스테이션 빌더 함수에
좌표·크기·회전·`zone` 메타데이터가 하드코딩돼 있다. 헤드리스 골든패스
테스트(`tests/test_playground.gd`)는 이 씬에 강하게 결합돼 있는데, 그 결합이
**암묵적**이다:

- `_check("구역 개수", zones.size() == 17)` — 매직 넘버 17이 `stage.gd`와 별개로 박혀 있다.
- 파쿠르·도장 검증이 `player.global_position = ledge.global_position + Vector3(3.6, 0.05, 2.1)`,
  `dummy.global_position + Vector3(0.0, 0.05, 1.1)` 같은 매직 오프셋과
  `get_node("Stage/Parkour")` 같은 노드 경로 문자열에 의존한다.

세트장 레이아웃을 바꾸면([Phase 6](motion-lab-plan-phase-6)) 이 값들이 조용히 어긋나
테스트가 엉뚱한 위치를 짚거나, 구역을 하나 빠뜨려도 `== 17`이 우연히 통과할 수 있다.
[arch-test-harness](motion-lab-arch-test-harness)의 제약에도 *"씬 구조가 바뀌면
`_collect_zones` 등 순회 로직도 함께 갱신해야 한다"*고만 적혀 있고, 무엇을 갱신해야
하는지가 코드에 흩어져 있다.

## 결정

구역의 **배치 정보와 메타데이터**를 `godot-test/scenes/stage/zone_manifest.gd`
(`class_name ZoneManifest extends RefCounted`) 한 곳에 데이터로 모은다.

- `const ZONES: Array[Dictionary]` — 구역당 1행. `zone` 메타데이터 페이로드
  (`id`, `title`, 있으면 `e`/`q`) + 배치(`district`, `pos`, `size`, `rot`).
- `const ANCHORS: Dictionary` — 지금 매직 오프셋으로 흩어진 테스트 훅 좌표
  (`parkour_step`/`parkour_mantle`/`parkour_hang`/`parkour_vault`, `dojo_dummy`, `spawn`).
- `static func meta(row) -> Dictionary` — 배치 필드를 떼고 `set_meta("zone", …)`에 넣을
  `{id, title, e?, q?}`만 반환.

`stage.gd`는 `ZONES`를 순회하며 기존 `_zone(...)` 헬퍼를 호출해 씬을 세우고,
`test_playground.gd`·`test_stage.gd`는 같은 `ZONES`/`ANCHORS`를 읽어 단언한다.
매직 넘버 `17`은 `ZoneManifest.ZONES.size()`로, 수집한 구역 id 집합과 매니페스트 id
집합의 일치 검사로 대체한다.

이 ADR은 **구역 처리 방식은 바꾸지 않는다** — [arch-zone-system](motion-lab-arch-zone-system)의
"메타데이터 + 중앙 `match` 분기"(`player.gd`의 `_zone_interact`/`_prompt_text`/`_scan_zones`)와
`zone` 메타 계약 `{id, title, e?, q?}`은 그대로다. 바뀌는 것은 그 메타가 씬에 심어지는
경로(빌더 함수 리터럴 → 공유 데이터 테이블)뿐이다.

## 근거

- 세트장과 테스트가 **하나의 테이블**을 읽으므로 레이아웃을 바꿔도 둘이 어긋날 수 없다.
- 구역 하나를 빠뜨리면 id 집합 불일치로 즉시 실패한다(`== 17` 우연 통과 불가).
- 파쿠르·도장 텔레포트가 이름 있는 앵커를 참조해, 세트장을 재배치해도 앵커 좌표만
  고치면 된다.
- Phase 6의 `stage.gd` 6 district 재작성과 [Phase 7](motion-lab-plan-phase-6)의
  `player.gd` FSM 분해 양쪽에서, 검증이 관측 가능한 계약(구역 id·앵커)에만 의존하도록
  좁혀 둔다.

## 트레이드오프

- 구역을 추가/이동하려면 빌더 함수 한 곳이 아니라 `zone_manifest.gd`의 `ZONES`와
  district 빌더 양쪽을 손대야 한다(단, 빌더는 매니페스트를 순회하므로 프롭 배치만).
- `ZONES`가 배치와 메타를 한 Dictionary에 섞어 담아, 행 하나가 다소 길다 — `meta()`가
  경계를 강제하지만 필드 오타는 런타임에야 드러난다(`test_stage.gd`가 방어).
- `district`/`pos`/`size`/`rot`를 데이터로 두면 Godot 에디터에서 씬을 눈으로 보며
  조정하는 흐름과 멀어진다 — 애초에 `stage.gd`가 전부 런타임 생성이라 이미 그런 상태다.

## 번복 조건

구역별로 독립 진행 상태·다단계 스크립트가 필요해져 `_zone_interact()`의 `match`
블록이 감당이 안 되면, [arch-zone-system](motion-lab-arch-zone-system)의 번복 조건대로
구역별 핸들러 클래스 분리를 재검토한다. 그때 `ZoneManifest`는 핸들러 등록 테이블로
자연스럽게 확장된다.
