# ADR 인덱스

아키텍처 결정 기록입니다. 각 ADR은 불변이며, 결정을 번복할 경우 새 ADR을 작성합니다.

| # | 제목 | 상태 | 일자 |
|---|------|------|------|
| 001 | [단발/유지 동작을 상태 노드 나열 대신 단일 OneShot으로 처리](motion-lab-adr-001-single-oneshot-action-node) | Accepted (스크립트 상태 관리는 [ADR-008](motion-lab-adr-008-player-state-machine)로 개정 — 트리는 유지) | 2026-09-02 |
| 002 | [커스텀 동작도 Blender에서 저작한다 (Godot `.tres` 직접 저작 폐지)](motion-lab-adr-002-blender-authored-custom-motions) | Superseded by [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) | 2026-09-03 |
| 003 | [애니메이션·리그 소스를 mesh2motion CC0 라이브러리로 일원화 (UAL1/UAL2/custom + `mannequin_f` 리그 폐지)](motion-lab-adr-003-mesh2motion-animation-source) | Accepted (라이브러리 패키징은 [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)로 개정) | 2026-09-03 |
| 004 | [애니메이션 라이브러리를 출처별 2개로 분리 (단일 `m2m.glb` 병합 폐기)](motion-lab-adr-004-provenance-split-animation-libraries) | Accepted (`quaternius` 빌드 소스·동결은 [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)로 개정) | 2026-09-03 |
| 005 | [애니메이션 클립을 `animations/<출처>/` 클립별 `.blend`로 관리](motion-lab-adr-005-quaternius-per-clip-blend-files) | Accepted | 2026-09-03 |
| 006 | [구역 배치를 데이터 주도 `ZoneManifest`로 추출](motion-lab-adr-006-data-driven-zone-manifest) | Accepted (단일 씬 레이아웃은 [ADR-009](motion-lab-adr-009-training-ground-scene-split)로 훈련장별 분리 — 데이터 주도 테이블 원칙은 유지) | 2026-09-03 |
| 007 | [전용 클립 인스펙터 씬 + 공유 `ClipProbe`](motion-lab-adr-007-clip-inspector-and-clipprobe) | Accepted (커버리지 스캔 루트에 `addons/`를 더하도록 [ADR-010](motion-lab-adr-010-opt-in-capability-modules)로 개정) | 2026-09-03 |
| 008 | [`player.gd`를 이동모드 FSM + 재생 컴포넌트로 분해 (arch "플래그 조합" 결정 번복)](motion-lab-adr-008-player-state-machine) | Superseded by [ADR-010](motion-lab-adr-010-opt-in-capability-modules) | 2026-09-03 |
| 009 | [검증 세트장을 동작 패밀리별 훈련장 씬으로 분리](motion-lab-adr-009-training-ground-scene-split) | Accepted | 2026-09-04 |
| 010 | [플레이어 이동 능력을 opt-in 모듈 레이어로 분해 + `motion_lab` 애드온 추출](motion-lab-adr-010-opt-in-capability-modules) | Accepted | 2026-09-08 |
