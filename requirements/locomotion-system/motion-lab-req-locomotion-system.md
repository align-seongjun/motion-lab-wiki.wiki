# 이동·스탠스 시스템

## 개요
캐릭터가 들고 있는 무기/상태("스탠스")에 따라 대기·걷기·달리기 애니메이션 세트를 통째로 갈아끼우는 시스템. 스탠스별 이동 속도와 블렌드 포인트는 `scenes/player/anim_set.gd`의 `STANCES` 테이블에서 정의한다.

## 기능 요구사항

### FR-ML-030: 스탠스 목록
- **우선순위**: P0
- **설명**: 맨손·검·방패·권총·마법·좀비·운반·횃불·랜턴·정장·웅크리기·수영, 총 12개 스탠스를 지원한다.
- **수용 기준**: 각 스탠스 진입 키(`STANCE_KEYS`) 입력 시 대응 이동 애니메이션 세트로 전환된다([motion-lab-req-validation](motion-lab-req-validation)로 확인).

### FR-ML-031: 이동 속도 블렌딩
- **우선순위**: P0
- **설명**: 스탠스마다 걷기/달리기 실제 이동 속도가 다르며, 수평 속력에 따라 대기→걷기→달리기 애니메이션이 부드럽게 블렌딩된다.
- **수용 기준**: 이동 입력 중 스켈레톤 포즈가 매 프레임 갱신된다(정적 포즈에 고정되지 않음).

### FR-ML-032: 웅크리기/수영 오버레이
- **우선순위**: P1
- **설명**: 웅크리기·수영은 현재 스탠스와 무관하게 이동 세트를 일시적으로 덮어쓴다.
- **수용 기준**: 물 구역에 들어가면 스탠스와 상관없이 수영 세트로 전환되고, 나오면 원래 스탠스로 복귀한다.

### FR-ML-033: 1인칭/3인칭 양용 조작
- **우선순위**: P1
- **설명**: 카메라 시점(1인칭/3인칭)과 몸의 정면 정책(진행 방향/카메라)을 **독립 파라미터**로 갖고, 런타임에 각각 전환된다([ADR-015](motion-lab-adr-015-dual-pov-facing-policy)). 쓰는 조합은 TP+MOVEMENT(기본) · FP+CAMERA(1인칭) · TP+CAMERA(3인칭 조준) 3종.
- **수용 기준**: 두 축을 각각 토글해도 서로를 강제하지 않는다. 기본값(TP+MOVEMENT)에서 Phase 11 이전과 조작감·애니메이션이 같다.

### FR-ML-034: 방향별 이동 속력 상한
- **우선순위**: P1
- **설명**: `CAMERA` facing 에서 이동 속력은 그 방향으로 애니메이션이 표현할 수 있는 최대(블렌드 껍질 반경)를 넘지 않는다 — 넘으면 BlendSpace2D 가 껍질 위로 클램프해 "뛰는데 걷는 모션" 이 된다.
- **수용 기준**: 순수 옆·뒤는 walk 속력으로 수렴하고, 앞 대각은 전방과 같은 3단 gait 가 산다. `MOVEMENT` facing 에는 상한이 걸리지 않는다.

### FR-ML-035: 1인칭에서 자기 몸 처리
- **우선순위**: P1
- **설명**: 1인칭에서는 눈이 두개골 안이므로 최소한 머리를 지운다. 단일 메시라 "머리만 안 그리고 그림자는 온전" 이 불가능해 두 모드(`HIDE_BODY`/`HIDE_HEAD`)를 파라미터로 제공한다([ADR-015] 결정 5).
- **수용 기준**: 1인칭에서 머리가 보이지 않는다. 모드를 런타임에 바꿔도 이전 방식이 남지 않는다. 렌더 상태는 로컬 시점 주체인 폰에만 걸린다(멀티에서 남의 몸은 온전).

### FR-ML-036: 계단·연석 걸어 넘기 (opt-in `StepUpModule`)
- **우선순위**: P1
- **설명**: `Player/Modules` 밑에 `StepUpModule` 노드를 두면 `max_step_height`(기본 0.5m) 이하의 턱·연석·계단을 걷는 애니메이션 그대로 넘는다. 수직 성분만 `step_time`(0.15s) 에 걸쳐 부드럽게 오르고 수평 이동 로직은 Locomotion 불변, FSM 상태 없음, 한 프레임 순간이동 없음([ADR-018] 결정 2). 닿기 전에 올리기 시작해 riser 앞에서 수평이 멈추지 않는다(#123). 노드를 빼면 basic 그대로(휠체어 모델, 막힘).
- **수용 기준**: `training_step_up.tscn` 에서 연석 0.15/0.3·계단 0.5×3 은 넘고 턱 0.7·벽 1.2 는 막힌다. 오르는 동안 콜라이더 y 는 프레임당 `rise/step_time·δ` 이하로 단조 상승, 수평 속력은 gait 그대로, 상태는 `Locomotion`. 모듈 없는 basic 은 연석 0.15 에도 막힌다.

### FR-ML-037: 점프·낙하·착지 (opt-in `JumpModule` + `Airborne` 상태)
- **우선순위**: P1
- **설명**: `Player/Modules` 밑에 `JumpModule` 노드를 두면 Space(`jump`)로 이륙(`jump_velocity` 4.6 → 정점 ≈ 1.08 m), 발판에서 걸어나가면 낙하, 접지하면 착지한다. 공중은 FSM `Airborne` 상태 — 지상 전용 동작(상호작용 E·step-up latch)이 점프를 몰라도 `Locomotion` 가드 하나로 꺼진다. 코요테 창 0.2 s(막 벗어난 뒤에도 점프 성립, `is_coyote` 관측), 락아웃 0.12 s, 발밑 `fall_probe`(0.6 m) 안에 바닥이 있으면 낙하 상태로 안 간다(연석·계단 내려서기). 공중 조향은 가속만(`air_accel` 6.0, 상한 `max(이륙 시 수평 속력, walk)`, 놓으면 관성). 클립 `Jump_Start → Jump_air(hold) → Jump_Land`(번들 `jump.glb`), 정지 착지만 착지 클립·이동 착지는 곧장 걷기. 게임 훅 `jumped`/`landed` 시그널 + `jump() -> bool`([ADR-019](motion-lab-adr-019-jump-module-airborne-state)).
- **수용 기준**: `training_jump.tscn`(basic + JumpModule 만)에서 0.8 단은 점프로 오르고 1.5 단은 막히며, 덱 끝에서 걸어나가면 `Airborne` 을 거쳐 착지하고, sprint 점프로 1.5 m 간격을 넘는다. 모듈 없는 basic 은 Space 무반응·0.8 단 막힘·낙하해도 `Locomotion`. 2단 점프 없음, 공중 E 무시, 연석 0.3 오르내림에 낙하 상태·클립 없음, 이동 착지 직후 재점프에도 클립이 보인다.

### FR-ML-100: 스탠스 × 액션 매트릭스 (core 스탠스 레이어 + `Stance` 리소스)
- **우선순위**: P1
- **설명**: `player_host` 가 항상 세우는 core 객체 `StanceLayer`(`ctx.stance`, basic 은 `unarmed.tres` 하나)가 `bb.applied_stance` · `Stance` Transition · 캡슐 shape/position · 카메라 눈높이의 **유일한 writer** 다. 스탠스는 데이터 — `addons/motion_lab/stances/<이름>.tres`(`Stance` Resource) 하나가 모습(`gaits`/`strafe`/`diagonals`) · 몸(`capsule_height`) · 액션 정책(`upper_body_actions` · `full_body_actions` · `forbidden_actions` · `exit_actions` · `params`)을 담고, `AnimSet.STANCES` 는 리소스에서 채우는 런타임 레지스트리다. 모듈은 두 분류: **액션 모듈**(Interaction `UPPER` · Jump `FULL` · StepUp `NONE`)은 `ACTION`/`BODY` 를 선언하고 시작 지점에서 `ctx.stance.resolve(ACTION, BODY, action_clips())` 한 줄 — 답은 base 원본 / 상체 마스크(첫 `spine*` 본 서브트리 OneShot filter) / 전부 치환 / 이탈(`request(BASE)` + `delay`) / 금지·미기입·거부(`{ok: false}` + `action_refused(action, reason)`, **조용한 폴백 없음**); 수치는 `param()`(이탈 중엔 빠져나온 행). **스탠스 writer**(Crouch)는 자기 `.tres` 를 `register()` 하고 키를 `request()` 로 옮긴다 — 더 높은 캡슐로 갈 때만 천장 검사(가장자리 밀어내기 포함). 이탈 액션은 `action_ended()` 로 끝을 알리고 `return_to_stance` 면 그 순간 복귀 + 끝 클립 `stop_at`. 첫 행 `crouch.tres`: `interact` 마스크 · `jump` 이탈(takeoff_at 0.4 · return false · 0.33/0.3 · `crouch/Hit_Chest`, `jump_velocity` 6.0) · `step_up.max_step_height` 0.25. 카메라 리그 `follow_y_smoothing` 0.18(3인칭 피벗 Y 지수 추종, basic 에도) · `eye_offset_speed` 1.2 ([ADR-023](motion-lab-adr-023-stance-layer-action-matrix)).
- **수용 기준**: 게이트 `tests/run.sh` 18종 통과, 경고 0 — `test_stance_layer`(register 멱등 · request 네 가지 한 프레임 · 천장/가장자리/깊숙이 · 이탈 resolve/action_ended/param) · `test_stance_matrix`(`player_*.tscn` + 애드온 전체 스탠스 파일 × 액션 모듈 셀 전부 ok/forbidden, unspecified 0 — 셀 하나를 비우면 실패) · `test_interaction`(앉은 채 E 마스크, 머리 1.02 m; `upper_body_actions=false` 스탠스는 unspecified) · `test_jump`(unspecified/부분 치환/forbidden/항등 치환 + param 6.0; 이탈 — 즉시 unarmed·캡슐 1.8·0.1 s 뒤 이륙·정점 1.89·return_to_stance 양쪽·지연 중 취소) · `test_crouch`(키 경로 반동 점프·통로 안 거부 + `Hit_Chest` 마스크) · `test_action_anim`(마스크 54본 on/off·stop_at) · `test_camera_rig`(Y 추종 지수·0 즉시·FP 제외) · `test_training_combined`(#133 씬). `grep '"crouch"' modules/{interaction,jump,step_up}_module.gd` 0건. 육안: `training_combined.tscn` 에서 앉은 채 E(상체만) · 통로 안 Space(거부 + Hit_Chest, HUD 거부 행) · 열린 곳 Space(반동 점프로 1.3 m 블록) · 앉은 채 계단(0.2 넘고 0.5 막힘).

### FR-ML-101: 프리셋 씬 — explorer · platformer
- **우선순위**: P2
- **설명**: [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 결정 3 "프리셋 = 씬" 의 첫 실체([#173](https://github.com/align-seongjun/motion-lab-godot/issues/173)~[#175](https://github.com/align-seongjun/motion-lab-godot/issues/175), 애드온 v0.4.0). `addons/motion_lab/scenes/player_<프리셋>.tscn` 은 `player_basic.tscn` 을 **상속**해 `Modules` 밑에 모듈을 올바른 자식 순서로 붙여 둔 씬이다 — 코드 0, 번들 0(모듈이 자기 번들을 싣는다). **explorer** = `InteractionModule → CrouchModule`(레버·문 조작 + 낮은 통로 탐색, 앉은 채 E 는 상체 마스크 S1) · **platformer** = `JumpModule → CrouchModule`(점프 + 반동 점프 S2′, 천장 아래선 거부 + `Hit_Chest`). 프리셋은 "검증된 조합 + 자식 순서" 의 편의이지 호환·버전 단위가 아니다 — 소비자는 노드를 빼거나 basic 에 직접 붙여 자기 조합을 만들어도 된다. 프리셋별 검증 씬은 두지 않는다(조합 육안은 `training_combined.tscn`, [가이드라인](motion-lab-guide-module-scenes)).
- **수용 기준**: `tests/test_presets.gd`(게이트 19번째) — 두 씬 모두 루트가 `player_basic.tscn` 인스턴스 · `Modules` 자식 순서 · basic 노드 6종 그대로 · 부착 시 `unarmed` + `ctx.anim`. explorer: 앉은 채 E → `Interaction` + `filter_enabled` + 이동 잠금, 끝나도 crouch, 거부 0, 기립 후 E 는 전신. platformer: 선 채 Space 정점 ≈ 1.08, 천장 1.4 아래 앉은 채 Space → `action_refused(jump)` + `crouch/Hit_Chest` 마스크 + 숙인 채 · 열린 곳 앉은 채 Space → 그 프레임 기립, 0.1 s 뒤 `Airborne`, 정점 > 1.5, 선 채 착지. `test_stance_matrix` 가 `player_*.tscn` 을 자동 집계해 셀 `unspecified 0`. `tests/verify_addon_import.sh` 가 빈 프로젝트에서 두 씬을 인스턴스해 순서·`unarmed` 확인.

### FR-ML-039: 크라우치 (opt-in `CrouchModule`, 스탠스 writer)
- **우선순위**: P1
- **설명** ([ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 개정 — 효과 적용은 FR-ML-100 의 레이어로, 이 FR 은 입력 정책·소비자 API): `Player/Modules` 밑에 `CrouchModule` 노드를 두면 C(`crouch`, 기본 토글 · HOLD 옵션)로 숙이고 일어선다. FSM 상태가 아니라 **스탠스 writer** — 모듈은 키 이벤트를 `ctx.stance.request(&"crouch" / BASE)` 로 옮기고 `stances/crouch.tres`(`stance` export)를 레이어에 등록할 뿐이며, 레이어가 `bb.applied_stance` · `Stance` Transition(xfade 0.25) · 캡슐 · 눈높이를 바꾼다. 종전 서술(모듈이 직접 적용): `LocomotionState` 는 무변경으로 `Loco_crouch`(`Crouch_Idle` 0 / `Crouch_Walk` 1.6, 옆·뒤도 `Crouch_Walk`)와 gait 속력(없는 jog/run 은 walk 1.6 으로 클램프 — 모디파이어 무효)을 읽는다. 캡슐은 1.8 → `crouch_height`(1.2) 복제본(씬 리소스 불변), 리그 `eye_offset` −0.6(3 m/s 추종). 일어서기는 서 있는 캡슐 윗부분 프로브(`intersect_shape`)가 비어야 하고, 겹치면 접촉 법선 수평 성분으로 반경(0.3)까지 밀어 빠질 수 있을 때만(절반 이상 벗어난 가장자리) 밀려나며 기립, 아니면 거부(`stand_refused`). 기립은 **키 이벤트 프레임에만** 시도하고 거부되면 의사를 버린다(자동 기립 없음). `is_stand_blocked` 는 숙인 채 지금 못 일어서는 자리(의사 무관). 지상(`Locomotion`)에서만 입력을 읽는다. ~~숙인 채 Space 는 `JumpModule` 이 평소대로 이륙하며 스탠스는 유지된다(크라우치 점프)~~ → [ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 로 **반동 점프**(FR-ML-100 의 이탈 셀 — 그 프레임 기립, 0.1 s 뒤 6.0 m/s 이륙, 착지 후 선 채; 통로 안이면 거부 + `Hit_Chest`). 게임 훅 `crouched`/`stood_up`/`stand_refused` + `set_crouching(bool) -> bool`([ADR-020](motion-lab-adr-020-crouch-stance-override)).
- **수용 기준**: `training_crouch.tscn`(basic + CrouchModule 만)에서 서서는 천장 1.4 m 슬래브 앞에 막히고 숙이면 지나며, 긴 통로 안에서 C 는 거부(빨간 오버레이·HUD "기립 불가")되고 걸어 나와도 숙인 채이며 다시 C 로 일어선다, 슬래브 끝에 절반 이상 벗어난 채 C 는 옆으로 밀려나며 일어선다, 2.2 m 통로는 서서 지난다. 모듈 없는 basic 은 C 무반응·`Stance` 노드 없음·캡슐 불변. 숙인 채 전진은 Shift/Ctrl 과 무관하게 1.6, `CAMERA` facing 옆 이동도 1.6. Interaction·Airborne 중 C 무시, 숙인 채 Space 는 반동 점프(FR-ML-100). 폴더 복사 + 플러그인 활성화만으로 `crouch` 액션이 등록되고 `crouch.glb` 가 따라온다.

### FR-ML-038: basic 카메라 조작 2종 — 카메라 정렬 · 홀드 조향
- **우선순위**: P1
- **설명**: 3인칭 탐험(TP+MOVEMENT)에서 쓰는 두 조작이 basic 에 내장된다([ADR-015](motion-lab-adr-015-dual-pov-facing-policy) 결정 2 의 독립 파라미터 위에 얹는 런타임 모듈레이션, 새 ADR 없음 — [#141](https://github.com/align-seongjun/motion-lab-godot/issues/141)). **카메라 정렬**(`camera_align`, 기본 MMB): 카메라 yaw 를 몸 yaw 로 `align_speed`(10 rad/s)로 글라이드, 마우스룩이 들어오면 그 자리서 멈춘다. **홀드 조향**(`camera_steer`, 기본 RMB): 누르는 동안 몸이 카메라 yaw 를 따라 돈다(정지 중에도) — **유효** facing 만 `CAMERA` 로 덮고 authoring 값 `facing_policy` 는 불변, 놓으면 원래 정책이되 몸은 그 자리. 둘 다 host 의 `*_action` export 를 비우면 꺼진다.
- **수용 기준**: `MOVEMENT` 에서 카메라만 돌리면 정지한 몸은 안 돌고, RMB 를 누르면 따라 돌며, 놓고 카메라를 다시 돌려도 몸은 남는다. 조향 중 옆 이동은 FR-ML-034 의 walk 상한. MMB 후 카메라 yaw 가 몸 yaw − π(몸 뒤)에 글라이드로 도달하고 한 프레임에 스냅하지 않는다. 폴더 복사 + 플러그인 활성화만으로 두 액션이 마우스 버튼으로 등록된다.

## 제약사항
- 스탠스 전환 중에는 이동 애니메이션이 0프레임부터 다시 시작하지 않는다(발이 튀는 문제 방지, `reset=false`).
