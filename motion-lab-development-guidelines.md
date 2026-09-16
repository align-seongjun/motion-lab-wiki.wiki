# motion-lab 개발 가이드라인

> **통합 스냅샷**: 전체 가이드라인을 한 파일에서 보는 스냅샷입니다. 세분화 원본은 [guidelines-index](guidelines-index)를 참조하세요.
>
> 커밋 메시지 규칙·브랜치 전략·Git Safety Protocol 등은 전역 기본값(`RULES.md`)을 그대로 따르며 여기 재진술하지 않는다. 이 프로젝트가 전역 기본값에서 벗어나는 예외만 아래에 기록한다.

## .blend 저장·익스포트·추적 워크플로우
- `.blend1`/`.blend2`(Blender 자동 백업)는 git 추적 제외.
- `blender/`의 `.blend`(원본·벤더링본)는 Git LFS로 관리. `godot-test/`의 `.glb`(파생물)는 LFS 없이 직접 커밋(기존 관행).
- 애니·리그·마네킹 메시 소스는 Mesh2Motion `mesh2motion-assets`(CC0). human 카테고리 CC0 파일만 `blender/vendor/mesh2motion/`에 벤더링(+`SOURCES.md`), 벤더 트리는 직접 편집 금지([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
- 애니 **소스**는 출처별 2개다([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)): `blender/animations/<출처>/`의 클립별 `.blend` — `quaternius/`는 팩에서 `extract-quaternius.py`로 1회 추출한 82개(프루닝·`_RM` 베이크아웃 반영됨), `m2m/`는 M2M 클립별 `.blend`(가변). 애드온이 **싣는** 건 모듈별 번들(`locomotion.glb` 등, 참조 `locomotion/{클립}`)이고 출처는 참조 이름에 나오지 않는다([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)) — 어떤 클립이 어느 번들인지는 `blender/scripts/clips.py` `BUNDLES`가 단일 소스, 출처별 풀 `.glb`는 `godot-test/assets/pool/`(참고용).
- 두 소스 어디에도 없는 동작만 Godot `.tres`가 아니라 `rig-human.blend` 컨트롤 릭(수제, Rigify 아님)으로 `blender/animations/`에 클립별 `.blend`로 저작한다(현재 0개 — `custom/Hang`은 `m2m/Ledge_Hang`으로 대체).
- 클립 추가/수정 시 해당 `.glb`만 재빌드, 캐릭터는 개별 재익스포트. 이후 [헤드리스 테스트](motion-lab-req-validation)로 배선·커버리지 회귀 여부를 확인한다.
- `blender/`와 `godot-test/`는 별도 레포이므로 원본 수정과 재익스포트 반영은 각 레포에서 독립적으로 커밋하고, 인과관계를 커밋 메시지에 남긴다. 벤더링 커밋과 저작 커밋은 분리한다.

자세히: [motion-lab-guide-asset-lifecycle](motion-lab-guide-asset-lifecycle)

## 1인칭/3인칭 조합
- 시점(`camera_mode`)과 몸 정면(`facing_policy`)은 독립 파라미터다. 쓰는 조합은 **TP+`MOVEMENT`(기본) · FP+`CAMERA` · TP+`CAMERA`** 3종이고, FP+`MOVEMENT`는 비권장(몸이 카메라 밑에서 돌아 조준 기준이 어긋난다).
- `CAMERA` facing 에서만 방향별 속력 상한(블렌드 껍질 반경)이 걸린다 — 옆·뒤는 walk, 앞 대각은 전방과 같은 3단 gait.
- 1인칭 자기 몸은 `first_person_body`(`HIDE_BODY` 기본 / `HIDE_HEAD`)로 고른다 — 발 존재감과 그림자 온전함을 맞바꾼다.
- 검증 씬 토글: **I** = 시점 · **O** = facing (검증 씬 전용 액션).

자세히: [motion-lab-guide-dual-pov](motion-lab-guide-dual-pov)

## 모듈 검증 씬
- 모듈마다 검증 씬 하나(`scenes/training_<모듈>.tscn`), `Player/Modules` 는 **basic + 그 모듈만**. 지형은 basic 이 다닐 수 있게(덱 진입은 계단이 아니라 경사로) — baseline 비교가 성립하도록.
- 모듈 조합은 이 씬들에서 보지 않는다 — 경계 조건은 헤드리스 단언이 고정하고, 눈으로 보는 조합은 복합 검증 씬 `scenes/training_combined.tscn`(액션 모듈 전부 + Crouch, 스탠스 × 액션 매트릭스 육안 — [#133](https://github.com/align-seongjun/motion-lab-godot/issues/133), [ADR-023](motion-lab-adr-023-stance-layer-action-matrix)).

자세히: [motion-lab-guide-module-scenes](motion-lab-guide-module-scenes)
