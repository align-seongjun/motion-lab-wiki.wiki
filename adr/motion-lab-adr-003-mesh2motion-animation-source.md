# ADR-003: 애니메이션·리그 소스를 mesh2motion CC0 라이브러리로 일원화한다 (UAL1/UAL2/custom + `mannequin_f` 리그 폐지)

> 최초 작성일: 2026-09-03
> 상태: Accepted
>
> 개정 (2026-09-03): 아래 "결정"의 **라이브러리 패키징 하위 결정(단일 `.glb`
> 라이브러리 하나로 병합)** 은 [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)로
> 대체됐다 — 출처별 2개(`quaternius` + `m2m`)로 분리한다. 나머지(소스 일원화,
> 스켈레톤 교체, 저작 파이프라인, human-only 벤더링, 커버리지 갭 대체 클립 선정)는
> 그대로 유효하다. 또한 `custom/Hang` 자체 저작은 M2M `Ledge_Hang`으로 대체돼
> 없어졌다.

## 배경

절벽 오르기 모션(`Climb_Wall`)을 외부에서 들여오려다 다음을 확인했다.

- 들여온 `.glb`는 [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app)
  웹앱에서 game-skeleton 프리셋으로 export한 것이었고, 프로젝트 `mannequin_f`
  리그에 이름만 맞춰 바인딩하니 **rest 포즈·본 비율 차이로 포즈가 뒤틀렸다**
  (회전 트랙은 각 본의 기준 포즈 기준 상대값이라 rest가 다르면 깨진다). Godot
  `AnimationLibrary` 임포트나 단순 F-curve 복사로는 이 차이를 흡수하지 못한다.
- Mesh2Motion 애니메이션의 원본은 **Quaternius human 애니 팩**
  (`CC0-packs/Quaternius/Quaternius-human-packs.blend`) + Mesh2Motion 자체 추가분
  (`rigs/human/animation-human-*.blend`, 79개)이다. 즉 현재 프로젝트의 `ual1`/`ual2`와
  **같은 Quaternius 풀**을, 서로 다른 도구로 서로 다른 스켈레톤에 리타겟한 결과다.
- Mesh2Motion 저장소(`mesh2motion-assets`)는 저작용 컨트롤 릭
  (`rigs/rig-human.blend` — deform 66본 + `DRV_*` 드라이버 66본 + `CTRL_*`/`POLE_*`
  IK 컨트롤), 마네킹 여성 메시(`rig-variations/human-mannequin-female.blend`),
  클립별 저작 `.blend`, 그리고 병합·export 파이프라인 스크립트
  (`python-scripts/combine-and-export.py` 등)를 전부 CC0로 제공한다.

현재 구조의 문제:

- 애니 소스가 갈라져 있다 — `ual1`/`ual2`(Quaternius, 도구 A)와 `custom`(자작).
  같은 Quaternius 풀에서 온 것을 두 갈래로 관리 중이다.
- `ual*.blend`의 원본 저작 파이프라인(Quaternius → `mannequin_f` 리타겟)이 문서화돼
  있지 않고 재현 절차가 불투명하다.
- parkour/traversal 클립(벽 오르기, 사다리, 파이프, 3점 착지, 포복 등)이 UAL에
  없어 `_start_climb`가 `NinjaJump_Start`/`ClimbUp_1m`로 자세만 흉내 낸다
  ([motion-lab-arch-climbing-system](motion-lab-arch-climbing-system)).

## 결정

**애니메이션과 리그의 단일 소스를 Mesh2Motion `mesh2motion-assets`(CC0)로 삼는다.**

- **캐릭터 리그**: `mannequin_f`(UE식 65본)를 폐지하고, Mesh2Motion의
  `human-mannequin-female` 스켈레톤(deform 66본, UE식 네이밍 —
  `root`/`pelvis`/`spine_01`~`03`/`clavicle_*`/`upperarm_*`/`thigh_*`/`ball_leaf_*`,
  `DEF-` 접두 없음)을 베이스로 채택한다. 구 `mannequin_f`와 같은 네이밍 계열이고
  본 수만 +1(`head_leaf`)이다. **Rigify가 아니다** — 저작용 `rig-human.blend`은
  deform 본 위에 `DRV_*` 드라이버(deform가 `COPY_TRANSFORMS`로 추종) + `CTRL_*`/
  `POLE_*` IK 컨트롤 레이어를 얹은 수제 릭이다(Rigify 애드온 불필요). Godot 코드는
  본 이름을 참조하지 않으므로(클립 이름만 참조) 스켈레톤 교체는 코드에 영향이 없다.
  본 이름은 재명명하지 않고 그대로 쓴다.
- **애니메이션**: `ual1`/`ual2`/`custom` 세 라이브러리를 폐지하고, Quaternius human
  팩 + 필요한 Mesh2Motion 추가 클립으로 라이브러리를 재구성한다. Godot 코드 참조는
  `{lib}/{clip}`에서 새 라이브러리 이름 기준으로 remap한다.
  → **[ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)로 개정**:
  단일 `.glb` 하나가 아니라 출처별 2개(`quaternius.glb` = Quaternius 팩 프루닝분,
  `m2m.glb` = M2M 자체 저작 클립)로 나눈다.
- **저작 파이프라인**: "동작은 Blender에서 저작한다"는 원칙(ADR-002)은 유지한다.
  단 저작 리그·구조·병합 방식을 Mesh2Motion 것으로 바꾼다 — 클립당 `.blend` 1개
  (`rig-human.blend`을 Library Override로 링크 + Action Editor, `DRV_*`/`CTRL_*`
  회전 키프레임 + hip 위치 키프레임만) → `combine-and-export.py`로 deform 본만
  병합 export. `custom.blend`에
  `mannequin_f` 리그로 저작하던 ADR-002의 메커니즘은 폐지한다.
- **벤더링**: `mesh2motion-assets`에서 **human 카테고리의 CC0 파일만**
  `blender/vendor/mesh2motion/`에 선별 복사하고 `SOURCES.md`(upstream URL·커밋
  SHA·파일별 라이선스)를 둔다. 다른 종족 릭(bird/dragon/fox/horse/kaiju/shark/
  snake/spider)과 저장소의 CC-BY-SA 서브트리(`3d-models/CC-SA/`,
  `rig-variations/human-{sintel,sophia,jay,bunny}.blend`)는 **제외**한다.

### 커버리지 갭 (대체 결정)

현재 Godot 코드가 참조하는 클립 중 Quaternius 팩에 대응이 없어 M2M 자체 클립으로
대체하는 것 — 이들은 `m2m` 라이브러리로 간다([ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)):

| 폐지되는 참조 | 대체 (`m2m/…`) | 비고 |
|---|---|---|
| `ual2/Idle_No` | `Reject` (거부 제스처) | 완전 동일하진 않음. 필요 시 후속 자작 |
| `ual2/Sword_Heavy_Combo` | `Sword_Attack_Air_Vertical` | 강공격 2번째 프리셋. 필요 시 후속 자작 |
| `custom/Hang` | `Ledge_Hang` (`animation-human-ledge-hang.blend`) | ADR-004에서 결정. 자체 저작 `custom.blend` 재저작 대신 M2M 턱 매달림 클립 채택. 포즈가 정확히 같진 않음 → `HANG_DROP`/`HANG_WALL_GAP` 재실측(Phase 5 C7) |
| `ual*/A_TPose` | `Rest_Pose` (`animation-human-rest-pose.blend`) | 기준 포즈. 커버리지 검사 제외 |

`Shield_Dash`/`Sword_Dash`는 Quaternius 팩에 `_RM` 변형만 존재 → root 트랙을
베이크아웃해 `quaternius` 라이브러리에 넣는다. `ClimbUp_1m`도 `ClimbUp_1m_RM`만
존재 → 동일 처리.

## 근거

- **소스 일원화**: 같은 Quaternius 풀을 두 갈래(`ual*` + `custom`)로 관리하던 것을
  하나로 합친다. 저작 위치 판단 분기([motion-lab-req-animation-library](motion-lab-req-animation-library))가
  단순해진다.
- **재현 가능한 파이프라인**: Mesh2Motion이 릭·클립별 `.blend`·병합 스크립트를
  전부 공개·CC0로 제공하므로, 저작 파이프라인이 불투명한 리타겟 산출물이 아니라
  문서화된 절차가 된다.
- **깨짐 원인 제거**: 애니·스켈레톤·메시가 한 소스에서 오므로 rest 포즈 불일치
  문제가 구조적으로 사라진다.
- **parkour 클립 확보**: `Climb_Wall`·`Climb_Ladder`·`Pipe_Climb`·`Ladder_Idle`·
  `Land_Three_Point`·`Ledge_Hang`·`Crawl`·`Glide`·`Backflip`·`Dodge_*` 등
  70여 개가 추가로 들어와, 흉내 내던 동작을 실제 클립으로 대체할 수 있다.
- **라이선스**: 전량 CC0 1.0 — 기존 Quaternius UAL과 동일 수준
  ([motion-lab-req-licensing](motion-lab-req-licensing)).

## 트레이드오프

- **일회성 대규모 재작업**: `player.gd`·`anim_set.gd`·`test_playground.gd`·
  `player.tscn`의 클립 참조 ~90곳 remap, 캐릭터 메시 교체, `HANG_DROP`/`HANG_WALL_GAP`
  를 `Ledge_Hang` 포즈 기준으로 재실측. Godot 검증 플레이그라운드 로직 대부분을
  건드린다.
- **스켈레톤 교체(65본 → 66본)**: deform 본 수가 1개 는다(`head_leaf`). 네이밍은
  UE식 계열 그대로라 클립 remap은 사실상 1:1이지만, 본 계층/방향이 구
  `mannequin_f`와 완전히 같다는 보장은 없어 B3에서 대조가 필요하다. 나중에
  UE-스켈레톤 전제의 외부 에셋을 섞을 때도 리타겟 부담은 크지 않다.
- **저작 릭 학습 비용**: 저작 시 `rig-human.blend`의 `DRV_*`/`CTRL_*` 레이어 구조를
  이해해야 한다(구 `custom.blend`는 deform 본 직접 키잉이었다).
- **네이티브 root motion 없음**: Mesh2Motion 릭은 root motion 미지원(ANIMATOR-README).
  `exported-model.glb`의 `_RM` 변형은 웹앱이 export 시 붙인 것이라, `.blend` 기반
  파이프라인에는 없다. RM이 필요하면 별도 처리.
- **갭 2개**: 위 표. 대체 클립으로 감수하고, 후속 자작은 별건으로 둔다.
- **`mannequin_f` 폐기**: 기존 `blender/characters/mannequin_f.blend`와 `custom.blend`,
  `ual*.blend`가 죽는다. git 이력에는 남는다.

## ADR-001·ADR-002와의 관계

- [motion-lab-adr-001-single-oneshot-action-node](motion-lab-adr-001-single-oneshot-action-node):
  **번복하지 않는다.** 동작을 *어떻게 재생하는가*(단일 OneShot에 이름만 갈아끼움)는
  그대로다. 이 ADR은 재생할 클립이 *어디서 오는가*를 바꿀 뿐이다.
- [motion-lab-adr-002-blender-authored-custom-motions](motion-lab-adr-002-blender-authored-custom-motions):
  **이 ADR로 대체(Superseded)된다.** ADR-002의 핵심 원칙("Godot `.tres` 직접 저작
  폐지, 모든 동작은 Blender에서 저작")은 계승하되, 저작 리그(`mannequin_f` →
  Mesh2Motion `rig-human.blend` 컨트롤 릭)·구조(`custom.blend` 단일 파일 → 클립별
  `.blend` + 빌드 스크립트)·`ual`/`custom` 이원 구성(→ 출처별 2개 라이브러리
  `quaternius`+`m2m`, [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries))을 모두 개정한다.

## 번복 조건

- Mesh2Motion 저장소가 유지보수 중단되거나 라이선스가 바뀌면 벤더링한 스냅샷으로
  계속 가되 upstream 추적을 끊는다.
- 게임 장르/플랫폼 확정 후(Phase 4) UE-스켈레톤 전제의 상용 에셋 파이프라인을
  써야 한다는 결론이 나면, 그 시점에 스켈레톤 재선택을 재검토한다.
