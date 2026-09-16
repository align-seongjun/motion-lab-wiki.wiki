# AnimationTree 블렌드 구조

> **[ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) #76:** 애드온의
> `AnimSet.build()` 는 basic 프리셋 용으로 **`Loco_unarmed` BlendSpace2D → output** 만
> 만든다. 아래에 서술된 12-스탠스 `Stance`(Transition), `ActionA/B/ActionMix/
> ActionSpeed/Action`(OneShot) 서브트리, `ActionAnim` 컴포넌트는 basic 에서 제거됐고
> (모놀리식 `scenes/_legacy/player/` + git 이력으로 참조), Stance/Jump/Combat/Emote
> 모듈이 붙을 때 그 모듈이 자기 stance 정의와 Action 서브트리를 다시 넣는다.
> `AnimationTree` 자체와 클립 라이브러리 구조는 그대로다.
>
> **[ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) Phase 12:** 단발 슬롯이
> **최소형**으로 돌아왔다 — `AnimSet.ensure_action_slot(tree)`(멱등)가 `Loco_unarmed → ActionClip
> (AnimationNodeAnimation) / Action(OneShot, fadein 0.1 · fadeout 0.15) → output` 을 끼우고,
> `core/action_anim.gd`(`ActionAnim`, 슬롯 1개: `play`/`stop`/`tick`/`playing`)가 쏜다.
> `build()` 는 여전히 `Loco_unarmed → output` 만 만든다 — `InteractionModule.setup()` 이 슬롯을
> 열므로 **모듈이 없으면 슬롯도 없다**(`tests/test_interaction.gd` 격리 단언). 아래의 ActionA/B +
> ActionMix 크로스페이드·ActionSpeed·hold/sticky/next 체인은 아직 없고, 점프·감정표현·앉기가
> 올 때 같은 클래스를 확장한다. 클립 참조는 `{모듈}/{클립}`([ADR-016]) — `interaction/Interact`.
>
> **[ADR-019](motion-lab-adr-019-jump-module-airborne-state) Phase 10 M2:** 슬롯이 ActionA/B +
> `ActionMix`(xfade 0.14) 2슬롯 크로스페이드 + hold 루프 + `next` 체인으로 확장됐다(OneShot 은 하나).
>
> **[ADR-020](motion-lab-adr-020-crouch-stance-override) Phase 10 M3-I:** `Stance`(Transition,
> xfade 0.25, 입력별 `reset=false`) 가 **등록형**으로 돌아왔다 — `AnimSet.STANCES` 는 `static var`,
> `AnimSet.ensure_stance(tree, player, name, def)`(멱등)가 `Loco_<name>` 을 `build()` 와 같은 절차로
> 조립하고 첫 등록에 `Stance` 를 만들어 `Loco_unarmed` 가 먹이던 곳(`output` 또는 `Action.in`)에
> 끼운다. `ensure_action_slot()` 은 `_trunk()`(`Stance` 있으면 그것, 없으면 `Loco_unarmed`)를 `in` 에
> 물려 두 함수의 호출 순서와 무관하게 `output ← Action ← Stance ← Loco_*` 다. `request_stance()` 가
> `parameters/Stance/transition_request` 를 아는 유일한 곳. `gait_speed()` 는 스탠스에 없는 gait 를 그
> 스탠스 최고 속력으로 클램프. 첫 등록자는 `CrouchModule`(`crouch`: idle/walk + 옆·뒤 = `Crouch_Walk`),
> 스탠스 모듈은 같은 함수를 12번 부른다. 모듈이 없으면 여전히 `Loco_unarmed → output`.

## 개요
`AnimSet.build()`(모놀리식 원본 `scenes/_legacy/player/anim_set.gd`, 현재는
`addons/motion_lab/core/anim_set.gd`)가 `AnimationNodeBlendTree`를 코드로 조립한다(씬 에디터에서 수동 배선하지 않음). 클립은 출처별 `AnimationLibrary` 2개 — `quaternius`(Quaternius 팩 풀)와 `m2m`(M2M 자체 클립) — 에서 오며, 코드·노드의 애니메이션 참조는 `quaternius/{클립}` 또는 `m2m/{클립}` 형태다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). `AnimationPlayer`는 두 라이브러리를 한 네임스페이스로 합쳐 재생한다.

## 구조

```
Loco_<stance 1> ─┐
Loco_<stance 2> ─┤
       ...       ├→ Stance(Transition, xfade 0.25s) ─→ Action(OneShot) ─→ output
Loco_<stance N> ─┘                                          ↑ (shot 입력)
             ActionA ─┐                                     │
                      ├→ ActionMix(Transition, 0.14s) ─→ ActionSpeed(TimeScale) ─┘
             ActionB ─┘
```

- **스탠스별 `Loco_<stance>`**: `AnimationNodeBlendSpace2D` 하나씩. 좌표는 **메시 로컬 수평 속도(m/s)** 이고 x = 우측 · y = 전방이라, gait 속력이 곧 전방 축 좌표다([ADR-015](motion-lab-adr-015-dual-pov-facing-policy) 결정 3, [motion-lab-req-locomotion-system](motion-lab-req-locomotion-system)). `unarmed` 기준 포인트 11개 — 전방 4(Idle/Walk/Jog/Sprint) · 옆·뒤 3(strafe 좌우 + 후진, walk 페이스) · 앞 대각 4(좌우 × jog/run, **전방 클립을 재사용**한다: CC0 풀에 대각 클립이 없다).
  - 좌표는 전부 `STANCES` 표의 **gait 속력 × 방향**으로 파생한다 — 크기를 따로 적으면 속력을 튜닝할 때 한쪽만 바뀌어 "옆·뒤는 walk 상한" 이 조용히 깨진다([#83]).
  - `AnimSet.max_speed_in_dir()` 가 이 포인트들의 볼록 껍질 반경을 돌려주고, `LocomotionState` 가 그걸 속력 상한으로 쓴다. 껍질 밖 좌표는 BlendSpace2D 가 껍질 위로 클램프하므로, 자르지 않으면 이동과 애니메이션이 조용히 어긋난다(FR-ML-034).
  - `MOVEMENT` facing 에서는 몸이 진행 방향으로 돌아 좌표가 늘 전방 축(x≈0)이다 — 1D 였던 종전 거동이 2D 의 부분집합으로 보존된다. 전방 축은 두 삼각형의 **공유 변**이라 대각 포인트의 가중치가 0이고, 그 제3 정점이 같은 클립(Jog 옆 Jog · Sprint 옆 Sprint)이라 3인칭 포즈는 구조적으로 무변경이다.
- **`Stance`(Transition)**: 12개 `Loco_*` 노드 중 현재 스탠스를 고른다. `reset=false`로 둬서 전환 시 애니메이션이 0프레임으로 튀지 않는다.
- **`Action`(OneShot)**: 단발 동작(공격·감정표현·구르기 등)과 유지 동작(앉기·매달리기 등)을 모두 이 하나의 OneShot으로 처리한다. 재생할 애니메이션 이름만 shot 입력의 클립 노드에 갈아끼우고 `ONE_SHOT_REQUEST_FIRE`를 쏜다. **상체 마스크**([ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 결정 7): `ensure_action_slot()` 이 트리 `root_node` 아래 `Skeleton3D` 에서 이름이 `spine` 으로 시작하는 첫 본의 서브트리(마네킹 54본)를 filter 경로(`Armature/Skeleton3D:<본>`)로 등록해 두고 `filter_enabled = false` — `ActionAnim.play(anim, mask)` 가 재생마다 켜고 끈다(체인은 잇고 `stop()` 은 안 건드린다). 본 이름 하드코딩 없음. `stop_at(at, fade)` 는 도는 단발 클립을 `at` 중심 `fade` 로 끊는다(이탈 액션 복귀).
- **스탠스 레이어와 `STANCES`**([ADR-023](motion-lab-adr-023-stance-layer-action-matrix)): `AnimSet.STANCES` 는 정의의 원본이 아니라 `stances/*.tres`(`Stance` Resource — `gaits`/`strafe`/`diagonals` 필드가 종전 표기 그대로)에서 채우는 **런타임 레지스트리**다. base(`unarmed.tres`)는 host 가 `build()` 전에 `register_stance()`, 나머지는 `StanceLayer.register()` → `ensure_stance(tree, player, def: Stance)`. `Stance` Transition 을 넘기는 writer 는 `StanceLayer.request()` 하나.
- **`ActionA` / `ActionB` + `ActionMix`(Transition)**: shot 입력은 클립 노드 하나가 아니라 A/B 두 개를 `ActionMix`(Transition, xfade 0.14s)로 물려 둔다. 시작 동작 → 유지 동작으로 이어질 때(예: `Slide_Start` → `Slide`) 슬롯을 번갈아 쓰며 짧게 크로스페이드해, 클립이 한 프레임에 툭 바뀌며 움찔하는 것과 기본 블렌드(idle/walk)로 자세가 새는 것을 막는다([Phase 5](motion-lab-plan-phase-5) D2 다듬기). 순수 콤보(`_Rec`)만 종전대로 재발사한다.
- **`ActionSpeed`(TimeScale)**: `ActionMix`와 `Action` 사이에 낀 `AnimationNodeTimeScale`. 기본 `scale=1.0`이고, **상자 밀기(`InteractionState`)만** 캐릭터의 수평 속도가 0에 가까우면 `scale=0`으로 내려 미는 걸음 클립(`Push`)을 그 자리에 멈춘다 — 제자리에서 발이 계속 구르던 것을 없앤다(동작 다듬기 마일스톤 [#46](https://github.com/align-seongjun/motion-lab-godot/issues/46)). 다른 모든 동작은 이 노드를 건드리지 않아 영향 없음. `InteractionState.exit()`가 1.0으로 되돌린다.

## 설계 결정
상태를 노드 단위로 90개 가까이 나열하는 대신, **"재생할 애니메이션 이름만 바꾸는" 방식 하나로 모든 단발/유지 동작을 처리**한다. 새 동작(예: 새 감정표현)을 추가해도 트리 구조 자체는 바뀌지 않고 GDScript 쪽 딕셔너리(`STANCE_KEYS`, `EMOTE_KEYS` 등)만 늘어난다. 근거와 트레이드오프는 [motion-lab-adr-001-single-oneshot-action-node](motion-lab-adr-001-single-oneshot-action-node) 참고.

[ADR-008](motion-lab-adr-008-player-state-machine)은 이 트리를 **건드리지 않았다** — `AnimSet.build`가 만드는 노드·연결은 불변이고, `player.gd`의 스크립트 레이어만 플래그 조합에서 이동모드 FSM + 재생 컴포넌트(`ActionAnim`)로 재구성됐다(Phase 7). 어떤 클립을 언제 shot 입력에 실을지는 여전히 GDScript가 정한다.

동작 다듬기 마일스톤([#46](https://github.com/align-seongjun/motion-lab-godot/issues/46))에서 `ActionSpeed`(TimeScale) 노드 하나가 추가됐다 — ADR-001 이후 트리 구조에 가한 첫 변경이다. "클립 재생 속도를 프레임마다 조절"은 클립 이름 교체(GDScript 레이어)로는 안 되는 일이라 노드가 필요했고, 영향 범위는 밀기 한 동작으로 좁다. "이름만 바꾼다" 원칙은 그대로 — 새 동작 추가에는 여전히 트리를 안 건드린다.

[ADR-010](motion-lab-adr-010-opt-in-capability-modules)(Phase 9 — 컨트롤러를 opt-in 능력 모듈로 분해 + `motion_lab` 애드온 추출)도 이 트리를 **건드리지 않는다**. `AnimSet.build`가 만드는 노드·연결과 `AnimSet.STANCES` 테이블은 불변이고, 달라지는 건 그 트리를 구동하는 GDScript가 한 덩어리 FSM에서 자식 노드 단위로 켜고 끄는 모듈로 재구성된다는 점뿐이다. `anim_set.gd`·`action_anim.gd`는 애드온 `core/`로 옮겨 가지만 내용은 그대로다. 어떤 클립을 shot 입력에 실을지는 여전히 GDScript(이제는 각 모듈의 상태)가 정한다.

## 관련
- 실제 상태 전이·잠금 로직은 [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) 참고. shot 입력을 구동하는 `ActionAnim` 컴포넌트도 거기 있다.
