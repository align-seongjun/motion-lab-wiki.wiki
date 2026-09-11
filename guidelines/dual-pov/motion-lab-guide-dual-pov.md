# 1인칭/3인칭 조합 가이드

> 최초 작성일: 2026-09-10

`CameraRig.camera_mode`(시점)와 `player_host.facing_policy`(몸 정면)는 **독립
파라미터**다([ADR-015](motion-lab-adr-015-dual-pov-facing-policy) 결정 2). 서로를
강제하지 않으므로 조합이 4가지 나오는데, 실제로 쓰는 것은 3개다.

## 조합표

| 조합 | 쓰임 | 몸 정면 | 방향별 속력 | 자기 몸 |
|------|------|---------|-------------|---------|
| **TP + `MOVEMENT`** (기본) | 3인칭 기본 조작. Phase 11 이전과 동일 | 진행 방향(turn-to-move) | 상한 없음 — 전 방향 3단 gait | 그대로 보임 |
| **FP + `CAMERA`** | 1인칭 | 카메라 정면(정지 중에도) | 껍질 반경 상한: 옆·뒤 walk, 앞 대각 3단 | `first_person_body` 로 지움 |
| **TP + `CAMERA`** | 3인칭 조준 — 몸이 카메라를 보고 옆걸음 | 카메라 정면 | 같음 | 그대로 보임 |
| FP + `MOVEMENT` | **비권장** — 몸이 카메라 밑에서 돌아 후속 모듈의 조준 기준이 어긋난다 | 진행 방향 | 상한 없음 | 지움 |

## 전환

- 코드: `camera.set_camera_mode()` / `host.set_facing_policy()`. export 를 직접 대입해도
  같지만, 두 파라미터를 같은 방식으로 다루도록 호출 표면을 맞춰 뒀다.
- 검증 씬 4종 공용(`scenes/hud/training_pov_toggles.tscn`, [#139](https://github.com/align-seongjun/motion-lab-godot/issues/139) — Phase 11 엔 basic 씬에만 있었다): **I** = 시점 토글 · **O** = facing 토글. 한 키 순환이
  아니라 축마다 키를 둔 건 두 축이 독립이라는 성질을 육안이 보게 하려는 것이다. 두 액션은
  검증 씬 전용이라 EditorPlugin 자동 등록 목록에 없다(애드온 계약을 검증 편의로 늘리지
  않는다).
- basic 내장 카메라 조작 2종(FR-ML-038, [#141](https://github.com/align-seongjun/motion-lab-godot/issues/141)) — 이쪽은 검증 편의가 아니라
  **게임이 그대로 쓰는 동작**이라 애드온에 있고 EditorPlugin 이 마우스 버튼으로 자동 등록한다.
  **MMB** `camera_align` = 카메라를 몸 뒤로 글라이드(`CameraRig.align_yaw`, host 가 몸 yaw − π 를
  넘김) · **RMB** `camera_steer` = 홀드 중 몸이 카메라를 따라 회전. 조향은 authoring 값
  `facing_policy` 를 안 건드리고 `host.is_facing_camera()`(유효 정책)만 덮는다 — 몸 회전과
  옆·뒤 속력 상한(결정 4) 모두 유효 정책을 읽는다. `CAMERA` 정책에선 둘 다 사실상 no-op.

## 1인칭 자기 몸 — 어느 모드를 쓸까

| | `HIDE_BODY`(기본) | `HIDE_HEAD` |
|---|---|---|
| 아래를 볼 때 발 | 없음 | **보임** |
| 내 그림자 | 머리까지 온전 | **머리 없음** |
| 스플릿스크린·관전 | 그 카메라에서도 안 보임 | 머리만 안 보임 |

단일 메시라 둘 다 갖는 구성이 불가능해서 파라미터로 열어 뒀다([ADR-015] 결정 5).
메시를 head/body 로 나누면 이 선택 자체가 사라진다.

## 알려진 한계

- **앞 대각의 발 미끄러짐** — 대각 좌표에 전방 클립을 꽂아 껍질을 넓혔다. CC0 풀에 대각
  클립이 없어서다. 발은 정면을 밟고 이동은 45°.
- **달릴 때 승모근이 보임**(`HIDE_HEAD`) — 상체가 앞으로 기울면 어깨가 고정된 눈 위치
  쪽으로 회전해 들어온다. 카메라가 `head` 본을 따르지 않아서다.
- **빠르게 돌면 등이 보임** — `CAMERA` facing 의 몸 회전이 `turn_speed`(12 rad/s)로
  따라오는 동안.

셋 다 [ADR-015] "범위 밖 — 1인칭 존재감 3종" 으로 묶여 있다.
