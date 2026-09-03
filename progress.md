# motion-lab 진행 상태

> 이 파일은 현재 개발 진행 상태를 추적합니다.
> 버전 관리 대상이 아닌 **가변 문서**입니다 — 작업 완료 시 직접 갱신합니다.

---

## 현재 상태

| 항목 | 값 |
|------|-----|
| **현재 Phase** | Phase 5 완료 — 애니메이션·리그 소스 mesh2motion 전면 이관([ADR-003](motion-lab-adr-003-mesh2motion-animation-source)/[004](motion-lab-adr-004-provenance-split-animation-libraries)/[005](motion-lab-adr-005-quaternius-per-clip-blend-files)) 머지 완료. Phase 4는 장르/플랫폼 미정이라 계속 보류 — 다음 착수 Phase 없음 |
| **마지막 갱신** | 2026-09-03 |
| **다음 작업** | Phase 5 이관 완결(A·B·C·D). blender `feat/mesh2motion-animation-source`(B1~B8, @7bb7807)·godot `feat/mesh2motion-animation-source`(3.x 팁 분기, C remap @3a34d2c + 애니 재생 다듬기 @14d33c8·@a603fdc) 모두 **push 안 함**. D2 육안 확인: 메시·이동·전투 정상, 애니메이션 재생 이슈 3건(루프 프리즈·기본자세 샘·전환 움찔) 제기→대응. 잔여 감 조정은 사용자 요청으로 **후속 작업 분리**. C13: 파일 이름 통일. B9/A7([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)): 애니 클립을 `blender/animations/<출처>/` 클립별 `.blend`로(quaternius 82개 `extract-quaternius.py`로 추출, m2m 4개 `m2m/`로 이동), 빌드 재작성, glb 3개 바이트 동일. **push + PR 완료** — wiki 20커밋 → `origin/master`, blender [PR #3](https://github.com/align-seongjun/motion-lab-blender/pull/3)(@f170fa9), godot [PR #5](https://github.com/align-seongjun/motion-lab-godot/pull/5)(@a603fdc). Phase 3.x는 이미 머지 완료 상태였음(godot PR엔 Phase 5 3커밋만) — 잔여 3.x 이슈(blender #1, godot #1~3, wiki #1) 참조 코멘트 달고 close. 애니 재생 감 조정 후속 이슈는 사용자 판단으로 미생성. blender에 새어든 `Co-Authored-By: Claude` 트레일러 2커밋(`11dc62f`/`8507216`)은 filter-branch로 제거 후 force-push(단독 미머지 브랜치). **두 PR 머지 완료** — blender [#3](https://github.com/align-seongjun/motion-lab-blender/pull/3)→`main@52eb312`, godot [#5](https://github.com/align-seongjun/motion-lab-godot/pull/5)→`main@c7c1db1`. 로컬 `main` ff, 머지된 feature 브랜치 삭제. → 다음: 착수 대기 Phase 없음(Phase 4는 장르/플랫폼 확정 후). 애니 재생 감 조정이 유일한 알려진 후속 작업 |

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
| [x] 2026-09-03 | [x] blender@52eb312 godot@c7c1db1 2026-09-03 | [x] 2026-09-03 | 5 — 애니메이션·리그 소스 mesh2motion 전면 이관 | [계획](motion-lab-plan-phase-5) | [ADR-003](motion-lab-adr-003-mesh2motion-animation-source)+[ADR-004](motion-lab-adr-004-provenance-split-animation-libraries). `ual1`/`ual2`/`custom`+`mannequin_f` 폐지 → M2M 컨트롤 릭(deform 66본 UE식) + 출처별 2개 라이브러리(`quaternius`/`m2m`) + `mannequin.glb`. A~D 완료, 헤드리스 골든패스 실패 0. 육안 확인: 메시·이동·전투 정상, 애니 재생 감 조정만 후속 분리. [blender PR #3](https://github.com/align-seongjun/motion-lab-blender/pull/3)·[godot PR #5](https://github.com/align-seongjun/motion-lab-godot/pull/5) 머지 대기 |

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
| 2026-09-03 | Phase 5 B1 완료 — blender `feat/mesh2motion-animation-source` 브랜치에 upstream `mesh2motion-assets@9ba8216`의 human 카테고리 CC0 파일 98개를 `vendor/mesh2motion/`에 벤더링(+`SOURCES.md`). blender@79cc268 |
| 2026-09-03 | Phase 5 B2 완료 — Blender에서 `human-mannequin-female.blend`·`rig-human.blend` linked-library 검증(둘 다 0개, CC-SA 미참조). **스켈레톤이 ADR-003 초안과 다름을 발견** — "Rigify `DEF-*` 71본"이 아니라 deform 66본 UE식 네이밍(`DEF-` 없음) + `rig-human.blend`은 Rigify 아닌 수제 컨트롤 릭(`DRV_*`/`CTRL_*` 레이어). ADR-003·requirements·architecture·guidelines·glossary·`SOURCES.md` 정정 |
| 2026-09-03 | Phase 5 커버리지 감사표 작성 — 이전 세션에서 숫자("88/2")만 남고 실제 대응표가 없던 것을 재구성. Godot 클립 참조 85개(`ual1` 42 + `ual2` 42 + `custom` 1)를 Quaternius 팩 액션 87개 + M2M 클립별 `.blend` 79개에 매핑. 결과: Quaternius 직접 70 / Quaternius 리네임 9 / `_RM` root베이크 3(`ClimbUp_1m`·`Shield_Dash`·`Sword_Dash`) / M2M 갭 대체 2(`Idle_No`→`Reject`, `Sword_Heavy_Combo`→`Sword_Attack_Air_Vertical`) / 자체 저작 1(`Hang`). `m2m` 라이브러리는 upstream 정본 이름 유지. `plan/phase-5/motion-lab-plan-phase-5-coverage-audit.md` |
| 2026-09-03 | Phase 5 B3 완료 — Blender 파일 구성. `vendor/.../rig-human.blend`(CTRL_COG 컨트롤 릭 141본 + Mannequin 메시) → `characters/rig-human-v2.blend` 복사. M2M 갭 클립 3개(`reject`/`sword-attack-air-vertical`/`rest-pose`)를 `animations/`로 복사. 그 3개의 라이브러리 override 참조가 upstream 저자 Windows 절대경로(`C:\git\...\rig-human.blend`)라 basename 매칭 relink 스크립트로 `//../characters/rig-human-v2.blend` 재지정, override·액션 해소 확인 |
| 2026-09-03 | Phase 5 설계 개정 ([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)) — 단일 `m2m.glb` 병합 폐기 → 출처별 2개 라이브러리. B3에서 벤더 파일 구조 조사 결과: Quaternius 팩(87 액션)은 deform 66본 직접 키잉·제약 0개로 무손질에 가깝게 쓸 수 있고, M2M 자체 클립만 컨트롤 릭 키잉이라 굽기 필요. `.glb`는 부분 갱신 불가라 통짜 병합 시 클립 하나 수정에도 전체 재빌드+큰 LFS blob 재커밋. → `quaternius.glb`(팩 프루닝 82개, 동결) + `m2m.glb`(M2M 클립 4개, 가변). `custom/Hang`→`m2m/Ledge_Hang`으로 자체 저작 클립 0개. 커스텀 병합 스크립트 불필요. ADR-004 작성 + 위키 requirements/architecture/guidelines/glossary/통합 스냅샷 3개 + 커버리지 감사표 전면 개정(A6) |
| 2026-09-03 | Phase 5 B4~B7 완료 — `blender/scripts/build-quaternius.py`: Quaternius 팩 87액션 → 드랍 5 + `_RM` 3개 root 트랙 제거·리네임 → `quaternius.glb`(82클립, 5.2MB, 66본, mesh 없음). `build-m2m.py`: M2M 클립 4개(`ledge-hang` 추가 복사·relink 포함)를 컨트롤 릭 베이스에 append → `export_def_bones` 베이크 → `m2m.glb`(4클립, 0.3MB). 두 glb 66본 스켈레톤 이름·순서 동일. **발견**: 일부 팩 액션(`Crouch_Walk`)이 오브젝트명과 겹치는 빈 두 번째 slot을 가져 NLA strip이 빈 slot에 자동 바인딩→2키프레임 export되던 것을, fcurve를 실제 가진 slot으로 `action_slot` 명시 바인딩해 해결. `mannequin_f`/`custom`/`ual1`/`ual2` `.blend` `git rm`(LFS 이력 보존). blender@11dc62f(B3 stage)·@8507216(빌드+폐지), `feat/mesh2motion-animation-source` 브랜치, push 안 함 |
| 2026-09-03 | Phase 5 B8 (계획 외 누락분) — B4/B5가 armature-only만 내놓아 Godot 렌더용 캐릭터 메시가 없던 것을 발견. `blender/scripts/build-character.py`: `rig-human-v2.blend`에서 Armature+`Mannequin` 선택, 액션 제거, `export_def_bones`로 141본→66 deform본 → `godot-test/assets/characters/mannequin.glb`(0.49MB). 스켈레톤 66본이 `quaternius.glb`/`m2m.glb`와 이름·순서까지 동일함을 확인. 벤더 Mannequin이 validator 수정 대상 지오메트리를 갖고 있어 export 전 `mesh.validate()` 호출. 파일명 `mannequin.glb` 확정. blender@7bb7807, push 안 함 |
| 2026-09-03 | Phase 5 C·D1 완료 — `godot-test` `feat/mesh2motion-animation-source`(godot의 3.x 브랜치 `feat/custom-blender-pipeline` 팁에서 분기, 미병합 3커밋 이어받음). 클립 참조 전면 remap: [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit) 리네임 목록대로 `ual1`/`ual2`→`quaternius` prefix 치환 + 이름 변경 13개 + 갭 3개(`Idle_No`→`m2m/Reject`, `Sword_Heavy_Combo`→`m2m/Sword_Attack_Air_Vertical`, `custom/Hang`→`m2m/Ledge_Hang`). `anim_set.gd`(38)·`player.gd`(104)·`player.tscn`(ExtResource/libraries)·`stage.gd`·`dummy.gd`·`test_playground.gd`. `mannequin_f`/`ual*`/`custom` `.glb`+`.import` 제거, `mannequin.glb` 배치(`.import`는 scene 임포터), `LICENSE-quaternius.txt` 유지. **C7**: `HANG_DROP` 1.85→2.08·`HANG_WALL_GAP` 0.25→0.12 — `Ledge Hang` 포즈 Blender 실측(손이 원점 위 2.08m·앞 0.12m, 몸통 전체 원점 뒤). **C8**(parkour 실클립)은 범위 제외. 헤드리스 골든패스 실패 0건·에러 0건·스켈레톤 66본·두 라이브러리 클립 전량 참조. godot@3a34d2c, push 안 함. D2(사용자 시각 확인) 대기 |
| 2026-09-03 | Phase 5 D2 육안 확인 + 애니메이션 재생 다듬기 — 메시·이동·전투는 정상. 이슈 3건 대응: ① `quaternius`/`m2m` 빌드가 루프 플래그 없이 export돼 이동·유지 클립이 한 사이클 후 굳던 것 → `anim_set.gd`가 스탠스 BlendSpace 클립 전량 + `_play(hold)` 클립을 `LOOP_LINEAR`로(godot@14d33c8, `test_playground.gd`에 "클립 끝나도 계속 재생" 검사 추가). ② 시작→유지 동작 전환에서 OneShot이 shot 입력을 기본 블렌드(idle/walk)로 페이드아웃해 자세가 샘 + ③ 클립이 한 프레임에 툭 바뀌며 움찔(12~18°) → OneShot의 shot 입력을 `ActionA`/`ActionB`+`ActionMix`(Transition, xfade 0.14) 구조로 교체, 유지 자세 얽힌 전환은 재발사 없이 슬롯 교체·크로스페이드, 순수 콤보(`_Rec`)만 종전 재발사 유지(godot@a603fdc). 이음매 프레임당 변화 1~3°로 감소, 골든패스 실패 0 유지. **잔여 감 조정은 사용자 요청으로 후속 작업 분리.** blender·godot 브랜치 여전히 push 안 함 |
| 2026-09-03 | Phase 5 C13 — blender 저작 파일 이름 통일(vendor 트리는 불변). `characters/rig-human-v2.blend`→`characters/mannequin.blend`(출력 `mannequin.glb`와 동일 베이스네임), `animations/animation-human-{reject,rest-pose,ledge-hang,sword-attack-air-vertical}.blend`→`animations/m2m-*.blend`(= `m2m.glb` 소스 표시). 클립 4개 override를 `//../characters/mannequin.blend`로 relink, `build-m2m.py`(`CLIPS`를 vendor명→작업본명 매핑 리스트로)·`build-character.py` 경로 갱신. 3개 빌드 재실행 → glb 3개 바이트 동일(godot-test diff 0). `blender/PIPELINE.md` 신설(소스→스크립트→출력 지도). 위키 repo-structure·asset-naming(FR-ML-080/081)·requirements 스냅샷·커버리지 감사표 경로 갱신. glb 내부 클립명·출력 glb명은 코드/감사표/ADR 참조값이라 불변 |
| 2026-09-03 | Phase 5 B9/A7 ([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)) — 애니 클립을 `blender/animations/<출처>/`(디렉토리로 출처 분리, 접두사 폐지)로 관리. `m2m` 4개 `animations/m2m-*.blend`→`animations/m2m/*.blend`(relink, blender@d911606). `scripts/extract-quaternius.py`(run-once)로 Quaternius 팩 82클립을 `animations/quaternius/*.blend`(자체 완결, 23.7MB LFS)로 1회 추출 — DROP 5·`_RM` 3개 root 베이크아웃은 추출 시점 반영(blender@6cb1f9b). `build-quaternius.py`를 82파일 순회 빌드로 재작성(`CLIPS` 82행 정본, DROP/RM 분기 제거; `build-m2m.py`와 구조 동일), `PIPELINE.md`·`README.md` 갱신(blender@4eb71a2). **`quaternius.glb`·`m2m.glb`·`mannequin.glb` 바이트 동일**·골든패스 실패 0·3 glb 스켈레톤 66본 동일 재검증. ADR-005 작성 + ADR-004 quaternius 빌드소스·동결 개정 + 위키 requirements/architecture/guidelines/glossary/plan/감사표/스냅샷 reframe(wiki@051bad6 외). vendor 번들은 재추출 소스로 유지. push 안 함 |
| 2026-09-03 | Phase 5 push + PR — wiki 20커밋(ADR-002~005 + Phase 5 문서 개정 전량) `main`→`origin/master`. blender `feat/mesh2motion-animation-source`(10커밋) push + [PR #3](https://github.com/align-seongjun/motion-lab-blender/pull/3), godot `feat/mesh2motion-animation-source`(3커밋) push + [PR #5](https://github.com/align-seongjun/motion-lab-godot/pull/5). Phase 3.x(`feat/custom-blender-pipeline`)는 이미 두 레포 origin/main에 머지 완료 상태였음 → godot PR엔 Phase 5 커밋만 깔끔하게 올라감("이슈 #1~#3 함께 정리" 메모는 이 머지 전 작성분). 잔여 3.x 열린 이슈 5건(blender #1, godot #1/#2/#3, wiki #1)에 머지 PR·후속 대체 작업 참조 코멘트 달고 close. Phase 5는 plan 문서 추적이라 소급 이슈 미생성, 애니 재생 감 조정 후속 이슈도 사용자 판단으로 미생성. 두 PR 사용자 머지 대기 |
| 2026-09-03 | Phase 5 마감 — blender 브랜치에 이전 세션에서 새어든 `Co-Authored-By: Claude` 트레일러 2커밋(`11dc62f`/`8507216`, `~/.claude/CLAUDE.md` 규칙 위반)을 `git filter-branch --msg-filter`로 제거(파일 트리 불변 확인), 단독 미머지 브랜치라 `--force-with-lease` push. 이후 사용자가 두 PR 머지 — blender [#3](https://github.com/align-seongjun/motion-lab-blender/pull/3) → `main@52eb312`, godot [#5](https://github.com/align-seongjun/motion-lab-godot/pull/5) → `main@c7c1db1`(둘 다 merge commit). 로컬 `main` fast-forward, 머지된 `feat/mesh2motion-animation-source` 로컬 브랜치 삭제. Phase 5 확인 `[x]`(이관 완료 판정 — 메시·이동·전투 육안 정상, 애니 재생 감 조정만 후속). 착수 대기 Phase 없음 |
