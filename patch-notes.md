# 패치노트

> 최초 작성일: 2026-09-12
> 배포 산출물 = `motion_lab` Godot 애드온(파생 레포 `motion-lab-addon`, [ADR-021](motion-lab-adr-021-addon-subtree-release-channel)).
> 릴리스마다 **소비자가 체감하는 변경**만 Added / Changed / Fixed 로 한 줄씩. "왜/어떻게"는 [진행 상태](progress)·ADR·커밋이 정본.
> 반입·갱신 명령은 애드온 `README.md` "재사용 방식" 절. QA 체크리스트는 [qa-index](qa-index)에 릴리스마다 짝으로.

## v0.4.0 — 2026-09-16

[ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 결정 3 "프리셋 = 씬" 의 첫 실체. 새 씬 2개뿐, breaking 없음 — `git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.4.0 --squash`.

### Added
- **프리셋 씬 2개** `scenes/player_explorer.tscn`(`player_basic` 상속 + `Modules/InteractionModule → CrouchModule` — E 상호작용 + C 크라우치, 앉은 채 E 는 상체 마스크) · `scenes/player_platformer.tscn`(`Modules/JumpModule → CrouchModule` — Space 점프 + C 크라우치, 앉은 채 Space 는 반동 점프·천장 아래선 거부). 코드·번들 추가 없음 — 모듈이 자기 번들을 싣는다. 노드를 빼거나 basic 에 직접 붙여 자기 조합을 만드는 건 그대로
- README "씬" 표에 두 프리셋 행 + 프리셋 절

### Changed
- 없음(기존 씬·API 불변)

## v0.3.0 — 2026-09-16

**Breaking.** [ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 스탠스 레이어 — 스탠스는 데이터(`stances/*.tres`), 액션은 선언, 조합은 매트릭스. `git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.3.0 --squash` 뒤 아래 Changed 를 확인한다.

### Added
- **스탠스 레이어** `ctx.stance`(`core/stance_layer.gd`) — basic 에도 항상 있다. `register` / `can_request` / `request`(천장 검사 포함, 캡슐·눈높이·`Stance` Transition·`bb.applied_stance` 를 한 프레임에) + 시그널 `changed` / `refused` / `action_refused(action, reason)`
- **`Stance` 리소스**(`core/stance.gd`) + `stances/unarmed.tres` · `stances/crouch.tres` — 스탠스 하나의 모습(gaits/strafe/diagonals)·캡슐 높이·액션 정책(`upper_body_actions` · `full_body_actions` · `forbidden_actions` · `exit_actions` · `params`)이 파일 하나. 새 스탠스(prone 등)는 `.tres` + writer 모듈 하나로 들어온다
- **스탠스 × 액션 매트릭스** — 액션 모듈이 `ctx.stance.resolve(ACTION, BODY, clips)` 로 답을 받는다: 원본 / 상체 마스크 / 치환 / 이탈 / 거부. 셀이 비어 있으면 액션이 **시작되지 않고** `action_refused` 가 난다(조용한 폴백 없음)
- **상체 마스크** — 앉은 채 E: 골반·다리는 `Crouch_Idle` 그대로, 상체만 `Interact`(`ActionAnim.play(anim, mask)`, 첫 `spine*` 본 서브트리 filter)
- **반동 점프** — 앉은 채 Space: 그 프레임 기립 → 0.1 s 뒤 6.0 m/s 이륙(정점 1.84 m, 보통 1.08) → 착지 후 선 채(`crouch.tres` `return_to_stance` 로 다시 숙이게 바꿀 수 있음). 통로 안(기립 불가)이면 거부 + `crouch/Hit_Chest` 상체 반응
- 앉은 채 계단 — `StepUpModule` 상한이 `crouch.tres` `params.step_up.max_step_height` 0.25 (연석은 넘고 턱은 막힘)
- `CameraRig.follow_y_smoothing`(0.18 s) — 3인칭 피벗 Y 가 몸을 지수 추종해 착지가 순간 정지 대신 한 번의 감속이 된다. 0 이면 종전
- `ActionAnim.stop_at(at, fade)` · `.masked` · `AnimSet.upper_body_paths()` · `PlayerModule.Body` enum · `action_clips()`
- `crouch.glb` 에 `Hit_Chest` 추가(3클립)

### Changed (breaking)
- **`CrouchModule.crouch_height` export 제거** → `stances/crouch.tres` 의 `capsule_height`(`stance` export 로 리소스를 갈아끼운다). 모듈은 이제 키 → `ctx.stance.request()` 만 하는 스탠스 writer — `crouched` / `stood_up` / `stand_refused` / `set_crouching` / `is_crouching` / `is_stand_blocked` 는 그대로
- **숙인 채 Space 의 의미** — 종전 "캡슐 1.2 로 뛰는 크라우치 점프(착지해도 숙인 채)" 는 **폐기**, 반동 점프로 대체(위 Added)
- `AnimSet.STANCES` 가 코드 상수가 아니라 리소스 레지스트리 — `AnimSet.ensure_stance(tree, player, def: Stance)`(종전 `(tree, player, name, dict)`), `AnimSet.register_stance(def)`, `AnimSet.BASE`. `AnimSet.build()` 전에 base 가 등록돼 있어야 한다(host 가 한다)
- `StanceLayer` 생성자가 host `ctx` 를 받는다(내부)
- **`CameraRig.eye_offset_speed` 기본 3.0 → 1.2**, `follow_y_smoothing` 0.18 이 **basic 에도** 적용 — 모듈 없는 보통 점프의 착지 느낌이 바뀐다(순간 정지 → 감속). 종전으로 두려면 `follow_y_smoothing = 0`, `eye_offset_speed = 3.0`
- `JumpModule.jump()` / `InteractionModule.interact()` 가 스탠스가 거부하면 `false` 를 돌려준다(종전엔 Locomotion 이면 항상 시작)
- 격리 테스트 허용 목록에 `Stance` · `StanceLayer`(core 클래스)

### Fixed
- (없음 — 기능 변경만)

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
