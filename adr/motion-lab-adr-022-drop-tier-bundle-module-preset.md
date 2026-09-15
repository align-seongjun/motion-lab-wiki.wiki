# ADR-022: "tier" 를 폐기한다 — 세 층위는 번들(모듈별 클립 묶음) · 모듈(능력) · 프리셋(능력 조합 씬)

> 최초 작성일: 2026-09-12
> 상태: Accepted — 구현 완료 2026-09-15 (blender [#18](https://github.com/align-seongjun/motion-lab-blender/pull/18) · godot [#161](https://github.com/align-seongjun/motion-lab-godot/pull/161) 머지, 애드온 `v0.2.0` 릴리스, 살아있는 위키 문서 치환 [#160](https://github.com/align-seongjun/motion-lab-godot/issues/160)).
> 개정 대상(문구만, 결정은 유지): [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) "tier별 번들"
> → "모듈별 번들", `basic.glb` → `locomotion.glb`; [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)·
> [ADR-012](motion-lab-adr-012-basic-tier-wheelchair-no-step-up) 의 "basic tier" → "basic 프리셋";
> [ADR-021](motion-lab-adr-021-addon-subtree-release-channel) 결정 5 "tier 는 브랜치가 아니다" → "프리셋은
> 브랜치가 아니다". ADR·Phase 계획·`progress.md` 로그는 불변이라 옛 문구가 남는다 — 아래 대응표로 읽는다.

## 배경

"tier" 가 프로젝트 안에서 두 뜻으로 쓰이고 있었다.

1. [ADR-010]/[ADR-011]/[ADR-012] — **능력 수준**: "basic tier" = 모듈 0개로 출하하는 휠체어 모델.
2. [ADR-016] — **클립 묶음**: `jump.glb` 같은 `.glb` 하나 = `AnimationLibrary` 키 하나, `clips.py` `TIERS`.

ADR-016 시점엔 번들 = 모듈 = "tier" 가 1:1 이라 충돌이 드러나지 않았다. 2026-09-12 애드온 v0.1.0
릴리스 뒤 "basic 위에 StepUp + Jump + Crouch 를 섞으면 지형에 어느 정도 대응하는 새 수준이 생기는 것
아니냐" 는 질문에서 **세 번째 층위(능력의 조합)** 가 이름도 파일 형태도 없다는 것이 드러났고, 같은 단어
"tier" 가 1 과 2 를 오가며 그 층위까지 가리키려 해서 혼동이 됐다. 사용자 결정: **단어 자체를 없앤다.**

## 결정

### 1. 세 층위의 이름

| 층위 | 이름 | 식별자 | 파일 형태 |
|---|---|---|---|
| 클립 묶음 | **번들** | **모듈 이름** — `locomotion`·`interaction`·`jump`·`crouch` | `addons/motion_lab/assets/<모듈>.glb`, 라이브러리 키 = 모듈 이름, 참조 `<모듈>/<클립>` |
| 능력 하나 | **모듈** | `LocomotionModule`·`JumpModule` … (변화 없음) | `modules/<name>_module.gd` + 자기 번들(+ 상태 스크립트) |
| 능력의 조합 | **프리셋** | `basic`(모듈 0) · 앞으로 `terrain` 등 | `scenes/player_<프리셋>.tscn` — `player_basic.tscn` 상속 + `Modules` 자식(순서 규약 내장) |

"tier" 는 코드 식별자·주석·README·살아있는 위키 문서에서 전부 걷어낸다. 옛 문서의 대응:
"tier 번들" → 번들, "basic tier" → basic 프리셋, "tier 는 브랜치가 아니다" → 프리셋은 브랜치가 아니다.

### 2. 번들 이름 = 모듈 이름 — `basic.glb` 는 `locomotion.glb` 로

유일한 예외였던 `basic.glb`(번들인데 수준 이름을 달고 있었다)를 `locomotion.glb`(키 `locomotion`,
참조 `locomotion/Walk`)로 개명한다. 그래야 "basic" 이 프리셋 이름으로만 남는다. `clips.py` 의
`TIERS` → `BUNDLES`, `build-bundle.py -- <모듈>`. 다른 세 번들은 이미 모듈 이름이라 그대로.

소비자에겐 **breaking** 이다(`basic/…` 참조·`basic.glb` 경로) → 애드온 **v0.2.0**. 2026-09-12 현재
소비자 0 이라 지금이 가장 싸다 — 이후엔 이런 개명을 하지 않는다.

### 3. 프리셋 = 씬. 호환 단위가 아니다

- 프리셋은 `player_basic.tscn` 을 상속해 `Modules` 밑에 모듈을 올바른 순서로 붙여 둔 씬이다. 코드 0,
  번들 0. `basic` 은 "모듈 0개 프리셋" 이고 `player_basic.tscn` 이름은 유지한다.
- opt-in 은 그대로다 — 프리셋에서 노드를 빼도 되고, basic 에 직접 붙여 자기 조합을 만들어도 된다.
  프리셋은 "검증된 조합 + 자식 순서" 를 제공하는 편의이지 버전·호환의 단위가 아니다(버전은 [ADR-021]
  대로 애드온 전체 하나).
- 프리셋 검증 씬은 모듈 검증 씬(basic + 그 모듈만, [가이드라인](motion-lab-guide-module-scenes))과 별개
  종류다. 첫 프리셋 후보는 `terrain`(StepUp + Jump + Crouch) — [godot #133](https://github.com/align-seongjun/motion-lab-godot/issues/133)
  복합 검증 씬이 그 자리이나, 이 ADR 의 범위는 용어·개명까지이고 프리셋 씬 자체는 별도 결정이다.

### 4. 문서 갱신 범위

- **치환**(살아있는 문서): 용어 사전 · `setup/` · `requirements/` · `architecture/` 세분화 + 통합 스냅샷 ·
  `plan-index` · 애드온 README · 코드 주석 · `plugin.cfg` 설명.
- **불변**(옛 문구 유지): ADR 전부 · `plan/phase-*` · `progress.md` 로그 행. ADR-011/012/016/021 은
  상태줄에 "용어는 [ADR-022]" 한 구절만 붙인다. GitHub 이슈·마일스톤 제목은 이력이라 안 건드린다.

## 근거

- **층위마다 단어 하나.** 번들은 파일, 모듈은 코드, 프리셋은 씬 — 형태가 다르니 이름도 달라야 읽는
  사람이 파일 형태를 추론할 수 있다.
- **"프리셋"** 은 "수준(level)" 보다 정확하다 — 조합은 상하가 아니다(`terrain` 이 `basic` 의 상위가
  아니라 basic + 3 이고, 수영 프리셋과 지형 프리셋은 비교 불가). tier 가 암시하던 서열을 버린다.
- **번들 = 모듈 이름** 이면 [ADR-016] 의 "모듈이 자기 번들을 들고 온다" 가 이름에서 바로 보인다.

## 트레이드오프

- `basic/…` 참조 12곳(`anim_set.gd` STANCES)·씬·테스트·`test_bundle_parity` 행을 한 번에 치환하고
  번들을 재빌드한다 — 기계적이지만 한 커밋 단위로 게이트를 통과시켜야 한다.
- ADR 20건과 Phase 계획에 "tier" 가 남는다. 대응표 한 줄로 읽히지만, 옛 문서를 처음 보는 사람은 이
  ADR 을 먼저 만나야 한다 — 용어 사전의 "tier(폐기)" 항목이 그 입구다.

## 번복 조건

- 프리셋이 실제로 "서열" 을 갖게 되면(예: 상위 프리셋이 하위를 포함하는 것이 규칙이 되면) 그때 이름을
  재검토한다. 지금은 조합이 격자이지 사다리가 아니다.

## 관련

- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — 모듈(변화 없음)
- [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles) — 번들(문구 개정, 결정 유지)
- [ADR-021](motion-lab-adr-021-addon-subtree-release-channel) — 결정 5 문구 개정, v0.2.0 릴리스 채널
- [용어 사전](motion-lab-glossary) — 번들 · 모듈 · 프리셋 · tier(폐기)
