# 캐릭터 리깅

## 개요
Godot에서 UAL(Quaternius Universal Animation Library) 애니메이션을 그대로 재생할 수 있는 휴머노이드 베이스 리그를 Blender에서 관리한다.

## 기능 요구사항

### FR-ML-001: 여성 마네킹 베이스 리그
- **우선순위**: P0
- **설명**: `blender/characters/mannequin_f.blend`에 UAL 애니메이션 라이브러리와 호환되는 스켈레톤 구조를 가진 여성 마네킹 리그를 관리한다.
- **수용 기준**: glTF로 내보낸 뒤 Godot에서 `ual1`/`ual2` 라이브러리의 모든 애니메이션이 리타겟 없이 재생된다([motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사로 확인).

### FR-ML-002: 커스텀 포즈/애니메이션 확장
- **우선순위**: P1
- **설명**: UAL에 없는 동작(예: 매달리기 `custom/Hang`)은 같은 리그 위에서 직접 제작해 `custom.tres`로 별도 보관한다.
- **수용 기준**: 커스텀 애니메이션이 UAL 애니메이션과 같은 스켈레톤에서 이질감 없이 블렌딩된다.

## 제약사항
- 리그 변경(본 이름·계층 변경)은 UAL 전체 애니메이션 및 커스텀 애니메이션과의 호환성을 깨뜨릴 수 있으므로, 변경 시 [motion-lab-req-validation](motion-lab-req-validation)의 헤드리스 테스트로 회귀 여부를 확인한다.
