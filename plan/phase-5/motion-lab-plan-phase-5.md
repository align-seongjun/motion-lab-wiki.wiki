# Phase 5 — 애니메이션·리그 소스 mesh2motion 전면 이관

> 근거: [ADR-003](motion-lab-adr-003-mesh2motion-animation-source)

## 목표

`ual1`/`ual2`/`custom` 3개 애니메이션 라이브러리와 `mannequin_f` 리그를 폐지하고,
[Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)(CC0)의
마네킹 여성 리그(`rig-human.blend` 수제 컨트롤 릭 + deform 66본) + Quaternius human 팩
+ Mesh2Motion 추가 클립을 병합한 **단일 애니메이션 라이브러리**로 이관한다.

## 선행 관계

Phase 4(추가 에셋 확장)보다 **먼저** 진행한다 — 게임 장르/플랫폼과 무관한
소스 정비이고, Phase 4의 확장은 이 정비된 파이프라인 위에서 이뤄지는 게 낫다.

## 범위

- 애니 소스 일원화(같은 Quaternius 풀을 `ual*` + `custom` 두 갈래로 관리하던 것 통합)
- 캐릭터 리그 교체(구 `mannequin_f` UE식 65본 → M2M deform 66본, UE식 네이밍 유지 + `DRV_*`/`CTRL_*` 저작 레이어)
- 저작 파이프라인 교체(`custom.blend` 단일 파일 → 클립별 `.blend` + `combine-and-export.py`)
- Godot 검증 플레이그라운드의 클립 참조 전면 remap
- parkour 흉내 동작을 실제 클립으로 교체(선택)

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

  **미결 → 해소**: 병합 대상은 [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit)로
  한정한다(Godot 참조 85개 → Quaternius 팩 79 + M2M 클립 3 + 자체 저작 `Hang` 1).
  Quaternius 팩은 단일 `.blend`에 액션 다발이라 액션 단위 프루닝은 병합/임포트
  단계에서 처리(B4). M2M 클립별 `.blend` 나머지 76개는 C8 진행 시 추가.
- [x] B2. linked-library 검증 (Blender) — 2026-09-03. `human-mannequin-female.blend`·
  `rig-human.blend` 모두 linked library 0개·missing file 0개·override 0개, CC-SA 미참조. ✅
  **발견**: 스켈레톤이 ADR-003 서술("Rigify deform `DEF-*` 71본")과 달랐다 —
  실제는 deform 66본 UE식 네이밍(`DEF-` 없음, 구 `mannequin_f`와 같은 계열, +1본),
  `rig-human.blend`은 Rigify 아닌 수제 컨트롤 릭(deform 66 + `DRV_*` 66 +
  `CTRL_*`/`POLE_*`, deform가 `COPY_TRANSFORMS`로 `DRV_*` 추종). ADR-003 및
  requirements/architecture/guidelines/glossary 통합·세분화 문서를 이에 맞게 정정함
  (wiki 커밋). 저작·remap 전제(네이밍 UE식 유지 → 클립 이름 사실상 1:1)는 오히려 강화.
- [ ] B3. 저작 파일 구성 — 캐릭터를 `characters/`에 배치(신규 파일명), `animations/`에 병합 소스 정리
- [ ] B4. [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit)의 "B4 병합 대상"대로 Quaternius 팩 액션 프루닝 + `animation-human-{reject,sword-attack-air-vertical,rest-pose}.blend` 선별 → `combine-and-export.py`로 단일 `m2m.glb` 병합 export. M2M 클립별 액션명 공백은 `Underscore_Case`로 정규화
- [ ] B5. 갭 2개 대체 반영 — `Idle_No`→`Reject`, `Sword_Heavy_Combo`→`Sword_Attack_Air_Vertical`;
  `_RM`만 있는 클립(`Shield_Dash`/`Sword_Dash`/`ClimbUp_1m`)은 root 베이크아웃
- [ ] B6. `mannequin_f.blend`·`custom.blend`·`ual1.blend`·`ual2.blend` 폐지(git 이력 보존) + `.gitignore`/`.gitattributes` 정리
- [ ] B7. 커밋 (인과관계 메시지)

### C. `godot-test/` 레포 (브랜치 `feat/mesh2motion-animation-source`)

> C3~C6·C9의 클립명 교체는 전부 [커버리지 감사표](motion-lab-plan-phase-5-coverage-audit)의
> "리네임 목록"을 따른다 — 15개만 이름이 바뀌고 나머지는 `ual1|ual2` → `m2m` prefix 치환.
> `player.gd` 참조는 grep 기준 84곳(테스트 코드 포함하면 더 많음).

- [ ] C1. 브랜치 생성
- [ ] C2. 새 캐릭터 `.glb` + 단일 애니 라이브러리 `.glb` 배치, `ual1`/`ual2`/`custom` `.glb`+`.import` 제거
- [ ] C3. `player.tscn` — `AnimationLibrary` ExtResource·`libraries/*` 항목·`AnimationTree` 블렌드 노드 클립명 교체, `Mannequin` 노드 메시 교체
- [ ] C4. `anim_set.gd` — `STANCES` 포인트 테이블 + `FORCE_LOOP` 클립명 remap
- [ ] C5. `player.gd` — 클립 참조 ~90곳 remap(`STANCE_KEYS`·`EMOTE_KEYS`·전투·구역·climb/hang)
- [ ] C6. `scenes/stage/stage.gd`·`scenes/stage/dummy.gd` remap
- [ ] C7. `HANG_DROP`/`HANG_WALL_GAP` 재실측 — `Ledge_Hang` 포즈 기준
- [ ] C8. (선택) `_start_climb`/`_advance_climb`를 실제 클립(`Climb_Wall`·`ClimbUp_1m_RM`·`Land_Three_Point`)으로 교체 — 범위 판단 후 별 task로 분리 가능
- [ ] C9. `test_playground.gd` — 기대 클립명·커버리지 검사(`A_TPose`→`Rest_Pose`) 갱신
- [ ] C10. 헤드리스 골든패스 테스트 통과 확인
- [ ] C11. 커밋

### D. 통합 검증·문서 마감

- [ ] D1. 전체 헤드리스 골든패스 테스트 실패 0건 + 커버리지 검사 통과(단일 라이브러리 전량 사용)
- [ ] D2. Godot 에디터에서 캐릭터 메시·애니 블렌딩 시각 확인 (사용자)
- [ ] D3. `progress.md` 갱신 (대응 커밋 해시, 확인 체크)

## 완료 기준

헤드리스 골든패스 실패 0건 + 커버리지 검사 통과 + 사용자 시각 확인 완료 +
위키 세분화/통합 문서 정합성 확보(ADR-003과 requirements/guidelines가 어긋나지 않음).
