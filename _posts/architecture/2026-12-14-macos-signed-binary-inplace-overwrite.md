---
title: "같은 바이트로 덮어썼는데 macOS가 실행 중인 프로그램을 죽인 이유"
description: "서명된 실행 파일을 같은 inode에 다시 쓰면 hardened runtime 프로세스가 SIGKILL로 끝난다. Go 1.24.5와 macOS 15.8로 재현하고, cp·copyFileSync·install의 차이와 임시 파일 교체로 피하는 방법을 정리한다."
categories: [architecture, operations]
tags: [macos, code-signing, mcp, debugging, deployment]
date: 2026-12-14
related:
  - slug: diagnostic-capture-status-and-trusted-identity
    reason: 로그가 비어 있을 때 그 빈칸이 무엇을 뜻하는지 구분하는 진단 원칙을 이어서 봅니다.
  - slug: go-binary-sbom-artifact-identity
    reason: 경로가 같은 실행 파일이 정말 같은 파일인지 묻는 문제를 공급망 관점에서 살펴봅니다.
---

Claude 데스크톱이 띄우는 로컬 MCP 서버가 오류 한 줄 남기지 않고 자꾸 끊겼다. 범인은 서버 코드가 아니라 VS Code 확장이었다. 확장은 켜질 때마다 같은 서버 바이너리를 같은 자리에 다시 복사했고, 그러자 macOS 커널이 그 파일로 실행 중이던 프로세스를 죽였다. 내용이 한 바이트도 다르지 않아도 마찬가지였다. 실행 파일을 배포하거나 자동 업데이트하는 코드를 쓴다면 "덮어쓰기"와 "교체"를 구분해야 하는 이유가 여기에 있다.

아래 재현은 직접 만든 작은 Go 프로그램으로 다시 수행했다. 환경은 macOS 15.8.3(arm64), Go 1.24.5, Node.js 24.22다.

## 무엇을 관측했나

MCP 서버는 Claude 데스크톱이 표준 입출력으로 띄우는 별도 프로세스다. 끊길 때 Claude 쪽 로그에는 "Server transport closed unexpectedly"만 남았고, 서버의 stderr는 비어 있었다. 서버가 스스로 오류를 보고하고 종료했다면 stderr에 무언가 남았을 것이다. 빈 stderr는 프로세스가 바깥에서 죽었다는 신호였다.

그래서 macOS 충돌 보고서(`~/Library/Logs/DiagnosticReports/*.ips`)를 열었다. 종료 원인은 `SIGKILL (Code Signature Invalid)`, 종료 영역은 `CODESIGNING`이었다. 커널이 코드 서명 검사에 실패한 프로세스를 강제로 끝냈다는 뜻이다. 같은 바이너리를 쓰는 다른 세션의 서버들도 같은 순간에 함께 죽었다.

## 원인을 가르는 단서

처음 의심한 것은 서버의 조기 종료 버그와 소켓 연결 실패였다. 이 서버는 VS Code 확장이 연 Unix 소켓에 붙어 일한다. 그런데 VS Code가 꺼져 소켓이 없을 때도 서버는 초기화와 도구 목록 요청에 정상 응답했고 죽지 않았다. 문제는 VS Code가 **켜질 때** 생겼다.

확장 코드를 읽어 보니 활성화될 때마다 번들 안의 서버 바이너리를 정해진 실행 경로로 조건 없이 복사했다. 확장 로그에 남은 복사 시각과 충돌 시각도 맞물렸다. 복사하고 몇 초에서 1분 안에 충돌 보고서가 많게는 13건씩 몰렸다. 남은 질문은 하나였다. 같은 파일을 같은 자리에 복사했을 뿐인데 왜 실행 중인 프로세스가 죽는가.

## 코드 서명은 실행할 때 페이지 단위로 확인된다

macOS의 코드 서명에는 실행 파일을 일정 크기 페이지로 나눈 해시 목록이 들어 있다. 이 목록을 Code Directory라고 부른다. `codesign -dv`로 보면 4.4 MB짜리 예제 바이너리에 해시가 1,077개 있었다. 서명 정보의 페이지 크기는 4,096바이트였고, 코드 영역의 4 KiB마다 해시가 하나씩 있다.

커널은 프로그램을 실행할 때 파일 전체를 한꺼번에 읽지 않는다. 코드 페이지가 처음 필요해지는 순간 메모리에 올리고, 그 페이지가 해시와 맞는지 확인한다. 그리고 파일의 서명 정보를 커널 안에 캐시해 둔다.

Apple의 [Updating Mac Software](https://developer.apple.com/documentation/security/updating-mac-software) 문서에 따르면 macOS는 파일 내용이 수정돼도 이 캐시를 비우지 않는다. 파일을 제자리에서 고치면 디스크의 내용과 커널의 캐시가 어긋나고, 다음 실행에서 재현하기 어려운 코드 서명 충돌이 날 수 있다. 문서가 권하는 방법은 새 내용을 임시 파일에 쓰고 그 파일로 기존 파일을 바꿔치는 것이다.

여기서 "제자리"를 판단하는 기준은 경로가 아니라 inode다. inode는 파일 시스템이 파일 하나를 가리키는 번호다. 경로는 inode를 가리키는 이름표일 뿐이다.

| 교체 방식 | 경로가 가리키는 inode | 실행 중인 프로세스가 보는 파일 |
| --- | --- | --- |
| 같은 파일을 열어 잘라내고 다시 쓰기 | 그대로 | 내용이 바뀐 바로 그 파일 |
| 임시 파일에 쓰고 `rename`으로 교체 | 새 inode | 손대지 않은 옛 파일 |

## 작은 프로그램으로 다시 확인하기

재현에 필요한 조건은 두 가지다. 덮어쓰기 전에 프로세스가 떠 있어야 하고, 덮어쓴 뒤에 아직 메모리에 없던 코드 페이지를 실행해야 한다. 아래 프로그램은 신호를 기다리다가, 신호를 받으면 그때 처음 쓰는 패키지 코드를 실행한다.

```go
func main() {
	ch := make(chan os.Signal, 1)
	signal.Notify(ch, syscall.SIGUSR1)
	fmt.Println("ready", os.Getpid())
	<-ch // 여기까지 오는 동안 sha256·json·regexp 코드는 실행된 적이 없다
	sum := sha256.Sum256([]byte("hello"))
	b, _ := json.Marshal(map[string]any{"sum": fmt.Sprintf("%x", sum[:4])})
	re := regexp.MustCompile(`[a-f0-9]+`)
	fmt.Println("work done", string(b), re.MatchString("abc"))
}
```

시험 스크립트는 바이너리를 대상 경로에 복사해 실행한다. 이어 원본과 **같은 바이트**로 대상을 덮어쓴 뒤 `SIGUSR1`을 보낸다. 마지막으로 덮어쓴 파일을 새로 실행해 본다. 핵심은 두 덮어쓰기 방식의 차이다.

```python
if method == "inplace":
    shutil.copyfile(src, target)   # 같은 inode를 잘라서 다시 쓴다
elif method == "rename":
    shutil.copyfile(src, tmp)
    os.chmod(tmp, 0o755)
    os.replace(tmp, target)        # 새 inode로 경로만 바꾼다
```

같은 바이너리를 세 가지 서명으로 준비해 각각 세 번씩 돌렸다. Go 링커가 자동으로 붙이는 ad-hoc 서명, `codesign -o kill`로 kill 플래그만 준 서명, `codesign -o runtime`으로 hardened runtime을 켠 서명이다. hardened runtime은 코드 주입 같은 동작을 막는 macOS의 실행 보호 옵션이다. 배포용으로 공증받는 앱은 이 옵션을 켜야 한다.

| 서명 | 제자리 덮어쓰기: 실행 중이던 프로세스 | 제자리 덮어쓰기: 새 실행 | rename 교체 |
| --- | --- | --- | --- |
| 링커 ad-hoc | 정상 종료 | 정상 | 정상 |
| ad-hoc + kill 플래그 | 정상 종료 | 정상 | 정상 |
| ad-hoc + hardened runtime | **SIGKILL** | **시작하자마자 SIGKILL** | 정상 |

세 번 모두 결과가 같았다. hardened runtime 서명에서는 바이트가 같아도 제자리 덮어쓰기 한 번에 두 프로세스가 모두 죽었다. rename으로 바꾼 경우는 서명과 관계없이 모두 살았다. 이 실험에서는 kill 플래그만으로 재현되지 않았다. 커널 안에서 어떤 플래그 조합이 강제 종료를 결정하는지는 소스로 확인하지 않았다. 문제의 서버 바이너리처럼 정식 서명과 hardened runtime을 갖춘 실행 파일이라면 이 조건에 해당한다고 보면 된다.

죽는 시점도 확인했다. 덮어쓴 뒤 0.05초, 0.5초, 2초 시점에 프로세스를 확인했을 때는 모두 살아 있었다. 신호를 받아 새 코드를 실행하는 순간에야 SIGKILL로 끝났다. 충돌 보고서에는 두 가지 사유가 남았다.

```text
실행 중이던 프로세스  termination.namespace=CODESIGNING  indicator="Invalid Page"
새로 실행한 프로세스  termination.namespace=CODESIGNING  indicator="Taskgated Invalid Signature"
```

실행 중이던 프로세스는 이미 메모리에 올라온 페이지만 쓰는 동안 아무 일 없이 돌았다. 덮어쓴 파일에서 새 페이지를 가져오는 순간 그 페이지가 검증에 실패했다. 새 실행은 시작 단계의 서명 검사부터 통과하지 못했다. 원래 증상과도 맞는다. MCP 서버는 확장이 복사한 직후가 아니라 몇 초에서 수십 초 뒤, 요청을 처리하며 새 코드 경로를 탈 때 죽었다.

## 어떤 도구가 제자리에 쓰는가

복사 도구는 inode를 유지하는지 여부가 서로 다르다. 같은 실험 폴더에서 대상 파일을 미리 만들어 두고, 복사 전후의 inode를 비교했다.

| 명령 | 대상이 이미 있을 때 | inode |
| --- | --- | --- |
| `cp src dst` | 기존 파일에 다시 씀 | 유지 |
| Node.js `fs.copyFileSync(src, dst)` | 기존 파일에 다시 씀 | 유지 |
| Python `shutil.copyfile(src, dst)` | 기존 파일에 다시 씀 | 유지 |
| `install -m 755 src dst` | 새 파일로 바꿈 | 변경 |
| 임시 파일 작성 후 `mv tmp dst` | 경로만 바꿈 | 변경 |

문제의 확장은 Node.js의 `copyFileSync`로 복사했다. 이 함수는 대상이 있으면 그 파일에 내용을 다시 쓴다. 의심되는 업데이트 도구가 있다면 Apple 문서가 제안하듯 실행 전후에 `ls -i`로 inode가 바뀌는지만 봐도 위험을 가릴 수 있다.

## 바꾼 부분과 그 이유

근본 해결은 확장이 임시 파일에 쓰고 rename하도록 고치는 것이다. 하지만 서드파티 확장을 패치하면 업데이트마다 수정이 사라진다. 그래서 확장이 덮어쓰는 원본을 직접 실행하지 않고, 실행할 때마다 원본을 새 파일로 복사해 그 사본을 실행하는 래퍼를 만들었다. 경로는 예시로 바꿨다.

```sh
#!/bin/sh
src="$HOME/.example-ext/out/mcp-server"          # 확장이 덮어쓰는 원본
dir="$HOME/Library/Caches/mcp-server-stable"
mkdir -p "$dir" && tmp=$(mktemp "$dir/.copy.XXXXXX") || exit 1
# shortcut: 확장이 쓰는 도중에 복사하면 잘린 사본이 한 번 죽고, 다음 실행에서 회복한다.
if ! { cp "$src" "$tmp" && chmod 755 "$tmp" && mv -f "$tmp" "$dir/mcp-server"; }; then
  rm -f "$tmp"
  echo "mcp-server-stable: cannot copy $src" >&2
  exit 1
fi
exec "$dir/mcp-server" "$@"
```

`cp`는 막 만든 임시 파일에 쓰므로 아무도 실행하지 않는 inode만 건드린다. 같은 폴더 안의 `mv`는 `rename(2)`라서 원자적으로 경로를 바꾼다. 여러 세션이 래퍼를 동시에 실행해도 각자 다른 임시 파일에 복사하고, 이미 떠 있는 프로세스는 자기 inode를 계속 쓴다. 확장이 원본을 몇 번 덮어쓰든 실행 중인 사본에는 닿지 않는다.

설정 이름도 바꿔야 했다. 확장은 활성화될 때마다 Claude 설정에서 자기 이름의 MCP 항목을 지우고 다시 썼다. 원래 항목의 실행 경로만 래퍼로 바꾸면 다음 VS Code 실행에서 되돌아간다. 그래서 확장이 건드리지 않는 새 이름으로 래퍼를 등록하고, 확장 설정에서 자동 연동을 껐다.

검토한 다른 방법과 고르지 않은 이유는 다음과 같다.

| 방법 | 장점 | 고르지 않은 이유 |
| --- | --- | --- |
| 확장 코드의 복사를 임시 파일 + rename으로 패치 | 원인 지점을 고침 | 확장 업데이트마다 사라짐 |
| 설정의 실행 경로만 바꾸기 | 가장 작은 변경 | 확장이 활성화마다 항목을 다시 씀 |
| 래퍼에서 `codesign --verify`로 사본 검증 | 잘린 사본을 실행 전에 거름 | 실행마다 약 0.56초. 경합 구간은 ms 단위라 이득이 작음 |
| 확장 개발사에 보고 | 모든 사용자의 진짜 해결 | 반영 시점을 알 수 없어 로컬 복구가 먼저 |

## 이 해결책의 경계

래퍼는 피해를 받지 않게 돌아가는 방어다. 원인인 제자리 덮어쓰기는 그대로 남아 있다. 확장이 원본을 쓰는 바로 그 순간 래퍼가 복사하면 잘린 사본이 한 번 죽을 수 있다. 원본 경로가 바뀌면 래퍼는 `cannot copy`를 남기고 실패한다. 조용히 죽던 원래 증상과 달리 로그에 원인이 바로 보인다.

이 일에서 얻은 판단 기준은 세 가지다.

- 서명된 코드가 든 파일(실행 파일, 프레임워크, 동적 라이브러리, 번들)은 덮어쓰지 말고 교체한다. 같은 내용이라는 사실은 커널이 알 수 없다.
- 업데이트나 설치 코드를 리뷰할 때는 경로보다 inode를 본다. `cp`나 `copyFileSync`가 기존 대상에 쓰는지, `install`이나 `rename`처럼 새 파일을 만드는지 확인한다.
- stderr가 빈 채 프로세스가 사라지면 애플리케이션 로그보다 운영체제의 충돌 보고서를 먼저 연다. 프로세스는 자기 죽음을 기록할 기회가 없었을 수 있다.

이 재현은 macOS 15.8.3의 arm64에서 확인한 결과다. 다른 버전이나 Intel Mac, 다른 서명 조합에서 강제 종료 조건이 같은지는 확인하지 않았다.

## 참고 자료

- [Apple Developer — Updating Mac Software](https://developer.apple.com/documentation/security/updating-mac-software): 제자리 수정과 커널 서명 캐시, 임시 파일 교체 권고
- [Apple Developer — Hardened Runtime](https://developer.apple.com/documentation/security/hardened-runtime)
- [rename(2) — macOS man page](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/rename.2.html)
