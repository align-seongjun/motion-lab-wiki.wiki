# .blend 저장·익스포트·추적 워크플로우

## 개요
전역 기본값(`RULES.md`)에서 벗어나는 이 프로젝트만의 예외를 다룬다. 커밋 메시지 언어·브랜치 전략 등 일반 규칙은 전역 기본값을 그대로 따르며 여기 재진술하지 않는다.

## `.blend` / `.blend1` 처리
- Blender는 저장할 때마다 직전 버전을 `.blend1`(그다음은 `.blend2`)로 자동 백업한다. 이 파일은 `blender/.gitignore`에서 제외한다 — 매 저장마다 전체 크기가 다시 쌓이는 바이너리라 추적할 가치가 없다.
- `blender/`의 `.blend`(원본·벤더링본 모두)는 Git LFS로 관리한다(`blender/.gitattributes`) — 바이너리 diff가 매 커밋 저장소 크기를 그대로 불린다.
- `godot-test/`의 `.glb`(파생물)는 현재 LFS 없이 저장소에 직접 커밋한다 — 언제든 `.blend`에서 재생성 가능한 파생물이라 이력 보존 부담이 낮다.

## 벤더링: `blender/vendor/mesh2motion/`
- 애니메이션·리그·마네킹 여성 메시의 단일 소스는 [Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
- upstream에서 **human 카테고리 CC0 파일만** 선별 복사한다(ADR-003 "벤더링 대상" 목록). 다른 종족 릭과 CC-BY-SA 서브트리는 제외한다.
- 같은 디렉토리의 `SOURCES.md`에 upstream URL·커밋 SHA·파일별 라이선스·제외 항목을 명기한다. upstream을 새로 당길 때 이 파일을 갱신한다.
- **벤더 트리는 직접 편집하지 않는다.** 저작은 항상 `blender/animations/`·`blender/characters/`의 파생 `.blend`에서 한다.

## 커버리지: `m2m` 병합 소스와 커스텀
- 이동·전투·감정표현·상호작용 동작은 단일 라이브러리 `m2m`(Quaternius human 팩 + Mesh2Motion 추가 클립)에서 온다.
- 병합 소스에 이미 있는 동작은 아무것도 저작하지 않고 커버리지 감사 매핑 + 코드 딕셔너리에 `m2m/{클립}` 이름만 등록한다.
- 병합 소스 어디에도 없는 동작만, Mesh2Motion `rig-human.blend`(수제 컨트롤 릭 — deform 66본 + `DRV_*`/`CTRL_*` 레이어, Rigify 아님)를 Library Override로 링크 + Action Editor로 **클립당 `.blend` 1개**를 `blender/animations/`에 저작한다(`DRV_*`/`CTRL_*` 회전 키프레임 + hip 위치 키프레임만). Godot `.tres`에 직접 키를 찍지 않는다.
- 저작 위치 판단 기준은 [motion-lab-req-animation-library](motion-lab-req-animation-library)의 "동작 저작 분기" 참고.

## 병합·재익스포트 시점
- `blender/animations/`의 클립별 `.blend`(+ 벤더링 소스)를 `python-scripts/combine-and-export.py`로 병합해 **단일 `m2m.glb`** 하나로 내보낸다. 클립을 추가/수정했다면 이 스크립트를 다시 돌려 `godot-test/assets/animations/m2m.glb`를 갱신한다.
- `blender/characters/`의 캐릭터 `.blend`를 수정했다면 대응 `.glb`를 `godot-test/assets/characters/`로 수동 재익스포트한다.
- 자동 동기화는 없다([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)). 재익스포트/재병합 후에는 반드시 [motion-lab-req-validation](motion-lab-req-validation)의 헤드리스 테스트를 돌려 리그·애니메이션 배선과 커버리지가 깨지지 않았는지 확인한다.

## 커밋 단위
- `blender/`와 `godot-test/`는 별도 git 저장소이므로, 원본 수정과 재익스포트 반영은 각 레포에서 독립적으로 커밋한다. 커밋 메시지에는 어느 쪽이 원인인지(예: "클립 추가 후 재병합 export")를 남겨, 두 레포의 커밋 로그만으로 인과관계를 추적할 수 있게 한다.
- 벤더링 커밋과 그 위에서의 저작 커밋은 분리한다 — upstream 스냅샷 갱신 이력과 이 프로젝트의 저작 이력이 섞이지 않게 한다.
