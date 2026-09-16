# motion_lab 애드온 v0.4.0 QA 체크리스트

> 최초 작성일: 2026-09-16
> 대상: 파생 레포 `motion-lab-addon` 태그 `v0.4.0`(2026-09-16 릴리스, 파생 `main@a19b2b8`). 프리셋 씬 2개(FR-ML-101, [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 결정 3) — breaking 없음. 패치노트: [patch-notes](patch-notes) v0.4.0. 각 모듈의 동작 자체는 [v0.3.0 체크리스트](motion-lab-qa-v0.3.0)에서 판정한 것을 전제로, 여기서는 **씬 조합이 basic 상속 + 노드 2개만으로 같은 결과를 내는지**만 본다.
> 육안은 프리셋 씬을 소비자처럼 얹어서 — godot 레포에 프리셋별 검증 씬은 없다(조합 육안은 `training_combined.tscn`). 판정 보조가 필요하면 `training_combined.tscn` 의 `Player` 를 프리셋 씬으로 갈아끼운 임시 사본을 쓴다.

## 갱신 — v0.3.0 소비자
- [ ] `git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.4.0 --squash` 이 충돌 없이 들어오고 `addons/motion_lab/scenes/player_explorer.tscn` · `player_platformer.tscn` 이 있다
- [ ] 기존 `player_basic.tscn` 을 쓰던 씬은 아무것도 바뀌지 않는다(에러 0, 동작 동일)

## 반입 — 새 소비자
- [ ] 빈 Godot 4.7 프로젝트에 `git subtree add … v0.4.0 --squash` → 플러그인 켜기 → `player_explorer.tscn` 만 얹어 실행 시 에러 0, WASD 로 걷고 C 로 숙이고 E 로 `Interact` 클립이 돈다
- [ ] 같은 프로젝트에 `player_platformer.tscn` 만 얹어 실행 시 에러 0, Space 로 뛰고 C 로 숙인다
- [ ] 에디터에서 프리셋 씬을 열면 `Modules` 밑에 모듈 노드 2개가 basic 노드와 함께 보이고(상속 씬), 모듈 노드를 지워도 basic 이 그대로 돈다

## explorer (Interaction → Crouch)
- [ ] 앉은 채 E — 골반·다리는 앉은 채, 상체만 `Interact`. 재생 중 W 를 눌러도 안 움직인다. 끝나도 숙인 채
- [ ] 서서 E — 종전 전신 `Interact`
- [ ] 천장 1.4 m 아래 앉은 채 C — 거부(빨간 오버레이), 걸어 나와서 C 로 기립

## platformer (Jump → Crouch)
- [ ] 서서 Space — 보통 점프(정점 ≈ 1.1 m), 착지가 한 번의 감속으로 보인다
- [ ] 열린 곳 앉은 채 Space — 그 프레임 일어서고 0.1 s 뒤 이륙, 보통 점프보다 높이(≈ 1.8 m), 착지 후 선 채
- [ ] 천장 1.4 m 아래 앉은 채 Space — 뛰지 않고 `Hit_Chest` 가 상체만 재생, 숙인 채 그대로
- [ ] 낙하 중 C — crouch 유지(이탈은 액션에만), 착지해도 숙인 채

## 게이트
- [ ] `bash tests/run.sh` 19종 통과, 경고 0(`test_presets` 포함) · `bash tests/verify_addon_import.sh` 반입 OK(프리셋 2개 부착 행 포함)
- [ ] `player_explorer.tscn` 에서 `CrouchModule` 노드를 `InteractionModule` 앞으로 옮기면 `test_presets` 의 "Modules 자식 순서" 가 **실패**한다(계약이 살아 있음)
