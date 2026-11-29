## 00-1. 이 책을 읽는 방법

> 📅 최종 업데이트: 2026년 04월 05일


[목차](../TOC.md) | [AI 업무 자동화 비서란? →](00_popular_topic.md)

---

## 이 책의 구성 원칙

이 책은 "배우면서 만든다(Learn by Building)" 는 철학으로 설계되었습니다.

단순히 개념을 설명하는 것에서 그치지 않고, AI 업무 자동화 비서라는 하나의 일관된 프로젝트를 통해 각 개념을 실제로 적용하는 경험을 제공합니다.

시험 자체의 사실 정보는 Anthropic Academy의 인증 시험 페이지에서 확인합니다. 시험 시간, 문항 수, 응시 언어, 유효 기간, 전달 방식이 모두 여기에 명시되어 있습니다.

![Claude Certified Architect – Foundations 시험 안내 페이지](../assets/ss-01-cert-landing.png)

*2026년 11월 기준입니다. Foundations 등급은 60문항 120분, 응시료 125달러, 유효 기간 12개월이며 영어와 일본어로 제공됩니다.*

---

## 독자 수준별 권장 경로

### 🟢 완전 초보자 (AI/프로그래밍 처음)
```
Part 1 (기초) → Part 2 일부 → Part 7 시나리오 → Part 8 문제 → Part 9 전략
```
- Part 1을 충분히 읽고 API 호출을 직접 해보세요
- 개념을 100% 이해하려 하지 말고, 흐름을 파악하는 데 집중하세요

### 🟡 개발 경험 있는 입문자
```
Part 1 빠르게 → Part 2~6 전체 → Part 7 → Part 8 → Part 9
```
- API 섹션은 빠르게 넘기고 에이전트 설계에 집중하세요

### 🔴 경력 개발자 / 빠른 합격 목표
```
Part 9 전략 먼저 → Part 2~6 도메인 순서대로 → Part 8 문제 풀이 → 부록 치트시트
```

---

## 아이콘 가이드

| 아이콘 | 의미 |
|--------|------|
| 💡 | 핵심 개념 설명 |
| ⚠️ | 자주 틀리는 함정 |
| 🎯 | 시험 출제 포인트 |
| 💻 | 실습 코드 |
| 📝 | 요약 정리 |
| 🔗 | 참고 링크 |

---

## 실습 환경 준비

이 책의 예제 코드를 실행하려면:

1. Python 03.10+ 설치
2. Anthropic SDK 설치:
   ```bash
   pip install anthropic
   ```
3. API 키 발급: [https://console.anthropic.com](https://console.anthropic.com)
4. 환경 변수 설정:
   ```bash
   export ANTHROPIC_API_KEY="your-api-key-here"
   ```

---

## 시험 응시 안내

Claude Certified Architect – Foundations 시험에 관한 기본 정보입니다.

| 항목 | 내용 |
|------|------|
| 자격증명 | Claude Certified Architect – Foundations |
| 문제 형식 | 4지선다 객관식 (오답 감점 없음) |
| 합격 점수 | 720 / 1000 (scaled score) |
| 시나리오 수 | 6개 중 4개 랜덤 출제 |
| 응시 등록 | [응시 신청 페이지](https://anthropic.skilljar.com/claude-certified-architect-foundations-access-request) |

---

## 학습 자료 출처

이 책은 다음 공식 자료를 기반으로 작성되었습니다:

- Claude Certified Architect – Foundations Exam Guide (v0.1, 2025.02.10)
- Anthropic 공식 문서: https://docs.anthropic.com
- Claude Cookbook: https://github.com/anthropics/anthropic-cookbook
- MCP 공식 문서: https://modelcontextprotocol.io
- Claude Certifications: https://claudecertifications.com

---

> 📌 중요: 이 책의 모든 코드와 개념은 2026년 04월 05일 기준으로 검증되었습니다. Claude API는 지속적으로 업데이트되므로, 최신 변경사항은 공식 문서를 함께 참고하세요.

---

## 저자 연락처 및 커뮤니티

이 책에 관한 문의, 오류 제보, 학습 관련 질문은 아래로 연락 주세요.

| 채널 | 링크 |
|------|------|
| 📧 이메일 | [leemanrank@gmail.com](mailto:leemanrank@gmail.com) |
| 💬 인공지능 정보공유 단톡방 | [카카오톡 오픈채팅 참여하기](https://open.kakao.com/o/s4OEqBai) |

> AI 관련 최신 정보, 시험 후기, 학습 자료를 함께 공유하는 공간입니다. 많은 참여 바랍니다!
