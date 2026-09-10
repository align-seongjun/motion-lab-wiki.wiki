# 외부 에셋 라이선스/출처

## 개요
외부에서 들여온 3D 에셋의 라이선스를 추적해, 위키가 public으로 공개돼도 출처 표기 의무를 놓치지 않는다.

## 기능 요구사항

### FR-ML-090: 출처 라이선스 파일 동봉
- **우선순위**: P0
- **설명**: 외부 에셋을 들여올 때는 해당 에셋 폴더에 `LICENSE-{제작자}.txt` 형식으로 원본 라이선스를 함께 보관한다(예: `godot-test/addons/motion_lab/assets/LICENSE-mesh2motion.txt`). 벤더링한 원본 트리는 `blender/vendor/mesh2motion/SOURCES.md`에 upstream URL·커밋 SHA·파일별 라이선스·제외 항목을 명기한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).
- **수용 기준**: 3rd-party 에셋 폴더마다 라이선스 파일이 존재하고, 벤더 디렉토리에 `SOURCES.md`가 존재한다.

### FR-ML-091: 현재 사용 중인 외부 에셋
- **우선순위**: P0
- **설명**: 애니메이션·리그·마네킹 여성 메시 전량이 [Mesh2Motion `mesh2motion-assets`](https://github.com/Mesh2Motion/mesh2motion-app)에서 온다 — 아트 에셋(3D 모델·리그·애니메이션) 라이선스 **CC0 1.0 Universal**(퍼블릭 도메인, 출처 표기 의무 없음). 병합 소스의 원본은 Quaternius human 팩 + Mesh2Motion 자체 추가 클립이다. 앱/플랫폼 코드는 MIT지만 이 프로젝트는 아트 에셋만 벤더링한다.
- **수용 기준**: 이 표는 새 외부 에셋이 추가될 때마다 갱신한다. CC0가 아닌 서브트리(`3d-models/CC-SA/`, `rig-variations/human-{sintel,sophia,jay,bunny}.blend`, `CC0-packs/psx-lowpoly/`)는 벤더링에서 **제외**한다([motion-lab-adr-003-mesh2motion-animation-source](motion-lab-adr-003-mesh2motion-animation-source)).

#### 출처 체인(CC0상 법적 의무 아님, provenance 기록용)
- Quaternius (quaternius.com) — 베이스 human 모델·리그·애니메이션. CC0.
- Sketchpunklab — Mesh2Motion 익스포터의 human-rig 리타겟 알고리즘.
- Scott Petrovic — Mesh2Motion 프로젝트 메인테이너.

## 제약사항
- 커스텀으로 자작한 애니메이션(두 소스에 없어 직접 저작한 클립)은 자체 제작으로 간주한다 — 베이스 리그·메시는 Mesh2Motion(CC0) 유래다. 현재 자체 저작 클립은 0개다([motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)).
