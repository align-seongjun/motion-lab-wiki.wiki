# motion-lab 요구사항 명세

> **통합 스냅샷**: 전체 요구사항을 한 파일에서 보는 스냅샷입니다. 세분화 원본은 [requirements-index](requirements-index)를 참조하세요.

## 전체 개요
motion-lab은 아직 장르·플랫폼이 정해지지 않은 미래 3D 게임을 위한 캐릭터·애니메이션 기초 에셋을 준비·검증하는 프로젝트다. `blender/`(에셋 제작, source of truth)와 `godot-test/`(Godot 검증 플레이그라운드) 두 트랙으로 구성된다. 자세히: [motion-lab-req-overview](motion-lab-req-overview)

## 캐릭터 리깅
- FR-ML-001(P0) 여성 마네킹 베이스 리그 — Mesh2Motion `human-mannequin-female`(deform 66본, UE식 네이밍, `DEF-` 접두 없음), `quaternius`·`m2m` 애니메이션과 리타겟 없이 호환
- FR-ML-002(P1) 커스텀 포즈/애니메이션 확장 — 두 소스에 없는 동작만 `rig-human.blend` 컨트롤 릭으로 저작(현재 0개)

자세히: [motion-lab-req-character-rig](motion-lab-req-character-rig)

## 애니메이션 라이브러리
- FR-ML-010(P0) 출처별 소스 + 모듈별 번들 — 소스는 `blender/animations/<출처>/` 클립별 `.blend`([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)), 애드온은 모듈별 번들(`locomotion.glb` 등)을 `libraries/<모듈>`로 얹고 풀 `.glb`는 `assets/pool/`에 참고용([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)); 번들↔풀 수치 정합은 `test_bundle_parity.gd`
- FR-ML-011(P1) 두 라이브러리 애니메이션 전량 사용 보장(죽은 에셋 금지, 커버리지 감사로 클립 선별)

자세히: [motion-lab-req-animation-library](motion-lab-req-animation-library)

## Blender-Godot 익스포트 파이프라인
- FR-ML-020(P0) glTF(`.glb`) 익스포트, 스켈레톤·이름 보존 — 애니는 출처별 풀(`assets/pool/{quaternius,m2m}.glb`) + 애드온용 모듈별 번들(`locomotion.glb` 등)로 빌드([ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles))
- FR-ML-021(P1) 소스(`blender/`)-파생물(`godot-test/`) 추적 분리, 재익스포트는 수동

자세히: [motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)

## 이동·스탠스 시스템
- FR-ML-030(P0) 12개 스탠스(맨손·검·방패·권총·마법·좀비·운반·횃불·랜턴·정장·웅크리기·수영)
- FR-ML-031(P0) 스탠스별 이동 속도에 따른 애니메이션 블렌딩
- FR-ML-032(P1) 웅크리기/수영 오버레이
- FR-ML-033(P1) 1인칭/3인칭 양용 — 카메라 시점과 몸 정면 정책이 독립 파라미터([ADR-015](motion-lab-adr-015-dual-pov-facing-policy))
- FR-ML-034(P1) 방향별 이동 속력 상한 = 블렌드 껍질 반경(옆·뒤는 walk, 앞 대각은 3단 gait)
- FR-ML-035(P1) 1인칭에서 자기 몸 처리 2모드(`HIDE_BODY`/`HIDE_HEAD`)
- FR-ML-036(P1) 계단·연석 걸어 넘기 — opt-in `StepUpModule`: 수직만 부드럽게, 수평 Locomotion 불변, 상태 없음, 닿기 전 선행 감지([ADR-018](motion-lab-adr-018-step-up-module-vertical-only))
- FR-ML-037(P1) 점프·낙하·착지 — opt-in `JumpModule` + `Airborne` 상태: Space 이륙(코요테 0.2 s·락아웃), 걸어나감 낙하(발밑 `fall_probe` 안 바닥이면 낙하 아님), 가속 조향(`air_accel`, 상한 `max(이륙 속력, walk)`), 정지 착지 클립/이동 착지 즉시 복귀([ADR-019](motion-lab-adr-019-jump-module-airborne-state))
- FR-ML-039(P1) 크라우치 — opt-in `CrouchModule` = **스탠스 writer**(FSM 상태 없음): C 토글/홀드 → `ctx.stance.request()`; 모습·캡슐 1.2·눈높이 −0.6·액션 정책은 `stances/crouch.tres`, 천장 프로브가 막히면 기립 거부(키 이벤트에만 시도, 자동 기립 없음, 가장자리는 절반 이상 벗어났으면 밀려나며 기립)는 레이어가, 공중·상호작용 중 무시는 모듈이. 숙인 채 Space 는 FR-ML-100 의 이탈 셀(반동 점프) ([ADR-020](motion-lab-adr-020-crouch-stance-override) → [ADR-023](motion-lab-adr-023-stance-layer-action-matrix) 개정)
- FR-ML-038(P1) basic 카메라 조작 2종 — 카메라 정렬(MMB, 글라이드) · 홀드 조향(RMB, 유효 facing 만 `CAMERA`, authoring 값 불변). [ADR-015] 결정 2 위의 런타임 모듈레이션, 액션 비우면 끔 ([#141](https://github.com/align-seongjun/motion-lab-godot/issues/141))

- FR-ML-100(P1) 스탠스 × 액션 매트릭스 — core **스탠스 레이어**(`ctx.stance`, basic 에도) + `Stance` 리소스(스탠스당 `.tres`: 모습·캡슐·액션 정책·수치)가 스탠스 전환의 유일한 writer 이고, 액션 모듈은 종류(`Body.UPPER/FULL/NONE`)만 선언하고 시작 지점에서 `resolve()` 로 답을 받는다(원본/마스크/치환/이탈/금지 — **조용한 폴백 없음**, 미기입은 거부 + `action_refused`). 첫 행 `crouch`: E 상체 마스크 · Space 반동 점프(즉시 기립 → 0.1 s 뒤 6.0 m/s, 통로 안 거부 + `Hit_Chest`) · 계단 0.25. 완결성 게이트가 애드온의 모든 스탠스 파일 × 액션 모듈 셀을 검사. 카메라 3인칭 피벗 Y 스무딩 0.18 s ([ADR-023](motion-lab-adr-023-stance-layer-action-matrix))
- FR-ML-101(P2) 프리셋 씬 — `player_explorer.tscn`(Interaction → Crouch) · `player_platformer.tscn`(Jump → Crouch): `player_basic.tscn` 상속 + `Modules` 자식 순서만, 코드·번들 0([ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 결정 3 첫 실체, 애드온 v0.4.0). 계약·골든패스 `test_presets`(게이트 19번째), 셀은 `test_stance_matrix` 자동 집계

자세히: [motion-lab-req-locomotion-system](motion-lab-req-locomotion-system)

## 전투 시스템
- FR-ML-040(P0) 스탠스별 기본 공격(콤보/단발)
- FR-ML-041(P1) 전방 레이캐스트 타격 판정 + 피격 반응
- FR-ML-042(P2) 권총 조준 유지 동작

자세히: [motion-lab-req-combat-system](motion-lab-req-combat-system)

## 파쿠르(오르기·매달리기)
- FR-ML-050(P0) 자동 오르기(mantle)
- FR-ML-051(P1) 넘어가기(vault)
- FR-ML-052(P1) 매달리기(hang)

자세히: [motion-lab-req-parkour-system](motion-lab-req-parkour-system)

## 상호작용 액션 ([ADR-017](motion-lab-adr-017-interaction-verbs-before-vertical))
- FR-ML-063(P0) 단발 상호작용 액션 + 게임 훅 — `InteractionModule`: E → `interaction/Interact` 이동 위 재생 + 이동 잠금 + `interacted` 시그널/`interact()`. 대상 탐지·오브젝트 로직은 게임 몫
- (개정) FR-ML-060~062 구역 감지·구역별 동작·sticky 탈출 — `ZoneManifest` 기반, 포팅 안 함(레거시 기록)

자세히: [motion-lab-req-interaction](motion-lab-req-interaction) · 레거시 [motion-lab-req-interaction-zones](motion-lab-req-interaction-zones)

## 자동 검증
- FR-ML-070(P0) 스켈레톤 포즈 변화 검증
- FR-ML-071(P0) 골든패스 전체 순회(구역 개수·앵커는 `ZoneManifest` 정본)
- FR-ML-072(P1) 애니메이션 전량 사용 커버리지(런타임 라이브러리 열거 기준)
- FR-ML-073(P0) 클립별 재생·리그 무결성(66본 변형·유한성·스케일)
- FR-ML-074(P1) 루프 이음매 연속성(`loop_seam_deg < SEAM_MAX`)
- FR-ML-075(P1) 회귀 스냅샷(`tests/golden/clip_metrics.json`) + 경고 게이트(`run.sh`)

자세히: [motion-lab-req-validation](motion-lab-req-validation)

## 에셋 네이밍 규칙
- FR-ML-080(P1) 캐릭터 파일명(Blender 저작 원본 ↔ Godot export 산출물 베이스네임 통일: `mannequin.blend` ↔ `mannequin.glb`)
- FR-ML-081(P1) 애니메이션 이름(`{모듈}/Category_Detail`, 예 `locomotion/Walk` — 출처는 참조에 안 나옴)

자세히: [motion-lab-req-asset-naming](motion-lab-req-asset-naming)

## 외부 에셋 라이선스/출처
- FR-ML-090(P0) 출처 라이선스 파일 동봉 + 벤더 트리 `SOURCES.md`
- FR-ML-091(P0) 리그·메시·애니 전량 Mesh2Motion `mesh2motion-assets`(CC0), 원본 Quaternius + M2M 추가분

자세히: [motion-lab-req-licensing](motion-lab-req-licensing)
