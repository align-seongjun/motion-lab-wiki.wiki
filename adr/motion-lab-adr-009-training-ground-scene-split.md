# ADR-009: 검증 세트장을 동작 패밀리별 훈련장 씬으로 분리

> 최초 작성일: 2026-09-04
> 상태: Accepted

## 배경

[Phase 6](motion-lab-plan-phase-6)이 만든 검증 세트장은 **단일
`godot-test/scenes/playground.tscn`** 하나다. 130×120 그라운드 한 장 위에
6개 district(Hub / Locomotion / Parkour / Arena / Village / StateCorner)를 좌표
오프셋으로 흩어 놓고, 배치는 [ADR-006](motion-lab-adr-006-data-driven-zone-manifest)의
`ZoneManifest.ZONES` 단일 테이블이 정본이며 `stage.gd`가 그 테이블을 순회해 씬을 세운다.

[Phase 7](motion-lab-plan-phase-7)로 `player.gd` 조작 로직이 이동모드 FSM +
컴포넌트로 정리됐고, 이제 **동작·상호작용을 다듬는 단계**로 들어간다. 그런데 한
맵에 17개 존과 6개 district 지형이 전부 몰려 있으면:

- 특정 동작 그룹(등반만, 전투만, 앉기·기대기만)을 **격리해서 반복 테스트**하려면
  매번 캐릭터를 그 district까지 걸어 보내야 한다.
- 지형이 서로 붙어 있어 한 동작을 튜닝하다 옆 district 지오메트리에 걸리는 노이즈가
  섞인다.
- district 경계가 "검증 목적 묶음"이라고 주석에 적혀 있을 뿐, 씬·테스트 수준에서는
  하나의 공간이라 그 묶음이 강제되지 않는다.

## 결정

검증 세트장을 **동작 패밀리별 전용 훈련장 씬**으로 분리한다. 각 훈련장은 자기만의
**단독 컴팩트 그라운드**를 갖고, 그 패밀리의 지형·존만 담는다.

### 훈련장 5종 + 허브

| 훈련장 (`ground` id) | 패밀리 | 존 |
|---|---|---|
| `locomotion` | 지상 이동·수영 (LocomotionState, SlideState, 스탠스별 보행/질주, 수영) | `water`, `push` |
| `traversal` | 공중·등반 (AirborneState, ClimbState, HangState, 점프) | `trampoline` |
| `combat` | 전투 (Combat 컴포넌트, ComboState, 조준, 더미 피격) | `dojo`, `range`, `spellcircle` |
| `props` | 오브젝트 상호작용 (InteractionState push/drive/chop, 단발 조작 클립) | `lever`, `farm`, `tree`, `chest`, `workshop`, `drive`, `throw` |
| `poses` | 고정 포즈·감정표현·상태 (InteractionState sit/rail, 감정표현 8종, 구르기, 웅크리기) | `bench`, `rail`, `graveyard`, `stage` |
| `hub` | 훈련장 전환 허브 (지형/존 없음) | — |

17개 존을 5개 훈련장에 **파티션**한다(2+1+3+7+4=17, 교집합 없음). 기존 Village
11존은 성격별로 `props`(오브젝트 조작)와 `poses`(고정 포즈)로 나눈다. Hub의 lever는
`props`, StateCorner의 감정표현 보드·웅크리기 패드는 `poses`로 흡수한다.

### `ZoneManifest` 확장 (ADR-006 계승·개정)

ADR-006의 "세트장과 테스트가 한 테이블을 읽어 어긋날 수 없다" 원칙은 **유지**한다.
바뀌는 것:

- `ZONES` 각 행의 `"district"` 키 → `"ground"` 키(값은 훈련장 id).
- 신규 `const GROUNDS: Dictionary` — 훈련장당 `{title, scene, size, spawn}`.
- 신규 static `zones_for(ground)` / `ground_ids()`.
- `ANCHORS`(파쿠르·도장 테스트 훅 좌표)는 각 훈련장이 지형을 **로컬 원점 기준으로
  재배치**하므로 새 좌표로 실측 갱신.

### 상속 씬 베이스

`scenes/training/training_ground.tscn` — `playground.tscn`의 공통부
(WorldEnvironment / DirectionalLight3D / Player / HUD / Ground 노드)만 추출한
베이스. 훈련장 5종 + 허브는 이 씬을 **Godot 상속 씬**으로 파생해 `Ground.ground_id`
export와 Player 스폰 transform만 오버라이드한다. `stage.gd`의 조립 헬퍼
(`_box`/`_cylinder`/`_sign`/`_zone`/`_spawn_dummy` + 색상 상수)는
`scenes/stage/stage_kit.gd`(`class_name StageKit`) static 유틸로 추출해
기존 `stage.gd`와 새 `ground.gd`가 공유한다(헬퍼 중복 없음).

### 런타임 허브

`scenes/training/hub.tscn`에서 `GROUNDS`를 순회해 라벨 포털을 세우고, 포털 진입 또는
HUD 메뉴 선택으로 `get_tree().change_scene_to_file()` 한다(클립 인스펙터 `F1` 왕복
패턴 재사용). 새 입력 액션 `ground_hub`로 어느 훈련장에서든 허브로 복귀한다.
`application/run/main_scene`은 `hub.tscn`으로 바꾼다.

### 범위 밖 (이번에 건드리지 않음)

- `playground.tscn`과 그 `stage.gd` district 빌더 로직 — 유지. 후속에서 "강화된
  통합 테스트장"으로 재구성 예정(별도 결정). T이번은 `stage.gd`가 `StageKit`를
  호출하도록만 바꾼다.
- `tests/test_playground.gd` / `tests/test_stage.gd` — `playground.tscn` 대상으로
  유지(`district`→`ground` 리네이밍 정합만).
- `player.gd` 및 FSM 상태 클래스 — 존 메타 계약 `{id, title, e?, q?}`,
  `pushable`/`cart` 그룹, `play_hit()` 계약 불변.
- 클립 인스펙터, `.glb` 에셋, 클립 배선, 전환 곡선 감(感) 조정.

## 근거

- 동작 패밀리별로 씬이 갈리면 특정 그룹을 F6 하나로 격리 검증할 수 있다 — 세트장이
  "동작을 다듬는 작업대"가 된다.
- 컴팩트 그라운드라 지형이 서로 간섭하지 않고, 각 훈련장의 지오메트리가 그 패밀리
  검증에 필요한 최소로 좁혀진다.
- 존 파티션을 `ZoneManifest`가 데이터로 강제하고 `test_training_grounds.gd`가
  "∪ == 전체 id, 교집합 ∅"를 단언하므로, 존을 잘못된 훈련장에 넣거나 빠뜨리면 즉시
  실패한다(ADR-006의 "한 테이블" 이점 유지).
- 상속 씬 베이스로 공통 인프라가 한 곳이라, 훈련장을 추가해도 조명·환경·Player
  배선을 다시 안 짠다.
- district를 이미 "검증 목적 묶음"으로 설계했으므로(Phase 6), 패밀리 재편은 그
  의도를 씬 경계로 승격하는 것이다.

## 트레이드오프

- 씬·스크립트 표면이 늘어난다(베이스 1 + 훈련장 5 + 허브 1 + `ground.gd` +
  `stage_kit.gd` + 패밀리 지형 빌더 5 + 통합 테스트 1). 게임플레이 가치가 아니라
  검증 편의를 위한 확장이다(이 프로젝트는 검증이 존재 이유이므로 수용).
- `playground.tscn`과 훈련장 씬이 당분간 **공존**하며 지형 코드가 갈라져 있다
  (`stage.gd`의 `_district_*` vs `ground.gd`의 `_terrain_*`). `StageKit` 공유로
  헬퍼 중복은 없지만 지형 배치 리터럴은 두 벌이다 — `playground.tscn` 재구성 후속에서
  정리한다.
- `ANCHORS` 좌표를 훈련장 로컬로 다시 실측해야 한다(파쿠르가 가장 강결합).
- 훈련장 간 이동에 씬 전환 로딩이 끼어, 연속 동선 전체(예: 이동→파쿠르→전투를 끊김
  없이)를 한 번에 보는 검증은 `playground.tscn` 또는 후속 통합 테스트장 몫으로 남는다.

## 번복 조건

- 훈련장이 3개 이하로 줄거나(패밀리 경계가 흐려짐) 반대로 훈련장마다 고유 스크립트
  로직이 붙기 시작하면, 상속 씬 베이스 + `ground_id` export 방식이 과한지 재검토한다.
- `playground.tscn` 통합 테스트장 재구성이 훈련장 씬을 인스턴스로 조합하는 형태로
  가면, 이 ADR의 "공존·지형 코드 두 벌" 트레이드오프는 해소되고 `stage.gd`는 폐지된다
  — 그 시점에 새 ADR로 기록한다.
