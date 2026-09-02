# 캐릭터 동작 상태 관리

## 개요
`player.gd`는 명시적 상태 머신 클래스 대신, 소수의 플래그 변수 조합으로 "지금 어떤 동작 중인가"를 표현한다.

## 핵심 상태 변수

| 변수 | 의미 |
|------|------|
| `_action` | 지금 OneShot으로 재생 중인 애니메이션 이름(""이면 이동 애니메이션만 재생) |
| `_action_kind` | 동작의 논리적 분류(`attack`/`sit`/`climb`/`hang`/`slide` 등) — 종료 조건 분기에 사용 |
| `_action_hold` | true면 시간이 아니라 코드가 끝낼 때까지 유지(루프 애니메이션 전제) |
| `_action_lock` | 재생 동안 이동을 막는가 |
| `_action_sticky` | true면 이동 입력만으로 풀리지 않고 명시적 해제가 필요(앉기·운전 등) |
| `_action_next` | 현재 동작이 끝난 뒤 이어 재생할 동작(체이닝) |

## 입력 분기
`_physics_process`는 매 프레임 `_action_sticky` 여부로 입력 처리 함수를 나눈다:
- `_free_input`: 평소 입력(스탠스 전환, 공격, 감정표현, 파쿠르 트리거 등)
- `_sticky_input`: 지속 상태(`_action_kind`)별로 별도 해제 조건만 검사

## 설계 결정
**왜 별도 상태 머신 클래스가 아니라 플래그 조합인가**: 동작 종류가 늘어날 때마다 상태(state) 자체를 늘리는 대신, `_play(anim, kind, hold, lock, sticky, next)` 한 함수의 인자 조합으로 새 동작 유형을 표현한다. [motion-lab-arch-animation-tree](motion-lab-arch-animation-tree)의 "OneShot 하나로 전부 처리" 결정과 쌍을 이루는 선택이다 — 애니메이션 트리 쪽 구조를 단순하게 유지하려면 재생 상태 관리도 데이터 조합 방식이어야 앞뒤가 맞는다.

## 타이밍 상수
낙하/착지 오판정을 막기 위한 유예 시간(`COYOTE_TIME`), 점프 직후 착지 판정을 잠그는 `JUMP_LOCKOUT` 등 다수의 타이밍 상수가 있다 — 값을 바꾸기 전에 `player.gd` 상단 주석(왜 이 값이 필요한지)을 먼저 읽는다.
