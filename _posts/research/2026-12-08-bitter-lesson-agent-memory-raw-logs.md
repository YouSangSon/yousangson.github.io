---
title: "The bitter lesson for agent memory — Arjun Kumar | 에이전트 기억은 미리 요약할까, 질문할 때 찾을까"
displayTitle: "에이전트 기억은 미리 요약할까, 질문할 때 찾을까"
attribution: Arjun Kumar · The bitter lesson for agent memory
description: "원본 이벤트 로그를 에이전트가 SQL과 전문 검색으로 직접 찾게 한 Hatchery의 기억 실험을 읽는다. 저장할 때 압축한 기억이 어떤 질문에 답하지 못하는지 SQLite 예제로 확인하고, 결정과 제약을 저장하는 Akasha 구조에 대입한다."
date: 2026-12-08
categories: [research, ai]
tags: [agent-memory, retrieval, sqlite, full-text-search, evaluation]
related:
  - slug: atommem-learned-memory-operations
    reason: 무엇을 저장할지 미리 고르는 정책을 강화학습으로 익히는, 이 글과 반대 방향의 접근을 비교합니다.
  - slug: akasha-memory-value
    reason: 결정과 제약만 저장해 다음 세션에 전달하는 설계와 그 입력 토큰 평가를 자세히 봅니다.
  - slug: immutable-versions-through-rag-pipeline
    reason: 원본을 보존하고 검색 색인을 다시 만들 수 있는 파생물로 다루는 책임 분리를 이어 읽습니다.
---

에이전트에 기억 기능을 붙이면 먼저 "무엇을 저장할까"를 정하게 된다. 대화에서 사실을 뽑든 세션을 요약하든, 저장하는 순간에 나중에 받을 질문을 추측하는 셈이다. 그 추측이 빗나가면 필요한 정보는 저장소 어디에도 남지 않는다.

Arjun Kumar가 2026년 12월 2일 Hatchery 블로그에 공개한 [_The bitter lesson for agent memory_][original]는 이 추측 단계를 아예 빼 본 실험이다. 원본 이벤트 로그를 지우지 않고 쌓은 뒤 에이전트가 SQL과 전문 검색으로 직접 찾게 했다. 저자는 이 방식이 다섯 개 기억 벤치마크에서 전용 기억 시스템과 같거나 높은 점수를 더 적은 비용으로 얻었다고 보고한다.

원문은 동료 심사를 거친 논문이 아니라 에이전트 도구를 만드는 쪽이 공개한 실험 보고다. 실험 코드와 실행 기록은 공개되어 있다. 아래에서는 결과를 어디까지 믿을 수 있는지 살피고, 저장할 때 압축하는 설계가 무엇을 잃는지 작은 SQLite 예제로 확인한다. 마지막으로 결정·제약·요약을 저장하는 내 기억 도구 Akasha에 대입해 본다.

## 저장하는 순간 미래의 질문을 추측한다

제목의 'bitter lesson'은 강화학습 연구자 Richard Sutton이 2019년에 쓴 [짧은 에세이][sutton]에서 왔다. 사람이 도메인 지식으로 공들여 설계한 방법은 결국 계산을 많이 쓸수록 좋아지는 일반적인 방법, 곧 검색과 학습에 밀린다는 관찰이다. 원문은 이 관찰이 에이전트 기억에도 들어맞는지 묻는다.

저자는 기억 시스템이 하는 일을 세 단계로 나눈다. **인코딩**은 경험에서 정보를 뽑아 저장하는 단계, **통합**은 저장된 기억을 나중에 찾기 좋게 다시 정리하는 단계, **인출**은 지금 질문에 필요한 정보를 꺼내는 단계다. 각 단계는 정해진 규칙대로만 돌 수도 있고(open-loop), 에이전트가 결과를 보고 다음 행동을 바꿀 수도 있다(closed-loop). 검색 결과가 부족할 때 검색어를 바꿔 다시 찾는 것이 closed-loop 인출이다.

원문이 정리한 기존 시스템을 정보를 줄이는 시점에 따라 다시 묶으면 다음과 같다.

| 방식 | 저장하는 것 | 정보를 줄이는 시점 | 꺼내는 방식 |
| --- | --- | --- | --- |
| Mem0 | 대화에서 뽑은 짧은 사실의 벡터 | 매 턴 저장할 때 | 질문과 가까운 상위 k개를 자동으로 넣는다 |
| Compaction | 오래된 대화의 요약 | 문맥 창이 찰 때 | 요약을 대화 앞에 붙인다 |
| Codex | 세션 요약과 원본 대화록 링크 | 세션이 쉬는 동안 | 요약을 넣고 필요하면 원본을 읽는다 |
| Letta, Claude | 에이전트가 직접 고치는 파일·위키 | 작업 중, 그리고 쉬는 동안 | 고정 파일과 에이전트의 검색 |
| 원본 로그(이 실험) | 바꾸지 않는 이벤트 로그 | 질문을 받은 뒤 | 에이전트가 SQL과 전문 검색을 실행한다 |

*원문의 [기억 시스템 비교표][original-survey]를 정보를 줄이는 시점 기준으로 다시 정리했다. 분류는 저자의 것이다.*

앞의 네 방식은 질문을 받기 전에 정보를 줄인다. 원본 로그 방식만 질문을 받은 뒤에 필요한 부분을 고른다. 원문의 실험은 이 차이가 실제 점수와 비용에서 얼마나 큰지를 재려는 것이다.

## 원본 로그에 검색 도구만 주었다

실험한 시스템에는 인코딩도 통합도 없다. 대화와 도구 호출을 순서대로 SQLite에 쌓고 에이전트에게 읽기 전용 도구만 준다. 여러 세션에 걸친 기억을 묻는 벤치마크에서는 다음 네 도구를 썼다.

| 도구 | 하는 일 |
| --- | --- |
| `sessions_list` | 과거 세션의 목록, 날짜, 턴 수를 조회한다 |
| `sessions_search` | 모든 세션을 FTS5로 검색해 관련도 순 발췌를 돌려준다 |
| `sessions_read` | 한 세션의 특정 구간을 원문 그대로 읽는다 |
| `sessions_query` | 세션과 턴 색인에 읽기 전용 SQL을 실행한다 |

FTS5는 SQLite에 내장된 전문 검색 기능이다. 문서를 토큰으로 잘게 나누어 색인하고, 검색어와 관련도가 높은 순서로 결과를 돌려준다. 문서를 어떻게 나눌지는 토크나이저 설정이 정하는데, 이 설정은 뒤의 한국어 예제에서 다시 중요해진다. 한 세션 안의 기억을 묻는 벤치마크에서는 같은 역할을 `describe`, `search`, `query` 세 도구가 맡았다.

비교군으로는 Anthropic의 방식을 본뜬 **dreaming** 구성을 따로 두었다. 작업이 끝날 때마다 별도 에이전트가 로그와 과제 피드백을 읽고 위키를 고쳐 쓴다. 다음 작업의 에이전트는 로그와 함께 이 위키를 읽는다.

벤치마크는 두 종류의 능력을 묻는다. **회상**은 과거 내용을 그대로 꺼내는 능력이고, **적용**은 과거에서 배운 규칙을 새 상황에 쓰는 능력이다.

| 벤치마크 | 과거 기록 | 규모 | 묻는 것 |
| --- | --- | --- | --- |
| DolphinBench | 사용자와의 대화 | 과제 600개, 약 50만 토큰 | 사실 회상과 선호 적용 |
| LongMemEval V1 | 여러 세션의 대화 | S 약 11.5만, M 약 150만 토큰, 각 500문항 | 특정 사건 회상 |
| LongMemEval V2 | 웹·업무 도구 작업 기록 | 451문항, 화면 캡처 포함 | 지식과 절차 회상 |
| BEAM | 긴 대화 스레드 | 10만~1,000만 토큰 | 긴 기간에 걸친 회상 |
| Continual Learning Bench | 상태가 바뀌는 SQL 작업 기록 | 에피소드 40개 | 이전 세션의 지식을 새 과제에 적용 |

모델은 OpenAI의 GPT-6 Luna, GPT-6.1 Terra, GPT-6.1 Sol을 썼고, 원문의 결과에서는 이 순서로 점수가 높아진다. Continual Learning Bench에는 Anthropic의 Haiku 5.5, Sonnet 5.5, Opus 5.5도 넣었다.

## 결과: 비용과 점수, 모델, 위키

### 전용 기억 시스템과 비교한 결과

DolphinBench는 Mem0 조직이 공개한 벤치마크다. 원문은 리더보드의 기준 모델인 GPT-5.6 Luna로 비교했다. 아래는 600개 과제의 통과율과 전체 실행 비용이다.

| 구성 | 통과율 | 실행 비용 | 수치의 출처 |
| --- | ---: | ---: | --- |
| 원본 로그 검색(Tardigrade 에이전트) | 85.7% | \$4.73 | 원문 저자 보고 |
| Graphon V1 | 84.0% (504/600) | \$11.84 | Graphon 자체 측정, 리더보드 제출 PR 미병합 |
| Hermes 에이전트 + Mem0 | 70.7% (424/600) | \$96.21 | DolphinBench 저장소 결과 |
| Hermes 에이전트 + 기본 기억 | 65.7% (394/600) | \$61.48 | DolphinBench 저장소 결과 |

*원문과 DolphinBench 저장소의 결과 파일에서 값을 모았다. 기본 기억 행은 원문 본문에 없지만 비교 기준으로 추가했다. PR 상태는 2026년 12월 7일에 확인했다.*

원본 로그 검색은 Mem0보다 15포인트 높고 비용은 약 20분의 1이다. Mem0 행의 비용을 나눠 보면 에이전트 모델에 \$61.54, 기억 추출 처리에 \$34.68가 들었다. 기억을 만드는 데만 원본 로그 방식 전체 실행의 7배가 넘는 비용을 쓴 셈이다.

다만 이 표는 기억 방식만 바꾼 통제 실험이 아니다. 비교 대상들은 Hermes 에이전트 위에서 돌았고, 원본 로그 행은 Tardigrade의 자체 에이전트에서 돌았다. 기억 기능을 따로 붙이지 않은 Hermes 기본 구성도 비용이 \$61.48였으므로, 비용 차이의 상당 부분은 에이전트 구현 차이에서 왔을 수 있다. 원문은 이 효과를 분리하지 않는다.

다른 벤치마크에서도 결과의 방향은 같다. 원문은 LongMemEval V1에서 S 94.6%, M 92.2%를 얻었고 BEAM은 네 가지 길이 모두에서 가장 높았다고 보고한다. LongMemEval V2에서는 79.8%로 AgentRunbook-C(81.2%)에 이어 2위였다. 1위인 AgentRunbook-C도 원본 대화록 파일을 `grep`으로 검색하는 방식이다. [원문 결과][original-results]

### 모델이 강할수록, 기록이 길수록 이득이 커졌다

같은 구성에서 모델만 바꾸면 DolphinBench 통과율은 GPT-6 Luna 87.2%(\$2.47), GPT-6.1 Terra 90.5%(\$20.32), GPT-6.1 Sol 93.8%(\$36.38)로 올랐다. 저자는 50만 토큰 전체를 문맥에 넣는 방식보다 모든 모델에서 점수가 높았고 비용은 약 8~10분의 1이었다고 보고한다.

기록이 길수록 강한 모델로 바꿨을 때의 개선 폭도 커졌다.

| 벤치마크 | 기록 길이 | GPT-6 Luna → GPT-6.1 Sol |
| --- | --- | ---: |
| BEAM | 10만 토큰 | +6.4포인트 |
| BEAM | 100만 토큰 | +9.9포인트 |
| BEAM | 1,000만 토큰 | +13.8포인트(53.2% → 67.0%) |
| LongMemEval V1 | S, 약 11.5만 토큰 | +8.8포인트 |
| LongMemEval V1 | M, 약 150만 토큰 | +10.8포인트 |

*원문 수치. 이 비교의 반복 실행 횟수와 오차 범위는 원문 본문에 없다.*

찾아야 할 범위가 넓을수록 어떤 검색어와 SQL을 쓰는지가 결과를 더 크게 바꾼다. 저자는 강한 모델이 SQL을 더 잘 쓰기 때문이라고 설명하지만, 검색 질의의 품질을 따로 측정한 결과는 제시하지 않았다.

### 위키 정리는 약한 모델에만 도움이 됐다

Continual Learning Bench의 `database_exploration` 세트는 SQL 작업 에피소드 40개로 이루어지고, 중간에 데이터베이스 스키마가 바뀐다. 이 세트에서는 원본 로그만 줘도 기억이 없는 기준선보다 평균 보상이 두 배 가까이 됐다. 보상은 벤치마크가 에피소드마다 매기는 과제 수행 점수다. Opus 5.5는 0.422에서 0.768로, GPT-6.1 Terra는 0.282에서 0.727로 올랐다.

여기에 dreaming 위키를 더했을 때 추가로 얻은 보상은 모델마다 달랐다.

| 모델 | 위키를 더한 효과 |
| --- | ---: |
| Sonnet 5.5 | +0.227 |
| Haiku 5.5 | +0.134 |
| GPT-6 Luna | +0.118 |
| GPT-6.1 Sol | +0.039(반복 실행 편차 안) |
| GPT-6.1 Terra | −0.004 |
| Opus 5.5 | −0.011 |

*5회 실행 평균이며 Sonnet 5.5의 원본 로그 조건만 3회다. 원문 수치.*

저자는 위키가 약한 모델에게 보조 바퀴 역할을 하고, 강한 모델은 원본 로그에서 필요한 것을 스스로 더 잘 재구성한다고 해석한다. 다만 앞 절에서 가장 강했던 GPT-6.1 Sol은 이 세트에서 작은 이득(+0.039)을 봤다. "가장 강한 모델에서는 효과가 사라진다"보다 "상위 모델에서는 효과가 반복 실행 편차와 구별되지 않는다"로 읽는 편이 정확하다. 이 결론은 한 벤치마크의 한 세트에서 나왔다는 점도 기억해야 한다. [위키 비교 결과][original-dreaming]

## 압축을 질문 시점까지 미루면 무엇이 달라지나

원문이 드는 사례는 재고 데이터베이스에서 전자제품 가격의 평균 편차를 구하는 과제다. 스키마가 바뀐 뒤 가격 열은 `prc`, `prc_usd`, `prc_v2` 세 개가 됐다. 로그와 위키를 함께 쓴 Sonnet 5.5는 데이터베이스 쿼리를 네 번 실행하고도 틀렸다. 위키 노트에 이 질문에서 봐야 할 열이 적혀 있지 않았기 때문이다. 원본 로그만 쓴 Opus 5.5는 로그에서 "electronics price"를 검색해 67~68번 이벤트에서 `items_g2` 테이블과 `prc_v2` 열을 찾았다. 그 뒤 마이그레이션 이후 구간의 로그를 읽고 데이터베이스 쿼리 한 번으로 답을 냈다. [원문 사례][original-defer]

위키를 쓰던 시점에는 이 질문이 오지 않았다. 위키를 쓴 에이전트가 열 이름의 변화를 중요하지 않다고 판단했다면 그 판단을 되돌릴 방법이 없다. 원본 로그는 그 판단을 질문이 온 뒤로 미루기 때문에 이런 손실이 생기지 않는다.

같은 원리를 직접 확인하려고 작은 예제를 만들었다. 아래 로그는 **설명용 가상 데이터**이며 원문 벤치마크를 재현한 것이 아니다. 저장할 때의 압축은 "결정과 제약만 기억으로 남긴다"는 단순한 규칙으로 흉내 냈다. 원본 로그는 SQLite FTS5 테이블에 넣었다. 한국어 부분 문자열을 찾으려고 텍스트를 세 글자씩 잘라 색인하는 `trigram` 토크나이저를 썼다.

```python
import sqlite3

# 설명용 가상 로그다. 실제 세션이나 원문 벤치마크 데이터가 아니다.
EVENTS = [
    (1, "user", "주간 리포트용 상품 가격 통계를 뽑아 줘"),
    (2, "tool", "schema items(id, category, prc): prc는 센트 단위 정수"),
    (3, "decision", "가격은 센트 단위 정수로 계산하고 출력할 때만 100으로 나눈다"),
    (4, "tool", "migration 0007: 전자제품 행을 items_g2로 옮기고 가격은 prc_v2에 둔다"),
    (5, "tool", "SELECT count(*) FROM items_g2 -> 1204"),
    (6, "constraint", "리포트 숫자는 소수점 둘째 자리까지 표시한다"),
]

db = sqlite3.connect(":memory:")
db.execute("CREATE VIRTUAL TABLE log USING fts5(kind UNINDEXED, body, tokenize='trigram')")
db.executemany("INSERT INTO log(rowid, kind, body) VALUES (?, ?, ?)", EVENTS)

# 저장 시점 압축: 결정과 제약만 기억으로 남긴다.
memory = [body for _, kind, body in EVENTS if kind in ("decision", "constraint")]


def search(term):
    sql = "SELECT rowid FROM log WHERE log MATCH ? ORDER BY rank"
    return [row[0] for row in db.execute(sql, (f'"{term}"',))]


def read(start, end):
    sql = "SELECT rowid, kind, body FROM log WHERE rowid BETWEEN ? AND ?"
    return db.execute(sql, (start, end)).fetchall()


for term in ["센트 단위", "전자제품", "가격"]:
    hits = [m for m in memory if term in m]
    print(f"{term!r:12} 기억 {len(hits)}건 | 원본 검색 {search(term) or '없음'}")

for seq, kind, body in read(3, 5):
    print(seq, kind, body)
```

Python 3.14.5와 SQLite 3.43.2에서 실행한 출력이다. 앞의 세 줄은 검색어별 결과이고, 뒤의 세 줄은 4번 이벤트 앞뒤를 이어 읽은 결과다.

```text
'센트 단위'      기억 1건 | 원본 검색 [3, 2]
'전자제품'       기억 0건 | 원본 검색 [4]
'가격'         기억 1건 | 원본 검색 없음
3 decision 가격은 센트 단위 정수로 계산하고 출력할 때만 100으로 나눈다
4 tool migration 0007: 전자제품 행을 items_g2로 옮기고 가격은 prc_v2에 둔다
5 tool SELECT count(*) FROM items_g2 -> 1204
```

세 검색어가 서로 다른 경우를 보여 준다.

`센트 단위`는 미리 저장한 결정에도, 원본 로그에도 있다. 결정을 저장할 때 예상할 수 있었던 질문이므로 기억 저장소만으로 답할 수 있고 로그를 뒤질 필요가 없다.

`전자제품`은 기억 저장소에 없다. 결정과 제약만 남기는 규칙은 4번 이벤트의 마이그레이션 기록이 나중에 중요해질 줄 몰랐다. 원본 로그는 4번 이벤트를 찾고, `read(3, 5)`로 앞뒤 기록을 이어 읽어 `items_g2`와 `prc_v2`를 확인한다. 대신 검색과 읽기, 두 단계를 거쳐야 한다.

`가격`은 반대로 원본 검색이 놓친다. `trigram` 토크나이저는 세 글자보다 짧은 검색어로는 아무것도 찾지 못한다. 띄어쓰기로 토큰을 나누는 기본 토크나이저 `unicode61`로 바꾸면 이번에는 "가격은"이 하나의 토큰이 되어, `가격`으로는 찾지 못하고 접두어 검색 `가격*`을 써야 찾는다. 원본을 보존해도 검색 도구가 찾지 못하면 없는 것과 같다. 원문은 한국어 로그를 다루지 않으므로, 한국어 기록에 같은 구성을 쓸 때는 토크나이저부터 확인해야 한다.

미리 정리하는 편이 나은 경우도 있다. 원문이 인용한 Letta의 [sleep-time compute 논문][sleeptime]은 질문을 받기 전에 문맥을 미리 계산해 두는 방법을 실험했다. 같은 문맥에 관련된 질문이 여러 개 올 때 미리 계산한 결과를 함께 쓰면 질문당 평균 비용이 2.5배 줄었고, 질문을 문맥에서 예측하기 쉬울수록 효과가 컸다. 예제의 `센트 단위`처럼 예측할 수 있고 반복되는 질문은 미리 저장하는 편이 싸다. `전자제품`처럼 예측하지 못한 질문은 원본을 찾아야 답할 수 있다.

## 기억 저장소를 검색 비용을 줄이는 계층으로 쓴다

그렇다면 기억 저장소는 필요 없을까. 저자는 그렇지 않다고 본다. 질문마다 로그를 여러 번 검색하면 응답이 늦어지고, 사용자가 기다리는 서비스에서는 그 지연이 문제가 된다. 저자의 제안은 기억 저장소의 역할을 바꾸는 것이다. 원본 로그를 유일한 진실의 원천으로 두고, 기억 저장소는 그 로그를 덜 검색하게 만드는 장치로 쓴다. [원문 제안][original-epistemic]

첫째는 **캐시**다. 자주 쓰는 정보를 미리 꺼내 문맥에 둔다. 저자의 예에서 개인 비서는 사용자가 사는 곳을 여러 작업에 쓴다. 회의를 잡으며 시간대를 정할 때마다 로그를 뒤지는 대신 거주지를 캐시해 두면 검색이 필요 없다. 이때 캐시에는 그 사실을 끌어낸 이벤트를 함께 기록한다. 사용자가 이사했다는 새 이벤트가 생기면 캐시를 무효화하고 새 이벤트에 연결한다.

둘째는 **색인**이다. 저자는 정보 탐색 연구의 information scent라는 개념을 빌린다. 찾는 사람이 다음에 어디를 볼지 정하게 해 주는 단서를 말한다. 검색 발췌, 테이블 이름, 작업 단위의 요약이 그런 단서다. 단서가 강하면 적은 단계로 원본에 닿고, 약하면 헤매다 일찍 포기한다. Codex가 전체 요약에서 세션 요약으로, 다시 원본 대화록으로 링크를 이어 둔 구조가 한 예다.

저자는 이 둘을 CPU의 메모리 계층처럼 쌓자고 제안한다.

| 계층 | 담는 것 | 원본까지 거치는 단계 | 크기를 정하는 기준 |
| --- | --- | --- | --- |
| L0 캐시 | 자주 쓰는 사실과 그 출처 이벤트 | 없음, 늘 문맥에 있다 | 사용 빈도 |
| L1 색인 | 원본 구간을 가리키는 요약과 포인터 | 한 단계 | 찾는 단계를 얼마나 줄이는가 |
| L2 이벤트 로그 | 바꾸지 않는 원본 전체 | 검색 필요 | 제한 없음 |

L0와 L1은 L2에서 만든 파생물이다. 요약이 틀렸거나 오래됐으면 원본에서 다시 만들면 된다. 반대로 원본 없이 요약만 있으면 요약의 실수가 그대로 영구적인 기억이 된다. 저자는 이 구조의 구현과 성능 검증을 다음 글로 미뤘으므로, 지금은 실험으로 검증된 설계가 아니라 제안이다.

## Akasha에 대입하면 L2가 없다

내가 만드는 [Akasha](/posts/akasha-memory-value/)는 코딩 에이전트의 결정·제약·요약을 세션 밖에 저장하고, 다음 세션에 필요한 부분을 context pack으로 묶어 주는 도구다. 기억의 단위는 처음부터 전체 대화가 아니라 다시 사용할 수 있는 기록으로 잡았다. PostgreSQL이 이 기록의 원본을 갖고, Qdrant의 벡터 색인은 PostgreSQL에 남은 내용으로 다시 만들 수 있는 파생물이다.

원문의 분류로 옮기면 Akasha는 저장할 때 압축하는 시스템이다. 다음 세션에 넣는 context pack은 L0, 벡터·어휘 검색 색인은 L1에 가깝다. 그런데 L1이 가리키는 원본은 이미 골라 쓴 기록이고, 대화 원문은 저장 범위 밖에 있다. 앞 예제의 4번 이벤트처럼 누구도 기억으로 남기지 않은 도구 출력은 Akasha 안에서 다시 찾을 경로가 없다.

이 결과를 Akasha에 적용한다면 세션 이벤트를 덧붙이기만 하는 로그로 함께 보관하고, 각 기억이 출처 이벤트를 가리키게 하는 방향이 된다. 바로 옮기기 어려운 이유도 있다. 원본 로그에는 도구 출력과 붙여 넣은 설정이 그대로 들어오므로 비밀값과 개인정보가 섞이기 쉽고, 저장하기 전에 걸러야 할 양도 늘어난다. 보관 기간과 삭제 요청도 요약된 결정보다 원본 로그에서 처리하기 어렵다. 판단하려면 Akasha의 기존 평가처럼 같은 과제를 두고 현재 context pack, 원본 로그 검색, 둘을 합친 구성의 정답률과 입력 토큰, 지연시간을 함께 비교해야 한다. 이 비교는 아직 하지 않았다.

## 결과를 옮기기 전에 확인할 조건

**지연시간이 빠져 있다.** 원본 로그 검색은 질문마다 검색과 읽기를 여러 번 반복한다. DolphinBench 저장소는 구성별 과제 지연시간 중앙값도 공개하지만(Hermes + Mem0 37.7초), 원문은 원본 로그 방식의 지연시간을 보고하지 않는다. 저자도 사용자가 기다리는 서비스에서는 매번 검색하는 방식이 비실용적일 수 있다고 인정한다.

**프롬프트를 평가 데이터 계열로 조정했다.** BEAM은 질문만으로 채점 기준을 알기 어려워 BEAM-100K의 20문항으로 프롬프트를 조정했다. 저자는 다른 시스템도 이렇게 한다고 설명하지만, 조정에 쓴 문항과 평가 문항이 같은 데이터 계열이라는 점은 남는다.

**보고 주체가 도구 제작자다.** 원문은 Tardigrade를 만드는 쪽의 실험이다. 실행 기록은 MIT 라이선스로 공개되어 검증할 수 있지만, 2026년 12월 7일 기준 실험 코드 저장소에는 라이선스 파일이 없다. 코드를 가져다 쓰려면 이용 조건부터 확인해야 한다.

## 추출 단계를 넣기 전에 물어볼 것

기억 기능에 추출이나 요약 단계를 넣으려 한다면, 먼저 그 결과가 틀렸을 때 원본에서 다시 만들 수 있는지 확인하자. 다시 만들 수 있다면 추출은 성능을 위한 캐시이고, 틀려도 고칠 수 있다. 다시 만들 수 없다면 추출 규칙이 곧 에이전트가 볼 수 있는 과거의 범위가 된다.

그다음에 질문을 얼마나 예측할 수 있는지 본다. 응답 언어 설정처럼 자주, 같은 형태로 묻는 정보는 L0에 올린다. 스키마 변경 이후의 열 이름처럼 언제 필요해질지 모르는 정보는 원본 로그 검색에 맡긴다.

## 원문과 참고 자료

- Arjun Kumar. [_The bitter lesson for agent memory_][original]. Hatchery 블로그, 2026년 12월 2일.
- [실험 코드][bench-code](`clavia-labs/agent-memory-benchmarks`, 커밋 `69d7a69`)와 [실행 기록][bench-data](HuggingFace, MIT).
- [DolphinBench][dolphin]의 [Hermes + Mem0 결과][dolphin-mem0], [Hermes 기본 기억 결과][dolphin-builtin], [Graphon V1 제출 PR][graphon-pr].
- Kevin Lin 외. [_Sleep-time Compute: Beyond Inference Scaling at Test-time_][sleeptime]. arXiv:2504.13171v1, 2025년 4월.
- Richard Sutton. [_The Bitter Lesson_][sutton]. 2019년.
- SQLite 예제는 이 글을 위해 직접 작성하고 실행했다. 원문 벤치마크의 수치는 재현하지 않았다.

[original]: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
[original-survey]: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#summary
[original-results]: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#agentic-search-beats-specialised-systems
[original-dreaming]: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#dreaming-adds-no-gain-over-logs-on-strong-models
[original-defer]: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#deferring-compression-until-query-time
[original-epistemic]: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory#maximising-the-epistemic-value-of-search
[bench-code]: https://github.com/clavia-labs/agent-memory-benchmarks/tree/69d7a69018ba955dbdb06103ea4edf31445393f8
[bench-data]: https://huggingface.co/datasets/clavia-labs/agent-memory-benchmarks
[dolphin]: https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2
[dolphin-mem0]: https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results/hermes/gpt-5.6-luna/mem0
[dolphin-builtin]: https://github.com/mem0ai/dolphinbench/tree/81cb6f8405b40a9e76089cef650806a80af06ea2/results/hermes/gpt-5.6-luna/builtin
[graphon-pr]: https://github.com/mem0ai/dolphinbench/pull/12
[sleeptime]: https://arxiv.org/abs/2504.13171v1
[sutton]: http://www.incompleteideas.net/IncIdeas/BitterLesson.html
