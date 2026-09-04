# Phase 8 — 훈련장 씬 분리 (동작 패밀리별 전용 훈련장)

> 최초 작성일: 2026-09-04
> 근거: [ADR-009](motion-lab-adr-009-training-ground-scene-split)

## 목표

단일 `godot-test/scenes/playground.tscn`(130×120 그라운드 + 6 district)을,
**동작 패밀리별 전용 훈련장 씬**으로 분리한다. 각 훈련장은 단독 컴팩트 그라운드 +
그 패밀리의 지형·존만 갖고, 런타임 허브에서 씬 전환으로 오간다. 공통 인프라
(Player / HUD / 조명 / 환경 / 그라운드)는 상속 씬 베이스로 공유한다.

사용자 체감 동작·존 계약은 **변하지 않는다** — 17개 존 id·메타·그룹·`play_hit()`
전부 유지. [Phase 6](motion-lab-plan-phase-6)의 `run.sh` 게이트가 회귀 안전망이고,
신규 `test_training_grounds.gd`가 존 파티션을 강제한다.

## 선행 관계

- [Phase 7](motion-lab-plan-phase-7) 머지 완료 전제(godot `main@798f61b`). `run.sh`
  게이트 green이 기준선.
- `playground.tscn` / `stage.gd` district 빌더 / `test_playground.gd` /
  `test_stage.gd`는 **유지**한다(리네이밍 정합만). 통합 테스트장 재구성은 후속.
- `player.gd` 및 FSM 상태 클래스 불변 — 존 메타 `{id, title, e?, q?}`,
  `pushable`/`cart` 그룹, `play_hit()` 계약 유지.
- 클립 이음매 실수정(마일스톤 `클립 품질`, godot #7~#9)과 독립. `clip_metrics.json`
  golden을 바꾸지 않는다.

## 범위

**In**
- `scenes/stage/stage_kit.gd` 신설 — `stage.gd` 조립 헬퍼 static 추출, 양쪽 공유
- `scenes/stage/zone_manifest.gd` 확장 — `district`→`ground`, `GROUNDS` 레지스트리,
  `zones_for`/`ground_ids`, `ANCHORS` 로컬 좌표 재실측
- `scenes/training/training_ground.tscn` 상속 씬 베이스 + `scenes/training/ground.gd`
- 훈련장 5종 씬 + 패밀리 지형 빌더 (`locomotion`/`traversal`/`combat`/`props`/`poses`)
- `scenes/training/hub.tscn` + `hud.gd` 훈련장 메뉴 + `ground_hub` 입력 액션 +
  `main_scene` → `hub.tscn`
- `tests/test_training_grounds.gd` + `run.sh` 등록
- 위키 개정 — ADR-009, `arch-zone-system`/신규 `arch-training-grounds`/
  `arch-test-harness`, `req-interaction-zones`, glossary, 통합 스냅샷, setup

**Out**
- `playground.tscn` 레이아웃/`stage.gd` district 빌더 로직 변경 (헬퍼 위임만)
- `test_playground.gd` 로직 변경 (리네이밍 정합만)
- `player.gd` 존 핸들러·FSM 변경
- 클립 인스펙터, `.glb` 에셋, 클립 배선, 전환 곡선 감(感) 조정
- 존 목록 증감 (17 id 전부 유지)

## 작업 항목

### 8-1. 결정 문서 (`motion-lab-wiki`, main 직접 커밋 — 구현 전 선행)

- [x] [ADR-009](motion-lab-adr-009-training-ground-scene-split) 작성 + `adr-index`
  (ADR-006 레이아웃 부분 개정 주석) + 이 계획 문서 + `plan-index`/`_Sidebar`

### 8-2 ~ 8-11. 코드 (`motion-lab-godot`, 브랜치 `feat/phase-8-training-grounds`)

- [x] 8-2. `StageKit` 추출 — `scenes/stage/stage_kit.gd`, `stage.gd`가 이를 호출.
  동작 불변, `test_stage`/`test_playground` green.
- [x] 8-3. `ZoneManifest` 확장 — `district`→`ground` 리네이밍, `GROUNDS` 레지스트리,
  `zones_for`/`ground_ids`. `stage.gd`·`test_stage.gd` 정합 갱신, green.
- [x] 8-4. 상속 씬 베이스 — `training_ground.tscn` + `ground.gd`(`ground_id` export,
  그라운드 평면 + `zones_for` 순회 + 지형 빌더 stub). 부팅 스모크.
- [x] 8-5. `locomotion` 훈련장 — 평지/경사/0.3·0.6·0.9 계단/커브/거리마커/질주레인/
  슬라이드램프/수영웅덩이/밀기상자. `water`·`push` 존, `pushable` 그룹. 슬라이드 앵커 실측.
- [x] 8-6. `traversal` 훈련장 — 0.6→1.2→2.2→얇은 벽→낙하대→점프대+착지대 +
  `trampoline` 존. `parkour_step`/`mantle`/`hang`/`vault` 앵커 재실측.
- [x] 8-7. `combat` 훈련장 — 링+더미 3+무기 거치대+사격 레인+마법진 +
  `dojo`/`range`/`spellcircle` 존. `dojo_dummy` 앵커 재실측.
- [x] 8-8. `props` 훈련장 — 레버+밭+나무+보물상자+작업대+카트+던지기 +
  `lever`/`farm`/`tree`/`chest`/`workshop`/`drive`/`throw` 존. `cart` 그룹.
- [x] 8-9. `poses` 훈련장 — 벤치+난간+무덤가+무대+감정표현 보드+웅크리기 패드 +
  `bench`/`rail`/`graveyard`/`stage` 존.
- [x] 8-10. 런타임 허브 — `hub.tscn`(포털 5) + `hud.gd` 훈련장 메뉴 + `ground_hub`
  입력 액션 + `change_scene_to_file` 왕복. `main_scene` → `hub.tscn`.
- [x] 8-11. 통합 테스트 — `tests/test_training_grounds.gd`(존 파티션·아래 바닥·앵커
  바닥·`pushable`/`cart` 그룹·더미 `play_hit`·`Player`/`HUD` 노드) + `run.sh` 등록.

### 8-12. 문서 마감 (`motion-lab-wiki`, 코드 머지 후 · 제자리 편집)

- [x] architecture — `arch-zone-system`(GROUNDS + 상속 씬 + 파티션 제약), 신규
  `arch-training-grounds`, `arch-test-harness`(스크립트 6종), `architecture-index`
- [x] requirements — `req-interaction-zones`(훈련장 파티션 기준으로), `requirements-index`
- [x] ADR — `adr-index`에서 ADR-006 상태를 "Accepted (레이아웃은 [ADR-009]로 분리)"로,
  ADR-009 Accepted 확정
- [x] glossary(훈련장 / `GROUNDS` / 상속 씬 베이스 / `StageKit`), 통합 스냅샷
  (`motion-lab-architecture.md` zone-system/test-harness 절), `setup` 실행 명령
- [x] `plan-index`·`motion-lab-plan.md`·`plan-overview` + 이 문서 확정
- [x] `progress.md` 대응 `[x]` + 커밋 해시 — PR 머지 후 최종화

## 완료 기준

`bash godot-test/tests/run.sh` 종료 코드 0 + allowlist 밖 WARNING/ERROR 없음
(= 골든패스 fails 0, `test_training_grounds` 통과: 5 훈련장 부팅 + 존 파티션
∪==17·교집합 ∅ + 존/앵커 아래 바닥 + 그룹·더미·노드, `playground.tscn` 회귀 없음).

남은 것: 사용자 육안 패스 — `hub.tscn`에서 각 훈련장 전환 → 패밀리 동작 순회
(locomotion 경사/계단 발고정·질주·슬라이드·수영·밀기 / traversal 걸어오름→매달리기→
넘기→점프대 / combat 스탠스별 콤보·더미 피격·조준 / props 각 존 [E]/[Q] /
poses 앉기·기대기·감정표현 8종·구르기·웅크리기) → 허브 복귀 + 위키 활성 문서 정합.

## 리스크

- **`ANCHORS` 로컬 재실측** — 파쿠르가 가장 강결합. 8-6에서 훈련장 지형을 원점 기준
  배치 후 `parkour_*` 좌표를 다시 측정. `test_playground.gd`는 옛 `playground.tscn`
  좌표를 계속 쓰므로 `ANCHORS`를 훈련장용으로 바꾸면 `test_playground`가 깨진다 →
  `ANCHORS`(playground용, 유지) + `GROUND_ANCHORS`(훈련장용, 신규) 분리 검토(8-3/8-6).
- **상속 씬 + 런타임 생성 혼합** — 베이스 씬에 Player/HUD는 노드로 두고 지형만
  `ground.gd`가 런타임 생성. 상속 씬에서 export 오버라이드가 `_ready` 순서에
  걸리지 않는지 8-4 스모크로 확인.
- **씬 전환 시 입력/마우스 캡처 상태** — `change_scene_to_file` 왕복에서
  `CameraRig`의 마우스 캡처가 리셋되는지(F1 인스펙터 왕복과 동일 패턴이므로 낮음).
- **`playground.tscn` 회귀** — `district`→`ground` 리네이밍이 `stage.gd`/`test_stage`
  양쪽에 반영돼야 하고, 8-2/8-3 각 커밋에서 `run.sh` green을 확인.
