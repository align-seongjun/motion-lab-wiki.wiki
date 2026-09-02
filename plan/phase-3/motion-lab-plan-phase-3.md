# Phase 3 — GitHub 연동(private 코드 + public 위키 캐리어)

## 목표
`blender/`, `godot-test/`를 private GitHub 레포로, 이 위키를 public carrier repo의 Wiki로 각각 push한다([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)).

## 작업 항목
- [x] 레포 이름 최종 확정 — `motion-lab-blender`, `motion-lab-godot`, `motion-lab-wiki` (계획서 가정대로)
- [x] `blender/`, `godot-test/` private 레포 생성 및 push — 2026-09-02. blender는 LFS 객체 3개(29MB) 포함
- [x] `motion-lab-wiki` public carrier repo 생성(README만) — 2026-09-02. Wiki 기능 활성화(`gh repo edit --enable-wiki`)
- [x] carrier repo의 Wiki 탭에서 첫 페이지 생성 — 2026-09-02, 사용자가 웹 UI에서 1회
- [x] 로컬 `motion-lab-wiki.wiki/` 콘텐츠를 placeholder 히스토리와 병합해 push — 2026-09-02. `--allow-unrelated-histories`, `Home.md`는 로컬(ours) 우선, `main:master`로 push
- [x] 각 레포 기본 브랜치가 `main`인지 확인 — 세 레포 모두 `main` (`gh repo view --json defaultBranchRef`)
- [x] 코드 레포 README에 위키 링크 남기기 — `blender@f3c8f33`, `godot-test@09800bb`. 캐리어 README에도 코드 레포 상호 링크

## 완료 기준
세 레포 모두 push 완료, 위키가 public으로 실제 열람 가능, 코드 레포는 private 유지. → **충족**

## 결과
| 레포 | URL | 공개 범위 |
|------|-----|-----------|
| `motion-lab-blender` | github.com/align-seongjun/motion-lab-blender | private |
| `motion-lab-godot` | github.com/align-seongjun/motion-lab-godot | private |
| `motion-lab-wiki` | github.com/align-seongjun/motion-lab-wiki (+ /wiki) | public |

## 비고
이 프로젝트의 Phase 0~4 셋업 작업 자체는 GitHub 이슈로 미러링하지 않는다 — 코드 레포가 생기기 전에 끝난 작업이기 때문이다(`project-bootstrap-order.md`). 이슈 기반 진행 관리는 Phase 4 이후, 실제 게임 레포가 생기는 시점부터 적용한다.
