# 모듈 검증 씬 가이드

> 최초 작성일: 2026-09-11

opt-in 능력 모듈([ADR-010](motion-lab-adr-010-opt-in-capability-modules))마다 검증 씬
(`scenes/training_<모듈>.tscn`)을 하나 둔다. 그 씬의 `Player/Modules` 에는 **basic
(`LocomotionModule`) + 그 모듈 하나만** 붙인다(2026-09-11 사용자 결정, Phase 10 M2 #132).

## 원칙

- **씬 하나 = 모듈 하나.** 그 씬에서 보이는 동작은 basic 위에 그 모듈이 얹은 것뿐이어야
  한다 — 다른 모듈이 같이 있으면 어느 쪽의 동작·버그인지 눈으로 가를 수 없다.
- **지형은 basic 이 다닐 수 있게.** 모듈이 없어도 레인까지 갈 수 있어야 baseline(모듈을
  뗀 사본) 비교가 성립한다. 예: 점프 씬의 덱 진입은 계단(StepUp 몫)이 아니라 경사로.
- **씬 스모크 테스트가 이 계약을 단언한다** — `Player/Modules` 자식이 정확히
  `[LocomotionModule, <그 모듈>]` 인지(`test_training_<모듈>.gd` "씬 authoring 계약").
- **모듈 조합**(StepUp 위에서 점프, 공중에서 E, 순서 규약 등)은 이 씬들에서 보지 않는다 —
  헤드리스 단언(`test_<모듈>.gd`)이 경계 조건을 고정하고, 눈으로 보는 것은 별도
  **복합 검증 씬**의 몫이다(백로그 — godot 이슈, 마일스톤 미정).
- **씬 로컬 오브젝트는 모듈이 아니다.** 모듈이 "게임 쪽 몫"으로 남긴 것(대상 탐지·오브젝트
  로직 — [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) 결정 2)을 눈으로
  보려면 씬이 소비자 코드로 갖는다: `scenes/props/` 아래 레버·문처럼 **애드온 밖**에, 애드온
  표면(`interact()`·시그널·관측 프로퍼티)만 쓰고, 오브젝트 규약(`use()`)은 덕 타입 한 줄 —
  `Interactable` 인터페이스·베이스 클래스·탐지기를 애드온에 두지 않는다(그 트리거는 ADR-017
  후속 절). 씬 스모크는 이 게이팅(범위 밖 입력 무시)까지 단언한다.
- **검증 편의는 씬 쪽 공용 노드로 나눈다.** HUD(`scenes/hud/training_hud.tscn`)와 시점/정면
  토글(`training_pov_toggles.tscn`, [#139](https://github.com/align-seongjun/motion-lab-godot/issues/139))처럼
  모든 검증 씬이 같이 쓰는 것은 애드온에 넣지 않고 씬마다 인스턴스로 얹는다 — 새 검증 씬은 이 둘을
  기본으로 붙이고, 씬 스모크가 부착을 단언한다.

## 현재 씬

| 씬 | 모듈 | 스모크 |
|----|------|--------|
| `training_basic.tscn` | basic 만 (상호작용은 [#135](https://github.com/align-seongjun/motion-lab-godot/issues/135) 로 분리) | `test_training_basic` |
| `training_interaction.tscn` | basic + `InteractionModule` (+ 씬 로컬 레버·문 `scenes/props/` — 모듈이 아니라 게임 레이어 예시, [#137](https://github.com/align-seongjun/motion-lab-godot/issues/137)) | `test_training_interaction` |
| `training_step_up.tscn` | basic + `StepUpModule` | `test_training_step_up` |
| `training_jump.tscn` | basic + `JumpModule` | `test_training_jump` |
| `training_crouch.tscn` | basic + `CrouchModule` (통로 3개 — 벽 없이 천장 슬래브만, 기립 불가 자리는 빨간 오버레이) | `test_training_crouch` |
