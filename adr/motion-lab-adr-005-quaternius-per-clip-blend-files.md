# ADR-005: 애니메이션 클립을 `animations/<출처>/` 클립별 `.blend`로 관리한다

> 최초 작성일: 2026-09-03
> 상태: Accepted

## 배경

[ADR-004](motion-lab-adr-004-provenance-split-animation-libraries)는 `quaternius`
라이브러리를 **vendor 번들(`Quaternius-human-packs.blend`)에서 단일 소스 스크립트가
직접 읽어 빌드**하고 "한 번 빌드 후 사실상 동결"한다고 규정했다. 근거는 "무손질에
가까운 벤더 풀을 파생 파일에 섞지 않는다 — 출처 추적과 upstream 재동기화가 깨끗하다".

그 결과 프로젝트가 출하하는 86개 클립 중 `blender/animations/`에 파일로 보이는 건
`m2m` 4개뿐이고, `quaternius` 82개는 읽기 전용 번들 안에 통째로 숨어 있었다.
`blender/animations/`만 봐서는 어떤 클립을 출하하는지 알 수 없다.

또 ADR-004 당시 `m2m` 작업본 파일명에 `m2m-` 접두사를 붙였는데, 출처가 늘거나
클립이 많아지면 접두사보다 **디렉토리**가 훨씬 스캔하기 쉽다.

## 결정

**애니메이션 클립을 `blender/animations/<출처>/<클립>.blend`로 관리한다. 출처는
디렉토리(`m2m/`, `quaternius/`), 클립명은 파일명(kebab-case, 접두사 없음).**

- `m2m` 작업본 4개를 `animations/m2m-*.blend` → `animations/m2m/*.blend`로 이동
  (접두사 제거, override를 `//../../characters/mannequin.blend`로 relink).
- `scripts/extract-quaternius.py`(run-once)로 Quaternius 팩 82클립을
  `animations/quaternius/*.blend` 82개로 1회 추출한다. 각 파일 = 언컨스트레인 팩
  deform 아마추어 66본 + 액션 1개(자체 완결, 링크 없음).
- **DROP 5 · `_RM` 3개 root 베이크아웃 · `_RM` 접미사 제거는 추출 시점에 반영**한다.
  `build-quaternius.py`는 82파일을 순회해 append → NLA → export 하는 스크립트로
  축소되고, DROP/RM 분기를 잃는다.
- `build-quaternius.py`의 `CLIPS` 82행이 클립 목록의 정본이며, `{디스크의 파일} ==
  {CLIPS}` · `len == 82`를 매 빌드에서 assert한다.
- **vendor 번들은 삭제하지 않는다** — 핀 고정 CC0 스냅샷이자 재추출 소스로 유지한다.
- glb 안의 클립 이름과 출력 glb 파일명은 불변(Godot 코드·커버리지 감사표·ADR 참조값).

이 결정 후 `build-quaternius.py`와 `build-m2m.py`는 구조가 같다(베이스 rig에 클립별
`.blend`의 액션을 append → NLA → `export_def_bones` export). `quaternius` 베이스는
`CLIPS[0]`의 파일(언컨스트레인 팩 아마추어), `m2m` 베이스는 `mannequin.blend`
(컨트롤 릭)라는 점만 다르다.

## 근거

- **저작 모델 단일화.** `quaternius`도 `m2m`과 똑같이 `animations/<출처>/`의 클립별
  `.blend`. "이건 팩이라 특별" 예외가 없어진다.
- **`animations/<출처>/`가 출하 클립의 정본 목록.** 번들 속을 들여다보지 않아도 된다.
- **클립별 VCS/LFS 그래뉼래러티.** 클립 하나 수정 = ~300 KB 파일 1개 재커밋 (vs
  13.7 MB 번들 전체 재커밋 — ADR-004가 `.glb` 부분 갱신 불가로 피하려던 문제의
  소스 측 대응). `modeling-commit-push-cadence` 메모리의 작은 단위 커밋과 부합.
- **빌드에서 정책 분기 제거.** DROP/RM 로직이 run-once 추출로 빠지고, 빌드는 순수
  조립이 된다.
- **접두사 → 디렉토리.** 출처가 3개 이상 되거나 클립이 수십 개면 폴더가 낫다.

## 비용

- 추출 단계(run-once) + upstream 재동기화 절차 신설.
- LFS 오브젝트 82개(≈ +24 MB; 번들 유지라 저장소 순증).
- 추출 스크립트·82행 `CLIPS` 매니페스트 유지보수.
- 추출 파일과 번들이 이중 진실이 될 위험 — 아래 재동기화 절차로 관리.

## 재동기화 절차 (upstream 갱신 시)

1. 새 핀 번들을 `vendor/mesh2motion/CC0-packs/Quaternius/`에 벤더링, `SOURCES.md`
   커밋 SHA 갱신.
2. `blender -b <새 번들> --python scripts/extract-quaternius.py -- --force`.
   추출 재동기화 가드(`액션 87개`, DROP/RM 이름 존재)가 번들 형태 변화를 크게 알린다.
3. `git diff`(LFS)로 클립별 변화 검토. 없어진/새 액션은 `build-quaternius.py`
   `CLIPS`·`EXPECTED_FINAL_COUNT`·커버리지 감사표에 반영.
4. `build-quaternius.py` 재빌드.
5. 스켈레톤 66본 이름·순서 동일성 + 헤드리스 골든패스 재검증.
6. 벤더링 커밋과 추출 커밋을 분리한다.

## ADR-004와의 관계

ADR-004의 **`quaternius` 빌드 소스(vendor 직접)와 "동결" 성격만** 이 ADR로 개정한다.
나머지(라이브러리 2분할 `quaternius`/`m2m` 경계, `m2m` `combine-and-export` 파이프라인,
Godot에 2개 임포트, `custom/Hang` → `m2m/Ledge_Hang` 폐지)는 그대로 유효하다.
ADR-004는 Superseded가 아니라 Accepted로 두고 해당 표에 이 ADR을 참조한다.

## 번복 조건

- 82파일 유지비가 이득을 넘어서면(예: upstream을 자주 당기게 되어 매 재동기화마다
  82파일 diff가 부담) 번들 직접 빌드로 회귀하고 `build-quaternius.py`에 DROP/RM
  분기를 되돌린다.
