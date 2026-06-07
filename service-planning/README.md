# service-planning

> 신규 서비스 기획용 멀티 에이전트 플러그인 — BA · 기획자 · QA 3역할이 협업해 한국어 기능 명세서를 만듭니다.

## 개요

한 줄 요구사항을 입력하면 세 에이전트가 순차로 협업합니다:

- **BA** — 8개 카테고리(목적·대상·흐름·규칙·상태·연동·비기능·범위)로 요구사항을 수집하고 명세서 초안을 작성합니다 (핵심 화면 최소 3개 포함).
- **기획자** — 사용자 여정·비즈니스 로직·오류 UX·연동·범위 5개 차원으로 검토합니다.
- **QA** — 테스트 가능성·엣지 케이스·상태 전이·오류 처리·인수 기준 5개 차원으로 검토합니다 (기획자 피드백 참조).

명세서는 한국어로 작성되며 작업 폴더에 파일로 저장됩니다.

## 설치

### GitHub 마켓플레이스에서 설치

```
# 1. 마켓플레이스 등록
/plugin marketplace add hyunn-kim-ux/NewServicePlanning

# 2. 플러그인 설치
/plugin install service-planning@hyunn-kim-ux
```

### 로컬에서 설치 (개발용)

```
/plugin marketplace add <이 저장소의 절대경로>
/plugin install service-planning@hyunn-kim-ux
```

설치 확인: `/plugin`

> 플러그인 파일을 수정한 뒤에는 `/plugin marketplace update`로 변경분을 반영하세요.

## 사용법

### `/service-planning:spec "기능 설명"`

새 기능 명세서를 처음부터 작성합니다.

```
/service-planning:spec "소셜 로그인 (Google, Apple)"
```

흐름: BA가 질문하며 요구사항 수집 → 초안 생성(화면 3개↑) → 기획자 리뷰 → QA 리뷰 → 이슈를 Accept/Reject/Modify/Defer로 반영 → 검증 게이트 → 양쪽 점수 8 이상이면 최종화.

### `/service-planning:review 기능명`

명세서를 직접 수정한 뒤 기획자·QA 리뷰만 다시 돌립니다.

```
/service-planning:review social-login
```

## 출력 구조

```
docs/specs/{feature}/
└── {feature}-spec.md     ← 명세서 (9개 섹션)
```

## 구성 요소

```
service-planning/
├── .claude-plugin/plugin.json
├── agents/                 BA · 기획자 · QA 에이전트 정의
├── skills/                 spec · review 커맨드
├── templates/              명세서 양식 + 리뷰 수용 규칙 + 검증 게이트 규칙
└── README.md
```

## 설계 메모

- **언어**: 한국어 고정 (별도 설정 불필요)
- **저장**: 파일 기반 (Notion 미사용)
- **화면정의**: BA가 항상 대표 화면 3개 이상 작성
- **규칙 관리**: 리뷰 수용·검증 규칙을 `templates/`에 분리해 두 스킬이 공유 (한 곳만 고치면 전체 반영)
- 원본 [planning-plugin](https://github.com/ohmyhotelco/hare-cc-plugins/tree/main/planning-plugin)에서 3역할 워크플로우만 추출한 경량 버전 (번역·Notion·design·prototype 제외)
