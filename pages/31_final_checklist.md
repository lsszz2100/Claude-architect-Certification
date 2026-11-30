> 2026년 04월 05일 기준  
> O 시험 전날과 당일 확인 목록

[← Chapter 30](30_exam_strategy.md) | [목차](../TOC.md) | [마치며 →](32_conclusion.md)

## 시험 전날 체크리스트

### 지식 확인

#### Domain 1: Agentic Architecture (27%)

- [ ] 에이전틱 루프: `stop_reason == "end_turn"` 시 종료
- [ ] 서브에이전트는 코디네이터 컨텍스트 자동 상속 안 함
- [ ] `allowedTools`에 `"Task"` 포함해야 서브에이전트 스폰 가능
- [ ] 병렬 서브에이전트 = 한 응답에서 여러 Task 동시 호출
- [ ] 프로그래밍적 강제 vs 프롬프트 지시 차이 명확히 이해
- [ ] `PostToolUse` 훅: 데이터 정규화
- [ ] 프롬프트 체이닝 vs 동적 분해 차이 이해
- [ ] `fork_session`: 공통 기준점에서 독립 탐색

#### Domain 2: Tool Design & MCP (18%)

- [ ] 툴 설명 = LLM 툴 선택의 1차적 메커니즘
- [ ] `isError`, `errorCategory`, `isRetryable` 필드
- [ ] transient(재시도 가능) vs validation/business/permission(불가)
- [ ] 빈 결과 vs 액세스 실패 구분
- [ ] `tool_choice`: auto / any / 강제 지정
- [ ] 너무 많은 툴(18개)은 선택 신뢰도 저하
- [ ] `.mcp.json` (프로젝트) vs `~/.claude.json` (사용자)
- [ ] `${변수명}` 환경 변수 확장
- [ ] Grep vs Glob vs Read vs Edit vs Write 선택 기준

#### Domain 3: Claude Code (20%)

- [ ] CLAUDE.md 3단계 계층: 사용자 → 프로젝트 → 디렉토리
- [ ] 사용자 수준 CLAUDE.md는 팀 공유 안 됨
- [ ] `.claude/rules/`의 YAML frontmatter glob 패턴
- [ ] 팀 커맨드: `.claude/commands/` / 개인: `~/.claude/commands/`
- [ ] `context: fork`: 격리 서브에이전트 실행
- [ ] `allowed-tools`: 스킬 툴 제한
- [ ] `argument-hint`: 인자 없을 때 안내
- [ ] Plan Mode vs Direct Execution 선택 기준
- [ ] `-p` 플래그: CI/CD 비대화형 모드
- [ ] `--output-format json`: 기계 처리 가능 출력

#### Domain 4: Prompt Engineering (20%)

- [ ] 명시적 기준 > "보수적으로", "확신할 때만" 같은 모호한 지시
- [ ] FP 높은 카테고리 → 일시 비활성화 후 기준 개선
- [ ] Few-shot: 2-4개, 각각 다른 케이스
- [ ] tool_use = JSON 구문 오류 제거 (의미 오류는 별도 검증)
- [ ] nullable 필드: 없는 정보 환각 방지
- [ ] Batch API: 50% 비용 절감, 최대 24시간, 비차단 작업만
- [ ] 자기 리뷰 < 독립 인스턴스 리뷰
- [ ] 멀티패스: 파일별 분석 + 크로스파일 통합

#### Domain 5: Context Management (15%)

- [ ] Lost-in-the-Middle: 중간 정보 누락 → 중요 내용 앞뒤 배치
- [ ] 요약 시 수치(금액, 날짜, 번호) 반드시 보존
- [ ] 구조화된 사실 블록: 매 프롬프트에 핵심 사실 포함
- [ ] 에스컬레이션 = 명시적 요청, 정책 공백, 진전 불가
- [ ] 감정/자신감 점수로 에스컬레이션 결정 금지
- [ ] 구조화된 에러 컨텍스트: 실패 유형 + 부분 결과 + 대안
- [ ] 스크래치패드: 긴 세션 컨텍스트 저하 방지
- [ ] 상충 정보: 임의 선택 대신 두 수치 모두 출처와 함께

## 6개 시나리오 핵심 포인트 확인

| 시나리오 | 가장 중요한 포인트 |
|---------|-----------------|
| 1. 고객 지원 | get_customer → 프로그래밍적 게이트 |
| 2. Claude Code | Plan Mode 판단 기준 |
| 3. 멀티에이전트 연구 | 코디네이터 태스크 분해 (좁으면 범위 누락) |
| 4. 개발자 생산성 | 툴 배분 (전문화, 적은 수) |
| 5. CI/CD | `-p` 플래그, JSON 출력 |
| 6. 데이터 추출 | nullable 필드, 재시도 유효성 |

## 시험 당일 체크리스트

### 응시 전 준비 (2시간 전)

- [ ] 치트시트 마지막으로 훑어보기
- [ ] 등록 확인: [skilljar.com](https://anthropic.skilljar.com/claude-certified-architect-foundations-access-request)
- [ ] 응시 환경 확인 (인터넷, 조용한 공간)

### 문제 풀이 전략

시간 관리:
- 총 시험 시간 확인 후 문제당 평균 시간 계산
- 모르는 문제는 표시하고 패스 → 나중에 재검토
- 오답 감점 없음 → 모든 문제 반드시 선택

문제 분석 순서:
1. 시나리오 파악 (어떤 시나리오인가?)
2. 핵심 제약 조건 파악 ("critical", "first step", "most effective" 등)
3. 각 선택지의 근본 원인 분석
4. 가장 "결정론적"이고 "직접적인" 해결책 선택

함정 피하기:
- "프롬프트에 강조하면 된다" → 보통 X (프로그래밍적 강제가 필요한 경우)
- "감정/자신감으로 에스컬레이션" → 항상 X
- "더 많은 툴 제공" → 보통 X (적은 도구, 명확한 역할)
- "같은 세션에서 리뷰" → X (독립 인스턴스)

## 최종 마음가짐

### 합격자의 사고방식

이 시험은 "왜 이 선택이 더 나은가?" 를 판단하는 시험입니다.

모든 선택지가 그럴듯해 보일 수 있습니다.
하지만 항상 근본 원인 직접 해결 + 가장 낮은 복잡도 + 결정론적 보장을 기준으로 판단하세요.

```
정답의 패턴:
- 단순하고 직접적인 해결책
- 근본 원인을 직접 해결
- 결정론적 보장 (확률적 준수 < 프로그래밍적 강제)
- 적절한 복잡도 (과도한 엔지니어링 X)
```

> 당신은 이 책을 통해 충분히 준비했습니다. 시험에서 실력을 발휘하세요!

> 마지막으로: [마치며](32_conclusion.md)
