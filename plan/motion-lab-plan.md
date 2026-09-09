# motion-lab 개발 계획

> **통합 스냅샷**: 이 문서는 전체 계획을 한 파일에서 볼 수 있는 스냅샷입니다.
> 세분화 원본은 [plan-index](plan-index)를 참조하세요.

## 개요
Phase 0~2는 이 위키가 생기기 전에 이미 완료된 상태에서 소급 문서화됐다. 상세: [motion-lab-plan-overview](motion-lab-plan-overview)

## Phase 0 — 프로젝트 셋업 및 문서화
위키 스캐폴드·콘텐츠 작성 진행 중, 프로젝트 CLAUDE.md·GitHub 연동은 남음. [motion-lab-plan-phase-0](motion-lab-plan-phase-0)

## Phase 1 — 캐릭터 베이스 + UAL 애니메이션 통합 (완료)
`mannequin_f` 리그 + UAL1/UAL2/custom 애니메이션 통합, glTF 익스포트 파이프라인. [motion-lab-plan-phase-1](motion-lab-plan-phase-1)

## Phase 2 — Godot 검증 플레이그라운드 (완료)
12개 스탠스, 전투, 파쿠르, 17개 상호작용 구역, 헤드리스 골든패스 테스트(2026-09-02 재실행 확인, 실패 0건). [motion-lab-plan-phase-2](motion-lab-plan-phase-2)

## Phase 3 — GitHub 연동(private 코드 + public 위키 캐리어)
`blender/`·`godot-test/` private 레포 + `motion-lab-wiki` public carrier repo 생성 및 push. [motion-lab-plan-phase-3](motion-lab-plan-phase-3)

## Phase 4 — 추가 에셋 확장(타겟 장르/플랫폼 확정 후)
장르/플랫폼 미정이라 착수 보류. [motion-lab-plan-phase-4](motion-lab-plan-phase-4)

## Phase 5 — 애니메이션·리그 소스 mesh2motion 전면 이관 (완료)
`ual1`/`ual2`/`custom` + `mannequin_f` 폐지 → M2M 컨트롤 릭(deform 66본 UE식) + 출처별 2개 라이브러리(`quaternius` 82 / `m2m` 4) + `mannequin.glb`. Phase 4보다 먼저 진행. [motion-lab-plan-phase-5](motion-lab-plan-phase-5)

## Phase 6 — 검증 플레이그라운드 재설계 (세트장·클립 인스펙터·테스트 강화) (완료)
세트장 레이아웃 재설계(데이터 주도 `ZoneManifest`), 클립 육안 검증 씬 신설, 자동 테스트 방법론 강화(커버리지 소스 grep → 런타임 재생). Phase 7(`player.gd` FSM 분해)의 안전망. [motion-lab-plan-phase-6](motion-lab-plan-phase-6)

## Phase 7 — `player.gd` FSM 분해 (완료)
약 1004줄 단일 스크립트를 이동모드 FSM(상태 7개) + 재생/질의 컴포넌트(`CameraRig`/`ActionAnim`/`LedgeSensor`/`ZoneInteractor`/`Combat`)로 분해. [ADR-001](motion-lab-adr-001-single-oneshot-action-node)의 단일 OneShot 트리는 유지, 스크립트 레이어만 재구성([ADR-008](motion-lab-adr-008-player-state-machine)). 동작 불변 — Phase 6이 만든 `run.sh` 게이트 + `clip_metrics.json` golden diff 0이 각 task 완료 기준. Phase 4보다 먼저. [motion-lab-plan-phase-7](motion-lab-plan-phase-7)

## Phase 8 — 훈련장 씬 분리 (동작 패밀리별 전용 훈련장) (완료)
`playground.tscn`(유지)에 더해 동작 패밀리별 전용 훈련장 씬 5종(`locomotion`/`traversal`/`combat`/`props`/`poses`) + 런타임 전환 허브를 신설. 각 훈련장은 단독 컴팩트 그라운드 + 그 패밀리 지형·존만 보유하고, 공통 인프라는 상속 씬 베이스로 공유([ADR-009](motion-lab-adr-009-training-ground-scene-split)). 17개 존 계약 불변, 신규 `test_training_grounds.gd`가 존 파티션 강제. [PR #40](https://github.com/align-seongjun/motion-lab-godot/pull/40) 머지. [motion-lab-plan-phase-8](motion-lab-plan-phase-8)

## Phase 9 — 플레이어 컨트롤러 opt-in 능력 모듈화 + `motion_lab` 애드온 추출
Phase 7의 이동모드 FSM 7상태 + 컴포넌트 5개를 `Player/Modules` 자식 노드 단위로 켜고 끄는 능력 모듈로 재구성하고, `res://addons/motion_lab/` 애드온으로 추출([ADR-010](motion-lab-adr-010-opt-in-capability-modules), ADR-008 대체). `basic` = 이동+카메라+회전+step-up. **Stage A 머지 후 [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 방향 전환** — strangler Stage B–G(Jump/Parkour/Interaction/Combat/Stance/Swim/Emote 8모듈)·`player_full.tscn`·상속 씬 스왑 폐기, 모놀리식 `scenes/player/` + Phase 6/8 검증 레이어를 `scenes/_legacy/`로 아카이브, basic 전용 `training_basic.tscn`으로 검증. B–G는 다운스트림 수요 확정 시 `_legacy/` 소스에서 on-demand 포팅. Phase 4보다 먼저. [motion-lab-plan-phase-9](motion-lab-plan-phase-9)

## Phase 10 — basic 이후 능력 모듈 로드맵 (수직 이동부터)
basic tier 위에 얹을 능력 11종을 복잡도·구현 난이도로 정리하고 착수 단계를 나눈다. 난이도의 지배 변수는 능력 자체가 아니라 **seam 부채** — ADR-012 #76이 제거한 공용 seam(ActionAnim·leave-ground·입력 라우터 등)을 그 seam을 처음 필요로 하는 모듈이 전액 부담한다. M1 수직 이동 I(지형 오르기, seam 0) → M2 수직 이동 II(점프, seam 2개 상환) → M3 지상 이동 확장(입력 seam) → M4 이후 수요 확정 시. [motion-lab-plan-phase-10](motion-lab-plan-phase-10)
