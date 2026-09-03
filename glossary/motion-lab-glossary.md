# 용어 사전

| 용어 | 정의 |
|------|------|
| mesh2motion | [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app) — 웹 기반 리깅·애니메이션 도구 및 그 에셋 저장소(`mesh2motion-assets`). 아트 에셋은 CC0. 이 프로젝트의 애니메이션·리그·마네킹 여성 메시 단일 소스 ([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)). |
| `quaternius` (라이브러리) | `blender/animations/quaternius/*.blend` 82개(Quaternius human 팩에서 `extract-quaternius.py`로 1회 추출, 프루닝 87→82·`_RM` 3개 root 베이크아웃 반영)에서 빌드하는 `quaternius.glb`. 옛 `ual1`/`ual2`가 대치되는 곳. `m2m`과 동일 저작 모델; 팩 재추출은 upstream 재동기화 시에만. 코드 참조는 `quaternius/{클립}`. [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files) |
| `m2m` (라이브러리) | `blender/animations/m2m/*.blend`(Mesh2Motion 자체 저작 클립 중 Quaternius 풀에 없는 것)에서 빌드하는 `m2m.glb`. 현재 `Reject`/`Sword_Attack_Air_Vertical`/`Rest_Pose`/`Ledge_Hang` 4개, Phase 5 C8에서 parkour 클립 추가. 저작/추가 버킷(가변). 코드 참조는 `m2m/{클립}`. [motion-lab-req-animation-library](motion-lab-req-animation-library) |
| UAL | (폐지) Quaternius의 Universal Animation Library. `ual1`/`ual2`로 나뉜 CC0 애니 라이브러리였다. Phase 5에서 `quaternius` 라이브러리로 대치됨 ([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)). 애초에 `ual1`/`ual2`가 같은 Quaternius 풀을 임의로 반 가른 것이었다. |
| custom (라이브러리) | (폐지) UAL에 없는 자체 제작 동작을 담던 라이브러리(`custom.blend` → `custom.glb`, 유일 동작 `custom/Hang`). Phase 5에서 폐지 — `custom/Hang`은 M2M `m2m/Ledge_Hang`으로 대체됐다 ([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). 자체 저작 클립은 현재 프로젝트에 0개다. |
| `rig-human.blend` | Mesh2Motion의 human 저작용 컨트롤 릭. 한 아마추어 안에 deform 66본(메시 스키닝 대상) + `DRV_*` 드라이버 66본 + `CTRL_*`/`POLE_*` IK 컨트롤을 레이어로 담는다. deform 본이 `COPY_TRANSFORMS`로 `DRV_*`를 추종한다. **Rigify 아님** — 수제 릭이라 Rigify 애드온이 필요 없다. [motion-lab-arch-tech-stack](motion-lab-arch-tech-stack) |
| deform 본 (M2M) | `rig-human.blend`에서 실제 메시 스키닝에 쓰이고 GLB로 export되는 66본. 네이밍은 UE식(`root`/`pelvis`/`spine_01`~`03`/`clavicle_l`/`upperarm_l`/`thigh_l`/`ball_leaf_r` …), `DEF-` 접두는 붙지 않는다. 구 `mannequin_f`(65본)와 같은 네이밍 계열. [motion-lab-req-character-rig](motion-lab-req-character-rig) |
| Rigify | Blender 번들 리깅 애드온. 벤더 트리에 참고용 `rig-bone-templates/rigify-human-template.{blend,glb}` + `game-ready-fix.txt`가 있으나, **채택한 `rig-human.blend`은 Rigify로 생성한 릭이 아니다**(용어 `rig-human.blend` 참고). |
| 벤더링(vendoring) | 외부 저장소의 파일을 이 프로젝트 레포 안(`blender/vendor/mesh2motion/`)에 스냅샷으로 복사해 두고 upstream URL·커밋 SHA를 `SOURCES.md`에 기록하는 것. 벤더 트리는 직접 편집하지 않는다. [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure) |
| `_Loop` 접미사 | 루프 재생용 클립의 Blender 액션/NLA 트랙 이름 끝에 붙이는 표식(예: `Hang_Loop`). Godot glTF 임포터가 이를 떼고(→ `Hang`) 루프 플래그를 켠다. 코드 참조는 `_Loop` 없는 이름. |
| 스탠스(stance) | 캐릭터가 들고 있는 무기/상태에 따른 이동·대기 애니메이션 세트 묶음(맨손·검·방패 등 12종). [motion-lab-req-locomotion-system](motion-lab-req-locomotion-system) |
| mantle | 파쿠르에서 턱 위로 올라서는 동작(발을 디딜 두께가 충분할 때). [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| vault | 파쿠르에서 얇은 장애물(울타리 등)을 포물선으로 넘어가는 동작. [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| hang | 손이 닿지만 바로 오를 수 없는 높은 턱에 매달리는 상태. [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| sticky 동작 | 이동 입력만으로는 풀리지 않고 명시적 해제 키가 필요한 동작(앉기·운전 등). [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) |
| 구역(zone) | `Area3D` + 메타데이터로 정의된, 특정 상호작용을 트리거하는 씬 내 영역. [motion-lab-req-interaction-zones](motion-lab-req-interaction-zones) |
| `ZoneManifest` | `scenes/stage/zone_manifest.gd`. 구역의 배치·메타(`ZONES`)와 테스트 훅 좌표(`ANCHORS`)를 담는 데이터 테이블. `stage.gd`와 헤드리스 테스트가 이 하나를 읽어 세트장과 검증이 어긋나지 않는다. [motion-lab-adr-006-data-driven-zone-manifest](motion-lab-adr-006-data-driven-zone-manifest) |
| district | 세트장을 검증 목적으로 묶은 6개 구획(Hub/Locomotion/Parkour/Arena/Village/StateCorner). `stage.gd`가 district별 프롭 빌더로 짓고, 순회 동선이 골든패스 검증 순서와 같다. [motion-lab-arch-zone-system](motion-lab-arch-zone-system) |
| 골든패스 테스트 | 세트장 전체를 자동 조작하며 정상 경로가 깨지지 않았는지 확인하는 헤드리스 통합 테스트(`tests/test_playground.gd`). [motion-lab-req-validation](motion-lab-req-validation) |
| 클립 인스펙터 | `scenes/inspector/clip_inspector.tscn`. 클립을 블렌드 트리 없이 raw로 하나씩 재생·관찰하는 전용 씬. 개별 클립 품질·리그 무결성을 육안으로 본다. [motion-lab-arch-clip-inspector](motion-lab-arch-clip-inspector) |
| `ClipProbe` | `scenes/inspector/clip_probe.gd`. 클립 열거(`all_clips`)와 66본 스텝 측정(`measure` → 이음매·프레임당 Δ·드리프트·유한성 등)을 하는 `RefCounted`. 인스펙터 씬과 `tests/test_clips.gd`가 공유한다. [motion-lab-adr-007-clip-inspector-and-clipprobe](motion-lab-adr-007-clip-inspector-and-clipprobe) |
| 골든 스냅샷(clip_metrics.json) | `tests/golden/clip_metrics.json`. 클립별 `ClipProbe.measure` 결과를 커밋해 두고, `.glb` 재빌드가 클립·리그를 조용히 바꾸는 것을 허용오차 대조로 잡는다. `--update-golden`으로만 재생성. [motion-lab-req-validation](motion-lab-req-validation) FR-ML-075 |
| 루프 이음매(loop seam) | 루프 클립의 첫 프레임 포즈와 마지막 프레임 포즈 사이 본 회전 최대 차(도). 크면 매 사이클 눈에 띄게 튄다. `anim_set.gd`가 `LOOP_LINEAR`로 강제하는 클립(`AnimSet.loop_clips()`)이 대상. [motion-lab-req-validation](motion-lab-req-validation) FR-ML-074 |
| carrier repo | 코드가 private일 때 문서만 public으로 공개하기 위해 만드는, README 하나짜리 별도 public 레포(Wiki를 붙이는 대상). [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure) |
