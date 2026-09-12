# 3D 게임을 위한 캐릭터·애니메이션 기초 에셋 및 검증 파이프라인 — 문서 허브

---

## motion-lab

### 읽기 순서

**이 순서는 처음 접하는 개발자용 온보딩 전용**입니다. 이미 맥락이 있는 상태에서 작업을 이어갈 때는 [진행 상태](progress)의 "현재 상태" 블록에서 시작해 거기 링크된 문서만 확인합니다.

처음 접하는 개발자는 아래 순서를 따르세요:

1. **[용어 사전](motion-lab-glossary)** — 도메인·기술 용어 파악
2. **[요구사항 명세](motion-lab-requirements)** — 무엇을 만드는지 이해
3. **[아키텍처](motion-lab-architecture)** — 어떻게 설계했는지 이해
4. **[ADR](adr-index)** — 왜 이렇게 결정했는지 이해
5. **[개발 가이드라인](motion-lab-development-guidelines)** — 코딩 규칙 숙지
6. **[개발 계획](plan-index)** — 구현 순서와 Phase별 범위 파악
7. **[진행 상태](progress)** — 현재 어디까지 됐는지 확인

---

### 핵심 문서 (통합 스냅샷)

전체 내용을 한 파일에서 볼 수 있는 통합 문서입니다.

| 문서 | 설명 |
|------|------|
| [요구사항 명세](motion-lab-requirements) | 기능 요구사항 전체 |
| [아키텍처](motion-lab-architecture) | 기술 설계 전체 |
| [개발 가이드라인](motion-lab-development-guidelines) | 코딩 규칙 전체 |

### 세분화 문서 (영역별 버전 관리)

영역별로 독립 변경 이력을 추적합니다. 파일명은 날짜 없이 안정적으로 유지하고, **개정할 때는 파일을 옮기지 않고 같은 파일을 그대로 수정**합니다 — 줄 단위 이력은 git blame, 파일 단위 이력은 VSCode Timeline이 담당합니다. 큰 결정이 뒤집힐 때의 가독성은 ADR 체인이 담당합니다.

| 인덱스 | 영역 수 | 프리픽스 |
|--------|--------|---------|
| [requirements/index](requirements-index) | 11개 | `motion-lab-req-` |
| [architecture/index](architecture-index) | 8개 | `motion-lab-arch-` |
| [guidelines/index](guidelines-index) | 1개 | `motion-lab-guide-` |
| [plan/index](plan-index) | 7개 | `motion-lab-plan-` |

> **통합 vs 세분화**: 통합 문서는 전체를 빠르게 파악할 때, 세분화 문서는 특정 영역의 변경 이력을 추적할 때 사용합니다. **세분화 문서가 원본**이며, 통합 문서는 스냅샷입니다. 세분화 문서 변경 후 통합 문서도 갱신해야 합니다.

### 보조 문서

| 문서 | 설명 | 관리 방식 |
|------|------|----------|
| [개발 계획](plan-index) | Phase별 구현 계획 | 세분화 (Phase별 독립 파일) |
| [진행 상태](progress) | 현재 Phase, 다음 작업, 변경 로그 | **가변 문서** (직접 갱신) |
| [ADR 인덱스](adr-index) | 아키텍처 결정 기록 | 결정당 1파일 (불변) |
| [패치노트](patch-notes) | 애드온 릴리스별 사용자 체감 변경(Added/Changed/Fixed) | 릴리스마다 누적 ([QA 인덱스](qa-index)와 짝) |
| [용어 사전](motion-lab-glossary) | 도메인·기술 용어 정의 | 세분화 문서와 동일 (제자리 수정) |
| [환경 설정 가이드](motion-lab-setup) | 빌드·검증 게이트·에디터 실행 명령 | 제자리 수정 |

---

### 문서 갱신 규칙

1. **세분화 영역 변경**: 해당 파일을 **그대로 수정**(이동·복제 금지) → 인덱스 설명 갱신(경로가 안정적이라 보통 안 바뀜) → 통합 스냅샷 갱신. 변경 이력은 git blame / VSCode Timeline에 위임한다.
2. **아키텍처 결정 변경**: 새 ADR을 `adr/`에 추가하고 `adr-index.md` 목록에 넣는다. 이미 있는 결정을 뒤집는 것이면 이전 ADR의 상태를 `Superseded ([새 번호](...))`로 바꿔 체인을 남긴다 — 결정 변경 이력을 읽는 창구는 이 체인 하나로 통일한다.
3. **진행 상태 갱신**: `progress.md` 직접 수정 (유일한 가변 문서).
4. **개발 계획 변경**: `plan/` 해당 Phase 폴더의 파일을 그대로 수정 → `plan-index.md` 갱신.
5. **용어 추가/수정**: `glossary/`의 파일을 그대로 수정.
6. **통합 스냅샷**(`motion-lab-requirements.md`·`motion-lab-architecture.md`·`motion-lab-development-guidelines.md`): 항상 같은 파일을 덮어써서 갱신한다 — 아카이빙 대상이 아니다.
