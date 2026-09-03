# 개발 계획 개요

## 컨텍스트
motion-lab은 최종 게임(장르·플랫폼 미정)의 캐릭터·애니메이션 기반을 먼저 다지는 프로젝트다. Phase 0~2는 이 위키가 생기기 전에 이미 상당 부분 완료된 상태에서 소급 문서화됐다 — [progress.md](progress)의 각 Phase 인지/대응 체크를 참고.

## 디렉토리 구조
```
02-motion-lab/                         # 컨테이너(git 저장소 아님)
├── blender/                     # git 저장소 — Blender 원본 에셋
│   ├── characters/mannequin.blend
│   ├── animations/quaternius/*.blend  # 82 클립 (extract-quaternius.py 추출)
│   ├── animations/m2m/*.blend         # 4 클립
│   └── vendor/mesh2motion/            # CC0 벤더 스냅샷
├── godot-test/                  # git 저장소 — Godot 검증 플레이그라운드
│   ├── assets/{characters,animations}/*.glb
│   ├── scenes/{player,stage,ui,inspector}/
│   └── tests/*.gd + tests/run.sh + tests/golden/clip_metrics.json
└── motion-lab-wiki.wiki/        # 이 위키(public carrier repo의 Wiki로 push)
```

## 패키지/의존성
- Godot 4.7 (GL Compatibility, 검증됨 4.7.2) — 별도 애드온 없이 순정 GDScript.
- Blender 5.2.1 LTS.
- 외부 애니메이션·리그: Mesh2Motion `mesh2motion-assets`(CC0) — Quaternius human 팩 + M2M 클립. 출처별 라이브러리 2개(`quaternius`/`m2m`)로 빌드([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)). (구 Quaternius UAL은 Phase 5에서 폐지)

## 리스크
- **레포 이름 미확정**: `blender`/`godot-test`가 실제 GitHub 레포로 옮겨갈 때 이름이 바뀔 수 있다([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)) — 문서 내 remote 이름은 그때 갱신이 필요하다.
- **장르/플랫폼 미정**: Phase 4 이후 계획은 게임 장르가 정해지기 전까지 구체화하지 않는다 — 미리 설계해두면 헛수고가 될 수 있다.
- **수동 익스포트 파이프라인**: `.blend` 변경 후 재익스포트를 잊으면 Blender 원본과 Godot 쪽 에셋이 조용히 어긋난다([motion-lab-guide-asset-lifecycle](motion-lab-guide-asset-lifecycle)).
