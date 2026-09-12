# 멀티 레포 구조

## 개요
코드/에셋은 private으로, 문서는 public으로 공개할 계획이라 물리적으로 분리된 여러 git remote로 구성한다(`documentation-strategy.md`의 "private 코드 저장소 + public 위키 캐리어 repo 조합" 패턴).

## 구성

| remote | 로컬 경로 | 내용 | 공개 범위 |
|--------|----------|------|-----------|
| `motion-lab-blender.git`(예정) | `blender/` | Blender 원본 에셋(`.blend`), LFS로 바이너리 관리 | private |
| `motion-lab-godot.git`(예정) | `godot-test/` | Godot 검증 플레이그라운드 프로젝트 | private |
| `motion-lab-addon.git` | (없음 — `git subtree split --prefix=addons/motion_lab` 파생) | `motion_lab` 애드온 배포 채널. 정본은 `godot-test/addons/motion_lab/`, 릴리스마다 태그(`v0.1.0`…). 이슈·PR 없음([ADR-021](motion-lab-adr-021-addon-subtree-release-channel)) | private |
| `motion-lab-wiki.git`(예정) | (carrier repo, README만) | "코드는 여기 없다" 랜딩 페이지 + Wiki 링크 안내 | **public** |
| `motion-lab-wiki.wiki.git`(예정) | `motion-lab-wiki.wiki/` | 이 위키 전체(Home 이하) | **public** (carrier repo에 종속) |

GitHub Wiki는 항상 부모 레포의 공개 범위를 물려받으므로, 코드 레포를 private으로 유지하면서 문서만 public으로 열려면 위키 전용 별도 public 레포(carrier)가 필요하다. `motion-lab-blender`/`motion-lab-godot`에는 Wiki를 붙이지 않는다.

## 컨테이너 디렉토리
`02-motion-lab/`(현재 primary working directory) 자체는 git 저장소가 아니다 — 위 네 개 remote를 로컬에 나란히 두는 컨테이너 폴더 역할만 한다. 프로젝트 메모리 파일(`CLAUDE.md`)도 하위 레포가 아니라 이 컨테이너에 둔다.

## 벤더링: `blender/vendor/mesh2motion/`
`blender/` 레포 안에 [Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)의 **human 카테고리 CC0 파일만** 선별 복사해 둔다(리그·마네킹 여성 메시·클립별 `.blend`·`combine-and-export.py` 등, [motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source) 벤더링 대상 목록). 같은 디렉토리의 `SOURCES.md`에 upstream URL·커밋 SHA·파일별 라이선스·제외 항목을, `USED.md`에 그중 파이프라인이 실제로 쓰는 7개만 명기한다. 이 트리는 upstream 스냅샷이라 직접 편집하지 않는다.

## 저작 파생물: `blender/characters/` · `blender/animations/` · `blender/scripts/`

프로젝트가 실제로 쓰는 파일·흐름은 `blender/PIPELINE.md`에 지도로 정리돼 있다. 이름 규칙: **출처는 디렉토리**(`animations/m2m/`·`animations/quaternius/`), 클립명은 파일명(kebab-case, 접두사 없음). 캐릭터 소스는 출력 glb와 같은 이름(`mannequin`).

- `characters/mannequin.blend` — 벤더 `rig-human.blend`의 파생 카피(M2M 컨트롤 릭 141본 + Mannequin 메시). `build-character.py`의 export 대상이자 `build-m2m.py`의 조립 베이스, M2M 클립 `.blend`가 Library Override로 링크하는 타겟.
- `animations/m2m/*.blend` (7) — 풀 `m2m.glb`에 묶이는 M2M 자체 저작 클립 작업본(벤더에서 복사 후 override를 `../../characters/mannequin.blend`로 재지정). `reject`/`rest-pose`/`ledge-hang`/`sword-attack-air-vertical`/`strafe-left`/`strafe-right`/`walk-backwards`.
- `animations/quaternius/*.blend` (82) — Quaternius 팩에서 `extract-quaternius.py`로 1회 추출한 클립(자체 완결, 링크 없음). 프루닝·`_RM` 베이크아웃 반영됨([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)).
- `scripts/` — `clips.py`(클립 표 `QUATERNIUS`/`M2M`·tier 표 `TIERS`·공용 헬퍼, 출처 추적의 단일 소스) + 빌드 스크립트 `build-{quaternius,m2m}.py`(풀 → `godot-test/assets/pool/`) · `build-bundle.py`(tier 번들 → `godot-test/addons/motion_lab/assets/<tier>.glb`, [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)) · `build-character.py` + `extract-quaternius.py`(run-once). 애니 glb는 모두 `animations/<출처>/` 클립별 `.blend`에서 빌드한다([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files), [motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)).

## 근거
- **왜 blender/godot-test를 하나의 레포로 합치지 않는가**: `.blend`(Blender 세션 종속)와 `.glb`/Godot 프로젝트(엔진 종속)는 각각 성격이 다른 대규모 바이너리를 다루고, 각각의 히스토리/LFS 대역폭을 독립적으로 관리하는 편이 낫다. 또한 향후 실제 게임 엔진이 Godot이 아닌 것으로 정해질 가능성이 있어, 애셋 원본(blender)과 특정 엔진 검증 코드(godot-test)를 미리 분리해둔다.

## 제약
- GitHub 레포는 아직 생성 전이다([motion-lab-plan-phase-3](motion-lab-plan-phase-3)). 레포 이름(`motion-lab-blender` 등)은 실제 생성 시점에 최종 확정한다.
