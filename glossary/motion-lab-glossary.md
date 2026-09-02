# 용어 사전

| 용어 | 정의 |
|------|------|
| mesh2motion | [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app) — 웹 기반 리깅·애니메이션 도구 및 그 에셋 저장소(`mesh2motion-assets`). 아트 에셋은 CC0. 이 프로젝트의 애니메이션·리그·마네킹 여성 메시 단일 소스 ([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)). |
| `m2m` (라이브러리) | 폐지된 `ual1`/`ual2`/`custom`을 대체하는 **단일 애니메이션 라이브러리**. Quaternius human 팩 + Mesh2Motion 추가 클립을 `combine-and-export.py`로 병합한 `m2m.glb`. 코드 참조는 `m2m/{클립}`. [motion-lab-req-animation-library](motion-lab-req-animation-library) |
| UAL | (폐지) Quaternius의 Universal Animation Library. `ual1`/`ual2`로 나뉜 CC0 애니 라이브러리였다. Phase 5에서 `m2m` 단일 라이브러리로 흡수됨 ([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)). 원본 Quaternius 클립은 `m2m` 병합 소스에 그대로 남아 있다. |
| custom (라이브러리) | (폐지) UAL에 없는 자체 제작 동작을 담던 라이브러리(`custom.blend` → `custom.glb`, 첫 동작 `custom/Hang`). Phase 5에서 `m2m`으로 흡수됨. 자체 저작 동작은 이제 Mesh2Motion Rigify 릭으로 `blender/animations/`에 클립별 `.blend`로 저작해 `m2m` 병합 대상에 넣는다 ([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)). |
| Rigify | Blender 번들 리깅 애드온. `human-mannequin-female`의 스켈레톤이 Rigify가 생성하는 deform 본 구조다. [motion-lab-arch-tech-stack](motion-lab-arch-tech-stack) |
| `DEF-` 본 | Rigify가 생성하는 deform 본의 이름 접두(예: `DEF-spine`, `DEF-upper_arm.L`). 실제 메시 스키닝에 쓰이는 본으로, 새 캐릭터 리그는 이 71본을 그대로 쓴다(재명명 없음). [motion-lab-req-character-rig](motion-lab-req-character-rig) |
| 벤더링(vendoring) | 외부 저장소의 파일을 이 프로젝트 레포 안(`blender/vendor/mesh2motion/`)에 스냅샷으로 복사해 두고 upstream URL·커밋 SHA를 `SOURCES.md`에 기록하는 것. 벤더 트리는 직접 편집하지 않는다. [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure) |
| `_Loop` 접미사 | 루프 재생용 클립의 Blender 액션/NLA 트랙 이름 끝에 붙이는 표식(예: `Hang_Loop`). Godot glTF 임포터가 이를 떼고(→ `Hang`) 루프 플래그를 켠다. 코드 참조는 `_Loop` 없는 이름. |
| 스탠스(stance) | 캐릭터가 들고 있는 무기/상태에 따른 이동·대기 애니메이션 세트 묶음(맨손·검·방패 등 12종). [motion-lab-req-locomotion-system](motion-lab-req-locomotion-system) |
| mantle | 파쿠르에서 턱 위로 올라서는 동작(발을 디딜 두께가 충분할 때). [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| vault | 파쿠르에서 얇은 장애물(울타리 등)을 포물선으로 넘어가는 동작. [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| hang | 손이 닿지만 바로 오를 수 없는 높은 턱에 매달리는 상태. [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| sticky 동작 | 이동 입력만으로는 풀리지 않고 명시적 해제 키가 필요한 동작(앉기·운전 등). [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) |
| 구역(zone) | `Area3D` + 메타데이터로 정의된, 특정 상호작용을 트리거하는 씬 내 영역. [motion-lab-req-interaction-zones](motion-lab-req-interaction-zones) |
| 골든패스 테스트 | 세트장 전체를 자동 조작하며 정상 경로가 깨지지 않았는지 확인하는 헤드리스 통합 테스트. [motion-lab-req-validation](motion-lab-req-validation) |
| carrier repo | 코드가 private일 때 문서만 public으로 공개하기 위해 만드는, README 하나짜리 별도 public 레포(Wiki를 붙이는 대상). [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure) |
