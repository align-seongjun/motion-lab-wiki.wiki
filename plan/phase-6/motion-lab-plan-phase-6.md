# Phase 6 — 검증 플레이그라운드 재설계 (세트장 · 클립 인스펙터 · 테스트 강화)

> 최초 작성일: 2026-09-03
> 근거: [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) ·
> [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe)

## 목표

Phase 5까지 리그·애니메이션 소스는 정비됐지만, 그 결과물(마네킹 리그 + `quaternius` 82 +
`m2m` 4 클립)이 **의도대로 동작하는지 철저히 확인할 수단**이 부족하다. 현재 검증은
(a) 세트장이 5열 그리드에 20구역을 욱여넣어 동선·검증 목적이 뒤엉켜 있고,
(b) 클립을 하나씩 뜯어보는 도구가 전혀 없으며(Phase 5 D2 육안 확인이 부족했던 지점),
(c) 커버리지 검사가 "소스 텍스트에 문자열이 있나"에 그쳐 "실제로 재생되고 뼈가 변형되나"를
안 본다.

이 Phase는 검증 플레이그라운드를 목적 지향 QA 하네스로 재구성한다 — 세트장 레이아웃 재설계,
클립 육안 검증 씬 신설, 자동 테스트 방법론 강화.

**검증 우선순위 4개(동일 가중치)**: 개별 클립 품질 · 리그·스키닝 무결성 · 컨트롤러 배선 ·
전환·블렌딩 감(측정·회귀 고정까지만).

## 선행 관계

- Phase 5(mesh2motion 전면 이관) 완료 전제.
- progress.md의 열린 후속 "애니 재생 감(感) 조정"은 이 Phase에서 **측정·리포트·golden 고정**
  까지만 흡수한다. `xfade_time`/`fadein_time`/`CHAIN_LEAD` 재튜닝은 범위 밖(다음 후속 유지).
- `player.gd`(~1004줄)의 `if`+함수 구조를 상태 클래스 FSM으로 분해하는 작업은 **Phase 7**로
  분리한다(전면 `PlayerState` 계층, `arch-character-state-machine` 결정 번복 → ADR-008).
  Phase 6은 그 리팩터의 회귀 안전망(매니페스트화된 골든패스 + 클립 테스트 + `run.sh`)을
  먼저 갖춘다.

## 범위

**In**
- `godot-test/scenes/stage/stage.gd` 전면 재작성 — 6 district 레이아웃, 데이터 주도 `ZoneManifest`
- 클립 육안 검증 씬 신설 — `scenes/inspector/clip_inspector.tscn` + 공유 `ClipProbe`(RefCounted)
- 자동 테스트 3-스크립트 분리 + 러너 + 경고 게이트, 커버리지를 소스 grep → 런타임 재생으로 격상
- 위키 문서 개정 — ADR-006/007, FR-ML-073~075, arch 재작성, 통합 스냅샷 재생성, setup 실제화

**Out**
- `player.gd` 존 핸들러(`_zone_interact`/`_prompt_text`/`_scan_zones`) 변경 — 메타 계약
  `{id,title,e?,q?}` · groups(`pushable`/`cart`) · `play_hit()` 유지
- `application/run/main_scene` 변경 — `playground.tscn` 유지, 인스펙터는 별도 씬
- 감(感) 조정(전환 곡선 재튜닝, 임계값 최적화)
- 실제 parkour 클립 배선(Phase 5 C8 = 여전히 보류)
- 존 목록 증감 — 17 id 전부 유지(각 id = 고유 `_zone_interact` 분기 = 고유 클립)

## 작업 항목

### 6D-0. 결정 문서 (`motion-lab-wiki`, main 직접 커밋 — 구현 전 선행)

- [ ] 6D-0a. [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) 작성 — 구역 배치+메타를
  `ZoneManifest`로 추출, `stage.gd`와 헤드리스 테스트가 공유, `== 17` 하드코딩 폐기.
  `adr-index` 갱신
- [ ] 6D-0b. [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) 작성 — 컨트롤러 비의존
  클립 인스펙터 씬 + 공유 `ClipProbe`, `playground.tscn` 단일 `main_scene` 유지, golden
  스냅샷 + 경고 게이트. `adr-index` 갱신
- [ ] 6D-0c. `req-validation` 개정 — FR-ML-073(클립별 재생+rig 무결성), FR-ML-074(루프 이음매
  연속성), FR-ML-075(회귀 스냅샷+0-경고 게이트) 추가. FR-ML-072 수용 기준을 런타임
  `AnimationLibrary` 열거로 재서술. `requirements-index` 갱신

### 6B. 클립 인스펙터 (`godot-test`, 브랜치 `feat/phase-6-playground-redesign`)

- [ ] 6B1. `scenes/inspector/clip_probe.gd` — `class_name ClipProbe`. `all_clips(anim)`(두
  라이브러리 순회, `"lib/Clip"` 정렬, `m2m/Rest_Pose` 필터 중앙화) + `measure(clip) -> Dictionary`
  (1/30s 고정 스텝, 66본 쿼터니언 스냅샷 → length/frames/loop_mode/moved/max_frame_delta_deg/
  mean_frame_delta_deg/loop_seam_deg/bone_travel/finite_ok/bone_count). `test_clip_probe_smoke.gd`
- [ ] 6B2. `scenes/inspector/clip_inspector.{tscn,gd}` — 오빗 카메라 + 라이트 + 소형 바닥 +
  `mannequin.glb` 인스턴스 + 빈 `AnimationPlayer`(두 라이브러리, `dummy.gd` 패턴). `_ready` →
  `ClipProbe.all_clips`, 0번 재생
- [ ] 6B3. `project.godot` `[input]` + `clip_inspector.gd` — `clip_*` 입력 그룹(가산): prev/next(wrap),
  pause, 프레임 스크럽, 속도 0.05×–2×, loop_mode 순환, 축/궤적 토글, 메트릭 리셋
- [ ] 6B4. `clip_inspector.gd` 리드아웃 — idx/total, 클립명, 라이브러리, length/time/frame,
  loop_mode, speed_scale, 프레임당 최대 본 Δ°(현재+누적 최대), 루프 이음매 °, (옵션)발 미끄러짐.
  상시 범례
- [ ] 6B5. `clip_inspector.gd` 디버그 드로우 — `ImmediateMesh` + unshaded 재질(GL Compatibility):
  본 축 기즈모 / 스틱 피겨 / 궤적 폴리라인(pelvis·hand_l/r·foot_l/r 링버퍼)
- [ ] 6B6. `scenes/ui/hud.gd`(player.gd 아님) + `project.godot` `toggle_inspector`(F1) —
  `change_scene_to_file` 왕복. 인스펙터는 종료 시 `loop_mode` 복원
- [ ] 6B7. `tests/test_clip_inspector.gd` — 헤드리스 스모크(부팅·66본·열거 수·`clip_next` 동작·경고 0)

### 6A. 세트장 재설계 (`godot-test`, 같은 브랜치)

- [ ] 6A1. `scenes/stage/zone_manifest.gd` — `class_name ZoneManifest`. `const ZONES`(17행:
  `{id,title,e?,q?}` + `{district,pos,size,rot}`) + `const ANCHORS`(parkour_step/mantle/hang/vault,
  dojo_dummy, spawn) + `static func meta(row)` → `{id,title,e?,q?}`만
- [ ] 6A2. `stage.gd` `_ready` 재작성 — 바닥 → district 빌더 6개 → `ZONES` 순회하며 기존
  `_zone(...)` 호출. 프리미티브+모든 헬퍼 재사용. plaza hub를 원점 + `Vector3(0,0.05,4.0)` 레인 유지
- [ ] 6A3. `_district_locomotion` — 직선+커브, 거리 마커, 경사, 0.3/0.6/0.9m 계단, 끝에 `water`,
  옆 `push` 트랙
- [ ] 6A4. `_district_parkour` — 순차: 도움닫기 → 0.6 step → 1.2 mantle → 2.2 hang+climb → 얇은
  벽 vault → 낙하 → `trampoline` → 착지. 슬라이드 램프. `ANCHORS` 서브 앵커 노출
- [ ] 6A5. `_district_arena` — 경계 링, 더미 2–3개(다양한 거리), 무기 거치대, `dojo` 중앙,
  `range` 권총 레인+표적, `spellcircle` 인접
- [ ] 6A6. `_district_village` — 밀집 클러스터: farm tree chest workshop bench rail graveyard
  drive throw stage. bench/rail `rot` 유의미 유지, cart 그룹 유지, 존 중심 ≥ ~1.5m 간격
- [ ] 6A7. `_district_state_corner` + `_district_hub` — 감정표현 보드 + 개방 패드; crouch 패드 ↔
  water 가장자리 ↔ trampoline 인접; hub = spawn + `lever` 표지판 + 도움말
- [ ] 6A8. `tests/test_playground.gd` — `zones.size() == ZoneManifest.ZONES.size()` + id 집합
  일치. 파쿠르/도장 텔레포트를 `ZoneManifest.ANCHORS`에서. `_reset_ground` 원점 그대로
- [ ] 6A9. 골든패스 재실행 + 에디터 육안 순회 (0 fails, 0 errors, 66본, 두 라이브러리 전량 참조)

### 6C. 테스트 강화 (`godot-test`, 같은 브랜치)

- [ ] 6C1. `test_playground.gd`/`test_clips.gd`(신규)/`test_stage.gd`(신규) 각 본문 →
  `func run() -> int`. `tests/run_all.gd`(신규) 러너
- [ ] 6C2. `test_clips.gd` — `ClipProbe.all_clips` 전 클립(−`Rest_Pose`): 재생+변형(66본 전체
  pose@0 vs pose@mid), 배선 커버리지(`AnimSet.STANCES` 또는 소스 텍스트, 라이브 목록 교차),
  rig 무결성(finite/66본/pose-pos 크기)
- [ ] 6C3. `test_clips.gd` + `anim_set.gd` `const LOOP_CLIPS` — 루프 이음매(`loop_seam_deg <
  SEAM_MAX`, 단발은 루프 아님), 프레임당 팝(`max_frame_delta_deg` 기록). **리포트 전용**
- [ ] 6C4. `tests/golden/clip_metrics.json`(신규, 커밋) — 6C3 리포트값을 현재값+허용오차로
  golden 고정. `JSON.stringify` 직렬화, `--update-golden`/`MOTIONLAB_UPDATE_GOLDEN=1` 재생성.
  **임계값 튜닝/재조정 안 함**
- [ ] 6C6. `test_stage.gd` — 매니페스트 ↔ 빌드된 씬 1:1(id별 Area3D 1개, district 노드, 그룹,
  존 아래 바닥)
- [ ] 6C7. `tests/run.sh`(신규) — `--import` clean + `run_all.gd` + `^(WARNING|ERROR|SCRIPT
  ERROR|USER ERROR)` allowlist 밖 매치 시 비정상 종료. allowlist 기준선 확립

### 6D. 문서 마감 (`motion-lab-wiki`, 코드 머지 후 · 전부 제자리 편집)

- [ ] 6D1. architecture — `arch-test-harness`(매니페스트 기반 제약 재작성, 3-스크립트 분리,
  `run_all.gd`/`run.sh`/`tests/golden/`), `arch-zone-system`(`ZoneManifest` 단일 정본, district),
  `arch-animation-tree`(stale `ActionAnim` → `ActionA`/`ActionB`/`ActionMix`), `arch-clip-inspector`
  (신규), `architecture-index`
- [ ] 6D2. requirements — `req-validation` FR-ML-072~075 확정, `req-interaction-zones`
  (제약 → `ZoneManifest`, 수용 기준 "매니페스트 기준", district 그룹핑, 17 존 유지),
  `requirements-index`
- [ ] 6D3. 통합 스냅샷 재생성 — `motion-lab-architecture.md`, `motion-lab-requirements.md`.
  `motion-lab-development-guidelines.md`는 asset-lifecycle 한 줄 추가 시에만
- [ ] 6D4. `setup/motion-lab-setup-placeholder.md` → `setup/motion-lab-setup.md` 실제화
- [ ] 6D5. `glossary`(클립 인스펙터/ClipProbe/존 매니페스트/골든 스냅샷/루프 이음매),
  `Home.md`/`_Sidebar.md`(링크 + `_archive` 잔여 문구 정정 + stale 참조 정리)
- [ ] 6D6. `plan-index`/`motion-lab-plan.md`/`plan-overview`(디렉토리 트리 갱신) + 이 문서 확정
- [ ] 6D7. `progress.md` — 대응 `[x]` + 레포별 커밋 해시, 변경 로그, 현재 상태 표

## 완료 기준

`bash godot-test/tests/run.sh` 종료 코드 0 + 캡처 로그에 allowlist 밖 WARNING/ERROR 없음
(= 골든패스 fails 0, 86 클립 전부 재생+변형, 이음매 < SEAM_MAX, golden 일치, 매니페스트 ↔ 씬
1:1, 인스펙터 스모크 통과) + 사용자 육안 패스(인스펙터로 86 클립 순람 + 재설계 세트장 순회) +
위키 세분화/통합 문서 정합성(`grep`으로 "== 17"/"17개 구역"/"ActionAnim"/"_archive/" 잔여 없음).

## 리스크

- **stage.gd 재설계가 player.gd를 건드리나** — 아니오, 단 (a) 17 id 바이트 동일, (b) 페이로드
  `{id,title,e?,q?}` 유지, (c) bench/rail facing `rot` 유지, (d) `pushable`/`cart` 그룹 스폰 유지
  조건 하에서만.
- **`test_playground.gd` 하드코딩 텔레포트** — `_reset_ground` 원점 레인 + `Stage/Parkour`
  대응 노드 + 도장 더미 위치를 6A가 유지하거나 `ZoneManifest.ANCHORS`로 노출(6A8). 파쿠르가
  가장 강결합.
- **공유 `Animation` 리소스 변형** — 인스펙터 loop 토글이 in-process 공유 라이브러리 리소스
  변형 → `F1` 종료 시 `loop_mode` 복원(또는 `duplicate()`).
- **클립 테스트 런타임** — 86 클립 헤드리스 스텝 = 수분 추가. 30fps 스텝, 샘플링 제한,
  `test_clips.gd` 별도 스크립트로 `test_playground.gd` 속도 유지.
- **GL Compatibility 라인 폭 1px** — 축 기즈모가 가늘게 보임. dev 도구 수준으로 감수.
- **Phase 7 대비** — 6C 테스트가 `player.gd` 내부 구현(사설 필드)에 새로 의존하는 단언을
  늘리지 않는다 — 관측 가능한 결과(스켈레톤 포즈, `_action` 클립명)에만 건다.
