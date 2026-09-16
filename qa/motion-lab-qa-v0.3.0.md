# motion_lab 애드온 v0.3.0 QA 체크리스트

> 최초 작성일: 2026-09-16
> 대상: 파생 레포 `motion-lab-addon` 태그 `v0.3.0`(릴리스 대기). [ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 스탠스 레이어 — **breaking**(`crouch_height` 제거 · `ensure_stance` 시그니처 · 카메라 기본값). 패치노트: [patch-notes](patch-notes) v0.3.0. 모듈별 기본 동작은 [v0.1.0 체크리스트](motion-lab-qa-v0.1.0) 그대로 유효.
> 육안은 godot 레포 `scenes/training_combined.tscn`([#133](https://github.com/align-seongjun/motion-lab-godot/issues/133)) — 조작 가능한 창에서, HUD 의 `스탠스`·`거부`·`상태` 행과 빨간 오버레이가 판정 보조.

## 갱신 — v0.2.0 소비자
- [ ] `git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.3.0 --squash` 이 충돌 없이 들어오고 `addons/motion_lab/stances/unarmed.tres` · `crouch.tres` · `core/stance.gd` · `core/stance_layer.gd` 가 있다
- [ ] `CrouchModule` 에 `crouch_height` 를 저작해 둔 씬이 있으면 그 프로퍼티가 사라지고(경고), `stance` 리소스의 `capsule_height` 로 옮긴다
- [ ] 소비자 코드가 `AnimSet.ensure_stance(tree, player, "name", dict)` 를 직접 불렀다면 에러로 드러나고, `Stance` 리소스로 바꾸면 사라진다

## 반입 — 새 소비자
- [ ] 빈 Godot 4.7 프로젝트에 `git subtree add … v0.3.0 --squash` → 플러그인 켜기 → `player_basic.tscn` 만 얹어 실행 시 에러 0, WASD 로 걷는다(`ctx.stance` 는 있지만 `unarmed` 하나)
- [ ] `Modules` 에 `CrouchModule` 만 붙여도 C 로 숙이고 일어선다(`crouch.tres` 기본값) — 캡슐 1.2 / 눈높이 −0.6

## 스탠스 × 액션 (training_combined.tscn)
- [x] **앉은 채 E** — 골반·다리는 앉은 채, 상체만 `Interact`(머리가 1.2 m 캡슐 안). 서서 E 는 종전 전신 클립. 레버 범위 안이면 둘 다 문이 열린다
- [x] **열린 곳 앉은 채 Space** — 그 프레임 일어서고(HUD `스탠스` 행 `unarmed (이탈 중)`) 0.1 s 뒤 이륙, 보통 점프보다 높이(1.3 m 블록을 넘는다), 착지 후 선 채. 카메라가 두 번 꺾이지 않고 착지가 한 번의 감속으로 보인다
- [x] **통로 안 앉은 채 Space** — 뛰지 않고 `Hit_Chest` 가 상체만 재생, HUD `거부` 행에 `jump — refused · 빠져나갈 수 없음(천장)`, 숙인 채 그대로(빨간 오버레이 유지)
- [x] **통로 안 앉은 채 E** — 상체만 `Interact`, 머리가 슬래브를 관통하지 않는다
- [x] **앉은 채 계단** — 연석 0.2 는 넘고 턱 0.5 는 막힌다, 일어서면 0.5 도 넘는다
- [x] 1.3 m 블록 위에서 숙인 채 걸어 내려가기 — 낙하 중에도 crouch 유지(이탈은 액션에만), 착지해도 숙인 채
- [x] 1인칭(I)에서도 위 전부 동작 — 피벗 Y 스무딩은 1인칭에 적용되지 않는다(눈 = 몸)

## 카메라 (basic 포함)
- [x] 보통 점프 착지 — 순간 정지 + 재하강이 아니라 한 번의 감속. `follow_y_smoothing = 0` 으로 두면 종전과 같다
- [x] 계단·경사 오르내림에서 카메라가 튀지 않는다(지연은 시정수 0.18 s 이내)
- [ ] 순간이동(리스폰)에서 카메라가 멀리서 따라오지 않고 스냅한다(5 m 임계)

## 게이트
- [x] `bash tests/run.sh` 18종 통과, 경고 0 · `bash tests/verify_addon_import.sh` 반입 OK
- [x] `crouch.tres` 에서 `exit_actions` 의 `jump` 를 지우면 `test_stance_matrix` 가 `crouch × jump = unspecified` 로 **실패**한다(게이트가 살아 있음)
