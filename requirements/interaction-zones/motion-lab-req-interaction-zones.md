# 상호작용 구역

> **[ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical)(2026-09-10)로 개정**: 아래 FR-ML-060~062 는
> `ZoneManifest` + 세트장 기반이며, 그 시스템은 포팅하지 않기로 결정됐다. 현행 상호작용 요구사항은
> [motion-lab-req-interaction](motion-lab-req-interaction)(FR-ML-063 — 캐릭터 쪽 단발 액션 + 게임 훅)이다.
> 이 문서는 `godot 39cd69f` 레거시 기준 기록으로 보존한다.

## 개요
`Area3D` + 메타데이터(`zone`)로 정의된 구역(현재 17개, `ZoneManifest.ZONES` 정본)이 캐릭터 컨트롤러가 가진 대부분의 애니메이션(감정표현 제외 나머지)을 문맥에 맞게 트리거한다.

## 기능 요구사항

### FR-ML-060: 구역 감지 및 프롬프트
- **우선순위**: P0
- **설명**: 캐릭터가 구역에 가까이 가면 가장 가까운 구역 하나를 활성 구역으로 잡고, 상호작용 키 안내(`[E] ...`, `[Q] ...`)를 표시한다. 구역 목록·배치는 `ZoneManifest.ZONES`가 정본이다([motion-lab-adr-006-data-driven-zone-manifest](motion-lab-adr-006-data-driven-zone-manifest)).
- **수용 기준**: `ZoneManifest.ZONES`의 구역(현재 17개) 각각에 대해 캐릭터가 진입하면 해당 구역이 활성 구역으로 인식되고, 헤드리스가 수집한 구역 id 집합이 매니페스트 id 집합과 일치한다.

### FR-ML-061: 구역별 동작
- **우선순위**: P0
- **설명**: 아래 구역(현재 17개)은 각각 고유한 동작을 트리거한다.
  - 상태 전용(2): `water`(수영 전환), `trampoline`(닌자 점프)
  - 상호작용(15): `farm`(씨뿌리기→물주기→수확 3단계), `tree`(나무 베기), `chest`(상자 열기/먹기), `workshop`(수리/줍기), `bench`(앉기), `rail`(기대기/부르기), `dojo`(검 스탠스+콤보), `range`(권총 스탠스+사격), `spellcircle`(마법 스탠스), `graveyard`(좀비 기상), `stage`(춤), `throw`(투척), `push`(밀기), `drive`(운전), `lever`(상호작용)
- **수용 기준**: 각 구역에서 `interact`/`interact_alt` 입력 시 스켈레톤 포즈가 바뀌는 동작이 재생된다.

### FR-ML-062: 지속 상태(sticky) 구역 탈출
- **우선순위**: P1
- **설명**: 앉기·운전·밀기·나무베기·난간처럼 명시적으로 풀어야 하는 동작은 이동 입력만으로 풀리지 않고 지정된 키로만 해제된다.
- **수용 기준**: 앉은 상태에서 이동키를 눌러도 자세가 풀리지 않고, `E`를 눌러야 일어난다.

## 제약사항
- 구역 정의는 `scenes/stage/zone_manifest.gd`의 `ZONES` 테이블에 데이터로 모여 있다 — 구역을 추가/변경하려면 이 테이블, 해당 훈련장의 `ground.gd` 지형 빌더(로컬 배치), playground의 district 프롭 빌더를 손대고, 새 인터랙티브 id는 `player.gd`의 `_zone_interact` 분기도 추가한다([motion-lab-arch-zone-system](motion-lab-arch-zone-system)).
- 17개 존은 동작 패밀리별 훈련장 5종(`locomotion`/`traversal`/`combat`/`props`/`poses`)에 파티션된다 — 합집합 == 전체, 교집합 없음([motion-lab-adr-009-training-ground-scene-split](motion-lab-adr-009-training-ground-scene-split) · [motion-lab-arch-training-grounds](motion-lab-arch-training-grounds)). 통합 순회용 `playground.tscn`은 6개 지형 district(Hub/Locomotion/Parkour/Arena/Village/StateCorner)에 17존 전체를 담는다.
