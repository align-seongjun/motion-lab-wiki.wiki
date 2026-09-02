# ADR-002: 커스텀 동작도 Blender에서 저작한다 (Godot `.tres` 직접 저작 폐지)

> 최초 작성일: 2026-09-03
> 상태: Superseded by [ADR-003](motion-lab-adr-003-mesh2motion-animation-source) (2026-09-03)
>
> ADR-003이 이 결정의 핵심 원칙("Godot `.tres` 직접 저작 폐지, 모든 동작은
> Blender에서 저작")은 계승하되, 저작 리그·구조·라이브러리 구성을 개정한다.
> 아래 본문은 결정 당시 맥락으로 보존한다.
>
> 추가 (2026-09-03, [ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)):
> 유일한 자체 저작 클립이던 `custom/Hang`이 M2M `Ledge_Hang`으로 대체되면서, 이
> ADR이 규정하던 Blender 수제 저작 경로는 **실사용처가 없는 유휴 상태**가 됐다.
> "Godot `.tres`에 직접 키를 찍지 않는다"는 원칙만 남는다.

## 배경
UAL에 없는 동작(첫 사례: 매달리기 `custom/Hang`)은 초기에 Godot 애니메이션
에디터에서 스켈레톤 본에 직접 키를 찍어 `godot-test/assets/animations/custom.tres`
(`AnimationLibrary` 리소스, 모든 트랙 `imported = false`)로 보관했다. 왕복
익스포트가 없어 빠르다는 장점이 있었다.

그러나 이 방식의 애니메이션은 리그와 물리적으로 분리돼 있다:
- 트랙이 `NodePath("Armature/Skeleton3D:<bone>")`로 본을 **이름으로** 지목하고,
  회전값은 그 리그의 기준 포즈 위에서 손으로 찍은 raw 쿼터니언이다.
- 리그의 본 이름·계층·비율(rest 포즈)이 바뀌면 트랙이 타겟을 잃거나 포즈가
  어긋나는데, **콘솔 에러 없이 조용히** 깨진다.
- 자동 리베이크 경로가 없다 — Godot에서 포즈를 손으로 다시 잡고, 연동 상수
  (`HANG_DROP`, `HANG_WALL_GAP` 등)도 다시 실측해야 한다.

UAL 애니메이션은 `blender/animations/*.blend` → `.glb` 파이프라인을 타므로 리그
변경 시 재익스포트로 수습되고 Blender의 리깅 툴셋(IK·그래프 에디터·NLA)을 쓸 수
있다. 커스텀 동작만 다른 파이프라인을 쓸 이유가 약하다.

## 결정
모든 동작(UAL + 커스텀)은 **Blender에서 저작**하고 `.blend` → `.glb`로 내보낸다.
Godot `.tres`에 직접 키를 찍는 방식은 폐지한다.

- 커스텀 동작은 `blender/animations/custom.blend`에 `mannequin_f`와 **같은 리그**로
  저작하고, 동작마다 동명 NLA 트랙으로 푸시다운한다(UAL blend와 동일 구조).
- `godot-test/assets/animations/custom.glb`로 export하고, `custom.glb.import`는
  `ual*.glb.import`와 동일한 `animation_library` importer로 둔다.
- Godot에는 여전히 라이브러리 단위(`ual1`/`ual2`/`custom`)로 임포트되며 코드
  참조 문자열(`custom/Hang` 등)도 그대로다.

## 근거
- 애니메이션 소스가 리그 소스(`.blend`) 바로 옆에 있어, 리그를 바꾸면 재익스포트
  한 번으로 커스텀 동작까지 함께 수습된다.
- 저작 파이프라인이 UAL과 하나로 합쳐져 판단 기준·검증 절차가 단순해진다
  ([motion-lab-req-animation-library](motion-lab-req-animation-library)의 "동작 저작 분기").
- Blender의 IK·NLA·그래프 에디터를 커스텀 동작에도 쓸 수 있다.

## 트레이드오프
- 소형 포즈 하나를 추가할 때도 Blender 왕복 + 수동 재익스포트 + 헤드리스 회귀
  확인이 필요하다("왕복 없음"의 속도 이점을 잃는다).
- `custom.glb`는 애니메이션 1개여도 리그 메시가 함께 들어가 파일이 커진다(UAL
  blend는 수십 개 클립이라 오버헤드가 분산되지만 custom은 그렇지 않다). 파생물
  이므로 언제든 재생성 가능하다는 점으로 감수한다.

## ADR-001과의 관계
[motion-lab-adr-001-single-oneshot-action-node](motion-lab-adr-001-single-oneshot-action-node)는
**번복하지 않는다**. ADR-001은 동작을 *어떻게 재생하는가*(단일 OneShot에 이름만
갈아끼움)에 대한 결정이고, 이 ADR은 동작을 *어디서 저작하는가*에 대한 결정이라
축이 다르다. 재생 구조는 그대로다.

## 번복 조건
Blender 왕복 비용이 병목이 될 만큼 소형 커스텀 포즈가 잦아지고, 그 포즈들이
리그 변경에 영향받지 않는다는 확신이 서면, 엔진 내 저작을 부분적으로 재도입할지
재검토한다.
