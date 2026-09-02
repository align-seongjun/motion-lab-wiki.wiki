# AnimationTree 블렌드 구조

## 개요
`scenes/player/anim_set.gd`의 `AnimSet.build()`가 `AnimationNodeBlendTree`를 코드로 조립한다(씬 에디터에서 수동 배선하지 않음). 모든 클립은 단일 `AnimationLibrary` `m2m`에서 오며, 코드·노드의 애니메이션 참조는 `m2m/{클립}` 형태다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).

## 구조

```
Loco_<stance 1> ─┐
Loco_<stance 2> ─┤
       ...       ├→ Stance(Transition, xfade 0.25s) ─→ Action(OneShot) ─→ output
Loco_<stance N> ─┘                                          ↑
                                          ActionAnim ────────┘ (shot 입력)
```

- **스탠스별 `Loco_<stance>`**: `AnimationNodeBlendSpace1D` 하나씩, 수평 속력(m/s)을 축으로 Idle→Walk→Jog→Sprint를 블렌딩한다([motion-lab-req-locomotion-system](motion-lab-req-locomotion-system)).
- **`Stance`(Transition)**: 12개 `Loco_*` 노드 중 현재 스탠스를 고른다. `reset=false`로 둬서 전환 시 애니메이션이 0프레임으로 튀지 않는다.
- **`ActionAnim` + `Action`(OneShot)**: 단발 동작(공격·감정표현·구르기 등)과 유지 동작(앉기·매달리기 등)을 모두 이 하나의 OneShot으로 처리한다. 재생할 애니메이션 이름만 `ActionAnim.animation`에 갈아끼우고 `ONE_SHOT_REQUEST_FIRE`를 쏜다.

## 설계 결정
상태를 노드 단위로 90개 가까이 나열하는 대신, **"재생할 애니메이션 이름만 바꾸는" 방식 하나로 모든 단발/유지 동작을 처리**한다. 새 동작(예: 새 감정표현)을 추가해도 트리 구조 자체는 바뀌지 않고 GDScript 쪽 딕셔너리(`STANCE_KEYS`, `EMOTE_KEYS` 등)만 늘어난다. 근거와 트레이드오프는 [motion-lab-adr-001-single-oneshot-action-node](motion-lab-adr-001-single-oneshot-action-node) 참고.

## 관련
- 실제 상태 전이·잠금 로직은 [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) 참고.
