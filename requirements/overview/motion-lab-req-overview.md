# 전체 개요

## 개요

motion-lab은 앞으로 만들 3D 게임에 쓰일 **캐릭터·애니메이션 기초 에셋**을 준비하고 검증하는 프로젝트다. 게임 자체(장르·플랫폼)는 아직 정해지지 않았고, 이 프로젝트의 산출물은 그 게임이 어떤 모양이 되든 재사용할 수 있는 "동작(모션) 기반"을 먼저 다져두는 것이다.

컨테이너 디렉토리(`02-motion-lab/`) 아래 물리적으로 분리된 두 트랙으로 구성된다.

## 두 트랙

### 1. blender/ — 에셋 제작 (source of truth)
- 캐릭터 베이스 메시·리그: Mesh2Motion `human-mannequin-female`(deform 66본, UE식 네이밍, `DEF-` 접두 없음; 저작은 `rig-human.blend` 수제 컨트롤 릭) 기반 — 벤더링 소스는 `vendor/mesh2motion/`
- 애니메이션 라이브러리: 출처별 2개 — `quaternius` + `m2m`, 둘 다 `blender/animations/<출처>/` 클립별 `.blend`에서 빌드 ([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files))
- 여기서 만든 결과물을 glTF(`.glb`)로 내보내 Godot 쪽으로 넘긴다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).

### 2. godot-test/ — 검증 플레이그라운드
- Blender에서 넘어온 리그·애니메이션이 실제 캐릭터 컨트롤러에서 정상 동작하는지 검증하는 Godot 4.7 프로젝트.
- 단순 확인용 스텁이 아니라 스탠스 전환·이동 블렌드·전투 콤보·파쿠르·17개 상호작용 구역·헤드리스 골든패스 테스트까지 갖춘 상당한 규모의 캐릭터 컨트롤러([motion-lab-req-locomotion-system](motion-lab-req-locomotion-system), [motion-lab-req-combat-system](motion-lab-req-combat-system), [motion-lab-req-parkour-system](motion-lab-req-parkour-system), [motion-lab-req-interaction-zones](motion-lab-req-interaction-zones) 참고)이며, 장기적으로 실제 게임의 캐릭터 컨트롤러 기반으로 이어받을 것을 전제로 문서화한다([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure) 참고).

## 범위 밖

- 최종 게임의 장르·플랫폼·스토리 — 아직 미정이며, 정해지는 시점에 별도 게임 레포/위키에서 다룬다.
- godot-test는 어디까지나 검증·프로토타입 플레이그라운드다. 실제 게임 레포로 코드를 옮길지, 그대로 이어받을지는 게임 장르가 정해진 뒤([motion-lab-plan-phase-4](motion-lab-plan-phase-4)) 판단한다.
