# Phase 1 — 캐릭터 베이스 + UAL 애니메이션 통합

> 이 위키가 생기기 전에 완료된 작업을 소급 기록한다. 커밋 해시는 각 레포의 `git log`로 확인 가능([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)).

## 목표
Godot에서 재생 가능한 휴머노이드 리그와 Quaternius UAL 애니메이션 라이브러리를 통합한다.

## 작업 항목
- [x] `mannequin_f` 베이스 리그 제작([motion-lab-req-character-rig](motion-lab-req-character-rig))
- [x] UAL1/UAL2 라이브러리를 Blender 프로젝트로 반입, 리그에 맞춰 정리
- [x] glTF 익스포트 파이프라인으로 `godot-test/assets/`에 반영([motion-lab-req-export-pipeline](motion-lab-req-export-pipeline))
- [x] 커스텀 `Hang` 포즈 등 UAL에 없는 동작 추가([motion-lab-req-character-rig](motion-lab-req-character-rig) FR-ML-002)

## 완료 기준
Godot의 `AnimationPlayer`가 `ual1`/`ual2`/`custom` 세 라이브러리를 이름 충돌 없이 로드하고, 모든 애니메이션이 리그 위에서 정상 재생된다.
