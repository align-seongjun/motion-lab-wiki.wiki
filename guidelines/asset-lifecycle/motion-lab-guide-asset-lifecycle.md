# .blend 저장·익스포트·추적 워크플로우

## 개요
전역 기본값(`RULES.md`)에서 벗어나는 이 프로젝트만의 예외를 다룬다. 커밋 메시지 언어·브랜치 전략 등 일반 규칙은 전역 기본값을 그대로 따르며 여기 재진술하지 않는다.

## `.blend` / `.blend1` 처리
- Blender는 저장할 때마다 직전 버전을 `.blend1`(그다음은 `.blend2`)로 자동 백업한다. 이 파일은 `blender/.gitignore`에서 제외한다 — 매 저장마다 전체 크기가 다시 쌓이는 바이너리라 추적할 가치가 없다.
- `blender/`의 `.blend`(원본)는 Git LFS로 관리한다(`blender/.gitattributes`) — 바이너리 diff가 매 커밋 저장소 크기를 그대로 불린다.
- `godot-test/`의 `.glb`(파생물)는 현재 LFS 없이 저장소에 직접 커밋한다 — 기존 `ual1`/`ual2`/`mannequin_f`가 그렇게 들어있고, 언제든 `.blend`에서 재생성 가능한 파생물이라 이력 보존 부담이 낮다.

## 커버리지: UAL과 커스텀
UAL(`ual1`/`ual2`)에 없는 동작은 `blender/animations/custom.blend`에 `mannequin_f` 리그로 저작해 `custom.glb`로 내보낸다([motion-lab-adr-002-blender-authored-custom-motions](motion-lab-adr-002-blender-authored-custom-motions)). Godot `.tres`에 직접 키를 찍지 않는다. 저작 위치 판단 기준은 [motion-lab-req-animation-library](motion-lab-req-animation-library)의 "동작 저작 분기" 참고.

## 재익스포트 시점
`blender/`의 원본(`ual*.blend`·`custom.blend`·`characters/*.blend`)을 수정했다면, `godot-test/assets/`의 대응 `.glb`를 수동으로 재익스포트해야 한다([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)) — 자동 동기화는 없다. 재익스포트 후에는 반드시 [motion-lab-req-validation](motion-lab-req-validation)의 헤드리스 테스트를 돌려 리그·애니메이션 배선이 깨지지 않았는지 확인한다.

## 커밋 단위
- `blender/`와 `godot-test/`는 별도 git 저장소이므로, 원본 수정과 재익스포트 반영은 각 레포에서 독립적으로 커밋한다. 커밋 메시지에는 어느 쪽이 원인인지(예: "리그 수정 후 재익스포트")를 남겨, 두 레포의 커밋 로그만으로 인과관계를 추적할 수 있게 한다.
