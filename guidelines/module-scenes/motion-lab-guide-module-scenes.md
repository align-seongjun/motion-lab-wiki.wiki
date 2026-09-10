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

## 현재 씬

| 씬 | 모듈 | 스모크 |
|----|------|--------|
| `training_basic.tscn` | basic 만 (상호작용은 [#135](https://github.com/align-seongjun/motion-lab-godot/issues/135) 로 분리) | `test_training_basic` |
| `training_interaction.tscn` | basic + `InteractionModule` | `test_training_interaction` |
| `training_step_up.tscn` | basic + `StepUpModule` | `test_training_step_up` |
| `training_jump.tscn` | basic + `JumpModule` | `test_training_jump` |
