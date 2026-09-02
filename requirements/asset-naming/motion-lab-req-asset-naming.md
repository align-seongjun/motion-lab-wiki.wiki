# 에셋 네이밍 규칙

## 개요
Blender 원본과 Godot 파생물 사이에서 이름이 어긋나면 애니메이션이 조용히 안 맞물리므로(에러 없이 그냥 재생 안 됨), 네이밍을 고정 규칙으로 둔다.

## 기능 요구사항

### FR-ML-080: 캐릭터 파일명
- **우선순위**: P1
- **설명**: 캐릭터는 `{역할}_{성별}.blend` 형식(예: `mannequin_f`)을 따른다. Mesh2Motion 베이스로 교체된 신규 파일명은 이 규칙을 따르며 Phase 5 B3에서 확정한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
- **수용 기준**: `blender/characters/`와 `godot-test/assets/characters/`에서 확장자만 다르고 파일명(베이스네임)이 동일하다.

### FR-ML-081: 애니메이션 이름
- **우선순위**: P1
- **설명**: 애니메이션 클립 이름은 `Category_Detail` PascalCase 형식(예: `Sword_Regular_A`, `Climb_Wall`)을 따르고, 단일 라이브러리 접두 `m2m/`로 참조한다.
- **수용 기준**: 코드에서 애니메이션을 참조할 때 항상 `m2m/{애니메이션}` 형태 문자열을 쓴다.

## 제약사항
- `m2m` 병합 소스에서 온 애니메이션 이름은 원본(Quaternius·Mesh2Motion) 명명을 그대로 따르고 임의로 바꾸지 않는다 — 향후 upstream 갱신을 받을 때 이름이 어긋나지 않게 하기 위함.
