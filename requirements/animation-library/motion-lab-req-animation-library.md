# 애니메이션 라이브러리(출처별 2개: `quaternius` + `m2m`)

## 개요
[Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)를 이동·전투·감정표현·상호작용 전반의 동작 원본으로 삼는다. 라이선스는 CC0([motion-lab-req-licensing](motion-lab-req-licensing)). 이전의 `ual1`/`ual2`/`custom` 3개 라이브러리는 폐지됐고([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)), 대신 **출처별 2개 라이브러리**로 재구성한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)):

| 라이브러리 | 출처 | 성격 |
|---|---|---|
| **`quaternius`** | 벤더링된 Quaternius human 팩(`Quaternius-human-packs.blend`) 풀에서 참조 클립만 프루닝 + `_RM` 3개 root 베이크아웃 → `quaternius.glb` | 벤더 스냅샷. 한 번 빌드 후 사실상 동결 |
| **`m2m`** | Mesh2Motion 자체 저작 클립(`rigs/human/animation-human-*.blend`) 중 Quaternius 풀에 없는 것 → `m2m.glb`. 현재 `Reject`/`Sword_Attack_Air_Vertical`/`Rest_Pose`/`Ledge_Hang` 4개, Phase 5 C8에서 parkour 클립 추가 | 저작/추가 버킷. 가변 |

## 기능 요구사항

### FR-ML-010: 출처별 2개 애니메이션 라이브러리
- **우선순위**: P0
- **설명**: 애니메이션은 두 갈래로 빌드한다([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)):
  - `quaternius.glb` — `blender/vendor/mesh2motion/CC0-packs/Quaternius/Quaternius-human-packs.blend`에서 참조되지 않는 액션을 제거하고 `_RM` 3개의 root 트랙을 베이크아웃한 뒤 `export_def_bones`로 export. 단일 소스라 커스텀 병합 없음.
  - `m2m.glb` — `blender/animations/`의 M2M 클립별 저작 `.blend`(벤더 `combine-and-export.py` 패턴)를 append → 익스포터 샘플러가 deform 본으로 베이크 → export.
  Godot에는 `res://assets/animations/{quaternius,m2m}.glb`를 `AnimationLibrary` importer로 **2개** 임포트한다.
- **수용 기준**: 두 라이브러리의 애니메이션이 Godot의 `AnimationPlayer`에 이름 충돌 없이 로드되고, 코드는 `quaternius/{클립}`·`m2m/{클립}` 문자열로 참조한다.

### FR-ML-011: 애니메이션 전량 사용 보장
- **우선순위**: P1
- **설명**: 두 라이브러리에 들어있는 애니메이션은 캐릭터 컨트롤러 어딘가에서 반드시 쓰인다 — 죽은 에셋을 남기지 않는다. 이 때문에 Quaternius 팩·M2M 클립을 통째로 넣지 않고, 커버리지 감사로 참조되는 클립만 선별한다([motion-lab-plan-phase-5-coverage-audit](motion-lab-plan-phase-5-coverage-audit)).
- **수용 기준**: [motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사(`Rest_Pose` 기준 포즈 제외 전량 사용)를 통과한다.

## 동작 저작 분기

새 동작이 필요할 때, 저작 위치는 다음으로 정한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)):

| 상황 | 처리 |
|------|-----------|
| Quaternius 팩에 이미 있는 동작 | `quaternius.glb` 빌드의 프루닝 화이트리스트에 추가 + 커버리지 감사 매핑 + 코드 딕셔너리에 `quaternius/{클립}` 등록 |
| Quaternius 팩엔 없지만 M2M 자체 클립(`rigs/human/animation-human-*.blend`)에 있는 동작 | 해당 `.blend`를 `blender/animations/`에 복사·relink → `m2m.glb` 빌드 대상에 추가 + 코드에 `m2m/{클립}` 등록 (예: `Ledge_Hang`) |
| 두 소스 어디에도 없는 동작 (현재 사례 없음) | Mesh2Motion `rig-human.blend` 컨트롤 릭을 Library Override로 링크 + Action Editor로 **클립당 `.blend` 1개**를 `blender/animations/`에 저작 → `m2m.glb` 빌드 대상에 추가 → 코드에 `m2m/{클립}` 등록 |

- **저작 위치는 항상 Blender다.** Godot `.tres`에 직접 키를 찍지 않는다(ADR-002에서 계승).
- 자체 저작 클립은 현재 프로젝트에 **0개**다 — `custom/Hang`이 `m2m/Ledge_Hang`으로 대체됐다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). 저작이 다시 필요해지면 저작 리그는 Mesh2Motion `rig-human.blend`(deform 66본 + `DRV_*` 드라이버 + `CTRL_*`/`POLE_*` IK 컨트롤, UE식 네이밍, Rigify 아님)다.
- **루프 동작은 클립 이름 끝에 `_Loop`를 붙인다**. Godot glTF 임포터가 `_Loop` 접미사를 떼고 루프 플래그를 켠다. 코드에서는 `_Loop` 없는 이름으로 참조한다. 원본 클립 중 루프여야 하는데 접미사가 없는 것은 코드 측 `FORCE_LOOP` 테이블로 처리한다([motion-lab-req-validation](motion-lab-req-validation)).
- "라이브러리에 있으면 코드 어딘가에서 반드시 쓴다"(FR-ML-011)는 클립 선별 기준 그 자체다 — 별도 동작 목록 문서는 두지 않고, [헤드리스 커버리지 검사](motion-lab-req-validation)(FR-ML-072)를 "존재하는 클립"의 정본으로 삼는다.

## 제약사항
- 두 라이브러리에 새 Quaternius/M2M 클립을 추가로 들여올 때는 원본(Quaternius·Mesh2Motion) 명명을 그대로 따르고 임의로 바꾸지 않는다([motion-lab-req-asset-naming](motion-lab-req-asset-naming)) — 향후 upstream 갱신 시 이름이 어긋나지 않게 하기 위함. M2M 클립별 `.blend`의 공백 포함 액션명(`Rest Pose`·`Ledge Hang`)만 `Underscore_Case`로 정규화한다.
- Mesh2Motion 릭은 네이티브 root motion을 지원하지 않는다. Quaternius 팩에 `_RM` 변형만 있는 클립(`Shield_Dash`/`Sword_Dash`/`ClimbUp_1m`)은 root 트랙을 베이크아웃해 `quaternius` 라이브러리에 넣는다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
