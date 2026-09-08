# ADR-013: `_legacy/` 아카이브 은퇴 — git 이력을 포팅 참조원으로 (ADR-011 아카이브 방식 대체)

> 최초 작성일: 2026-09-08
> 상태: Accepted
>
> [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)의 **아카이브 저장
> 방식만** 대체한다. "basic tier 만 정착시키고 나머지는 미룬다", B–G on-demand
> 포팅, `training_basic.tscn` 검증 교체, on-demand 후속에 새 ADR 불필요 — 이
> 방향은 그대로 유효하다. [ADR-010](motion-lab-adr-010-opt-in-capability-modules)
> 모듈 시스템, [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)
> 휠체어 모델 정의는 무영향.

## 배경

[ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)은 모놀리식 컨트롤러
(`scenes/player/` 11파일) + Phase 6/8 검증 레이어(`playground.tscn` · `stage/` ·
`inspector/` · `training/` 5+hub · `ui/`) + 결합 테스트 6종 + 골든을 `git mv` 로
`scenes/_legacy/` · `tests/_legacy/` 아래 **동결**하고, 능력 모듈 포팅 시
"여기를 참조해 `addons/motion_lab/{modules,states}/` 에 새로 작성"하도록 했다.

운영해 보니:

- **참조 전용인데 작업 트리를 차지한다.** ADR-011 스스로 "파일을 `_legacy/` 에서
  꺼내지 말고 **참조만** 해서 새로 작성한다"고 못박았다. 꺼내 쓰지 않는 코드라면
  git 이력이 정확히 그 역할을 한다 — `git show <커밋>:<경로>` 로 언제든 원문을 본다.
- **에디터 파싱 에러 노이즈.** ADR-011 이 감수하기로 한 트레이드오프("에디터에서
  `_legacy/` 를 열면 스크립트 에러가 보인다"). 4천 줄의 비활성 GDScript 가 트리에
  있는 한 계속 뜬다.
- **"동결이지만 트리에 있음" 이 어정쩡하다.** 유지보수 대상이 아니라면서 grep ·
  심볼 검색 · 리팩토링 도구의 사정권에는 남는다.

방향(basic 만 정착 + 능력은 on-demand)은 옳았다. 남은 선택은 참조 아카이브를
**작업 트리에 둘 것이냐 git 이력에 둘 것이냐** 뿐이다.

## 결정

### 1. `scenes/_legacy/` · `tests/_legacy/` 를 `git rm`

`git rm -r scenes/_legacy tests/_legacy`. 삭제 직전 상태는 **`motion-lab-godot`
커밋 `39cd69f`**([PR #77](https://github.com/align-seongjun/motion-lab-godot/pull/77)
머지)에 온전히 보존된다. 이 커밋이 **포팅 참조 앵커**다.

### 2. 포팅 참조 맵 — git 좌표

능력 모듈을 포팅할 때 원본은 아래에서 본다
(`git show 39cd69f:<경로>`, 또는 `git checkout 39cd69f -- <경로>` 후 참조):

| 그룹 | 앵커 경로 (`39cd69f:`) | 출처 | 용도 |
|------|----------------------|------|------|
| 모놀리식 컨트롤러 11파일 | `scenes/_legacy/player/` (`player.gd` + 상태 7 + `ledge_sensor`/`zone_interactor`/`combat`) | Phase 7 · [ADR-008](motion-lab-adr-008-player-state-machine) | Jump/Parkour/Interaction/Combat/Stance/Swim/Emote 포팅 소스, step-up `_try_step_up` |
| 검증 세트장 + `ZoneManifest` | `scenes/_legacy/playground.tscn` · `scenes/_legacy/stage/` | Phase 6 · [ADR-006](motion-lab-adr-006-data-driven-zone-manifest) | 구역 상호작용 포팅 시 데이터 주도 구역 테이블 |
| 클립 인스펙터 + `ClipProbe` | `scenes/_legacy/inspector/` | Phase 6 · [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) | 클립 커버리지 감사 재도입 |
| 훈련장 씬 5 + hub | `scenes/_legacy/training/` | Phase 8 · [ADR-009](motion-lab-adr-009-training-ground-scene-split) | 능력별 검증 씬 재도입 |
| HUD | `scenes/_legacy/ui/` | Phase 2~ | |
| 결합 테스트 6종 + 골든 | `tests/_legacy/*.gd` · `tests/_legacy/golden/clip_metrics.json` | Phase 6~8 | 위 씬/툴 회귀 |

`_legacy/` 내부 `res://` 경로는 ADR-011 이동 시점에 `res://scenes/_legacy/…` /
`res://tests/_legacy/golden/…` 로 재작성돼 있으므로, `39cd69f` 에서 꺼낸 파일은 그
상태 그대로다.

### 3. `_legacy/` 경로 참조를 git 좌표로 repoint

- `addons/motion_lab/core/{player_host,player_blackboard,anim_set}.gd` ·
  `states/locomotion_state.gd` · `addons/motion_lab/README.md` 의 "`_legacy/` 참조"
  문구 → "git 이력(`39cd69f`) 참조".
- `tests/run.sh` 의 제외 사유 주석: ADR-011 → ADR-013.
- 이 인덱스([adr-index](adr-index))의 ADR-006/007/009 Dormant 노트:
  "`scenes/_legacy/` 로 아카이브" → "git 이력(`39cd69f`)에 보존".
- **이전에 이 위키가 `scenes/_legacy/…` · `tests/_legacy/…` 로 가리키던 모든
  경로는 `git show 39cd69f:<경로>` 로 해석한다.** Dormant 아키텍처 문서
  (character-state-machine · clip-inspector · training-grounds · zone-system ·
  animation-tree · test-harness)의 개별 경로 문구 갱신은 후속 정리 과제로 남긴다
  (그 능력을 실제로 포팅할 때 해당 문서와 함께).

### 4. ADR-011 후속 조항 계승

능력 모듈의 on-demand 포팅은 **여전히 새 ADR 을 요구하지 않는다**
(ADR-011 결정 3). 바뀐 것은 소스 위치뿐이다.

## 근거

- **참조 아카이브의 정본은 git 이다.** 꺼내 쓰지 않고 보기만 하는 코드에 작업 트리
  슬롯을 줄 이유가 없다. `39cd69f` 라는 단일 앵커만 기억하면 전체가 복원된다.
- **트리가 활성 코드만 담아 정직해진다.** grep · 심볼 검색 · "이거 어디서 쓰지"
  가 전부 현재 빌드만 본다.
- **ADR-011 이 감수한 파싱 에러 노이즈가 사라진다** — 트레이드오프 하나를 무료로
  회수.
- **되돌리기 쉽다.** 다시 트리에 두고 싶으면
  `git checkout 39cd69f -- scenes/_legacy tests/_legacy` 한 줄이다.

## 트레이드오프

- **파일 브라우저로 훑어보기가 안 된다** — `git show` / `git checkout` 이 필요하다.
  수용: 포팅은 드물게 일어나고, 그때 앵커에서 한 번 꺼내 참조하면 된다. 상시 노출
  가치 < 트리 정직성.
- **앵커 커밋을 잊으면 찾기 번거롭다** — 이 ADR + `run.sh` 주석 + 애드온 doc 주석
  + 이 인덱스가 `39cd69f` 를 박아 둔다. `git log --all --oneline -- scenes/_legacy`
  로도 마지막 삭제 직전 커밋이 나온다.
- **Dormant 아키텍처 문서 6종에 죽은 `scenes/_legacy/` 경로가 당분간 남는다** —
  결정 3 의 blanket 해석 규칙으로 커버하고, 능력 포팅 시 해당 문서와 함께 정리.
- **`_legacy/` 소스가 계속 낡는다** — ADR-011 이 이미 수용한 트레이드오프. git
  이력에 있든 트리에 있든 동일하며, 포팅 시점의 신선한 요구사항으로 재설계하는
  편이 낫다는 판단도 그대로.

## ADR 관계

- **[ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)**: "이전 작업을
  `scenes/_legacy/` 로 아카이브(참고용 동결)" — 결정 1 의 **저장 위치만** 대체
  (작업 트리 → git 이력 `39cd69f`). "basic 만 정착 + B–G on-demand",
  `training_basic.tscn` 검증 교체(결정 2), on-demand 후속에 새 ADR 불필요(결정 3)는
  **계승·유효**.
- **[ADR-006](motion-lab-adr-006-data-driven-zone-manifest) ·
  [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe) ·
  [ADR-009](motion-lab-adr-009-training-ground-scene-split)**: 계속 **Dormant**.
  결정은 유효, 산출물 위치가 `scenes/_legacy/` → git 이력 `39cd69f` 로 이동.
- **[ADR-010](motion-lab-adr-010-opt-in-capability-modules) ·
  [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up)**: 무영향.
- **[ADR-001](motion-lab-adr-001-single-oneshot-action-node)**: 불변.

## 번복 조건

- 능력을 여러 개 동시에 포팅하게 돼 원본을 상시 곁에 두고 비교해야 하면,
  `git checkout 39cd69f -- scenes/_legacy tests/_legacy` 로 되살려 별도
  브랜치/디렉토리에서 참조한다(활성 트리 복귀는 아님).
- git 이력 참조가 실무에서 반복적으로 마찰을 일으키면(포팅이 예상보다 잦아짐)
  `_legacy/` 를 트리에 되돌리는 것을 재검토한다.
