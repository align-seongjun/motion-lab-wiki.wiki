# AnimationTree 블렌드 구조

## 개요
`scenes/player/anim_set.gd`의 `AnimSet.build()`가 `AnimationNodeBlendTree`를 코드로 조립한다(씬 에디터에서 수동 배선하지 않음). 클립은 출처별 `AnimationLibrary` 2개 — `quaternius`(Quaternius 팩 풀)와 `m2m`(M2M 자체 클립) — 에서 오며, 코드·노드의 애니메이션 참조는 `quaternius/{클립}` 또는 `m2m/{클립}` 형태다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). `AnimationPlayer`는 두 라이브러리를 한 네임스페이스로 합쳐 재생한다.

## 구조

```
Loco_<stance 1> ─┐
Loco_<stance 2> ─┤
       ...       ├→ Stance(Transition, xfade 0.25s) ─→ Action(OneShot) ─→ output
Loco_<stance N> ─┘                                          ↑ (shot 입력)
                        ActionA ─┐                          │
                                 ├→ ActionMix(Transition, xfade 0.14s) ─┘
                        ActionB ─┘
```

- **스탠스별 `Loco_<stance>`**: `AnimationNodeBlendSpace1D` 하나씩, 수평 속력(m/s)을 축으로 Idle→Walk→Jog→Sprint를 블렌딩한다([motion-lab-req-locomotion-system](motion-lab-req-locomotion-system)).
- **`Stance`(Transition)**: 12개 `Loco_*` 노드 중 현재 스탠스를 고른다. `reset=false`로 둬서 전환 시 애니메이션이 0프레임으로 튀지 않는다.
- **`Action`(OneShot)**: 단발 동작(공격·감정표현·구르기 등)과 유지 동작(앉기·매달리기 등)을 모두 이 하나의 OneShot으로 처리한다. 재생할 애니메이션 이름만 shot 입력의 클립 노드에 갈아끼우고 `ONE_SHOT_REQUEST_FIRE`를 쏜다.
- **`ActionA` / `ActionB` + `ActionMix`(Transition)**: shot 입력은 클립 노드 하나가 아니라 A/B 두 개를 `ActionMix`(Transition, xfade 0.14s)로 물려 둔다. 시작 동작 → 유지 동작으로 이어질 때(예: `Slide_Start` → `Slide`) 슬롯을 번갈아 쓰며 짧게 크로스페이드해, 클립이 한 프레임에 툭 바뀌며 움찔하는 것과 기본 블렌드(idle/walk)로 자세가 새는 것을 막는다([Phase 5](motion-lab-plan-phase-5) D2 다듬기). 순수 콤보(`_Rec`)만 종전대로 재발사한다.

## 설계 결정
상태를 노드 단위로 90개 가까이 나열하는 대신, **"재생할 애니메이션 이름만 바꾸는" 방식 하나로 모든 단발/유지 동작을 처리**한다. 새 동작(예: 새 감정표현)을 추가해도 트리 구조 자체는 바뀌지 않고 GDScript 쪽 딕셔너리(`STANCE_KEYS`, `EMOTE_KEYS` 등)만 늘어난다. 근거와 트레이드오프는 [motion-lab-adr-001-single-oneshot-action-node](motion-lab-adr-001-single-oneshot-action-node) 참고.

[ADR-008](motion-lab-adr-008-player-state-machine)은 이 트리를 **건드리지 않았다** — `AnimSet.build`가 만드는 노드·연결은 불변이고, `player.gd`의 스크립트 레이어만 플래그 조합에서 이동모드 FSM + 재생 컴포넌트(`ActionAnim`)로 재구성됐다(Phase 7). 어떤 클립을 언제 shot 입력에 실을지는 여전히 GDScript가 정한다.

## 관련
- 실제 상태 전이·잠금 로직은 [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) 참고. shot 입력을 구동하는 `ActionAnim` 컴포넌트도 거기 있다.
