# Phase 5 커버리지 감사 — `ual1`/`ual2`/`custom` → `quaternius`/`m2m` 매핑

> 최초 작성일: 2026-09-03
> 근거: [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) ·
> [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries) ·
> [Phase 5 계획](motion-lab-plan-phase-5) B4/C5
> 입력: 이 표가 B4(빌드 대상 선별)와 C5(Godot 참조 remap)의 단일 소스다.

## 개요

`godot-test`가 참조하는 클립 **85개**(`ual1/` 42 + `ual2/` 42 + `custom/` 1)를
[ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)의 **출처별 2개
라이브러리**에 대응시킨 결과다:

- **`quaternius`** — `vendor/mesh2motion/CC0-packs/Quaternius/Quaternius-human-packs.blend`
  (액션 87개, deform 66본 직접 키잉). `ual1`/`ual2`가 원래 이 풀에서 갈라져 나온
  것이라 대부분 여기서 1:1로 찾힌다.
- **`m2m`** — `vendor/mesh2motion/rigs/human/animation-human-*.blend` 중 Quaternius
  풀에 없는 클립. 컨트롤 릭 키잉이라 export 시 deform로 베이크된다.

집계:

| 분류 | 수 | 라이브러리 | 처리 |
|------|----|-----------|------|
| Quaternius 팩, 이름 그대로 | 70 | `quaternius` | 프루닝 화이트리스트 포함, 코드 참조 prefix `quaternius/` |
| Quaternius 팩, 이름만 다름 | 9 | `quaternius` | 원본 액션명 유지, 코드에서 새 이름으로 remap |
| Quaternius 팩, `_RM` 변형만 존재 | 3 | `quaternius` | root 트랙 베이크아웃 후 사용 (`ClimbUp_1m`/`Shield_Dash`/`Sword_Dash`) |
| M2M 클립으로 갭 대체 | 2 | `m2m` | `Idle_No`→`Reject`, `Sword_Heavy_Combo`→`Sword_Attack_Air_Vertical` |
| `custom/Hang` → M2M 클립 | 1 | `m2m` | `custom/Hang` → `m2m/Ledge_Hang` (자체 저작 폐기, [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)) |
| 기준 포즈(커버리지 제외) | — | `m2m` | `ual*/A_TPose` → `m2m/Rest_Pose` |

→ `quaternius.glb` 82개, `m2m.glb` 4개(`Reject`/`Sword_Attack_Air_Vertical`/`Rest_Pose`/`Ledge_Hang`).

## 클립 네이밍 정책

**upstream(Quaternius/M2M) 정본 이름을 그대로 쓴다**([motion-lab-req-asset-naming](motion-lab-req-asset-naming)의
"원본 명명 유지"). 그 결과 C5는 단순 prefix 치환이 아니라 이름 치환 ~15곳을 포함한다.

- Quaternius 팩 액션명은 이미 정규형(`Underscore_Case`)이라 그대로.
- M2M 클립별 `.blend`의 공백 포함 액션명만 `Underscore_Case`로 정규화한다
  (`Rest Pose`→`Rest_Pose`, `Ledge Hang`→`Ledge_Hang`).

## 매핑표

범례 — **소스**: `Q`=Quaternius 팩, `M`=M2M 클립별 `.blend`.
**처리**: `직접`=이름 그대로, `리네임`=원본과 코드 이름이 다름, `RM베이크`=`_RM`만
있어 root 베이크아웃, `갭`=대응 없어 유사 클립 대체.

### `ual1/` (42)

| Godot 참조 | → 새 참조 | 소스 | 처리 | 비고 |
|---|---|---|---|---|
| `ual1/Crouch_Fwd` | `quaternius/Crouch_Walk` | Q | 리네임 | |
| `ual1/Crouch_Idle` | `quaternius/Crouch_Idle` | Q | 직접 | |
| `ual1/Dance` | `quaternius/Dance_Simple` | Q | 리네임 | `human-poses.blend`에 `Dance 1~5`도 있으나 미채택 |
| `ual1/Death01` | `quaternius/Death_D` | Q | 리네임 | M2M `Death_A~C`도 있으나 Quaternius 풀 유지 |
| `ual1/Driving` | `quaternius/Driving` | Q | 직접 | |
| `ual1/Fixing_Kneeling` | `quaternius/Fixing_Kneeling` | Q | 직접 | |
| `ual1/Hit_Chest` | `quaternius/Hit_Chest` | Q | 직접 | |
| `ual1/Hit_Head` | `quaternius/Hit_Head` | Q | 직접 | |
| `ual1/Idle` | `quaternius/Idle_A` | Q | 리네임 | 다수 스탠스·더미·낙하 기본 자세 |
| `ual1/Idle_Talking` | `quaternius/Idle_Talking` | Q | 직접 | |
| `ual1/Idle_Torch` | `quaternius/Idle_Torch` | Q | 직접 | |
| `ual1/Interact` | `quaternius/Interact` | Q | 직접 | |
| `ual1/Jog_Fwd` | `quaternius/Jog` | Q | 리네임 | |
| `ual1/Jump` | `quaternius/Jump_air` | Q | 리네임 | 제자리 낙하 루프. M2M `Jump_2`(아크 점프)는 별개 |
| `ual1/Jump_Land` | `quaternius/Jump_Land` | Q | 직접 | |
| `ual1/Jump_Start` | `quaternius/Jump_Start` | Q | 직접 | |
| `ual1/PickUp_Table` | `quaternius/PickUp_Table` | Q | 직접 | |
| `ual1/Pistol_Aim_Down` | `quaternius/Pistol_Aim_Down` | Q | 직접 | |
| `ual1/Pistol_Aim_Neutral` | `quaternius/Pistol_Aim_Neutral` | Q | 직접 | |
| `ual1/Pistol_Aim_Up` | `quaternius/Pistol_Aim_Up` | Q | 직접 | |
| `ual1/Pistol_Idle` | `quaternius/Pistol_Idle` | Q | 직접 | |
| `ual1/Pistol_Reload` | `quaternius/Pistol_Reload` | Q | 직접 | |
| `ual1/Pistol_Shoot` | `quaternius/Pistol_Shoot` | Q | 직접 | |
| `ual1/Punch_Cross` | `quaternius/Punch_Cross` | Q | 직접 | |
| `ual1/Punch_Jab` | `quaternius/Punch_Jab` | Q | 직접 | |
| `ual1/Push` | `quaternius/Push` | Q | 직접 | |
| `ual1/Roll` | `quaternius/Roll` | Q | 직접 | `Roll_RM`도 있음(미사용) |
| `ual1/Sitting_Enter` | `quaternius/Sitting_Enter` | Q | 직접 | |
| `ual1/Sitting_Exit` | `quaternius/Sitting_Exit` | Q | 직접 | |
| `ual1/Sitting_Idle` | `quaternius/Sitting_Idle` | Q | 직접 | |
| `ual1/Sitting_Talking` | `quaternius/Sitting_Talking` | Q | 직접 | |
| `ual1/Spell_Simple_Enter` | `quaternius/Spell_Simple_Enter` | Q | 직접 | |
| `ual1/Spell_Simple_Exit` | `quaternius/Spell_Simple_Exit` | Q | 직접 | |
| `ual1/Spell_Simple_Idle` | `quaternius/Spell_Simple_Idle` | Q | 직접 | |
| `ual1/Spell_Simple_Shoot` | `quaternius/Spell_Simple_Shoot` | Q | 직접 | |
| `ual1/Sprint` | `quaternius/Sprint` | Q | 직접 | |
| `ual1/Swim_Fwd` | `quaternius/Swim_Fwd` | Q | 직접 | |
| `ual1/Swim_Idle` | `quaternius/Swim_Idle` | Q | 직접 | |
| `ual1/Sword_Attack` | `quaternius/Sword_Attack` | Q | 직접 | `Sword_Attack_RM`도 있음(미사용) |
| `ual1/Sword_Idle` | `quaternius/Idle_Sword` | Q | 리네임 | |
| `ual1/Walk` | `quaternius/Walk` | Q | 직접 | |
| `ual1/Walk_Formal` | `quaternius/Walk_Formal` | Q | 직접 | |

### `ual2/` (42)

| Godot 참조 | → 새 참조 | 소스 | 처리 | 비고 |
|---|---|---|---|---|
| `ual2/Chest_Open` | `quaternius/Chest_Open` | Q | 직접 | |
| `ual2/ClimbUp_1m` | `quaternius/ClimbUp_1m` | Q | RM베이크 | 팩에 `ClimbUp_1m_RM`만 존재 → root 베이크아웃 |
| `ual2/Consume` | `quaternius/Consume` | Q | 직접 | M2M `Consume Item`도 있음(미사용) |
| `ual2/Farm_Harvest` | `quaternius/Farm_Harvest` | Q | 직접 | |
| `ual2/Farm_PlantSeed` | `quaternius/Farm_PlantSeed` | Q | 직접 | |
| `ual2/Farm_Watering` | `quaternius/Farm_Watering` | Q | 직접 | |
| `ual2/Hit_Knockback` | `quaternius/Hit_Knockback` | Q | 직접 | `Hit_Knockback_RM`도 있음(미사용) |
| `ual2/Idle_FoldArms` | `quaternius/Idle_FoldArms` | Q | 직접 | |
| `ual2/Idle_Lantern` | `quaternius/Idle_Lantern` | Q | 직접 | |
| `ual2/Idle_No` | `m2m/Reject` | M | 갭 | ADR-003 갭①. `animation-human-reject.blend` |
| `ual2/Idle_Rail` | `quaternius/Idle_Rail` | Q | 직접 | |
| `ual2/Idle_Rail_Call` | `quaternius/Idle_Rail_Call` | Q | 직접 | |
| `ual2/Idle_Shield` | `quaternius/Idle_Shield` | Q | 직접 | |
| `ual2/Idle_Shield_Break` | `quaternius/Idle_Shield_Break` | Q | 직접 | |
| `ual2/Idle_TalkingPhone` | `quaternius/Idle_TalkingPhone` | Q | 직접 | |
| `ual2/LayToIdle` | `quaternius/LayToIdle` | Q | 직접 | |
| `ual2/Melee_Hook` | `quaternius/Melee_Hook` | Q | 직접 | |
| `ual2/Melee_Hook_Rec` | `quaternius/Melee_Hook_Rec` | Q | 직접 | |
| `ual2/NinjaJump_Idle` | `quaternius/NinjaJump_Idle` | Q | 직접 | |
| `ual2/NinjaJump_Land` | `quaternius/NinjaJump_Land` | Q | 직접 | |
| `ual2/NinjaJump_Start` | `quaternius/NinjaJump_Start` | Q | 직접 | |
| `ual2/OverhandThrow` | `quaternius/OverhandThrow` | Q | 직접 | |
| `ual2/Shield_Dash` | `quaternius/Shield_Dash` | Q | RM베이크 | 팩에 `Shield_Dash_RM`만 존재 |
| `ual2/Shield_OneShot` | `quaternius/Shield_OneShot` | Q | 직접 | |
| `ual2/Slide` | `quaternius/Slide` | Q | 직접 | |
| `ual2/Slide_Exit` | `quaternius/Slide_Exit` | Q | 직접 | |
| `ual2/Slide_Start` | `quaternius/Slide_Start` | Q | 직접 | |
| `ual2/Sword_Block` | `quaternius/Sword_Block` | Q | 직접 | |
| `ual2/Sword_Dash` | `quaternius/Sword_Dash` | Q | RM베이크 | 팩에 `Sword_Dash_RM`만 존재 |
| `ual2/Sword_Heavy_Combo` | `m2m/Sword_Attack_Air_Vertical` | M | 갭 | ADR-003 갭②. `animation-human-sword-attack-air-vertical.blend` |
| `ual2/Sword_Regular_A` | `quaternius/Sword_Regular_A` | Q | 직접 | |
| `ual2/Sword_Regular_A_Rec` | `quaternius/Sword_Regular_A_Rec` | Q | 직접 | |
| `ual2/Sword_Regular_B` | `quaternius/Sword_Regular_B` | Q | 직접 | |
| `ual2/Sword_Regular_B_Rec` | `quaternius/Sword_Regular_B_Rec` | Q | 직접 | |
| `ual2/Sword_Regular_C` | `quaternius/Sword_Regular_C` | Q | 직접 | `Sword_Regular_C_RM`도 있음(미사용) |
| `ual2/Sword_Regular_Combo` | `quaternius/Sword_Regular_Combo` | Q | 직접 | |
| `ual2/TreeChopping` | `quaternius/Chop_Tree` | Q | 리네임 | |
| `ual2/Walk_Carry` | `quaternius/Walk_Carry` | Q | 직접 | |
| `ual2/Yes` | `quaternius/Yes` | Q | 직접 | |
| `ual2/Zombie_Idle` | `quaternius/Zombie_Idle` | Q | 직접 | M2M `Zombie_Idle_Crouch`는 별개 |
| `ual2/Zombie_Scratch` | `quaternius/Zombie_Scratch` | Q | 직접 | |
| `ual2/Zombie_Walk_Fwd` | `quaternius/Zombie_Walk` | Q | 리네임 | |

### `custom/` (1) + 기준 포즈

| Godot 참조 | → 새 참조 | 소스 | 처리 | 비고 |
|---|---|---|---|---|
| `custom/Hang` | `m2m/Ledge_Hang` | M | 갭 | [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries). 자체 저작 `custom.blend` 폐기 → `animation-human-ledge-hang.blend`(액션 `Ledge Hang`, 프레임 1~46). 포즈 정확히 같진 않음 → `HANG_DROP`/`HANG_WALL_GAP` 재실측(C7) |
| `ual1/A_TPose`, `ual2/A_TPose` | `m2m/Rest_Pose` | M | 직접 | `animation-human-rest-pose.blend`(액션 `Rest Pose`). 커버리지 검사에서 제외(테스트 필터를 `A_TPose`→`m2m/Rest_Pose`로) |

## 리네임 목록 (C4/C5 편의)

prefix만 바뀌는 `직접`(대부분)은 `ual1|ual2` → `quaternius`. 아래 15개만 이름도 바뀐다:

| 기존 | 신규 |
|---|---|
| `ual1/Crouch_Fwd` | `quaternius/Crouch_Walk` |
| `ual1/Dance` | `quaternius/Dance_Simple` |
| `ual1/Death01` | `quaternius/Death_D` |
| `ual1/Idle` | `quaternius/Idle_A` |
| `ual1/Jog_Fwd` | `quaternius/Jog` |
| `ual1/Jump` | `quaternius/Jump_air` |
| `ual1/Sword_Idle` | `quaternius/Idle_Sword` |
| `ual2/Idle_No` | `m2m/Reject` |
| `ual2/Sword_Heavy_Combo` | `m2m/Sword_Attack_Air_Vertical` |
| `ual2/TreeChopping` | `quaternius/Chop_Tree` |
| `ual2/Zombie_Walk_Fwd` | `quaternius/Zombie_Walk` |
| `custom/Hang` | `m2m/Ledge_Hang` |
| `ual1/A_TPose` · `ual2/A_TPose` | `m2m/Rest_Pose` |
| `ual2/ClimbUp_1m` | `quaternius/ClimbUp_1m` (RM베이크) |
| `ual2/Shield_Dash` | `quaternius/Shield_Dash` (RM베이크) |
| `ual2/Sword_Dash` | `quaternius/Sword_Dash` (RM베이크) |

## 빌드 대상

### `quaternius.glb` (B4 → B9)

`Quaternius-human-packs.blend`(액션 87개)에서:
- 위 표의 `Q` 소스 클립 **79개**(이름 그대로 70 + 리네임 9) + `_RM` **3개**
  (`ClimbUp_1m_RM`/`Shield_Dash_RM`/`Sword_Dash_RM` → root 베이크아웃 → `_RM` 제거) = **82개**
- **드랍 5개**: `Idle_ShakeOff`(미참조), `Roll_RM`·`Hit_Knockback_RM`·`Sword_Attack_RM`·`Sword_Regular_C_RM`(non-RM 채택분의 RM 중복)
- [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)에 따라 이 82개가 `blender/animations/quaternius/*.blend`로 추출됨(`extract-quaternius.py`, run-once). 드랍 5·`_RM` 3개 처리는 추출 시점에 반영. `build-quaternius.py`의 `CLIPS` 82행이 이 목록의 정본이며, 빌드는 82파일 순회 append → `export_def_bones` export

### `m2m.glb` (B4)

`vendor/mesh2motion/rigs/human/`에서 `blender/animations/m2m/`로 복사·relink한 클립별 `.blend` **4개**
(출처는 디렉토리, 파일명은 클립명 kebab; 벤더 원본 대응은 `blender/PIPELINE.md`):
- `animations/m2m/reject.blend` ← `animation-human-reject.blend` (`Reject`)
- `animations/m2m/sword-attack-air-vertical.blend` ← `animation-human-sword-attack-air-vertical.blend` (`Sword_Attack_Air_Vertical`)
- `animations/m2m/rest-pose.blend` ← `animation-human-rest-pose.blend` (`Rest Pose` → `Rest_Pose`)
- `animations/m2m/ledge-hang.blend` ← `animation-human-ledge-hang.blend` (`Ledge Hang` → `Ledge_Hang`)

벤더 `combine-and-export.py` 패턴으로 append → 익스포터 샘플러가 deform로 베이크 → export.

M2M 클립별 `.blend` 나머지 75개(parkour·댄스·좀비 변형 등)는 **이번 빌드 대상 아님**.
C8(실제 parkour 클립 도입)을 진행하면 그때 `Climb Wall`/`Climb Ladder`/`Pipe Climb`/
`Land_Three_Point` 등을 `m2m.glb`에 추가한다.

## 검증

C10 헤드리스 골든패스 + C9 커버리지 검사에서 `quaternius`·`m2m` 두 라이브러리 클립
전량이 코드 어딘가에서 참조됨을 확인한다([FR-ML-011](motion-lab-req-animation-library)).
`m2m/Rest_Pose`는 테스트 필터에서 제외 대상.
