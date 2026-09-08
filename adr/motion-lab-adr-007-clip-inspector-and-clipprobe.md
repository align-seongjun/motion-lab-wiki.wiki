# ADR-007: 전용 클립 인스펙터 씬 + 공유 `ClipProbe`

> 최초 작성일: 2026-09-03
> 상태: Accepted
>
> 개정 (2026-09-08, [ADR-010](motion-lab-adr-010-opt-in-capability-modules)):
> `ClipProbe.controller_src()`의 커버리지 스캔 루트가 `res://scenes/player` 하나에서
> `["res://scenes/player", "res://addons/motion_lab"]`로 넓어진다 — 컨트롤러가 애드온
> 모듈로 옮겨가도 클립 리터럴이 커버리지 blob에 계속 잡히도록. `ClipProbe` 측정 로직과
> 클립 인스펙터 씬은 불변.

## 배경

검증 플레이그라운드는 `quaternius`(82) + `m2m`(4) 클립을 **캐릭터 컨트롤러 안에서**
굴려 본다 — 스탠스 블렌드, OneShot, `ActionA`/`ActionB` 크로스페이드를 거친 결과만
관찰된다. Phase 5 D2 육안 확인이 부족했던 지점이 여기다: 개별 클립이 리타겟 없이
제대로 재생되는지, deform 66본이 메시를 올바르게 변형하는지, 루프 클립의 시작-끝이
이어지는지를 **가공 없이 하나씩** 볼 방법이 없었다.

또 자동 커버리지 검사(FR-ML-072)는 `player.gd`/`anim_set.gd` **소스 텍스트**에 클립
문자열이 있는지만 본다 — "이름은 맞는데 실제로는 안 움직이는" 회귀는 골든패스의
표본 포즈 비교(20본)에만 걸리고, 82+4 클립 전량에 대한 재생·변형 확인은 없다.

## 결정

두 가지를 신설한다.

1. **`scenes/inspector/clip_probe.gd`** (`class_name ClipProbe extends RefCounted`) —
   헤드리스 안전한 클립 열거·측정 유틸.
   - `static func all_clips(anim) -> PackedStringArray` — `AnimationPlayer`의 모든
     라이브러리를 순회해 `"lib/Clip"` 목록을 만든다(정렬, `m2m/Rest_Pose` 필터는 여기
     한 곳). `.glb`에 클립이 추가되면 자동으로 잡힌다.
   - `func measure(clip) -> Dictionary` — 빈 `AnimationPlayer`로 클립을 1/30s 고정
     스텝 재생하며 66본 쿼터니언을 스냅샷해 `length`/`frames`/`loop_mode`/`moved`/
     `max_frame_delta_deg`/`mean_frame_delta_deg`/`loop_seam_deg`/`bone_travel`/
     `finite_ok`/`bone_count`를 낸다.

2. **`scenes/inspector/clip_inspector.tscn`** — 마네킹 + 빈 `AnimationPlayer`(두
   라이브러리, `dummy.gd`의 로드 패턴 재사용)만 둔 전용 씬. 클립을 **블렌드 트리 없이
   raw로** 재생하고, `ClipProbe` 측정값을 화면에 표시하며, `ImmediateMesh`로 본 축·스틱
   피겨·궤적을 그린다(GL Compatibility). 입력은 가산 `clip_*` 그룹(prev/next, 일시정지,
   프레임 스크럽, 슬로우모션, loop 토글).

`clip_inspector`는 **컨트롤러를 건드리지 않는다** — `player.gd`/`anim_set.gd`에 의존하지
않고, `ClipProbe`만 공유한다. 인터랙티브 씬과 클립 단위 테스트(`tests/test_clips.gd`)가
**같은 `ClipProbe.all_clips`/`measure`**를 쓰므로, "존재하는 클립"과 "측정값"에 대해
둘이 어긋날 수 없다.

### 부수 결정

- **`application/run/main_scene`은 `playground.tscn` 그대로.** 인스펙터는 씬 경로
  직접 실행(`Godot --path . res://scenes/inspector/clip_inspector.tscn`) 또는
  `hud.gd`의 `F1`(`change_scene_to_file` 왕복)로 연다. 인스펙터는 종료 시 자기가 바꾼
  `loop_mode`를 복원한다(공유 `Animation` 리소스이므로).
- **회귀 스냅샷** — `ClipProbe.measure` 결과를 `tests/golden/clip_metrics.json`
  (커밋됨)에 현재값 + 허용오차로 고정한다. 이후 `.glb` 재빌드가 클립/리그를 조용히
  바꾸면 diff로 드러난다. `--update-golden` / `MOTIONLAB_UPDATE_GOLDEN=1`로 재생성.
- **경고 게이트** — `tests/run.sh`가 `--import` + `run_all.gd`의 stdout/stderr를 잡아
  `^(WARNING|ERROR|SCRIPT ERROR|USER ERROR)` allowlist 밖 매치 시 비정상 종료한다.
  "실패 0"에 더해 "경고 0"을 완료 기준으로 강제한다.
- **커버리지 격상** — FR-ML-072의 "소스 텍스트에 문자열이 있나"를, `ClipProbe.all_clips`가
  런타임에 연 클립 전량을 실제 재생·변형 확인하는 것으로 바꾼다(소스 grep은 보조망으로
  유지, 라이브 목록과 교차 확인).

## 근거

- 클립 품질·리그 무결성은 **가공 전** 클립을 봐야 판별된다 — 블렌드 트리를 거친
  플레이그라운드로는 원인 분리가 안 된다.
- `ClipProbe`를 인스펙터와 테스트가 공유해, 육안 확인과 헤드리스 검증이 같은 정의를
  쓴다("죽은 에셋 0" 원칙과 정합).
- 전용 씬이라 `playground.tscn`·`player.gd`·`test_playground.gd`의 강결합을 전혀
  건드리지 않는다 — [Phase 7](motion-lab-plan-phase-6)의 컨트롤러 리팩터와 독립.
- 별도 `main_scene`을 두지 않아 기존 실행 흐름(F6, 헤드리스 골든패스)이 그대로다.

## 트레이드오프

- 순수 신규 표면(씬 1개 + 스크립트 2개 + `clip_*` 입력 액션 + `golden/` 디렉토리) —
  게임플레이 가치는 없고 검증 전용이다. `godot-test`를 "컨트롤러 쇼케이스"로만 보면
  범위 확장이다(이 프로젝트는 검증이 존재 이유이므로 수용).
- 인스펙터의 입력·오버레이 코드는 자동 검증 대상이 아니다(`hud.gd`와 같은 방침) —
  `test_clip_inspector.gd`는 부팅·열거 스모크까지만.
- 86 클립을 헤드리스로 스텝하면 `test_clips.gd` 실행이 수분 늘어난다 — 별도 스크립트로
  분리해 `test_playground.gd` 속도는 지킨다.
- 공유 `Animation` 리소스의 `loop_mode`를 in-process에서 바꾸므로, 인스펙터 종료 시
  복원(또는 라이브러리 `duplicate()`)을 빠뜨리면 같은 세션의 플레이그라운드에 샌다.
- GL Compatibility는 런타임 스켈레톤 기즈모가 없어 `ImmediateMesh` + unshaded 재질로
  직접 그린다 — 라인 폭 1px 제약이 있어 축이 가늘게 보인다(dev 도구 수준 감수).

## 번복 조건

- 인스펙터에 블렌드 트리를 거친 "재생 감" 모드까지 필요해지면(현재는 raw 재생 전용),
  플레이그라운드 안의 디버그 모드로 흡수할지 재검토한다.
- `clip_metrics.json` golden이 `.glb` 재빌드마다 대량으로 흔들려 관리 비용이 커지면,
  고정 대상을 이음매·`bone_count`·`finite_ok` 같은 안정 지표로 좁힌다.
