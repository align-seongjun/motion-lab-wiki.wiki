# 개발 계획 인덱스

> 각 Phase는 독립 폴더에서 버전 관리됩니다. 파일명은 날짜 없이 안정적으로 유지하고, 개정할 때는 파일을 옮기지 않고 같은 파일을 그대로 수정합니다(이력은 git). 완료된 Phase 문서는 소급 기록으로 보존합니다.

## Overview

| 영역 | 최신 파일 |
|------|----------|
| 컨텍스트 · 패키지 · 디렉토리 · 리스크 · 요약 | [motion-lab-plan-overview](motion-lab-plan-overview) |

## Phase별 계획

| Phase | 제목 | 최신 파일 |
|-------|------|----------|
| 0 | 프로젝트 셋업 및 문서화 | [motion-lab-plan-phase-0](motion-lab-plan-phase-0) |
| 1 | 캐릭터 베이스 + UAL 애니메이션 통합 | [motion-lab-plan-phase-1](motion-lab-plan-phase-1) |
| 2 | Godot 검증 플레이그라운드 | [motion-lab-plan-phase-2](motion-lab-plan-phase-2) |
| 3 | GitHub 연동(private 코드 + public 위키 캐리어) | [motion-lab-plan-phase-3](motion-lab-plan-phase-3) |
| 4 | 추가 에셋 확장(타겟 장르/플랫폼 확정 후) | [motion-lab-plan-phase-4](motion-lab-plan-phase-4) |
| 5 | 애니메이션·리그 소스 mesh2motion 전면 이관 | [motion-lab-plan-phase-5](motion-lab-plan-phase-5) · [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit) |
| 6 | 검증 플레이그라운드 재설계 (세트장·클립 인스펙터·테스트 강화) | [motion-lab-plan-phase-6](motion-lab-plan-phase-6) |
| 7 | `player.gd` FSM 분해 (이동모드 FSM + 재생 컴포넌트) | [motion-lab-plan-phase-7](motion-lab-plan-phase-7) |
| 8 | 훈련장 씬 분리 (동작 패밀리별 전용 훈련장) | [motion-lab-plan-phase-8](motion-lab-plan-phase-8) |
| 9 | 플레이어 컨트롤러 opt-in 능력 모듈화 + `motion_lab` 애드온 추출 | [motion-lab-plan-phase-9](motion-lab-plan-phase-9) |
| 10 | basic 이후 능력 모듈 로드맵 (수직 이동부터) | [motion-lab-plan-phase-10](motion-lab-plan-phase-10) |
| 11 | 1인칭/3인칭 양용 컨트롤러 (facing policy + 2D 이동 블렌드) | [motion-lab-plan-phase-11](motion-lab-plan-phase-11) |
| 12 | 상호작용 액션 (레버·버튼 단발 클립 — Action seam 최소형) | [motion-lab-plan-phase-12](motion-lab-plan-phase-12) |

> Phase 5는 번호상 4 뒤지만 **Phase 4보다 먼저** 진행한다 — 장르/플랫폼과 무관한 소스 정비이기 때문이다([ADR-003](motion-lab-adr-003-mesh2motion-animation-source)).
>
> Phase 6·7·8도 마찬가지로 Phase 4보다 먼저 진행한다 — 검증 하네스 정비와 컨트롤러 구조 정리는 게임 장르와 무관하다. Phase 6이 Phase 7 리팩터의 회귀 안전망(매니페스트화 골든패스 + `test_clips` + `run.sh`)을 먼저 갖춘다([ADR-008](motion-lab-adr-008-player-state-machine)). Phase 8은 그 위에서 검증 세트장을 동작 패밀리별 훈련장으로 분리한다([ADR-009](motion-lab-adr-009-training-ground-scene-split)).
>
> Phase 9도 Phase 4보다 먼저 진행한다 — 컨트롤러를 opt-in 능력 모듈로 재구성하고 재사용 애드온으로 추출하는 것은 게임 장르와 무관한 기반 정비다([ADR-010](motion-lab-adr-010-opt-in-capability-modules), ADR-008 대체). Stage A(basic tier + 애드온 골격)가 독립 출하 단위이고, Stage B–G가 능력 모듈을 하나씩 얹는다.
>
> Phase 10은 Phase 4보다 먼저 진행한다 — basic tier 위에 어떤 능력을 어떤 순서로 얹을지는 장르 확정과 무관하고, 오히려 장르가 정해졌을 때 필요한 능력을 바로 꺼내 쓰기 위한 사전 정리다([ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)의 on-demand 포팅 우선순위 근거).
>
> Phase 11은 Phase 10보다 **먼저** 진행한다 — facing policy와 2D 이동 블렌드는 수직 이동이 올라탈 기반이라, 순서를 뒤집으면 `climbup-1m` 통합과 오르기 중 facing 처리를 1D/turn-to-move 전제로 만들었다가 다시 손대게 된다([ADR-015](motion-lab-adr-015-dual-pov-facing-policy)).
>
> Phase 12는 Phase 10 M1보다 **먼저** 진행한다 — 퍼즐 장르 가정에서 먼저 필요한 동작이고, 구역 시스템(`ZoneManifest`·세트장)과 대상 탐지를 가져오지 않으면(캐릭터 액션 + 시그널만) 수직 이동보다 싸다([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical)). 마일스톤 10은 열린 채 대기한다.
