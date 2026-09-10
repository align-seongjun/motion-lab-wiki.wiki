# ADR 인덱스

아키텍처 결정 기록입니다. 각 ADR은 불변이며, 결정을 번복할 경우 새 ADR을 작성합니다.

| # | 제목 | 상태 | 일자 |
|---|------|------|------|
| 001 | [단발/유지 동작을 상태 노드 나열 대신 단일 OneShot으로 처리](motion-lab-adr-001-single-oneshot-action-node) | Accepted (스크립트 상태 관리는 [ADR-008](motion-lab-adr-008-player-state-machine)로 개정 — 트리는 유지) | 2026-09-02 |
| 002 | [커스텀 동작도 Blender에서 저작한다 (Godot `.tres` 직접 저작 폐지)](motion-lab-adr-002-blender-authored-custom-motions) | Superseded by [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) | 2026-09-03 |
| 003 | [애니메이션·리그 소스를 mesh2motion CC0 라이브러리로 일원화 (UAL1/UAL2/custom + `mannequin_f` 리그 폐지)](motion-lab-adr-003-mesh2motion-animation-source) | Accepted (라이브러리 패키징은 [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)로 개정) | 2026-09-03 |
| 004 | [애니메이션 라이브러리를 출처별 2개로 분리 (단일 `m2m.glb` 병합 폐기)](motion-lab-adr-004-provenance-split-animation-libraries) | Accepted (`quaternius` 빌드 소스·동결은 [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)로 개정) | 2026-09-03 |
| 005 | [애니메이션 클립을 `animations/<출처>/` 클립별 `.blend`로 관리](motion-lab-adr-005-quaternius-per-clip-blend-files) | Accepted | 2026-09-03 |
| 006 | [구역 배치를 데이터 주도 `ZoneManifest`로 추출](motion-lab-adr-006-data-driven-zone-manifest) | Dormant — 산출물이 git 이력(`godot 39cd69f`)에 보존([ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)→[ADR-013](motion-lab-adr-013-retire-legacy-archive)). 데이터 주도 테이블 원칙은 유효, 능력 포팅 시 재활성화 | 2026-09-03 |
| 007 | [전용 클립 인스펙터 씬 + 공유 `ClipProbe`](motion-lab-adr-007-clip-inspector-and-clipprobe) | Dormant — 클립 툴이 git 이력(`godot 39cd69f`)에 보존([ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)→[ADR-013](motion-lab-adr-013-retire-legacy-archive)). `ClipProbe` 스캔 루트에 `addons/`를 더한 [ADR-010](motion-lab-adr-010-opt-in-capability-modules) 개정은 계승 | 2026-09-03 |
| 008 | [`player.gd`를 이동모드 FSM + 재생 컴포넌트로 분해 (arch "플래그 조합" 결정 번복)](motion-lab-adr-008-player-state-machine) | Superseded by [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 전이 시맨틱은 [ADR-014](motion-lab-adr-014-one-transition-per-frame) 로 확정 | 2026-09-03 |
| 009 | [검증 세트장을 동작 패밀리별 훈련장 씬으로 분리](motion-lab-adr-009-training-ground-scene-split) | Dormant — 훈련장 씬이 git 이력(`godot 39cd69f`)에 보존([ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)→[ADR-013](motion-lab-adr-013-retire-legacy-archive)). 능력 포팅 시 재활성화 | 2026-09-04 |
| 010 | [플레이어 이동 능력을 opt-in 모듈 레이어로 분해 + `motion_lab` 애드온 추출](motion-lab-adr-010-opt-in-capability-modules) | Accepted (롤아웃 전략은 [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive), "step-up=basic table-stakes"는 [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)로 대체 — 모듈 시스템·중립 레이어·애드온 추출은 유효) | 2026-09-08 |
| 011 | [basic tier만 정착시키고 이전 검증 레이어 + 모놀리식을 `_legacy/`로 아카이브](motion-lab-adr-011-basic-tier-ship-legacy-archive) | Accepted (아카이브 저장 위치는 [ADR-013](motion-lab-adr-013-retire-legacy-archive)로 대체 — 작업 트리 `_legacy/` → git 이력 `39cd69f`. basic-tier-ship·on-demand 포팅 방향은 유효) | 2026-09-08 |
| 012 | [basic tier = 휠체어 모델 — step-up을 basic에서 제거](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) | Accepted | 2026-09-08 |
| 013 | [`_legacy/` 아카이브 은퇴 — git 이력을 포팅 참조원으로](motion-lab-adr-013-retire-legacy-archive) | Accepted | 2026-09-08 |
| 014 | [FSM 전이는 프레임당 1회 — 전이 프레임엔 `enter()` 까지만](motion-lab-adr-014-one-transition-per-frame) | Accepted | 2026-09-08 |
| 015 | [1인칭/3인칭 양용 — facing policy + 2D 이동 블렌드](motion-lab-adr-015-dual-pov-facing-policy) | Accepted ([ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)의 "3인칭 카메라·진행방향 회전" 항목 개정) | 2026-09-09 |
| 016 | [애드온 에셋을 tier별 번들 1개로 재편 (출처는 빌드 안쪽으로)](motion-lab-adr-016-tier-scoped-animation-bundles) | Accepted — 구현 완료 2026-09-10 ([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)의 런타임 패키징 항목 개정; 스켈레톤 rest 전제는 정정됨) | 2026-09-09 |
| 017 | [상호작용 액션(레버·버튼 단발 클립)을 수직 이동보다 먼저 — Action seam 을 최소형으로 연다](motion-lab-adr-017-interaction-verbs-before-vertical) | Accepted — 구현 완료 2026-09-10 ([Phase 12](motion-lab-plan-phase-12); [Phase 10 계획](motion-lab-plan-phase-10)의 착수 순서·seam 표 개정, FR-ML-060~062 개정) | 2026-09-10 |
| 018 | [계단·연석은 `StepUpModule` — 수직 성분만 부드럽게 올리고, 수평 이동은 Locomotion 그대로](motion-lab-adr-018-step-up-module-vertical-only) | Accepted — 구현 완료 2026-09-11 ([Phase 10 M1](motion-lab-plan-phase-10), [#75](https://github.com/align-seongjun/motion-lab-godot/issues/75)·#88~#92·[#123](https://github.com/align-seongjun/motion-lab-godot/issues/123) 선행 감지 개정); [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) 번복 조건 첫 항을 "코어 복귀 안 함"으로 닫음, Phase 10 seam 표 클립 정정 | 2026-09-10 |
| 019 | [점프는 `JumpModule` + `Airborne` 상태 — 상태는 지상 전용 동작의 경계, leave-ground seam 은 `bb.airborne` 하나, 공중 조향은 가속만](motion-lab-adr-019-jump-module-airborne-state) | Accepted — 구현 완료 2026-09-11 ([Phase 10 M2](motion-lab-plan-phase-10); [ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical) 결정 3 의 `ActionAnim` 최소형을 점프 필요분만큼 확장, [ADR-018](motion-lab-adr-018-step-up-module-vertical-only) 결정 3 의 `move_wish` writer 확장) | 2026-09-11 |
