# 용어 사전

| 용어 | 정의 |
|------|------|
| UAL | Quaternius의 Universal Animation Library. `ual1`, `ual2` 두 라이브러리로 나뉘며 CC0 라이선스. [motion-lab-req-animation-library](motion-lab-req-animation-library) |
| custom (라이브러리) | UAL에 없는 자체 제작 동작 라이브러리. `blender/animations/custom.blend`에서 `mannequin_f` 리그로 저작해 `custom.glb`로 내보낸다 — UAL과 같은 파이프라인 ([motion-lab-adr-002-blender-authored-custom-motions](motion-lab-adr-002-blender-authored-custom-motions)). 첫 동작은 `custom/Hang`. |
| `_Loop` 접미사 | 루프 재생용 클립의 Blender 액션/NLA 트랙 이름 끝에 붙이는 표식(예: `Hang_Loop`). Godot glTF 임포터가 이를 떼고(→ `Hang`) 루프 플래그를 켠다. 코드 참조는 `_Loop` 없는 이름. |
| 스탠스(stance) | 캐릭터가 들고 있는 무기/상태에 따른 이동·대기 애니메이션 세트 묶음(맨손·검·방패 등 12종). [motion-lab-req-locomotion-system](motion-lab-req-locomotion-system) |
| mantle | 파쿠르에서 턱 위로 올라서는 동작(발을 디딜 두께가 충분할 때). [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| vault | 파쿠르에서 얇은 장애물(울타리 등)을 포물선으로 넘어가는 동작. [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| hang | 손이 닿지만 바로 오를 수 없는 높은 턱에 매달리는 상태. [motion-lab-req-parkour-system](motion-lab-req-parkour-system) |
| sticky 동작 | 이동 입력만으로는 풀리지 않고 명시적 해제 키가 필요한 동작(앉기·운전 등). [motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine) |
| 구역(zone) | `Area3D` + 메타데이터로 정의된, 특정 상호작용을 트리거하는 씬 내 영역. [motion-lab-req-interaction-zones](motion-lab-req-interaction-zones) |
| 골든패스 테스트 | 세트장 전체를 자동 조작하며 정상 경로가 깨지지 않았는지 확인하는 헤드리스 통합 테스트. [motion-lab-req-validation](motion-lab-req-validation) |
| carrier repo | 코드가 private일 때 문서만 public으로 공개하기 위해 만드는, README 하나짜리 별도 public 레포(Wiki를 붙이는 대상). [motion-lab-arch-repo-structure](motion-lab-arch-repo-structure) |
