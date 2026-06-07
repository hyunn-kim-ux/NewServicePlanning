# service-planning marketplace

> 신규 서비스 기획을 위한 멀티 에이전트 Claude Code 플러그인 마켓플레이스.

이 저장소는 Claude Code 플러그인 마켓플레이스입니다. 현재 한 개의 플러그인을 제공합니다.

| 플러그인 | 설명 |
|---|---|
| [`service-planning`](./service-planning/) | BA · 기획자 · QA 3역할이 협업해 한국어 기능 명세서를 생성하는 플러그인 |

## 설치

```
# 1. 마켓플레이스 등록
/plugin marketplace add hyunn-kim-ux/NewServicePlanning

# 2. 플러그인 설치
/plugin install service-planning@hyunn-kim-ux
```

자세한 사용법은 [service-planning/README.md](./service-planning/README.md)를 참고하세요.

## 저장소 구조

```
.
├── .claude-plugin/
│   └── marketplace.json     ← 마켓플레이스 정의
└── service-planning/        ← 플러그인
    ├── .claude-plugin/plugin.json
    ├── agents/
    ├── skills/
    ├── templates/
    └── README.md
```

## 라이선스

[MIT](./LICENSE)
