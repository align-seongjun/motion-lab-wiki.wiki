# 에셋 네이밍 규칙

## 개요
Blender 원본과 Godot 파생물 사이에서 이름이 어긋나면 애니메이션이 조용히 안 맞물리므로(에러 없이 그냥 재생 안 됨), 네이밍을 고정 규칙으로 둔다.

## 기능 요구사항

### FR-ML-080: 캐릭터 파일명
- **우선순위**: P1
- **설명**: 캐릭터의 Blender 저작 원본과 Godot export 산출물은 **베이스네임을 통일**한다 — 현재 `blender/characters/mannequin.blend` ↔ `godot-test/assets/characters/mannequin.glb`. 이 `.blend`는 벤더 `rig-human.blend`의 파생 카피이고 M2M 클립 `.blend`가 Library Override로 링크하는 타겟이기도 하다(대응 관계는 `blender/PIPELINE.md`에 명기). Phase 5 C2에서 `mannequin`으로 확정, C12에서 `rig-human-v2.blend` → `mannequin.blend` 리네임.
- **수용 기준**: `godot-test/assets/characters/`의 캐릭터 `.glb`와 그 export 원본 `.blend`가 확장자만 다르고 베이스네임이 동일하다.

### FR-ML-081: 애니메이션 이름
- **우선순위**: P1
- **설명**: 애니메이션 클립 이름은 `Category_Detail` PascalCase 형식(예: `Sword_Regular_A`, `Climb_Wall`)을 따르고, 코드는 **tier 번들 접두** `{tier}/`(예: `basic/Walk`)로 참조한다([motion-lab-adr-016-tier-scoped-animation-bundles](motion-lab-adr-016-tier-scoped-animation-bundles)). 출처(`quaternius`/`m2m`)는 빌드 스크립트의 클립 표에만 있고 참조 이름에 나오지 않는다 — 어떤 클립을 다른 출처 것으로 갈아끼워도 참조는 그대로다. (2026-09-10 개정 — 이전엔 출처별 접두 `quaternius/`·`m2m/`, [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries).)
- **수용 기준**: 코드에서 애니메이션을 참조할 때 항상 `{tier}/{애니메이션}` 형태 문자열을 쓴다. 출처 이름이 참조 문자열에 나타나지 않는다.

## 제약사항
- 두 라이브러리에 들어가는 애니메이션 **클립 이름**(glb 내부, 코드 참조값)은 원본(Quaternius·Mesh2Motion) 명명을 그대로 따르고 임의로 바꾸지 않는다 — 향후 upstream 갱신을 받을 때 이름이 어긋나지 않게 하기 위함. 공백이 든 M2M 액션명(`Rest Pose`·`Ledge Hang`)만 `Underscore_Case`로 정규화한다.
- 단, `blender/animations/`의 클립 **작업본 파일**은 프로젝트 규칙으로 정리한다 — **출처는 디렉토리**(`animations/m2m/`, `animations/quaternius/`), 클립명은 파일명(kebab-case, 접두사 없음): `animations/m2m/reject.blend`, `animations/quaternius/crouch-walk.blend`. 벤더/팩 원본명과의 대응은 `blender/PIPELINE.md`·`build-*.py`의 `CLIPS` 테이블에 있다. (파일명만 정리, glb 내부 클립 이름은 위 규칙대로 원본 유지)
