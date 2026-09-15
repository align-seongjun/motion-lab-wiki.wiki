# motion_lab 애드온 v0.2.0 QA 체크리스트

> 최초 작성일: 2026-09-15
> 대상: 파생 레포 `motion-lab-addon` 태그 `v0.2.0`. 기능 변화 없는 **breaking 개명** 릴리스([ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset))라 반입·참조 이름·basic 걷기만 짧게 본다 — 모듈별 동작은 [v0.1.0 체크리스트](motion-lab-qa-v0.1.0) 그대로 유효. 패치노트: [patch-notes](patch-notes) v0.2.0.

## 갱신 — v0.1.0 소비자
- [ ] `git subtree pull --prefix=addons/motion_lab motion-lab-addon v0.2.0 --squash` 이 충돌 없이 들어오고 `assets/basic.glb` 가 사라지고 `assets/locomotion.glb` 가 있다
- [ ] 소비자 코드의 `basic/…` 클립 참조를 `locomotion/…` 로 바꾸기 전엔 그 참조가 에러(없는 라이브러리)로 드러나고, 바꾼 뒤 사라진다

## 반입 — 새 소비자
- [ ] 빈 Godot 4.7 프로젝트에 `git subtree add … v0.2.0 --squash` → 플러그인 켜기 → `player_basic.tscn` 만 얹어 실행 시 에러 0, WASD 로 걷는다
- [ ] `AnimationPlayer` 라이브러리 목록이 `locomotion` 하나(모듈 없을 때), 모듈을 붙이면 모듈 이름의 라이브러리가 하나씩 는다

## 이름
- [ ] README·`plugin.cfg` 설명·`assets/` 에 "tier"·`basic.glb` 가 남아 있지 않다(`grep -ri tier addons/motion_lab` 0건)
