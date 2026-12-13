---
title: "배포 뒤 옛 Pod가 Terminating으로 남은 이유: 기동 1초 만에 온 SIGTERM"
description: "배포 뒤 옛 Pod 세 개가 50분 넘게 Terminating으로 남았다. 장애가 아님을 먼저 가르고, 긴 종료 유예 시간과 끝나지 않는 백그라운드 작업, PID 1로 뜬 Python이 처리기를 등록하기 전에 온 SIGTERM을 잃는 커널 규칙을 컨테이너로 재현한다. --init으로 무엇이 바뀌는지도 비교한다."
categories: [kubernetes]
tags: [kubernetes, python, signals, containers]
date: 2026-12-14
related:
  - slug: tauri-cmd-q-skips-close-handler
    reason: 종료 경로에 따라 정리할 기회가 오기도 하고 오지 않기도 하는 다른 사례입니다.
  - slug: node-http-handler-exception-crash
    reason: 프로세스가 어떻게 끝나는지가 서비스 동작을 정하는 경우를 Node 서버 쪽에서 봅니다.
---

정기 배포로 Python 웹 서비스의 새 버전이 떴다. 그런데 옛 버전 Pod 세 개가 50분 넘게 `Terminating`으로 남아 CPU와 메모리 예약을 쥐고 있었다. 장애일까?

장애는 아니었다. 다만 세 Pod가 끝나지 않은 이유는 두 가지로 달랐다. 그중 하나는 컨테이너에서 Python을 1번 프로세스로 띄울 때 누구나 만날 수 있는 문제다. 이 글은 그 판단 순서와, 그 문제를 컨테이너로 재현한 결과를 정리한다. 재현은 서비스 코드와 별개로 만든 작은 스크립트로 했다.

## 먼저 장애인지 가른다

`Terminating`이 오래 남을 때 먼저 확인할 것은 새 버전이 제대로 떴는지다. 새 Pod 네 개가 모두 `Running`이었고, 자리가 없어 뜨지 못한 Pod도 없었다.

다음은 옛 Pod가 아직 요청을 받는지다. 세 Pod 모두 서비스 엔드포인트에서 `ready=false`였다. 트래픽에서는 이미 빠져 있었다.

그러면 남은 질문은 "언제 끝나는가"다.

## 종료 유예 시간이 상한이다

Kubernetes는 Pod를 지울 때 각 컨테이너의 주 프로세스에 SIGTERM을 보낸다. 그리고 종료 유예 시간(`terminationGracePeriodSeconds`)만큼 스스로 끝나기를 기다린다. 그 시간이 지나도 남은 프로세스에는 SIGKILL을 보낸다.

이 서비스는 채팅 요청 하나가 두 시간까지 이어질 수 있다. 배포 중에 그 대화를 끊지 않으려고 유예 시간을 두 시간이 조금 넘게 잡아 두었다. 그래서 옛 Pod가 스스로 끝나지 않으면 최대 그 시간 동안 남는다. 강제 종료 시각은 계산할 수 있었다.

## 두 Pod는 끝나지 않는 작업을 기다리고 있었다

열흘 된 Pod 두 개는 SIGTERM을 받았다. 웹 서버 uvicorn의 worker 대부분이 "Waiting for background tasks to complete"에서 멈춰 있었다.

uvicorn은 종료할 때 진행 중인 백그라운드 작업이 끝나기를 기다린다. 이 기다림의 상한을 정하는 `--timeout-graceful-shutdown`을 따로 정하지 않았으므로, 남은 상한은 Pod의 유예 시간뿐이었다.

일하는 중인 채팅이었을까? CPU는 몇 밀리코어만 쓰고 있었고, 종료 신호 뒤 45분 동안 앱 로그가 한 줄도 없었다. 클라이언트 연결도 이미 닫혀 있었다. 그래서 진행 중인 작업이 아니라 멈춘 작업으로 추정했다. 연결이 끊기거나 취소될 때 내부 작업이 끝까지 정리되는지는 설계 문서에도 아직 입증하지 못한 위험으로 남아 있었다. 무엇에서 멈췄는지는 Pod 안에 들어가 스택을 떠 봐야 알 수 있는데, 이번 조사 범위는 읽기 전용 조회라 하지 않았다.

## 한 Pod는 신호를 받지도 못했다

세 번째 Pod는 47분 전에 뜬 것이었다. 기록을 보니 컨테이너가 시작하고 1초 뒤에 삭제 요청을 받았다. 그런데 로그에는 종료 메시지가 없었고, health check에는 계속 응답하고 있었다. SIGTERM을 받은 흔적이 없었다.

이미지의 시작 명령은 `python main.py`였다. 셸이나 init 없이 Python이 컨테이너의 1번 프로세스(PID 1)로 뜬다.

리눅스는 PID 1을 다르게 대한다. 보통 프로세스는 SIGTERM에 처리기가 없으면 기본 동작으로 종료된다. 하지만 PID 네임스페이스의 init 프로세스, 곧 PID 1에는 그 init이 처리기를 등록한 신호만 전달된다. init이 실수로 죽지 않게 하려는 규칙이다. 바깥 네임스페이스에서 보낸 신호도 같다. 예외는 SIGKILL과 SIGSTOP뿐이다.

웹 서버는 시작하면서 SIGTERM 처리기를 등록한다. 그 전에는 `main.py` 맨 위의 import들이 돈다. 무거운 라이브러리를 불러오는 동안 SIGTERM이 오면, 처리기가 없는 PID 1에 온 신호라 사라진다. 그 뒤 처리기가 등록돼도 이미 사라진 신호는 다시 오지 않는다. Pod는 유예 시간이 끝날 때까지 정상적으로 돈다.

## 같은 상황을 컨테이너로 재현하기

로컬에 있던 Python 3.12.16(Debian 13) 이미지로 확인했다. 아래 스크립트는 3초 동안 무거운 import를 흉내 낸 뒤 SIGTERM 처리기를 등록한다. 처리기 등록 여부는 `/proc/self/status`의 `SigCgt`에서 SIGTERM 비트를 읽어 찍었다.

```python
log(f"start, SIGTERM handler {sigcgt()}")
time.sleep(float(sys.argv[1]))        # 무거운 import를 흉내 내는 준비 시간
def on_term(signum, frame):
    log("SIGTERM handled, cleaning up and exiting"); sys.exit(0)
signal.signal(signal.SIGTERM, on_term)
log(f"handler registered, SIGTERM handler {sigcgt()}")
while True: time.sleep(0.2)
```

컨테이너를 `python3 -u /sig.py 3`으로 띄우고 `docker kill -s TERM`을 보낸 뒤, 4초 후 상태와 로그를 봤다. 네트워크는 끊었다.

```text
A) python이 PID 1, 처리기 등록 전(1초)에 SIGTERM
  state 4s later: running exit=0
  t= 0.0s pid=1 start, SIGTERM handler not set
  t= 3.0s pid=1 handler registered, SIGTERM handler set

B) python이 PID 1, 처리기 등록 후(4초)에 SIGTERM
  state 4s later: exited exit=0
  t= 4.0s pid=1 SIGTERM handled, cleaning up and exiting

C) --init (catatonit이 PID 1), 처리기 등록 전(1초)에 SIGTERM
  state 4s later: exited exit=143
  t= 0.0s pid=2 start, SIGTERM handler not set
```

A는 처리기를 등록한 뒤에도 계속 돌았다. 신호는 보류됐다가 나중에 전달된 것이 아니라 그 자리에서 버려졌다. 운영의 세 번째 Pod와 같은 모양이다. B는 처리기가 신호를 받아 정리하고 끝났다.

C는 `--init`을 붙여 작은 init 프로그램(이 환경에서는 catatonit)을 PID 1로 두고 Python을 그 자식(PID 2)으로 띄웠다. init이 SIGTERM을 Python에 넘겼고, Python은 PID 1이 아니므로 기본 동작대로 바로 끝났다. 종료 코드 143은 128에 SIGTERM 번호 15를 더한 값이다.

| 경우 | 처리기 등록 전 SIGTERM | 처리기 등록 후 SIGTERM |
| --- | --- | --- |
| Python이 PID 1 | 버려진다. 유예 시간 끝까지 돈다 | 처리기가 받아 정리한다 |
| init이 PID 1, Python은 자식 | 기본 동작으로 바로 끝난다 | init이 넘겨 주고 처리기가 받는다 |

막 뜬 프로세스는 아직 받은 요청이 없다. 그때 온 SIGTERM으로 바로 끝나는 것은 손해가 없다. 문제는 신호가 사라져 몇 시간 동안 자원을 쥐는 쪽이다.

## 막 뜬 Pod가 왜 1초 만에 지워졌나

이 부분은 서비스마다 다르지만 흔한 경로다. 배포 직전에 자동 확장(HPA)이 옛 버전 Pod 수를 늘려 둔 상태였다. 배포 job이 manifest를 적용하자 Pod 수가 manifest에 적힌 값으로 돌아가 여러 개가 한꺼번에 종료됐다. 직후 자동 확장이 메모리 사용률을 보고 수를 다시 올리면서 옛 버전에도 Pod가 하나 생겼고, 롤아웃이 그것을 1초 만에 줄였다.

새로 뜨자마자 지워지는 Pod는 이런 엇갈림에서 생긴다. 그 1초는 대개 import가 도는 시간과 겹친다.

## 무엇을 했고 무엇을 남겼나

바꾼 것은 없다. 장애가 아니라고 결론을 내고 유예 시간이 끝날 때까지 기다리기를 권했다. 유예 시간을 짧게 줘서 강제로 지우는 방법도 있었지만, 운영 환경에 쓰는 작업이라 실행 여부는 서비스 담당자의 결정으로 남겼다. 기다리는 동안 옛 Pod의 CPU와 메모리 예약이 묶이는 것이 대가였다.

멈춘 작업이 외부에 무언가를 쓰는 중이었다면, 강제 종료가 절반만 끝난 작업을 남길 수 있다. 정체를 모르는 상태에서 강제 삭제를 서두르지 않은 이유다. 반대로 노드 자원이 빠듯해 새 Pod가 `Pending`이었다면, 옛 Pod의 예약이 배포를 막으므로 강제 삭제가 맞았을 것이다.

재발 방지 후보는 두 가지로 정리했다.

- **PID 1에 init을 둔다.** 이미지의 시작 명령 앞에 tini 같은 init을 두면 기동 직후 신호를 잃지 않는다. Docker의 `--init`과 같은 효과다. Kubernetes에서는 이미지 안에서 처리하는 편이 단순하다. Pod의 `shareProcessNamespace`를 켜면 pause 프로세스가 PID 1이 되지만, 같은 Pod의 컨테이너끼리 프로세스가 보이게 된다.
- **종료 대기에 상한을 둔다.** 웹 서버의 종료 대기 시간(`--timeout-graceful-shutdown`)을 Pod 유예 시간보다 짧게 정하면, 멈춘 백그라운드 작업이 Pod 전체를 붙잡는 시간을 줄일 수 있다. 다만 두 시간짜리 채팅을 보호하려는 원래 목적과 맞춰 값을 정해야 한다.

## 이 판단의 경계

확인은 운영 클러스터의 읽기 전용 조회까지였다. Pod 목록, 이벤트, 로그, 엔드포인트를 봤고, Pod 안에 들어가지는 않았다. 세 번째 Pod가 신호를 잃었다는 판단은 기동 1초 뒤 삭제, 종료 메시지 없음, PID 1이라는 사실에서 나온 추정이다. 재현은 같은 메커니즘이 실제로 일어난다는 것을 보여 줄 뿐, 그 Pod에서 그 일이 일어났다는 증명은 아니다. 유예 시간이 끝난 뒤 실제로 종료됐는지도 보지 않았다.

지금 운영하는 컨테이너의 1번 프로세스는 무엇인가? 그 프로세스가 처리기를 등록하기 전 몇 초 동안 SIGTERM이 오면 어떻게 되는가?

## 참고 자료

- Linux man-pages, [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html): PID 네임스페이스의 init 프로세스에 전달되는 신호의 규칙.
- Kubernetes Docs, [Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/): SIGTERM, 종료 유예 시간, SIGKILL 순서.
- Uvicorn, [Settings](https://github.com/Kludex/uvicorn/blob/main/docs/settings.md): `--timeout-graceful-shutdown`.
- krallin/tini, [README](https://github.com/krallin/tini): 컨테이너용 init이 하는 일.
