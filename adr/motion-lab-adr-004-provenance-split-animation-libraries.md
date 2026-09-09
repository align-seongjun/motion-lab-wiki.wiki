# ADR-004: 애니메이션 라이브러리를 출처별 2개로 분리한다 (단일 `m2m.glb` 병합 폐기)

> 최초 작성일: 2026-09-03
> 상태: Accepted
> **2026-09-03 개정**: `quaternius` 빌드 소스(vendor 번들 직접)와 "동결" 성격은
> [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)로 대체 —
> `animations/quaternius/` 클립별 `.blend` 82개에서 빌드한다. 나머지 결정은 유효.
> **2026-09-09 개정**: 애드온이 출처별 라이브러리 2개를 싣고 코드가
> `quaternius/{클립}`·`m2m/{클립}`으로 참조한다는 **런타임 패키징 하위 결정**은
> [ADR-016](motion-lab-adr-016-tier-scoped-animation-bundles)으로 대체 — 애드온은
> tier별 번들 1개(`basic.glb` 등)를 싣고 참조는 `{tier}/{클립}`이 된다. 출처 분리
> 자체는 **빌드 측에서 그대로 유효**하다(소스 디렉토리·재빌드 케이던스·저작 규칙).

## 배경

[ADR-003](motion-lab-adr-003-mesh2motion-animation-source)은 `ual1`/`ual2`/`custom`
3갈래를 폐지하고 **단일 `.glb` 라이브러리 `m2m` 하나**로 병합해 내보낸다고 결정했다.
Phase 5 B3에서 실제 벤더링 파일 구조를 조사한 결과, 이 병합이 득보다 실이 크다는
것이 드러났다.

- **소스가 두 갈래로 나뉘어 있고 형식이 다르다.**
  - `CC0-packs/Quaternius/Quaternius-human-packs.blend` — 파일 1개에 액션 87개,
    deform 66본에 **직접** 키잉(컨트롤 릭 없음, 제약 0개). Mesh2Motion이 이미
    "구워서" 완성해둔 형태.
  - `rigs/human/animation-human-*.blend` — 79개 파일, 각 1클립, `CTRL_*`/`DRV_*`
    컨트롤 릭에 키잉(deform는 `COPY_TRANSFORMS`로 추종). 편집 가능한 저작 형태.
  - 게임이 참조하는 85개 클립은 ~98%가 Quaternius 팩 소속이고(옛 `ual1`/`ual2`가
    애초에 이 풀에서 나왔다), M2M 자체 클립과 겹치는 건 3개
    (`reject`/`sword-attack-air-vertical`/`rest-pose`)뿐이다.
- **두 형식을 한 armature에 섞으면 Quaternius 액션이 제약에 덮여 rest 포즈로
  export된다.** 단일 `m2m.glb`를 만들려면 M2M 벤더 스크립트에 없는 커스텀 병합
  로직(제약 뮤팅 / 소스별 분기 / 베이크)을 새로 짜야 한다.
- **`.glb`는 부분 갱신이 불가능하다.** 통짜 `m2m.glb`면 클립 하나를 다듬어도
  85개 전체를 재export하고 큰 LFS blob을 통째로 다시 커밋해야 한다 —
  modeling 커밋/푸시 케이던스가 피하려던 바로 그 문제다.
- **`custom/Hang`은 M2M `Ledge_Hang`(`animation-human-ledge-hang.blend`)으로
  대체 가능하다.** Phase 5 C7이 이미 `HANG_DROP`/`HANG_WALL_GAP`를 `Ledge_Hang`
  포즈 기준으로 재실측한다고 적혀 있었다. 즉 자체 저작 클립이 필요 없어진다.

## 결정

**애니메이션 라이브러리를 출처별로 2개로 나눈다. 단일 `m2m.glb` 병합은 폐기한다.**

| 라이브러리 | 내용 | 빌드 | 성격 |
|---|---|---|---|
| **`quaternius`** | Quaternius 팩 82클립. 프루닝(87→82)·`_RM` 3개 root 베이크아웃은 [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)에 따라 `extract-quaternius.py`가 `animations/quaternius/*.blend` 82개로 1회 추출할 때 반영 → `quaternius.glb` | `build-quaternius.py`가 82파일 순회 append → NLA → `export_def_bones` export | 저작 모델은 `m2m`과 동일. 벤더 번들은 재추출 소스로 유지 |
| **`m2m`** | Mesh2Motion 자체 저작 클립 중 Quaternius 풀에 없는 것. 현재 4개: `Reject`, `Sword_Attack_Air_Vertical`, `Rest_Pose`, `Ledge_Hang`. Phase 5 C8에서 실제 parkour 클립이 추가되며 증가 → `m2m.glb` | M2M 벤더 `combine-and-export.py` 패턴 그대로 (폴더의 클립별 `.blend`를 append → 익스포터 샘플러가 deform로 베이크) | 저작/추가 버킷. 가변 |

- 코드 참조는 `quaternius/{클립}` 또는 `m2m/{클립}`.
- Godot에는 `AnimationLibrary` importer로 `quaternius.glb`·`m2m.glb`를 **2개**
  임포트한다. `AnimationPlayer`는 두 라이브러리를 한 네임스페이스로 합쳐 재생하므로
  (`라이브러리/클립`), 재생 코드에는 영향이 없다.
- **자체 저작 클립은 프로젝트에서 사라진다.** `custom/Hang` → `m2m/Ledge_Hang`.
  향후 어느 소스에도 없는 동작이 정말로 필요하면, 그때 `rig-human.blend` 컨트롤
  릭으로 클립별 `.blend`를 저작해 `m2m` 빌드 대상에 넣는다(경로는 유지, 실사용만
  0으로).

## 근거

- **벤더 풀과 M2M 저작분을 별도 라이브러리로 둔다.** 출처가 실제로 다른 경계라
  출처 추적·upstream 재동기화가 깨끗하고 커스텀 병합 스크립트도 필요 없다.
  (당초엔 "Quaternius 팩을 파생 파일에 섞지 않는다"였으나,
  [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)가 팩도 클립별 파생
  `.blend`로 관리하도록 개정 — 재동기화는 추출 스크립트 재실행 절차로 대체.)
- **가변분과 불변분의 재빌드를 분리한다.** `Hang`을 2프레임 다듬거나 C8에서
  parkour를 추가할 때 `m2m.glb`(작음)만 재생성하면 된다. `quaternius.glb`(큼)는
  건드리지 않는다.
- **옛 `ual1`/`ual2` 문제가 재발하지 않는다.** 그 둘은 *같은* Quaternius 풀을
  임의로 반 가른 것이라 "이 클립 어느 쪽?"이 무의미한 부담이었다. 이 분리는
  *출처가 실제로 다른* 경계(벤더 풀 vs M2M 저작분)라, "새로 저작·손질하는 건
  `m2m` 쪽, Quaternius 풀은 읽기 전용"이라는 규칙이 오히려 명확해진다 — ADR-003이
  단일 라이브러리로 노리던 이점("저작 위치 분기 단순화")은 유지된다.
- **자체 저작 클립 0개.** `Ledge_Hang`으로 `Hang`을 대체하면 Blender 수제 저작
  경로에 실사용처가 없어진다([ADR-002](motion-lab-adr-002-blender-authored-custom-motions)의
  메커니즘이 완전히 유휴 상태가 된다).

## 트레이드오프

- Godot에 `AnimationLibrary` 2개 임포트. 코드 참조가 `quaternius/`·`m2m/`로 갈린다.
  커버리지 검사(FR-ML-072)는 라이브러리 N개로 자연 확장되므로 검증엔 영향 없다.
- Phase 5 C5 remap이 `ual1|ual2` → `quaternius`(+리네임 15개) + 갭 2개 → `m2m`으로
  갈린다. 커버리지 감사표에 클립별 라이브러리 열이 필요하다.
- C8에서 M2M parkour 클립이 많이 들어와 `m2m`가 Quaternius 풀만큼 커지면 두
  라이브러리의 크기 균형이 깨진다 — 번복 조건 참고.

## ADR-003과의 관계

[ADR-003](motion-lab-adr-003-mesh2motion-animation-source)의 **라이브러리 패키징
하위 결정(단일 `.glb` 하나)만 이 ADR로 대체**한다. 나머지(애니·리그 소스를
Mesh2Motion CC0로 일원화, `mannequin_f` → M2M deform 66본 스켈레톤 교체, 저작
파이프라인, human-only 벤더링, 커버리지 갭 대체 클립 선정)는 그대로 유효하다.
ADR-003은 Superseded가 아니라 Accepted로 두고 해당 항목에 이 ADR을 참조한다.

## ADR-002와의 관계

[ADR-002](motion-lab-adr-002-blender-authored-custom-motions)는 이미 ADR-003으로
Superseded 상태다. 이 ADR로 자체 저작 클립(`custom/Hang`)이 `m2m/Ledge_Hang`으로
대체되면서, ADR-002가 규정하던 "Godot `.tres` 직접 저작 폐지 → Blender 저작"의
실제 대상이 사라진다. Godot `.tres` 직접 저작을 하지 않는다는 원칙 자체는 유지된다.

## 번복 조건

- C8 이후 `m2m` 저작분이 Quaternius 풀에 필적할 만큼 커져 "벤더 풀 vs 저작분"
  경계가 실질적으로 흐려지면, 그 시점에 병합 방식을 재검토한다.
- Godot에서 라이브러리 2개 임포트·참조 분기가 예상 못한 문제를 일으키면 단일
  병합으로 되돌린다 — 그때는 커스텀 병합 스크립트(제약 뮤팅 + 소스별 베이크)를
  작성한다.
