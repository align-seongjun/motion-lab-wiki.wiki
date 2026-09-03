# 기술 스택

## 구성

| 영역 | 선택 | 비고 |
|------|------|------|
| 3D 모델링/애니메이션 | Blender | 정확한 버전은 로컬 Blender 세션에서 확인 필요(미기재). 저작 릭 `rig-human.blend`은 수제 컨트롤 릭이라 Rigify 애드온은 불필요(벤더 트리의 `rigify-human-template`은 참고용) |
| 게임 엔진(검증용) | Godot 4.7 | `config/features=PackedStringArray("4.7", "GL Compatibility")` |
| 렌더러 | GL Compatibility | 저사양/폭넓은 하드웨어 호환 목적으로 추정, 최종 게임 엔진이 확정되면 재검토 |
| 에셋 교환 포맷 | glTF Binary(`.glb`) | Blender → Godot 파이프라인의 유일한 교환 포맷 |
| 바이너리 버전 관리 | Git LFS | `*.blend`, `*.glb` 추적 대상([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)) |
| 외부 애니메이션·리그 소스 | Mesh2Motion `mesh2motion-assets`(CC0) | Quaternius human 팩 + M2M 추가 클립 + `rig-human.blend` 컨트롤 릭(deform 66본, UE식) + 마네킹 여성 메시. `blender/vendor/mesh2motion/`에 벤더링([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source), [motion-lab-req-licensing](motion-lab-req-licensing)) |
| 애니 빌드 | 출처별 2개 `.glb`([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)) | 둘 다 `blender/animations/<출처>/`의 클립별 `.blend`에서. `quaternius/`는 팩에서 `extract-quaternius.py`로 1회 추출한 82개(프루닝·`_RM` 베이크아웃 반영); `m2m/`는 벤더 `combine-and-export.py` 패턴. 둘 다 Blender에서 실행 |

## 근거
- **glTF를 교환 포맷으로 선택**: Blender와 Godot 양쪽에서 1급 지원하는 포맷 중 스켈레톤·애니메이션·머티리얼을 가장 손실 없이 왕복할 수 있다.
- **Mesh2Motion을 단일 소스로**: 리그·메시·애니메이션이 한 소스(CC0)에서 오면 rest 포즈 불일치가 구조적으로 사라지고, 저작 파이프라인이 문서화된 절차가 된다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
- **GL Compatibility 렌더러**: 현재 프로토타입은 캐릭터 컨트롤러·애니메이션 배선 검증이 목적이라 고급 렌더링 기능이 필요 없다. 최종 게임의 그래픽 요구사항이 정해지면(Phase 4) Forward+ 등으로 재검토한다.

## 제약
- Godot 버전(4.7)에 종속된 씬 포맷(`.tscn`)·GDScript 문법을 쓴다 — 다른 엔진으로 이식하려면 캐릭터 컨트롤러 로직을 다시 작성해야 한다.
