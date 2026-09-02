# 기술 스택

## 구성

| 영역 | 선택 | 비고 |
|------|------|------|
| 3D 모델링/애니메이션 | Blender | 정확한 버전은 로컬 Blender 세션에서 확인 필요(미기재) |
| 게임 엔진(검증용) | Godot 4.7 | `config/features=PackedStringArray("4.7", "GL Compatibility")` |
| 렌더러 | GL Compatibility | 저사양/폭넓은 하드웨어 호환 목적으로 추정, 최종 게임 엔진이 확정되면 재검토 |
| 에셋 교환 포맷 | glTF Binary(`.glb`) | Blender → Godot 파이프라인의 유일한 교환 포맷 |
| 바이너리 버전 관리 | Git LFS | `*.blend`, `*.glb` 추적 대상([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)) |
| 외부 애니메이션 소스 | Quaternius UAL(CC0) | [motion-lab-req-licensing](motion-lab-req-licensing) |

## 근거
- **glTF를 교환 포맷으로 선택**: Blender와 Godot 양쪽에서 1급 지원하는 포맷 중 스켈레톤·애니메이션·머티리얼을 가장 손실 없이 왕복할 수 있다.
- **GL Compatibility 렌더러**: 현재 프로토타입은 캐릭터 컨트롤러·애니메이션 배선 검증이 목적이라 고급 렌더링 기능이 필요 없다. 최종 게임의 그래픽 요구사항이 정해지면(Phase 4) Forward+ 등으로 재검토한다.

## 제약
- Godot 버전(4.7)에 종속된 씬 포맷(`.tscn`)·GDScript 문법을 쓴다 — 다른 엔진으로 이식하려면 캐릭터 컨트롤러 로직을 다시 작성해야 한다.
