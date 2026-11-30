> 2026년 11월 29일 기준 (시험 가이드 v1.1 반영)

## 한 줄 정의

Claude Code는 **코드베이스를 읽고, 파일을 고치고, 명령을 실행하며, 개발 도구와 붙어서 일하는 에이전트형 코딩 도구**입니다. 대화창에 코드를 붙여 넣는 방식이 아니라, 내 프로젝트 폴더 안에서 직접 일합니다.

## 어디서 쓰나 — 네 가지 표면(surface)

| 표면 | 실행 형태 | 주로 쓰는 상황 |
| --- | --- | --- |
| 터미널 CLI | `claude` 명령 | 모든 기능. 자동화·스크립트의 기준 |
| IDE 확장 | VS Code, JetBrains | 편집기 옆에서 파일·diff를 보며 작업 |
| 데스크톱 앱 | macOS / Windows / Linux 앱 | 긴 작업을 창으로 띄워 두고 병행 |
| 웹·모바일 | `claude.ai/code`, 모바일 앱 | 원격 저장소 작업, 이동 중 확인 |

대부분의 표면은 Claude 구독 또는 Anthropic Console 계정이 필요합니다. 터미널 CLI·VS Code·JetBrains는 서드파티 제공자(Bedrock, Google Cloud, Foundry 등)도 지원합니다.

## 설치 (2026년 11월 기준)

공식 문서가 권하는 것은 **네이티브 설치**입니다. 설치 후 새 터미널에서 `claude --version`으로 확인합니다.

| 환경 | 명령 |
| --- | --- |
| macOS · Linux · WSL | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Windows PowerShell | `irm https://claude.ai/install.ps1 \| iex` |
| Windows CMD | `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd` |
| Homebrew | `brew install --cask claude-code` |
| WinGet | `winget install Anthropic.ClaudeCode` |
| Debian · Fedora · RHEL · Alpine | `apt` / `dnf` / `apk` 저장소 사용 |

- 네이티브 설치는 백그라운드로 자동 업데이트됩니다. Homebrew·WinGet 설치는 자동 업데이트되지 않으므로 주기적으로 `brew upgrade claude-code`, `winget upgrade Anthropic.ClaudeCode`를 실행합니다.
- 예전에 널리 쓰이던 `npm install -g @anthropic-ai/claude-code`는 이제 공식 문서의 기본 경로가 아닙니다. 이미 npm으로 설치해 두었다면 `claude update`로 올리거나 네이티브 설치로 옮기는 편이 안전합니다.
- Windows 네이티브 설치에서는 Git for Windows를 함께 두는 것을 권합니다. Bash 도구를 그대로 쓸 수 있습니다(WSL은 필요 없음).

## 주요 기능

1. 자연어로 기능 구현·수정 (여러 파일에 걸친 변경)
2. 코드베이스 탐색과 구조 이해 (`/init`으로 `AGENTS.md`/`CLAUDE.md` 초안 생성)
3. 버그 재현·원인 분석·수정과 테스트 실행
4. 프로젝트 규칙 문서(`CLAUDE.md`), 커스텀 슬래시 커맨드, Skills
5. Hooks — 도구 실행 전후에 검사·포맷·차단을 끼워 넣기
6. Subagents·Agent Teams — 병렬로 나눠 일하기
7. MCP 서버 연결로 외부 시스템(이슈 트래커, DB, 브라우저) 접근
8. CI/CD 통합 — `claude -p "..."` 비대화형 실행, GitHub Actions·GitLab CI
9. 세션 관리 — `--continue`, `--resume`, 컨텍스트 압축(`/compact`)

## Claude Code가 일반 Claude와 다른 점

| 기능 | 일반 Claude(웹 대화) | Claude Code |
| --- | --- | --- |
| 파일 시스템 접근 | X (업로드한 파일만) | O 프로젝트 폴더 전체 |
| 터미널 명령 실행 | X | O (승인·샌드박스 정책 안에서) |
| 코드베이스 탐색 | X | O 검색·읽기·요약 |
| 프로젝트 규칙 문서 | X | O `CLAUDE.md`, `.claude/rules/` |
| Hooks·Skills·Subagents | X | O |
| CI/CD 통합 | X | O `-p` 플래그 |
| MCP 연결 | 제한적 | O 서버 단위로 구성 |

## 첫 시작

```bash
# 1) 설치 확인
claude --version

# 2) 프로젝트 폴더에서 실행
cd my-project
claude

# 3) 프로젝트 규칙 문서 초안 만들기 (대화형)
> /init

# 4) 비대화형 모드 (CI/CD, 스크립트)
claude -p "변경된 파일만 코드 리뷰하고 결과를 JSON으로 출력해"
```

## 시험(Domain 3, 20%)과 연결되는 지점

Claude Certified Architect는 "Claude Code를 쓸 줄 아는가"보다 **"팀에서 안전하고 반복 가능하게 굴릴 수 있게 구성했는가"**를 묻습니다.

| 시험이 보는 것 | 이 책에서 |
| --- | --- |
| `CLAUDE.md` 계층과 우선순위 | 09.2 |
| `.claude/rules/` 조건부 규칙 | 09.3 |
| 커스텀 커맨드·Skills | 10.1~10.3 |
| Plan Mode vs 직접 실행 | 11.1~11.2 |
| CI/CD 파이프라인 통합 | 11.3 |

또한 2026년 11월 업데이트에서 Claude Code의 코드 실행 방식(Code Mode)과 모델 기본값이 바뀌었습니다. 자세한 차이는 같은 저자의 《Claude 기초부터 고급까지 100》 Part 12(업데이트 3. Claude Code Code Mode)에 정리해 두었습니다.

## 참고한 공식 문서

- Claude Code Docs — Overview(표면·설치): [code.claude.com](https://code.claude.com/docs/en/overview)
- Claude Code Docs — Setup(설치 방법 전체): [code.claude.com](https://code.claude.com/docs/en/setup)
- Claude Code Docs — Model configuration: [code.claude.com](https://code.claude.com/docs/en/model-config)
- Anthropic — Models overview: [platform.claude.com](https://platform.claude.com/docs/en/models/overview)

> 다음: [09.2 CLAUDE.md 설정 계층 구조](09_2_claude_md.md)
