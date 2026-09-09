# motion-lab 진행 상태

> 현재 진행 상태를 스캔하는 **가벼운 인덱스**. 작업 완료 시 직접 갱신하는 가변 문서(버전 관리 대상 아님).
> "왜/어떻게"는 커밋 메시지·ADR·계획 문서가 정본 — 여기서는 링크로 유도만 한다. 한 항목 = 한 구절 + 링크.
> 타임스탬프는 분 단위(KST). 2026-09-04 경량 형식 전환 이전 행은 날짜만 있다.

---

## 현재 상태

_2026-09-09 15:51 기준_

- **[Phase 11 — 1인칭/3인칭 양용 컨트롤러](plan/phase-11/motion-lab-plan-phase-11.md)** 인지 완료 — [ADR-015](adr/motion-lab-adr-015-dual-pov-facing-policy.md) 결정 4건(basic 흡수 · facing/camera 독립 · BlendSpace2D · 옆뒤 walk 상한), M1~M4 / task 11-1~11-12. **[Phase 10 M1](plan/phase-10/motion-lab-plan-phase-10.md)([마일스톤 10](https://github.com/align-seongjun/motion-lab-godot/milestone/10), 열린 이슈 6)은 이 Phase 뒤로 대기**
- **다음**: Phase 11 마일스톤·이슈 12건 생성(미생성) → M1 11-1 `build-m2m.py` 에 strafe 3클립 추가(blender 레포) → 11-2 `player_basic.tscn` `libraries/m2m` 재연결
- **브랜치**: `godot main@bfeaa7e` · `blender main@0395302` · `wiki master` (Phase 11 문서만 커밋, 코드 미착수)

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-09-02 | [x] 2026-09-02 | [ ] | 0 — 프로젝트 셋업 및 문서화 | [계획](motion-lab-plan-phase-0) | |
| [x] 2026-09-02 | [x] blender@6d78783 2026-09-02 | [x] 2026-09-02 | 1 — 캐릭터 베이스 + UAL 애니메이션 통합 | [계획](motion-lab-plan-phase-1) | 소급 |
| [x] 2026-09-02 | [x] godot-test@a7e69fb 2026-09-02 | [x] 2026-09-02 | 2 — Godot 검증 플레이그라운드 | [계획](motion-lab-plan-phase-2) | 소급 |
| [x] 2026-09-02 | [x] 2026-09-02 | [ ] | 3 — GitHub 연동(private 코드 + public 위키 캐리어) | [계획](motion-lab-plan-phase-3) | |
| [x] 2026-09-03 | [x] blender@231f343 godot@cc36e73 2026-09-03 | [ ] | 3.x — 커스텀 동작 파이프라인 이관 | [ADR-002](motion-lab-adr-002-blender-authored-custom-motions) | 육안 확인 대기 |
| [x] 2026-09-02 | [ ] | [ ] | 4 — 추가 에셋 확장 | [계획](motion-lab-plan-phase-4) | 장르/플랫폼 미정 — 보류 |
| [x] 2026-09-03 | [x] blender@52eb312 godot@c7c1db1 2026-09-03 | [x] 2026-09-03 | 5 — 애니메이션·리그 소스 mesh2motion 전면 이관 | [계획](motion-lab-plan-phase-5) | [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) · [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries) · [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files) |
| [x] 2026-09-03 | [x] godot@1b5593b 2026-09-03 · wiki 2026-09-03 | [ ] | 6 — 검증 플레이그라운드 재설계 | [계획](motion-lab-plan-phase-6) | [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) · [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) · Dormant([ADR-011]·[ADR-013]) — 대상 씬 제거, 육안 패스 #26 닫힘 |
| [x] 2026-09-03 | [x] godot@798f61b · wiki 2026-09-04 | [x] 2026-09-04 | 7 — `player.gd` FSM 분해 | [계획](motion-lab-plan-phase-7) | [ADR-008](motion-lab-adr-008-player-state-machine) · [PR #28](https://github.com/align-seongjun/motion-lab-godot/pull/28) · 7-1~7-14 완료 |
| [x] 2026-09-04 | [x] godot@c2be5bf · wiki 2026-09-04 | [ ] | 8 — 훈련장 씬 분리 (동작 패밀리별) | [계획](motion-lab-plan-phase-8) | [ADR-009](motion-lab-adr-009-training-ground-scene-split) · [PR #40](https://github.com/align-seongjun/motion-lab-godot/pull/40) · 8-1~8-12 완료 · Dormant([ADR-011]·[ADR-013]) — 대상 씬 제거, 육안 패스 폐기 |
| [x] 2026-09-08 | [x] `godot main@39cd69f` 2026-09-08 | [x] 2026-09-08 | 9 — opt-in 능력 모듈 분해 + `motion_lab` 애드온 | [계획](plan/phase-9/motion-lab-plan-phase-9.md) | [ADR-010](motion-lab-adr-010-opt-in-capability-modules)+[011](motion-lab-adr-011-basic-tier-ship-legacy-archive)+[012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) · Stage A(#62)+L(#71) 머지 · B–G 폐기→on-demand · step-up 제거(#74)+중립 레이어 축소(#77, ms #8) · 육안 패스 완료 |
| [x] 2026-09-09 | [ ] | [ ] | 10 — basic 이후 능력 모듈 로드맵 (수직 이동부터) | [계획](plan/phase-10/motion-lab-plan-phase-10.md) | seam 부채 기준 난이도 정리 · M1 [마일스톤 10](https://github.com/align-seongjun/motion-lab-godot/milestone/10) 열린 채 **Phase 11 뒤로 대기**(#75·#88~#92) |
| [x] 2026-09-09 | [ ] | [ ] | 11 — 1인칭/3인칭 양용 컨트롤러 | [계획](plan/phase-11/motion-lab-plan-phase-11.md) | [ADR-015](adr/motion-lab-adr-015-dual-pov-facing-policy.md)([ADR-012] 부분 개정) · M1 클립 파이프라인 → M2 2D 블렌드 → M3 facing → M4 카메라 모드 |

- **인지**: `[x] YYYY-MM-DD` — Phase 계획 수립 완료, 세부 작업 항목 정의
- **대응**: `[x] {커밋해시} YYYY-MM-DD` — 구현 완료, 최종 커밋
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 동작 확인 완료
- **계획**: 해당 Phase의 세부 작업 항목이 정의된 계획 문서 링크
- **비고**: ADR/PR/마일스톤 링크 위주, 최대 한 구절

---

## 문서 이력

초기 콘텐츠(요구사항 11개/아키텍처 7개+ADR 1건/가이드라인 1개/개발계획/용어사전)는 2026-09-02에 blender·godot-test 레포의 기존 코드와 에셋을 기반으로 일괄 작성됐다 — 이후 개정 이력은 각 영역 인덱스와 git으로 추적한다.

---

## 변경 로그

행마다 `분 단위 시각 | 한 구절 | 참조`. 무엇을 했는지 한 줄, 왜·어떻게는 참조가 정본.

| 일시 | 내용 | 참조 |
|------|------|------|
| 2026-09-02 | 위키 스캐폴드 생성 | — |
| 2026-09-02 | 요구사항/아키텍처/가이드라인/계획/용어사전 초기 콘텐츠 + ADR-001 | — |
| 2026-09-02 | Phase 1/2 소급 확인 — 헤드리스 골든패스 실패 0 | — |
| 2026-09-02 | Phase 0 대응 완료 (GitHub 연동은 Phase 3으로 분리) | — |
| 2026-09-02 | Phase 3 완료 — GitHub 레포 3개(blender/godot private, wiki public) 생성·push | — |
| 2026-09-03 | Phase 3.x — `custom/Hang`을 Blender `custom.blend`→`custom.glb`로 재저작, `HANG_*` 재실측 | [ADR-002](motion-lab-adr-002-blender-authored-custom-motions) · blender@231f343 · godot@cc36e73 |
| 2026-09-03 | Phase 5 착수 — mesh2motion 전면 이관 결정, 클립 참조 커버리지 감사, 라이선스 분류 | [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) |
| 2026-09-03 | Phase 5 A2~A5 — 위키 requirements/architecture/guidelines/glossary·스냅샷을 단일 `m2m` 기준으로 개정 | — |
| 2026-09-03 | Phase 5 B1 — `mesh2motion-assets@9ba8216` human CC0 98파일 `vendor/mesh2motion/` 벤더링 | blender@79cc268 |
| 2026-09-03 | Phase 5 B2 — 스켈레톤이 ADR-003 초안과 다름 발견(deform 66본 UE식, 수제 컨트롤 릭), 위키 정정 | — |
| 2026-09-03 | Phase 5 커버리지 감사표 재구성 (85 클립 참조 → Quaternius 팩 / M2M 매핑) | [감사표](motion-lab-plan-phase-5-coverage-audit) |
| 2026-09-03 | Phase 5 B3 — Blender 파일 구성, M2M 갭 클립 3개 basename relink | — |
| 2026-09-03 | Phase 5 설계 개정 — 단일 glb 병합 폐기 → 출처별 2개 라이브러리(`quaternius` 동결 / `m2m` 가변) | [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries) |
| 2026-09-03 | Phase 5 B4~B7 — build-quaternius/build-m2m.py → `quaternius.glb`(82) + `m2m.glb`(4), 폐지 `.blend` git rm | blender@11dc62f · blender@8507216 |
| 2026-09-03 | Phase 5 B8 — build-character.py → `mannequin.glb`(66 deform본, 스켈레톤 3 glb 동일) | blender@7bb7807 |
| 2026-09-03 | Phase 5 C·D1 — 클립 참조 전면 remap, 구 `.glb` 제거, `HANG_DROP`/`HANG_WALL_GAP` 재실측 | godot@3a34d2c |
| 2026-09-03 | Phase 5 D2 — 육안 확인 + 재생 다듬기(루프 플래그, `ActionA`/`ActionB`+`ActionMix` xfade). 잔여 감 조정 후속 분리 | godot@14d33c8 · godot@a603fdc |
| 2026-09-03 | Phase 5 C13 — blender 저작 파일명 통일(`mannequin.blend`, `m2m-*.blend`), `PIPELINE.md` 신설. glb 바이트 동일 | — |
| 2026-09-03 | Phase 5 B9/A7 — 애니 클립 `animations/<출처>/` 디렉토리화, Quaternius 82 per-clip `.blend` 추출. glb 바이트 동일 | [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files) · blender@6cb1f9b · blender@4eb71a2 |
| 2026-09-03 | Phase 5 push + PR — wiki→origin/master, blender PR #3, godot PR #5, 3.x 잔여 이슈 5건 close | [blender#3](https://github.com/align-seongjun/motion-lab-blender/pull/3) · [godot#5](https://github.com/align-seongjun/motion-lab-godot/pull/5) |
| 2026-09-03 | Phase 5 마감 — 두 PR 머지, 확인 `[x]` | blender@52eb312 · godot@c7c1db1 |
| 2026-09-03 | Phase 6 인지 — 범위 확정(stage 6 district + ZoneManifest / clip_inspector + ClipProbe / 테스트 강화). player.gd FSM은 Phase 7로 분리 | [계획](motion-lab-plan-phase-6) |
| 2026-09-03 | Phase 6 구현 — 6A~6D: ZoneManifest+stage 재작성, clip_probe/clip_inspector, 테스트 5종+`run.sh` 게이트+`clip_metrics.json` golden, 위키 ADR-006/007·FR-073~075 | godot `feat/phase-6-playground-redesign` (미push) |
| 2026-09-03 | Phase 6 마감 — PR #10 머지, 대응 `[x]`. 이음매 후속은 마일스톤 `클립 품질`로 분리 | [PR#10](https://github.com/align-seongjun/motion-lab-godot/pull/10) → godot@1b5593b |
| 2026-09-03 | Phase 7 인지 — A+콤보 승격 절충안 확정(이동모드 FSM 7상태 + 컴포넌트 5). plan 14 task, 마일스톤 #3 이슈 #11–#24 | [ADR-008](motion-lab-adr-008-player-state-machine) · [계획](motion-lab-plan-phase-7) |
| 2026-09-03 | Phase 7 7-1 — ADR-008 + plan-phase-7 + `arch-character-state-machine` 재작성 | wiki@1328161 · [#11](https://github.com/align-seongjun/motion-lab-godot/issues/11) |
| 2026-09-03 | Phase 6 육안 패스(부분) — 관찰 전부 기존 한계. 발견: 디스트릭트 패드 20cm 높음 → `fix/stage-district-pads` | godot@2fb893f · [PR#27](https://github.com/align-seongjun/motion-lab-godot/pull/27) · [#26](https://github.com/align-seongjun/motion-lab-godot/issues/26) |
| 2026-09-04 | 패드 수정 머지, `feat/phase-7-player-fsm`를 `main`에 리베이스. 바닥 시각 스타일 판단 보류 | [PR#27](https://github.com/align-seongjun/motion-lab-godot/pull/27) → godot@031bde7 · [#25](https://github.com/align-seongjun/motion-lab-godot/issues/25) |
| 2026-09-04 00:00 | Phase 7 7-2 — `CameraRig` 추출(마우스룩·캡처·`consume_click`) | godot@178fcd7 · [#12](https://github.com/align-seongjun/motion-lab-godot/issues/12) |
| 2026-09-04 00:07 | Phase 7 7-3 — `ActionAnim` 추출(OneShot 재생기 + `ActionMix` 슬롯 로직) | godot@1ac117e · [#13](https://github.com/align-seongjun/motion-lab-godot/issues/13) |
| 2026-09-04 10:03 | Phase 7 7-4 — `LedgeSensor` 추출(턱 탐지 + `HANG_*` 오프셋) | godot@91d66d2 · [#14](https://github.com/align-seongjun/motion-lab-godot/issues/14) |
| 2026-09-04 10:15 | Phase 7 7-5 — `ZoneInteractor` 추출(구역 스캔·프롬프트·상호작용). 커버리지 소스를 `ClipProbe.controller_src()`로 전환. `player.gd` 1004→658줄 | godot@63211a7 · [#15](https://github.com/align-seongjun/motion-lab-godot/issues/15) |
| 2026-09-04 11:49 | Phase 7 7-6 — `Combat` 추출(스탠스별 공격·콤보·조준·`_strike`). 공격 입력이 `_combat.*` 라우팅. `player.gd` 658→521줄 | godot@81947ca · [#16](https://github.com/align-seongjun/motion-lab-godot/issues/16) |
| 2026-09-04 11:58 | Phase 7 7-7 — `PlayerStateMachine` + `PlayerState` 베이스 + `LocomotionState`. `_physics_process` 지상 경로를 상태로 이관, FSM 디스패치 도입(동작 불변). `player.gd` 521→498줄 | godot@e215950 · [#17](https://github.com/align-seongjun/motion-lab-godot/issues/17) |
| 2026-09-04 12:10 | Phase 7 7-8 — `AirborneState` 분리(`_update_air` 공중·착지 → 새 상태, 지상 이탈 → `LocomotionState._try_leave_ground`). `_airborne` bool 유지, FSM 이 한 프레임 뒤따름(동작 불변). `player.gd` 498→470줄 | godot@b5a22fd · [#18](https://github.com/align-seongjun/motion-lab-godot/issues/18) |
| 2026-09-04 12:28 | Phase 7 7-9 — `ClimbState`/`HangState` 분리(`_start_climb`/`_advance_climb`·`_start_hang`/`_process_hang` → FSM 상태, `_climb_*`/`_hang_*` 필드 이관). `LocomotionState`의 climb/hang early-return 사다리 삭제, `_try_leave_ground` 가 직접 전이. `_hanging` 포워딩 프로퍼티(get/set). `player.gd` 470→398줄 | godot@8db438b · [#19](https://github.com/align-seongjun/motion-lab-godot/issues/19) |
| 2026-09-04 13:40 | Phase 7 7-10 — `SlideState` 분리(`_start_slide`→`enter`, `_slide_tick`→`physics_process`, `_move` 의 `kind=="slide"` 관성 특례 삭제). `_free_input` 이 `transition_to(&"Slide")`, Locomotion/Airborne 은 입력 직후 `current_name` 변화를 보고 그 프레임을 SlideState 에 넘긴다. `player.gd` 398→376줄 | godot@605d046 · [#20](https://github.com/align-seongjun/motion-lab-godot/issues/20) |
| 2026-09-04 13:53 | Phase 7 7-11 — `InteractionState` 파라미터화 분리(sit/drive/push/chop/rail). `INTERACTIONS` config 로 진입 클립·프롬프트, `_sticky_input` 5-arm 은 `ctx.anim.kind` 기준 그대로 흡수. `ZoneInteractor` 는 자리 스냅·carried 만, `_sticky_input`·죽은 sticky 디스패치 삭제. `player.gd` 376→345줄 | godot@b139cf1 · [#21](https://github.com/align-seongjun/motion-lab-godot/issues/21) |
| 2026-09-04 10:25 | `progress.md` 경량 형식 전환 — 현재 상태 3줄, 변경 로그 분단위+참조열, 비고 링크화. 전역 `documentation-strategy.md`·`wiki-scaffold.sh` 동반 개정 | ~/agent-rules |
| 2026-09-04 14:42 | 세션 진입/종료 프로토콜 확립 — `CLAUDE.md` §0 "반복 작업 진입 프로토콜"(progress 현재 상태 블록에서 fan-out) + 워크플로우 5항(task 완료 시 progress 커밋·완료 보고 게이팅·중단 시 재개 지점). `Home.md` 읽기 순서 "온보딩 전용" 라벨. 전역 `RULES.md` 2·6장 + `documentation-strategy.md` "다음" 재개 지점 스펙 동반 개정 | wiki@8b2c324 · ~/agent-rules@47b61be |
| 2026-09-04 14:51 | Phase 7 7-12 — `ComboState` 분리(검 A/B/C·맨손 Jab/Cross/Hook 순환). `Combat.primary` 첫 타 → `transition_to(&"Combo", {stance, step})`, 재입력 승격은 `_free_input`→`primary` 재진입. 종료는 `ActionAnim` 자멸(`kind != "attack"`)→`&"Locomotion"`. `_sword_combo` 삭제, `_strike`→공개 `strike`. `combat.gd` 181→165줄 | godot@0ba4ec0 · [#22](https://github.com/align-seongjun/motion-lab-godot/issues/22) |
| 2026-09-04 15:01 | Phase 7 7-13 — `reset_state()` 로 test 4줄 리셋 블록 통합, `_carried` 프로퍼티·`_hanging` 세터 삭제(작성자가 그 리셋뿐). `EMOTE_KEYS` 처리 `_free_input`→`LocomotionState._emote_input`(지상 이동모드 전용). `test_playground` 리셋 3곳 → `player.reset_state()`. run.sh green·golden diff 0·`player.gd` 342줄 | godot@21dcadf · [#23](https://github.com/align-seongjun/motion-lab-godot/issues/23) |
| 2026-09-04 15:05 | Phase 7 구현 task(7-2~7-13) 마감 — 브랜치 push, PR #28 생성(`Closes #12~#23`). 7-14 위키 마감은 머지 후 | [PR#28](https://github.com/align-seongjun/motion-lab-godot/pull/28) |
| 2026-09-04 15:10 | Phase 7 7-14 — PR #28 머지 후 위키 마감. `arch-character-state-machine`/`arch-animation-tree` 구현 대조 정정, `motion-lab-architecture.md` 캐릭터 상태 관리 절 재작성 + ADR-008 행, glossary 7항(`PlayerStateMachine`/`PlayerState`/`ActionAnim`/`LedgeSensor`/`ZoneInteractor`/`Combat`/`ComboState`), `setup` `scenes/player/` 레이아웃. 대응 `[x]` | godot@798f61b · [#24](https://github.com/align-seongjun/motion-lab-godot/issues/24) |
| 2026-09-04 15:15 | Phase 7 육안 확인 — 재설계 세트장에서 이동 전이·전투·구역 상호작용 조작감이 리팩터 전과 동일. 확인 `[x]`, 마일스톤 #3 종료 | — |
| 2026-09-04 16:00 | Phase 8 8-1 — [ADR-009](motion-lab-adr-009-training-ground-scene-split) + [계획 문서](motion-lab-plan-phase-8) 작성, `adr-index`(006 개정 주석)·`plan-index`·`_Sidebar` 갱신. 마일스톤 #4 + 이슈 #29~#39 생성 | wiki@ad63985 |
| 2026-09-04 16:09 | Phase 8 8-2 — `StageKit` 추출(`stage.gd` 조립 헬퍼 → static 유틸, playground/훈련장 공유). `wrap`→`attach`(GDScript 내장 함수 충돌). `run.sh` green | [#29](https://github.com/align-seongjun/motion-lab-godot/issues/29) · godot@2210df7 |
| 2026-09-04 16:30 | Phase 8 8-3 — `ZoneManifest` `district`→`ground` 키 + `GROUNDS` 레지스트리(훈련장 5종 scene/size/spawn) + `zones_for`/`ground_ids`. 17존을 5 패밀리로 파티션(Village→props 7/poses 4). `stage.gd`·`test_stage` 정합. `run.sh` green | [#30](https://github.com/align-seongjun/motion-lab-godot/issues/30) · godot@0f6d0b9 |
| 2026-09-04 16:45 | Phase 8 8-4 — 상속 씬 베이스 `training_ground.tscn`(공통 인프라) + `ground.gd`(`ground_id` export → `GROUNDS` 조회 → 그라운드 평면 + 지형 빌더 디스패치 stub). `test_training_grounds.gd` 스모크(5 훈련장 부팅·평면·Player·HUD·스폰 바닥). `run.sh` 회귀 없음 | [#31](https://github.com/align-seongjun/motion-lab-godot/issues/31) · godot@9b9a99c |
| 2026-09-04 17:00 | Phase 8 8-5 — `locomotion` 훈련장(40×24): 질주 레인·거리 마커·완경사·0.3/0.6/0.9 계단·커브 가이드·밀기 트랙+`pushable`·슬라이드 램프·수영 웅덩이. `water`/`push` 존 로컬 배치. `locomotion.tscn` 상속 씬. `run.sh` green | [#32](https://github.com/align-seongjun/motion-lab-godot/issues/32) · godot@b3bc950 |
| 2026-09-04 17:15 | Phase 8 8-6 — `traversal` 훈련장(24×52): 스폰(+Z)→-Z 0.6→1.2→2.2→얇은 벽→낙하대→점프대+착지대. `trampoline` 존. `ZoneManifest.GROUND_ANCHORS`(훈련장 로컬 훅 좌표, playground `ANCHORS`와 별개) 도입. `run.sh` green | [#33](https://github.com/align-seongjun/motion-lab-godot/issues/33) · godot@49c49f6 |
| 2026-09-04 17:30 | Phase 8 8-7 — `combat` 훈련장(34×30): 경계 기둥 링·무기 거치대·더미 3(정면·좌·우)·사격 레인·마법진. `dojo`/`range`/`spellcircle` 존, 더미 `play_hit`. `run.sh` green | [#34](https://github.com/align-seongjun/motion-lab-godot/issues/34) · godot@22d2bbb |
| 2026-09-04 17:45 | Phase 8 8-8 — `props` 훈련장(34×30): 레버·밭·나무·보물상자·작업장·카트(`cart`)·던지기. `lever`/`farm`/`tree`/`chest`/`workshop`/`drive`/`throw` 7존. `run.sh` green | [#35](https://github.com/align-seongjun/motion-lab-godot/issues/35) · godot@a4ef494 |
| 2026-09-04 18:00 | Phase 8 8-9 — `poses` 훈련장(30×24): 벤치·난간·무덤가·무대(존 4) + 감정표현 보드·웅크리기 패드(낮은 천장). 5개 훈련장 지형 빌더 전부 완료. `run.sh` green | [#36](https://github.com/align-seongjun/motion-lab-godot/issues/36) · godot@451a0a6 |
| 2026-09-04 18:20 | Phase 8 8-10 — 런타임 허브: `hub.tscn`(GROUNDS 순회 포털 5) + `ground.gd._terrain_hub`(포털 진입 → `change_scene_to_file`). `hud.gd` `ground_hub`(F2) 복귀 + HELP/스탠스 라벨. `project.godot` `main_scene`→`hub.tscn`, `ground_hub` 액션. `run.sh` green | [#37](https://github.com/align-seongjun/motion-lab-godot/issues/37) · godot@3a34c8c |
| 2026-09-04 18:35 | Phase 8 8-11 — `test_training_grounds.gd` 파티션을 `∪ == ZoneManifest.ids() 전체 17`로 조임. `run.sh` `TESTS`에 등록(6 스크립트). green | [#38](https://github.com/align-seongjun/motion-lab-godot/issues/38) · godot@ced2e0f |
| 2026-09-04 18:40 | Phase 8 구현 마감 — 브랜치 push, [PR #40](https://github.com/align-seongjun/motion-lab-godot/pull/40)(`Closes #29~#38`). 육안 중 `ground_hub` 키코드 오류 발견(4194331은 F2 아님) → `H`로 재바인딩 | godot@fe3a934 |
| 2026-09-04 17:21 | Phase 8 마감 — PR #40 머지(`godot@c2be5bf`), 8-12 위키 마감: `arch-training-grounds` 신설 + `arch-zone-system`/`arch-test-harness`/`req-interaction-zones`/glossary/통합 스냅샷/setup/plan 갱신, ADR-006 상태 문구. 대응 `[x]` | wiki 갱신 |
| 2026-09-04 17:48 | 동작 다듬기 마일스톤 인지 — 훈련장 육안 중 발견한 버그 8건(벽 오르기 감지·슬라이드 종료 팝·계단 스텝업 없음·코요테 점프 창 없음·이동 착지 미끄러짐·물 위 낙하 모션·상자 밀기 용접+제자리 발놀림). [마일스톤 #5](https://github.com/align-seongjun/motion-lab-godot/milestone/5) + 이슈 #41~#47(7건, #46=상자 2증상) 생성, 보드 #4 추가 | [#41](https://github.com/align-seongjun/motion-lab-godot/issues/41)~[#47](https://github.com/align-seongjun/motion-lab-godot/issues/47) |
| 2026-09-04 18:05 | 동작 다듬기 #41 — 코요테 창에서 점프 입력 수용. `_try_leave_ground` 점프 분기를 `on_floor` 단독 → `on_floor \|\| (not on_floor and _air_time <= COYOTE_TIME)`. `COYOTE_TIME` 0.15→0.2. `test_playground` 5b 코요테 점프 회귀 추가. run.sh green | godot@830faf1 · [#41](https://github.com/align-seongjun/motion-lab-godot/issues/41) |
| 2026-09-04 18:20 | 동작 다듬기 #42 — 물에서 airborne/낙하 차단, 수면 부력으로 대체. `LocomotionState._swim_buoyancy`(원점→`water_surface_y - SWIM_SUBMERGE`), `_try_leave_ground` 물 가드(점프=헤엄쳐 오르기), `AirborneState` 입수 시 `&"Locomotion"` 복귀. `ZoneInteractor` 가 수면 Y 기록. `test_playground` 7b 깊은 물 회귀. run.sh green | godot@a1e4828 · [#42](https://github.com/align-seongjun/motion-lab-godot/issues/42) |
| 2026-09-04 18:35 | 동작 다듬기 #43 — 계단 스텝업. `player.gd::_try_step_up`(move_and_slide 뒤, 지면+정면 벽이 낮은 턱이면 몸을 올려붙이고 수평 속도 유지). `STEP_MAX_HEIGHT` 0.65(파쿠르 "0.6 걸어오름"까지), 0.9+ 는 점프-오르기. `LocomotionState` 가 호출. `test_playground` 8a 0.3/0.6/0.9 계단 회귀. run.sh green | godot@3536d56 · [#43](https://github.com/align-seongjun/motion-lab-godot/issues/43) |
| 2026-09-04 18:48 | 동작 다듬기 #44 — 이동 중 착지 시 착지 클립 생략. `AirborneState` 착지 분기가 `moving` 이면 `ctx.anim.stop()`(낙하 OneShot 페이드아웃→로코모션), 제자리면 `Jump_Land`/`NinjaJump_Land` 그대로. `test_playground` 5(제자리 착지 클립 재생)·5c(이동 착지 안 얹힘) 회귀. run.sh green | godot@f81526c · [#44](https://github.com/align-seongjun/motion-lab-godot/issues/44) |
| 2026-09-04 19:00 | 동작 다듬기 #45 — `LedgeSensor` 가슴 탐지를 단발 → `_fan_ray`(정면 ±0.22·±0.42 rad 부채꼴, 첫 히트). `CLIMB_REACH` 0.9→1.0. `test_playground` 8b 비스듬한 각도 1.2m 턱 오름 회귀. run.sh green | godot@14cef8f · [#45](https://github.com/align-seongjun/motion-lab-godot/issues/45) |
| 2026-09-04 19:15 | 동작 다듬기 #46 — 상자 밀기 재작성. `drag_carried` 를 pushable=밀기 모델(`_push_box`: 프레임마다 캐릭터→상자 축 재계산, 접촉 거리 안으로 다가올 때만 앞으로 밀어냄, 회전 비추종)·그 외=용접으로 분리. `AnimSet` 에 `ActionSpeed`(TimeScale) 노드 추가 → `InteractionState` 가 미는 중 수평 속도 0이면 scale 0(발 멈춤). `test_playground` 6b 회귀 8건. run.sh green | godot@84d54ce · [#46](https://github.com/align-seongjun/motion-lab-godot/issues/46) |
| 2026-09-04 19:28 | 동작 다듬기 #47 — 슬라이드 종료 팝 완화. `Slide_Exit`(비루프 OneShot이 클립 끝에서 페이드 없이 스냅)를 정착 자세 `Idle_A`(kind `slide_settle`, hold)로 크로스페이드 체인. `LocomotionState` 가 이동 시작하면 정착 자세 해제. `test_playground` 9 회귀. run.sh green | godot@6917a18 · [#47](https://github.com/align-seongjun/motion-lab-godot/issues/47) |
| 2026-09-04 19:30 | 동작 다듬기 위키 arch 갱신 — `arch-animation-tree` 에 `ActionSpeed`(TimeScale) 노드(ADR-001 이후 트리 첫 구조 변경, #46), `arch-character-state-machine` 상태 표에 스텝업/수영 부력/코요테 점프/이동 착지/부채꼴 레이/밀기 모델 반영 | wiki |
| 2026-09-04 19:33 | 동작 다듬기 마일스톤 #5 PR — 브랜치 push, [PR #48](https://github.com/align-seongjun/motion-lab-godot/pull/48)(`Closes #41~#47`). 사용자 머지 대기 | [PR#48](https://github.com/align-seongjun/motion-lab-godot/pull/48) |
| 2026-09-08 15:05 | 동작 다듬기 #5 마감 — PR #48 머지(`godot@4dd56e0`), 이슈 #41~#47 종료, 마일스톤 closed, 로컬 `main` 동기화 | [PR#48](https://github.com/align-seongjun/motion-lab-godot/pull/48) |
| 2026-09-08 15:05 | Phase 9 계획 확정 — 플레이어 컨트롤러 opt-in 능력 모듈화 + `motion_lab` 애드온 추출(strangler, Stage A–G). 구현은 A1부터 | ~/.claude/plans/lively-drifting-sparkle.md |
| 2026-09-08 15:20 | Phase 9 A1 — ADR-010 신설(ADR-008 대체), ADR-007/008 헤더 개정, `plan/phase-9` + plan-index/plan/_Sidebar 갱신 | [ADR-010](adr/motion-lab-adr-010-opt-in-capability-modules.md) · wiki@6de3a0a |
| 2026-09-08 15:35 | Phase 9 Stage A 부트스트랩 — [마일스톤 #6](https://github.com/align-seongjun/motion-lab-godot/milestone/6) + 이슈 #49~#61(A1~A13) 생성, 보드 #4 추가, #49(A1) 종료 | — |
| 2026-09-08 16:10 | Phase 9 A2 — 공유 코어 5파일(+`.uid`) `git mv` → `addons/motion_lab/core/`, `player.tscn` ext_resource 1곳 수정. `ClipProbe.controller_src()` 루트 목록화(A5 선반영 — 파일 이동이 커버리지 게이트를 깸). `run.sh` green, golden diff 0 | `godot@01010ad` · refs [#50](https://github.com/align-seongjun/motion-lab-godot/issues/50) |
| 2026-09-08 16:15 | Phase 9 A3 — `PlayerStateMachine.start()`에 `_states.has()` 가드 추가(`transition_to()`와 동일). behavior-neutral. `run.sh` green, golden diff 0 | `godot@46c749f` · refs [#51](https://github.com/align-seongjun/motion-lab-godot/issues/51) |
| 2026-09-08 16:20 | Phase 9 A4 — 중립 공유 레이어 5파일 `addons/motion_lab/core/` 신규: `player_module.gd`(PlayerModule 라이프사이클 베이스), `player_blackboard.gd`(전 필드+기본값, writer 1개 규칙 표), `player_config.gd`(COYOTE_TIME/JUMP_LOCKOUT/WATER_GRAVITY), `player_input_router.gd`, `leave_ground_router.gd`(PASS/YIELD/FINISH). 참조 없음·클린 컴파일. `run.sh` green, golden diff 0 | `godot@bf77ce3` · refs [#52](https://github.com/align-seongjun/motion-lab-godot/issues/52) |
| 2026-09-08 15:54 | Phase 9 A5 — 코드 잔여 0 확인. `ClipProbe.controller_src()`는 A2(`godot@01010ad`)에서 이미 `SRC_ROOTS` 목록화·재귀 유지, 게이트 테스트 2종(`test_clip_probe_smoke`/`test_clip_inspector`)도 `run.sh`에 배선돼 있음. 보드 #53만 In Progress로 전환 | refs [#53](https://github.com/align-seongjun/motion-lab-godot/issues/53) |
| 2026-09-08 15:59 | Phase 9 A6 — `addons/motion_lab/core/player_host.gd` 신규(~200줄). 모놀리식 `player.gd`의 호스트 슬라이스(노드 refs·코어 컴포넌트 조립·이동 프리미티브·계단 스텝업) 복제, 캐릭터 상태만 사설 필드→중립 레이어. `$Modules` bind/setup 루프, `_move`↔`bb.move_walk/run`, `_derive_speeds()`. 참조 씬 없음·클린 컴파일. `run.sh` green, golden diff 0 | `godot@00011f2` · refs [#54](https://github.com/align-seongjun/motion-lab-godot/issues/54) |
| 2026-09-08 16:35 | Phase 9 A7 — `addons/motion_lab/modules/locomotion_module.gd`(`class_name LocomotionModule`, `setup()`이 basic `LocomotionState`를 `&"Locomotion"`으로 등록 + `bb.air_time` 시드; `air_time` writer) + `addons/motion_lab/states/locomotion_state.gd`(`class_name` 없음, 모놀리식 `LocomotionState`의 지상 경로만 포팅 — `ctx.input.gather()`/`ctx.leave_ground.run()` seam 호출은 하되 등록 핸들러 0개; 물·턱·구역·슬라이드 정착·감정표현은 후속 Stage). 참조 씬 없음·클린 컴파일. `run.sh` green, golden diff 0 | `godot@2cb9c92` · refs [#55](https://github.com/align-seongjun/motion-lab-godot/issues/55) |
| 2026-09-08 16:25 | Phase 9 A9 — glb 3개(`mannequin`/`quaternius`/`m2m`) + `LICENSE-mesh2motion`/`LICENSE-quaternius` → `addons/motion_lab/assets/` 벤더 사본. `.import`은 res:// 미러에서 `source_file` 재지정·`uid` 줄 제거 후 `--import`이 uid·artifact 경로 재생성(importer 타입 유지). `tests/test_motion_lab_assets.gd` 바이트 동일성 5쌍, `run.sh` 첫 항목 등록. golden diff 0 | godot@507e418 · [#57](https://github.com/align-seongjun/motion-lab-godot/issues/57) |
| 2026-09-08 17:05 | Phase 9 A8 — `addons/motion_lab/scenes/player_basic.tscn` 신설: `Player`(`player_host.gd`) + `player.tscn`과 동일 이름·계층 자식 노드(`CollisionShape3D`/`Mannequin`/`AnimationPlayer`/`AnimationTree`/`CamPivot`·`SpringArm3D`·`Camera3D`/`ZoneSensor`·`CollisionShape3D`) + `Modules/LocomotionModule`. glb `ext_resource`는 아직 없는 `res://addons/motion_lab/assets/`(A9 벤더링 대상) — 이 씬 로드하는 테스트가 없어 `--import` 게이트 green. `run.sh` green, golden diff 0 | `godot@1aa3d57` · refs [#56](https://github.com/align-seongjun/motion-lab-godot/issues/56) |
| 2026-09-08 16:44 | Phase 9 A10 — `tests/test_basic_player.gd` 신규: 코드로 세운 트리(두꺼운 바닥 + 0.3m 턱 하나)에 `addons/motion_lab/scenes/player_basic.tscn` 얹어 basic tier 스모크. 단언 — 인스턴스화·`move_forward`→포즈 변화+전진·`Loco_unarmed/blend_position` 상승·`Stance current_state==unarmed` / jump 탭→`_action==""`+`not _airborne`(JumpModule 부재) / stance_* 탭→`_applied_stance` 계속 unarmed(StanceModule 부재) / 0.3m 턱 점프 없이 걸어오름(#43)→y 상승+`is_on_floor()`. 헤더에 85클립 커버리지 미단언 명시. `run.sh` 등록(test_training_grounds 뒤), green, golden diff 0 | `godot@cc828b1` · refs [#58](https://github.com/align-seongjun/motion-lab-godot/issues/58) |
| 2026-09-08 18:04 | Phase 9 A13 — 위키 Stage A 마감: `arch-character-state-machine`에 "opt-in 모듈 레이어 (ADR-010)" 절(모듈 트리·라이프사이클·`class_name` 결합 차단·basic tier·strangler 공존) + 본문 유효범위 주석, `arch-animation-tree` ADR-010 무영향 단락, glossary 8행(opt-in 능력 모듈/`PlayerModule`/`PlayerBlackboard`/`PlayerConfig`/basic tier/step-up vs ledge + `PlayerStateMachine`·`PlayerState`·`ActionAnim` A2 이동 경로 정정), `guide-asset-lifecycle` 애드온 glb 벤더 사본 재동기화 주석, `setup` 플레이어 코드 레이아웃을 모놀리식/애드온 2블록으로 재작성 + 게이트 "테스트 9종", `progress.md` Phase 9 행 추가 + 현재 상태 블록 압축 | wiki (별도 커밋) · refs [#61](https://github.com/align-seongjun/motion-lab-godot/issues/61) |
| 2026-09-08 17:57 | Phase 9 A12 — `addons/motion_lab/`를 활성 EditorPlugin으로 패키징: `plugin.cfg`(name/description/author/version + `script="motion_lab.gd"`) + `motion_lab.gd`(`@tool EditorPlugin`, `_enter_tree`/`_exit_tree` 빈 스텁 — 애드온이 순수 런타임 노드/씬이라 에디터 확장 없음) + `README.md`(활성화법 + basic/full 씬 표 + 모듈 추가·제거·자식 순서=우선순위·ParkourModule<JumpModule + 3 glb → Quaternius/Mesh2Motion CC0 체인 provenance 표). `project.godot`에 `[editor_plugins] enabled=PackedStringArray("res://addons/motion_lab/plugin.cfg")`. `run.sh` green, golden diff 0 | `godot@96faa74` · refs [#60](https://github.com/align-seongjun/motion-lab-godot/issues/60) |
| 2026-09-08 16:53 | Phase 9 A11 — `tests/test_module_isolation.gd` 신규: `addons/motion_lab/{states,modules}/*.gd` 정적 격리 검사. 주석·문자열 리터럴·지역 `const`/`var` 선언을 제거한 뒤 토큰이 프로젝트 global class(`ProjectSettings.get_global_class_list()`)면서 자기 `class_name`도 허용목록도 아니면 형제 참조로 FAIL. 허용 = core/ 중립 10개(plan A11의 8개 + `LeaveGroundRouter`/`PlayerInputRouter` — `LocomotionState`가 이미 `LeaveGroundRouter.FINISH` 참조, 둘 다 host가 항상 세우는 seam). 지역 const 제외는 모놀리식 잔존 `class_name LocomotionState`와 애드온 지역 preload const의 동명 충돌 오탐 방지. 음성 테스트로 검출 동작 확인. `run.sh` 등록(test_basic_player 뒤), green, golden diff 0 | `godot@b89ca7b` · refs [#59](https://github.com/align-seongjun/motion-lab-godot/issues/59) |
| 2026-09-08 18:40 | Phase 9 Stage A 머지 마감 — PR #62 머지(`godot main@5a3bca6`), local main 동기화, `feat/phase-9-stage-a` 삭제, 마일스톤 #6 닫힘 | [PR #62](https://github.com/align-seongjun/motion-lab-godot/pull/62) |
| 2026-09-08 18:40 | Phase 9 Stage L L1 — ADR-011 신설(ADR-010 롤아웃 전략 대체: strangler B–G·`player_full`·G6·G8 폐기, 모놀리식+Phase 6/8 검증 레이어 `_legacy/` 아카이브, basic 전용 `training_basic.tscn` 검증). `adr-index`(006/007/009 Dormant, 010 주석, 011 행), `plan/phase-9` 방향 전환 절 + Stage L 작업 항목·완료 기준 | [ADR-011](adr/motion-lab-adr-011-basic-tier-ship-legacy-archive.md) |
| 2026-09-08 19:10 | Phase 9 Stage L L2~L8 — `scenes/_legacy/` 아카이브(모놀리식 + Phase 6/8 검증 레이어 + 테스트 6종 + golden), `_legacy/README`, `run.sh` 4종 축소, `training_basic.tscn` + `test_training_basic.gd` 신설, 애드온 주석 갱신, 위키 마감(arch·setup·glossary·스냅샷·인덱스). `run.sh` green(실패 0/경고 0) | godot `feat/phase-9-basic-scene@5628ab2` · [#63](https://github.com/align-seongjun/motion-lab-godot/issues/63)~[#69](https://github.com/align-seongjun/motion-lab-godot/issues/69) |
| 2026-09-08 19:24 | Phase 9 Stage L 머지 마감 — PR #71 머지(`godot main@4bdfd1e`), local main 동기화, `feat/phase-9-basic-scene` 삭제, 마일스톤 #7 닫힘. Phase 9 대응 `[x]` | [PR #71](https://github.com/align-seongjun/motion-lab-godot/pull/71) |
| 2026-09-08 19:35 | #72 — 계단 step-up y 팝 제거. 콜리전 순간이동 유지, 올린 y 를 `_step_visual`에 담아 `_settle_step_visual`이 `exp` 감쇠로 메시+카메라 피벗 로컬 y 를 따라 올림(`STEP_VISUAL_CATCHUP=12`). 카메라 피벗을 내려도 `SpringArm3D`가 안 물게 CameraRig 가 플레이어를 arm 제외. 물리 램프 시도들은 `move_and_slide` 스냅과 충돌해 폐기 | godot `fix/step-up-visual-smoothing@70f0fe3` · [PR #73](https://github.com/align-seongjun/motion-lab-godot/pull/73) |
| 2026-09-08 20:20 | ADR-012 — basic tier = "휠체어 모델". step-up 순간이동이 시각 팝(#72)의 근원이라 스무딩(PR #73) 대신 basic에서 제거. 평지+경사만, 수직 이동은 전부 모듈. `adr-index`·`arch-character-state-machine`·`architecture.md`·`setup`·`glossary`·`plan/phase-9` 반영 | [ADR-012](adr/motion-lab-adr-012-basic-tier-wheelchair-no-step-up.md) |
| 2026-09-08 20:35 | #72 — basic tier에서 step-up 제거(ADR-012 "휠체어 모델"). `player_host` `_try_step_up`/`_probe`/`STEP_*` 삭제, `locomotion_state` 호출 제거, 테스트 2종 재구성(계단·벽 막힘 + 경사 오름), `training_basic.tscn` 경사 -Z 오르막 재배치. PR #73(시각 스무딩) close + 브랜치 삭제. 수직 이동 재도입 #75로 분리 | godot `chore/basic-no-step-up@0a56e9e` · [PR #74](https://github.com/align-seongjun/motion-lab-godot/pull/74) |
| 2026-09-08 20:35 | #72 — basic tier에서 step-up 제거(ADR-012 "휠체어 모델"). PR #74 머지(`godot main@a6fc27d`), #72 종료. 수직 이동 재도입 #75로 분리 | [PR #74](https://github.com/align-seongjun/motion-lab-godot/pull/74) |
| 2026-09-08 20:53 | #76 — 애드온 중립 레이어를 basic 실사용분까지 축소(ADR-012 #76). `PlayerConfig`·`PlayerInputRouter`·`LeaveGroundRouter`·`ActionAnim` 삭제, `anim_set.build()`→`Loco_unarmed`만, STANCES 11개·blackboard 필드 12개·`_ctx` camera/sensor 제거. `run.sh` green(4종), -621/+119 | godot `refactor/trim-addon-to-basic@6d7146e` · [#76](https://github.com/align-seongjun/motion-lab-godot/issues/76) |
| 2026-09-08 21:03 | #76 머지 마감 — PR #77 머지(`godot main@39cd69f`), local main 동기화, 브랜치 삭제, 마일스톤 #8 닫힘(basic tier 정리 완료) | [PR #77](https://github.com/align-seongjun/motion-lab-godot/pull/77) |
| 2026-09-08 22:15 | #80 — 이동 gait 3단화(`walk 1.6 / jog 3.5 / run 6.0`, 고정 속도) + walk/sprint HOLD/TOGGLE 입력 모드 + `walk` 액션(Ctrl) + `blend_position` 시각 lerp + `training_basic.tscn` 색 구분. 가속은 후속 enhanced movement로 보류. ADR-012 "이동 gait 3단화" 노트. 게이트 green + 육안 패스 완료. [PR #81](https://github.com/align-seongjun/motion-lab-godot/pull/81) 열림(`feat/locomotion-gaits-accel @4d9d23f`) | [#80](https://github.com/align-seongjun/motion-lab-godot/issues/80) · [ADR-012](adr/motion-lab-adr-012-basic-tier-wheelchair-no-step-up.md) |
| 2026-09-08 22:25 | #81 머지 마감(`godot main@cf15735`) + basic tier 코드 리뷰 → 마일스톤 #9 "모듈 추가 전 선작업" 이슈 4건([#82](https://github.com/align-seongjun/motion-lab-godot/issues/82)~[#85](https://github.com/align-seongjun/motion-lab-godot/issues/85)) 생성 | — |
| 2026-09-08 22:25 | #82 — 죽은 에셋 사본 `res://assets/**` git rm(5.8MB 중복 제거) + `test_motion_lab_assets.gd` 제거. blender 빌드 3종 출력을 `addons/motion_lab/assets/` 로 직접 전환 — 모션 추가 시 수동 cp 단계 소멸 | `godot 8d4d72a` · `blender 4ab4ef5` |
| 2026-09-08 22:34 | #83 — gait 속력 중복(`points` vs `walk/jog/run`) 단일화 + `gait_speed()` 접근자, `MAX_CHAIN` 초과 `push_error`, `plugin.cfg` step-up 문구·README ClipProbe 드리프트 정리 | `godot 5424b94` |
| 2026-09-08 22:40 | #84 — `_derive_speeds` + `bb.move_walk/jog/run` 제거, `LocomotionState` 가 `AnimSet.gait_speed()` 직접 읽음. basic blackboard 필드가 `applied_stance` 하나로 | `godot 138f594` |
| 2026-09-08 22:58 | #85 — FSM 전이 시맨틱 확정([ADR-014](adr/motion-lab-adr-014-one-transition-per-frame.md)): 전이 프레임엔 `enter()` 까지만, `MAX_CHAIN` 체인 제거. 전이 프레임 `move_and_slide` 2회 잠복 버그 해소 + `test_state_machine.gd` 신설 | `godot 62a2fc2` |
| 2026-09-08 23:04 | 마일스톤 #9 PR 2건 생성 — godot [#86](https://github.com/align-seongjun/motion-lab-godot/pull/86)(`Closes #82~#85`) · blender [#4](https://github.com/align-seongjun/motion-lab-blender/pull/4) | — |
| 2026-09-08 23:12 | 마일스톤 #9 마감 — PR #86·blender #4 머지, 이슈 4건 종료, 로컬 동기화 + 브랜치 삭제, 마일스톤 닫힘. 머지된 main 에서 게이트 재확인 green | `godot c6f8b12` · `blender 0395302` |
| 2026-09-08 23:20 | [PR #87](https://github.com/align-seongjun/motion-lab-godot/pull/87) 머지 — #82 에서 빠진 고아 `.uid` 1개 제거. 세 레포 전부 동기화·미커밋 0 | `godot 683d2f6` |
| 2026-09-08 22:52 | 이전 검증 레이어 잔여 이슈 4건 `not planned` 종료(#7~#9 루프 이음매 · #26 stage.gd 육안) + 마일스톤 1·2 닫음 — ADR-013 으로 전제 도구·대상 씬이 트리에 없어 착수 불가. 열린 이슈는 #75 하나 | [#7](https://github.com/align-seongjun/motion-lab-godot/issues/7)~[#9](https://github.com/align-seongjun/motion-lab-godot/issues/9) · [#26](https://github.com/align-seongjun/motion-lab-godot/issues/26) |
| 2026-09-08 23:05 | Phase 9 육안 패스 — `training_basic.tscn` 이동·비탈길 오름 정상, 계단·높은 턱 막힘(ADR-012 의도대로). 확인 `[x]`, Phase 9 마감 | [ADR-012](adr/motion-lab-adr-012-basic-tier-wheelchair-no-step-up.md) |
| 2026-09-09 11:55 | Phase 10 로드맵 수립(능력 11종 복잡도·난이도 + seam 부채 표) + M1 마일스톤·이슈 6건 생성(#75 편입 + #88~#92), 보드 추가 | [계획](plan/phase-10/motion-lab-plan-phase-10.md) · [마일스톤 10](https://github.com/align-seongjun/motion-lab-godot/milestone/10) |
| 2026-09-09 12:28 | 마일스톤 11(애드온 재사용 준비) 신설 + #93 InputMap 액션 계약 구현·검증·커밋 — 반입 시나리오 실측 중 EditorPlugin 초기화 타이밍 버그(기존 바인딩 덮어쓰기)를 잡아 수정 | [#93](https://github.com/align-seongjun/motion-lab-godot/issues/93) `godot d2e31ad` |
| 2026-09-09 12:43 | #94 CameraRig 마우스 캡처 opt-out — `capture_mouse` 스위치(기본 true=기존 동작) + `set_mouse_captured()`, `_ready`·Esc·클릭 재캡처를 전부 게이트. `test_camera_rig.gd` + windowed로 mode 왕복 확인. run.sh green | [#94](https://github.com/align-seongjun/motion-lab-godot/issues/94) `godot 03aea13` |
| 2026-09-09 12:49 | #95 player_basic.tscn 에서 미사용 `libraries/m2m` + ext_resource 제거(basic 은 quaternius 4클립만). m2m.glb 파일·provenance 표는 존치. run.sh green, 육안은 후속 | [#95](https://github.com/align-seongjun/motion-lab-godot/issues/95) `godot 592b8fb` |
| 2026-09-09 13:00 | #96 반입 검증 자동화(`verify_addon_import.sh` + `verify_addon_walk.gd` — 임시 빈 프로젝트에 애드온만 복사→--import 자동 액션 등록 확인→헤드리스 걷기, 16 check green) + README "설치" 절(InputMap 6액션·마우스 캡처 토글)·subtree 승격 조건. 반입 육안 + PR 은 후속 | [#96](https://github.com/align-seongjun/motion-lab-godot/issues/96) `godot a8e9c61` |
| 2026-09-09 13:20 | 마일스톤 11 PR #97 열림 — #93~#96 `Closes`, 브랜치 origin push. 반입 육안(빈 프로젝트 걷기+마우스룩+capture_mouse opt-out) 확인 완료. 4이슈 자동 In Review | [PR #97](https://github.com/align-seongjun/motion-lab-godot/pull/97) |
| 2026-09-09 13:23 | 마일스톤 11 완료 — PR #97 머지(`bfeaa7e`), #93~#96 종료, 로컬 동기화 + 브랜치 로컬 삭제, 마일스톤 11 닫힘 | [PR #97](https://github.com/align-seongjun/motion-lab-godot/pull/97) `godot bfeaa7e` |
| 2026-09-09 15:51 | Phase 11 인지 — 1인칭/3인칭 양용 설계 확정. 조사로 격차 축소 확인(카메라 상대 이동·스트레이프 물리는 이미 있고 `_face()` 한 줄이 turn-to-move) + strafe/후진 클립이 벤더 m2m 풀에 존재. ADR-015 + 계획 문서 + 인덱스 3곳 | [ADR-015](adr/motion-lab-adr-015-dual-pov-facing-policy.md) · [계획](plan/phase-11/motion-lab-plan-phase-11.md) |
