# 자동 검증(헤드리스 골든패스 + 클립 단위 검사)

## 개요
`godot-test/tests/`의 스크립트들이 Godot을 `--headless`로 띄워 (1) 세트장(playground)
전체를 자동 조작하고, (2) `quaternius`·`m2m` 라이브러리의 클립을 하나씩 재생·측정하며,
(3) 세트장 구조가 [`ZoneManifest`](motion-lab-adr-006-data-driven-zone-manifest)와
일치하는지 확인한다. `tests/run.sh`가 이들을 묶어 실행하고 실패·경고를 게이트한다.

## 기능 요구사항

### FR-ML-070: 스켈레톤 포즈 변화 검증
- **우선순위**: P0
- **설명**: 애니메이션 재생이 실제로 스켈레톤 본 회전을 바꾸는지 확인한다(파라미터 이름만 맞고 실제로는 안 움직이는 회귀를 잡기 위함).
- **수용 기준**: 걷기 입력 후 본 포즈 스냅샷이 이전과 달라진다.

### FR-ML-071: 골든 패스 전체 순회
- **우선순위**: P0
- **설명**: 스탠스 12종 전환, 감정표현·전투·구르기 등 전역 키, 점프→낙하→착지, 상호작용 구역 전체(개수는 `ZoneManifest.ZONES`가 정본), 물/트램폴린 상태 전환, 파쿠르(매달리기→오르기), 웅크리기/슬라이드, 스탠스별 전투 콤보, 더미 피격까지 한 번의 headless 실행으로 순회한다. 구역·파쿠르·도장 텔레포트는 매직 오프셋이 아니라 `ZoneManifest.ANCHORS`를 참조한다.
- **수용 기준**: `Godot --headless --path . --script tests/test_playground.gd` 실행이 실패(`fails > 0`) 없이 종료 코드 0을 반환한다. 수집한 구역 id 집합이 `ZoneManifest.ZONES`의 id 집합과 정확히 일치한다.

### FR-ML-072: 애니메이션 전량 사용 커버리지
- **우선순위**: P1
- **설명**: `quaternius`·`m2m` 두 라이브러리의 모든 애니메이션이 캐릭터 컨트롤러 어딘가에서 쓰이는지 검사한다 — **죽은 에셋을 남기지 않는다**(`m2m/Rest_Pose` 기준 포즈 제외). 검사는 소스 텍스트 grep이 아니라 런타임에 `AnimationPlayer`의 라이브러리를 열거(`ClipProbe.all_clips`)해 얻은 클립 목록을 기준으로 하고, 각 클립이 `AnimSet.STANCES`의 포인트이거나 `player.gd`/`anim_set.gd`에서 참조되는지 대조한다(소스 grep은 보조망).
- **수용 기준**: 라이브러리에서 열거한 클립 중 컨트롤러가 참조하지 않는 것의 목록이 비어 있다.

### FR-ML-073: 클립별 재생·리그 무결성
- **우선순위**: P0
- **설명**: 라이브러리에서 열거한 모든 클립(−`m2m/Rest_Pose`)을 빈 `AnimationPlayer`로 재생하며, (a) 66본 전체 기준 시작 포즈와 중간 포즈가 달라지는지(실제로 재생·변형되는지), (b) 모든 본 쿼터니언이 유한하고 `bone_count == 66`인지, (c) 본 pose 위치 크기가 한계 미만인지(스키닝 폭발 방지)를 확인한다. 리타겟·rest 포즈 보정 없이 재생돼야 한다([FR-ML-001](motion-lab-req-character-rig)).
- **수용 기준**: 재생되지 않거나(포즈 불변), 유한하지 않거나, 본 수/스케일이 어긋나는 클립의 목록이 비어 있다.

### FR-ML-074: 루프 이음매 연속성
- **우선순위**: P1
- **설명**: `anim_set.gd`가 `LOOP_LINEAR`로 강제하는 클립(스탠스 BlendSpace 포인트 + `_play(hold)` 대상, `AnimSet.LOOP_CLIPS`)은 마지막 프레임 포즈와 첫 프레임 포즈의 본 회전 차이(`loop_seam_deg`)가 임계값 미만이어야 한다. 단발 동작 클립은 루프로 설정돼 있지 않아야 한다.
- **수용 기준**: 루프 대상 클립의 `loop_seam_deg`가 전부 `SEAM_MAX` 미만이고, 단발 클립 중 `LOOP_LINEAR`인 것이 없다.

### FR-ML-075: 회귀 스냅샷 + 경고 게이트
- **우선순위**: P1
- **설명**: 클립별 측정값(`ClipProbe.measure`: length·frames·loop_mode·이음매·프레임당 최대 회전 Δ 등)을 커밋된 golden 스냅샷(`tests/golden/clip_metrics.json`)과 허용오차 내에서 대조해, `.glb` 재빌드가 클립·리그를 조용히 바꾸는 것을 잡는다. `tests/run.sh`는 `--import` + 전체 테스트 실행의 stdout/stderr에서 `^(WARNING|ERROR|SCRIPT ERROR|USER ERROR)`가 문서화된 allowlist 밖에서 나오면 비정상 종료한다.
- **수용 기준**: `bash tests/run.sh`가 종료 코드 0으로 끝나고, 캡처된 로그에 allowlist 밖 WARNING/ERROR가 없다. golden 재생성은 `--update-golden`(또는 `MOTIONLAB_UPDATE_GOLDEN=1`)으로만 한다.

## 제약사항
- FR-ML-070/071은 골든 패스(정상 경로) 검증이지 유닛 테스트가 아니다 — 개별 함수 단위가 아니라 세트장 전체를 순회하며 통합적으로 검증한다([motion-lab-arch-test-harness](motion-lab-arch-test-harness)).
- FR-ML-073/074/075는 클립 단위 검사지만, 이 역시 프레임 단위 애니메이션 정확도(예술적 품질)를 재는 것이 아니라 "재생되는가 / 뼈가 유한하게 움직이는가 / 루프가 이어지는가 / 측정값이 회귀하지 않았는가"를 본다.
- 전환·블렌딩 "감(感)"은 측정·리포트·golden 고정까지만이다 — `xfade_time`/`fadein_time` 등의 재튜닝은 이 검증의 범위가 아니다([Phase 6](motion-lab-plan-phase-6) 범위 밖).
- 테스트는 `ZoneManifest`(구조)와 `ClipProbe`(클립 열거·측정)에 의존하고, `player.gd`의 사설 필드에 새로 결합하지 않는다 — 관측 가능한 결과(스켈레톤 포즈, `_action` 클립명)에만 단언한다.
