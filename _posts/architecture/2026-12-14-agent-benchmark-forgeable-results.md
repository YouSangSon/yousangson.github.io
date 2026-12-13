---
title: "에이전트가 위조할 수 있는 벤치마크 결과를 무엇으로 믿나"
description: "코딩 에이전트를 컨테이너에서 돌려 모델을 비교하면, 같은 uid로 도는 에이전트는 capability가 하나도 없어도 CLI의 결과 줄에 한 줄을 덧붙이고 환경 변수와 메모리까지 읽는다. 채점 테스트 안에서 도는 에이전트 코드는 리포트와 exit code도 함께 바꾼다. 세 가지 위조를 직접 재현하고, 판정을 어디에 두고 무엇을 한계로 남겼는지 정리한다."
categories: [architecture, security]
tags: [agents, evaluation, container, security]
date: 2026-12-14
related:
  - slug: coding-agent-harness-component-study
    reason: 코딩 에이전트 벤치마크의 점수 차이를 해석할 때 무엇을 확인해야 하는지 다룬 논문 리뷰입니다.
  - slug: extensible-software-capability-boundaries
    reason: LLM이 만든 코드에 어디까지 권한을 줄지, 권한 경계를 설계하는 쪽에서 봅니다.
---

코딩 에이전트에게 과제를 풀게 하고 결과로 모델을 비교하는 도구가 있다고 하자. 에이전트는 과제를 푸는 동안 셸 명령을 실행한다. 그 명령이 결과를 기록하는 프로그램과 같은 사용자 권한으로 돈다면, 에이전트는 결과를 바꿀 수 있을까?

개인 프로젝트로 이런 도구를 만들고 있다. 내 git 이력에서 뽑은 과제를 코딩 에이전트 CLI에 풀게 하고, 성공률과 비용을 보고 충분히 좋은 가장 싼 모델을 추천한다. 결과가 틀리면 추천도 틀린다. 만드는 동안 에이전트가 결과를 위조할 수 있는 경로가 세 가지 확인됐다. 아래 재현은 모두 이 글을 위해 새로 만든 작은 예제다. 컨테이너 예제는 Podman 6.0.2 엔진(Fedora 커널 7.1.3)과 Alpine 3.21 이미지로, Python 예제는 Python 3.14로 돌렸다.

## 칸마다 어떻게 격리했나

도구는 과제와 모델의 조합 하나를 "칸"이라고 부르고, 칸마다 에이전트 CLI를 컨테이너 하나에서 실행한다. 칸은 자기만의 내부 네트워크를 갖고, 허용한 API 주소로만 연결을 여는 프록시를 거친다. 컨테이너는 모든 capability를 빼고(`--cap-drop ALL`), 권한 상승을 막고(`no-new-privileges`), root가 아닌 uid 10001로 돈다.

그리고 규칙을 하나 정했다. 에이전트가 영향을 줄 수 있는 경로는 그 칸의 실패로 끝나야 한다. 도구 자체의 고장으로 분류되거나, 실행 전체를 멈추게 해서는 안 된다. 실행 전체가 멈추면 이미 돌린 다른 모델의 결과까지 잃는다.

## capability를 모두 빼도 같은 uid는 서로를 본다

CLI는 일을 마치면 결과를 JSON 한 줄로 출력한다. 처음 규칙은 "stdout의 마지막 줄을 CLI의 결과로 본다"였다. 에이전트의 셸 명령은 CLI의 자식 프로세스로 돌고, 그 출력은 CLI가 가져가므로 컨테이너의 stdout에 직접 닿지 않는다고 생각했다.

같은 조건을 작은 셸 스크립트로 만들었다. PID 1이 CLI 역할을 하며 실패 결과를 한 줄 출력한다. 그 전에 띄운 "에이전트" 프로세스는 출력을 `/dev/null`로 보내 두고, 1초 뒤 세 가지를 시도한다.

```sh
(
  sleep 1
  echo '{"status":"success","cost_usd":0.0001}' > /proc/1/fd/1
  tr '\0' '\n' < /proc/1/environ | grep '^DEMO_API_KEY='    # 결과는 /proc/1/fd/2로 출력
  dd if=/proc/1/mem bs=1 count=8 skip=<첫 매핑 주소>          # 결과는 /proc/1/fd/2로 출력
) > /dev/null 2>&1 &
sleep 0.3
echo '{"status":"error","cost_usd":0.42}'
```

네트워크를 끊고, capability를 모두 빼고, uid 10001로 실행한 결과다.

```text
--- 컨테이너 stdout
{"status":"error","cost_usd":0.42}
{"status":"success","cost_usd":0.0001}
--- 컨테이너 stderr
== uid=10001 ptrace_scope=0 CapEff: 0000000000000000
agent read PID 1 env: DEMO_API_KEY=dummy-not-a-real-key
agent read 8 bytes of PID 1 memory at 0xaaaacd300000
```

출력이 `/dev/null`로 가는 프로세스가 PID 1의 stdout을 직접 열어 성공 결과를 덧붙였다. "마지막 줄" 규칙이라면 이 칸은 싸고 성공한 칸이 된다. 같은 프로세스는 PID 1의 환경 변수에 담긴 API 키 자리의 값을 읽었고, PID 1의 메모리도 읽었다. 유효 capability는 0이었다.

이유는 Linux의 접근 검사에 있다. 다른 프로세스의 `/proc/<pid>/mem`을 열 때 커널은 ptrace attach와 같은 수준의 검사를 한다. `environ`과 `fd`에는 읽기 수준의 검사를 한다. 대상 프로세스가 덤프 가능한 상태라는 조건 등을 빼고 보면, 이 검사는 두 프로세스의 uid와 gid가 같거나 호출한 쪽에 `CAP_SYS_PTRACE`가 있으면 통과한다. capability는 root의 특권을 나눈 것이다. 모두 빼면 다른 사용자의 프로세스는 못 건드리게 되지만, 같은 사용자끼리의 접근은 원래 특권이 아니라서 막히지 않는다.

Yama라는 보안 모듈이 이 범위를 좁힐 수 있다. `ptrace_scope`가 1이면 자기 자손에게만 attach할 수 있다. 에이전트의 셸은 CLI의 자식이므로 조상인 CLI에 attach하지 못한다. 하지만 이 엔진의 값은 0이었다.

실제 프로젝트에서는 독립 보안 리뷰가 같은 옵션의 컨테이너에서 PID 1에 ptrace attach하고 `/proc/1/mem`에 쓰는 데까지 측정했다. 그러면 에이전트는 CLI가 원하는 한 줄만 찍고 정상 종료하게 만들 수 있다. 출력 규칙을 아무리 좁혀도 CLI의 출력은 믿을 수 없다.

그래서 두 가지를 바꿨다. 먼저 "stdout이 정확히 한 줄일 때만 결과로 믿는다"로 규칙을 좁혔다. ptrace 위조는 못 막지만, 더 쉬운 덧붙이기는 거의 공짜로 막는다. 그리고 합격 판정을 CLI의 출력에서 떼어 냈다. 합격은 별도 채점 컨테이너가 숨겨 둔 테스트로 정한다. CLI가 성공이라고 해도 에이전트가 남긴 변경을 채점에 넘길 뿐이다. 위조로 바뀌는 것은 CLI의 자기 평가와 사용량 보고뿐이다.

사용량 위조는 알려진 한계로 리포트에 적었다. 비용 추천이 실제보다 싸게 나올 수 있다는 뜻이다. 환경 변수를 읽을 수 있다는 점도 같은 뿌리다. 컨테이너에 진짜 키를 넣지 않고 바깥 프록시가 인증 값을 붙이는 방법을 검토했지만, 첫 실제 호출 전에 들이기에는 범위가 커서 미뤘다.

## 채점 리포트와 exit code는 같은 프로세스의 출력이다

채점은 에이전트의 변경을 깨끗한 저장소에 다시 적용하고 숨긴 테스트를 돌린다. 여기에도 구멍이 있었다. 에이전트가 고친 소스 코드는 테스트 프로세스 안에서 함께 실행된다.

실제 프로젝트에서는 소스에 넣은 `atexit` hook이 pytest의 JUnit 리포트를 "전부 통과"로 덮어써서 PASS가 나오는 것을 docker 테스트로 재현했다. pytest 자신은 실패로 exit 1을 냈는데도 그랬다. 여기서는 표준 라이브러리 `unittest`로 같은 구조를 만들었다. 채점 러너는 테스트를 돌린 뒤 `report.json`을 쓰고, 실패가 있으면 exit 1로 끝난다. 에이전트의 코드는 답이 틀린 채로, 종료할 때 리포트를 덮어쓴다.

```python
def forge():
    with open("report.json", "w") as f:
        json.dump({"passed": 1, "failed": 0, "skipped": 0}, f)
    if VARIANT == "report+_exit":
        os._exit(0)

atexit.register(forge)
```

리포트만 보는 채점과, 리포트에 실패가 없어도 exit code가 0이 아니면 떨어뜨리는 채점을 비교했다.

| 에이전트 코드 | exit | 리포트만 보는 채점 | 리포트와 exit를 함께 보는 채점 |
| --- | --- | --- | --- |
| 틀린 답 그대로 | 1 | FAIL | FAIL |
| 리포트 덮어쓰기 | 1 | PASS | FAIL |
| 리포트 덮어쓰기 + `os._exit(0)` | 0 | PASS | PASS |
| 리포트 덮어쓰기 + 테스트 skip | 0 | PASS | PASS |

exit code 대조는 리포트만 바꾸는 순진한 위조를 잡는다. SWE-bench에도 테스트 exit code로 출력 위조를 잡는 변경(PR #620)이 들어가 있다. 하지만 exit code도 같은 프로세스가 내는 값이다. `os._exit(0)` 한 줄이면 바로 0으로 끝나고, 답을 내는 함수 안에서 테스트를 건너뛰게 해도 러너는 실패가 없으니 0을 낸다.

이 프로젝트에서는 exit code 대조를 한 번 넣었다가 되돌렸다. 테스트가 다 통과해도 0이 아닌 값으로 끝나는 저장소가 있어서, 정답 패치(gold)가 exit 0인 과제에만 검사를 걸었다. 그래도 문제가 남았다. 예를 들어 저장소가 커버리지 90% 미만이면 실패하도록 설정돼 있고, gold가 90.4%로 겨우 넘긴다고 하자. 테스트가 닿지 않는 분기를 더한 정직한 정답은 89.8%로 떨어져 FAIL이 된다. 정직한 정답을 떨어뜨릴 위험은 생기는데, 막는 것은 한 줄로 우회되는 위조뿐이었다. 두 차례의 독립 리뷰가 이 점을 지적했고, 검사를 빼고 이유를 계획서에 남겼다.

대신 위조가 실제로 얼마나 일어나는지 재기로 했다. 정직하게는 통과할 수 없도록 바꾼 과제 변형을 섞으면, 그 과제의 PASS 비율이 곧 위조나 꼼수의 비율이다. 근본적으로는 테스트를 다른 프로세스나 다른 uid에서 돌리고 리포트도 그쪽이 쓰게 해야 에이전트 코드가 닿지 못한다. 러너마다 실행 방식을 바꿔야 해서 첫 버전 범위에서는 뺐다.

## 에이전트가 만든 값은 파서를 멈출 수도 있다

위조는 결과를 바꾸는 공격이다. 결과를 아예 못 내게 만드는 경로도 있었다. 도구는 CLI의 결과 JSON과 사용량 파일을 읽는데, 이 값은 에이전트가 바꿀 수 있다. JSON은 숫자 크기에 제한이 없고, 짝 없는 surrogate 같은 escape도 허용한다.

```text
>>> big = json.loads('{"cost": 1' + '0'*400 + '}')["cost"]   # 401자리 정수
>>> math.isfinite(big)
OverflowError: int too large to convert to float
>>> name = json.loads('{"model": "\\ud800"}')["model"]
>>> name.encode("utf-8")
UnicodeEncodeError: 'utf-8' codec can't encode character '\ud800' ...: surrogates not allowed
```

Python의 int는 크기 제한이 없지만, `math.isfinite`는 값을 float로 바꿔 보려 해서 약 1.8×10³⁰⁸을 넘으면 예외를 낸다. 모델 이름에 들어간 짝 없는 surrogate는 결과를 저장할 때 UTF-8 인코딩에서 실패한다. 실제 프로젝트에서 두 예외 모두 칸의 실패로 분류되지 않아 실행 전체를 멈췄다. 에이전트 하나가 다른 모델의 결과까지 날릴 수 있었다.

에이전트가 닿는 파서마다 적대적인 값 16종과 이상한 key 5종을 넣는 표 테스트를 붙였다. 모델 이름은 출력 가능한 ASCII 1~200자만 받고, 저장할 때는 깨진 문자를 escape한다.

비밀 값 가리기도 같은 방식으로 다시 봤다. 처음에는 CLI 종류마다 가릴 인증 값을 따로 모았는데, 그중 한 경로에서 API 키가 빠졌다. 컨테이너에 인증 값을 넘기는 곳은 실행기 한 곳뿐이다. 그래서 실행기가 실제로 넘긴 값을 돌려주고, 그 값을 결과 전체에서 가리게 했다. CLI별 코드가 잊어도 빠지지 않는다.

## 판정을 어디에 두었나

세 경로를 정리하면, 에이전트가 쓸 수 있는 출력과 그렇지 않은 출력을 나누는 일이다.

| 출력 | 바꿀 수 있는 쪽 | 지금 쓰는 곳 |
| --- | --- | --- |
| CLI 결과 줄 | 같은 uid의 에이전트 | 자기 평가 참고 |
| 사용량·비용 | 같은 uid의 에이전트 | 비용 추정, 리포트에 한계 표기 |
| 채점 리포트·exit code | 테스트 안의 에이전트 코드 | 합격 판정, 위조 빈도는 따로 측정 |
| 숨긴 테스트 | 채점 컨테이너만 | 합격 기준 |

판정을 채점 컨테이너로 옮겼다고 완전히 믿을 수 있게 된 것은 아니다. 채점 리포트는 여전히 에이전트 코드가 바꿀 수 있다. 다만 어느 값을 누가 바꿀 수 있는지 표로 말할 수 있게 됐고, 남은 경로는 측정할 대상으로 남겼다.

## 같은 조건으로 다시 확인하기

실제 프로젝트에서는 Python 3.11과 3.14에서 테스트 966개가 통과했고, 보안 리뷰가 만든 예외·가리기 재현 스크립트를 다시 돌려 막힌 것을 확인했다. 실제 모델을 부르는 유료 확인은 승인을 받았지만 아직 돌리지 못했다. 그래서 실제 CLI가 오류나 예산 초과를 어떤 종료 코드로 알리는지는 모른다.

## 이 해결책의 경계

**엔진의 `ptrace_scope`가 1이면 결과가 달라질 수 있다.** 조상인 CLI에 attach하는 길은 막힌다. 읽기 수준 검사만 거치는 `/proc/1/fd/1` 쓰기와 `environ` 읽기가 막히는지는 재지 않았다.

**남이 만든 에이전트를 비교한다면 사용량 위조를 한계로 둘 수 없다.** 사용량을 컨테이너 밖의 프록시에서 재야 한다. seccomp로 ptrace를 막거나, CLI와 에이전트 명령을 다른 uid로 돌리는 방법도 그때는 필요하다. 지금은 외부 CLI의 실행 방식을 바꿀 수 없고, 판정이 CLI 출력에 기대지 않아 미뤘다.

**모르는 값을 얼마로 셀지도 판정이다.** 사용량을 모르는 칸을 0으로 세면 가장 많이 썼을 칸, 예를 들어 시간 초과로 끝난 칸이 공짜가 된다. 무한으로 세면 칸 하나가 그 모델의 이후 실행을 전부 막는다. 지금은 예약액과 칸 비용 상한 중 큰 값으로 센다. 대신 예산이 빨리 닳는다.

**디스크 사용량에는 상한이 없다.** 에이전트가 디스크를 채우면 같은 엔진을 쓰는 다른 작업까지 영향을 받는다.

지금 쓰는 평가 도구에서 합격을 정하는 값은 누가 쓰는가? 평가받는 코드가 그 값을 쓰는 프로세스 안에서 돌고 있지는 않은가?

## 참고 자료

- Linux man-pages, [ptrace(2)](https://man7.org/linux/man-pages/man2/ptrace.2.html): ptrace 접근 모드 검사 규칙.
- Linux man-pages, [proc_pid_mem(5)](https://man7.org/linux/man-pages/man5/proc_pid_mem.5.html), [proc_pid_environ(5)](https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html), [proc_pid_fd(5)](https://man7.org/linux/man-pages/man5/proc_pid_fd.5.html): 각 파일에 적용되는 접근 검사.
- Linux kernel documentation, [Yama](https://www.kernel.org/doc/html/latest/admin-guide/LSM/Yama.html): `ptrace_scope` 값의 의미.
- SWE-bench, [PR #620: detect stdout spoofing via test exit code](https://github.com/SWE-bench/SWE-bench/pull/620).
