# ADR-017: 상호작용 액션(레버·버튼 단발 클립)을 수직 이동보다 먼저 — Action seam 을 최소형으로 연다

> 최초 작성일: 2026-09-10
> 상태: Accepted — 구현 완료 2026-09-10 (blender [#10](https://github.com/align-seongjun/motion-lab-blender/issues/10), godot [#114](https://github.com/align-seongjun/motion-lab-godot/issues/114)~[#121](https://github.com/align-seongjun/motion-lab-godot/issues/121), [Phase 12 계획](motion-lab-plan-phase-12)). 육안 2조합은 PR 머지 전 사용자 확인
> [ADR-023](motion-lab-adr-023-stance-layer-action-matrix)(2026-09-16)로 개정: 최소형 Action seam 에 **상체 마스크**(`ensure_action_slot` 이 첫 `spine*` 본 서브트리를
> OneShot filter 로 등록, `ActionAnim.play(anim, mask)`)가 붙고, `interact()` 는 `ctx.stance.resolve()` 의 답(마스크 여부)으로
> 시작한다 — 앉은 채 E 는 상체만 재생.
> 개정 대상: [Phase 10 계획](motion-lab-plan-phase-10)의 착수 순서(M1 수직 이동이 다음)와
> seam 부채 표의 두 행 — `ActionAnim` 최초 부담자(점프 → 이 모듈), `ZoneManifest` + 세트장
> (구역 상호작용의 전제 → 포팅 안 함). 요구사항 FR-ML-060~062(구역 기반)는 Phase 12 마감 때
> 새 FR 로 개정한다.
> **2026-09-10 범위 정정**: 초안은 들기(용접)·밀기(접촉)까지 세 동사였다. 오브젝트 물리·
> 대상 탐지는 캐릭터 액션이 아니라 게임 쪽 레이어라 **빼고**, 캐릭터가 하는 단발 액션 하나로
> 좁혔다(같은 날 정정, 이전 초안은 위키 git 이력에 있다).

## 배경

[ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)까지 닫히고 basic tier 위에
무엇을 얹을지 정하는 자리에서, [Phase 10](motion-lab-plan-phase-10)은 **수직 이동(M1 지형
오르기 → M2 점프)** 을 다음으로 잡아 뒀다. 구역 상호작용은 그 로드맵에서 "최고 난이도 —
세트장 재건 동반, 별도 Phase" 로 맨 뒤였다.

2026-09-10 대화에서 최종 게임의 유력 후보로 **퍼즐 장르**를 가정했다. 아직 확정
(Phase 4)은 아니지만, 이 가정 아래서 로드맵을 다시 보면 두 가지가 드러난다.

- **퍼즐에서 캐릭터가 먼저 필요로 하는 건 점프가 아니라 "무언가를 조작하는 동작" 이다.**
  레버를 내리고 버튼을 누르는 그 액션 — 퍼즐 레벨의 상호작용은 대부분 이 한 동작에
  실린다. 수직 이동은 레벨에 단차가 생겼을 때의 문제이고, 그건 레벨 디자인이 시작된 뒤의
  일이다.
- **"구역 상호작용이 최고 난이도" 는 상호작용 액션 자체가 아니라 `ZoneManifest` + 세트장의
  비용이었다.** Phase 10 표의 포팅 원본 745줄(`zone_interactor` 238 + `interaction_state`
  140 + `stage` 200 + `zone_manifest` 167) 중 캐릭터가 하는 액션에 해당하는 건
  `interact()` 의 `"lever"` 분기 — `_anim.play("quaternius/Interact", "interact")` 한 줄이다.
  나머지는 밭 3단계·상자·앉기·난간·도장·사격장·좀비무덤 같은 **데모용 구역 15종**과 그걸
  배치하는 세트장, 그리고 그 구역을 찾는 탐지기의 몫이었다.

즉 순서를 바꾸는 근거는 "퍼즐이 먼저 부른다" 이고, 바꿀 수 있는 근거는 "캐릭터 액션만
가져오면 싸다" 이다.

## 결정

### 1. Phase 12(상호작용 액션)를 Phase 10 M1(수직 이동)보다 먼저 한다

[마일스톤 10](https://github.com/align-seongjun/motion-lab-godot/milestone/10)은 열어둔 채
뒤로 미룬다 — 레벨에 단차가 생기면 그때 잇는다. Phase 10 문서는 "고정된 실행 순서가 아니라
우선순위 판단의 근거" 라고 스스로 밝혔고, 이 ADR 이 그 판단을 적용한 첫 사례다.

### 2. 범위는 캐릭터의 단발 액션 하나 — 대상 탐지·오브젝트 로직은 게임의 몫

`InteractionModule` 은 **E 를 누르면 `Interact` 클립을 이동 위에 얹어 재생하고 그동안 이동을
잠근다.** 그게 전부다.

- **무엇을 눌렀는지 애드온은 모른다.** 어느 레버인지·문이 열리는지는 게임 쪽 레이어
  (레버의 Area3D, 레벨 스크립트)가 정한다. 모듈은 액션이 시작될 때 `interacted` 시그널을
  내고, 게임이 키 대신 직접 부를 수 있는 `interact() -> bool` 을 준다(자기 트리거 조건이
  있는 게임은 `interact_action` 을 비워 두고 이 메서드만 쓴다).
- **들기·밀기는 하지 않는다.** 오브젝트를 용접하고 밀어내는 건 캐릭터 애니메이션이 아니라
  물리·오브젝트 관리이고, 이 프로젝트의 산출물(캐릭터·애니메이션 기초 에셋) 밖이다.
- `ZoneManifest`([ADR-006](motion-lab-adr-006-data-driven-zone-manifest))·세트장·훈련장 5종
  ([ADR-009](motion-lab-adr-009-training-ground-scene-split))·구역 15종·sticky 상호작용
  (앉기·운전·난간·밀기)·`ZoneSensor` 탐지기는 **포팅하지 않는다.** ADR-006/009 는 Dormant
  그대로 두되 "능력 포팅 시 재활성화" 는 이 ADR 로 부정된다 — 필요해지면 새 ADR 로.
- 클립은 `Interact` 하나로 시작한다. 레버/버튼 전용 클립은 보유 풀(Quaternius 82 + M2M
  벤더 79)에 없다 — 필요해지면 M2M 저작 경로([ADR-003](motion-lab-adr-003-mesh2motion-animation-source))로
  추가하고, 모듈은 `use_clip` export 로 갈아끼운다.

### 3. Action seam 을 여기서 되살리되 **최소형**으로

단발 클립을 이동 위에 얹으려면 [#76](https://github.com/align-seongjun/motion-lab-godot/issues/76)이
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

### 4. 입력 라우터는 되살리지 않는다

핸들러가 이 모듈 하나뿐이라 `PlayerInputRouter` 는 #76 이 제거한 그 no-op seam 이다.
모듈이 `physics_pre()` 에서 `Locomotion` 상태일 때만 E 를 읽고 직접
`transition_to(&"Interaction", {anim})` 한다. 두 번째 자유 입력 소비자(크라우치·감정표현)가
올 때 라우터를 세우고 이 핸들러를 그리로 옮긴다 — Phase 10 표의 "최초 부담자: 크라우치/
스탠스/감정표현 중 첫 모듈" 은 그대로다.

### 5. `Interaction` 상태 = 클립 동안의 이동 잠금

FSM 에 상태 하나를 등록한다. 들어가면 클립을 재생하고, 매 프레임 중력·감속·`move_and_slide`
만 하며 입력을 읽지 않는다. 클립이 끝나면 `&"Locomotion"`. [ADR-014](motion-lab-adr-014-one-transition-per-frame)
규약(프레임당 전이 1회) 안에서 모듈의 직접 전이는 `physics_pre` 에서 일어나므로 그 프레임의
`physics_process` 는 새 상태가 1회 돈다 — 중복 없음.

### 6. 클립은 tier 번들 `interaction.glb`, 모듈이 들고 온다

[ADR-016] 규칙 그대로 — `TIERS["interaction"] = ["Interact"]`, 참조는
`interaction/Interact`. `player_basic.tscn` 은 `basic` 라이브러리만 물고, 모듈이
`setup()` 에서 `add_animation_library(&"interaction", …)` 한다. 모듈을 빼면 라이브러리도
안 실린다.

## 근거

- **퍼즐 가정 아래 최단 경로다.** E → 액션 → `interacted` 시그널이면 게임 쪽에서 레버·
  문을 붙여 첫 퍼즐 레벨을 만들 수 있다. 수직 이동을 먼저 하면 그 결과로 만들 수 있는
  것이 "계단을 오르는 마네킹" 뿐이다.
- **비싼 건 액션이 아니라 구역 시스템이었다.** 745줄 중 캐릭터 액션은 한 줄. Phase 10
  표의 "최고 난이도" 는 이 결정으로 "낮" 이 된다 — 비용의 실체는 Action seam 이다.
- **산출물의 경계를 지킨다.** 이 프로젝트는 캐릭터·애니메이션 기초 에셋이다. 대상 탐지와
  오브젝트 물리를 애드온에 넣으면 장르가 정해지기 전에 게임 설계를 선점하게 된다 —
  시그널 하나로 경계를 긋고 그 위는 게임이 결정한다.
- **Action seam 을 최소형으로 여는 것이 #76 원칙과 일치한다.** "basic 실사용분만, 모듈이
  붙을 때 각자 필요한 걸 가져옴" — 점프의 필요분(hold 루프·leave-ground)을 지금 미리
  내는 것이 오히려 #76 이 걷어낸 "전부 선언 후 plug-in" 의 재현이다.
- **결과물은 장르와 무관하게 남는다.** 단발 액션 seam 은 감정표현·전투·점프가 전부
  올라탈 자리고, opt-in 모듈이라 안 쓰는 게임은 노드를 안 넣으면 된다([ADR-010]).

## 트레이드오프

- **퍼즐 가정이 어긋나면 순서에서 손해 본다.** 단 잃는 건 순서뿐이고 산출물(Action seam)은
  어느 능력이든 다음에 쓴다.
- **E 를 누르면 어디서든 액션이 나간다.** 대상이 없어도 허공에 손을 뻗는다. 게이팅은
  게임의 몫이고, 그게 싫으면 `interact_action` 을 비우고 `interact()` 를 게임이 조건부로
  부른다.
- **클립이 하나뿐이라 레버와 버튼이 같은 동작이다.** 전용 클립은 저작이 필요하다.
- **시그널이 클립 시작 시점이다.** "손이 레버에 닿는 순간" 동기화는 없다 — 퍼즐 반응이
  반 박자 이르다. 임팩트 프레임 지정은 범위 밖.
- **Action seam 이 최소형이라 점프가 올 때 확장 비용이 남는다.** "최초 부담자 전액" 을
  "필요분" 으로 바꾼 대가. 확장 지점은 `ActionAnim` 한 클래스로 좁혀 둔다.
- **모듈이 FSM 을 직접 전이시킨다.** 라우터가 없는 동안의 임시 규약이고, 두 번째 자유
  입력 모듈이 오면 반드시 라우터로 옮겨야 한다 — 그 시점을 Phase 10 표가 이미 지정한다.

## 번복 조건

- Phase 4 에서 장르가 퍼즐이 아니고 상호작용 수요도 없으면 로드맵만 Phase 10 순서로
  되돌린다. 모듈은 opt-in 이라 그대로 둔다.
- 게임 쪽이 매번 같은 대상 탐지(전방 센서 + `use()` 호출)를 반복 구현하게 되면 그 공통분을
  애드온으로 끌어올린다(별도 ADR — 이 ADR 이 초안에서 뺀 바로 그 부분이다).
- 두 번째 자유 입력 모듈이 붙는 시점 — 이 모듈의 직접 전이를 입력 라우터로 옮긴다
  (번복이 아니라 예정된 이관).

## 관련

- [Phase 12 계획](motion-lab-plan-phase-12) — 이 ADR 의 구현
- [Phase 10 계획](motion-lab-plan-phase-10) — 개정되는 로드맵·seam 표
- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈 시스템·seam 규약
- [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) — #76 "필요분만" 원칙
- [ADR-014](motion-lab-adr-014-one-transition-per-frame) — 전이 규약
- [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) — `interaction.glb` 번들 규칙
- [ADR-001](motion-lab-adr-001-single-oneshot-action-node) — 단일 OneShot 구조(이 seam 이 되살리는 트리)
- [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) · [ADR-009](motion-lab-adr-009-training-ground-scene-split) — 포팅하지 않기로 한 구역 시스템
