# Blender-Godot 익스포트 파이프라인

## 개요
Blender가 원본(source of truth)이고, Godot 쪽 `.glb`는 항상 Blender에서 재생성 가능한 파생물이다.

## 기능 요구사항

### FR-ML-020: glTF 익스포트
- **우선순위**: P0
- **설명**: `blender/characters/mannequin.blend`는 glTF Binary(`.glb`)로 내보내 `godot-test/addons/motion_lab/assets/mannequin.glb`에 직접 쓴다. 애니메이션은 출처별 소스에서 두 층으로 빌드한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries), [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)):
  - 풀 `godot-test/assets/pool/quaternius.glb` — `blender/animations/quaternius/*.blend` 82개(팩에서 `extract-quaternius.py`로 1회 추출, 프루닝·`_RM` 베이크아웃 반영)를 순회 append 후 export ([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files))
  - 풀 `godot-test/assets/pool/m2m.glb` — `blender/animations/m2m/`의 M2M 클립별 `.blend`를 벤더 `python-scripts/combine-and-export.py` 패턴으로 병합 export
  - 번들 `godot-test/addons/motion_lab/assets/<tier>.glb` — `build-bundle.py -- <tier>`가 `clips.py` `TIERS`의 클립을 두 소스에서 골라 합친다(M2M 클립은 팩 armature 위에서 사전 베이크). 애드온이 싣는 것은 이것뿐이다
- **수용 기준**: 내보낸 두 `.glb`를 Godot이 재임포트해도 스켈레톤 계층·애니메이션 이름이 그대로 유지된다.

### FR-ML-021: 소스-파생물 추적 분리
- **우선순위**: P1
- **설명**: `.blend`(원본)는 `blender/` 저장소가, `.glb`(파생물)는 `godot-test/` 저장소가 각각 독립적으로 git 추적한다(레포가 물리적으로 분리되어 있음, [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)).
- **수용 기준**: `.blend`를 수정해도 `godot-test/` 쪽 `.glb`가 자동으로 갱신되지 않는다는 것, 즉 재익스포트가 수동 단계임을 문서로 명시한다.

## 제약사항
- 현재 익스포트는 수동 절차다(풀·번들 빌드 스크립트와 캐릭터 export를 사람이 Blender에서 실행). 추가 자동화(빌드 오케스트레이션 등)는 필요성이 확인되기 전까지 도입하지 않는다.
- `blender/vendor/mesh2motion/`는 upstream 스냅샷이다 — 직접 편집하지 않고, 저작은 `blender/animations/`의 파생 `.blend`에서 한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
