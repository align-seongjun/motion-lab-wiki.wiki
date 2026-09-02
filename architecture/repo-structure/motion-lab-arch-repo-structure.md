# 멀티 레포 구조

## 개요
코드/에셋은 private으로, 문서는 public으로 공개할 계획이라 물리적으로 분리된 여러 git remote로 구성한다(`documentation-strategy.md`의 "private 코드 저장소 + public 위키 캐리어 repo 조합" 패턴).

## 구성

| remote | 로컬 경로 | 내용 | 공개 범위 |
|--------|----------|------|-----------|
| `motion-lab-blender.git`(예정) | `blender/` | Blender 원본 에셋(`.blend`), LFS로 바이너리 관리 | private |
| `motion-lab-godot.git`(예정) | `godot-test/` | Godot 검증 플레이그라운드 프로젝트 | private |
| `motion-lab-wiki.git`(예정) | (carrier repo, README만) | "코드는 여기 없다" 랜딩 페이지 + Wiki 링크 안내 | **public** |
| `motion-lab-wiki.wiki.git`(예정) | `motion-lab-wiki.wiki/` | 이 위키 전체(Home 이하) | **public** (carrier repo에 종속) |

GitHub Wiki는 항상 부모 레포의 공개 범위를 물려받으므로, 코드 레포를 private으로 유지하면서 문서만 public으로 열려면 위키 전용 별도 public 레포(carrier)가 필요하다. `motion-lab-blender`/`motion-lab-godot`에는 Wiki를 붙이지 않는다.

## 컨테이너 디렉토리
`02-motion-lab/`(현재 primary working directory) 자체는 git 저장소가 아니다 — 위 네 개 remote를 로컬에 나란히 두는 컨테이너 폴더 역할만 한다. 프로젝트 메모리 파일(`CLAUDE.md`)도 하위 레포가 아니라 이 컨테이너에 둔다.

## 근거
- **왜 blender/godot-test를 하나의 레포로 합치지 않는가**: `.blend`(Blender 세션 종속)와 `.glb`/Godot 프로젝트(엔진 종속)는 각각 성격이 다른 대규모 바이너리를 다루고, 각각의 히스토리/LFS 대역폭을 독립적으로 관리하는 편이 낫다. 또한 향후 실제 게임 엔진이 Godot이 아닌 것으로 정해질 가능성이 있어, 애셋 원본(blender)과 특정 엔진 검증 코드(godot-test)를 미리 분리해둔다.

## 제약
- GitHub 레포는 아직 생성 전이다([motion-lab-plan-phase-3](motion-lab-plan-phase-3)). 레포 이름(`motion-lab-blender` 등)은 실제 생성 시점에 최종 확정한다.
