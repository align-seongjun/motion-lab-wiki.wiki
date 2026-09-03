# Phase 5 — 애니메이션·리그 소스 mesh2motion 전면 이관

> 근거: [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) ·
> [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)

## 목표

`ual1`/`ual2`/`custom` 3개 애니메이션 라이브러리와 `mannequin_f` 리그를 폐지하고,
[Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)의
마네킹 여성 리그(`rig-human.blend` 수제 컨트롤 릭 + deform 66본)와,
**출처별 2개 애니메이션 라이브러리**로 이관한다([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)):
`quaternius.glb` + `m2m.glb`, 둘 다 `blender/animations/<출처>/` 클립별 `.blend`에서 빌드.

## 선행 관계

Phase 4(추가 에셋 확장)보다 **먼저** 진행한다 — 게임 장르/플랫폼과 무관한
소스 정비이고, Phase 4의 확장은 이 정비된 파이프라인 위에서 이뤄지는 게 낫다.

## 범위

- 애니 소스를 Mesh2Motion CC0 벤더 트리로 일원화(같은 Quaternius 풀을 `ual*` + `custom` 두 갈래로 관리하던 것 정리)
- 애니 라이브러리를 출처별 2개로 재구성 — `quaternius` / `m2m`, 둘 다 `blender/animations/<출처>/` 클립별 `.blend`에서 빌드 ([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)·[ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files))
- 캐릭터 리그 교체(구 `mannequin_f` UE식 65본 → M2M deform 66본, UE식 네이밍 유지 + `DRV_*`/`CTRL_*` 저작 레이어)
- 자체 저작 클립 폐기(`custom/Hang` → `m2m/Ledge_Hang`)
- Godot 검증 플레이그라운드의 클립 참조 전면 remap
- parkour 흉내 동작을 실제 클립으로 교체(선택, C8)

## 작업 항목

### A. 위키 문서 개정 (`motion-lab-wiki`, main 직접 커밋)

- [x] A1. ADR-003 작성 + `adr-index` 갱신 + ADR-002 Superseded 표시 — 2026-09-03
- [x] A2. requirements 개정 — animation-library(FR-ML-010/011 + 저작 분기 표), character-rig(FR-ML-001/002),
  licensing(FR-ML-090/091 + 출처 체인), export-pipeline·asset-naming, overview·validation 잔여 참조 정리
  → `requirements-index` → 통합 스냅샷 — 2026-09-03
- [x] A3. architecture 개정 — repo-structure(`blender/vendor/mesh2motion/` 섹션), animation-tree(`m2m/` 참조 규칙),
  tech-stack(Mesh2Motion 소스·Rigify·`combine-and-export.py`), climbing-system(실제 parkour 클립·`m2m/Ledge_Hang`)
  → 통합 스냅샷 + ADR 표 002/003 반영 — 2026-09-03
- [x] A4. guidelines 개정 — asset-lifecycle(벤더링 섹션 신설, `combine-and-export.py` 병합 파이프라인)
  → 통합 `motion-lab-development-guidelines.md` + 프로젝트 `02-motion-lab/CLAUDE.md` `blender/` 행 — 2026-09-03
- [x] A5. glossary — `mesh2motion`/`m2m`/`Rigify`/`DEF- 본`/`벤더링` 추가, `UAL`/`custom`은 "(폐지)" 표시로 보존 — 2026-09-03
- [x] A6. ADR-004 작성(출처별 2개 라이브러리, 단일 `m2m.glb` 병합 폐기) + adr-index/통합 스냅샷 ADR 표 + ADR-003/002에 개정 주석. requirements(animation-library FR-ML-010/011·저작 분기 표, character-rig, export-pipeline FR-ML-020, asset-naming FR-ML-080/081, validation FR-ML-072, licensing, overview, requirements-index) / architecture(animation-tree, climbing-system, tech-stack, repo-structure) / guidelines(asset-lifecycle) / glossary(`quaternius` 신설, `m2m`·`custom`·`UAL` 개정) → 통합 스냅샷 3개. 커버리지 감사표를 `quaternius`/`m2m` 2라이브러리 기준으로 전면 개정. plan/overview 잔여 참조 — 2026-09-03
- [x] A7. **ADR-005 작성** (애니 클립을 `animations/<출처>/` 클립별 `.blend`로 관리, ADR-004의 quaternius 빌드 소스·동결 개정) + adr-index/architecture 스냅샷 ADR 표 + ADR-004 상태 주석·결정 표·근거. requirements(animation-library 성격 표·FR-ML-010·저작 분기 표, export-pipeline FR-ML-020, asset-naming 제약, overview) / architecture(repo-structure, tech-stack) / guidelines(asset-lifecycle) / glossary(`quaternius`·`m2m`) → 통합 스냅샷 3개. 커버리지 감사표 빌드 대상 블록. progress — 2026-09-03

### B. `blender/` 레포 (브랜치 `feat/mesh2motion-animation-source`)

- [x] B1. 브랜치 생성 + `vendor/mesh2motion/`에 **human 카테고리 CC0 파일만** 선별 복사 + `SOURCES.md`
  (upstream URL·커밋 SHA `9ba8216`·파일별 CC0·제외 항목 명기) — blender@79cc268 2026-09-03.
  `animation-human-*.blend`는 79개 전량 벤더링(B4에서 병합 대상 선별). 계획 목록 외
  추가: `python-scripts/README.md`, `ANIMATOR-README/*.png`(본문 의존).

  **벤더링 대상 (human only):**
  - `rigs/rig-human.blend` — human 마스터 릭(스켈레톤 + 모델 + 기본 애니)
  - `rigs/human/animation-human-*.blend` — Mesh2Motion human 추가 클립 (B4에서 커버리지 기준 하위 선별)
  - `rigs/human-pose/human-poses.blend` — 포즈 레퍼런스
  - `rig-variations/human-mannequin-female.blend` — 마네킹 여성 메시(캐릭터)
  - `rig-bone-templates/rigify-human-template.{blend,glb}` + `game-ready-fix.txt`
  - `CC0-packs/Quaternius/Quaternius-human-packs.blend` + `License.txt`
  - `3d-models/model-mannequin-female.blend` — 마네킹 여성 모델링 원본 (선택)
  - `python-scripts/combine-and-export.py` (+ `rename-bones-map.py`, `library-override-fix.py`)
  - 루트 `LICENSE`, `ANIMATOR-README.md`, `MODELER-README.md`

  **제외:** 다른 종족 릭(`rig-{bird,dragon,fox,horse,kaiju,shark,snake,spider}*`,
  대응 `rig-variations`/`3d-models`), CC-BY-SA 서브트리(`3d-models/CC-SA/`,
  `rig-variations/human-{sintel,sophia,jay,bunny}.blend`), `CC0-packs/psx-lowpoly/`,
  `graphic-design/`

  **미결 → 해소**: 빌드 대상은 [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit)로
  한정한다. [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)로
  출처별 2개 라이브러리로 개정 — `quaternius.glb`(Quaternius 팩 82개) + `m2m.glb`(M2M
  클립 4개: `reject`/`sword-attack-air-vertical`/`rest-pose`/`ledge-hang`).
  Quaternius 팩은 단일 `.blend`에 액션 다발이라 액션 단위 프루닝은 빌드 단계에서
  처리(B4). M2M 클립별 `.blend` 나머지 75개는 C8 진행 시 추가.
- [x] B2. linked-library 검증 (Blender) — 2026-09-03. `human-mannequin-female.blend`·
  `rig-human.blend` 모두 linked library 0개·missing file 0개·override 0개, CC-SA 미참조. ✅
  **발견**: 스켈레톤이 ADR-003 서술("Rigify deform `DEF-*` 71본")과 달랐다 —
  실제는 deform 66본 UE식 네이밍(`DEF-` 없음, 구 `mannequin_f`와 같은 계열, +1본),
  `rig-human.blend`은 Rigify 아닌 수제 컨트롤 릭(deform 66 + `DRV_*` 66 +
  `CTRL_*`/`POLE_*`, deform가 `COPY_TRANSFORMS`로 `DRV_*` 추종). ADR-003 및
  requirements/architecture/guidelines/glossary 통합·세분화 문서를 이에 맞게 정정함
  (wiki 커밋). 저작·remap 전제(네이밍 UE식 유지 → 클립 이름 사실상 1:1)는 오히려 강화.
- [x] B3. 저작 파일 구성 — 2026-09-03.
  - `vendor/.../rigs/rig-human.blend`(CTRL_COG 컨트롤 릭 + Mannequin 메시, 본 141 = deform 66 + DRV 66 + IK 컨트롤) → `characters/rig-human-v2.blend` 복사.
  - 병합 소스 M2M 클립 3개(`animation-human-{reject,sword-attack-air-vertical,rest-pose}.blend`)를 `animations/`로 복사.
  - **발견**: 그 3개의 라이브러리 override 참조가 `//` 상대경로가 아니라 upstream 저자 머신의 Windows 절대경로(`C:\git\mesh2motion-assets\rigs\rig-human.blend`)였다 — 벤더 `library-override-fix.py`의 `startswith("//")` 조건으론 안 잡힘. basename 매칭으로 relink 스크립트 작성해 `//../characters/rig-human-v2.blend`로 재지정, override(armature/Mannequin)·액션 해소 확인(`is_missing=false`).
  - Quaternius 팩은 편집 불필요한 vendor 스냅샷이라 복사하지 않음 — `quaternius.glb` 빌드가 vendor 경로에서 직접 읽는다.
  - `mannequin_f.blend`·`ual*.blend`·`custom.blend` 폐지는 B6. `.gitattributes`는 `*.blend` LFS 전역 커버라 변경 없음.
  - **[ADR-004](motion-lab-adr-004-provenance-split-animation-libraries) 반영**: `custom/Hang` → `m2m/Ledge_Hang`으로 결정되어 `animation-human-ledge-hang.blend`가 `m2m` 소스 4번째로 추가됨 → B4에서 `animations/`로 복사·relink.
- [x] B4. **`quaternius.glb` 빌드** — blender@8507216 2026-09-03. `blender/scripts/build-quaternius.py`:
  `Quaternius-human-packs.blend`(87 액션) → 드랍 5(`Idle_ShakeOff` 미참조 + `Roll_RM`/`Hit_Knockback_RM`/`Sword_Attack_RM`/`Sword_Regular_C_RM`) →
  `_RM` 3개(`ClimbUp_1m_RM`/`Shield_Dash_RM`/`Sword_Dash_RM`)의 `pose.bones["root"].*` fcurve 전부 제거(제자리화, 다른 로코모션 클립과 동일) + `_RM` 떼서 리네임 →
  82개를 NLA 트랙으로 armature에 실어 `export_def_bones=True`로 export. `godot-test/assets/animations/quaternius.glb`(5.2MB, 66본, mesh 없음).
  **발견**: 일부 팩 액션(`Crouch_Walk` 등)이 오브젝트명(`Armature`)과 이름이 겹치는 빈 두 번째 slot을 갖고 있어, NLA strip이 그 빈 slot에 자동 바인딩되면 클립이 2키프레임으로 export됨 → strip마다 fcurve를 실제로 가진 slot으로 `action_slot` 명시 바인딩. 정적 조준 포즈(`Pistol_Aim_*` 3개)는 원본이 무모션이라 2키가 정상.
- [x] B5. **`m2m.glb` 빌드** — blender@8507216 2026-09-03. `blender/scripts/build-m2m.py`:
  `animation-human-ledge-hang.blend`를 `animations/`로 복사·relink(basename 매칭) → M2M 클립 `.blend` 4개(`reject`/`sword-attack-air-vertical`/`rest-pose`/`ledge-hang`) 액션을 `rig-human-v2.blend`(컨트롤 릭) 베이스에 append → NLA(위 slot 바인딩 동일) → `export_def_bones`가 제약 결과를 deform로 샘플·베이크 →
  액션명 공백 정규화(`Rest Pose`→`Rest_Pose`, `Ledge Hang`→`Ledge_Hang`) → `godot-test/assets/animations/m2m.glb`(0.3MB, 66본, mesh 없음). 두 glb의 66본 스켈레톤은 이름·순서까지 동일.
- [x] B6. blender@8507216 2026-09-03 — `characters/mannequin_f.blend`·`animations/{custom,ual1,ual2}.blend` `git rm`(LFS 이력 보존). `.gitignore`(`*.blend1`)·`.gitattributes`(`*.blend` LFS 전역)는 이미 커버라 변경 없음. `.blend1` 잔여 정리.
- [x] B7. 커밋 2건 — blender@11dc62f(B3 저작 파일 stage), blender@8507216(B4/B5 빌드 스크립트 + B6 폐지). 아직 push 안 함.
- [x] B9. **Quaternius 팩을 클립별 `.blend`로 추출** ([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)) — `m2m` 4개를 `animations/m2m/`로 이동(접두사 제거·relink, blender@d911606). `scripts/extract-quaternius.py`(run-once)로 팩 82클립을 `animations/quaternius/*.blend`(자체 완결, 23.7MB LFS)로 1회 추출 — DROP 5·`_RM` 3개 root 베이크아웃 반영, blender@6cb1f9b. `build-quaternius.py`를 82파일 순회 빌드로 재작성(`CLIPS` 82행 = 정본, DROP/RM 분기 제거), `PIPELINE.md`·`README.md` 갱신, blender@4eb71a2. `quaternius.glb`·`m2m.glb`·`mannequin.glb` **바이트 동일** 재검증, 골든패스 실패 0, 3 glb 스켈레톤 66본 동일. push 안 함. B4의 DROP/RM 로직은 이 단계로 이동
- [x] B8. **캐릭터 메시 빌드** — blender@7bb7807 2026-09-03. B4/B5가 armature-only만 내놓아 Godot에 렌더할 캐릭터 메시가 없던 누락분. `scripts/build-character.py`: `rig-human-v2.blend`에서 Armature + `Mannequin` 메시 선택(컨트롤 릭 위젯 메시 제외), 액션 전량 제거, `export_def_bones`로 141본 → 66 deform본 → `godot-test/assets/characters/mannequin.glb`(0.49MB). 스켈레톤 66본이 `quaternius.glb`/`m2m.glb`와 이름·순서까지 동일함을 확인. 벤더 Mannequin이 validator가 고쳐야 하는 지오메트리를 갖고 있어 export 전 `mesh.validate()` 호출. 파일명 `mannequin.glb` 확정(구 `mannequin_f.glb`와 구분, uid 신규).

### C. `godot-test/` 레포 (브랜치 `feat/mesh2motion-animation-source`)

> C3~C6·C9의 클립명 교체는 전부 [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit)의
> "리네임 목록"을 따른다 — `직접`은 `ual1|ual2` → `quaternius` prefix 치환, 아래 15개만
> 이름도 바뀐다(그중 `Idle_No`/`Sword_Heavy_Combo`/`Hang`/`A_TPose`는 `m2m/`로).
> `player.gd` 참조는 grep 기준 84곳(테스트 코드 포함하면 더 많음).

- [x] C1. 브랜치 생성 — `feat/mesh2motion-animation-source` (godot@`feat/custom-blender-pipeline` 팁에서 분기, Phase 3.x 미병합분 이어받음)
- [x] C2. 애셋 배치 — `quaternius.glb`·`m2m.glb`(`.import` `importer=animation_library`) + `mannequin.glb`(`importer=scene`, [B8](#b-blender-레포-브랜치-featmesh2motion-animation-source) 산출) 배치, `ual1`/`ual2`/`custom` `.glb`+`.import`·`mannequin_f.glb` 제거. `LICENSE-mesh2motion.txt` 추가, `LICENSE-quaternius.txt` 유지(여전히 `quaternius.glb`의 출처). 파일명 `mannequin.glb` 확정. 궤도 이탈 `exported-model.glb`(구 세션 수동 export 잔여물) 제거
- [x] C3. `player.tscn` — ExtResource 3개→2개(`quaternius`/`m2m`), `libraries/custom` 삭제 + `libraries/ual1`/`ual2`→`libraries/quaternius`/`m2m`, `Mannequin` 인스턴스 → `mannequin.glb`. (AnimationTree는 이 파일에 클립명 없음 — `anim_set.gd`가 런타임 조립)
- [x] C4. `anim_set.gd` — `STANCES` 포인트 테이블(38곳) + `FORCE_LOOP` + `ActionAnim` 기본 클립 remap
- [x] C5. `player.gd` — 클립 참조 104곳 remap([커버리지 감사표](motion-lab-plan-phase-5-coverage-audit) 리네임 목록 적용: prefix 치환 + 이름 변경 13 + 갭 3(`m2m/Reject`·`m2m/Sword_Attack_Air_Vertical`·`m2m/Ledge_Hang`)). 상단 docstring도 갱신
- [x] C6. `stage.gd`(preload 3개 + `add_animation_library` 2개) + `dummy.gd`(`quaternius/Idle_A`) remap
- [x] C7. `HANG_DROP` 1.85→**2.08**, `HANG_WALL_GAP` 0.25→**0.12** — `animation-human-ledge-hang.blend`의 `Ledge Hang` 포즈를 Blender에서 실측(손이 원점 위 2.08m·앞 0.12m, 몸통 전체가 원점 뒤). 구 custom 클립보다 팔을 곧게 편 매달림
- [ ] C8. (선택) `_start_climb`/`_advance_climb` 실제 클립 교체 — **이번 이관 범위에서 제외**. parkour 클립(`Climb_Wall` 등) 도입은 별도 작업으로 미룸. `_start_climb` 주석("넘어가기용 클립이 아직 없어")은 그대로 유효
- [x] C9. `test_playground.gd` — 기대 클립명 갱신, 커버리지 루프 `["quaternius", "m2m"]` 순회 + `m2m/Rest_Pose` 제외 필터(구 `A_TPose`)
- [x] C10. 헤드리스 골든패스 — 실패 0건, 에러/경고 0건, 스켈레톤 66본, 두 라이브러리 클립 전량 참조 확인
- [x] C11. 커밋 — godot@3a34d2c (push 안 함)
- [~] C12. (D2 후속) 애니메이션 재생 다듬기 — 루프 플래그 이관(godot@14d33c8), 유지
  동작 전환 매끄럽게(godot@a603fdc: OneShot shot 입력을 `ActionA`/`ActionB` +
  `ActionMix` Transition으로 교체, 시작→유지·유지→종료 크로스페이드). D2 육안
  확인에서 나온 지적(자세 튐·움찔) 대응분. **추가 튜닝은 별도 작업으로 미룸** —
  기능/이관 자체는 완결, 감(感) 조정만 남음
- [x] C13. blender 저작 파일 이름 통일 — vendor는 그대로 두고 프로젝트가 실제 쓰는
  파일만: `characters/rig-human-v2.blend` → `characters/mannequin.blend`(출력 glb와 동일),
  `animations/animation-human-*.blend` 4개 → `animations/m2m-*.blend`(= `m2m.glb` 소스 표시).
  4개 클립의 override를 `//../characters/mannequin.blend`로 relink, `build-m2m.py`
  `CLIPS`(vendor명→작업본명 매핑)·`build-character.py` 경로 갱신, 3개 빌드 재검증
  (glb 바이트 동일), `blender/PIPELINE.md`(소스→스크립트→출력 지도) 신설. glb 내부
  클립 이름·출력 glb 이름은 코드/감사표/ADR 참조값이라 불변.
  (이후 B9에서 `m2m-*.blend` → `animations/m2m/*.blend`로 재정리 — 출처를 접두사가 아닌 디렉토리로)

### D. 통합 검증·문서 마감

- [x] D1. 전체 헤드리스 골든패스 실패 0건 + 커버리지 통과(`quaternius` 82 + `m2m` 3(−`Rest_Pose`) 전량 참조) — 2026-09-03
- [~] D2. Godot 에디터 육안 확인 (사용자) — 캐릭터 메시·이동·전투는 확인됨. 애니메이션
  재생 이슈 3건 제기→대응(C12). 잔여 감 조정은 사용자 요청으로 **후속 작업으로 분리**,
  이관 완료 판정은 이대로 진행
- [x] D3. `progress.md` 갱신 — 2026-09-03

## 완료 기준

헤드리스 골든패스 실패 0건 + 커버리지 검사 통과(`quaternius`·`m2m` 전량 사용) +
사용자 시각 확인(메시·이동·전투 정상, 애니메이션 재생 감 조정은 후속 작업으로 분리) +
위키 세분화/통합 문서 정합성 확보(ADR-003/004와 requirements/guidelines가 어긋나지 않음).
