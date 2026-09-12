# motion_lab 애드온 v0.1.0 QA 체크리스트

> 최초 작성일: 2026-09-12
> 대상: 파생 레포 `motion-lab-addon` 태그 `v0.1.0` 을 **빈 Godot 4.7 프로젝트**에 반입해 블랙박스로 확인한다. 헤드리스로 자동 확인되는 항목은 `tests/verify_addon_import.sh`(godot 레포)가 이미 덮으므로, 여기는 **사람이 창을 띄워 봐야 하는 것** 위주다. 패치노트: [patch-notes](patch-notes) v0.1.0.

## 반입 — subtree
- [ ] `git subtree add --prefix=addons/motion_lab motion-lab-addon v0.1.0 --squash` 뒤 `addons/motion_lab/` 에 README·assets·core·modules·scenes·states 가 있다
- [ ] 소비자 이력에 "Squashed …" 1커밋 + 머지 커밋만 늘었다
- [ ] Project Settings → Plugins 에 `motion_lab` 이 보이고 켜진다
- [ ] 처음 에디터를 열면 `project.godot` 에 이동·카메라·interact·jump·crouch 액션이 생겼다(원래 있던 동명 액션은 그대로)

## basic — `player_basic.tscn` 만 얹기
- [ ] 바닥 하나 + `player_basic.tscn` 인스턴스만으로 실행 시 에러 0, WASD 로 걷는다
- [ ] 무입력 이동 = jog, Shift 홀드 = sprint, Ctrl 탭 = walk 토글
- [ ] 옆·뒤로 움직이면 미끄러지지 않고 strafe/후진 클립이 나온다
- [ ] 완만한 경사를 오르내리고, 연석(0.3 m)은 **못 넘는다**(basic 은 휠체어 모델 — 의도)
- [ ] 마우스로 카메라를 돌리면 몸은 진행 방향을 본다(`MOVEMENT` 기본)

## 카메라 · 시점
- [ ] `CamPivot.camera_mode = FIRST_PERSON` 으로 바꾸면 눈높이로 부드럽게 들어가고 몸이 안 보인다(`HIDE_BODY`) / `HIDE_HEAD` 면 아래를 볼 때 발이 보인다
- [ ] `facing_policy = CAMERA` 면 정지 중에도 몸이 카메라 방향을 보고, 옆·뒤 이동은 walk 속력으로 잘린다
- [ ] MMB 를 누르면 카메라가 몸 뒤로 글라이드하고, 그 중 마우스를 움직이면 그 자리서 멈춘다
- [ ] RMB 홀드 중 몸이 카메라 yaw 를 따라 돌고, 놓으면 원래 정책으로 돌아온다
- [ ] `capture_mouse = false` 면 실행해도 커서가 잠기지 않는다

## InteractionModule
- [ ] `Modules` 밑에 붙이고 E 를 누르면 단발 클립이 나오고 그동안 이동이 잠긴다, 끝나면 다시 걷는다
- [ ] 재생 중 E 는 무시된다 · `interacted` 시그널이 클립 시작 직전에 한 번 온다
- [ ] `interact_action` 을 비우면 키는 무시되고 `interact()` 호출로만 시작된다
- [ ] 노드를 빼면 E 에 아무 일도 없고 에러도 없다

## StepUpModule
- [ ] 붙이면 0.3 m 연석·계단을 걷는 애니메이션 그대로 넘고, 0.5 m 초과 턱은 못 넘는다
- [ ] 계단 앞에서 멈칫하지 않는다(닿기 전에 올라가기 시작)
- [ ] 노드를 빼면 basic 처럼 연석에 막힌다

## JumpModule
- [ ] Space 로 뛰고(정점 약 1 m), 발판에서 걸어 나가면 낙하 클립, 정지 착지면 착지 클립, 이동 착지면 곧장 걷기
- [ ] 발판을 벗어난 직후 0.2 s 안에는 Space 가 먹는다(코요테), 그 뒤엔 안 먹는다 · 2단 점프 없음
- [ ] 공중에서 방향키를 누르면 그쪽으로 가속하고 놓으면 관성, 달리다 뛰면 속력이 유지된다
- [ ] 공중에서는 E 가 무시된다 · `jumped`/`landed` 시그널이 한 번씩 온다
- [ ] StepUpModule 과 같이 붙이면(`JumpModule` 이 뒤) 계단 중간에서 Space 가 점프로 이긴다

## CrouchModule
- [ ] C 로 숙이면 `Crouch_Idle`/`Crouch_Walk` 로 바뀌고 속력은 walk 하나(Shift/Ctrl 무효), 카메라가 0.6 m 내려온다
- [ ] 높이 1.4 m 통로를 숙여서 지나가고, 통로 안에서 C 를 눌러도 일어서지 않는다(`stand_refused`), 통로를 벗어나도 **저절로 일어서지 않는다** — 다시 C
- [ ] 슬래브 가장자리에 절반 넘게 걸친 채 C 를 누르면 옆으로 밀려나며 일어선다
- [ ] 숙인 채 Space → 크라우치 점프(스탠스 유지) · `crouch_input_mode = HOLD` 면 누름 = 숙임, 놓음 = 기립
- [ ] 노드를 빼면 C 에 아무 일도 없고 `AnimationPlayer` 라이브러리에 `crouch` 가 없다

## 갱신 — subtree pull
- [ ] 첫 `--import` 로 바뀐 `project.godot` 을 커밋한 뒤 `git subtree pull … v0.1.x --squash` 가 충돌 없이 들어온다(clean tree 전제)
