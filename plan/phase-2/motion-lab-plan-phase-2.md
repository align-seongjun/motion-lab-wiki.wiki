# Phase 2 — Godot 검증 플레이그라운드

> 이 위키가 생기기 전에 완료된 작업을 소급 기록한다.

## 목표
UAL 애니메이션 라이브러리가 실전 캐릭터 컨트롤러 수준의 사용에도 버티는지, 세트장 하나에서 최대한 넓은 범위로 검증한다.

## 작업 항목
- [x] 스탠스 12종 + BlendSpace1D 기반 이동 시스템([motion-lab-req-locomotion-system](motion-lab-req-locomotion-system), [motion-lab-arch-animation-tree](motion-lab-arch-animation-tree))
- [x] 단발/유지 동작 통합 처리 구조([motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine), [motion-lab-adr-001-single-oneshot-action-node](motion-lab-adr-001-single-oneshot-action-node))
- [x] 전투 시스템(콤보·조준·피격)([motion-lab-req-combat-system](motion-lab-req-combat-system))
- [x] 지오메트리 기반 파쿠르(오르기/넘어가기/매달리기)([motion-lab-req-parkour-system](motion-lab-req-parkour-system), [motion-lab-arch-climbing-system](motion-lab-arch-climbing-system))
- [x] 17개 상호작용 구역([motion-lab-req-interaction-zones](motion-lab-req-interaction-zones), [motion-lab-arch-zone-system](motion-lab-arch-zone-system))
- [x] 헤드리스 골든패스 테스트 + 애니메이션 커버리지 검사([motion-lab-req-validation](motion-lab-req-validation), [motion-lab-arch-test-harness](motion-lab-arch-test-harness))

## 완료 기준
`Godot --headless --path . --script tests/test_playground.gd`가 실패 없이 종료 코드 0으로 끝난다(현재 통과 상태로 추정 — 코드 검토로 소급 확인, 다음 변경 시점에 실제 재실행 필요).
