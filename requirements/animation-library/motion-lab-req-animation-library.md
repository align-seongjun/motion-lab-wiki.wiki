# 애니메이션 라이브러리(UAL1/UAL2/커스텀)

## 개요
Quaternius의 Universal Animation Library(UAL)를 이동·전투·감정표현·상호작용 전반의 동작 원본으로 삼는다. 라이선스는 CC0([motion-lab-req-licensing](motion-lab-req-licensing)).

## 기능 요구사항

### FR-ML-010: UAL1/UAL2 라이브러리 통합
- **우선순위**: P0
- **설명**: `ual1`, `ual2` 두 애니메이션 라이브러리를 `blender/animations/ual1.blend`, `ual2.blend`로 관리하고, Godot에는 `AnimationLibrary` 단위(`ual1`, `ual2`, `custom`)로 임포트한다.
- **수용 기준**: 각 라이브러리의 애니메이션이 `res://assets/animations/*.glb`를 통해 Godot의 `AnimationPlayer`에 이름 충돌 없이 로드된다.

### FR-ML-011: 애니메이션 전량 사용 보장
- **우선순위**: P1
- **설명**: 라이브러리에 들어있는 애니메이션은 캐릭터 컨트롤러 어딘가에서 반드시 쓰인다 — 죽은 에셋을 남기지 않는다.
- **수용 기준**: [motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사(`A_TPose` 기준 포즈 제외 전량 사용)를 통과한다.

## 제약사항
- 새 UAL 애니메이션을 추가로 들여올 때는 기존 이름 규칙(`Category_Detail` 형태, 예: `Sword_Regular_A`)을 따른다([motion-lab-req-asset-naming](motion-lab-req-asset-naming)).
