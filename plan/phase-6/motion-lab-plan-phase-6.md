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

- [x] 6D-0a. [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) 작성 + `adr-index` 갱신 — wiki@7630b69
- [x] 6D-0b. [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) 작성 + `adr-index` 갱신 — wiki@7630b69
- [x] 6D-0c. `req-validation` 개정 — FR-ML-073/074/075 추가, FR-ML-072 런타임 열거로 재서술,
  `requirements-index` + 통합 스냅샷 반영 — wiki@b5fa9fb

### 6B. 클립 인스펙터 (`godot-test`, 브랜치 `feat/phase-6-playground-redesign`)

- [x] 6B1. `scenes/inspector/clip_probe.gd` (`ClipProbe`) + `tests/test_clip_probe_smoke.gd` —
  godot@5b754aa. `all_clips`/`measure` + 인스펙터용 `tick_running`/`pose_rotations`. 스모크 통과(85/86)
- [x] 6B2–6B7. `scenes/inspector/clip_inspector.{tscn,gd}` — godot@3438fbd. 오빗 카메라 + 라이트 +
  바닥 + 마네킹 + 빈 `AnimationPlayer`(두 라이브러리). `clip_*` 입력 그룹(`[ ] \ , . - = F1–F5`,
  충돌 없음), 리드아웃(idx/클립명/길이/위치/loop/속도/프레임당 Δ 최대+running/이음매/드리프트/
  본 위치·유한/본 수), `ImmediateMesh` unshaded 디버그 드로우(본 축·스틱·궤적 폴리라인).
  `tests/test_clip_inspector.gd` 스모크 10/10 통과, 경고 0
- [x] 6B6. `scenes/ui/hud.gd` `F1` → 인스펙터 `change_scene_to_file` + 도움말 패널에 검증 절.
  골든패스 실패 0 유지 — godot@(hud commit)

### 6A. 세트장 재설계 (`godot-test`, 같은 브랜치)

- [x] 6A1–6A8. godot@f1e9936. `zone_manifest.gd`(`ZoneManifest`: `ZONES` 17행 + `ANCHORS` +
  `meta`/`ids`). `stage.gd` 재작성 — 6 district 빌더(Hub/Locomotion/Parkour/Arena/Village/
  StateCorner) + `ZONES` 순회 `_zone` 호출, 모든 헬퍼 재사용(`_sign`만 world pos 인자).
  Locomotion: 경사·0.3/0.6/0.9 계단·거리 마커·물·밀기 트랙. Parkour: 0.6→1.2→2.2→얇은 벽→
  낙하대→점프대→슬라이드 램프, `ANCHORS` 좌표와 짝. Arena: 링·더미 3·무기 거치대·도장·
  사격 레인·마법진. Village: 10 단발 구역 밀집(chest/작업대/벤치 좌석 non-collide로 레이캐스트
  회피, 나무 줄기는 구역 뒤로). `test_playground.gd`: `ZONES.size()` + id 집합 일치 + `ANCHORS`
  텔레포트. `_reset_ground` 원점 불변.
- [x] 6A9(자동분). 골든패스 실패 0 · 경고 0 · 두 라이브러리 전량 참조. **에디터 육안 순회는 사용자 몫.**

### 6C. 테스트 강화 (`godot-test`, 같은 브랜치)

- [x] 6C1. godot@b7730c1. **설계 변경**: `func run() -> int` 리팩터·`tests/run_all.gd` 러너는
  폐기 — 각 테스트 스크립트가 이미 `--script` 진입점에서 `quit(code)`를 호출하므로 `run.sh`가
  스크립트별로 `Godot --headless --script <t>`를 순서대로 돌리고 종료 코드/`실패 N건`/경고를
  집계한다(별도 러너 불필요). 스크립트 5종: `test_clip_probe_smoke`/`test_clip_inspector`/
  `test_stage`/`test_clips`/`test_playground`.
- [x] 6C2. godot@b7730c1. `test_clips.gd` — `ClipProbe.all_clips` 전 클립(−`Rest_Pose`, 85개):
  재생+변형(66본 pose@0 vs pose@mid), 배선 커버리지(`player.gd`+`anim_set.gd` 소스 텍스트 ∪
  `AnimSet.loop_clips()` 교차), rig 무결성(finite/66본/`max_bone_pos < MAX_BONE_POS`).
- [x] 6C3. godot@b7730c1. `const LOOP_CLIPS` 대신 `AnimSet.loop_clips()` 정적 헬퍼(STANCES
  BlendSpace 포인트 클립 중복 제거)로 force-loop 대상 판정. `test_clips.gd`가 이음매
  (`loop_seam_deg`)·프레임당 팝(`max_frame_delta_deg`)을 이음매 큰 순으로 리포트,
  force-loop인데 ≥20°면 ⚠ 경고 출력. **리포트 전용 — 임계값으로 fail 시키지 않음.**
- [x] 6C4. godot@b7730c1. `tests/golden/clip_metrics.json`(커밋) — 8개 필드
  (`length`/`frames`/`loop_mode`/`loop_seam_deg`/`max_frame_delta_deg`/`mean_frame_delta_deg`/
  `pelvis_drift`/`max_bone_pos`)를 현재값으로 golden 고정, `_compare_golden`이 회귀 시 fail.
  `--update-golden` 또는 `MOTIONLAB_UPDATE_GOLDEN=1`로 재생성. **임계값 튜닝/재조정 안 함.**
- [x] 6C6. `tests/test_stage.gd` — godot@f1e9936. 매니페스트 ↔ 빌드된 씬 1:1(구역 17개, id별
  Area3D 1개 + 메타 페이로드 일치 + district 소속, 존 아래 바닥, `pushable`/`cart` 그룹, 도장 더미).
  통과
- [x] 6C7. godot@b7730c1. `tests/run.sh` — `--import` clean 후 스크립트 5종 순차 실행,
  `WARNING:|ERROR:|SCRIPT ERROR:|USER ERROR:` 중 allowlist(`PagedAllocator`/`Leaked instance`/
  `ObjectDB … leaked`/`RID allocations`/`servers/rendering`/`core/object|io/resource` 등 헤드리스
  더미 렌더러 종료 노이즈) 밖 매치 시 비정상 종료. allowlist 기준선 확립. 게이트 green
  (실패 0 / 경고 0, ~30s).

### 6D. 문서 마감 (`motion-lab-wiki`, 코드 머지 후 · 전부 제자리 편집)

- [x] 6D1. architecture — `arch-test-harness` 재작성(스크립트 5종 + `run.sh` 게이트 + golden,
  "17 하드코딩" 제약 폐기), `arch-zone-system`(`ZoneManifest` 정본 + district + 제약),
  `arch-animation-tree`(`ActionAnim` → `ActionA`/`ActionB`/`ActionMix`), `arch-clip-inspector`
  신설, `architecture-index` 행 추가
- [x] 6D2. requirements — `req-validation` FR-ML-072~075(6D-0c), `req-interaction-zones`
  (개요·FR-060/061·제약을 `ZoneManifest`+district 기준으로), `requirements-index`
- [x] 6D3. 통합 스냅샷 — `motion-lab-architecture.md`(animation-tree/zone-system/test-harness/
  clip-inspector/ADR 표), `motion-lab-requirements.md`(자동 검증·상호작용 구역 절)
- [x] 6D4. `setup/motion-lab-setup.md` 실제화(빌드 3스크립트·`run.sh`·인스펙터), placeholder
  `git rm`, 프로젝트 `CLAUDE.md` 경로 갱신
- [x] 6D5. `glossary`(클립 인스펙터·`ClipProbe`·`ZoneManifest`·골든 스냅샷·루프 이음매·district),
  `Home.md`(setup 링크 + 갱신 규칙 절을 제자리 편집 원칙으로 재작성), `plan-index`/`plan-overview`
  stale 참조 정리 (`_archive`, `mannequin_f` 트리)
- [x] 6D6. `plan-index`·`motion-lab-plan.md`·`plan-overview` + 이 문서 확정
- [x] 6D7. `progress.md` 대응 `[x]` + `godot@1b5593b` — [PR #10](https://github.com/align-seongjun/motion-lab-godot/pull/10) 머지 후 최종화. 확인 `[ ]`(사용자 육안 패스)은 잔존

## 완료 기준

`bash godot-test/tests/run.sh` 종료 코드 0 + 캡처 로그에 allowlist 밖 WARNING/ERROR 없음
(= 골든패스 fails 0, 클립 85개(−`Rest_Pose`) 전부 재생+변형·rig 무결·golden 일치,
매니페스트 ↔ 씬 1:1, 인스펙터 스모크 통과) — **자동분 충족(~31s)**.
남은 것: 사용자 육안 패스(인스펙터로 86 클립 순람 + 재설계 세트장 순회) + 위키 활성 문서
정합성(현행 arch/req/index/스냅샷에 "== 17 하드코딩"/"단일 `ActionAnim`"/"_archive로 이동"
서술이 남지 않음 — ADR-001~005·완료된 Phase 문서·progress 변경 로그의 역사적 언급은 보존) +
godot 브랜치 PR·머지 → `progress.md` 대응 `[x]`.

이음매·`max_bone_pos` 리포트가 드러낸 클립 품질 이슈는 golden으로 잠근 뒤 "하나씩 고치자"
단계에서 다룬다(범위 내 완료 판정 대상 아님 — 측정·회귀 잠금까지가 Phase 6).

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
