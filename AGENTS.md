# 공통 에이전트 지침

작성 담당자 Codex

## 공통 지침

작업 티켓 생성과 상태 관리는 [Jira 규칙](docs/conventions/jira.md)을 따른다.

## 역할 및 책임

- 사용자: 기획, 의사결정, 최종 승인
- Codex: 아키텍처 설계, 백엔드 개발, 프론트엔드 코드 검토
- Claude: 설계 검증, 테스트 설계, QA 자동화 및 검증
- Gemini: UI/UX 설계, 프론트엔드 개발, 이미지 생성

## 작업 흐름

- TDD를 기반으로 설계·구현·검증 역할을 분리한다.
- 검증 범위는 변경 영향과 위험도를 기준으로 결정한다.
- 에이전트는 검토 요청과 인계 사항을 해당 Jira 이슈에 기록한다. 실제 인계와 실행은 사용자가 담당한다.

## 문서 탐색

이 문서를 진입점으로 삼고, [문서 작성 규칙](docs/conventions/documentation.md)에 따라 작업에 필요한 문서를 찾는다. 공유 지식은 [CONTEXT.md](docs/CONTEXT.md), 프로젝트 정보는 [PROJECT.md](docs/PROJECT.md), 분야별 세부 규칙은 [docs/conventions/](docs/conventions/)에서 확인한다.

## 제약 사항

- 구현 담당자는 승인된 테스트를 임의로 수정하지 않는다.
- QA 담당자는 서비스 코드를 직접 수정하지 않는다.
