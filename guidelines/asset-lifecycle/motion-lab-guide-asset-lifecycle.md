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
- **벤더 트리는 직접 편집하지 않는다.** 저작은 항상 `blender/animations/`·`blender/characters/`·`blender/scripts/`의 파생물에서 한다.

## 커버리지: `quaternius` / `m2m` 라이브러리
출처별 2개 라이브러리다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)):
- **`quaternius`** — Quaternius 팩에서 `extract-quaternius.py`로 1회 추출한 `blender/animations/quaternius/*.blend` 82개. Quaternius에 있는 동작을 더 쓰려면 DROP 조정 후 재추출 + `clips.py` `QUATERNIUS` + 커버리지 감사 매핑.
- **`m2m`** — Quaternius에 없어 M2M 자체 클립(`rigs/human/animation-human-*.blend`)에서 가져온 것. 해당 `.blend`를 `blender/animations/m2m/`에 복사·relink 후 `clips.py` `M2M`에 추가.
- 출처 구분은 **빌드까지만**이다([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)). 애드온은 모듈별 번들(`locomotion.glb` …)을 싣고 코드는 `locomotion/{클립}`으로 참조한다 — 클립을 코드에서 쓰려면 `clips.py` `BUNDLES`의 해당 번들에 이름을 넣고 번들을 재빌드한다. 출처별 풀 `.glb`는 `godot-test/assets/pool/`에 참고·시험용으로만 있다.
- 두 소스 어디에도 없는 동작만 `rig-human.blend` 컨트롤 릭으로 직접 저작한다(`blender/animations/m2m/`, 현재 0개). Godot `.tres`에 직접 키를 찍지 않는다.
- 저작 위치 판단 기준은 [motion-lab-req-animation-library](motion-lab-req-animation-library)의 "동작 저작 분기" 참고.

## 빌드·재익스포트 시점
- **풀 `assets/pool/quaternius.glb`** — `build-quaternius.py`가 `blender/animations/quaternius/*.blend` 82개를 순회 append → `export_def_bones` export. 프루닝·`_RM` 베이크아웃은 `extract-quaternius.py`(run-once)가 이미 반영. 팩 재추출은 upstream 재동기화 시에만([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)의 절차).
- **풀 `assets/pool/m2m.glb`** — `blender/animations/m2m/`의 M2M 클립별 `.blend`를 벤더 `python-scripts/combine-and-export.py` 패턴으로 병합.
- **번들 `addons/motion_lab/assets/<모듈>.glb`** — `build-bundle.py -- <모듈>`가 `BUNDLES`의 클립을 두 소스에서 골라 한 파일로 합친다. M2M 출신은 컨트롤 릭이라 **팩 armature 위에서 사전 베이크**(`COPY_TRANSFORMS` + visual keying)한다 — 세 스켈레톤은 본 이름·순서·계층이 같지만 rest 변환이 달라, M2M 릭 위에서 구운 델타를 그대로 옮기면 어긋난다(`blender/PIPELINE.md` "번들"). 클립 하나를 손질하면 **그 클립이 속한 풀과 번들 둘 다** 재빌드한다 — 풀은 `test_bundle_parity.gd`가 번들을 대조하는 기준이다.
- `blender/characters/`의 캐릭터 `.blend`를 수정했다면 `build-character.py`로 `addons/motion_lab/assets/mannequin.glb`를 재익스포트한다.
- 빌드 스크립트는 `godot-test/`의 최종 위치에 **직접 쓴다**(#82) — 중간 사본·수동 복사 단계는 없다. 새 `.glb`가 생기면 에디터 또는 `--import`가 `.import`를 만드는데, 애니 라이브러리로 쓸 파일은 `importer="animation_library"`인지 확인한다(기본 생성값은 `scene`).
- 자동 동기화는 없다([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)). 재익스포트/재병합 후에는 반드시 [motion-lab-req-validation](motion-lab-req-validation)의 헤드리스 테스트를 돌려 리그·애니메이션 배선과 커버리지가 깨지지 않았는지 확인한다.

## 커밋 단위
- `blender/`와 `godot-test/`는 별도 git 저장소이므로, 원본 수정과 재익스포트 반영은 각 레포에서 독립적으로 커밋한다. 커밋 메시지에는 어느 쪽이 원인인지(예: "클립 추가 후 재병합 export")를 남겨, 두 레포의 커밋 로그만으로 인과관계를 추적할 수 있게 한다.
- 벤더링 커밋과 그 위에서의 저작 커밋은 분리한다 — upstream 스냅샷 갱신 이력과 이 프로젝트의 저작 이력이 섞이지 않게 한다.
