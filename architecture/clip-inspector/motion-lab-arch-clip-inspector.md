# 클립 인스펙터

> 최초 작성일: 2026-09-03
>
> **Dormant** — [ADR-011](motion-lab-adr-011-basic-tier-ship-legacy-archive)로
> `clip_inspector.tscn`·`clip_probe.gd`·`test_clips.gd`가 `scenes/_legacy/inspector/` ·
> `tests/_legacy/`로 아카이브됐다. [ADR-007](motion-lab-adr-007-clip-inspector-and-clipprobe)
> 결정은 유효 — 클립 품질 작업 재개 시 되살린다. 경로는 `_legacy/` 기준.

## 개요
`scenes/inspector/clip_inspector.tscn`는 `quaternius` + `m2m` 클립을 **블렌드 트리 없이 raw로** 하나씩 재생·관찰하는 전용 씬이다([motion-lab-adr-007-clip-inspector-and-clipprobe](motion-lab-adr-007-clip-inspector-and-clipprobe)). Phase 5 D2 육안 확인이 부족했던 지점 — 개별 클립 품질(끊김·프리즈·발 밀림)과 리그·스키닝 무결성(터짐·뒤틀림·rest 포즈 샘) — 을 있는 그대로 보기 위한 도구다. 컨트롤러(`player.gd`/`anim_set.gd`)에 의존하지 않고 `ClipProbe`만 공유한다.

## 구성

```
ClipInspector(Node3D, clip_inspector.gd)
├── DirectionalLight3D / WorldEnvironment / Ground
├── Rig(Node3D)
│   ├── Mannequin  (mannequin.glb 인스턴스)
│   └── AnimationPlayer  (quaternius + m2m 라이브러리, dummy.gd 로드 패턴)
├── Debug(MeshInstance3D + ImmediateMesh, unshaded)   # 본 축·스틱·궤적
├── CamRig → Camera3D                                  # 마우스 드래그 오빗 · 휠 줌
└── HUD(CanvasLayer) → 리드아웃 Label + 상시 범례
```

- **`ClipProbe`**(`scenes/inspector/clip_probe.gd`, `class_name ClipProbe`): 인스펙터와 `tests/test_clips.gd`가 공유. `all_clips(player)`가 모든 라이브러리를 순회해 `"lib/Clip"` 목록을 만들고(`m2m/Rest_Pose` 필터 중앙화), `measure(clip)`가 1/30초 스텝으로 66본 쿼터니언을 스냅샷해 길이·프레임·loop_mode·`moved`·프레임당 최대/평균 회전 Δ·`loop_seam_deg`·`pelvis_drift`·`max_bone_pos`·`finite_ok`를 낸다. `.glb`에 클립이 추가되면 자동으로 잡힌다("죽은 에셋 0" 원칙과 정합).
- **리드아웃**: 인덱스·클립명·라이브러리·길이/프레임·재생 위치·loop 모드·재생 속도·프레임당 최대 본 회전 Δ(클립 전체 + 실시간 running max)·루프 이음매·pelvis 드리프트·본 위치 최댓값/유한성.
- **디버그 드로우**: GL Compatibility는 런타임 스켈레톤 기즈모가 없어 `ImmediateMesh` + unshaded 재질로 매 프레임 다시 그린다 — 본별 R/G/B 축, parent→child 스틱, `pelvis`/`hand_l·r`/`foot_l·r` 궤적 폴리라인(링버퍼). 라인 폭 1px 제약이 있어 축이 가늘게 보인다.
- **입력**: 가산 `clip_*` 그룹 — `[ ]` 이전/다음, `\` 정지, `,`·`.` 프레임 스크럽, `-`·`=` 재생 속도(0.05×–2×), `F5` loop 모드, `F2` 축, `F3` 궤적, `F4` 지표 리셋. `F1`은 `playground.tscn` 왕복.

## 실행
- 씬 경로 직접: `Godot --path . res://scenes/inspector/clip_inspector.tscn`
- 플레이그라운드에서 `F1`(`hud.gd`가 `change_scene_to_file`). `application/run/main_scene`은 `playground.tscn` 그대로.
- 인스펙터는 종료 시 자기가 바꾼 `loop_mode`를 복원한다 — 공유 `Animation` 리소스라 안 되돌리면 같은 세션의 플레이그라운드에 샌다.

## 헤드리스
측정 로직은 전부 `ClipProbe`에 있어 `tests/test_clips.gd`가 헤드리스로 검증한다. 씬 자체는 `tests/test_clip_inspector.gd`가 부팅·66본·열거 수·`clip_next` 동작까지 스모크한다. 입력·오버레이 코드는 자동 검증 대상이 아니다(`hud.gd`와 같은 방침).
