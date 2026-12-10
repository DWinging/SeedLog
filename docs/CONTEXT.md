# SeedLog 공유 컨텍스트

작성 담당자 공동

## 현재 프로젝트 컨텍스트

SeedLog는 알고리즘 블로그와 AI 기반 개발 자동화를 위한 프로젝트다. 현재 Harness는 공통 작업 규칙과 에이전트별 문서 골격을 갖추고 있다. 프로젝트 범위와 기술 스택은 [PROJECT.md](PROJECT.md)에서 관리한다.

## 주요 결정 사항 및 판단 근거

- 에이전트의 공통 규칙은 [AGENTS.md](../AGENTS.md)와 관련 컨벤션에 둔다. 전용 지침에서 공통 기준을 참조하면 에이전트별 문서에 동일한 규칙을 반복해서 관리할 필요가 줄어든다.
- 작업과 관련한 기록은 이슈 단위로 조회할 수 있도록 Jira에서 관리한다. 여러 작업에서 재사용할 판단 근거와 해결 방법은 이 문서에 남긴다. 자세한 기준은 [문서 작성 규칙](conventions/documentation.md)을 따른다.

## 발견된 문제와 해결 방법

- Git은 빈 디렉터리를 보존하지 않는다. Harness처럼 공유가 필요한 빈 경로에는 빈 `.gitkeep` 파일을 두고 해당 파일이 Git 무시 규칙에 걸리지 않는지 확인한다. [KAN-4](https://seedlog.atlassian.net/browse/KAN-4)
- `.gitignore`의 `logs` 패턴은 하위 경로의 같은 이름에도 적용된다. 루트의 실행 로그만 제외할 때는 `/logs/`를 사용한다. [KAN-4](https://seedlog.atlassian.net/browse/KAN-4)

## 작업 시 주의 사항

- Claude Code는 [CLAUDE.md](../CLAUDE.md)의 `@AGENTS.md`를 통해 공통 지침을 읽는다. Antigravity는 작업 공간부터 저장소 루트까지의 `AGENTS.md`와 `GEMINI.md`를 자동으로 읽는다. SeedLog는 공통 지침의 원본을 루트 [AGENTS.md](../AGENTS.md)에 둔다. [KAN-7](https://seedlog.atlassian.net/browse/KAN-7)
- Git에 표시되는 파일과 이미 커밋되어 다른 체크아웃에 포함되는 파일을 구분한다. 디렉터리 공유 여부를 확인할 때도 이 차이를 적용한다. [KAN-4](https://seedlog.atlassian.net/browse/KAN-4)

## 관련 문서 및 Jira 참조

- [프로젝트 소개](../README.md) · [Jira 규칙](conventions/jira.md) · [Git 규칙](conventions/git.md)
- [초기 Harness 골격과 Git 구조 검증](https://seedlog.atlassian.net/browse/KAN-4)
- [공통 작업 규칙과 QA 확인 사항](https://seedlog.atlassian.net/browse/KAN-5)
- [공유 지식 관리 체계 전환](https://seedlog.atlassian.net/browse/KAN-6)
