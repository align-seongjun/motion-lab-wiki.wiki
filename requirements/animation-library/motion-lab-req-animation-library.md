# 애니메이션 라이브러리(UAL1/UAL2/커스텀)

## 개요
Quaternius의 Universal Animation Library(UAL)를 이동·전투·감정표현·상호작용 전반의 동작 원본으로 삼는다. 라이선스는 CC0([motion-lab-req-licensing](motion-lab-req-licensing)).

## 기능 요구사항

### FR-ML-010: 애니메이션 라이브러리 통합
- **우선순위**: P0
- **설명**: 애니메이션은 라이브러리 단위로 `blender/animations/*.blend`에서 관리하고 `.glb`로 내보낸다 — `ual1`(`ual1.blend`), `ual2`(`ual2.blend`), `custom`(`custom.blend`, UAL에 없는 동작). Godot에는 셋 다 `res://assets/animations/*.glb`를 `AnimationLibrary` importer(`ual*.glb.import` = `custom.glb.import`)로 임포트한다.
- **수용 기준**: 각 라이브러리의 애니메이션이 Godot의 `AnimationPlayer`에 이름 충돌 없이 로드되고, 코드는 `{라이브러리}/{클립}` 문자열(`ual1/Walk`, `custom/Hang`)로 참조한다.

### FR-ML-011: 애니메이션 전량 사용 보장
- **우선순위**: P1
- **설명**: 라이브러리에 들어있는 애니메이션은 캐릭터 컨트롤러 어딘가에서 반드시 쓰인다 — 죽은 에셋을 남기지 않는다.
- **수용 기준**: [motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사(`A_TPose` 기준 포즈 제외 전량 사용)를 통과한다.

## 동작 저작 분기

새 동작이 필요할 때, 저작 위치는 다음으로 정한다([motion-lab-adr-002-blender-authored-custom-motions](motion-lab-adr-002-blender-authored-custom-motions)):

| 상황 | 저작 위치 |
|------|-----------|
| UAL(`ual1`/`ual2`)에 이미 있는 동작 | 아무것도 만들지 않고 코드 딕셔너리(`STANCE_KEYS`·`EMOTE_KEYS` 등)에 `{라이브러리}/{클립}` 이름만 등록 |
| UAL에 없는 동작 | `blender/animations/custom.blend`에 `mannequin_f` 리그로 저작 → `custom.glb` 재익스포트 → 코드에 `custom/…`로 등록 |

- **저작 위치는 항상 Blender다.** Godot `.tres`에 직접 키를 찍지 않는다.
- 커스텀 동작은 UAL blend와 동일 구조로 만든다: 동작마다 동명 NLA 트랙으로 푸시다운. glTF 애니메이션 이름 = NLA 트랙 이름이 된다.
- **루프 동작은 클립 이름 끝에 `_Loop`를 붙인다**(예: `Hang_Loop`). Godot glTF 임포터가 `_Loop` 접미사를 떼고(→ 클립 `Hang`) 루프 플래그를 켠다. 코드에서는 `_Loop` 없는 이름으로 참조한다.
- "라이브러리에 있으면 코드 어딘가에서 반드시 쓴다"(FR-ML-011)는 `custom`에도 적용된다 — 별도 동작 목록 문서는 두지 않고, [헤드리스 커버리지 검사](motion-lab-req-validation)(FR-ML-072)를 "존재하는 클립"의 정본으로 삼는다.

## 제약사항
- 새 UAL 애니메이션을 추가로 들여올 때는 기존 이름 규칙(`Category_Detail` 형태, 예: `Sword_Regular_A`)을 따른다([motion-lab-req-asset-naming](motion-lab-req-asset-naming)).
