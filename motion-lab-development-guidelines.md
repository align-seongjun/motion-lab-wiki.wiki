# motion-lab 개발 가이드라인

> **통합 스냅샷**: 전체 가이드라인을 한 파일에서 보는 스냅샷입니다. 세분화 원본은 [guidelines-index](guidelines-index)를 참조하세요.
>
> 커밋 메시지 규칙·브랜치 전략·Git Safety Protocol 등은 전역 기본값(`RULES.md`)을 그대로 따르며 여기 재진술하지 않는다. 이 프로젝트가 전역 기본값에서 벗어나는 예외만 아래에 기록한다.

## .blend 저장·익스포트·추적 워크플로우
- `.blend1`/`.blend2`(Blender 자동 백업)는 git 추적 제외.
- `blender/`의 `.blend`(원본)는 Git LFS로 관리. `godot-test/`의 `.glb`(파생물)는 LFS 없이 직접 커밋(기존 관행).
- UAL에 없는 동작도 Godot `.tres`가 아니라 `blender/animations/custom.blend`에 저작한다([motion-lab-adr-002-blender-authored-custom-motions](motion-lab-adr-002-blender-authored-custom-motions)).
- `blender/` 원본 수정 후에는 `godot-test/` 쪽 `.glb`를 수동 재익스포트하고, [헤드리스 테스트](motion-lab-req-validation)로 회귀 여부를 확인한다.
- `blender/`와 `godot-test/`는 별도 레포이므로 원본 수정과 재익스포트 반영은 각 레포에서 독립적으로 커밋하고, 인과관계를 커밋 메시지에 남긴다.

자세히: [motion-lab-guide-asset-lifecycle](motion-lab-guide-asset-lifecycle)
