# ADR-016: 애드온 에셋을 tier별 번들 1개로 재편한다 (출처는 빌드 안쪽으로)

> 최초 작성일: 2026-09-09
> 상태: Accepted — 구현 완료 2026-09-10 (blender [#7](https://github.com/align-seongjun/motion-lab-blender/issues/7)·[#8](https://github.com/align-seongjun/motion-lab-blender/issues/8), godot [#110](https://github.com/align-seongjun/motion-lab-godot/issues/110)~[#112](https://github.com/align-seongjun/motion-lab-godot/issues/112))
> 용어: "tier별 번들"·`TIERS`·`basic.glb` 는 [ADR-022](motion-lab-adr-022-drop-tier-bundle-module-preset) 로 "모듈별 번들"·`BUNDLES`·`locomotion.glb` — 결정(번들 1개/모듈, 출처는 빌드 안쪽)은 그대로.
> **2026-09-10 전제 정정**: "세 파일의 deform 66본이 완전히 동일" 은 이름·순서·계층까지만
> 참이다 — **rest 변환은 다르다**(translation 59본·rotation 62본). glTF 트랙이 절대 로컬
> 변환이라 재생에는 문제가 없었지만, Blender 베이크는 rest 기준 델타를 기록하므로 M2M 릭
> 위에서 구운 것을 팩 armature 로 옮기면 어긋난다(spine_01 34 mm). 구현은 팩 armature 를
> M2M 릭에 `COPY_TRANSFORMS` 로 붙여 **팩 armature 위에서** 굽는 방식이다 — 아래 "두 출처를
> 한 번들에 합치는 방법" 의 `clear_constraints` 서술은 이 정정으로 읽는다.
> 개정 대상: [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)의
> 런타임 패키징 하위 결정(애드온이 출처별 라이브러리 2개를 싣고 코드가
> `quaternius/{클립}`·`m2m/{클립}`으로 참조). 빌드 측 출처 분리는 유지된다.

## 배경

[ADR-004]는 애니메이션 라이브러리를 **출처별로** `quaternius`(벤더 풀 82클립) ·
`m2m`(M2M 저작분)로 나눴다. 그 경계는 빌드에서 여전히 유효하다 — 두 소스는 키잉
형식이 다르고(전자는 deform 66본 직접 키·제약 0, 후자는 `CTRL_*` 컨트롤 릭 +
`COPY_TRANSFORMS`) 재빌드 케이던스도 다르다.

문제는 그 경계를 **애드온이 싣는 것**과 **코드가 참조하는 이름**에까지 그대로
내보낸 데서 생겼다.

- **애드온이 쓰지 않는 것을 싣는다.** `addons/motion_lab/assets/` 는 6.2 MB인데
  basic이 쓰는 클립은 4개(`Idle_A`/`Walk`/`Jog`/`Sprint`)뿐이다. Phase 11에서
  strafe 3개가 붙어도 7개다. 검증 씬·클립 인스펙터가 [ADR-013](motion-lab-adr-013-retire-legacy-archive)으로
  사라진 뒤 나머지 78클립은 **참조하는 코드가 하나도 없다** —
  `quaternius.glb`(5.2 MB)를 무는 곳은 `player_basic.tscn` 한 줄이 전부다.
- **[#96]의 반입 계약이 그 비용을 실체화했다.** "폴더 복사만으로 동작"이 계약이
  되면서, 애드온을 가져가는 쪽이 쓰지도 않는 5 MB를 함께 가져간다.
- **출처가 참조 문자열에 노출돼 있다.** `quaternius/Walk` 의 `quaternius` 는
  소비자에게 무의미한 정보인데, 어떤 클립을 다른 출처 것으로 교체하면 그 참조가
  깨진다. 출처는 우리 빌드의 사정이지 애드온 사용자의 사정이 아니다.
- **tier가 늘면 키가 충돌한다.** `AnimationPlayer.libraries` 는 이름 키 딕셔너리라
  tier마다 `quaternius` 키를 재사용할 수 없다. Phase 10의 파쿠르(`ClimbUp_1m`)와
  스탠스(12스탠스 클립군)가 둘 다 Quaternius 출신이므로 실제로 부딪힌다.
  출처를 유지하려면 `parkour_quaternius` 같은 합성 키를 써야 한다.

## 결정

**애드온은 tier별 번들 `.glb` 하나씩만 싣는다. 라이브러리 키 = tier 이름.
출처는 빌드 스크립트 안쪽에만 남는다. 풀 라이브러리는 애드온 밖 참고용으로 옮긴다.**

```
godot-test/
├── assets/
│   ├── pool/                    ← 참고·시험용. 애드온 밖이라 반입 대상 아님
│   │   ├── quaternius.glb           82클립
│   │   └── m2m.glb                   7클립
│   └── ui/korean_font.tres
└── addons/motion_lab/assets/
    ├── LICENSE-quaternius.txt   ← basic이 두 출처를 다 쓰므로 둘 다 애드온에 남는다
    ├── LICENSE-mesh2motion.txt
    ├── mannequin.glb            ← 메시. tier 무관 공용
    ├── basic.glb                ← 7클립  → 키 `basic`
    ├── parkour.glb              ← (Phase 10) → 키 `parkour`
    └── jump.glb                 ← (Phase 10) → 키 `jump`
```

- 코드 참조는 `basic/Walk` · `parkour/ClimbUp_1m` 처럼 **`{tier}/{클립}`** 이다.
- tier당 파일이 하나뿐이라 디렉토리로 감싸지 않고 평평하게 둔다. tier별로 메시나
  텍스처가 생기면 그때 `assets/<tier>/` 폴더로 승격한다.
- `basic.glb` 의 클립 구성은 Phase 11 M2(BlendSpace2D)에서 확정된 목록을 쓴다.

### 두 출처를 한 번들에 합치는 방법

[ADR-004]가 "커스텀 병합 로직이 필요하다"며 미룬 그 스크립트를 이제 쓴다. 확인된
전제 — `quaternius.glb`·`m2m.glb`·`mannequin.glb` 세 파일의 **deform 66본이
이름·순서까지 완전히 동일**하다. 그래서 병합은 기계적이다.

**m2m 클립을 사전 베이크해 형식을 통일한다.** `nla.bake(visual_keying=True,
clear_constraints=True)` 로 컨트롤 릭 결과를 deform 66본 직접 키 액션으로 굽고 나면,
Quaternius 클립과 같은 형식이 되어 `build-quaternius.py` 의 조립 경로(제약 없는 팩
armature를 NLA 베이스로)를 그대로 탄다.

검토했으나 택하지 않은 대안:

| 방법 | 왜 안 골랐나 |
|---|---|
| 액션마다 `COPY_TRANSFORMS.influence` 를 0/1로 키잉 | 제약 `influence`·`enabled` 가 animatable 인 건 확인했지만, 익스포터가 액션에 실린 influence fcurve를 `export_def_bones` 베이크에 반영하는지가 미검증이다. 사전 베이크는 제약을 아예 없애므로 그 불확실성이 없다 |
| glTF 레벨에서 `animations` 배열 병합 | 스켈레톤이 동일해 가능하지만(accessor/bufferView 재매핑 + 버퍼 접합), Blender를 안 거치는 별도 바이너리 도구가 하나 더 생긴다 |

## 근거

- **애드온이 싣는 것 = 애드온이 쓰는 것.** 6.2 MB → 약 1 MB. 반입 계약([#96])이
  실제로 싼 값이 된다.
- **출처를 참조 이름에서 걷어낸다.** 어떤 클립을 다른 출처 것으로 갈아끼워도
  `basic/Walk` 는 그대로다. 출처 추적은 빌드 스크립트의 `CLIPS` 표가 계속 맡는다.
- **tier가 늘어도 키가 안 부딪힌다.** tier 이름이 곧 키라서 `parkour_quaternius`
  같은 합성 키가 필요 없고, 모듈이 자기 번들을 들고 오는 [ADR-010](motion-lab-adr-010-opt-in-capability-modules)
  의 opt-in 구조와 이름이 일치한다.
- **[ADR-004]의 빌드 측 논거는 하나도 무효가 되지 않는다.** 소스는 여전히
  `animations/quaternius/` · `animations/m2m/` 로 나뉘어 있고([ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files)),
  "새로 저작·손질하는 건 m2m 쪽, Quaternius 풀은 읽기 전용" 규칙도 그대로다.
  바뀌는 건 그 소스를 **어떻게 포장해 내보내는가** 뿐이다.

## 트레이드오프

- **병합 스크립트가 영구 유지 대상이 된다.** [ADR-004]가 피하려던 바로 그 비용이다.
  사전 베이크 방식이라 40줄 규모로 보지만, Blender 업그레이드 때 `nla.bake` 거동을
  확인해야 할 지점이 하나 생긴다.
- **부분 갱신 불가 문제가 tier 단위로 옮겨간다.** 클립 하나를 다듬으면 그 tier
  번들을 통째로 재export한다. 다만 basic 기준 약 460 KB라, [ADR-004]가 5 MB 통짜를
  두고 걱정하던 것과는 무게가 다르다.
- **클립을 바꿔 시험하는 절차가 한 단계 늘어난다.** 지금은 82클립이 애드온 안에
  다 있어 참조 이름만 고치면 됐다. 앞으로는 `assets/pool/` 에서 확인한 뒤 번들을
  재빌드한다.
- **어느 클립이 어느 tier인지가 새 관리 지점이다.** 빌드 스크립트의 tier별 `CLIPS`
  목록이 그 단일 소스다.

## 번복 조건

- tier가 많아져 번들 간 클립 중복이 커지면(같은 `Idle_A` 가 여러 번들에 복제되면)
  공용 tier(`shared.glb`)를 두거나 출처별 단일 라이브러리로 되돌린다.
- `nla.bake` 경로가 컨트롤 릭 클립을 육안으로 어긋나게 굽는 게 확인되면, 위 표의
  대안 중 glTF 레벨 병합으로 바꾼다.

## 관련

- [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries) — 출처별 분리(빌드 측은 유효, 런타임 패키징만 이 ADR로 개정)
- [ADR-005](motion-lab-adr-005-quaternius-per-clip-blend-files) — 클립별 `.blend` 소스 관리
- [ADR-010](motion-lab-adr-010-opt-in-capability-modules) — opt-in 모듈 레이어(tier 개념의 출처)
- [Phase 10 계획](motion-lab-plan-phase-10) — "에셋 범위 ADR" 파킹 항목이 이 ADR이다
