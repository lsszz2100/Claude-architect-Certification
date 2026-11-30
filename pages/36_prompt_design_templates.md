> **시험은 "좋은 프롬프트"가 아니라 "검증 가능한 프롬프트"를 묻습니다.**

## 시험이 보는 세 가지

1. **출력이 스키마를 지키는가** — 자유 텍스트가 아니라 계약된 형태
2. **실패를 어떻게 감지하고 고치는가** — 검증 → 에러 되먹임 → 재시도
3. **변경을 어떻게 검증하는가** — 평가 세트, 회귀 확인

## 템플릿 1. 구조화 추출

```
<task>
아래 <document>에서 계약 정보를 추출해 JSON으로만 출력하라.
</task>

<schema>
{
  "party_a": "string",
  "party_b": "string",
  "effective_date": "YYYY-MM-DD",
  "amount": {"value": "number", "currency": "string"},
  "auto_renew": "boolean"
}
</schema>

<rules>
- 문서에 없는 값은 null로 둔다. 추측하지 않는다.
- 날짜는 문서 표기를 YYYY-MM-DD로 변환한다.
- 금액은 숫자만, 통화는 ISO 4217 코드로 쓴다.
</rules>

<document>
...
</document>
```

검증 포인트: JSON 파싱 실패율, null 비율, 날짜 형식 오류.

## 템플릿 2. 검증 실패 되먹임

```
이전 출력이 스키마 검증에서 실패했다.

<error>
effective_date: "2026년 3월 1일" is not of type "YYYY-MM-DD"
</error>

오류가 난 필드만 고쳐서 전체 JSON을 다시 출력하라. 다른 필드는 바꾸지 마.
```

핵심은 **오류 메시지를 그대로 보여 주는 것**입니다. "다시 해 줘"보다 재시도 성공률이 높습니다.

## 템플릿 3. 근거 있는 요약

```
<document>를 5개 항목으로 요약하라.
각 항목에는 원문 인용(20자 이내)과 절 번호를 붙인다.
문서에 없는 내용은 쓰지 않는다. 근거를 찾지 못하면 "근거 없음"이라고 쓴다.
```

검증 포인트: 인용이 실제 문서에 존재하는지 자동 대조.

## 템플릿 4. 도구 호출 판단

```
<tools>
- search_orders(query): 주문 검색. 읽기 전용.
- refund_order(order_id, amount): 환불 실행. 되돌릴 수 없음.
</tools>

<policy>
- 환불은 고객이 명시적으로 요청한 경우에만 실행한다.
- 금액이 확인되지 않으면 실행하지 말고 되물어라.
</policy>
```

도구 설명에 "읽기 전용 / 되돌릴 수 없음"을 적는 것이 Domain 4와 연결됩니다.

## 템플릿 5. 평가 세트 만들기

```
다음 10개 사례에 대해 기대 출력과 실제 출력을 비교하는 표를 만들어라.
열: 입력 요약, 기대, 실제, 통과 여부, 실패 이유.
```

프롬프트를 바꿀 때마다 이 표를 다시 돌립니다. 시험에서는 "어떻게 회귀를 막는가"라는 형태로 나옵니다.

## 자주 나오는 함정

| 함정 | 왜 틀렸나 |
| --- | --- |
| JSON을 부탁만 하고 검증하지 않음 | 파싱 실패를 감지할 수 없음 |
| 실패 시 프롬프트 전체를 새로 씀 | 재현·비교가 불가능 |
| 예시를 20개 넣음 | 토큰만 늘고 효과는 포화 |
| "창의적으로"를 구조화 작업에 사용 | 스키마 위반 증가 |
| 도구 설명에 사용 시점을 안 적음 | 모델이 아무 때나 호출 |

## 실습 과제

1. 22장(구조화 데이터 추출 시나리오)의 예제를 템플릿 1로 다시 써 봅니다.
2. 일부러 잘못된 날짜를 넣어 검증 실패를 만들고, 템플릿 2로 복구되는지 확인합니다.
3. 10개 사례로 평가 표를 만들고, 프롬프트를 한 번 바꿔 통과 개수를 비교합니다.

### 참고한 공식 문서

- Anthropic — Prompting best practices: [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- Anthropic — Prompt engineering overview: [platform.claude.com](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- Anthropic — Define success criteria and build evaluations: [platform.claude.com](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)
- Anthropic Partner Academy — CCAR-F 인증 페이지: [skilljar.com](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification)
