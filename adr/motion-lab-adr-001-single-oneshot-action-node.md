# ADR-001: 단발/유지 동작을 상태 노드 나열 대신 단일 OneShot으로 처리

> 최초 작성일: 2026-09-02
> 상태: Accepted (스크립트 쪽 재생 상태 관리는 [ADR-008](motion-lab-adr-008-player-state-machine)로 개정 — `AnimationTree`의 단일 OneShot 구조 자체는 유지)

## 배경
캐릭터가 수행하는 단발 동작(공격·감정표현·구르기 등)과 유지 동작(앉기·매달리기·운전 등)은 합쳐서 수십 종에 달한다([motion-lab-req-combat-system](motion-lab-req-combat-system), [motion-lab-req-interaction-zones](motion-lab-req-interaction-zones)). `AnimationTree`에서 이를 표현하는 전형적인 방법은 동작마다 별도 상태 노드를 만들고 `AnimationNodeStateMachine`으로 전이를 그리는 것이다.

## 결정
동작별 상태 노드를 나열하지 않고, `AnimationNodeOneShot` 노드 하나(`Action`)와 그 안의 재생 대상을 가리키는 `AnimationNodeAnimation` 노드 하나(`ActionAnim`)만 둔다([motion-lab-arch-animation-tree](motion-lab-arch-animation-tree)). 어떤 동작을 재생할지는 트리 구조가 아니라 GDScript 쪽 `_play(anim, kind, hold, lock, sticky, next)` 호출의 인자로 결정한다([motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine)).

## 근거
- 동작이 늘어날 때마다 트리에 노드/전이를 추가할 필요가 없다 — `STANCE_KEYS`/`EMOTE_KEYS` 같은 GDScript 딕셔너리만 늘어난다.
- 상태 머신 노드 90개 가까이를 시각적으로 관리하는 비용을 피한다.

## 트레이드오프
- 전이 조건(무엇 다음에 무엇을 재생할지, 얼마나 유지할지 등)이 `AnimationTree` 그래프가 아니라 GDScript 코드(`_action_*` 플래그, `_tick()`)에 흩어져 있어, Godot 에디터에서 상태 전이를 시각적으로 확인할 수 없다.
- 동작 하나하나가 독립 트랜지션이 아니므로, 특정 동작 사이의 블렌딩을 트리 레벨에서 커스터마이즈하기 어렵다(현재는 OneShot의 전역 `fadein_time`/`fadeout_time` 하나만 공유).

## 번복 조건
동작 간 전이 규칙이 지금보다 훨씬 복잡해지거나(예: 동작마다 다른 블렌드 곡선이 필요해지면), 디자이너가 코드 밖에서 상태 전이를 편집해야 할 필요가 생기면 `AnimationNodeStateMachine` 기반으로 전환을 재검토한다.
