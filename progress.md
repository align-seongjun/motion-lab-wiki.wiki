# motion-lab 진행 상태

> 이 파일은 현재 개발 진행 상태를 추적합니다.
> 버전 관리 대상이 아닌 **가변 문서**입니다 — 작업 완료 시 직접 갱신합니다.

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **현재 Phase** | Phase 5 착수 — 애니메이션·리그 소스 mesh2motion 전면 이관([ADR-003](motion-lab-adr-003-mesh2motion-animation-source)). Phase 4는 장르/플랫폼 미정이라 계속 보류 |
| **마지막 갱신** | 2026-09-03 |
| **다음 작업** | Phase 5 A(문서 개정)·B1(blender 브랜치 `feat/mesh2motion-animation-source` + `vendor/mesh2motion/` 벤더링 @ upstream `9ba8216` + `SOURCES.md`) 완료 → B2(`human-mannequin-female.blend` linked-library 검증, Blender 필요) → B3~B7 Blender 병합 빌드 → C Godot remap |

---

## Phase 진행 현황

| 인지 | 대응 | 확인 | Phase | 계획 | 비고 |
|------|------|------|-------|------|------|
| [x] 2026-09-02 | [x] 2026-09-02 | [ ] | 0 — 프로젝트 셋업 및 문서화 | [계획](motion-lab-plan-phase-0) | 위키 콘텐츠 + `02-motion-lab/CLAUDE.md` 완료. GitHub 연동은 Phase 3으로 분리 |
| [x] 2026-09-02 | [x] blender@6d78783 2026-09-02 | [x] 2026-09-02 | 1 — 캐릭터 베이스 + UAL 애니메이션 통합 | [계획](motion-lab-plan-phase-1) | 소급 기록. `mannequin_f` + UAL1/UAL2/custom 통합, Godot에서 로드 확인 |
| [x] 2026-09-02 | [x] godot-test@a7e69fb 2026-09-02 | [x] 2026-09-02 | 2 — Godot 검증 플레이그라운드 | [계획](motion-lab-plan-phase-2) | 소급 기록. 헤드리스 골든패스 테스트 재실행 결과 실패 0건(구역 17개, 애니메이션 전량 사용 포함) |
| [x] 2026-09-02 | [x] 2026-09-02 | [ ] | 3 — GitHub 연동(private 코드 + public 위키 캐리어) | [계획](motion-lab-plan-phase-3) | `motion-lab-blender`/`motion-lab-godot` private, `motion-lab-wiki` public(+Wiki) push 완료. 위키는 placeholder 병합 후 `main:master` push |
| [x] 2026-09-03 | [x] blender@231f343 godot@cc36e73 2026-09-03 | [ ] | 3.x — 커스텀 동작 파이프라인 이관 (Godot `.tres` → Blender) | [ADR-002](motion-lab-adr-002-blender-authored-custom-motions) | `custom/Hang`을 `custom.blend`(스웨이 루프)로 재저작, `custom.glb`로 이관. 헤드리스 골든패스 실패 0건. 에디터 육안 확인 대기 |
| [x] 2026-09-02 | [ ] | [ ] | 4 — 추가 에셋 확장(타겟 장르/플랫폼 확정 후) | [계획](motion-lab-plan-phase-4) | 장르/플랫폼 미정이라 착수 보류 |
| [x] 2026-09-03 | [ ] | [ ] | 5 — 애니메이션·리그 소스 mesh2motion 전면 이관 | [계획](motion-lab-plan-phase-5) | [ADR-003](motion-lab-adr-003-mesh2motion-animation-source). `ual1`/`ual2`/`custom` + `mannequin_f` 폐지 → Mesh2Motion Rigify 릭 + Quaternius/M2M 병합 단일 라이브러리. Phase 4보다 먼저(장르 무관). A1 완료 |

- **인지**: `[x] YYYY-MM-DD` — Phase 계획 수립 완료, 세부 작업 항목 정의
- **대응**: `[x] {커밋해시} YYYY-MM-DD` — 구현 완료, 최종 커밋
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 동작 확인 완료
- **계획**: 해당 Phase의 세부 작업 항목이 정의된 계획 문서 링크

---

## 문서 이력

초기 콘텐츠(요구사항 11개/아키텍처 7개+ADR 1건/가이드라인 1개/개발계획/용어사전)는 2026-09-02에 blender·godot-test 레포의 기존 코드와 에셋을 기반으로 일괄 작성됐다 — 이후 개정 이력은 각 영역 인덱스와 git으로 추적한다.

- **인지**: `[x] YYYY-MM-DD` — 문서 작성 필요성 인지
- **대응**: `[x] YYYY-MM-DD` — 문서 작성 완료 (문서는 커밋 해시 대신 날짜만 기록)
- **확인**: `[x] YYYY-MM-DD` — 사용자가 수동으로 내용 검토 완료

---

## 변경 로그

| 일시 | 내용 |
|------|------|
| 2026-09-02 | 위키 스캐폴드 생성 |
| 2026-09-02 | 요구사항/아키텍처/가이드라인/계획/용어사전 초기 콘텐츠 작성, ADR-001 작성 |
| 2026-09-02 | Phase 1/2 소급 확인 — 헤드리스 골든패스 테스트 재실행, 실패 0건 |
| 2026-09-02 | Phase 0 대응 완료 — 프로젝트 CLAUDE.md 확인, GitHub 연동은 Phase 3으로 분리 |
| 2026-09-02 | Phase 3 완료 — GitHub 레포 3개(blender/godot private, wiki public) 생성·push, 위키 콘텐츠 병합 push |
| 2026-09-03 | 커스텀 동작 파이프라인 이관 — `custom/Hang`을 Godot `custom.tres` 직접 저작에서 Blender `custom.blend` → `custom.glb`로 재저작(머리 위로 뻗은 매달림 + 미세 스웨이 루프). `HANG_DROP`/`HANG_WALL_GAP` 재실측. ADR-002 작성, 동작 저작 분기 문서화. 헤드리스 골든패스 실패 0건 |
| 2026-09-03 | Phase 5 착수 — `Climb_Wall` 도입 검토 중 `ual1`/`ual2`/`custom`이 모두 같은 Quaternius 풀에서 갈라진 것임을 확인, [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)의 Rigify 릭 + Quaternius/M2M 병합 단일 라이브러리로 전면 이관 결정. ADR-003 작성, ADR-002 Superseded 표시, Phase 5 계획 수립. Godot 코드 클립 참조 커버리지 감사 완료(직접 매핑 88 / 갭 2). CC0/CC-BY-SA 라이선스 분류 완료 |
| 2026-09-03 | Phase 5 A2~A5 완료 — 위키 requirements/architecture/guidelines/glossary와 통합 스냅샷을 단일 `m2m` 라이브러리 + Mesh2Motion Rigify 리그 + `blender/vendor/mesh2motion/` 벤더링 기준으로 개정. 단일 라이브러리 이름 `m2m` 확정. 코드/에셋 변경은 B·C에서 진행 |
