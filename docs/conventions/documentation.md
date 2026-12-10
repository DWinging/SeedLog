# 문서 작성 규칙

작성 담당자 Codex

## 문서 구조

- 공유 문서는 Git에서 관리하며 모든 에이전트가 조회할 수 있다.
- [AGENTS.md](../../AGENTS.md)를 문서 탐색의 진입점으로 삼고, 세부 규칙은 해당 문서에서 관리한다.
- [CONTEXT.md](../CONTEXT.md)는 모든 에이전트가 공유한다. 현재 프로젝트 컨텍스트, 주요 결정 사항과 판단 근거, 발견된 문제와 해결 방법, 작업 시 주의 사항, 관련 문서 및 Jira 참조를 관리한다.
- 작업 이력, 진행 상태, 검증 결과 및 인계 사항은 [Jira 이슈](jira.md#작업-기록)에 기록한다. 코드 변경 이력은 [Git](git.md#커밋)에서 관리한다.

### 문서 디렉터리

| 경로 | 관리 대상 | 담당 주체 |
| --- | --- | --- |
| [docs/](../) | 프로젝트 개요와 공유 컨텍스트 | `PROJECT.md`는 Codex, `CONTEXT.md`는 모든 에이전트 공동 |
| [docs/conventions/](./) | 분야별 작업 규칙 | 각 문서의 작성 담당자 |
| [docs/requirements/](../requirements/) | 서비스 요구사항과 범위 | 사용자가 결정하고 담당 에이전트가 문서화 |
| [docs/design/](../design/) | 아키텍처와 UI/UX 설계 | Codex는 아키텍처, Gemini는 UI/UX 설계 |
| [docs/decisions/](../decisions/) | 주요 결정의 근거와 검토한 대안 | 담당 에이전트가 기록하고 사용자가 최종 결정 |
| [docs/qa/](../qa/) | 재사용 가능한 테스트 설계와 검증 기준 | Claude |

### Skills 디렉터리

| 경로 | 역할 |
| --- | --- |
| [skills/common/](../../skills/common/) | 여러 에이전트가 공통으로 사용할 스킬 관리 |
| [skills/codex/](../../skills/codex/) | Codex 전용 스킬 관리 |
| [skills/claude/](../../skills/claude/) | Claude 전용 스킬 관리 |
| [skills/gemini/](../../skills/gemini/) | Gemini 전용 스킬 관리 |
| [.agents/skills/](../../.agents/skills/) | Codex와 Antigravity가 프로젝트 스킬을 발견하는 경로 |
| [.claude/skills/](../../.claude/skills/) | Claude Code가 프로젝트 스킬을 발견하는 경로 |

실행 환경별로 어떤 스킬을 물리적으로 배치할지와 동기화 방식은 검증 이후 확정한다. [Antigravity의 스킬 검색 경로](https://antigravity.google/docs/customization-discovery/) · [Claude Code의 프로젝트 스킬 경로](https://code.claude.com/docs/en/skills)

## 식별자

Jira Issue Key를 기준으로 해당 작업에 필요한 문서만 탐색한다.

## 갱신 및 기록 규칙

- 담당 에이전트가 문서를 작성하고 갱신한다. 공통 규칙을 변경할 때는 사용자 승인을 받는다.
- 새로운 지식이 생기거나 기존 정보가 바뀐 경우에만 CONTEXT.md를 갱신한다.
- CONTEXT.md에 단순 작업 이력을 추가하지 않는다. 기존 내용과 겹치는 정보는 해당 항목에 통합하고, 다른 문서에 이미 정리된 규칙은 링크로 참조한다.
