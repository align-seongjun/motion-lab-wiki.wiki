# 헤드리스 테스트 하네스

> [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로 게이트가 basic tier
> 로 축소됐다. 현행 `run.sh` 게이트 7종: `test_state_machine` · `test_basic_player` ·
> `test_module_isolation` · `test_training_basic` · `test_camera_rig`(Phase 11) ·
> `test_bundle_parity`([ADR-016]) · `test_interaction`([ADR-017] — 모듈 없으면 basic 그대로 +
> E → 단발 클립 골든패스). 반입 계약은 `tests/verify_addon_import.sh`(#96, 상호작용 포함). 아래에 서술된 골든패스·클립·매니페스트·훈련장
> 테스트와 `tests/golden/clip_metrics.json`은 `tests/_legacy/`로 아카이브 — 능력 모듈
> 포팅 시 참조하며, 그 서술은 `_legacy/` 코드 기준이다.

## 개요
`godot-test/tests/`의 스크립트들은 Godot의 `SceneTree` 스크립트 모드로 도는 순수 GDScript 검증이다. 별도 테스트 프레임워크(GUT 등) 없이 씬을 조작하고 결과를 단언한다. `tests/run.sh`가 전부를 묶어 실행하고 실패·경고를 게이트한다.

## 스크립트 구성

| 스크립트 | 역할 | FR |
|---|---|---|
| `tests/test_playground.gd` | 골든패스 통합 순회 — 세트장 전체를 자동 조작 | FR-ML-070 / 071 |
| `tests/test_clips.gd` | 클립 단위 — 두 라이브러리 전 클립을 raw 재생·측정 | FR-ML-072 / 073 / 074 / 075 |
| `tests/test_stage.gd` | `playground.tscn` ↔ 매니페스트 1:1 정합 | FR-ML-060 / 061 뒷받침 |
| `tests/test_training_grounds.gd` | 훈련장 6씬(hub 포함) 부팅 + 존 파티션 | FR-ML-060 / 061 뒷받침 |
| `tests/test_clip_inspector.gd` | 클립 인스펙터 씬 부팅·열거 스모크 | — |
| `tests/test_clip_probe_smoke.gd` | `ClipProbe` 열거·측정 스모크 | — |
| `tests/run.sh` | `--import` + 위 전부 순차 실행 + 경고 게이트 | FR-ML-075 |

## 훈련장 파티션(`test_training_grounds.gd`)

`ZoneManifest.ground_ids()`를 순회해 각 훈련장 씬(`scenes/training/*.tscn`, hub 포함)을 부팅하고 단언한다([motion-lab-adr-009-training-ground-scene-split](motion-lab-adr-009-training-ground-scene-split)):
- 단독 그라운드 평면 + `Player`/`HUD`, 스폰·`GROUND_ANCHORS`(로컬 훅) 아래 바닥.
- 존별 소속(`zones_for`)·아래 바닥, `pushable`(locomotion)·`cart`(props) 그룹, `combat` 더미 `play_hit`, hub 포털 수 == 훈련장 수.
- **파티션**: 훈련장들이 세운 존 id의 합집합 == `ZoneManifest.ids()`(17), 훈련장 간 중복 없음.

## 골든패스(`test_playground.gd`)

- `_run()`이 전체 시나리오를 순서대로 수행하는 단일 진입점 — 씬 로드 → 스켈레톤 확보 → 이동 → 스탠스 전환 → 감정표현/전투/구르기 → 점프/낙하/착지 → 구역 순회 → 물/트램폴린 → 파쿠르 → 웅크리기/슬라이드 → 스탠스별 콤보 → 더미 피격 → 애니메이션 커버리지.
- `_check(label, ok, detail)`이 개별 단언을 기록하고 실패 시 `fails`를 증가시킨다. 마지막에 `quit(1 if fails > 0 else 0)`.
- `_step(n)`으로 물리 프레임을 진행, `_tap(action)`으로 입력을 한 프레임 눌렀다 뗀다.
- `_pose()`가 본 회전 스냅샷을 뜨고 전후 비교로 "애니메이션이 실제로 뼈를 움직였는가"를 본다.
- 구역 개수·id·파쿠르/도장 텔레포트 좌표는 `ZoneManifest`(`ZONES`/`ANCHORS`)에서 읽는다 — `playground.tscn` 배치를 재조정해도 매직 넘버·오프셋이 어긋나지 않는다([motion-lab-adr-006-data-driven-zone-manifest](motion-lab-adr-006-data-driven-zone-manifest)). 훈련장 씬은 로컬 좌표라 별도 `GROUND_ANCHORS`를 쓴다([motion-lab-adr-009-training-ground-scene-split](motion-lab-adr-009-training-ground-scene-split)).

## 클립 단위(`test_clips.gd`)

`ClipProbe`(`scenes/inspector/clip_probe.gd`, 인스펙터 씬과 공유)로 두 라이브러리에서 런타임 열거한 전 클립(−`m2m/Rest_Pose`)을 빈 `AnimationPlayer`에 raw로 얹어 1/30초 스텝 재생하며 잰다:

- **재생·변형 + rig 무결성**(FR-ML-073): 시작 대비 중간 포즈가 달라지는가(`Pistol_Aim_*` 정적 홀드는 제외), 66본 전부 유한한가, 본 로컬 포즈 위치 크기가 한계 미만인가.
- **배선 커버리지**(FR-ML-072): 열거한 클립이 `player.gd`/`anim_set.gd` 소스나 `AnimSet.loop_clips()`에 있는가 — 소스 텍스트 grep이 아니라 라이브 클립 목록이 기준.
- **루프 이음매**(FR-ML-074): `anim_set.gd`가 `LOOP_LINEAR`로 강제하는 클립의 시작-끝 포즈 차(`loop_seam_deg`). **현재는 리포트만** — 임계값 확정·재튜닝은 후속(감 조정)이고, golden이 값을 회귀 잠근다.
- **회귀 스냅샷**(FR-ML-075): 측정값을 커밋된 `tests/golden/clip_metrics.json`과 허용오차 내 대조. `--update-golden` / `MOTIONLAB_UPDATE_GOLDEN=1`로만 재생성.

## 게이트(`run.sh`)

`--import`(un-allowlisted `WARNING`/`ERROR` 스캔) 후 각 테스트를 순서대로 돌려, `실패 N건`(N>0)·비정상 종료·allowlist 밖 `WARNING:`/`ERROR:`/`SCRIPT ERROR:`/`USER ERROR:`가 하나라도 있으면 비정상 종료한다. allowlist는 헤드리스 더미 렌더러가 종료 시 내는 무해한 정리 노이즈 몇 줄뿐. "실패 0 / 경고 0"이 완료 기준이다. (에디터를 열어둔 채 돌리면 `--import`가 락 경합으로 멈출 수 있으니 게이트용으로는 에디터를 닫는다.)

## 설계 결정
**왜 유닛 테스트가 아니라 골든패스 통합 테스트인가**: 이 프로젝트의 리스크는 개별 함수 로직보다 "애니메이션 이름 오타", "트리 배선 실수", "구역 메타데이터 누락"처럼 여러 컴포넌트가 맞물려야 드러나는 종류다. 세트장 전체를 한 번에 순회하는 통합 테스트가 이런 회귀를 잘 잡는다([motion-lab-req-validation](motion-lab-req-validation)).

**왜 `run_all.gd`(GDScript 러너)가 아니라 셸 집계인가**: `run.sh`가 이미 단일 종료 코드를 주고, 스크립트마다 별도 프로세스라 한쪽이 죽어도 나머지가 돈다. GDScript로 여러 `SceneTree`를 한 프로세스에서 순차 실행하는 추상화를 따로 두지 않는다.

## 제약
- 골든패스·클립 테스트는 관측 가능한 결과(스켈레톤 포즈, `_action` 클립명, 구역 id, `ClipProbe` 측정값)에만 단언하고 `player.gd`의 사설 필드에 새로 결합하지 않는다 — [Phase 7](motion-lab-plan-phase-6)의 컨트롤러 FSM 분해 때 이 테스트들이 회귀 안전망이 되어야 하기 때문이다.
- 클립 테스트는 85 클립을 헤드리스로 스텝해 실행이 수 초~수십 초 늘어난다 — `test_playground.gd`와 별도 스크립트로 둔다.
