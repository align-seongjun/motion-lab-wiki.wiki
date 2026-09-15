# ADR-012: basic tier = "휠체어 모델" — step-up 을 basic 에서 제거 (ADR-010 부분 대체)

> 최초 작성일: 2026-09-08
> 상태: Accepted
> 용어: "basic tier" 는 [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 로 "basic 프리셋" — 결정은 그대로.
>
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules)의 **"step-up ≤ 0.65m =
> basic tier table-stakes"** 결정을 대체한다. ADR-010 의 모듈 시스템·중립 레이어·애드온
> 추출, [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)의 `_legacy/`
> 아카이브 방향은 그대로 유효하다.
>
> **개정 (2026-09-09)**: 아래 "결정"의 basic 정의 중 **"3인칭 카메라 · 진행 방향 회전"**
> 항목은 [ADR-015](motion-lab-adr-015-dual-pov-facing-policy)가 "카메라 시점(1인칭/3인칭)과
> 몸 정면 정책(진행방향/카메라)을 각각 파라미터로 갖고, 기본값은 3인칭 + 진행방향 회전
> (= 종전 동작)"으로 개정했다. 휠체어 모델의 나머지(평지·경사만, 계단·턱은 모듈)는 유효하다.

## 배경

ADR-010 은 `LocomotionModule`(basic tier)에 **낮은 계단 걸어 오르기**(step-up ≤ 0.65m,
[#43](https://github.com/align-seongjun/motion-lab-godot/issues/43))를 넣고, 그 근거를
*"`CharacterBody3D` 에 내장 step 처리가 없어 문턱·연석에 걸리는 걸 메우는 table-stakes 지
게임이 opt-out 하는 능력이 아니다"* 로 뒀다.

그런데 그 구현(`player_host._try_step_up`)은 턱을 감지하면 콜라이더를 **한 프레임에
진행 방향으로 `STEP_FORWARD`(0.35m) + 턱 높이만큼 순간이동**시킨다(모놀리식 원본 그대로).
`training_basic.tscn` 육안 확인에서:

- 캐릭터 y 가 계단마다 툭 튄다([#72](https://github.com/align-seongjun/motion-lab-godot/issues/72)).
- 카메라 피벗이 본체에 강결합이라 시점도 같이 튀고, 시각 스무딩을 얹으면 `SpringArm3D`
  가 계단을 물어 순간 확대된다.
- "몸 전체(뒷발 포함)가 계단 위로 당겨오는" 느낌 — 0.35m 전진 순간이동 때문.

메시·카메라 시각 스무딩(`_step_visual` 지수 감쇠)을 세 번 시도했으나(`63c342f` →
`4a593b2` → `70f0fe3`, PR #73) 국소 패치의 연속이었고, 콜라이더 자체를 여러 프레임에
나눠 올리는 방식은 `move_and_slide` 의 스냅·depenetration 과 `is_on_wall()` 오실레이션에
계속 부딪혔다. RULES.md 5장 "증상 2회 이상 재발 시 설계 가정을 의심하라"에 걸린다.

## 결정

**basic tier 의 이동은 "휠체어를 탄 상태"로 정의한다.** 휠체어가 하는 것만 basic:

- WASD 이동 · 3인칭 카메라 · 진행 방향 회전 · 중력/접지 · `move_and_slide` ·
  `blend_position` 갱신 · **걸을 수 있는 경사 오르내림**(`move_and_slide` 가 `floor_max_angle`
  안에서 자연히 처리).

휠체어가 못 하는 것은 basic 이 아니다 → 전부 opt-in 모듈:

- **계단·연석·턱 넘기(step-up 포함)**, 점프, 파쿠르(mantle/vault/hang), 수영, 구역
  상호작용, 전투, 스탠스 전환, 감정표현.

`addons/motion_lab/core/player_host.gd` 에서 `_try_step_up` · `_probe` ·
`_settle_step_visual` · `_step_visual` · `STEP_*` / `STEP_VISUAL_*` 상수를 제거한다.
`LocomotionState` 는 `_try_step_up` 호출을 뗀다. basic 은 순수 `CharacterBody3D` 거동 —
계단·턱 앞에서 그냥 막힌다.

수직 이동(step-up/climb) 은 나중에 **별도 과제**로 제대로 설계한다 — 짧은 "climb latch"
상태(콜라이더를 몇 프레임에 걸쳐 올리고 전진, `is_on_wall()` 재검사 안 함)로 콜라이더
자체를 부드럽게 하거나, `StepUpModule` 로 뗀다. 어느 쪽이든 지금의 jank 를 안고 가지
않는다.

### 중립 레이어를 basic 실사용분으로 축소 (2026-09-08, [#76])

step-up 제거 후 애드온 코드를 감사해 보니, [ADR-010] 이 "모듈이 나중에 꽂을 자리"로
미리 선언해 둔 중립 레이어의 상당수가 **basic 에서 한 번도 읽히지 않는** 모놀리식 이식
잔재였다. ADR-010 의 "전부 선언해 두고 모듈은 plug-in" 방침을 **"basic 이 실제로 쓰는
것 + 걷기 자체에 필요한 것만 두고, 모듈이 붙을 때 각자 필요한 걸 다시 가져온다"** 로
바꾼다:

- **제거**: `PlayerConfig`(전 상수 미사용), `PlayerBlackboard` 필드 12개(`airborne` 등
  jump/swim/stance/combat 전용), `PlayerInputRouter`/`LeaveGroundRouter`(핸들러 0개
  no-op seam), `ActionAnim` + `AnimationTree` 의 Action/OneShot 서브트리(basic 은 액션
  클립 미재생), `AnimSet.STANCES` 의 `unarmed` 외 11개 + `loop_clips()`, `ctx` 의
  `camera`/`sensor`/`config`/`input`/`leave_ground`, `$ZoneSensor` 노드.
- **유지**: host 이동 프리미티브, `PlayerStateMachine`/`PlayerState`/`PlayerModule`
  베이스, `CameraRig`, `Loco_unarmed` BlendSpace → output 트리, `bb.applied_stance`/
  `move_walk`/`move_run`, `LocomotionModule`/`LocomotionState` 핵심 경로.

모듈을 포팅할 때는 그 모듈이 쓰는 blackboard 필드·config 상수·seam·트리 노드·stance
정의를 그 시점에 `_legacy/` + ADR-010 을 참조해 다시 넣는다. 중립 레이어의 "필드당
writer 1개" 규약([ADR-010])은 그대로다 — 다만 **필드 집합이 정적 선언이 아니라 활성
모듈의 합집합**이 된다.

### 이동 gait 3단화 (2026-09-08, [#80])

`LocomotionState` 는 모놀리식 지상 경로를 "그대로" 옮긴 것이었는데, 그 경로의
이진 속도 모델(`walk` 3.5 = Jog 클립 / `sprint` 6.0 = Sprint 클립, `Walk` 1.6 클립은
도달 불가)이 [FR-ML-031](motion-lab-req-locomotion-system)(P0 "이동 속도에 따른
애니메이션 블렌딩")을 사실상 두 포즈 왕복으로 만들었다. 여기서 **의도적으로 갈라진다**:

- **3단 gait** — `walk 1.6 / jog 3.5 / run 6.0`. 기본 = jog, `walk`(Ctrl) 모디파이어,
  `run` = `sprint`(Shift) 모디파이어. `AnimSet.STANCES` 가 3값, `PlayerBlackboard` 가
  `move_walk`/`move_jog`/`move_run`.
- **속도는 고정값 즉시 대입** — 모놀리식 지상 경로 그대로. gait 목표 속력을
  `player_host._move` 가 즉시 대입한다(방향 전환도 스냅 — 관성 미끄러짐 없음). 입력을
  놓을 때만 `move_decel`(21) 로 짧게 감속. **가속·모멘텀은 basic 이 지지 않고**, 나중에
  opt-in *enhanced movement 모듈*이 `move_accel` 류를 자기 것으로 가져간다.
  `blend_position` 만 물리와 무관하게 목표 속력으로 lerp(`BLEND_LERP` 12) — gait 전환
  시 애니메이션이 스냅되지 않도록 하는 시각 처리이지 이동 feel 이 아니다.
- **모디파이어 입력 모드** — walk/sprint 각각 HOLD/TOGGLE 을 `LocomotionModule` export
  로 고르고 런타임 전환 가능(기본 walk=TOGGLE, sprint=HOLD). 키는 InputMap 액션이라
  재바인딩 가능(전용 UI 는 별도 과제).

이건 수직 이동(#75)이 아니라 평지 이동 애니메이션 정합 문제라 "휠체어 모델" 범위
안이다 — "지상 경로를 그대로"라는 이식 원칙이 P0 요구사항과 충돌해 요구사항을 택했다.

`training_basic.tscn` 은 흰색 일색이라 경계 시연이 안 보이던 것도 이때 보완했다:
바닥(그린) / 계단·벽(적, basic 못 넘음) / 경사(블루, basic 올라감).

## 근거

- **일관된 스코프 기준** — "이 동작이 basic 에 들어가나?" 를 "휠체어로 되나?" 로 판단할 수
  있다. ADR-010 의 "table-stakes" 는 경계가 모호했다(문턱은 되고 계단은? 0.65m 는 왜?).
- **jank 의 근원 제거** — step-up 순간이동이 #72 를 포함해 이 세션 잔업 전부의 원인이었다.
  빼면 basic 이 실제로 최소가 되고, 수직 이동을 요구사항이 생겼을 때 신선하게 설계한다.
- **[ADR-011] 패턴과 일관** — 능력 8종을 on-demand 모듈로 미룬 것과 같은 결정. step-up 도
  그 목록에 들어갈 뿐이다.
- **검증 씬이 오히려 명확해진다** — `training_basic.tscn` 의 계단은 "basic 은 여기서
  막힌다"는 경계 시연, 경사는 "basic 이 하는 것"의 시연이 된다.

## 트레이드오프

- **basic 만 쓰는 다운스트림은 문턱·연석에도 걸린다** — ADR-010 이 우려한 그대로. 수용:
  (a) 그런 프로젝트는 지형을 경사로 만들거나 `StepUpModule` 을 얹으면 된다, (b) 잘못
  구현된 step-up 을 코어에 박아 두는 것보다 없는 게 낫다, (c) 나중에 제대로 된 step-up
  을 코어에 다시 넣는 선택지는 열려 있다(그때 climb-latch 로).
- **`#43`(step-up) 작업이 사실상 되돌려진다** — 모놀리식 `_legacy/player/` 의 `_try_step_up`
  은 그대로 남아 있어(아카이브), 나중에 참조는 가능하다.
- **ADR 3개가 basic tier 정의를 나눠 갖는다**(010 도입 · 011 아카이브 · 012 휠체어). 통합
  스냅샷과 glossary `basic tier` 항목이 최신 정의를 담는다.

## ADR 관계

- **[ADR-010](motion-lab-adr-010-opt-in-capability-modules)**: "step-up ≤ 0.65m = basic
  table-stakes" 부분만 대체. 모듈 시스템·중립 공유 레이어·`class_name` 결합 차단·입력/
  leave-ground seam·`res://addons/motion_lab/` 애드온 추출은 유효.
- **[ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)**: 무영향 — `_legacy/`
  아카이브, B–G on-demand 포팅, `training_basic.tscn` 검증 교체는 그대로.
- **[ADR-001](motion-lab-adr-001-single-oneshot-action-node)**: 불변.

## 번복 조건

- step-up 을 코어에 다시 넣기로 하면, 이번엔 climb-latch(콜라이더를 몇 프레임에 걸쳐
  올리는 짧은 상태)로 구현하고 `test_training_basic.gd` 에 부드러운 상승 궤적 단언을 건다.
  → **2026-09-10 [ADR-018](motion-lab-adr-018-step-up-module-vertical-only)**: 코어 복귀 안 함 —
  `StepUpModule` 로 결정(부드러운 상승 궤적 단언은 그쪽 #91 이 진다).
- 다운스트림 다수가 basic 만으로 문턱 처리를 요구하면 `StepUpModule` 을 표준 배포에
  포함할지 재검토.
