# Phase 5 커버리지 감사 — `ual1`/`ual2`/`custom` → `m2m` 매핑

> 최초 작성일: 2026-09-03
> 근거: [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) ·
> [Phase 5 계획](motion-lab-plan-phase-5) B4/C5
> 입력: 이 표가 B4(병합 대상 선별)와 C5(Godot 참조 remap)의 단일 소스다.

## 개요

`godot-test`가 참조하는 클립 **85개**(`ual1/` 42 + `ual2/` 42 + `custom/` 1)를
벤더링된 M2M 소스에 대응시킨 결과다. 소스는 두 곳:

- **Quaternius 팩** — `vendor/mesh2motion/CC0-packs/Quaternius/Quaternius-human-packs.blend`
  (액션 87개). `ual1`/`ual2`가 원래 이 풀에서 갈라져 나온 것이라 대부분 여기서 1:1로 찾힌다.
- **M2M 클립별 `.blend`** — `vendor/mesh2motion/rigs/human/animation-human-*.blend`
  (79개). Quaternius에 없는 것(갭)만 여기서 채운다.

집계:

| 분류 | 수 | 처리 |
|------|----|------|
| Quaternius 팩, 이름 그대로 | 70 | 병합 대상에 포함, 코드 참조 prefix만 `m2m/`로 |
| Quaternius 팩, 이름만 다름 | 9 | 병합 시 원본 액션명 유지, 코드에서 새 이름으로 remap |
| Quaternius 팩, `_RM` 변형만 존재 | 3 | root 트랙 베이크아웃 후 사용 (`ClimbUp_1m`/`Shield_Dash`/`Sword_Dash`) |
| M2M 클립으로 갭 대체 | 2 | `Idle_No`→`Reject`, `Sword_Heavy_Combo`→`Sword_Attack_Air_Vertical` |
| Blender 자체 저작 | 1 | `custom/Hang` — `rig-human.blend` 컨트롤 릭으로 재저작(B5) |
| 기준 포즈(커버리지 제외) | — | `ual*/A_TPose` → M2M `Rest_Pose` |

## 미결 결정 — `m2m` 라이브러리 클립 네이밍 정책

이 표의 **`m2m/` 클립** 열은 **upstream(Quaternius/M2M) 정본 이름**을 그대로 쓴다는
전제다([motion-lab-req-asset-naming](motion-lab-req-asset-naming)의 "원본 명명 유지"
원칙). 그 결과 C5는 단순 prefix 치환이 아니라 이름 치환 ~15곳을 포함한다.

대안: `m2m` 라이브러리 액션명을 **기존 Godot 이름**(`Idle`/`Jog_Fwd`/`Sword_Idle` …)으로
맞추면 C5가 `ual1/x`→`m2m/x` prefix 치환으로 거의 끝난다. 대신 `combine-and-export.py`
병합 단계에 액션 리네임 레이어가 생기고 upstream 갱신 시 그 레이어가 드리프트한다.

→ **채택: upstream 정본 유지.** B4 병합 시 M2M 클립별 `.blend`의 공백 포함 액션명만
`Underscore_Case`로 정규화한다(`Climb Wall`→`Climb_Wall`, `Rest Pose`→`Rest_Pose` 등).
Quaternius 팩 액션명은 이미 정규형이라 그대로.

## 매핑표

범례 — **소스**: `Q`=Quaternius 팩, `M`=M2M 클립별 `.blend`, `B`=Blender 자체 저작.
**처리**: `직접`=이름 그대로, `리네임`=원본과 코드 이름이 다름, `RM베이크`=`_RM`만
있어 root 베이크아웃, `갭`=대응 없어 유사 클립 대체.

### `ual1/` (42)

| Godot 참조 | → `m2m/` 클립 | 소스 | 처리 | 비고 |
|---|---|---|---|---|
| `ual1/Crouch_Fwd` | `m2m/Crouch_Walk` | Q | 리네임 | |
| `ual1/Crouch_Idle` | `m2m/Crouch_Idle` | Q | 직접 | |
| `ual1/Dance` | `m2m/Dance_Simple` | Q | 리네임 | `human-poses.blend`에 `Dance 1~5`도 있으나 미채택 |
| `ual1/Death01` | `m2m/Death_D` | Q | 리네임 | M2M `Death_A~C`도 있으나 Quaternius 풀 유지 |
| `ual1/Driving` | `m2m/Driving` | Q | 직접 | |
| `ual1/Fixing_Kneeling` | `m2m/Fixing_Kneeling` | Q | 직접 | |
| `ual1/Hit_Chest` | `m2m/Hit_Chest` | Q | 직접 | |
| `ual1/Hit_Head` | `m2m/Hit_Head` | Q | 직접 | |
| `ual1/Idle` | `m2m/Idle_A` | Q | 리네임 | 다수 스탠스·더미·낙하 기본 자세 |
| `ual1/Idle_Talking` | `m2m/Idle_Talking` | Q | 직접 | |
| `ual1/Idle_Torch` | `m2m/Idle_Torch` | Q | 직접 | |
| `ual1/Interact` | `m2m/Interact` | Q | 직접 | |
| `ual1/Jog_Fwd` | `m2m/Jog` | Q | 리네임 | |
| `ual1/Jump` | `m2m/Jump_air` | Q | 리네임 | 제자리 낙하 루프. M2M `Jump_2`(아크 점프)는 별개 |
| `ual1/Jump_Land` | `m2m/Jump_Land` | Q | 직접 | |
| `ual1/Jump_Start` | `m2m/Jump_Start` | Q | 직접 | |
| `ual1/PickUp_Table` | `m2m/PickUp_Table` | Q | 직접 | |
| `ual1/Pistol_Aim_Down` | `m2m/Pistol_Aim_Down` | Q | 직접 | |
| `ual1/Pistol_Aim_Neutral` | `m2m/Pistol_Aim_Neutral` | Q | 직접 | |
| `ual1/Pistol_Aim_Up` | `m2m/Pistol_Aim_Up` | Q | 직접 | |
| `ual1/Pistol_Idle` | `m2m/Pistol_Idle` | Q | 직접 | |
| `ual1/Pistol_Reload` | `m2m/Pistol_Reload` | Q | 직접 | |
| `ual1/Pistol_Shoot` | `m2m/Pistol_Shoot` | Q | 직접 | |
| `ual1/Punch_Cross` | `m2m/Punch_Cross` | Q | 직접 | |
| `ual1/Punch_Jab` | `m2m/Punch_Jab` | Q | 직접 | |
| `ual1/Push` | `m2m/Push` | Q | 직접 | |
| `ual1/Roll` | `m2m/Roll` | Q | 직접 | `Roll_RM`도 있음(미사용) |
| `ual1/Sitting_Enter` | `m2m/Sitting_Enter` | Q | 직접 | |
| `ual1/Sitting_Exit` | `m2m/Sitting_Exit` | Q | 직접 | |
| `ual1/Sitting_Idle` | `m2m/Sitting_Idle` | Q | 직접 | |
| `ual1/Sitting_Talking` | `m2m/Sitting_Talking` | Q | 직접 | |
| `ual1/Spell_Simple_Enter` | `m2m/Spell_Simple_Enter` | Q | 직접 | |
| `ual1/Spell_Simple_Exit` | `m2m/Spell_Simple_Exit` | Q | 직접 | |
| `ual1/Spell_Simple_Idle` | `m2m/Spell_Simple_Idle` | Q | 직접 | |
| `ual1/Spell_Simple_Shoot` | `m2m/Spell_Simple_Shoot` | Q | 직접 | |
| `ual1/Sprint` | `m2m/Sprint` | Q | 직접 | |
| `ual1/Swim_Fwd` | `m2m/Swim_Fwd` | Q | 직접 | |
| `ual1/Swim_Idle` | `m2m/Swim_Idle` | Q | 직접 | |
| `ual1/Sword_Attack` | `m2m/Sword_Attack` | Q | 직접 | `Sword_Attack_RM`도 있음(미사용) |
| `ual1/Sword_Idle` | `m2m/Idle_Sword` | Q | 리네임 | |
| `ual1/Walk` | `m2m/Walk` | Q | 직접 | |
| `ual1/Walk_Formal` | `m2m/Walk_Formal` | Q | 직접 | |

### `ual2/` (42)

| Godot 참조 | → `m2m/` 클립 | 소스 | 처리 | 비고 |
|---|---|---|---|---|
| `ual2/Chest_Open` | `m2m/Chest_Open` | Q | 직접 | |
| `ual2/ClimbUp_1m` | `m2m/ClimbUp_1m` | Q | RM베이크 | 팩에 `ClimbUp_1m_RM`만 존재 → root 베이크아웃 |
| `ual2/Consume` | `m2m/Consume` | Q | 직접 | M2M `Consume Item`도 있음(미사용) |
| `ual2/Farm_Harvest` | `m2m/Farm_Harvest` | Q | 직접 | |
| `ual2/Farm_PlantSeed` | `m2m/Farm_PlantSeed` | Q | 직접 | |
| `ual2/Farm_Watering` | `m2m/Farm_Watering` | Q | 직접 | |
| `ual2/Hit_Knockback` | `m2m/Hit_Knockback` | Q | 직접 | `Hit_Knockback_RM`도 있음(미사용) |
| `ual2/Idle_FoldArms` | `m2m/Idle_FoldArms` | Q | 직접 | |
| `ual2/Idle_Lantern` | `m2m/Idle_Lantern` | Q | 직접 | |
| `ual2/Idle_No` | `m2m/Reject` | M | 갭 | ADR-003 갭①. `animation-human-reject.blend` |
| `ual2/Idle_Rail` | `m2m/Idle_Rail` | Q | 직접 | |
| `ual2/Idle_Rail_Call` | `m2m/Idle_Rail_Call` | Q | 직접 | |
| `ual2/Idle_Shield` | `m2m/Idle_Shield` | Q | 직접 | |
| `ual2/Idle_Shield_Break` | `m2m/Idle_Shield_Break` | Q | 직접 | |
| `ual2/Idle_TalkingPhone` | `m2m/Idle_TalkingPhone` | Q | 직접 | |
| `ual2/LayToIdle` | `m2m/LayToIdle` | Q | 직접 | |
| `ual2/Melee_Hook` | `m2m/Melee_Hook` | Q | 직접 | |
| `ual2/Melee_Hook_Rec` | `m2m/Melee_Hook_Rec` | Q | 직접 | |
| `ual2/NinjaJump_Idle` | `m2m/NinjaJump_Idle` | Q | 직접 | |
| `ual2/NinjaJump_Land` | `m2m/NinjaJump_Land` | Q | 직접 | |
| `ual2/NinjaJump_Start` | `m2m/NinjaJump_Start` | Q | 직접 | |
| `ual2/OverhandThrow` | `m2m/OverhandThrow` | Q | 직접 | |
| `ual2/Shield_Dash` | `m2m/Shield_Dash` | Q | RM베이크 | 팩에 `Shield_Dash_RM`만 존재 |
| `ual2/Shield_OneShot` | `m2m/Shield_OneShot` | Q | 직접 | |
| `ual2/Slide` | `m2m/Slide` | Q | 직접 | |
| `ual2/Slide_Exit` | `m2m/Slide_Exit` | Q | 직접 | |
| `ual2/Slide_Start` | `m2m/Slide_Start` | Q | 직접 | |
| `ual2/Sword_Block` | `m2m/Sword_Block` | Q | 직접 | |
| `ual2/Sword_Dash` | `m2m/Sword_Dash` | Q | RM베이크 | 팩에 `Sword_Dash_RM`만 존재 |
| `ual2/Sword_Heavy_Combo` | `m2m/Sword_Attack_Air_Vertical` | M | 갭 | ADR-003 갭②. `animation-human-sword-attack-air-vertical.blend` |
| `ual2/Sword_Regular_A` | `m2m/Sword_Regular_A` | Q | 직접 | |
| `ual2/Sword_Regular_A_Rec` | `m2m/Sword_Regular_A_Rec` | Q | 직접 | |
| `ual2/Sword_Regular_B` | `m2m/Sword_Regular_B` | Q | 직접 | |
| `ual2/Sword_Regular_B_Rec` | `m2m/Sword_Regular_B_Rec` | Q | 직접 | |
| `ual2/Sword_Regular_C` | `m2m/Sword_Regular_C` | Q | 직접 | `Sword_Regular_C_RM`도 있음(미사용) |
| `ual2/Sword_Regular_Combo` | `m2m/Sword_Regular_Combo` | Q | 직접 | |
| `ual2/TreeChopping` | `m2m/Chop_Tree` | Q | 리네임 | |
| `ual2/Walk_Carry` | `m2m/Walk_Carry` | Q | 직접 | |
| `ual2/Yes` | `m2m/Yes` | Q | 직접 | |
| `ual2/Zombie_Idle` | `m2m/Zombie_Idle` | Q | 직접 | M2M `Zombie_Idle_Crouch`는 별개 |
| `ual2/Zombie_Scratch` | `m2m/Zombie_Scratch` | Q | 직접 | |
| `ual2/Zombie_Walk_Fwd` | `m2m/Zombie_Walk` | Q | 리네임 | |

### `custom/` (1) + 기준 포즈

| Godot 참조 | → `m2m/` 클립 | 소스 | 처리 | 비고 |
|---|---|---|---|---|
| `custom/Hang` | `m2m/Hang` | B | 자체 저작 | 현 `custom.blend`을 `rig-human.blend` 컨트롤 릭으로 재저작(B5). 머리 위로 뻗은 매달림 + 미세 스웨이 루프 |
| `ual1/A_TPose`, `ual2/A_TPose` | `m2m/Rest_Pose` | M | 직접 | `animation-human-rest-pose.blend`(액션 `Rest Pose`). 커버리지 검사에서 제외(테스트 필터를 `A_TPose`→`Rest_Pose`로) |

## 리네임 목록 (C4/C5 편의)

`직접`은 prefix만 `ual1|ual2` → `m2m`. 아래 15개만 이름도 바뀐다:

| 기존 | 신규 |
|---|---|
| `ual1/Crouch_Fwd` | `m2m/Crouch_Walk` |
| `ual1/Dance` | `m2m/Dance_Simple` |
| `ual1/Death01` | `m2m/Death_D` |
| `ual1/Idle` | `m2m/Idle_A` |
| `ual1/Jog_Fwd` | `m2m/Jog` |
| `ual1/Jump` | `m2m/Jump_air` |
| `ual1/Sword_Idle` | `m2m/Idle_Sword` |
| `ual2/Idle_No` | `m2m/Reject` |
| `ual2/Sword_Heavy_Combo` | `m2m/Sword_Attack_Air_Vertical` |
| `ual2/TreeChopping` | `m2m/Chop_Tree` |
| `ual2/Zombie_Walk_Fwd` | `m2m/Zombie_Walk` |
| `ual1/A_TPose` · `ual2/A_TPose` | `m2m/Rest_Pose` |
| `ual2/ClimbUp_1m` | `m2m/ClimbUp_1m` (RM베이크) |
| `ual2/Shield_Dash` | `m2m/Shield_Dash` (RM베이크) |
| `ual2/Sword_Dash` | `m2m/Sword_Dash` (RM베이크) |

## B4 병합 대상 (`combine-and-export.py` 입력)

**Quaternius 팩에서** (팩은 단일 `.blend`라 파일 단위 프루닝 불가 — 임포트 단계에서
필요 액션만 남긴다): 위 표의 `Q` 소스 클립 79개 + `_RM` 3개(베이크아웃 후).

**M2M 클립별 `.blend`에서** (79개 중):
- `animation-human-reject.blend`
- `animation-human-sword-attack-air-vertical.blend`
- `animation-human-rest-pose.blend`

**Blender 자체 저작**: `Hang` 클립 `.blend` 1개(B5).

M2M 클립별 `.blend` 나머지 76개(parkour·댄스·좀비 변형 등)는 **이번 병합 대상 아님**.
C8(실제 parkour 클립 도입)을 진행하면 그때 `Climb Wall`/`Climb Ladder`/`Pipe Climb`/
`Ledge Hang`/`Land_Three_Point` 등을 추가한다.

## 검증

C10 헤드리스 골든패스 + C9 커버리지 검사에서 `m2m` 라이브러리 클립 전량이
코드 어딘가에서 참조됨을 확인한다([FR-ML-011](motion-lab-req-animation-library)).
`Rest_Pose`는 테스트 필터에서 제외 대상.
