# ADR-018: 계단·연석은 `StepUpModule` — 수직 성분만 부드럽게 올리고, 수평 이동은 Locomotion 그대로

> 최초 작성일: 2026-09-10
> 상태: Accepted — 구현 완료 2026-09-11 ([Phase 10 M1](motion-lab-plan-phase-10), godot
> [#75](https://github.com/align-seongjun/motion-lab-godot/issues/75)·[#88](https://github.com/align-seongjun/motion-lab-godot/issues/88)~[#92](https://github.com/align-seongjun/motion-lab-godot/issues/92)·[#123](https://github.com/align-seongjun/motion-lab-godot/issues/123)).
> 육안 2차(선행 감지 후) "확실히 부드러워졌다" 로 확인.
> **2026-09-11 개정(결정 2 감지 시점, [#123](https://github.com/align-seongjun/motion-lab-godot/issues/123))**:
> #92 육안 1차에서 riser 앞 멈칫(트레이드오프 1항)이 어색하다는 판정 → 감지를 "막힌 뒤"에서
> "닿기 전"으로 옮겨 멈칫을 없앴다. 수직만 주입·상태 없음·`step_time` 단일 노브는 그대로.
> 개정 대상: [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) 번복 조건 첫 항
> ("코어에 다시 넣기로 하면 climb-latch 로") — **코어에 넣지 않는 것으로 닫는다**(ADR-012
> 본문·휠체어 정의는 그대로). [Phase 10 계획](motion-lab-plan-phase-10) M1 절과 seam 표
> "지형 오르기" 행(클립 `climbup-1m` → 없음).

## 배경

[ADR-012]가 basic tier 를 "휠체어 모델" 로 정의하며 step-up 을 뺐고, 수직 이동은 별도
과제로 미루면서 두 갈래를 남겼다 — "짧은 climb-latch 상태로 코어에 제대로 넣거나,
`StepUpModule` 로 뗀다". [#75]가 그 결정 이슈다.

원본 `_try_step_up`(`git show 39cd69f:scenes/_legacy/player/player.gd` 285–323행)은 두
부분으로 갈린다.

- **감지** — 접지 + 진행 방향을 마주보는 벽 + 발 앞 레이로 잰 턱 높이가 `0.03~0.65` +
  윗면이 평평(`normal.y ≥ 0.7`) + 올라설 자리 머리 공간. 이 다섯 조건은 멀쩡했다.
- **이동** — 마지막 한 줄 `global_position = <턱 위>`. 한 프레임 순간이동이 [#72] jank 의
  전부였고, [PR #73](https://github.com/align-seongjun/motion-lab-godot/pull/73)이 물리는
  그대로 두고 메시·카메라만 스무딩하는 접근을 시도했으나 ADR-012 와 함께 닫혔다.
  [#90]은 "한 프레임 순간이동 재현 금지" 를 M1 조건으로 못 박았다.

#75 의 문장 "climb-latch(코어) vs `StepUpModule`" 은 서로 다른 두 축을 하나로 묶고
있다 — **어디에 두나**(코어 / 모듈)와 **어떻게 올리나**(순간이동 / 몇 프레임에 걸친
상승). "climb-latch" 는 후자의 이름이고([ADR-012] 결정 절의 표현), 파쿠르의
climb(`climb_state.gd`, 손 짚고 오르기)과는 무관하다. 이 ADR 은 두 축을 따로 결정한다.

2026-09-10 대화에서 사용자가 메커니즘의 요구를 명시했다: **계단·연석을 오를 때 수직
성분만 자연스럽게 움직이고, 수평 이동은 평소 이동 로직을 그대로 적용한다.**

## 결정

### 1. 위치 — `StepUpModule`. 코어로 되돌리지 않는다

`res://addons/motion_lab/modules/step_up_module.gd`. `Player/Modules` 밑 자식 노드
하나이고, `LocomotionModule` **뒤**에 둔다([ADR-010] 라이프사이클 훅 순서 = 우선순위).
노드를 빼면 basic 은 지금 그대로다 — 계단 앞에서 막힌다(에러 0). `test_module_isolation`
이 형제 `class_name` 참조를 차단하고, `test_training_basic`(모듈 없는 basic)의 "계단
못 넘음" 단언은 그대로 유지한다.

basic tier 정의를 세 번째로 고치지 않는다. [ADR-012]가 "휠체어로 되나?" 를 스코프 기준으로
세웠고 계단은 그 밖이다 — 마일스톤 10 의 [#89](https://github.com/align-seongjun/motion-lab-godot/issues/89)
"모듈 스켈레톤 — 노드를 빼면 basic 그대로" 도 이 전제 위에 있다.

### 2. 메커니즘 — 수직 속도 주입만. 상태 전이 없음, 위치 쓰기 없음

**FSM 상태를 새로 만들지 않는다.** 오르는 동안에도 현재 상태는 `Locomotion` 이고,
입력 → gait 속력 → `host._move()` → facing → `blend_position` → `move_and_slide()` 의
수평 경로는 한 줄도 바뀌지 않는다. 별도 `StepUp` 상태로 갈아타면 그 순간 수평 이동이
그 상태의 소유가 되어 요구와 반대가 된다.

모듈은 두 훅으로 수직 성분만 거든다:

- **`physics_post(delta)`** — `move_and_slide()` 직후. ~~`is_on_wall()` 로 막힌 뒤 감지~~ →
  **닿기 전에 감지한다(2026-09-11 개정)**: 접지 상태로 이동 중이면 발 위 4 cm 에서 진행
  방향(`bb.move_wish`, 결정 3)으로 전방 레이를 쏜다. 길이는 `body_radius + hspeed ×
  (step_time + δ)` — riser 면이 그 안에 있으면 지금 올리기 시작해야 접촉 시점에 바닥이
  모서리 위에 있다. 면(법선 y ≤ 0.5, 진행 방향을 마주봄)을 찾으면 면 바로 너머에서 아래로
  쏴 윗면 높이 `[min, max]`·평평함·머리 공간을 원본 조건 그대로 검사하고, 통과하면 목표
  높이 `target_y`·마감·latch 방향을 걸어 둔다(latch). 이미 붙어 있으면(거리 ≈ 반지름,
  hspeed ≈ 0) 같은 조건이 즉시 참이라 접촉 후 상승으로 자연 폴백한다. latch 중에는 재검증만
  — 입력이 끊기거나 방향이 latch 방향과 어긋나면(내적 < 0.5) 놓는다.
- **`physics_pre(delta)`** — latch 중이면 `host.velocity.y = rise_speed`. x/z 는 건드리지
  않는다. 이어서 `LocomotionState` 가 평소대로 x/z 를 넣고 `move_and_slide()` 를 부른다 —
  캡슐 하단(반구)이 턱 모서리를 타고 올라가고, 바닥이 모서리를 넘는 순간 수평 성분이
  풀려 그대로 걸어 나간다. 상향 속도가 있으면 Godot `CharacterBody3D` 가 floor snap 을
  스스로 생략하므로(`velocity·up > 0`) `floor_snap_length` 토글은 없다.
  `LocomotionState` 가 비접지 시 더하는 중력은 `rise_speed` 에 `-gravity.y·delta` 를
  얹어 상쇄한다(#90 에서 정하되, 상쇄 없이도 60Hz 에서 0.16 m/s 차이라 육안 무관).
- **해제** — 목표 + 2 cm 에 닿으면(마지막 프레임은 거기 정확히 닿게 주입량을 깎는다) 또는
  접지된 채 목표에 닿으면 latch 를 풀고 **남은 상향 속도를 끊는다** — 안 끊으면
  `move_and_slide` 가 그걸 탄도로 이어 0.5 계단에서 +0.6 튀어 다음 단에 착지한다(#90 실측).
  마감(`step_time × 2`)이 지나도 못 올랐으면 그냥 푼다(중력이 되돌린다).

**`global_position` 을 쓰는 코드는 이 모듈에 없다.** 콜라이더 궤적 자체가 부드럽다.
[#91] 헤드리스 테스트는 렌더 오프셋이 아니라 콜라이더 y 에 단언을 건다 — 프레임당
`Δy ≤ rise_speed·delta + ε`, 오르는 동안 단조 증가([ADR-012] 번복 조건이 요구한
"부드러운 상승 궤적 단언" 그대로).

### 3. seam — `bb.move_wish` 한 필드

모듈은 "플레이어가 어느 방향으로 가려 했나" 를 알아야 정면 벽과 측면 스침을 가른다.
`move_and_slide()` 뒤의 `velocity` 는 벽에 미끄러진 값이라 의도가 사라져 있고, 입력을
모듈이 다시 읽으면 InputMap 매핑을 두 곳이 갖게 된다. `PlayerBlackboard` 에
`move_wish: Vector3`(카메라 기준 월드 방향, 정지 시 `Vector3.ZERO`)를 두고 **writer 는
`LocomotionState`**, reader 는 이 모듈이다(필드당 writer 1개 — [ADR-010]). *2026-09-11
[ADR-019](motion-lab-adr-019-jump-module-airborne-state) 결정 4 로 writer 가 "이동을 소유한
상태"(Locomotion·Airborne, 상호 배타)로 넓어졌다 — 이 모듈은 `is_on_floor()` 도 보므로 공중
wish 를 읽어도 latch 하지 않는다.*

[ADR-012] #76 은 "basic 이 안 읽는 필드는 두지 않는다" 였다. `move_wish` 는 basic 이
어차피 매 프레임 계산하는 값을 한 줄 노출하는 것이라 비용이 0 이고, 뒤에 오는 점프
방향·슬라이드·파쿠르 부채꼴 레이가 전부 같은 "진행 의도" 를 읽으므로 이번에 연다.
이 필드 외에 되살리는 seam 은 없다 — 라우터도, `AnimationTree` 노드도, 상태도.

### 4. 전용 클립 없음

오르는 동안 Locomotion BlendSpace(walk/jog/run)가 그대로 돈다. [Phase 10 계획] seam 표가
"지형 오르기" 클립으로 적어 둔 `climbup-1m` 은 계단 한 칸마다 틀 클립이 아니라 1m 턱을
손 짚고 오르는 mantle 클립이다 — **파쿠르 행으로 옮긴다**. M1 은 클립·번들 변경 없음
(blender 레포 무관).

### 5. 파라미터 (전부 `@export`, 기본값은 #92 육안에서 조정)

| 이름 | 기본값 | 근거 |
|------|--------|------|
| `max_step_height` | 0.5 | `training_basic.tscn` 계단 riser 0.5. 원본 0.65 는 옛 세트장 "0.6 걸어오름" 블록 기준이라 근거가 사라졌고, 클립 없이 걷기 자세로 오르는 상한은 무릎 높이 근처가 자연스럽다 |
| `min_step_height` | 0.03 | 이하는 `CharacterBody3D` 가 알아서 넘는다(원본 그대로) |
| `body_radius` | 0.3 | 호스트 캡슐 반지름(`player_basic.tscn`). 전방 레이 길이와 접촉 거리의 기준(2026-09-11, `probe_forward` 0.35 를 대체) |
| `step_time` | 0.15 s | `rise_speed = rise / step_time`. 0.5 m 턱 → 3.3 m/s. 선행 감지 거리도 `hspeed × step_time` 이라 이 하나가 "얼마나 앞에서 얼마나 빨리" 를 다 정한다 — jog 에서 0.5 m 턱은 0.89 m 앞에서 시작해 45° 가상 램프, 연석 0.15 는 16° |
| `headroom` | 1.7 | 올라설 자리 위 빈 공간(원본 그대로) |

### 6. 검증 지형·테스트 ([#88]·[#91]) — basic 씬과 분리

`training_basic.tscn` 은 손대지 않는다 — "basic 은 여기서 막힌다" 의 시연이고
`test_training_basic` 의 단언이 그 위에 있다(2026-09-11 사용자 결정). step-up 레인은
**별도 씬 `scenes/training_step_up.tscn`** 이 든다: x=−8 연석 0.15→0.3 / x=0 계단
0.5×3 / x=8 턱 0.7(상한 초과 — 벽보다 낮지만 못 넘는 경계) / x=16 벽 1.2. 파랑 = 넘음
기대, 빨강 = 막힘 기대. #89 가 이 씬의 `Player/Modules` 에 `StepUpModule` 노드를 붙인다.

`tests/test_training_step_up.gd` 가 (1) 레인 기하 계약(윗면 높이·x 레인 — #91 이 단언할
숫자), (2) 모듈 없는 baseline(노드를 떼면 연석 0.15·계단 0.5 에 막힘, 관통 없음)을 건다.
#91 은 같은 파일에 모듈이 붙은 채의 오름(콜라이더 궤적 단언)·0.7 턱·1.2 벽 거부를 얹는다.

## 근거

- **요구를 곧이곧대로 만족한다** — "수직만 자연스럽게, 수평은 평소 로직" 은 상태를 갈아타는
  설계로는 안 되고 속도 성분 하나를 빌려 쓰는 설계로만 된다. 그래서 상태 없는 모듈이다.
- **[ADR-012]의 결과를 지킨다** — 휠체어 정의, `test_training_basic` 단언, #89 의 전제가
  전부 그대로다. 코어 복귀는 basic 정의 3차 개정 + 단언 뒤집기 + #89 재정의를 부른다.
- **[ADR-017] `InteractionModule` 과 같은 결의 모듈** — 자기 필요분만 seam 으로 열고
  라우터는 세우지 않는다. 다만 저쪽은 상태를 하나 등록하고 이쪽은 등록하지 않는다 —
  액션은 이동을 잠그는 게 목적이고, 오르기는 이동을 **잠그지 않는** 게 목적이라서다.
- **원본의 감지는 재사용, 이동만 교체** — [#72] 의 원인이 마지막 한 줄이었음이 확인돼
  있다. 감지를 새로 짜지 않아 리스크가 그 한 줄에 집중된다.
- **PR #73 의 "물리 접근은 whack-a-mole" 경고와 다른 조건이다** — 그때는 순간이동으로
  올려 둔 몸을 `move_and_slide` 의 snap/depenetration 이 되밀었다. 이번엔 위치를 쓰지
  않고 속도만 주니 depenetration 이 개입할 겹침이 애초에 없고, 상향 속도로 snap 도
  빠진다(점프가 그렇게 동작한다).

## 트레이드오프

- ~~**riser 마다 수평 정지 ≈ `step_time`**~~ → **2026-09-11 해소([#123])**: 닿기 전에 올리기
  시작해 오르는 내내 수평 속도가 gait 그대로다(헤드리스 단언 min 3.50/3.5). 남는 경우는
  **붙은 채 출발**뿐 — 선행 거리가 0 이라 접촉 후 상승(≈ `step_time` 멈칫)으로 폴백한다.
- **턱 앞에서 미리 뜬다** — 선행 감지의 직접 비용. jog 에서 0.5 m 턱은 0.89 m 앞부터 45°
  가상 램프를 타는 궤적이고, 도중에 돌아서면 latch 를 놓아 되돌아온다(그 순간의 높이만큼
  낙하). 이동 중 매 프레임 레이 1발(+ 후보일 때 2발) 비용은 무시할 수준.
- **촘촘한 계단은 못 본다** — 디딤판이 선행 거리(≈ `hspeed × step_time`, jog 0.5 m)보다
  짧으면 윗면 프로브가 다음 riser 를 재서 상한 초과로 본다. 그런 계단은 레벨 쪽 램프
  콜라이더로 푼다(관례) — 검증 씬 계단은 디딤판 2 m.
- **감지 → 상승 사이 1 프레임** — post 에서 걸고 다음 pre 에서 올린다(16 ms). 선행 거리에
  δ 한 프레임을 더해 상쇄.
- **다운스트림이 노드를 붙여야 한다** — [ADR-012] 트레이드오프 (a)가 이미 수용한 비용.
- **`move_wish` 는 basic 이 안 읽는 필드** — #76 원칙의 유일한 예외. 근거는 결정 3.
- **상승 중 캡슐·모서리 마찰** — 반구가 모서리를 타고 오르는 궤적은 물리 엔진 depenetration
  방향에 따라 미세하게 튈 수 있다. #91 의 Δy 상한 단언이 그 임계를 수치로 잡는다.
  실패하면 폴백은 **N 프레임 분할 이동**(`test_move` 로 매 프레임 `rise/N` 만큼 확인 후
  이동) — 여전히 한 프레임 순간이동은 아니다.

## 번복 조건

- 분할 이동 폴백까지 `move_and_slide` 와 안정적으로 맞물리지 않으면, [PR #73] 방식(물리는
  한 프레임, 렌더만 스무딩)을 **모듈 안에서** 재검토한다 — 새 ADR. 코어 복귀 사유는 아니다.
- 다운스트림 다수가 basic 만으로 문턱 처리를 요구하면 [ADR-012] 번복 조건 둘째 항대로
  `StepUpModule` 을 표준 배포에 포함할지 본다 — 역시 코어 복귀가 아니라 배포 묶음 문제다.
- ~~점프(M2)가 `bb.move_wish` 외에 "진행 의도" 표현을 하나 더 필요로 하게 되면 이 필드
  정의를 그때 넓힌다(writer 는 계속 `LocomotionState`).~~ → [ADR-019] 결정 4: 필드는 그대로,
  writer 를 Airborne 까지 넓혔다(2026-09-11).

## 관련

- [Phase 10 계획](motion-lab-plan-phase-10) — M1 절, seam 표 "지형 오르기" 행 개정
- [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) — 휠체어 정의, 이 ADR 이 닫는 번복 조건
- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈 라이프사이클·필드당 writer 1개
- [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) — 직전 모듈, 같은 "필요분만" 결
- [ADR-014](motion-lab-adr-014-one-transition-per-frame) — 상태 전이가 없으므로 해당 없음(기록용)
- 원본: `git show 39cd69f:scenes/_legacy/player/player.gd` 285–323행 · [#72] · [PR #73]
- [#123](https://github.com/align-seongjun/motion-lab-godot/issues/123) — 선행 감지 개정(2026-09-11)

[#72]: https://github.com/align-seongjun/motion-lab-godot/issues/72
[#75]: https://github.com/align-seongjun/motion-lab-godot/issues/75
[#88]: https://github.com/align-seongjun/motion-lab-godot/issues/88
[#90]: https://github.com/align-seongjun/motion-lab-godot/issues/90
[#91]: https://github.com/align-seongjun/motion-lab-godot/issues/91
[PR #73]: https://github.com/align-seongjun/motion-lab-godot/pull/73
[ADR-010]: motion-lab-adr-010-opt-in-capability-modules
[ADR-012]: motion-lab-adr-012-basic-tier-wheelchair-no-step-up
[ADR-017]: motion-lab-adr-017-interaction-verbs-before-vertical
[Phase 10 계획]: motion-lab-plan-phase-10
