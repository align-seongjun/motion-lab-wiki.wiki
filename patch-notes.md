# 패치노트

> 최초 작성일: 2026-09-12
> 배포 산출물 = `motion_lab` Godot 애드온(파생 레포 `motion-lab-addon`, [ADR-021](motion-lab-adr-021-addon-subtree-release-channel)).
> 릴리스마다 **소비자가 체감하는 변경**만 Added / Changed / Fixed 로 한 줄씩. "왜/어떻게"는 [진행 상태](progress)·ADR·커밋이 정본.
> 반입·갱신 명령은 애드온 `README.md` "재사용 방식" 절. QA 체크리스트는 [qa-index](qa-index)에 릴리스마다 짝으로.

## v0.2.0 — 2026-09-15

**Breaking.** `git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.2.0 --squash` 뒤 아래 참조를 고친다. 기능 변화 없음 — [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 용어 정정.

### Changed (breaking)
- `assets/basic.glb` → `assets/locomotion.glb`, `AnimationLibrary` 키 `basic` → `locomotion` — 클립 참조 `basic/Walk` 등은 `locomotion/Walk` 로. 번들 이름은 이제 전부 모듈 이름(`locomotion`/`interaction`/`jump`/`crouch`)
- 용어 "tier" 폐기 — README·`plugin.cfg`·코드 주석에서 **번들**(모듈별 클립 묶음) · **모듈**(능력) · **프리셋**(능력 조합 씬, `basic` 은 모듈 0개 프리셋) 로. 식별자 변화는 위 한 건뿐

## v0.1.0 — 2026-09-12

첫 릴리스. Godot 4.7, 폴더 복사 또는 `git subtree add --prefix=addons/motion_lab motion-lab-addon v0.1.0 --squash`.

### Added
- `player_basic.tscn` — WASD 이동, walk/jog/sprint 3단 gait(Ctrl 토글·Shift 홀드), 8방향 BlendSpace2D, 경사 접지, 진행방향 회전. 그 자체로 완결(모듈 없이 걷는다)
- 1인칭/3인칭 양용 카메라 리그 — `camera_mode`·`facing_policy` 독립 파라미터, 런타임 전환, 1인칭 몸 처리(`HIDE_BODY`/`HIDE_HEAD`)
- 카메라 조작 2종 — 정렬(MMB, 카메라를 몸 뒤로 글라이드)·홀드 조향(RMB, 몸이 카메라 yaw 를 따름)
- opt-in 모듈 4종 — `Player/Modules` 자식으로 붙이면 켜지고 빼면 사라진다(에러 0):
  - `InteractionModule` — E 단발 클립 + `interacted` 시그널 / `interact()`
  - `StepUpModule` — 0.5 m 이하 계단·연석을 걷는 애니메이션 그대로 넘기
  - `JumpModule` — Space 점프·낙하·착지, 코요테 0.2 s, 공중 가속 조향, `jumped`/`landed`
  - `CrouchModule` — C 숙이기(토글/홀드), 천장 막히면 기립 거부 + `stand_refused`, 크라우치 점프
- InputMap 액션 자동 등록 — 대상 프로젝트에 없는 액션만 기본 키로 채움, 있는 것은 불변
- 마우스 캡처 opt-out(`capture_mouse`) — 메뉴·인벤토리가 있는 프로젝트용
- 에셋: 마네킹 메시(deform 66본) + tier 번들 4개(`basic`/`interaction`/`jump`/`crouch`, 총 1.4 MB), 전부 CC0(LICENSE 동봉)
