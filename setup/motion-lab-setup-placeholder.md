# 환경 설정 가이드

## 개발 환경
- **Blender**: 5.2.1 LTS. `blender/` 아래 `.blend` 원본을 편집. 예: `/Applications/Blender.app/Contents/MacOS/Blender`
- **Godot**: 4.7, GL Compatibility 렌더러. 예: `/Applications/Godot.app/Contents/MacOS/Godot`

## 프로젝트 구조
[motion-lab-plan-overview](motion-lab-plan-overview)의 디렉토리 구조 참고. `blender/`, `godot-test/`는 각각 독립 git 저장소다.

## 익스포트(재현 절차)
`blender/`의 `.blend` 원본을 glTF Binary(`.glb`)로 내보내 `godot-test/assets/{characters,animations}/`에 반영한다. 자동화 스크립트는 없음 — 수동 절차([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline)).

- `characters/mannequin_f.blend` → `assets/characters/mannequin_f.glb` (씬 임포트)
- `animations/ual1.blend`·`ual2.blend`·`custom.blend` → `assets/animations/*.glb` (`animation_library` 임포트, NLA 트랙 단위)

## 헤드리스 골든패스 테스트 실행
```
cd godot-test
/Applications/Godot.app/Contents/MacOS/Godot --headless --path . --script tests/test_playground.gd
```
- 성공 시 종료 코드 0, 마지막 줄에 `실패 0건` 출력.
- 실패 항목은 `FAIL`로 표시되고 어떤 검증(스탠스 전환, 구역, 애니메이션 커버리지 등)인지 라벨로 나온다.
- 리그·애니메이션·구역을 바꾼 뒤에는 반드시 재실행한다([motion-lab-req-validation](motion-lab-req-validation)).

## Godot 에디터에서 직접 확인
```
cd godot-test
/Applications/Godot.app/Contents/MacOS/Godot --path . --editor
```
`scenes/playground.tscn`을 열고 F6(현재 씬 실행)으로 플레이. 조작 요약은 게임 내 Tab 키 도움말 오버레이 참고(`player.gd` 상단 주석).
