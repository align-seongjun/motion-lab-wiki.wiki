# ADR-019: 점프는 `JumpModule` + `Airborne` 상태 — 상태는 지상 전용 동작의 경계, leave-ground seam 은 `bb.airborne` 하나, 공중 조향은 가속만

> 최초 작성일: 2026-09-11
> 상태: Accepted — 구현 완료 2026-09-11 ([Phase 10 M2](motion-lab-plan-phase-10), godot
> [#125](https://github.com/align-seongjun/motion-lab-godot/issues/125)·[#126](https://github.com/align-seongjun/motion-lab-godot/issues/126)~[#132](https://github.com/align-seongjun/motion-lab-godot/issues/132),
> blender [#12](https://github.com/align-seongjun/motion-lab-blender/issues/12)). 육안 통과(#132 피드백 7건 반영 —
> 아래 "구현 중 개정"). 낙하 팔 벌림 포즈는 클립 스타일이라 **보류**(blender [#13](https://github.com/align-seongjun/motion-lab-blender/issues/13)).
> **구현 중 개정(2026-09-11, #132 육안)**: (a) 결정 3 걸어나감 조건에 발밑 `fall_probe`(0.6 m) 추가 +
> 상승 중 창 미계수 — 연석·계단 내려서기가 낙하 상태로 새지 않게. (b) `ActionAnim.play()` 의
> 크로스페이드/재발사 판단을 `internal_active` 로 — 페이드아웃 중 재점프가 클립 없이 지나가던
> 것. (c) 검증 씬은 basic + JumpModule 만(모듈 검증 씬 원칙 — 개발 가이드라인), 덱 진입은 경사로.
> (d) `is_coyote` 관측 표면 + 검증 씬 코요테 오버레이, 공용 HUD.
> 개정 대상: [Phase 10 계획](motion-lab-plan-phase-10) M2 절과 seam 표 leave-ground 행
> (`LeaveGroundRouter` + `bb.airborne/air_time/jump_lock` → `bb.airborne` 하나 + `Airborne` 상태),
> [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) 결정 3 의 `ActionAnim` 최소형
> (점프 필요분 — hold 루프·`next` 체인·2슬롯 크로스페이드 — 만큼 확장),
> [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) 결정 3 의 `bb.move_wish` writer
> (`LocomotionState` 하나 → 이동을 소유한 상태 Locomotion·Airborne, 상호 배타 — 결정 4).
> **2026-09-11 개정(결정 4, 초안 검토)**: 초안은 "공중 조향 없음(관성만)" 이었다 — 착지 지점을
> 어느 정도는 조절할 수 있어야 한다는 사용자 판단으로 **가속형 조향**으로 바꿨다. 초안이 든
> 근거 중 "gait 속력을 읽을 경로가 없다" 는 틀렸다(`AnimSet.gait_speed()` 는 core static).

## 배경

[Phase 10 계획](motion-lab-plan-phase-10) M2 는 seam 2개를 상환하는 마일스톤이다 —
leave-ground(접지 이탈)와 Action 확장(유지 루프·크로스페이드). 그래서 M1 보다 비싸고,
파쿠르·수영이 뒤에 같은 seam 을 공짜로 쓴다. 상환 전에 정해야 할 것이 셋이다
([#125](https://github.com/align-seongjun/motion-lab-godot/issues/125)).

**1. 공중이 FSM 상태인가.** [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) 은
`StepUpModule` 을 상태 없이 `velocity.y` 주입만으로 갔다 — "수평은 Locomotion 그대로" 가
요구라서였다. 점프도 물리만 보면 같다: 중력·`move_and_slide` 는 `LocomotionState` 가 이미
매 프레임 하고 있고(basic 은 턱에서 걸어나가면 떨어진다), 이륙은 `velocity.y` 한 줄이다.
그런데 공중에는 **켜지면 안 되는 동작**이 있다 — `InteractionModule` 의 E(공중에서 레버를
당기면 안 된다), `StepUpModule` 의 latch(공중에서 벽을 만나면 올라타려 든다), 뒤에 올
크라우치·감정표현·슬라이드. 이 모듈들은 점프를 모른다(형제 `class_name` 참조 금지,
[ADR-010](motion-lab-adr-010-opt-in-capability-modules)).

**2. leave-ground seam 의 범위.** [ADR-010] 이 그린 seam 은 `LeaveGroundRouter`(물 → 턱 →
평 점프 우선순위 체인) + `bb.airborne`/`air_time`/`jump_lock` 이다. 핸들러가 점프 하나인
지금 이걸 다 세우면 [ADR-017] 결정 4 가 입력 라우터에 대해 "핸들러 1개면 no-op seam" 이라고
거절한 바로 그 상황이다.

**3. 공중 조향.** 레거시 `AirborneState`(`git show 39cd69f:scenes/_legacy/player/states/airborne_state.gd`)
는 공중에서도 `host._move()` 로 즉시 대입 조향을 했다 — 방향을 바꾸면 그 프레임에 수평
속도가 새 방향으로 스냅해 지상과 똑같이 자유롭다. 조작감으로는 "땅만큼 자유롭진 않지만
착지 지점은 어느 정도 조절되는" 쪽이 원하는 감각이고, 가속·모멘텀 모델 자체는 M3
enhanced movement 몫([ADR-012] 가 basic 에서 빼며 위임)이라 지금 즉시 대입을 옮기면 M3 가
지상·공중 두 곳을 갈아엎게 된다. 또 "입력 → 카메라 기준 wish" 경로가 지금 `LocomotionState`
안에 있어 형제 상태가 못 쓴다([ADR-008](motion-lab-adr-008-player-state-machine) 상태
인스턴스 직접 참조 금지).

## 결정

### 1. `Airborne` 은 FSM 상태다 — 물리 때문이 아니라 **경계** 때문에

`JumpModule` 이 `setup()` 에서 `Airborne` 상태(`states/airborne_state.gd`, `class_name`
없음)를 등록한다. 상태 안의 물리는 `LocomotionState` 와 같은 재료 — 중력, `blend_position`,
`move_and_slide` — 이고 다른 점은 **점프 키를 읽지 않고**(2단 점프 없음) 이동 입력은
결정 4 의 가속 조향으로만 쓴다는 것이다.

상태를 두는 이유는 하나다: **지상 전용 동작이 점프를 몰라도 걸러지게.** `InteractionModule`
은 이미 `current_name == &"Locomotion"` 일 때만 E 를 읽고, `StepUpModule` 은
`bb.move_wish` 를 읽는데 `LocomotionState.exit()` 가 그걸 비운다. 즉 "공중" 을 상태로 두면
기존 모듈 두 개가 **한 줄도 안 바뀌고** 공중에서 꺼지고, 뒤에 올 자유 입력 모듈들도 같은
가드 하나로 끝난다. [ADR-018] 이 상태를 거부한 근거("상태로 갈아타면 수평 이동이 그 상태
소유가 되어 요구와 반대")는 점프엔 해당 없다 — 공중에서 수평 이동의 소유가 Locomotion 이어야
할 이유가 없고, 오히려 Locomotion 이 공중에서 계속 돌면 gait 즉시 대입으로 공중 방향 전환이
스냅된다.

### 2. leave-ground seam 은 `bb.airborne` 한 필드 + 상태. 라우터는 세우지 않는다

`PlayerBlackboard.airborne: bool` 을 선언한다 — **writer 는 `JumpModule` 하나**, reader 는
형제 모듈(지금은 없음 — 뒤의 파쿠르·수영·감정표현이 "지상인가" 를 상태 이름 없이 읽는
경로)과 `player_host._airborne` 관측 getter(basic 은 기본값 false 로 종전과 같다).

`air_time`·`jump_lock` 은 blackboard 에 **넣지 않는다** — writer 도 reader 도 `JumpModule`
이라 모듈 사설 필드다([#84] 가 `move_walk/jog/run` 을 뺀 것과 같은 잣대: blackboard 는 모듈
**간** 공유용). `AirborneState` 는 이 값들을 읽지 않는다 — 이륙·낙하·착지 판정과 그에 따른
전이는 전부 모듈 훅이 낸다(아래). 상태는 "공중에서 매 프레임 할 일" 만 안다.

`LeaveGroundRouter` 는 [ADR-017] 결정 4 와 같은 이유로 세우지 않는다. 핸들러 우선순위가
필요해지는 건 파쿠르(점프키 + 턱 → Climb/Hang)와 수영(물에서 점프키 = 헤엄쳐 오르기)이
붙을 때인데, 그때도 라우터 객체 없이 [ADR-010] 의 **훅 순서 = 우선순위**로 끝날 가능성이
높다 — 파쿠르 모듈을 `Modules` 자식 순서에서 점프 **앞**에 두면 그쪽 `physics_pre` 가 먼저
`Climb` 로 전이하고, 점프는 `current_name != &"Locomotion"` 으로 비켜 준다. 그래도 라우터가
필요하다고 판명되면 파쿠르가 세운다(최초 부담자 이관 — 번복 조건).

### 3. 이륙·낙하·착지는 모듈 훅이, 프레임 안의 물리는 상태가

| 훅 | `Locomotion` 중 | `Airborne` 중 |
|----|----------------|--------------|
| `physics_pre` | `jump` just_pressed + (접지 or 코요테 창 `_air_time <= coyote_time`) → `velocity.y = jump_velocity`, `_jump_lock = JUMP_LOCKOUT`, `bb.airborne = true`, `Jump_Start → Jump_air(hold)` 체인 재생, `transition_to(&"Airborne")` | (없음) |
| 상태 `physics_process` | Locomotion 평소대로. **이륙 프레임은 이미 Airborne 이 돈다**(pre 에서 전이 — [ADR-014]) — 아직 `is_on_floor()` 참이라 중력 없이, 직전 프레임의 x/z 그대로 `move_and_slide` 가 상향 속도를 싣는다 | 중력 + 가속 조향(결정 4, `bb.move_wish` 갱신 + facing) + `blend_position` + `move_and_slide`. 점프 키 안 읽음 |
| `physics_post` | `_air_time` 갱신(접지 **또는 상승 중**(`velocity.y > 0`, StepUp latch)이면 0, 아니면 `+= delta`). `not on_floor and _air_time > coyote_time` **and 발밑 `fall_probe` 안에 바닥 없음**(`test_move` 아래로) → **걸어나감**: `bb.airborne = true`, `Jump_air` hold, `transition_to(&"Airborne")`. 바닥이 있으면 Locomotion 이 그냥 내려선다(연석·계단 — 낙차 ≈ `fall_probe + 0.2` 이하는 낙하 상태 없음) | `_jump_lock -= delta`. `is_on_floor() and _jump_lock <= 0` → **착지**: 정지 중이면 `Jump_Land` 단발 / 이동 중이면 `stop()`(착지 클립이 이동 위에 얹혀 미끄러지는 것 방지 — 레거시 #44), `bb.airborne = false`, `transition_to(&"Locomotion")` |

모듈 훅에서 전이하면 그 프레임 상태 `physics_process` 는 이미(post) 또는 곧(pre) 정확히
1회 돈다 — [ADR-014](motion-lab-adr-014-one-transition-per-frame) 그대로. 이륙을 `pre` 에
두는 건 같은 프레임 `move_and_slide` 가 상향 속도를 싣게 하려는 것이고(레거시
`_try_leave_ground` 가 `_move` 앞에서 하던 것과 같은 타이밍 — 다만 그 프레임을 도는 건
Locomotion 이 아니라 Airborne 이다, Interaction 의 E 와 같은 꼴), 착지·걸어나감을 `post` 에
두는 건 `move_and_slide` 직후의 신선한 `is_on_floor()` 를 쓰려는 것이다. 레거시가 "플래그를
세운 다음 프레임 최상단 가드가 전이" 하던 것보다 한 프레임 이르다. 게임 훅으로 `jumped`/
`landed` 시그널과 키 대신 부르는 `jump()` 를 둔다(`InteractionModule` 의 `interacted`/
`interact()` 와 같은 표면). 착지 클립 중 움직이기 시작하면 클립을 걷는다(이동 위에 얹혀
미끄러지지 않게 — 레거시엔 없던 처리).

- **코요테 타임** 0.2 s(레거시 `COYOTE_TIME`): 턱에서 막 벗어난 뒤에도 점프를 받는다(#41).
  같은 값이 "이보다 짧은 체공은 낙하가 아니다" 의 임계 — 경사에서 한 프레임 뜨는 경우가
  `Airborne` 으로 새지 않는다. `is_coyote`(관측 표면)가 이 창을 밖에 알린다 — 검증 씬이
  마네킹에 노란 오버레이를 씌우는 데 쓴다.
- **낙하 프로브** `fall_probe` 0.6 m(#132 육안 개정): 시간 임계만으로는 0.3 m 연석을 내려설 때
  (체공 0.25 s > 0.2 s) `Jump_air` 가 스치듯 재생됐다. 창이 지나도 발밑에 바닥이 가까우면
  낙하가 아니다 — StepUp 이 올리는 동안(`velocity.y > 0`)도 창을 세지 않는다.
- **점프 락아웃** 0.12 s(레거시 `JUMP_LOCKOUT`): 이륙 프레임엔 `move_and_slide` 전이라
  `is_on_floor()` 가 아직 참이고, 첫 상승 프레임도 floor snap 여유 안에 있을 수 있다 — 이
  동안 착지를 보지 않는다.
- **상향 속도가 있으면 `CharacterBody3D` 가 floor snap 을 스스로 생략한다**(`velocity·up > 0`,
  [ADR-018] 결정 2 에서 확인) — `floor_snap_length` 토글 없음.
- 이륙 판정에 `bb.move_wish` 는 안 쓴다(방향이 필요 없다). 공중 조향이 쓰는 건 결정 4 —
  필드를 하나 더 여는 게 아니라 writer 를 넓힌다([ADR-018] 번복 조건 셋째 항의 변형).

### 4. 공중 조향은 가속만 — 누르는 동안 그 방향으로 `air_accel`, 놓으면 관성

`AirborneState` 는 매 프레임 이동 입력을 읽어(아래 `host._input_wish()`) 입력이 있으면 수평
속도를 `wish × cap` 을 향해 `air_accel × delta` 만큼 `move_toward` 하고, 없으면 그대로
둔다(공중 마찰 없음 — 스틱을 놓아도 날아가던 대로). 상한 `cap = max(이륙 시 수평 속력,
walk 속력)`:

- 달리다 뛰면 그 속력을 **유지한 채 방향만** 바꿀 수 있다 — 공중에서 속력을 더 얻지는
  않는다(sprint 6.0 이륙 후 W 유지 → 6.0 그대로, 감속도 없다).
- 제자리 점프는 walk 속력(`AnimSet.gait_speed(stance, "walk")`, 1.6)까지 드리프트 — 착지
  지점을 반 발짝 고치는 정도. 0 으로 두면 제자리 점프가 수직으로만 가서 "착지 조절" 이
  안 된다.
- `air_accel` 6.0 m/s² 는 jog 점프(체공 ≈ 0.94 s)에서 90° 꺾기는 되고 완전 반전은 안 되는
  정도 — 땅의 즉시 대입과 분명히 다르다. 육안([#132]) 조정 대상.

facing 은 지상과 같은 규칙 — `MOVEMENT` 면 조향 방향으로 `turn_speed` 회전, `CAMERA` 면
카메라(`host._face`/`_face_yaw` 재사용). 이 상태가 `move_and_slide` 를 부르므로
`blend_position` 도 여기서 쓴다(Interaction 과 같은 소유 규칙).

**입력 → wish 는 host 프리미티브로 올린다.** `LocomotionState` 안의 `Input.get_vector(4
액션) → host._camera_dir()` + 미등록 액션 가드([#93])를 `player_host._input_wish()` 로 옮기고,
`LocomotionModule.setup()` 이 이동 4액션 이름을 host 에 밀어 넣는다(`facing_policy` 를 이미
그렇게 넘긴다). walk/sprint 액션과 gait 래치는 `LocomotionState` 에 남는다 — 공중엔 gait
가 없다. basic 동작은 무변경(`test_basic_player`·`test_training_basic` 으로 고정).

**`bb.move_wish` writer 는 "이동을 소유한 상태"** — Locomotion 과 Airborne 은 상호
배타라 한 프레임에 writer 는 여전히 하나다([ADR-010] 규칙의 취지 = 충돌 방지). Interaction
중엔 여전히 `Vector3.ZERO`(`LocomotionState.exit()` 가 비우는 것 그대로) 라 [ADR-018] 이
막은 "액션 중 낡은 방향" 은 그대로 막힌다. 공중엔 wish 가 살아 있지만 `StepUpModule` 은
`is_on_floor()` 도 보므로 공중 latch 는 없다.

M3 enhanced movement 가 지상 가속 모델을 얹을 때 `air_accel` 은 그 모델의 "공중 가속"
파라미터로 흡수된다 — 지금 구조(입력 → wish → `move_toward`)가 그대로 그 모델의 형태라
되돌릴 게 없다. 레거시 즉시 대입을 옮겼다면 M3 가 지상·공중 둘 다 갈아엎어야 했다.

### 5. Action seam 확장 — hold 루프 + `next` 체인 + 2슬롯 크로스페이드

점프 클립은 셋이 이어진다: `Jump_Start`(단발) → `Jump_air`(**착지까지 유지되는 루프**) →
`Jump_Land`(단발). [ADR-017] 결정 3 의 최소형 `ActionAnim`(슬롯 1개, 길이만큼 세고 페이드아웃)
으로는 안 된다 — 유지 루프로 넘어갈 때 OneShot 을 재발사하면 fadein 이 이동 자세에서 다시
출발해 움찔한다. 원본(`git show 6d7146e^:addons/motion_lab/core/action_anim.gd`)이 ActionA/
ActionB 두 슬롯 + `ActionMix`(Transition, xfade 0.14) 크로스페이드로 푼 문제라 그 부분만
가져온다:

- `AnimSet.ensure_action_slot()` — `ActionClip` 단일 → `ActionA`/`ActionB` → `ActionMix` →
  `Action`(OneShot).shot. 멱등·첫 호출자 조립은 그대로. OneShot 은 여전히 하나
  ([ADR-001](motion-lab-adr-001-single-oneshot-action-node) 유지 — 슬롯이 둘이지 OneShot 이
  둘이 아니다).
- `ActionAnim.play(anim, hold := false, next := {})` — `hold` 면 클립을 루프로 켜고 시간을
  세지 않는다(코드가 `stop()`/다음 `play` 로 끝냄). `next = {anim, hold}` 면 `CHAIN_LEAD`
  (0.16 s) 만큼 일찍 끊고 반대 슬롯으로 크로스페이드. 유지 자세가 한쪽에라도 걸린 전환은
  재발사 없이 크로스페이드, 순수 단발은 슬롯 0 재발사(원본 규칙). 관측 표면에 `hold` 추가.
  "도는 중" 판정은 `active` 가 아니라 **`internal_active`** — 페이드아웃 중에도 `active` 는
  참이라 그걸로 보면 이동 착지(`stop()`) 직후 재점프가 재발사 없이 슬롯만 바꾸고 클립이 안
  나온다(#132 연속 점프). 페이드아웃이 시작되면 재발사한다.
- `kind`/`lock`/`sticky`/`ActionSpeed` 는 **여전히 안 가져온다** — 이동 잠금은 상태
  (`Interaction`)가 하고, sticky 는 앉기 몫, `kind` 는 원본이 상태 분기용으로 쓰던 것이라
  FSM 이 있는 지금은 필요 없다.
- `InteractionModule`/`InteractionState` 의 `play(clip)` 호출은 그대로 — 기본 인자로 종전
  단발 동작. `test_interaction` 은 슬롯 노드 이름 단언만 새 이름으로 바꾼다.

### 6. 클립은 tier 번들 `jump.glb`, 모듈이 들고 온다

[ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) 그대로 — `TIERS["jump"] =
["Jump_Start", "Jump_air", "Jump_Land"]`(전부 Quaternius), 참조 `jump/Jump_Start` 등.
`NinjaJump_*`(트램펄린)는 구역 시스템과 함께 포팅 안 함([ADR-017]). `JumpModule.setup()`
이 라이브러리를 등록하고, 노드를 빼면 번들도 트리에 없다. 입력은 `jump`(Space) —
`motion_lab.gd` `_DEFAULT_ACTIONS` 에 추가, 모듈 `@export jump_action`([#93] 패턴).

### 7. 파라미터

| 이름 | 기본값 | 근거 |
|------|--------|------|
| `jump_velocity` (`@export`) | 4.6 m/s | 레거시 `player.gd` 그대로. 정점 ≈ v²/2g = 1.08 m — StepUp 상한(0.5) 위, 파쿠르 mantle(1 m 턱) 아래 |
| `coyote_time` (`@export`) | 0.2 s | 레거시 `COYOTE_TIME` |
| `air_accel` (`@export`) | 6.0 m/s² | 결정 4 — 90° 꺾기는 되고 반전은 안 되는 정도. 상한은 노브가 아니라 규칙(`max(이륙 속력, walk)`) |
| `fall_probe` (`@export`) | 0.6 m | 걸어나감을 낙하로 볼 발밑 빈 공간 하한 — 낙차 ≈ 0.8 m 이하는 낙하 상태 없이 지나간다. 0.8 단에서 뛰어내려도 낙하 모션을 원하면 0.4 |
| `JUMP_LOCKOUT` (const) | 0.12 s | 레거시. 조정할 이유가 생기기 전엔 노브로 안 낸다 |
| `CHAIN_LEAD` (const, `ActionAnim`) | 0.16 s | 원본 — `ActionMix` xfade 0.14 보다 커야 시작 클립이 한 바퀴 돌기 전에 크로스페이드가 끝난다 |

### 8. 검증 지형·테스트 ([#130]·[#131]) — basic 씬과 분리, 모듈은 basic + Jump 만

[ADR-018] 결정 6 과 같은 방식. `scenes/training_jump.tscn` 4레인 — 경사로(9.5°) → 덱 1.0 →
끝에서 낙하(코요테), 오르는 단 0.8(점프로만 — StepUp 상한 초과), 못 오르는 단 1.5(파쿠르 몫),
경사로 → 덱 → 간격 1.5 m → 덱(조향으로 착지 지점을 고치는 레인). **`Player/Modules` 는
`LocomotionModule` + `JumpModule` 뿐**(모듈 검증 씬 원칙 — [개발 가이드라인](motion-lab-guide-module-scenes),
#132 사용자 결정) — 그래서 덱 진입이 계단(StepUp 몫)이 아니라 basic 이 오르는 경사로다. 모듈
조합은 별도 복합 검증 씬(godot #133 백로그). 장애물마다 `Label3D` 빌보드 라벨이 그 레인의 기대
동작을 적고, 공용 HUD(`scenes/hud/training_hud.tscn`)가 조작·모듈·시점·상태·범례 행을, 씬
스크립트가 코요테 창 동안 마네킹 노란 오버레이를 그린다.

`test_training_jump.gd` 가 씬 계약(모듈 = [Locomotion, Jump]·경사로·라벨·HUD) + 레인 기하 +
모듈 없는 baseline(basic 은 경사로로 덱까지 오르고, 0.8 단을 못 오르고, 턱에서 그냥 떨어지되
`Locomotion` 유지) + 부착(0.8 오름·1.5 막힘·낙하→Airborne→착지·sprint 점프로 간격 통과)을 걸고,
`test_jump.gd` 가 격리(모듈 없으면 상태·라이브러리·`ctx.anim` 없음, Space 무반응) + 골든패스
(이륙 → 정점 ≈ 1.08 → 착지 클립/이동 착지 → 복귀, 코요테 성립/만료, 2단 금지, 공중 E·latch
무시, 연석 0.3 오르내림에 낙하 상태 없음, 이동 착지 직후 재점프 3회 모두 클립 표시, 조향: 제자리
점프 + D 로 착지점 이동·sprint 점프 속력 유지·입력 없으면 관성·역입력 감속)를 건다.

## 근거

- **경계는 상태로, 물리는 재료 재사용** — 공중을 상태로 두는 대가는 `AirborneState` 한 파일
  (~30줄)이고, 얻는 건 기존 모듈 두 개와 앞으로의 자유 입력 모듈 전부가 점프를 모른 채
  공중에서 꺼지는 것이다. 상태 없이 가면 그 모듈들 각각에 `bb.airborne` 가드를 심어야 한다
  — seam 을 갚는 게 아니라 결합을 퍼뜨리는 쪽이다.
- **[ADR-017] 과 같은 잣대** — 필요분만 seam 으로 열고, 핸들러 1개짜리 라우터는 세우지
  않는다. 저쪽이 Action seam 을 최소형으로 열어 둔 덕에 이쪽은 hold/체인/크로스페이드만
  얹으면 된다 — Phase 10 계획이 "점프가 seam 2개 전액" 이라 한 추정보다 싸졌다.
- **writer 1개 규칙을 지킨다** — 레거시는 `_airborne` 을 Locomotion(세움)과 Airborne(내림)
  둘이 썼다. 이륙·착지를 모두 모듈 훅으로 모으면 `bb.airborne` writer 가 `JumpModule`
  하나가 되고, 상태는 blackboard 를 아예 안 만진다.
- **가속 조향은 M3 모델의 부분집합** — 즉시 대입을 옮기면 M3 가 되돌려야 하고, 가속형이면
  M3 가 지상 쪽을 같은 형태로 채울 뿐이다. gait 래치는 `LocomotionState` 에 남아 소유권도
  안 깨진다 — 공중이 필요로 하는 건 속력 숫자(`AnimSet`)와 입력 방향(host)뿐이다.
- **레거시 결합은 떼고 옮긴다** — `_free_input`/`ctx.zone`/`_in_water`/`_ninja_air`/
  `ctx.ledge` 는 그 모듈들이 없으므로 한 줄도 안 옮긴다(Phase 10 계획 M2 절 그대로).

## 트레이드오프

- **땅만큼 자유롭진 않다** — 의도한 비용. jog 점프에서 반전은 안 되고, 제자리 점프는 walk
  속력까지만 드리프트한다. 간격 레인(1.5 m)은 jog 3.5 m/s × 체공 0.94 s ≈ 3.3 m 라 달리면
  넘고 제자리에선 못 넘는다(최대 1.6 × 0.94 ≈ 1.5 m, 가속 시간 빼면 그 아래) — 육안 [#132]
  에서 `air_accel` 을 맞춘다.
- **공중에서 벽에 닿으면 미끄러진다** — `move_and_slide` 가 수평 속도를 벽을 따라 흘린다.
  조향으로 벽에서 떼는 건 된다. 파쿠르가 붙으면 그 벽이 mantle 대상이 된다.
- **basic 의 입력 경로가 한 단계 위로 간다** — `_input_wish()` 를 host 로 올리는 리팩토링이
  M2 에 끼어든다(동작 무변경, 기존 테스트로 고정). 안 올리면 Airborne 이 액션 이름을 따로
  들거나 형제 상태를 참조해야 한다.
- **StepUp latch 중 점프** — 두 모듈이 같은 프레임 `physics_pre` 에서 `velocity.y` 를 쓴다.
  `JumpModule` 을 자식 순서에서 **뒤**에 두면 점프가 이기고, 다음 프레임 `Locomotion.exit()`
  가 `move_wish` 를 비워 latch 가 풀린다. 순서를 바꾸면 그 프레임 latch 가 이기고 점프는
  다음 접지 프레임까지 없다 — README 에 순서 규약으로 적는다.
- **이륙 → 착지 클립 사이 1인칭** — `HIDE_HEAD` 에서 `Jump_Start`/`Jump_Land` 의 상체
  숙임이 시야에 들어올 수 있다([ADR-015] 트레이드오프의 연장). 육안에서 보고, 문제면
  클립 쪽 처리(별건).
- **낙하 포즈가 팔을 벌린다** — Quaternius `Jump_Start` 후반과 `Jump_air` 의 스타일(렌더로
  확인). 코드로는 안 풀리고 클립 교체(M2M jump-2/run-jump/land-three-point 구간 분할 —
  파이프라인 슬라이스 필요)가 답이라 **보류**(blender #13). `Jump_Start`(1.67 s)가 체공
  (0.94 s)보다 길어 보통 점프에선 `Jump_air` 로 못 넘어가는 것도 같은 이슈에서 본다.
- **낙차 ≈ 0.8 m 이하는 낙하 상태가 없다** — `fall_probe` 의 대가. 0.8 단에서 뛰어내리면
  Locomotion 인 채 떨어져 공중 E 가 통한다(basic 이 원래 그렇다). 노브로 조정 가능.
- **`test_interaction` 의 슬롯 단언이 바뀐다** — `ActionClip` → `ActionA/B/ActionMix`.
  seam 모양 변경이라 단언도 따라간다(동작은 무변경).
- **라우터를 안 세운 대가는 파쿠르가 진다** — 훅 순서로 안 풀리는 우선순위(예: 같은
  프레임에 파쿠르가 "턱 없음" 을 점프에 알려야 하는 경우)가 나오면 그때 라우터.

## 번복 조건

- 파쿠르·수영이 붙을 때 훅 순서 + `current_name` 가드로 우선순위가 안 풀리면
  `LeaveGroundRouter` 를 그 모듈이 세우고 점프 핸들러를 그리로 옮긴다(최초 부담자 이관 —
  [ADR-017] 번복 조건 셋째 항과 같은 꼴).
- 육안([#132])에서 `air_accel` 조정만으로 착지 조절이 부족하면 상한 규칙(`max(이륙 속력,
  walk)`)의 바닥을 jog 로 올리거나 상한 자체를 `@export` 로 낸다. **즉시 대입 조향으로는
  돌아가지 않는다** — 그건 M3 가 지상·공중을 한 모델로 다시 정할 때의 결정이다.
- 형제 모듈이 `bb.airborne` 외에 `air_time` 을 읽어야 하는 경우가 생기면 그때 blackboard
  로 올린다(writer 는 계속 `JumpModule`).

## 관련

- [Phase 10 계획](motion-lab-plan-phase-10) M2 — 이 ADR 의 구현. seam 표 leave-ground 행 개정
- [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) — 같은 Phase 의 앞 결정. 상태
  없음 vs 상태 있음의 기준이 "수평 소유권" 이었음을 여기서 대비. 결정 3 의 `move_wish`
  writer 를 여기 결정 4 가 넓힌다
- [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) — 결정 3(최소형 `ActionAnim`,
  여기서 확장)·결정 4(라우터 안 세움, 같은 잣대)
- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈 계약·blackboard writer 1개·
  훅 순서 = 우선순위
- [ADR-014](motion-lab-adr-014-one-transition-per-frame) — 모듈 훅 전이의 프레임 규약
- [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) — `jump.glb`
- [ADR-001](motion-lab-adr-001-single-oneshot-action-node) — OneShot 하나 유지
- 레거시: `git show 39cd69f:scenes/_legacy/player/states/airborne_state.gd` ·
  같은 앵커 `locomotion_state.gd` `_try_leave_ground` · `git show 6d7146e^:addons/motion_lab/core/{action_anim,leave_ground_router}.gd`
