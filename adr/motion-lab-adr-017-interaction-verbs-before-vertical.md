# ADR-017: 상호작용 3동사(들기·밀기·사용)를 수직 이동보다 먼저 — 구역 시스템 없이 전방 센서 모듈로

> 최초 작성일: 2026-09-10
> 상태: Proposed — 구현은 [Phase 12 계획](motion-lab-plan-phase-12)
> 개정 대상: [Phase 10 계획](motion-lab-plan-phase-10)의 착수 순서(M1 수직 이동이 다음)와
> seam 부채 표의 두 행 — `ActionAnim` 최초 부담자(점프 → 이 모듈), `ZoneManifest` + 세트장
> (구역 상호작용의 전제 → 포팅 안 함). 요구사항 FR-ML-060~062(구역 기반)는 Phase 12 마감 때
> 새 FR 로 개정한다.

## 배경

[ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)까지 닫히고 basic tier 위에
무엇을 얹을지 정하는 자리에서, [Phase 10](motion-lab-plan-phase-10)은 **수직 이동(M1 지형
오르기 → M2 점프)** 을 다음으로 잡아 뒀다. 구역 상호작용은 그 로드맵에서 "최고 난이도 —
세트장 재건 동반, 별도 Phase" 로 맨 뒤였다.

2026-09-10 대화에서 최종 게임의 유력 후보로 **퍼즐 장르**를 가정했다. 아직 확정
(Phase 4)은 아니지만, 이 가정 아래서 로드맵을 다시 보면 두 가지가 드러난다.

- **퍼즐의 핵심 동사는 점프가 아니라 상호작용이다.** 상자를 들어 옮기고, 블록을 밀어
  자리에 맞추고, 레버·버튼을 눌러 문을 여는 것 — 이 셋이면 퍼즐 레벨의 대부분이 성립한다.
  수직 이동은 레벨에 단차가 생겼을 때의 문제이고, 그건 레벨 디자인이 시작된 뒤의 일이다.
- **"구역 상호작용이 최고 난이도" 는 상호작용 자체가 아니라 `ZoneManifest` + 세트장의
  비용이었다.** Phase 10 표의 포팅 원본 745줄(`zone_interactor` 238 + `interaction_state`
  140 + `stage` 200 + `zone_manifest` 167) 중 세 동사에 실제로 쓰이는 건 `drag_carried`/
  `_push_box`(≈25줄)와 `Interact` 클립 재생 한 줄이다. 나머지는 밭 3단계·상자·앉기·난간·
  도장·사격장·좀비무덤 같은 **데모용 구역 15종**과 그걸 배치하는 세트장의 몫이었다.

즉 순서를 바꾸는 근거는 "퍼즐이 먼저 부른다" 이고, 바꿀 수 있는 근거는 "구역 시스템을 안
가져오면 상호작용은 싸다" 이다.

## 결정

### 1. Phase 12(상호작용)를 Phase 10 M1(수직 이동)보다 먼저 한다

[마일스톤 10](https://github.com/align-seongjun/motion-lab-godot/milestone/10)은 열어둔 채
뒤로 미룬다 — 레벨에 단차가 생기면 그때 잇는다. Phase 10 문서는 "고정된 실행 순서가 아니라
우선순위 판단의 근거" 라고 스스로 밝혔고, 이 ADR 이 그 판단을 적용한 첫 사례다.

### 2. 범위는 3동사뿐 — 구역 시스템은 가져오지 않는다

| 동사 | 모델 | 애니메이션 | 레거시 원본 |
|---|---|---|---|
| **들기(carry)** | 대상을 플레이어 앞에 **용접** — 매 프레임 메시 앞 고정 오프셋에 놓고 yaw 를 따라가게 한다. E 로 들고, 다시 E 로 놓는다 | 없음 | `zone_interactor.drag_carried()` 카트 분기 |
| **밀기(push)** | **접촉 밀어내기** — 대상이 접촉 거리 안으로 들어오면 그 방향으로 밀어내 접촉 거리를 회복한다. 회전은 따라가지 않고, 물러나면 제자리에 남는다. 키 입력 없이 걸어가 닿으면 밀린다 | 없음 | `zone_interactor._push_box()` |
| **사용(use)** | E 로 대상의 `use(by)` 를 부르고 단발 클립을 재생한다. 클립 동안 이동이 잠긴다 | `Interact` 1클립 | `interact()` 의 `"lever"` 분기 |

`ZoneManifest`([ADR-006](motion-lab-adr-006-data-driven-zone-manifest))·세트장·훈련장 5종
([ADR-009](motion-lab-adr-009-training-ground-scene-split))·구역 15종·sticky 상호작용
(앉기·운전·난간)은 **포팅하지 않는다.** ADR-006/009 는 Dormant 그대로 두되 "능력 포팅 시
재활성화" 는 이 ADR 로 부정된다 — 필요해지면 새 ADR 로 다시 결정한다.

들기·밀기에 애니메이션을 붙이지 않는 것은 의도다. `Walk_Carry`·`Push` 클립이 풀에 있지만
그걸 쓰려면 스탠스 전환 seam(`AnimSet.STANCES` 데이터화 + Transition 노드)을 먼저 갚아야
한다. 퍼즐 프로토타이핑에 필요한 건 **물체가 옮겨지는 것**이지 손 모양이 아니다.

### 3. 대상 탐지는 전방 센서 + 그룹 태깅

```
Player (CharacterBody3D)
  ├─ Mannequin (+Z 정면)
  │    └─ InteractSensor (Area3D)   ← InteractionModule.setup() 이 코드로 생성·부착
  │         BoxShape3D, 로컬 (0, 0.9, 0.8) 앞쪽 — 메시가 도는 대로 따라 돈다
  └─ Modules
       ├─ LocomotionModule
       └─ InteractionModule           ← 이 노드를 빼면 센서·상태·번들 전부 없음
```

- 후보는 센서에 겹친 body/area 중 그룹 `carryable` / `pushable` / `usable` 에 속한 것,
  그중 플레이어 원점에서 수평 최근접 1개가 `target` 이다. 그룹 이름은 모듈 export 라
  소비자가 바꿀 수 있다([#93]의 액션 이름과 같은 방식).
- 레거시의 `_nearest_in_group()`(씬 트리 전체를 훑어 최근접)은 안 가져온다 — 등 뒤의
  상자를 들거나 벽 너머 레버를 당기는 오탐의 원인이고, 씬 크기에 비례해 비싸다.
- 센서를 **메시**에 붙이는 이유: [ADR-015](motion-lab-adr-015-dual-pov-facing-policy)의
  두 facing 정책에서 모두 "몸이 보는 쪽" 이 대상이 된다 — `MOVEMENT` 면 진행 방향,
  `CAMERA` 면 카메라 yaw. 1인칭에서도 따로 손댈 것이 없다. 피치는 무시한다(수평 센서).
- 우선순위: **들고 있으면 E 는 놓기** > 앞에 `carryable` 이면 들기 > `usable` 이면 사용.
  `pushable` 은 E 와 무관하게 접촉으로 밀린다. 한 대상이 여러 그룹이면 위 순서.

### 4. `use` 계약은 대상 쪽 메서드

`usable` 대상이 `use(by: Node3D)` 를 가지면 모듈이 그걸 부른다(없으면 클립만 재생 —
장식용 레버). 퍼즐의 로직(레버 → 문)은 게임 쪽 노드 스크립트에 있고 애드온은 모른다.
모듈 시그널 대신 대상 메서드를 고른 건 퍼즐 오브젝트가 **각자 다른 반응**을 갖는 게
기본이라서다 — 시그널 하나에 레벨 스크립트가 `match target` 을 다는 것보다 오브젝트에
`use()` 를 두는 쪽이 자연스럽다. 호출 시점은 클립 시작 즉시(임팩트 프레임 동기화는 범위 밖).

### 5. Action seam 을 여기서 되살리되 **최소형**으로

`Interact` 단발 클립을 이동 위에 얹으려면 [#76](https://github.com/align-seongjun/motion-lab-godot/issues/76)이
걷어낸 OneShot 서브트리와 `ActionAnim` 이 필요하다. Phase 10 은 이 seam 의 최초 부담자를
점프로 잡고 "seam 은 최초 부담자가 전액 낸다" 고 했다. 이 ADR 은 그 원칙에 **필요분만**
이라는 단서를 단다:

- `AnimSet.ensure_action_slot(tree)` — 멱등. `Loco → output` 사이에
  `ActionClip(AnimationNodeAnimation) → Action(OneShot)` 을 끼운다. 첫 호출자가 만들고
  이후 호출자는 있는 걸 쓴다. 모듈이 `setup()` 에서 부르므로 **모듈이 없으면 basic 트리는
  지금 그대로**다(`Loco → output`). `AnimSet.build()` 자체는 손대지 않는다.
- `ActionAnim`(core, `class_name`) — 슬롯 1개: `play(anim)` / `stop()` / `tick(delta)` /
  `playing`. 레거시의 ActionA/B 크로스페이드·`ActionSpeed`·hold/lock/sticky·`next` 체인은
  **안 가져온다** — 그걸 쓰는 건 점프(air 루프 hold)·감정표현(next 체인)·앉기(sticky)이고
  셋 다 이 Phase 에 없다. 그 모듈이 올 때 같은 클래스를 확장한다.
- `ctx.anim` 에 얹는 방식은 [ADR-010](motion-lab-adr-010-opt-in-capability-modules)의 seam
  규약 그대로 — 필요한 모듈이 만들어 `ctx` 에 넣고, 이미 있으면 재사용. `tick()` 은 만든
  모듈만 부른다(이중 tick 방지).

입력 라우터(`PlayerInputRouter`)는 **되살리지 않는다.** 핸들러가 이 모듈 하나뿐이라
라우터는 #76 이 제거한 그 no-op seam 이다. 모듈이 `physics_pre()` 에서 `Locomotion` 상태일
때만 E 를 읽고 직접 `transition_to(&"Interaction", {target})` 한다. 두 번째 자유 입력
소비자(크라우치·감정표현)가 올 때 라우터를 세우고 이 핸들러를 그리로 옮긴다 — Phase 10
표의 "최초 부담자: 크라우치/스탠스/감정표현 중 첫 모듈" 은 그대로다.

### 6. 클립은 tier 번들 `interaction.glb`, 모듈이 들고 온다

[ADR-016] 규칙 그대로 — `TIERS["interaction"] = ["Interact"]`, 참조는
`interaction/Interact`. `player_basic.tscn` 은 `basic` 라이브러리만 물고, 모듈이
`setup()` 에서 `add_animation_library(&"interaction", …)` 한다. 모듈을 빼면 라이브러리도
안 실린다.

### 7. 물리 모델

**들기**: 대상은 `RigidBody3D` 만. 드는 동안 `freeze = true` + 충돌 레이어·마스크 0(캡슐과
부딪혀 이동을 막지 않도록), 놓을 때 원래 값 복원 → 그 자리에서 떨어진다. 위치는
`physics_post()` 에서(`move_and_slide` 뒤) 메시 앞 `carry_offset`(기본 `(0, 1.0, 0.9)`)에
`global_position` 으로 직접 놓는다.

**밀기**: 레거시 거리 모델. 접촉 거리 = `push_gap`(캡슐 반지름 + 여유, 기본 0.4) + 대상의
수평 반폭(첫 `CollisionShape3D` 의 Box/Sphere/Cylinder/Capsule 에서 계산, 그 외는
`push_half_extent_fallback`). 플레이어의 수평 속도가 대상 쪽을 향할 때만 민다(옆을
스쳐 지나가며 건드리지 않게). 대상은 `StaticBody3D`·`AnimatableBody3D`·frozen
`RigidBody3D` — 동적 강체는 물리와 싸우므로 지원하지 않는다(검증 씬은 `AnimatableBody3D`).

## 근거

- **퍼즐 가정 아래 최단 경로다.** 3동사 + 레버가 여는 문이면 첫 퍼즐 레벨을 만들 수
  있다. 수직 이동을 먼저 하면 그 결과로 만들 수 있는 것이 "계단을 오르는 마네킹" 뿐이다.
- **비싼 건 상호작용이 아니라 구역 시스템이었다.** 745줄 중 3동사 실사용은 30줄 안팎.
  Phase 10 표의 "최고 난이도" 는 이 결정으로 "낮~중" 이 된다.
- **3동사는 장르와 무관하게 남는다.** 퍼즐 가정이 틀려도 들기·밀기·사용은 어드벤처·
  생존·액션 어디서나 쓰는 동사다. 결과물이 opt-in 모듈이라 안 쓰는 게임은 노드를 안
  넣으면 된다([ADR-010]).
- **Action seam 을 최소형으로 여는 것이 #76 원칙과 일치한다.** "basic 실사용분만, 모듈이
  붙을 때 각자 필요한 걸 가져옴" — 점프의 필요분(hold 루프·leave-ground)을 지금 미리
  내는 것이 오히려 #76 이 걷어낸 "전부 선언 후 plug-in" 의 재현이다.
- **전방 센서는 두 시점에서 공짜다.** [ADR-015]의 facing 정책이 메시 yaw 를 이미 "몸이
  보는 쪽" 으로 정의해 뒀으므로, 센서를 메시에 붙이는 것만으로 1인칭/3인칭 조준이 된다.

## 트레이드오프

- **퍼즐 가정이 어긋나면 순서에서 손해 본다.** 단 잃는 건 순서뿐이고 산출물은 남는다.
- **들기·밀기가 손이 허공인 채 움직인다.** 시각 품질을 의도적으로 뒤로 미룬 것이다.
  스탠스 seam 이 생기면 `Walk_Carry`/`Push` 를 얹는 것은 클립 참조 추가 수준이다.
- **그룹 문자열 계약은 stringly-typed 다.** 오타는 런타임에 "아무 일도 안 일어남" 으로만
  드러난다. 검증 씬의 프롭 3종 + 헤드리스 골든패스가 계약 자체를 고정한다.
- **센서 1개 최근접은 우선순위가 거리뿐이다.** 상자 위의 버튼처럼 겹친 대상에서
  원하는 쪽을 고르는 UX(카메라 레이 보조, 강조 표시)는 범위 밖이다.
- **밀기 반폭 계산은 단순 형상 가정이다.** 회전한 Box 나 복합 콜라이더는 근사한다.
- **Action seam 이 최소형이라 점프가 올 때 확장 비용이 남는다.** "최초 부담자 전액" 을
  "필요분" 으로 바꾼 대가. 확장 지점은 `ActionAnim` 한 클래스로 좁혀 둔다.
- **모듈이 FSM 을 직접 전이시킨다.** 라우터가 없는 동안의 임시 규약이고, 두 번째 자유
  입력 모듈이 오면 반드시 라우터로 옮겨야 한다 — 그 시점을 Phase 10 표가 이미 지정한다.

## 번복 조건

- Phase 4 에서 장르가 퍼즐이 아니고 상호작용 수요도 없으면 로드맵만 Phase 10 순서로
  되돌린다. 모듈은 opt-in 이라 그대로 둔다.
- 육안에서 전방 센서가 작은 대상(바닥 버튼·벽 스위치)을 못 잡는 게 반복되면 카메라
  레이를 보조 탐지로 더한다(센서를 바꾸는 게 아니라 후보를 하나 더 넣는 것).
- 동사가 3개를 넘어 그룹 태깅이 조합 폭발하면(`carryable+usable+…`) 그룹 대신
  `Interactable` 컴포넌트 노드(동사 목록 export)로 바꾼다.
- 두 번째 자유 입력 모듈이 붙는 시점 — 이 모듈의 직접 전이를 입력 라우터로 옮긴다
  (번복이 아니라 예정된 이관).

## 관련

- [Phase 12 계획](motion-lab-plan-phase-12) — 이 ADR 의 구현
- [Phase 10 계획](motion-lab-plan-phase-10) — 개정되는 로드맵·seam 표
- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈 시스템·seam 규약
- [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) — #76 "필요분만" 원칙
- [ADR-015](motion-lab-adr-015-dual-pov-facing-policy) — 센서가 올라타는 facing 정책
- [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) — `interaction.glb` 번들 규칙
- [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) · [ADR-009](motion-lab-adr-009-training-ground-scene-split) — 포팅하지 않기로 한 구역 시스템
