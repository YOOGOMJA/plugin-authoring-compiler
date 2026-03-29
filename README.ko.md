# plugin-authoring-compiler

Codex와 Claude를 위한 크로스플랫폼 플러그인 작성, 가져오기, 정규화, 검토, 릴리즈 준비 도구입니다.

`plugin-authoring-compiler`는 새 플러그인을 만들거나, 기존 Claude-first 또는 Codex-first 플러그인을 가져와 공통 규격으로 정규화한 뒤, 두 생태계에 필요한 산출물을 릴리즈 가능한 상태로 만들어줍니다.

## 현재 상태

이 저장소는 현재 설계 및 구현 계획 단계에 있습니다.

현재 집중하는 범위는 다음과 같습니다.

- 제품 범위 고정
- canonical spec 정의
- 번들 규칙 레지스트리 설계
- coverage audit 단계 정의
- emitter 및 review 파이프라인 계획

## 왜 필요한가

크로스플랫폼 플러그인 작성은 반복적이고, 실수하기 쉽습니다.

대표적인 문제:

- 플러그인이 Claude 전용 또는 Codex 전용으로 시작됨
- 용어와 이름이 플랫폼마다 달라짐
- marketplace metadata가 뒤늦게 불규칙하게 추가됨
- manifest 규칙이 시간에 따라 바뀜
- 실제 배포 가능 여부를 확인하려면 여러 정책과 스키마를 함께 봐야 함

이 프로젝트는 이 문제를 컴파일 문제처럼 다룹니다.

- 입력은 하나의 canonical spec
- 출력은 플랫폼별 산출물
- 규칙은 버전된 번들 캐시
- 릴리즈 전에는 명시적인 검증 관문을 거칩니다

## 제품 정의

`plugin-authoring-compiler`는 크로스플랫폼 플러그인 작성 및 릴리즈 준비 시스템입니다.

권위 데이터는 `plugin.spec.yaml` 하나이며, 플랫폼별 manifest와 marketplace 파일은 마이그레이션 입력이 될 수는 있어도 장기적인 source of truth는 아닙니다.

다음 책임을 가집니다.

- 중립적인 규격에서 새 플러그인 스켈레톤 생성
- Claude-first 또는 Codex-first 플러그인 가져오기
- 플랫폼별 입력을 공통 플러그인 규격으로 정규화
- Codex 및 Claude manifest 생성
- 양쪽 marketplace metadata 생성
- 호환성, 이름 규칙, 스키마, 릴리즈 준비 상태 검토

다음은 범위에서 제외합니다.

- 임의의 도메인 기능을 자동 생성하는 일
- 범용 플러그인 런타임 역할
- 공식 marketplace 직접 제출 자동화
- 일반 사용자 실행 중 실시간 플랫폼 규칙 fetch

## 핵심 원칙

### 1. Canonical Spec 우선

권위 데이터는 플랫폼 manifest가 아니라 하나의 plugin spec입니다.

플랫폼별 파일은 마이그레이션 입력이 될 수 있지만, 최종적으로는 canonical spec에서 관리되는 출력물이어야 합니다.

v1에서는 public skill을 canonical spec에 한 번만 선언하며, 이는 활성화된 모든 플랫폼 타깃에 공통으로 적용됩니다.

### 2. 런타임 자기완결성

배포된 플러그인은 번들된 규칙 레지스트리와 내부 스크립트만으로 동작해야 합니다.

개발 중에는 upstream helper skill을 사용할 수 있지만, 최종 사용자가 그것들을 설치해야 할 필요는 없어야 합니다.

### 3. 작은 Public Skill Surface

사용자에게는 몇 개의 오케스트레이션 스킬만 노출하고, 무거운 로직은 scripts와 registry data로 숨깁니다.

권장 public skill:

- `plugin-author`
- `plugin-import`
- `plugin-review`
- `plugin-release`

### 4. Gate 기반 결정적 파이프라인

시스템은 다음 순서로 단계별 구현/검증합니다.

1. 계약 고정
2. 규칙 registry 구축
3. registry coverage 검증
4. emitter 구현
5. review gate 구현
6. public skill 추가

## 예정 아키텍처

```text
plugin-authoring-compiler/
  README.md
  README.ko.md
  docs/
    plans/
  data/
    registry/
      codex/
      claude/
      cross-platform/
  scripts/
    sync_codex_rules.py
    sync_claude_rules.py
    normalize_rules.py
    coverage_audit.py
    emit_codex.py
    emit_claude.py
    emit_marketplace.py
    review_plugin.py
  skills/
    plugin-author/
    plugin-import/
    plugin-review/
    plugin-release/
```

## 기본 워크플로우

### 사용자 워크플로우

1. 중립적인 규격에서 플러그인을 시작하거나 기존 플러그인을 가져옵니다.
2. 이를 `plugin.spec.yaml`로 정규화합니다.
3. Codex와 Claude 산출물을 생성합니다.
4. marketplace 메타데이터를 생성합니다.
5. 검증을 실행합니다.
6. release-ready 상태가 되면 배포합니다.

### 유지보수자 워크플로우

1. 공식 문서, 스키마, 대표 예시를 동기화합니다.
2. 이를 번들 registry 데이터로 정규화합니다.
3. emitter와 reviewer가 필요한 정보를 모두 갖췄는지 검사합니다.
4. registry snapshot을 버전 관리하고 플러그인에 포함해 배포합니다.

## 런타임 및 의존성 전략

이 프로젝트는 런타임에서 자기완결적으로 동작하도록 설계합니다.

즉:

- `skill-creator`, `plugin-creator`, `writing-skills`는 개발 가이드로 사용
- 배포된 플러그인의 런타임 의존성으로는 사용하지 않음
- 결정적 동작에 필요한 스크립트, 템플릿, 규칙 아티팩트만 포함

## 이름 선정 이유

저장소 이름을 `plugin-authoring-compiler`로 정한 이유는, 이 제품이 단순한 마이그레이션 도구보다 넓고 일반적인 plugin creator보다 좁기 때문입니다.

포함하는 범위:

- 작성 시작
- import 및 migration
- normalization
- metadata emission
- release preparation

## Non-Goals

- 사용자의 플러그인 비즈니스 로직 구현
- 플랫폼 고유 문서를 대체하는 일
- 플랫폼 차이를 완전히 숨기는 일
- v1에서 임의의 레거시 레포 구조를 모두 지원하는 일
- 유지보수 내부 절차를 public skill로 과도하게 노출하는 일

## 저장소 문서

- 설계 문서: [`docs/plans/2026-03-29-plugin-authoring-compiler-design.md`](./docs/plans/2026-03-29-plugin-authoring-compiler-design.md)
- 구현 계획: [`docs/plans/2026-03-29-plugin-authoring-compiler-implementation.md`](./docs/plans/2026-03-29-plugin-authoring-compiler-implementation.md)

## 단기 로드맵

- canonical plugin spec 정의
- 초기 Codex/Claude 규칙 레지스트리 구축
- 생성 전에 registry coverage 검증
- manifest 및 marketplace 메타데이터용 결정적 emitter 구현
- 이름 규칙, 스키마 변경, 릴리즈 준비 상태에 대한 검증 관문 구현
- 내부 파이프라인 위에 얇은 public skill 추가
