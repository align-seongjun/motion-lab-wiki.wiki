# 에셋 네이밍 규칙

## 개요
Blender 원본과 Godot 파생물 사이에서 이름이 어긋나면 애니메이션이 조용히 안 맞물리므로(에러 없이 그냥 재생 안 됨), 네이밍을 고정 규칙으로 둔다.

## 기능 요구사항

### FR-ML-080: 캐릭터 파일명
- **우선순위**: P1
- **설명**: Godot에 반영되는 게임 캐릭터 파일은 `{역할}_{성별}` 형식(예: `mannequin_f`)을 따른다. 단, Blender 쪽 **저작·링크 타겟 릭**은 벤더 원본명(`rig-human`)을 이어받아 파생 표식을 붙인 `blender/characters/rig-human-v2.blend`로 둔다(M2M 클립 `.blend`가 이 파일을 Library Override로 링크하므로 벤더 트리의 `rig-human.blend`과 대응 이름을 유지) — Phase 5 B3에서 확정. 게임 캐릭터 export 파일명은 Phase 5 C2에서 확정한다.
- **수용 기준**: `godot-test/assets/characters/`의 캐릭터 `.glb`와 그 export 원본 `.blend`가 확장자만 다르고 베이스네임이 동일하다.

### FR-ML-081: 애니메이션 이름
- **우선순위**: P1
- **설명**: 애니메이션 클립 이름은 `Category_Detail` PascalCase 형식(예: `Sword_Regular_A`, `Climb_Wall`)을 따르고, 출처별 라이브러리 접두 `quaternius/` 또는 `m2m/`로 참조한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)).
- **수용 기준**: 코드에서 애니메이션을 참조할 때 항상 `quaternius/{애니메이션}` 또는 `m2m/{애니메이션}` 형태 문자열을 쓴다.

## 제약사항
- 두 라이브러리에 들어가는 애니메이션 이름은 원본(Quaternius·Mesh2Motion) 명명을 그대로 따르고 임의로 바꾸지 않는다 — 향후 upstream 갱신을 받을 때 이름이 어긋나지 않게 하기 위함. 공백이 든 M2M 액션명(`Rest Pose`·`Ledge Hang`)만 `Underscore_Case`로 정규화한다.
