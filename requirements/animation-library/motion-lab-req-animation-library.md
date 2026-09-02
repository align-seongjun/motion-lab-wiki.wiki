# 애니메이션 라이브러리(m2m 단일)

## 개요
[Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)의 Quaternius human 애니 팩 + Mesh2Motion 추가 클립을 병합한 **단일 애니메이션 라이브러리 `m2m`**를 이동·전투·감정표현·상호작용 전반의 동작 원본으로 삼는다. 라이선스는 CC0([motion-lab-req-licensing](motion-lab-req-licensing)). 이전의 `ual1`/`ual2`/`custom` 3개 라이브러리는 폐지됐다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).

## 기능 요구사항

### FR-ML-010: 단일 애니메이션 라이브러리
- **우선순위**: P0
- **설명**: 애니메이션은 `blender/animations/`의 클립별 저작 `.blend`(벤더링 소스 포함, [motion-lab-req-export-pipeline](motion-lab-req-export-pipeline))를 `python-scripts/combine-and-export.py`로 병합해 **단일 `.glb` 하나**로 내보낸다. Godot에는 `res://assets/animations/m2m.glb`를 `AnimationLibrary` importer로 라이브러리 1개만 임포트한다.
- **수용 기준**: 병합된 라이브러리의 애니메이션이 Godot의 `AnimationPlayer`에 이름 충돌 없이 로드되고, 코드는 `m2m/{클립}` 문자열(`m2m/Walk`, `m2m/Climb_Wall`)로 참조한다.

### FR-ML-011: 애니메이션 전량 사용 보장
- **우선순위**: P1
- **설명**: 라이브러리에 들어있는 애니메이션은 캐릭터 컨트롤러 어딘가에서 반드시 쓰인다 — 죽은 에셋을 남기지 않는다. 이 때문에 Quaternius 팩·M2M 추가 클립을 통째로 병합하지 않고, 커버리지 감사로 참조되는 클립만 선별해 병합한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source) "커버리지 갭").
- **수용 기준**: [motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사(`Rest_Pose` 기준 포즈 제외 전량 사용)를 통과한다.

## 동작 저작 분기

새 동작이 필요할 때, 저작 위치는 다음으로 정한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)):

| 상황 | 저작 위치 |
|------|-----------|
| `m2m` 병합 소스(Quaternius 팩·M2M 추가 클립)에 이미 있는 동작 | 아무것도 만들지 않고 커버리지 감사 매핑에 추가해 병합 대상에 포함 + 코드 딕셔너리(`STANCE_KEYS`·`EMOTE_KEYS` 등)에 `m2m/{클립}` 이름만 등록 |
| 병합 소스 어디에도 없는 동작 | Mesh2Motion `rig-human.blend`(수제 컨트롤 릭)를 Library Override로 링크 + Action Editor로 **클립당 `.blend` 1개**를 저작(`DRV_*`/`CTRL_*` 회전 키프레임 + hip 위치 키프레임만) → `combine-and-export.py` 병합 대상에 추가 → 코드에 `m2m/…`로 등록 |

- **저작 위치는 항상 Blender다.** Godot `.tres`에 직접 키를 찍지 않는다(ADR-002에서 계승).
- 저작 리그는 Mesh2Motion `rig-human.blend`(deform 66본 + `DRV_*` 드라이버 + `CTRL_*`/`POLE_*` IK 컨트롤, UE식 네이밍, Rigify 아님)다. `mannequin_f`(UE식 65본)로 저작하던 ADR-002의 메커니즘은 폐지됐다.
- **루프 동작은 클립 이름 끝에 `_Loop`를 붙인다**(예: `Hang_Loop`). Godot glTF 임포터가 `_Loop` 접미사를 떼고(→ 클립 `Hang`) 루프 플래그를 켠다. 코드에서는 `_Loop` 없는 이름으로 참조한다. M2M 원본 클립 중 루프여야 하는데 접미사가 없는 것은 코드 측 `FORCE_LOOP` 테이블로 처리한다([motion-lab-req-validation](motion-lab-req-validation)).
- "라이브러리에 있으면 코드 어딘가에서 반드시 쓴다"(FR-ML-011)는 병합 대상 선별 기준 그 자체다 — 별도 동작 목록 문서는 두지 않고, [헤드리스 커버리지 검사](motion-lab-req-validation)(FR-ML-072)를 "존재하는 클립"의 정본으로 삼는다.

## 제약사항
- 병합 소스에 새 Quaternius/M2M 클립을 추가로 들여올 때는 원본(Quaternius·Mesh2Motion) 명명을 그대로 따르고 임의로 바꾸지 않는다([motion-lab-req-asset-naming](motion-lab-req-asset-naming)) — 향후 upstream 갱신 시 이름이 어긋나지 않게 하기 위함.
- Mesh2Motion 릭은 네이티브 root motion을 지원하지 않는다. `_RM` 변형만 있는 클립(`Shield_Dash`/`Sword_Dash`/`ClimbUp_1m`)은 root 트랙을 베이크아웃해 사용한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
