# Claude Architect 자격증 준비 가이드

**한국어** · [English](README.en.md)

[![GitHub stars](https://img.shields.io/github/stars/lsszz2100/Claude-architect-Certification?style=social)](https://github.com/lsszz2100/Claude-architect-Certification/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/lsszz2100/Claude-architect-Certification?style=social)](https://github.com/lsszz2100/Claude-architect-Certification/forks)
[![WikiDocs](https://img.shields.io/badge/WikiDocs-전체_본문_무료로_읽기-3f51b5)](https://wikidocs.net/book/19518)
[![Listed in awesome-claude-code-toolkit](https://img.shields.io/badge/awesome--claude--code--toolkit-Resources-6b4fbb)](https://github.com/rohitg00/awesome-claude-code-toolkit)

![Claude Certified Architect 자격증 준비 가이드 표지](assets/cover.png)

초급자부터 합격까지 — 실무 중심으로 정리한 학습서

[rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit)의 **Resources**에 등재되었습니다.

## 이 책에서 얻는 것 세 줄

- 6개 시나리오 중 4개가 출제되는 시험 구조를 기준으로 도메인별 개념을 정리합니다.
- 에이전트 아키텍처, 도구 설계, MCP, 컨텍스트 관리, 평가와 운영을 실무 예시로 익힙니다.
- 60문항 120분, 합격 720/1000에 맞춘 복습 순서와 확인 문제를 제공합니다.

대상 독자: Claude Certified Architect – Foundations 취득을 준비하는 개발자와 솔루션 아키텍트.

전자책(PDF·EPUB) 구매: [구매 페이지 열기](https://wikidocs.net/buy/ebook/19518), 8,000원 · [예스24](https://www.yes24.com/product/goods/203153777) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903921) · 전체 본문 무료 읽기: [위키독스 19518](https://wikidocs.net/book/19518)

## 바로 시작하기 (Quick Start)

1. **무료로 본문 읽기** — [위키독스 book/19518](https://wikidocs.net/book/19518)에서 Part 1부터 순서대로 읽습니다. 이 저장소의 `pages/`와 같은 내용입니다.
2. **목차 따라가기** — [TOC.md](https://github.com/lsszz2100/Claude-architect-Certification/blob/main/TOC.md)의 Chapter 01–16으로 5개 도메인 개념을 익힙니다.
3. **실전 점검** — Part 7 시나리오(Ch.17–22), Part 8 샘플 문제 해설과 연습 문제 50선(Ch.23–26), 부록 B 치트시트로 마무리합니다.

## 목차 미리보기

- Part 1. 기초 — Claude와 AI 이해 (Ch.01–03)
- Part 2. Domain 1 — Agentic Architecture & Orchestration (27%, Ch.04–06)
- Part 3. Domain 2 — Tool Design & MCP Integration (18%, Ch.07–08)
- Part 4. Domain 3 — Claude Code Configuration & Workflows (20%, Ch.09–11)
- Part 5. Domain 4 — Prompt Engineering & Structured Output (20%, Ch.12–14)
- Part 6. Domain 5 — Context Management & Reliability (15%, Ch.15–16)
- Part 7. 실전 시나리오 (Ch.17–22)
- Part 8. 실전 문제 풀이 (Ch.23–26)
- Part 9. 시험 전략과 마무리 (Ch.27–31, 마치며)
- Part 10. 2026년 11·12월 업데이트 (Ch.33–39)
- 부록 A–D. 용어 사전 · 치트시트 · 추가 학습 리소스 · 실습 코드 모음

함께 읽는 책

AI_Innovation_Studio가 함께 낸 책입니다. 모두 위키독스에서 본문을 무료로 읽을 수 있고, 전자책으로도 판매합니다.

- [Claude 기초부터 고급까지 100](https://wikidocs.net/book/19729) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153839) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911851)
- [GPT & Codex 기초부터 고급까지 100](https://wikidocs.net/book/20375) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153843) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013911921)
- [처음 시작하는 Gemini Omni](https://wikidocs.net/book/19471) — 9,000원 · [예스24](https://www.yes24.com/product/goods/203153770) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013903913)
- [n8n AI 자동화 가이드](https://wikidocs.net/book/19485) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153782) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904025)
- [피클 초급자 자동화 프로젝트: 블로그 편](https://wikidocs.net/book/22343) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153790) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904033)
- [피클 초급자 자동화 프로젝트: 쇼츠 편](https://wikidocs.net/book/22358) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203153793) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013904050)
- [말로 만드는 안드로이드 앱: 구글 AI 스튜디오 바이브코딩](https://wikidocs.net/book/22421) — 6,000원 · [예스24](https://www.yes24.com/product/goods/203297514) · [교보문고](https://ebook-product.kyobobook.co.kr/dig/epd/ebook/E000013916286)

---

## 목차와 첫 페이지

이 책은 TOC.md(목차)를 통해 순서대로 읽도록 설계되어 있습니다.

[목차 바로가기 →](https://github.com/lsszz2100/Claude-architect-Certification/blob/main/TOC.md)

또는 첫 페이지부터 읽기:
[이 책을 읽는 방법 →](https://github.com/lsszz2100/Claude-architect-Certification/blob/main/pages/00_how_to_read.md)

## 이 책에 대하여

이 책은 Claude Certified Architect – Foundations 자격증 취득을 목표로 하는 모든 분들을 위해 쓰여졌습니다.

AI가 단순한 도구를 넘어 생각하고 행동하는 에이전트로 진화하고 있는 지금, Claude를 활용한 아키텍처 설계 능력은 개발자와 솔루션 아키텍트에게 필수적인 역량이 되었습니다.

이 책은 단순히 시험을 통과하기 위한 암기 자료가 아닙니다. 실제 프로덕션 환경에서 Claude를 활용하는 방법, 멀티에이전트 시스템을 설계하는 원리, MCP를 통해 외부 세계와 연결하는 기술을 처음부터 차근차근 이해할 수 있도록 설계했습니다.

## 시험 핵심 정보

- 자격증명 — Claude Certified Architect – Foundations
- 문제 형식 — 시나리오 기반 객관식 단일 선택 (v1.2, 2026년 12월 시행 기준. 오답 감점 없음)
- 합격 점수 — 720 / 1000 (scaled score)
- 응시료 — 125달러 (파트너 등급별 최대 50% 할인)
- 유효 기간 — 12개월
- 응시 자격 — Claude Partner Network 소속 조직 구성원 (회사 도메인 이메일 필요)
- 문항 수·시간 — 60문항 / 120분 (총 좌석 시간 약 135분)
- 시나리오 수 — 6개 중 4개 랜덤 출제
- 응시 등록 — [Anthropic Partner Academy CCAR-F 페이지](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) (Claude Partner Network 소속·회사 이메일 필요)

## 책의 구성

- Part 1 — 기초 — Claude와 AI 이해 — Chapter 01–03
- Part 2 — Domain 1: Agentic Architecture (27%) — Chapter 04–06
- Part 3 — Domain 2: Tool Design & MCP (18%) — Chapter 07–08
- Part 4 — Domain 3: Claude Code (20%) — Chapter 09–11
- Part 5 — Domain 4: Prompt Engineering (20%) — Chapter 12–14
- Part 6 — Domain 5: Context Management (15%) — Chapter 15–16
- Part 7 — 실전 시나리오 — Chapter 17–22
- Part 8 — 실전 문제 풀이 — Chapter 23–26
- Part 9 — 시험 전략과 마무리 — Chapter 27–31, 마치며
- Part 10 — 2026년 11·12월 업데이트 — 시험 정보·등록 절차·출제 포인트·v1.2 개정 — Chapter 33–39
- 부록 — 용어사전, 치트시트, 추가 학습 리소스, 코드 모음 — A–D

전체 목차는 [TOC.md](https://github.com/lsszz2100/Claude-architect-Certification/blob/main/TOC.md)를 참고하세요.

## 저자 및 연락처

이 책은 Claude API, Agent SDK, Claude Code, MCP의 공식 문서와 시험 가이드를 분석하여, 초급자가 실무 수준까지 성장할 수 있도록 구성되었습니다.

- 이메일 — [leemanrank@gmail.com](mailto:leemanrank@gmail.com)
- 인공지능 정보공유 단톡방 — [카카오톡 오픈채팅 참여하기](https://open.kakao.com/o/s4OEqBai)

이 책은 Claude Certified Architect – Foundations Exam Guide v1.0(2026년 7월 시행)을 기반으로 쓰였고, 2026년 11월 v1.1 개정(등록·신원 확인·지원 절차 변경)을 Chapter 33–38에, 2026년 12월 10일 v1.2 개정(문항 형식, 과제 3.1·3.6·5.1 추가)을 Chapter 39에 반영했습니다. 수치는 응시 전에 [공식 인증 페이지](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)의 최신 시험 가이드로 다시 확인하세요.

---

⭐ 이 가이드가 합격 준비에 도움이 되었다면 저장소에 **[Star](https://github.com/lsszz2100/Claude-architect-Certification)** 를 눌러 주세요. 오류 제보·제안은 [Issues](https://github.com/lsszz2100/Claude-architect-Certification/issues)로 남겨 주시면 확인하겠습니다.
