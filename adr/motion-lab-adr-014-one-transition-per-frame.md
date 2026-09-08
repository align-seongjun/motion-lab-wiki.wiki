# ADR-014: FSM 전이는 프레임당 1회 — 전이 프레임엔 `enter()` 까지만

> 최초 작성일: 2026-09-08
> 상태: Accepted
>
> [ADR-008](motion-lab-adr-008-player-state-machine)이 세운 이동모드 FSM 의
> **전이 시맨틱만** 확정한다. FSM 구조 자체(상태 = `PlayerState` 파생, 전이는
> 문자열, 미등록 이름은 `push_error` + 무시)와
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules)의 모듈이 상태를
> 등록하는 방식은 무영향이다.

## 배경

`PlayerStateMachine.physics_process` 는 상태가 다음 상태 이름을 돌려주면 **같은
물리 프레임에** 새 상태의 `physics_process` 를 **같은 `delta` 로 다시** 돌렸다.
`MAX_CHAIN`(4)까지 이어서 돌리고, 넘으면 잘랐다.

```gdscript
var next := _current.physics_process(delta)
var depth := 0
while next != &"" and depth < MAX_CHAIN:
	transition_to(next)
	next = _current.physics_process(delta)   # ← 새 상태를 같은 delta 로 또
	depth += 1
```

문제는 상태의 `physics_process` 가 **부수효과를 갖는다**는 것이다.
`LocomotionState.physics_process` 는 그 안에서 `host.move_and_slide()` 를 부른다.
즉 전이가 일어난 프레임에는 `move_and_slide` 가 한 프레임에 2회 적용된다
(`MAX_CHAIN` 이 4이므로 최악 5회). 중력 적분·`blend_position` 갱신도 같이 중복된다.

basic tier 는 상태가 `Locomotion` 하나뿐이고 항상 `&""` 를 돌려주므로 이 경로가
한 번도 실행되지 않는다 — **잠복 상태**다. Jump / Parkour 등 두 번째 상태를
등록하는 첫 모듈이 붙는 순간 발현한다. 그래서 모듈을 붙이기 전에 정한다.

이 문제는 "한 프레임에 상태가 몇 번 행동할 수 있는가" 라는 규약이 정해진 적이
없어서 생겼다. ADR-008 은 상태 분해만 정의했고 전이 타이밍은 열어 뒀다.

## 결정

### 1. 한 물리 프레임에 상태의 `physics_process` 는 정확히 1회

전이가 요청되면 `transition_to()`(= 이전 상태 `exit()` + 새 상태 `enter()`)까지만
하고 그 프레임을 끝낸다. 새 상태는 **다음** 물리 프레임부터 돈다.

```gdscript
func physics_process(delta: float) -> void:
	var next := _current.physics_process(delta)
	if next != &"":
		transition_to(next)
```

프레임이 낭비되지 않는다 — 전이를 요청한 이전 상태가 이미 그 프레임의 이동을
수행한 뒤 넘기기 때문이다. 한 프레임 = 한 상태가 행동 + 필요하면 인계.

### 2. `MAX_CHAIN` 과 그 가드를 제거

체인 자체가 없어지므로 상한도, 초과 시
`push_error`([#83](https://github.com/align-seongjun/motion-lab-godot/issues/83)에서
추가)도 함께 없어진다. `enter()` 는 다음 상태 이름을 돌려줄 수 없으므로 한
프레임 안에서 루프가 성립하지 않는다.

프레임을 **가로질러** 두 상태가 핑퐁하는 배선 실수(A→B→A→B)는 여전히 가능하지만,
프레임을 잡아먹지 않고 육안으로 드러나므로 별도 가드를 두지 않는다.

### 3. 상태는 계속 자기 `physics_process` 안에서 이동을 수행한다

`move_and_slide` 호출을 host 의 `physics_post` 자리로 옮겨 "프레임당 1회"를
구조적으로 보장하는 안도 검토했으나 채택하지 않는다. 그러면 모든 상태가 "직접
`move_and_slide` 를 부르지 않는다" 는 규약을 지켜야 하는데 이를 강제할 장치가
없다 — 규약을 늘리는 대신 상한을 없애는 쪽을 고른다.
[ADR-010](motion-lab-adr-010-opt-in-capability-modules)의 "상태는 host 의 이동
프리미티브를 부른다" 는 구도가 그대로 유지된다.

## 결과

- 전이에 **1 물리 프레임(60Hz 기준 약 16.7ms) 지연**이 붙는다. 감수한다 — 점프
  입력이 다음 프레임에 반영되는 것은 체감되지 않는 수준이고, 이동이 2회 적용되어
  캐릭터가 순간이동하는 쪽이 훨씬 나쁘다.
- 상태 작성 규약이 늘지 않는다. 상태는 지금처럼 자기 `physics_process` 안에서
  이동을 끝내고 다음 상태 이름만 돌려주면 된다.
- 전이 도중 즉시 재전이가 필요한 설계(전이용 경유 상태)는 프레임 하나를 쓴다.
  필요해지면 그때 `enter()` 가 다음 상태를 돌려주는 형태를 별도 ADR 로 검토한다.
- `tests/test_state_machine.gd` 가 이 규약을 회귀 감시한다 — 더미 상태 2개로 한
  `physics_process` 호출에 상태 하나만 도는지 단언한다.

## 대안

- **상태가 이동을 `physics_post` 로 미룸** — 결정 3 참조. 전이 지연이 없고 체인도
  살릴 수 있지만, 강제 장치 없는 규약에 정확성을 맡기게 된다.
- **`MAX_CHAIN` 을 1 로** — 겉보기 효과는 결정 1 과 같으나, "체인은 지원하되 상한이
  1" 이라는 애매한 상태로 남아 나중에 누가 상한을 올리면 문제가 되돌아온다.
  구조를 없애는 편이 낫다.
- **`delta` 를 나눠서 전달** — 전이 후 남은 시간만큼만 새 상태를 돌린다. 물리적으로
  가장 정확하지만 `move_and_slide` 를 프레임에 2회 부르는 것 자체는 그대로다.
