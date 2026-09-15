# 애니메이션 라이브러리(출처별 2개: `quaternius` + `m2m`)

## 개요
[Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)를 이동·전투·감정표현·상호작용 전반의 동작 원본으로 삼는다. 라이선스는 CC0([motion-lab-req-licensing](motion-lab-req-licensing)). 이전의 `ual1`/`ual2`/`custom` 3개 라이브러리는 폐지됐고([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)), 대신 **출처별 2개 라이브러리**로 재구성한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)):

| 라이브러리 | 출처 | 성격 |
|---|---|---|
| **`quaternius`** | `blender/animations/quaternius/*.blend` 82개 — Quaternius 팩에서 `extract-quaternius.py`로 1회 추출(프루닝·`_RM` 3개 root 베이크아웃 반영) → `quaternius.glb` | `m2m`과 동일 저작 모델. 추출 스크립트 재실행은 upstream 재동기화 시에만 ([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)) |
| **`m2m`** | `blender/animations/m2m/*.blend` — Mesh2Motion 자체 저작 클립 중 Quaternius 풀에 없는 것 → `m2m.glb`. 현재 `Reject`/`Sword_Attack_Air_Vertical`/`Rest_Pose`/`Ledge_Hang` + `Strafe_Left`/`Strafe_Right`/`Walk_Backwards` 7개 | 저작/추가 버킷. 가변 |
| **`locomotion`** (번들) | 위 두 풀에서 `clips.py` `BUNDLES["locomotion"]`가 고른 7클립(`Idle_A`·`Walk`·`Jog`·`Sprint` + strafe 3) → `addons/motion_lab/assets/locomotion.glb`. basic 프리셋이 싣는 애니 라이브러리(모듈 번들은 각 모듈이 `setup()` 에서 등록) | 코드 참조 `locomotion/{클립}`. 모듈이 늘면 `parkour.glb` 등 번들이 추가된다 ([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)) |

## 기능 요구사항

### FR-ML-010: 출처별 소스 + 모듈별 번들
- **우선순위**: P0
- **설명**: 소스는 출처별로 관리하고, 애드온이 싣는 것은 모듈별 번들 하나다([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline), [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)):
  - 풀 `assets/pool/quaternius.glb` — `blender/animations/quaternius/*.blend` 82개(팩에서 `extract-quaternius.py`로 추출, 프루닝·`_RM` 베이크아웃 반영됨)를 순회 append → `export_def_bones`로 export.
  - 풀 `assets/pool/m2m.glb` — `blender/animations/m2m/`의 M2M 클립별 저작 `.blend`(벤더 `combine-and-export.py` 패턴)를 append → 익스포터 샘플러가 deform 본으로 베이크 → export.
  - 번들 `addons/motion_lab/assets/<모듈>.glb` — `clips.py` `BUNDLES`가 고른 클립을 두 소스에서 합친다. M2M 클립은 팩 armature 위에서 사전 베이크해 형식을 통일한다.
  Godot의 `AnimationPlayer`에는 번들만 `libraries/<모듈>`로 얹는다. 풀은 애드온 밖 참고·정합성 비교용이다.
- **수용 기준**: 번들의 애니메이션이 `AnimationPlayer`에 로드되고 코드는 `{모듈}/{클립}` 문자열로 참조한다. 번들의 각 클립은 풀 원본과 본 트랙 수치가 일치한다(`tests/test_bundle_parity.gd`). 애드온 `assets/` 총 용량은 1.5 MB 이하.

### FR-ML-011: 애니메이션 전량 사용 보장
- **우선순위**: P1
- **설명**: 두 라이브러리에 들어있는 애니메이션은 캐릭터 컨트롤러 어딘가에서 반드시 쓰인다 — 죽은 에셋을 남기지 않는다. 이 때문에 Quaternius 팩·M2M 클립을 통째로 넣지 않고, 커버리지 감사로 참조되는 클립만 선별한다([motion-lab-plan-phase-5-coverage-audit](motion-lab-plan-phase-5-coverage-audit)).
- **수용 기준**: [motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사(`Rest_Pose` 기준 포즈 제외 전량 사용)를 통과한다.

## 동작 저작 분기

새 동작이 필요할 때, 저작 위치는 다음으로 정한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)):

| 상황 | 처리 |
|------|-----------|
| Quaternius 팩에 이미 있는 동작 | `extract-quaternius.py`가 이미 82개를 뽑아 `blender/animations/quaternius/`에 둠. 팩에서 더 필요하면 DROP 조정 후 재추출 + `clips.py` `QUATERNIUS`에 행 추가 + 커버리지 감사 매핑 + 쓰는 번들의 `BUNDLES`에 등록 → 번들 재빌드 → 코드에 `{모듈}/{클립}` 등록 |
| Quaternius 팩엔 없지만 M2M 자체 클립(`rigs/human/animation-human-*.blend`)에 있는 동작 | 해당 `.blend`를 `blender/animations/m2m/`에 복사·relink → `clips.py` `M2M`에 추가 + 쓰는 번들의 `BUNDLES`에 등록 → 번들 재빌드 → 코드에 `{모듈}/{클립}` 등록 (예: `Strafe_Left`) |
| 두 소스 어디에도 없는 동작 (현재 사례 없음) | Mesh2Motion `rig-human.blend` 컨트롤 릭을 Library Override로 링크 + Action Editor로 **클립당 `.blend` 1개**를 `blender/animations/m2m/`에 저작 → `clips.py` `M2M`·`BUNDLES`에 추가 → 번들 재빌드 → 코드에 `{모듈}/{클립}` 등록 |

- **저작 위치는 항상 Blender다.** Godot `.tres`에 직접 키를 찍지 않는다(ADR-002에서 계승).
- 자체 저작 클립은 현재 프로젝트에 **0개**다 — `custom/Hang`이 `m2m/Ledge_Hang`으로 대체됐다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). 저작이 다시 필요해지면 저작 리그는 Mesh2Motion `rig-human.blend`(deform 66본 + `DRV_*` 드라이버 + `CTRL_*`/`POLE_*` IK 컨트롤, UE식 네이밍, Rigify 아님)다.
- **루프 동작은 클립 이름 끝에 `_Loop`를 붙인다**. Godot glTF 임포터가 `_Loop` 접미사를 떼고 루프 플래그를 켠다. 코드에서는 `_Loop` 없는 이름으로 참조한다. 원본 클립 중 루프여야 하는데 접미사가 없는 것은 코드 측 `FORCE_LOOP` 테이블로 처리한다([motion-lab-req-validation](motion-lab-req-validation)).
- "라이브러리에 있으면 코드 어딘가에서 반드시 쓴다"(FR-ML-011)는 클립 선별 기준 그 자체다 — 별도 동작 목록 문서는 두지 않고, [헤드리스 커버리지 검사](motion-lab-req-validation)(FR-ML-072)를 "존재하는 클립"의 정본으로 삼는다.

## 제약사항
- 두 라이브러리에 새 Quaternius/M2M 클립을 추가로 들여올 때는 원본(Quaternius·Mesh2Motion) 명명을 그대로 따르고 임의로 바꾸지 않는다([motion-lab-req-asset-naming](motion-lab-req-asset-naming)) — 향후 upstream 갱신 시 이름이 어긋나지 않게 하기 위함. M2M 클립별 `.blend`의 공백 포함 액션명(`Rest Pose`·`Ledge Hang`)만 `Underscore_Case`로 정규화한다.
- Mesh2Motion 릭은 네이티브 root motion을 지원하지 않는다. Quaternius 팩에 `_RM` 변형만 있는 클립(`Shield_Dash`/`Sword_Dash`/`ClimbUp_1m`)은 root 트랙을 베이크아웃해 `quaternius` 라이브러리에 넣는다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
