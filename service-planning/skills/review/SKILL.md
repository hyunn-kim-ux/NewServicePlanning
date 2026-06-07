---
name: review
description: 기존 명세서를 직접 수정한 뒤, 기획자와 QA의 새 리뷰로 품질을 다시 확인할 때 사용합니다. 초안 생성 단계는 건너뛰고 리뷰 사이클만 실행합니다.
argument-hint: "[기능명]"
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Task
---

# 명세서 재리뷰

다음 기능의 명세서를 다시 검토합니다: **$ARGUMENTS**

작업 언어는 **한국어**입니다. 모든 사용자 대상 출력은 한국어로 작성합니다.

## 지침

### 1단계: 명세서 찾기

1. `docs/specs/{feature}/{feature}-spec.md`에서 명세서를 찾습니다
2. 파일이 없으면 안내 메시지와 함께 중단합니다: "해당 기능의 명세서를 찾을 수 없습니다. `/service-planning:spec \"{기능}\"`으로 먼저 생성하세요."
3. 이미 FINALIZED 상태이면 경고합니다 — 리뷰 시 Status가 `REVIEWING`으로 변경됩니다
4. 메타 블록의 Status를 `REVIEWING`으로, Last Updated를 현재 타임스탬프로 변경합니다

### 2단계: 순차 리뷰

**2a. 기획자 리뷰:**

```
Task(subagent_type: "planner", prompt: "docs/specs/{feature}/{feature}-spec.md의 기능 명세서를 검토하라. 명세서는 한국어로 작성되어 있다. 한국어로 리뷰하라. 사용자 여정 완성도, 비즈니스 로직 명확성, 오류 UX, 연동 일관성, 범위 실현 가능성을 평가하라. 리뷰를 구조화된 JSON으로 반환하라.")
```

**2b. QA 리뷰:** (기획자 피드백 포함)

```
Task(subagent_type: "qa", prompt: "docs/specs/{feature}/{feature}-spec.md의 기능 명세서를 검토하라. 명세서는 한국어로 작성되어 있다. 한국어로 리뷰하라. 기획자가 이미 검토하여 다음을 발견했다: {기획자_피드백_요약}. 테스트 가능성, 엣지 케이스, 기획자가 놓쳤을 영역에 집중하라. 리뷰를 구조화된 JSON으로 반환하라.")
```

### 3단계: 통합 피드백 제시

`templates/review-reception-rules.md`를 읽고 리뷰 수용 규율을 적용합니다.

- 전체 점수(기획자/QA)와 이전 라운드 대비 점수 추이를 제시합니다 (리뷰이력 참조)
- 각 이슈를 기술적 평가와 함께 제시합니다 (충돌·오독·임팩트·중복 표시)
- 영혼 없는 맞장구 금지, 기술적 평가를 직접 제시

### 4단계: 사용자 결정 및 반영

각 이슈에 대해 Accept / Reject / Modify / Defer를 묻고, 수용된 변경을 `{feature}-spec.md`에 반영합니다. review-reception-rules.md의 반영 규율을 따릅니다. 리뷰이력에 이번 라운드 결과를 추가합니다.

### 5단계: 검증 게이트 및 최종화

최종화를 선택하면 `templates/verification-rules.md`의 검증 게이트를 실행합니다. 모든 수용 이슈가 반영되었는지 확인한 뒤, Status를 `FINALIZED`로 변경하고 요약을 제시합니다.

## 오류 처리

- 에이전트가 실패하면 오류를 보고하고 재시도할지 건너뛸지 묻습니다
- 명세서 파일이 비어 있거나 손상되었으면 `/service-planning:spec`으로 재생성을 안내합니다
