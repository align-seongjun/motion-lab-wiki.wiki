# Phase 10 — basic 이후 능력 모듈 로드맵 (수직 이동부터)

> 최초 작성일: 2026-09-09
> 근거: [ADR-010](motion-lab-adr-010-opt-in-capability-modules) (모듈 시스템) ·
> [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive) (on-demand 포팅) ·
> [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) (휠체어 모델 = 무엇이 모듈인가)

## 목표

basic tier("휠체어 모델")가 Phase 9로 닫혔다. 이 문서는 **그 위에 무엇을 어떤 순서로
얹을지**를 복잡도·구현 난이도 기준으로 정리하고, 착수 단위(마일스톤)로 나눈다.

ADR-011이 능력 8종을 "다운스트림 수요 확정 시 on-demand 포팅"으로 재정의했으므로 이
로드맵은 **고정된 실행 순서가 아니라 우선순위 판단의 근거**다. 수요가 특정 능력을 먼저
부르면 그 능력을 앞당기되, 아래 "seam 부채" 표가 그때의 실제 비용을 알려준다.

## 난이도를 결정하는 변수 — seam 부채

[ADR-012] [#76](https://github.com/align-seongjun/motion-lab-godot/issues/76)이 중립 레이어를
basic 실사용분까지 축소하면서, 모놀리식이 갖고 있던 공용 seam이 대부분 트리에서 빠졌다.
따라서 능력 하나의 비용은 다음 합이다:

```
비용 = 그 능력 자체 + 그 능력이 처음으로 되살려야 하는 공용 seam
```

**seam은 최초 부담자가 전액 낸다.** 그 뒤 같은 seam을 쓰는 모듈은 거의 공짜다 — 순서를
정할 때 이게 가장 큰 변수이며, "코드 줄 수"는 오해를 부른다(점프는 레거시 82줄이지만
seam 2개를 함께 갚아야 한다).

| seam | 현재 | 최초 부담자 | 비고 |
|------|------|-------------|------|
| `ActionAnim` + `AnimationTree` Action/OneShot 서브트리 | ~~#76으로 제거~~ → **[ADR-017] Phase 12 가 최소형으로 개방**(단일 슬롯, `ensure_action_slot`) | ~~점프~~ → **상호작용**(필요분만) — 점프는 hold 루프·크로스페이드를 **확장** | `jump-start/air/land`은 BlendSpace 밖 단발 클립 |
| ~~`LeaveGroundRouter` + `bb.airborne`/`air_time`/`jump_lock`~~ → **[ADR-019](motion-lab-adr-019-jump-module-airborne-state) `bb.airborne` 1필드 + `Airborne` 상태**(라우터 없음 — 훅 순서 = 우선권, `air_time`/`jump_lock` 은 모듈 사설) | #76으로 제거 → M2 에서 개방 | **점프** | 파쿠르·수영은 훅 순서로 앞에 서고, 그래도 안 풀리면 그때 라우터([ADR-019] 번복 조건) |
| `PlayerInputRouter` (자유 입력 사다리) | #76으로 제거 — **[ADR-020](motion-lab-adr-020-crouch-stance-override) 결정 3: 크라우치도 안 세움**(자식 순서 + `current_name` 게이트) | ~~크라우치~~ → **슬라이드**(sprint 중 `C` 충돌이 생기는 첫 모듈) | 프레임당 "한 동작" early-return 규약 |
| `AnimSet.STANCES` 데이터 주도화 | ~~`const` 고정~~ → ~~[ADR-020] 결정 2 로 등록형~~ → **[ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 로 리소스 레지스트리**(`stances/*.tres` `Stance` Resource + core `StanceLayer` 가 유일한 writer, 액션 정책 `resolve()` 포함) | ~~스탠스~~ → **크라우치**(두 번째 stance 가 먼저 왔다) → 레이어는 ADR-023 이 상환 | 새 스탠스(prone 등) = `.tres` + writer 모듈 하나. 12스탠스 `StanceModule` 인계 규약은 더 필요 없다 |
| 물 감지 `bb.in_water` | 레거시에선 `ZoneInteractor` 소유 | **수영** | 마이크로 water sensor 분리 선행([ADR-010] 트레이드오프에 별건으로 명시) |
| `ZoneManifest` + 세트장 | [ADR-013](motion-lab-adr-013-retire-legacy-archive)로 트리에서 제거 — **[ADR-017]로 포팅 안 함 확정** | ~~구역 상호작용~~ (상호작용은 구역 없이 Phase 12 로 감) | 되살리려면 새 ADR |

## 능력별 복잡도·난이도

포팅 원본은 전부 git 이력 앵커 `godot 39cd69f`에 있다([ADR-013]) —
`git show 39cd69f:<경로>`. 클립은 82개 `quaternius` + 4개 `m2m` 보유분 기준.

| 능력 | 개념 복잡도 | 구현 난이도 | 되살릴 seam | 클립 | 포팅 원본 |
|------|-------------|-------------|-------------|------|-----------|
| 지형 오르기(step-up) | 중 | 중 — [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) `StepUpModule`, 상태 없이 수직 속도만 주입 | `bb.move_wish` 1필드(writer LocomotionState) | **없음** — Locomotion 블렌드 그대로(`climbup-1m` 은 파쿠르로) | `_try_step_up` 감지 5조건 재사용, 순간이동 한 줄만 교체 |
| 점프 | 낮 | 중~높 — [ADR-019](motion-lab-adr-019-jump-module-airborne-state) `JumpModule` + `Airborne` 상태, seam 2개 상환(Action 은 확장분만) | ActionAnim 확장(hold·next·2슬롯 xfade), `bb.airborne`, `Airborne` 상태 | `Jump_Start`/`Jump_air`/`Jump_Land` (`jump.glb`) | `states/airborne_state.gd` 82줄 — 조향·물·닌자·구역 결합은 뗌 |
| 가속·모멘텀(enhanced movement) | 낮 | 낮 — 신규, seam 0 | 없음 | 기존 BlendSpace | 없음(신규) |
| 크라우치 | 낮 | 낮~중 — [ADR-020](motion-lab-adr-020-crouch-stance-override) `CrouchModule`, 상태 없이 스탠스 오버라이드 + 콜라이더 수축/천장 검사 → [ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 로 효과 적용은 `StanceLayer`, 모듈은 writer | ~~입력 라우터~~ → `bb.applied_stance` writer + `STANCES` 등록형 | `crouch-idle`/`crouch-walk` (`crouch.glb`) | `_free_input` 의 `C` 분기 + `_apply_stance` 규약 |
| 슬라이드 | 중 | 중 | 입력 라우터, Action | `slide-start`/`slide`/`slide-exit` | `states/slide_state.gd` 61줄 |
| 수영 | 중 | 중~높 | 물 감지 마이크로 모듈, 부력 | `swim-fwd`/`swim-idle` | 부력 분기(locomotion/airborne) |
| 파쿠르(mantle/vault/hang) | 높 | 높 — 부채꼴 레이, 점프키 우선권 | leave-ground(점프 뒤) | `climbup-1m`(지형 오르기에서 이관, [ADR-018]), `ledge-hang`(m2m) | `ledge_sensor.gd` 121 + `climb_state` 80 + `hang_state` 58 |
| 스탠스 전환 | 중 | 중~높 | `STANCES` 데이터화, Transition 노드, 입력 | 12스탠스 클립군 | `_set_stance` + 원본 `AnimSet` |
| 감정표현 | 낮 | 낮 (Action seam 이후) | Action, 입력 | `dance-simple`/`yes`/`idle-talking` | `_emote_input` |
| 전투 | 높 | 높 — 히트박스·더미 필요 | Action, 입력 | `sword-*`/`punch-jab`/`shield-*`/`spell-*` | `combat.gd` 165 + `combo_state` 101 |
| ~~구역 상호작용~~ → 상호작용 액션 | 낮 | **낮 — [ADR-017] Phase 12 완료**(구역 시스템 없이 단발 액션만) | Action(최소형) | `interact` | ~~745줄~~ → `interact()` 의 `"lever"` 분기 1줄 + `ActionAnim` 원본(`6d7146e^`) |

## 착수 단계 (마일스톤)

> **2026-09-10 개정([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical))**: 퍼즐 장르 가정으로 [Phase 12(상호작용 액션 — 레버·버튼 단발 클립)](motion-lab-plan-phase-12)가 M1 앞으로 갔다. 아래 seam 표의 `ActionAnim` 최초 부담자는 점프가 아니라 Phase 12 의 `InteractionModule`(최소형 — 단일 슬롯, hold/sticky/next 없음)이고, `ZoneManifest` + 세트장 행은 "포팅 안 함" 으로 닫혔다. M1~M4 자체는 그대로다.

y축(수직 이동)이 다음 과제다. **단 y축 안에서도 둘로 갈린다** — 지형 오르기는 seam 부채가
0이고 점프는 2개다. 싼 쪽으로 수직 이동 설계를 먼저 확정한 뒤 점프에서 seam을 갚으면
M3 이후가 전부 싸진다.

### M1 — 수직 이동 I: 지형 오르기

> **완료 2026-09-11** — [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) Accepted,
> godot `feat/phase-10-m1-step-up`(#75·#88~#92·#123), FR-ML-036. 육안 2차 통과.

계단·연석·턱을 넘는다. [ADR-012]가 명시적으로 남긴 숙제이며 [#75]가 그 설계 이슈다.
seam은 `bb.move_wish` 한 필드뿐이라 basic 위에 순수 가산이고, 육안 검증이 즉시 가능하다.

- 설계 결정(ADR): ~~climb-latch를 코어에 되돌릴지 `StepUpModule`로 뗄지~~ → [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) `StepUpModule`, FSM 상태 없이 `physics_pre` 에서 `velocity.y` 만 주입(수평은 Locomotion 불변), 클립 없음 — [#75]
- 검증 지형: **별도 씬** `training_step_up.tscn`(basic 씬은 불변) — 연석 0.15→0.3·계단 0.5×3·상한 초과 턱 0.7·벽 1.2. `test_training_step_up.gd` 가 레인 계약 + 모듈 없는 baseline
- 모듈 스켈레톤: 노드를 빼면 basic 그대로(에러 0)임을 격리 테스트로 고정
- 오르기 구현: 결정된 방식대로. **ADR-012가 폐기한 "한 프레임 순간이동"을 재현하지 않는다**
- 헤드리스 테스트: 낮은 단차 오름 / 높은 턱 막힘 / y 튐 임계
- 선행 감지(#123, 육안 1차 피드백): 닿기 전에 올리기 시작해 riser 앞 멈칫 제거 — ADR-018 결정 2 개정
- 육안 확인 + 문서 마감

### M2 — 수직 이동 II: 점프

> **완료 2026-09-11** — [ADR-019](motion-lab-adr-019-jump-module-airborne-state) Accepted,
> godot [마일스톤 15](https://github.com/align-seongjun/motion-lab-godot/milestone/15)
> (#125 설계·#126~#132), blender [#12](https://github.com/align-seongjun/motion-lab-blender/issues/12) 번들, FR-ML-037.
> 육안 피드백 7건 반영(라벨·코요테 표시·낮은 낙차·모듈 검증 씬 원칙·연속 점프·공용 HUD). 보류:
> 낙하 팔 벌림 포즈 → blender [#13](https://github.com/align-seongjun/motion-lab-blender/issues/13),
> 복합 검증 씬 → godot [#133](https://github.com/align-seongjun/motion-lab-godot/issues/133).

`ActionAnim` + Action/OneShot 서브트리와 leave-ground seam 을 **여기서 상환**한다.
그래서 M1보다 비싸지만, 파쿠르·수영이 뒤에 같은 seam을 공짜로 쓴다.

- 설계 결정(ADR): ~~Airborne 상태 경계·leave-ground seam 범위·공중 조향~~ → [ADR-019](motion-lab-adr-019-jump-module-airborne-state)
  `Airborne` 은 상태(지상 전용 동작의 경계), seam 은 `bb.airborne` 1필드(라우터 없음),
  공중 조향은 가속만(`air_accel`, 상한 `max(이륙 속력, walk)`, 놓으면 관성 — M3 가속 모델의
  부분집합. 입력→wish 는 host 프리미티브로) — #125
- ~~Action 재생 seam 복원~~ → [ADR-017] 이 최소형으로 열어 둠. 여기서는 **확장**만 —
  hold 루프·`next` 체인·ActionA/B `ActionMix` 크로스페이드 (#127)
- ~~leave-ground seam 복원 + `bb.airborne`/`air_time`/`jump_lock`~~ → `bb.airborne` 만
  blackboard(writer `JumpModule`), 나머지 둘은 모듈 사설 (#128)
- `JumpModule` + `Airborne` 상태 포팅 — 레거시의 `_free_input`/`ctx.zone`/`_in_water`/
  `_ninja_air`/`ctx.ledge` 결합은 **떼어내고** 옮긴다(그 모듈들이 아직 없다). 이륙·낙하·
  착지 판정은 모듈 훅(`pre`/`post`), 상태는 공중 물리만 (#129)
- 코요테 타임 0.2·점프 락아웃 0.12, [ADR-014](motion-lab-adr-014-one-transition-per-frame)(프레임당 전이 1회) 준수
- 클립: tier 번들 `jump.glb`(`Jump_Start`/`Jump_air`/`Jump_Land`, blender #12 → godot #126)
- 검증 씬 `training_jump.tscn`(basic 씬 불변, 4레인 — 낙하 턱·오르는 단 0.8·못 오르는 단
  1.5·간격 1.5 m) + `test_training_jump`(레인 계약 + 모듈 없는 baseline) (#130)
- `test_jump` 격리 + 골든패스 헤드리스 (#131) · 육안 + 문서 마감 (#132)

### M3 — 지상 이동 확장

> **2026-09-12 개정([ADR-020](motion-lab-adr-020-crouch-stance-override))**: 세 항목을 한 마일스톤에
> 묶기엔 커서 항목별로 나눈다. 사용자 선택으로 **크라우치가 먼저**(M3-I). 라우터는 크라우치에서
> 안 세우고([ADR-019] 결정 2 와 같은 잣대) 슬라이드 때 재판단 — "라우터 상환" 은 M3 의 전제가
> 아니라 슬라이드의 조건부 부채가 됐다.

basic이 의도적으로 지지 않은 것들을 얹는다.

#### M3-I — 크라우치

> **완료 2026-09-12** — [ADR-020](motion-lab-adr-020-crouch-stance-override) Accepted, godot
> `feat/phase-10-m3-crouch`([마일스톤 16](https://github.com/align-seongjun/motion-lab-godot/milestone/16)
> #144 설계·#145~#151), blender [#15](https://github.com/align-seongjun/motion-lab-blender/issues/15) 번들, FR-ML-039.
> 육안 피드백 2건 반영: 자동 기립 제거(기립은 키 이벤트에만, 거부 시 의사 소멸 + `stand_refused`) ·
> 슬래브 가장자리에 절반 이상 벗어났으면 옆으로 밀려나며 기립.

- 설계 결정(ADR): 스탠스 오버라이드(상태 없음, `CrouchModule` 이 `bb.applied_stance` 첫 writer) ·
  `STANCES` 등록형(`ensure_stance` + `Stance` Transition, `gait_speed` 클램프) · 라우터 없음 ·
  콜라이더 1.8 → 1.2 + 천장 검사(못 서면 유지) + 리그 `eye_offset` · 토글 기본/HOLD 옵션, 지상에서만,
  공중에서도 스탠스 유지(크라우치 점프) — #144
- `crouch.glb`(`Crouch_Idle`·`Crouch_Walk`, blender #15 → godot #145) + `crouch` 액션 기본 등록
- `AnimSet` 등록형 + `ensure_action_slot` 순서 독립 (#146) → `CrouchModule` 스켈레톤 (#147) →
  콜라이더·천장·눈높이 (#148)
- 검증 씬 `training_crouch.tscn`(낮은 통로 1.4 · 통로 안 기립 거부 · 높은 통로 2.2, basic 씬 불변) +
  스모크 (#149) · `test_crouch` 격리 + 골든패스 (#150) · 육안 + 문서 마감 (#151)

#### M3-II — enhanced movement(가속·모멘텀)

[ADR-012]가 basic에서 빼며 명시적으로 위임한 몫. `_move` 프리미티브의 즉시 대입을 가속 모델로
— basic 은 그 모델의 퇴화 케이스(가속 ∞)라 노드를 빼면 그대로. `air_accel`([ADR-019] 결정 4)이
이미 그 모델의 공중 파라미터다. 포팅 원본 없음(레거시도 즉시 대입).

#### M3-III — 슬라이드

크라우치의 `C` 와 충돌하는 첫 모듈 — 자식 순서로 앞에 서서 sprint + 이동 중 `C` 를 잡는다.
그걸로 안 풀리면 여기서 `PlayerInputRouter` 를 세운다([ADR-020] 번복 조건).

### M4 이후 — 수요 확정 시

파쿠르 → 스탠스 → 수영 → 감정표현 → 전투 → 구역 상호작용. 위 표의 seam·클립·포팅 원본을
근거로 그 시점에 마일스톤을 연다. 구역 상호작용은 세트장 재건이 동반되므로 단독 능력이
아니라 별도 Phase로 본다.

## 함께 정리되는 별건

이미 식별돼 있고 이 로드맵의 특정 단계가 트리거인 것들:

- ~~`AnimSet.STANCES` 데이터 주도화 — **스탠스 착수 직전**(두 번째 stance가 생길 때)~~ → **[ADR-020] 로 갚음**(두 번째 stance = 크라우치, M3-I #146)
- 애드온 InputMap 액션 선언 — 애드온을 외부 프로젝트로 낼 때
- 에셋 범위 → [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)으로 결정됨(tier별 번들 1개, 참조 `{tier}/{클립}`, 풀은 애드온 밖 `assets/pool/`). 트리거를 "M3 이후"에서 **이 Phase 착수 전**으로 앞당긴다 — 모듈이 첫날부터 그 규칙 아래 만들어지도록
- Dormant 아키텍처 문서 6종의 `_legacy/` 경로 repoint([ADR-013] 결정 3)

## 범위 밖

- 게임 장르·플랫폼 확정(Phase 4) — 이 로드맵은 장르와 무관한 기반 정비다
- `AnimationTree` 단일 OneShot 구조([ADR-001](motion-lab-adr-001-single-oneshot-action-node)) 변경
- 클립 자체의 품질 보정(루프 이음매 등) — 측정 레이어가 [ADR-013]으로 사라져 필요 시 새로 세운다
