# 캐릭터 리깅

## 개요
Godot에서 `quaternius`·`m2m` 애니메이션 라이브러리를 리타겟 없이 재생할 수 있는 휴머노이드 베이스 리그를 Blender에서 관리한다. 리그·메시·애니메이션이 모두 [Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0) 한 소스에서 오므로 rest 포즈 불일치가 구조적으로 없다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source), [motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)).

## 기능 요구사항

### FR-ML-001: 여성 마네킹 베이스 리그
- **우선순위**: P0
- **설명**: `blender/characters/`에 Mesh2Motion `human-mannequin-female` 스켈레톤(deform 66본, UE식 네이밍 — `root`/`pelvis`/`spine_01`~`03`/`clavicle_*`/`upperarm_*`/`thigh_*`/`ball_leaf_*`, `DEF-` 접두 없음)과 마네킹 여성 메시를 베이스로 한 캐릭터 리그를 관리한다. Rigify가 아니다 — 저작용 `rig-human.blend`은 deform 본 위에 `DRV_*` 드라이버(deform가 `COPY_TRANSFORMS`로 추종) + `CTRL_*`/`POLE_*` IK 컨트롤을 얹은 수제 릭이다(Rigify 애드온 불필요). 본 이름은 재명명하지 않고 그대로 쓴다. 이전의 `mannequin_f`(UE식 65본)는 폐지됐다(git 이력 보존).
- **수용 기준**: glTF로 내보낸 뒤 Godot에서 `quaternius`·`m2m` 라이브러리의 모든 애니메이션이 리타겟 없이 재생된다([motion-lab-req-validation](motion-lab-req-validation)의 커버리지 검사로 확인). Godot 코드는 본 이름을 참조하지 않으므로(클립 이름만 참조) 스켈레톤 교체는 코드에 영향이 없다.

### FR-ML-002: 커스텀 포즈/애니메이션 확장
- **우선순위**: P1
- **설명**: 두 소스(Quaternius 팩·M2M 클립) 어디에도 없는 동작이 필요하면 **`rig-human.blend` 컨트롤 릭**으로 클립당 `.blend` 1개를 `blender/animations/`에 저작하고(Library Override로 링크 + Action Editor, `DRV_*`/`CTRL_*` 회전·hip 위치 키프레임만), `clips.py`의 `M2M`과 쓰는 번들의 `BUNDLES`에 추가해 번들을 재빌드한다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). Godot `.tres`에 직접 키를 찍는 방식은 쓰지 않는다. 현재 자체 저작 클립은 0개다(`custom/Hang` → `m2m/Ledge_Hang`).
- **수용 기준**: 커스텀 애니메이션이 원본 애니메이션과 같은 스켈레톤에서 이질감 없이 블렌딩되고, 재익스포트 후 [헤드리스 골든패스 테스트](motion-lab-req-validation)가 통과한다.

## 제약사항
- 리그 변경(본 이름·계층 변경)은 `quaternius`·`m2m` 라이브러리 전체와의 호환성을 깨뜨릴 수 있으므로, 변경 시 [motion-lab-req-validation](motion-lab-req-validation)의 헤드리스 테스트로 회귀 여부를 확인한다.
- UE-스켈레톤 전제의 외부 에셋을 나중에 섞으려면 그 시점에 리타겟이 필요하다(현재 그런 계획 없음, [motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source) 트레이드오프).
