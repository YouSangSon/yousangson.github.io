---
title: "죽는 worker가 같은 작업을 끝없이 다시 잡을 때: 시도 횟수는 시작할 때 센다"
description: "실패를 기록할 때만 시도 횟수를 세면, 처리기를 죽이는 작업은 재시도 한도에 닿지 않는다. 빌려 올 때 세면 함께 빌린 작업까지 예산을 잃는다. SQLite로 세 방식을 같은 일정에서 돌려 비교하고, 처리를 시작하는 지점에서 세는 방식의 비용과 한계를 정리한다."
categories: [architecture, distributed systems]
tags: [retry, sqlite, failure recovery, visibility timeout]
date: 2026-12-14
related:
  - slug: kafka-poison-partition-and-commit-frontier
    reason: 재시도로 고칠 수 없는 메시지가 정상 작업까지 막는 다른 구조를 Kafka 소비자에서 봅니다.
  - slug: timeout-unknown-outcome-and-idempotency
    reason: 결과를 모른 채 끝난 작업을 다시 실행해도 안전하려면 무엇이 필요한지 다룹니다.
---

실패한 작업을 다섯 번까지 다시 시도하고, 그래도 안 되면 포기하는 백그라운드 worker는 흔하다. 이 한도는 작업이 실패를 기록할 수 있을 때만 작동한다. 작업이 처리기 프로세스를 죽이면 실패 기록이 남지 않는다. 실패 기록에서만 횟수를 세는 worker는 그 작업을 영원히 다시 잡는다.

개인 프로젝트의 백그라운드 sweeper에서 이 결함을 찾았다. 운영 장애로 드러난 것은 아니고, 다른 저장소와 구조를 비교하며 코드를 읽다가 발견했다. 첫 수정은 더 큰 피해를 만든다는 것이 독립 리뷰에서 재현돼 반려됐다. 아래 예제는 같은 구조를 Python 3.14와 SQLite 3.43으로 새로 작성한 것이다. 한 번에 빌리는 개수, 숨기는 시간, 시도 한도는 실제 설정과 같게 두었고 코드는 옮기지 않았다.

## 무엇을 관측했나

sweeper는 데이터베이스 표를 작업 대기열처럼 쓴다. 표의 행 하나가 작업 하나이고, 행마다 시도 횟수, 다음 시도 시각, 상태가 있다. sweeper가 주기마다 한 번 도는 것을 tick이라고 부르겠다. tick 하나는 다음 순서로 일한다.

1. 다음 시도 시각이 지난 행을 최대 100개 빌린다(claim). 빌린 행의 다음 시도 시각을 5분 뒤로 미뤄, 그동안 다른 worker가 같은 행을 가져가지 못하게 한다.
2. 빌린 행을 하나씩 처리한다.
3. 성공하면 완료로 바꾼다. 실패하면 시도 횟수를 1 올린다. 한도인 5에 닿았으면 실패로 두고, 아니면 잠시 뒤 다시 시도하게 한다.

1단계의 방식을 visibility timeout이라고 부른다. 빌린 작업을 정해진 시간 동안 다른 소비자에게 보이지 않게 숨기는 방법이다. worker가 처리 도중 죽어도 시간이 지나면 행이 다시 보이므로 작업을 잃지 않는다.

문제는 3단계에 있었다. 시도 횟수는 실패를 기록하는 함수만 올렸다. 처리 도중 프로세스가 죽으면 그 함수가 불리지 않으니 횟수도 그대로다. 5분 뒤 같은 행이 다시 보이고, 다음 tick이 또 빌린다. 코드 주석에도 이 동작이 알려진 한계로 적혀 있었다.

## 원인을 가르는 단서

처음에는 한도 계산이 틀렸다고 생각했다. 코드를 읽어 보니 "5회에 닿으면 실패" 계산은 맞았다. 틀린 것은 횟수가 오르는 시점이었다.

visibility timeout은 죽은 작업을 되살려 주지만, 몇 번 되살렸는지는 기억하지 않는다. 그 기억은 시도 횟수가 맡아야 하는데, 시도 횟수는 결과가 나와야 올랐다. 처리기를 죽이는 작업은 결과를 남기지 않는다. 메시지 대기열에서는 이런 작업을 poison message라고 부른다. 결과에서만 횟수를 세면 poison message는 한도에 영원히 닿지 않는다.

그러니 횟수는 결과보다 앞에서 세야 한다. 후보는 두 곳이다. 행을 빌릴 때와, 그 행의 처리를 시작할 때다.

## 이 순서에서 문제가 생긴다

세 방식을 같은 일정에서 비교하려고 작은 sweeper를 만들었다. 행을 빌리는 쿼리는 다음과 같다. 방식이 `claim`이면 빌리면서 횟수도 올린다.

```python
WINDOW = 300   # 빌린 행을 숨기는 시간(초)
MAX = 5        # 시도 한도
BATCH = 100    # 한 번에 빌리는 최대 행 수

def claim(db, now, strategy):
    count = ", attempts = attempts + 1" if strategy == "claim" else ""
    rows = db.execute(f"""
        update jobs set next_at = ? {count}
        where id in (select id from jobs
                     where status = 'pending' and next_at <= ?
                     order by next_at, id limit ?)
        returning id""", (now + WINDOW, now, BATCH)).fetchall()
    return sorted(r[0] for r in rows)
```

SQLite는 `RETURNING`이 돌려주는 행의 순서를 보장하지 않아서 결과를 다시 정렬했다. 여러 worker가 동시에 빌리는 PostgreSQL이라면 안쪽 `select`에 `for update skip locked`를 붙여, 다른 worker가 잠근 행을 건너뛰게 한다.

다음은 빌린 행을 처리하는 부분이다. `start` 방식은 각 행을 처리하기 직전에 그 행의 횟수를 1 올리고, `result` 방식은 기록할 수 있는 오류가 났을 때만 올린다. 처리기를 죽이는 상황은 `WorkerCrash` 예외로 흉내 냈다. 이 예외는 행별 오류 처리를 지나쳐 tick 전체를 끝낸다. 바깥 루프는 예외를 삼키고 다음 tick을 새 프로세스처럼 시작한다.

```python
for job in claimed:
    if strategy == "start":
        attempts = one(db, "update jobs set attempts = attempts + 1 where id = ? returning attempts", job)
    else:
        attempts = one(db, "select attempts from jobs where id = ?", job)
    if attempts > MAX:  # 앞선 시도가 모두 결과 없이 끝났다
        db.execute("update jobs set status = 'failed' where id = ?", (job,))
        continue
    try:
        handler(job)    # WorkerCrash는 여기서 잡지 않는다
    except JobError:
        if strategy == "result":
            attempts = one(db, "update jobs set attempts = attempts + 1 where id = ? returning attempts", job)
        status = "failed" if attempts >= MAX else "pending"
        db.execute("update jobs set status = ?, next_at = ? where id = ?", (status, now + 1, job))
        continue
    db.execute("update jobs set status = 'done' where id = ?", (job,))
```

작업은 세 개다. job-1은 처리하면 프로세스가 죽고, job-2와 job-3은 정상이다. tick은 5분마다 돌고, 같은 tick 안에서는 이름 순서로 처리한다. 여덟 번 돌린 뒤의 결과는 다음과 같다.

| 횟수를 세는 곳 | job-1 (처리기를 죽임) | job-2·job-3 (정상) |
| --- | --- | --- |
| 실패를 기록할 때 | 0회, 계속 대기 | 0회, 한 번도 처리 못 함 |
| 빌릴 때 | 6회, 6번째 tick에 실패 | 6회, 6번째 tick에 실패 |
| 처리를 시작할 때 | 6회, 6번째 tick에 실패 | 1회, 6번째 tick에 완료 |

첫 줄이 원래 코드다. job-1은 여덟 번 모두 프로세스를 죽였지만 횟수는 0이다. 이 예제에서는 job-1이 늘 맨 앞에 오므로 job-2와 job-3도 한 번도 처리되지 못했다. 처리 순서는 구현마다 다를 수 있지만, poison message가 한도에 닿지 않는다는 점은 순서와 상관없다.

## 바꾼 부분과 그 이유

### 첫 수정: 빌릴 때 세기

첫 수정은 빌리는 쿼리에서 횟수를 같이 올리는 것이었다. 쿼리가 늘지 않고, 빌린 행은 곧 처리될 테니 맞는 것처럼 보였다. 표의 둘째 줄처럼 job-1도 6번째 tick에 멈춘다.

독립 리뷰가 이 수정의 문제를 재현했다. 빌리는 쿼리는 행을 최대 100개 한꺼번에 빌린다. 첫 행에서 tick이 끝나면, 시작도 하지 않은 나머지 99행도 횟수를 하나씩 잃는다. 표에서 job-2와 job-3이 한 번도 처리되지 않고 실패한 이유가 이것이다.

tick이 끝나는 원인이 처리기를 죽이는 작업일 필요도 없다. 데이터베이스 연결이 잠깐 끊기거나 잠금을 얻지 못하면, tick은 행을 시작하기도 전에 끝난다. 이 경우를 따로 돌려 봤다. 처음 다섯 tick은 행을 빌린 직후에 끊기고, 여섯 번째부터는 정상인 일정이다.

| 횟수를 세는 곳 | 세 작업의 결과 |
| --- | --- |
| 실패를 기록할 때 | 0회, 6번째 tick에 완료 |
| 빌릴 때 | 6회, 6번째 tick에 모두 실패 |
| 처리를 시작할 때 | 1회, 6번째 tick에 완료 |

원래 코드였다면 장애가 지나간 뒤 늦게 처리될 작업이다. 빌릴 때 세면 이 작업들은 한 번도 시도되지 않은 채 실패한다. 고치려던 상황에서 피해가 더 커진다.

### 최종 수정: 시작하는 행에서 세기

빌리는 쿼리는 다시 아무것도 세지 않게 되돌렸다. 대신 각 행을 처리하기 직전에 그 행 하나의 횟수만 올린다. 실제로 시도를 시작한 행만 예산을 쓰므로, tick이 어디에서 끝나든 시작하지 않은 행은 손해가 없다.

시작한 뒤 횟수가 한도를 넘었다면, 앞선 시도가 모두 결과 없이 끝났다는 뜻이다. 다섯 번 시작했는데 결과가 하나도 남지 않은 작업은 처리기를 죽이는 작업일 가능성이 크다. 그런 행은 다시 처리하지 않고 실패로 두어 운영자가 보게 했다. 결과를 기록하는 함수는 더 이상 횟수를 올리지 않는다. 그대로 두면 정상 실패 한 번을 두 번으로 센다.

실제 프로젝트에는 예제에 없는 조건이 두 가지 더 있었다.

- **여러 행을 외부 호출 한 번으로 처리하는 경로.** 외부 저장소에서 여러 항목을 한 번에 지우는 작업이 있었다. 묶음 전체가 함께 성공하거나 실패하므로, 그 호출 하나가 시도 하나다. 이 경로는 호출 직전에 그 묶음의 행만 함께 센다.
- **행 단위 잠금을 쓰는 경로.** 다른 writer가 같은 잠금 아래에서 시도 횟수를 0으로 되돌리는 경로가 있었다. 횟수도 그 잠금 안에서 올려야 둘의 순서가 맞는다. 잠금을 얻지 못한 것은 행의 잘못이 아니라 인프라 문제이므로 세지 않는다.

이 방식에도 비용이 있다. 행마다 UPDATE가 하나 늘어 tick당 최대 100번이 더 나간다. 횟수를 올리는 쿼리 자체가 실패하면 그 tick은 거기서 멈춘다. 이때 남은 행은 횟수를 잃지 않고 5분을 기다린다.

## 같은 조건으로 다시 확인하기

횟수를 세는 위치를 옮기면 정상적인 실패의 재시도 예산이 달라질 수 있다. 셋째 일정에서는 job-1이 매번 기록할 수 있는 오류를 내고, job-2와 job-3은 정상이다.

| 횟수를 세는 곳 | job-1 (매번 오류) | job-2·job-3 (정상) |
| --- | --- | --- |
| 실패를 기록할 때 | 5회, 5번째 tick에 실패 | 1번째 tick에 완료 |
| 빌릴 때 | 5회, 5번째 tick에 실패 | 1번째 tick에 완료 |
| 처리를 시작할 때 | 5회, 5번째 tick에 실패 | 1번째 tick에 완료 |

세 방식 모두 다섯 번 시도한 뒤 포기한다. 처리기를 죽이는 작업도 시작 지점에서 세면 다섯 번 처리를 시도하고, 여섯 번째로 시작하려 할 때 실패로 바뀐다. 결과가 남는 실패와 같은 예산이다. 예제는 세 일정의 결론을 `assert`로 확인한다.

실제 프로젝트에서는 실제 PostgreSQL을 쓰는 테스트를 추가해 두 가지를 확인했다. 처리 도중 죽은 행만 횟수가 오르고, 같이 빌렸지만 시작하지 않은 행은 그대로다. 정상 실패의 재시도 간격과 한도는 기존 테스트의 기대값을 바꾸지 않고 통과했다. 다만 이 확인은 로컬 테스트까지다. 운영에서 이런 crash 루프가 실제로 있었는지는 확인하지 않았다.

## 이 해결책의 경계

시작 지점에서 세는 방식은 처리 시간이 visibility timeout보다 짧다고 가정한다. 처리가 5분을 넘기면 행이 다시 보이고, 다른 worker가 같은 행을 빌려 또 시작한다. 정상적인 느린 작업이 시도 두 번으로 세어져 한도에 일찍 닿을 수 있다. 이 경우는 예제로 재현하지 않았다. 처리 시간이 창에 가까워지면, 처리하는 동안 다음 시도 시각을 주기적으로 미루는 하트비트가 필요하다.

횟수는 `attempts = attempts + 1`처럼 데이터베이스 안에서 올려야 한다. 읽은 값에 1을 더해 다시 쓰면, 두 worker가 같은 행을 다룰 때 한쪽의 증가가 사라진다. 덜 세는 쪽이라 한도에 늦게 닿을 뿐이지만, 이 글이 고친 문제와 같은 방향의 결함이다.

tick당 처리량이 크게 늘면 행마다 늘어난 UPDATE가 부담이 된다. 그때는 행 몇 개씩 묶어 시작을 셀 수 있다. 묶음이 클수록 쿼리는 줄지만, 한 번의 죽음으로 예산을 잃는 행이 늘어난다.

다른 대기열에서도 같은 질문을 할 수 있다. Amazon SQS의 dead-letter queue는 메시지를 받은 횟수(`maxReceiveCount`)로 한도를 센다. 받는 순간 세므로 이 글의 "빌릴 때 세기"에 해당한다. `ReceiveMessage`는 한 번에 최대 10개를 받는다. 10개를 받은 소비자가 첫 메시지에서 죽으면, 나머지 아홉 개도 수신 횟수가 하나 오른 채로 다시 보인다. 문서의 정의에서 따라 나오는 결과이고 직접 재현하지는 않았다. 이런 대기열에서는 한 번에 받는 개수와 `maxReceiveCount`를 함께 정해야 한다.

지금 쓰는 worker에서 시도 횟수를 올리는 줄을 찾아보자. 그 줄은 프로세스가 죽어도 이미 실행된 뒤인가? 시작하지 않은 작업까지 세지는 않는가?

## 참고 자료

- Amazon SQS 개발자 안내서, [Using dead-letter queues in Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html): `maxReceiveCount`의 정의.
- Amazon SQS API 참조, [ReceiveMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html): 한 번에 받는 최대 개수와 `ApproximateReceiveCount`.
- Amazon SQS 개발자 안내서, [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html).
- PostgreSQL 문서, [SELECT의 잠금 절](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE): `SKIP LOCKED`.
- SQLite 문서, [RETURNING](https://www.sqlite.org/lang_returning.html): 반환 행의 순서를 보장하지 않는다는 설명.
