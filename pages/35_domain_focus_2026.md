> **가중치가 큰 두 도메인(27% + 20%)에서 절반 가까운 점수가 갱신됩니다.**

## Domain 1. Agentic Architecture & Orchestration (27%)

가장 큰 비중입니다. 60문항이면 약 16문항입니다.

핵심 판단:

- **루프 종료 조건** — `stop_reason`이 `tool_use`인지 `end_turn`인지에 따라 다음 행동이 달라집니다. 모델이 도구를 요청했는데 결과를 넣지 않고 다시 호출하면 루프가 망가집니다.
- **코디네이터-서브에이전트 경계** — 무엇을 위임하고 무엇을 직접 판단할지. 위임할 때 컨텍스트를 얼마나 넘길지.
- **컨텍스트 전달** — 전체 대화를 넘기면 토큰이 폭발합니다. 요약, 구조화된 상태 객체, 참조 ID 중 무엇을 쓸지가 문제로 나옵니다.
- **병렬 실행** — 독립 작업은 병렬, 의존 작업은 순차. 부분 실패 시 재시도 범위.
- **프로그래밍적 강제 vs 프롬프트 지시** — "반드시 JSON으로"를 프롬프트로만 부탁할지, 스키마 검증과 재시도를 코드로 강제할지.

오답 패턴: 모든 작업을 서브에이전트에 위임, 모든 컨텍스트를 항상 전달, 실패 시 무한 재시도.

## Domain 2. Claude Code Configuration & Workflows (20%)

약 12문항. 최근 실무 변화가 가장 많이 반영되는 영역입니다.

- **CLAUDE.md 계층** — 사용자/프로젝트/디렉터리 규칙의 우선순위
- **설정 파일과 권한** — 허용 도구, 승인 정책
- **슬래시 커맨드·스킬·훅** — 반복 작업을 어디에 두는가
- **CI/CD 안에서의 Claude Code** — 비대화형 실행, 종료 코드, 로그
- **모델 선택** — 지금은 모델 크기보다 effort 조절이 먼저라는 감각(부록 참고)

오답 패턴: 모든 규칙을 사용자 설정에 몰아넣기, 훅으로 해야 할 검증을 프롬프트로 처리.

## Domain 3. Prompt Engineering & Structured Output (20%)

약 12문항. "프롬프트를 예쁘게 쓰는 법"이 아니라 **신뢰할 수 있는 출력을 만드는 설계**를 묻습니다.

- 출력 스키마 정의와 검증
- 검증 실패 시 재시도 전략(에러 메시지를 모델에 되먹임)
- few-shot 예시의 역할과 한계
- 긴 문서에서의 인용·근거 표시
- 평가 세트로 프롬프트 변경을 검증

36장에서 이 도메인 전용 템플릿을 다룹니다.

## Domain 4. Tool Design & MCP Integration (18%)

약 11문항.

- **도구 설명(description)** — 언제 쓰고 언제 쓰지 말아야 하는지까지 적혀 있어야 합니다
- **도구 경계** — 하나의 도구가 여러 일을 하면 모델이 헷갈립니다
- **에러 응답 구조** — 사람이 읽을 메시지 + 기계가 읽을 코드
- **MCP 서버 연결** — 권한 범위, 자격 증명, 도구 노출 최소화
- **멱등성** — 재시도해도 안전한 도구 설계

## Domain 5. Context Management & Reliability (15%)

약 9문항.

- 컨텍스트 창 관리(압축, 요약, 중요 정보 우선)
- 긴 대화에서 정보 손실 방지
- 출처 보존(provenance)
- 에스컬레이션과 사람 개입 지점
- 신뢰성 있는 재시도와 실패 전파

## 학습 배분 제안

| 주 | 집중 | 이유 |
| --- | --- | --- |
| 1~3주 | Domain 1 | 27% |
| 4~5주 | Domain 2 | 20% |
| 6~7주 | Domain 3 | 20% |
| 8~9주 | Domain 4 | 18% |
| 10주 | Domain 5 | 15% |
| 11주 | 시나리오 통합 | Part 7 |
| 12주 | 모의 풀이·오답 정리 | — |

29장의 12주 계획표와 함께 쓰면 됩니다.

### 참고한 공식 문서

- Anthropic Partner Academy — CCAR-F 인증 페이지(도메인 개요): [skilljar.com](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)
- Anthropic Partner Academy — FAQ: [skilljar.com](https://anthropic-partners.skilljar.com/page/faq-certifications)
- 도메인 가중치 정리(2026-11 확인): [velza.com](https://www.velza.com/blog/ccar-f-exam-guide-changes/)
- Claude Docs — Prompt engineering overview: [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
