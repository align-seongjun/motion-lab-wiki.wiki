# ADR-021: 애드온 배포 채널은 `git subtree split` — 정본은 `motion-lab-godot` 에 그대로, tier 는 브랜치가 아니라 파일 부분집합

> 최초 작성일: 2026-09-12
> 상태: Accepted — 구현 완료 2026-09-12 (godot
> 용어: 결정 5 의 "tier" 는 [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 로 "프리셋" — 결정은 그대로.
> [마일스톤 17](https://github.com/align-seongjun/motion-lab-godot/milestone/17)
> [#153](https://github.com/align-seongjun/motion-lab-godot/issues/153)~[#155](https://github.com/align-seongjun/motion-lab-godot/issues/155),
> [PR #156](https://github.com/align-seongjun/motion-lab-godot/pull/156)). 첫 릴리스 `v0.1.0` = 파생 레포 `main@81023de`(60커밋),
> [patch-notes](patch-notes) v0.1.0 · [QA v0.1.0](motion-lab-qa-v0.1.0).
> **구현 중 정정**: 릴리스 스크립트 기본 원격을 SSH → HTTPS 로(다른 레포와 동일, 이 환경은 SSH host key 없음),
> `ls-remote` 접근 실패가 "태그 없음" 으로 읽히던 가드 보강 — [PR #157](https://github.com/align-seongjun/motion-lab-godot/pull/157).
> 개정 대상: 애드온 `README.md` "재사용 방식 — 복사, subtree 승격 조건" 절(승격 조건 "사본 2개+ &
> 반영 반복" 을 **이 ADR 로 대체** — 조건 미충족이어도 채널을 선행) 과 "벤더 에셋 provenance" 절의
> "승격 시 `ADDON_ASSETS` 출력 경로를 옮긴다" 서술(정본이 안 움직이므로 해당 없음).
> [멀티 레포 구조](motion-lab-arch-repo-structure) 표에 `motion-lab-addon` 행 추가.

## 배경

`addons/motion_lab/` 은 [ADR-010](motion-lab-adr-010-opt-in-capability-modules) 이래 "폴더 복사만으로
동작" 이 반입 계약이고([#96](https://github.com/align-seongjun/motion-lab-godot/issues/96),
`tests/verify_addon_import.sh`), [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) 으로
애드온이 싣는 것이 1.6 MB(tier 번들 4 + 마네킹)까지 줄었다. 복사는 반입엔 충분하지만 **갱신**엔
답이 없다 — 소비자 프로젝트가 어느 시점의 사본을 들고 있는지, 애드온 수정을 어떻게 그쪽에 반영하는지,
소비자가 현장에서 고친 것을 어떻게 회수하는지가 전부 수작업이다. README 는 "사본이 2개를 넘고 반영이
반복되면 git subtree 로 승격" 이라고 미뤄 뒀다.

사용자가 제안한 형태는 두 가지였다 — (a) `addons/motion_lab` 만 따로 git 관리, (b) **tier 를
브랜치로** 관리. (a) 는 README 가 예약한 방향이고, (b) 는 tier 의 성격과 맞지 않는다(아래 결정 5).

2026-09-12 에 scratchpad 에서 한 바퀴 시연했다: `git subtree split --prefix=addons/motion_lab` 은
전체 157커밋 중 애드온을 건드린 59커밋만 뽑아 애드온 폴더가 루트인 이력을 만들고, 로컬 bare 레포에
push + `v0.1.0` 태그 → 빈 Godot 4.7 프로젝트가 `git subtree add … v0.1.0 --squash` 로 반입 →
`player_basic.tscn` 을 모듈 없이 얹어 헤드리스 15/15(InputMap 자동 등록·jog 3.5·sprint 6.0·
`AnimationLibrary` 는 `basic` 하나) → `v0.1.1` 로 `subtree pull` 갱신(머지 커밋 1개, 변경 파일 1개).

## 결정

### 1. 정본 위치는 바꾸지 않는다

애드온의 정본은 계속 `motion-lab-godot/addons/motion_lab/` 이다. dogfood 씬(`scenes/training_*.tscn`)·
`tests/`·반입 검증 스크립트·Blender 빌드의 `ADDON_ASSETS` 출력 경로(`clips.py`)가 전부 그 자리를
가리키므로 **현행 작업 흐름은 하나도 바뀌지 않는다.** 애드온을 독립 레포로 떼고 `motion-lab-godot`
도 소비자가 되는 형태는 택하지 않는다(번복 조건 참조).

### 2. 배포 채널 = `motion-lab-addon` 레포, 릴리스 = main 에서 한 명령

- `align-seongjun/motion-lab-addon`(private) 은 **`git subtree split --prefix=addons/motion_lab` 의
  결과만 담는 파생 레포**다. 이슈·PR·위키를 받지 않는다 — 모든 작업·이슈는 `motion-lab-godot` 에서.
- 릴리스는 `motion-lab-godot` `main` 에서 `scripts/release-addon.sh vX.Y.Z`(#153) 1회: 가드(main ·
  clean tree · `origin/main` 과 동기 · 원격에 같은 태그 없음) → split → 원격 `main` push → 태그 push.
  split 은 결정적이라 매 릴리스가 이전 split 위에 이어진다. 브랜치에서 split 하지 않는다.
- 로컬 태그는 남기지 않는다(`motion-lab-godot` 의 태그 네임스페이스를 애드온 버전으로 오염시키지 않음).

### 3. 버전은 애드온 전체 단일 semver

태그는 `v0.1.0` 부터, 애드온 전체(코어 + 모듈 일괄)에 하나다. **모듈별 독립 버전은 두지 않는다** —
모듈들이 `AnimSet.ensure_action_slot()`·`STANCES` 레지스트리·`bb.*` 필드 같은 seam 을 코어와 공유하므로
"jump v2 + crouch v1" 같은 조합은 성립하지 않는다. 릴리스 1건당 위키 `patch-notes.md` 1행
(전역 규칙 — 릴리스 시점 갱신).

### 4. 소비자 계약

```sh
git remote add motion-lab-addon git@github.com:align-seongjun/motion-lab-addon.git
git subtree add  --prefix=addons/motion_lab motion-lab-addon v0.1.0 --squash   # 최초
git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.2.0 --squash   # 갱신
git subtree push --prefix=addons/motion_lab motion-lab-addon fix/<topic>       # 현장 패치 회수(선택)
```

- `--squash` 고정 — 소비자 이력에 애드온 커밋이 섞이지 않는다(시연: 59커밋 → "Squashed" 1 + 머지 1).
- `subtree add/pull` 은 **clean tree 가 전제**다. 첫 `--import` 때 플러그인이 `project.godot` 에
  InputMap 을 써 넣어 dirty 가 되므로, 소비자는 그걸 커밋한 뒤 pull 한다(시연에서 실제로 걸렸다).
- 현장 패치는 `subtree push` → `motion-lab-addon` 브랜치 → `motion-lab-godot` 이 `git subtree pull
  --prefix=addons/motion_lab motion-lab-addon <branch>` 로 정본에 회수. 회수 뒤 다음 릴리스에 실린다.
- "폴더 복사" 계약([#96])은 그대로 유효하다 — subtree 는 그 위에 얹는 갱신 채널이지 대체가 아니다.

### 5. tier 는 브랜치가 아니다

tier(basic + interaction/step-up/jump/crouch…)는 **서로 배타적인 변형이 아니라 쌓이는 층**이고,
브랜치는 배타적 체크아웃이다.

- **조합 폭발** — 소비자는 "basic + jump + crouch" 같은 *집합*을 원한다. 브랜치로는 그 조합을
  체크아웃할 수 없고 병합해야 하며, 조합 수는 2ⁿ 이다.
- **코어 수정이 N배** — `player_host.gd`·`anim_set.gd` 한 줄이 tier 브랜치 전부에 머지돼야 한다.
- **이미 파일 단위 opt-in 이 그 역할** — [ADR-010] 의 "모듈 = 스크립트 + 자기 번들, 빼면 에러 0"
  이라 선택은 *파일 부분집합*이지 *이력의 갈래*가 아니다. 결정 3 의 seam 공유로 독립 버전도 불가.

소비자가 tier 를 고르는 방법은 **씬에서 안 붙이기**가 기본이다 — 안 붙인 모듈의 번들은 파일로는
따라오지만 런타임에 실리지 않는다(시연: `AnimationLibrary` = `basic` 하나). 정말 파일을 잘라내고
싶은 소비자가 나타나면 그때 **tier = 디렉토리**(`modules/<tier>/` 에 스크립트·상태·번들을 모아
폴더 삭제 / `git sparse-checkout` 으로)로 재편한다 — 이 ADR 의 후속이지 새 결정이 아니다.

## 근거

- **현행 흐름 무변경 + 릴리스 3줄.** 정본을 옮기지 않으므로 Blender 빌드·테스트·검증 씬이 그대로고,
  추가되는 건 릴리스 시점의 `split → push → tag` 뿐이다. 되돌리려면 파생 레포를 지우면 끝이다.
- **첫 소비자부터 태그 기준.** "어느 시점 사본인지" 가 태그로 고정되고, 갱신은 `pull vX.Y.Z` 한 줄.
  README 의 승격 조건(사본 2개+)을 기다리면 첫 소비자가 무버전 사본을 안고 시작한다.
- **submodule 이 아닌 이유.** submodule 은 포인터 + 별도 clone + `submodule update` 누락 시 빈 폴더.
  Godot 은 파일이 물리적으로 있어야 하고, 소비자 팀원은 subtree 를 몰라도 clone 만 하면 된다.
- **bare 레포 시연으로 검증됨.** 위 배경의 15/15 + `pull` 갱신까지 실제로 돌았다.

## 트레이드오프

- **`--prefix` 를 매번 반복** — git 이 subtree 위치를 기억하지 않는다. 소비자 쪽은 래퍼 한 줄로.
- **소비자 이력에 squash 커밋** — 애드온 쪽 개별 커밋 메시지는 소비자에서 안 보인다. 변경 요약은
  `patch-notes.md` 가 맡는다.
- **`.glb` 바이너리가 파생 레포 이력에 실린다** — 1.4 MB/릴리스 규모라 LFS 없이 둔다(소비자가 LFS
  없이 받는 것이 목적). tier 가 늘어 번들 총량이 커지면 재검토.
- **split 시간** — 레포가 커질수록 `subtree split` 이 느려진다(현재 157커밋에서 즉시). 문제가 되면
  `--rejoin` 을 켠다.

## 번복 조건

- 사본이 여럿이고 애드온 자체에 CI·이슈 트래킹이 필요해지면 애드온을 **독립 레포로 떼고**
  `motion-lab-godot` 도 소비자가 된다(그때 `ADDON_ASSETS` 출력 경로·`tests/verify_addon_import.sh`·
  dogfood 씬의 위치를 함께 옮긴다).
- 소비자가 실제로 모듈 파일을 잘라내길 원하면 결정 5 의 tier = 디렉토리 재편(후속 작업, 새 ADR 아님).

## 관련

- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — opt-in 모듈(파일 단위 선택의 출처)
- [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) — tier 번들(애드온이 싣는 것 = 쓰는 것)
- [멀티 레포 구조](motion-lab-arch-repo-structure) — `motion-lab-addon` 은 파생 레포
- 애드온 `README.md` "설치" · "재사용 방식" 절(#154 로 개정)
