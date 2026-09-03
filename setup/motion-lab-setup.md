# 환경 설정 가이드

> 최초 작성일: 2026-09-03

## 개발 환경
- **Blender**: 5.2.1 LTS. `blender/` 아래 `.blend` 원본을 편집. 예: `/Applications/Blender.app/Contents/MacOS/Blender`
- **Godot**: 4.7 (검증됨: 4.7.2.stable), GL Compatibility 렌더러, 순정 GDScript(애드온 없음). 예: `/Applications/Godot.app/Contents/MacOS/Godot`
- `blender/`·`godot-test/`는 각각 독립 git 저장소다([motion-lab-arch-repo-structure](motion-lab-arch-repo-structure)).

## 에셋 빌드(Blender → Godot)
`blender/`의 `.blend`를 `.glb`로 내보내 `godot-test/assets/`에 반영한다. 자동 동기화는 없고 스크립트 3개를 수동 실행한다([motion-lab-guide-asset-lifecycle](motion-lab-guide-asset-lifecycle), `blender/PIPELINE.md`):

```
BLENDER=/Applications/Blender.app/Contents/MacOS/Blender
cd blender
$BLENDER -b --python scripts/build-quaternius.py                       # → godot-test/assets/animations/quaternius.glb (82 클립)
$BLENDER -b --python scripts/build-m2m.py                              # → godot-test/assets/animations/m2m.glb (4 클립)
$BLENDER -b characters/mannequin.blend --python scripts/build-character.py  # → godot-test/assets/characters/mannequin.glb
```
클립을 추가/수정하면 해당 `.glb`만 재빌드하고, 이후 헤드리스 게이트로 회귀를 확인한다.

## 헤드리스 검증 게이트
```
cd godot-test
bash tests/run.sh                 # --import + 테스트 5종 + 경고 게이트, 종료 코드 0 = 통과
GODOT=/path/to/Godot bash tests/run.sh   # Godot 경로 지정
```
- 통과: 마지막 줄 `run.sh: 전부 통과 (실패 0 / 경고 0)`, 종료 코드 0.
- 개별 실행:
  ```
  $GODOT --headless --path . --script tests/test_playground.gd   # 골든패스 순회
  $GODOT --headless --path . --script tests/test_clips.gd        # 클립 단위 (85 클립 재생·측정·golden 대조)
  $GODOT --headless --path . --script tests/test_stage.gd        # 매니페스트 ↔ 씬 정합
  ```
- 클립 측정 golden 재생성: `$GODOT --headless --path . --script tests/test_clips.gd -- --update-golden`
- 리그·애니메이션·구역을 바꾼 뒤에는 반드시 재실행한다([motion-lab-req-validation](motion-lab-req-validation)).
- **주의**: Godot 에디터를 열어둔 채 `run.sh`/`--import`를 돌리면 락 경합으로 멈출 수 있다 — 게이트용으로는 에디터를 닫는다. `class_name`을 새로 추가한 직후엔 `--import` 1회가 필요하다.

## Godot 에디터에서 직접 확인
```
cd godot-test
/Applications/Godot.app/Contents/MacOS/Godot --path . --editor
```
- **`scenes/playground.tscn`**(F6): 재설계된 세트장 순회 — hub → 이동 레인(경사·계단·물·밀기) → 파쿠르 코스 → 전투 아레나 → 상호작용 마을 → 상태 코너. 조작은 게임 내 `Tab` 도움말.
- **`scenes/inspector/clip_inspector.tscn`** (또는 플레이그라운드에서 `F1`): 클립 육안 검증 — `[` `]` 이전/다음, `\` 정지, `,` `.` 스크럽, `-` `=` 속도, `F2` 축, `F3` 궤적, `F5` 루프. 86 클립을 하나씩 재생하며 터짐·프리즈·이음매·리드아웃 수치 확인([motion-lab-arch-clip-inspector](motion-lab-arch-clip-inspector)).
