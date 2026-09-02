# 오르기 판정 지오메트리

## 개요
`_find_ledge()`가 매 점프 입력마다 4단계 레이캐스트로 전방 턱의 존재·높이·두께를 실측해, 사전 배치된 마커 없이도 오르기 가능 여부를 판단한다.

## 판정 절차

1. **벽 감지**: 가슴 높이에서 전방으로 `CLIMB_REACH`(0.9m)까지 레이캐스트 — 막는 것이 없으면 오를 것도 없음.
2. **턱 높이 측정**: 벽 위치에서 위→아래로 레이캐스트해 윗면 높이를 잰다. `rise`(발밑 대비 높이)가 `CLIMB_MIN`(0.35m) ~ `CLIMB_HANG_MAX`(2.4m) 범위를 벗어나면 오르기 대상이 아니다(너무 낮으면 걸어서 오르고, 너무 높으면 손이 안 닿음).
3. **두께 측정**: 모서리에서 전방으로 `CLIMB_DEPTH_STEP`(0.12m)씩 전진하며 아래를 봐서, 윗면이 끊기는 지점까지의 거리를 잰다.
4. **분기**: 두께가 `CLIMB_MANTLE_MIN_DEPTH`(0.6m) 이상이면 mantle(올라서기), 그보다 얇으면 vault(넘어가기).

높이에 따른 추가 분기: `rise <= CLIMB_MANTLE_MAX`(1.6m)면 즉시 오르기, 그보다 높으면(~2.4m) 매달리기(hang) 상태로 먼저 전환한다.

## 이동 보간
- **mantle**: 수직 상승(`CLIMB_RISE_PORTION` = 55%)을 먼저 끝내고 나머지로 전진 — 대각선으로 바로 보간하면 몸이 벽을 통과해 보인다.
- **vault**: 턱보다 높은 정점을 가진 2차 베지어 포물선으로 이동 — 다리가 턱을 스치지 않게 여유(`CLIMB_VAULT_ARC`)를 둔다.

## 재생 클립
mantle/vault/hang의 시각 동작은 `quaternius`·`m2m` 라이브러리에서 온다. `mannequin_f` 시절 `NinjaJump_Start`/`ClimbUp_1m`로 자세만 흉내 내던 것을, 실제 parkour 클립으로 교체할 수 있다 — 현재 hang은 `m2m/Ledge_Hang`(M2M 클립, `custom/Hang` 대체, [motion-lab-adr-004-provenance-split-animation-libraries](motion-lab-adr-004-provenance-split-animation-libraries)), 나머지(`Climb_Wall`·`Land_Three_Point` 등)는 Phase 5 C8에서 `m2m` 라이브러리에 추가 배선 여부·범위를 판단한다. Quaternius 팩에 `_RM` 변형만 있는 climb 클립은 root 베이크아웃 후 `quaternius` 라이브러리에 들어간다.

## 설계 결정
**왜 마커 기반이 아니라 지오메트리 실측인가**: 레벨(Stage)에 파쿠르 지점을 하나하나 마킹해두는 대신 충돌 형상만으로 판정하므로, 새 지형을 추가해도 별도 파쿠르 메타데이터 없이 즉시 동작한다. 대가는 판정 로직 자체가 복잡해진다는 것 — 타이밍/거리 상수([motion-lab-arch-character-state-machine](motion-lab-arch-character-state-machine)의 관련 상수들)가 실측값에 맞춰 촘촘히 튜닝되어 있어, 캐릭터 스케일이나 hang 포즈(`m2m/Ledge_Hang`)를 바꾸면 이 상수들도 다시 재야 한다(`HANG_DROP`, `HANG_WALL_GAP` 주석 참고).
