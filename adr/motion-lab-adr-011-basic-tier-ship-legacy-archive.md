# ADR-011: basic tier만 정착시키고 이전 검증 레이어 + 모놀리식을 `_legacy/`로 아카이브 (ADR-010 롤아웃 전략 대체)

> 최초 작성일: 2026-09-08
> 상태: Accepted
> 용어: "basic tier" 는 [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 로 "basic 프리셋" — 결정은 그대로.
>
> [ADR-010](motion-lab-adr-010-opt-in-capability-modules)의 **모듈 시스템·중립 공유
> 레이어·basic tier 정의·애드온 추출은 그대로 계승**한다. 이 ADR이 대체하는 것은
> ADR-010의 **롤아웃 전략뿐**이다 — strangler(Stage A–G), 스테이지별 마일스톤,
> G6 상속 씬 스왑, G8 모놀리식 `git rm` 게이트.

## 배경

[Phase 9 Stage A](plan/phase-9/motion-lab-plan-phase-9.md)가 머지되어(godot `main@5a3bca6`,
[PR #62](https://github.com/align-seongjun/motion-lab-godot/pull/62)) `res://addons/motion_lab/`에
**basic tier**(공유 코어 + 중립 레이어 + `LocomotionModule` + `player_basic.tscn` + 벤더
`.glb` + 스모크/격리/에셋 테스트 3종)가 자립·export 가능한 상태로 섰다.

ADR-010은 여기서 Stage B–G로 `JumpModule` → `ParkourModule` → `InteractionModule` →
`CombatModule` → `StanceModule` → `SwimModule`/`EmoteModule`를 스테이지마다 하나씩 포팅하고,
그동안 모놀리식 `scenes/player/`(11파일 1582줄) + Phase 6/8 검증 레이어
(`playground.tscn` · `training/` 5종 + hub · `inspector/` 클립 툴 · `stage/` ZoneManifest)를
**바이트 그대로** 유지하다가 G6에서 `scenes/player/player.tscn`을 애드온 씬 상속으로 스왑,
G8에서 모놀리식을 삭제하도록 설계했다.

그러나:

- **최종 게임의 장르·플랫폼이 미정**이다([프로젝트 개요](motion-lab-requirements)). 다운스트림이
  파쿠르·전투·12스탠스·구역 상호작용을 원할지 알 수 없는 상태에서 8모듈을 전부 미리
  포팅하고 그 회귀 스위트를 유지하는 비용은 "재사용 가능한 기반"이라는 존재 이유보다
  **지금은** 크다. basic이 자립·export 되면 그게 현재 필요한 재사용 기반의 실질이다.
- strangler의 목적은 *"살아 있는 컨트롤러를 in-place로 뜯지 않는다"* 였다. 모놀리식을
  통째로 `_legacy/`로 얼려버리면 그 위험 자체가 사라진다 — 스테이지별 롤백 장치가
  필요 없어진다.
- Phase 6/8 검증 레이어는 `scenes/player/player.tscn`에 결합돼 있어(예: `test_playground.gd`,
  `test_stage.gd`, `test_training_grounds.gd`가 `playground.tscn`/`training_ground.tscn`을
  인스턴스) basic 전용 세계에서는 유지 부채다. basic tier는 표면이 작아 **최소 훈련장 씬
  하나**로 충분히 검증된다.

## 결정

### 1. 이전 작업 전부 `scenes/_legacy/`로 아카이브 — 참고용 동결

`git mv`로 다음을 `scenes/_legacy/` 아래로 옮긴다:

| 이동 | 원래 위치 | 성격 |
|------|-----------|------|
| 모놀리식 컨트롤러 11파일 | `scenes/player/` | Phase 7 / ADR-008. B–G 포팅 원본 소스 |
| 검증 세트장 | `scenes/playground.tscn` · `scenes/stage/` | Phase 6 / ADR-006 |
| 클립 인스펙터 툴 | `scenes/inspector/` | Phase 6 / ADR-007 |
| 훈련장 씬 | `scenes/training/` (5 + hub) | Phase 8 / ADR-009 |
| HUD | `scenes/ui/` | Phase 2~ |
| 결합 테스트 | `tests/test_playground.gd` · `tests/test_stage.gd` · `tests/test_training_grounds.gd` · `tests/test_clips.gd` · `tests/test_clip_probe_smoke.gd` · `tests/test_clip_inspector.gd` | 위 씬/툴에 의존 |
| 골든 | `tests/golden/clip_metrics.json` | `test_playground` 회귀 기준 |

`scenes/_legacy/README.md`가 "무엇이 왜 여기 있는지 + 어느 Phase/ADR 산출물인지 +
B–G 포팅 시 여기서 소스를 가져온다"를 인덱스한다.

**`_legacy/`는 컴파일 정합성을 보장하지 않는다.** 애드온 자립성이 우선이며, `_legacy/`
스크립트가 파싱 에러를 내도 `run.sh` 게이트·export·에디터 기동에 영향이 없도록
(아래 2·3) 격리한다. 내부 상대 참조는 이동에 맞춰 한 번 정리하되, 이후 유지보수 대상이
아니다.

### 2. 검증 레이어를 basic 전용으로 교체

- **새 `scenes/training_basic.tscn`** — 평지 + 낮은 계단(step-up ≤ 0.65m 확인) + 경사 +
  step-up이 거부돼야 하는 높은 벽 + 환경/조명. `addons/motion_lab/scenes/player_basic.tscn`
  인스턴스. `project.godot`의 `run/main_scene`을 이것으로.
- **새 `tests/test_training_basic.gd`** — 헤드리스: 전진 시 이동 / ≤ 0.65m 계단 오름 /
  높은 벽 못 오름 / `blend_position`이 속도 반영. `run.sh`에 등록.
- `run.sh` `TESTS` 배열은 Stage A 3종(`test_motion_lab_assets` · `test_basic_player` ·
  `test_module_isolation`) + `test_training_basic` **4개로 축소**.
- `ClipProbe`(→ `_legacy/inspector/`)와 커버리지 blob은 `_legacy/`에서만 참조.

### 3. Stage B–G 통합 포팅 취소 → on-demand 후속으로 재정의

`JumpModule` 이하 8모듈의 포팅은 **다운스트림 게임의 실제 수요가 확정된 시점에**,
`_legacy/scenes/player/`를 소스로 개별 진행한다. 그 시점의 요구사항으로 모듈 경계·검증
씬을 새로 잡는 편이, 지금 장르 미정 상태에서 미리 다 포팅해 두는 것보다 낫다.
이 후속 작업은 ADR-011 범위 안이며 **새 ADR을 요구하지 않는다** — 단, 여러 능력을
동시에 요구하는 다운스트림이 다수로 확인되면 B–G 통합 포팅 재개를 재검토한다(번복 조건).

`player_full.tscn`, 상속 씬 스왑(G6), 모놀리식 은퇴 게이트(G8), 스테이지별 마일스톤은
폐기한다.

## 근거

- **재사용의 실질은 "basic이 자립·export 됨"** — 다운스트림이 필요한 것만 얹는 구조에서
  basic tier가 서는 것 자체가 산출물이다. 나머지 모듈은 순수 가산이므로 언제 해도 된다.
- **얼리면 strangler가 불필요** — 모놀리식을 in-place로 두고 옆에 새 세계를 세우는
  이유는 "살아 있는 것을 안 건드린다"였다. `_legacy/`로 통째 격리 = 그 목적 달성 +
  스테이지별 롤백 장치 제거.
- **basic 검증에 Phase 6/8 레이어가 과하다** — 훈련장 5종·ZoneManifest·클립 인스펙터는
  파쿠르·전투·스탠스·구역을 밟기 위한 코스다. basic은 평지+계단+경사+벽이면 전부 밟힌다.
- **장르 미정 = 조기 포팅은 투기** — 요구사항 없이 만든 8모듈은 다운스트림이 실제로
  원하는 것과 어긋날 공산이 크고, 어긋난 것을 유지·검증하는 비용만 남는다.

## 트레이드오프

- **B–G 포팅을 미루면 `_legacy/` 소스가 낡는다** — 나중에 포팅할 때 참조 비용이 커진다.
  수용: 그 시점의 신선한 요구사항으로 재설계하는 편이 낫고, 모놀리식은 Phase 7에서 이미
  안정화돼 크게 흔들리지 않는다.
- **`test_playground.gd`의 광범위한 골든패스 커버리지를 현재 게이트에서 잃는다**
  (`clip_metrics.json` 회귀 포함). basic tier는 표면이 작아 `test_basic_player.gd` +
  `test_training_basic.gd`로 충분하다. 클립 커버리지 감사가 필요하면 `_legacy/`에서 돌린다.
- **ADR-006/007/009 산출물이 현재 빌드에서 비활성** — Superseded는 아니다(결정 자체는
  유효하고 자산은 `_legacy/`에 보존). adr-index에 **Dormant**로 표기하고, 해당 능력을
  포팅할 때 다시 활성화한다.
- **`_legacy/`에 파싱 에러가 남을 수 있다** — 에디터에서 `_legacy/`를 열면 스크립트
  에러가 보일 수 있다. `run.sh`·export·`main_scene` 기동 경로에서 격리돼 게이트에는
  영향 없음을 전제로 수용.

## ADR 관계

- **[ADR-010](motion-lab-adr-010-opt-in-capability-modules)**: 롤아웃 전략(strangler,
  Stage A–G, 스테이지별 마일스톤, G6 상속 씬 스왑, G8 `git rm`) **부분만 대체**. 모듈
  시스템, 중립 공유 레이어(`PlayerBlackboard`/`PlayerConfig`/라우터), `class_name` 결합
  차단, 입력·leave-ground seam, basic tier 정의, `res://addons/motion_lab/` 애드온 추출은
  **계승·유효**. ADR-010이 대체한 [ADR-008](motion-lab-adr-008-player-state-machine)도
  Superseded 상태 유지.
- **[ADR-006](motion-lab-adr-006-data-driven-zone-manifest) ·
  [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) ·
  [ADR-009](motion-lab-adr-009-training-ground-scene-split)**: 산출물이 `scenes/_legacy/`로
  이동해 현재 빌드에서 **Dormant**. 결정은 유효하며, 해당 능력 포팅 시 재활성화.
- **[ADR-001](motion-lab-adr-001-single-oneshot-action-node)**: 불변(Accepted 유지).

## 번복 조건

- 파쿠르/전투/수영 등 특정 능력을 다운스트림이 요구하면, 그 모듈을 `_legacy/` 소스에서
  포팅한다 — ADR-011 범위 내 후속 작업(새 ADR 불필요).
- 여러 능력을 동시에 요구하는 다운스트림이 다수로 확인되면 B–G 통합 포팅 재개 +
  Phase 6/8 검증 레이어 재활성화를 재검토한다.
- `_legacy/` 격리가 `run.sh`·export를 실제로 오염시키면(파싱 에러가 게이트로 샘) 격리
  방식을 재설계한다(별도 디렉토리 제외 설정, 또는 `_legacy/` 스크립트 확장자 변경).
