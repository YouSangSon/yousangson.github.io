---
title: "코딩 에이전트 sandbox에서 wsl.exe 승인 하나가 여는 범위"
description: "작업 폴더에만 쓰게 하는 Windows sandbox에서 wsl.exe를 불렀더니 Wsl/E_ACCESSDENIED로 끝났다. Codex 소스로 sandbox가 쓰기 제한 토큰과 폴더 ACL로 만든 경계라는 것을 보고, WSL 명령은 그 토큰이 닿지 않는 VM 안에서 돈다는 것을 실제 PC에서 확인한다. 그래서 이 명령을 승인하면 무엇이 열리는지, 승인 전에 무엇을 확인할지 정리한다."
categories: [architecture, security]
tags: [windows, wsl, sandbox, agents, security]
date: 2026-12-18
related:
  - slug: agent-benchmark-forgeable-results
    reason: 같은 계정으로 도는 에이전트에게는 권한 경계가 없다는 문제를 컨테이너 쪽에서 봅니다.
  - slug: egress-rule-drift-reconcile-loop
    reason: sandbox의 경계를 바깥 규칙으로 만들었을 때 그 규칙을 유지하는 문제를 다룹니다.
---

Windows PC에서 코딩 에이전트를 sandbox 모드로 돌리고 있었다. 이 모드에서 에이전트가 실행하는 명령은 작업 폴더 안에만 파일을 쓸 수 있다. 빌드와 테스트를 WSL의 Ubuntu에서 돌리려고 `wsl.exe`를 부르자, 명령은 시작도 못 하고 `Wsl/E_ACCESSDENIED`로 끝났다. 에이전트는 사용자가 승인하면 같은 명령을 sandbox 밖에서 다시 실행할 수 있다고 안내했다.

승인하기 전에 알고 싶었다. 이 승인은 WSL 하나를 열어 주는 걸까, sandbox를 통째로 끄는 걸까? 결과로 보면 통째로 끄는 쪽에 가깝다. Windows sandbox는 프로세스가 들고 다니는 토큰에 붙은 제한인데, WSL 명령은 그 토큰이 닿지 않는 가상머신 안에서 돌기 때문이다. Windows에서 에이전트에게 WSL을 맡기려 한다면, 승인 하나가 어디까지 여는지 이 글로 판단할 수 있다.

확인 환경은 Windows 11 Pro(빌드 26300), WSL 2.4.13, Ubuntu 24.04다. Windows sandbox가 명령을 가두는 방법은 공개된 [OpenAI Codex 소스](https://github.com/openai/codex/tree/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/windows-sandbox-rs)로 따라가고, 거부와 WSL의 상태는 내 PC에서 확인했다. 내가 쓴 에이전트의 sandbox는 Codex와 다른 부분이 있어서, 그 차이는 거부를 다루는 절에서 따로 적는다. PC에서는 권한과 설정을 조회하고, 같은 명령을 권한 수준만 바꿔 실행해 비교했다. 쓰기 가능 여부는 `test -w`로만 확인했고, 실제로 파일을 써 보지는 않았다. 아래 경로와 출력에서 내 계정은 `<me>`로 바꿨다.

## 먼저 작은 상황을 놓고 보자

에이전트 앱은 내 Windows 계정으로 실행된다. sandbox 모드에서 에이전트가 실행한 명령은 이렇게 끝났다.

| 에이전트가 실행한 일 | 결과 |
| --- | --- |
| 작업 폴더 안의 파일 수정 | 성공 |
| 작업 폴더 밖에 파일 쓰기 | 거부 |
| `wsl.exe`로 Ubuntu에서 명령 실행 | `Wsl/E_ACCESSDENIED`로 시작하지 못함 |

여기서 질문 하나를 놓고 가자. 승인을 받아 WSL이 열렸다고 하자. WSL 안의 `make`가 `/mnt/c/Users/<me>/.ssh`에 파일을 쓰려 하면 sandbox가 막을까? 작업 폴더 밖이니 막혀야 할 것 같다. 답은 sandbox가 무엇으로 만들어졌는지에 달려 있다.

## sandbox는 토큰과 폴더 ACL로 만든 경계다

Windows는 프로세스가 파일을 열 때마다 두 가지를 대조한다. 프로세스의 **토큰**에는 이 프로세스가 누구인지(사용자와 그룹의 SID 목록)와 어떤 특권을 가졌는지가 들어 있다. 파일의 **ACL**에는 어떤 SID에게 무엇을 허락하거나 거부하는지가 적혀 있다. SID는 계정이나 그룹을 가리키는 고유 번호다.

Codex의 Windows sandbox는 이 대조에 조건을 하나 더 건다. 명령을 실행하기 전에 원래 토큰에서 제한된 토큰을 새로 만든다. 아래가 그 호출이다.

```rust
// codex-rs/windows-sandbox-rs/src/token.rs 중 일부
let flags = DISABLE_MAX_PRIVILEGE | LUA_TOKEN | WRITE_RESTRICTED;
let ok = CreateRestrictedToken(
    base_token,
    flags,
    0,
    std::ptr::null(),
    0,
    std::ptr::null(),
    entries.len() as u32,
    entries.as_mut_ptr(),
    &mut new_token,
);
```

`entries`는 제한 SID(restricting SID) 목록이다. 소스 주석에 적힌 순서대로 capability SID들, 로그온 세션 SID, Everyone이 들어간다. [Microsoft 문서](https://learn.microsoft.com/en-us/windows/win32/secauthz/restricted-tokens)에 따르면 제한 SID가 있는 토큰으로 접근하면 Windows는 검사를 두 번 한다. 한 번은 원래 사용자·그룹 SID로, 한 번은 제한 SID 목록으로 하고, 두 검사가 모두 허락해야 접근할 수 있다. [`WRITE_RESTRICTED`](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-createrestrictedtoken)를 붙이면 두 번째 검사는 쓰기에만 적용되고, 읽기는 원래대로 검사한다. 나머지 두 플래그는 특권을 거의 다 끄고 관리자 권한이 없는 일반 사용자 토큰으로 만든다.

쓰기 범위를 정하는 것은 capability SID다. Codex는 작업 폴더마다 무작위 SID를 하나 만들어 저장해 두고([`cap.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/windows-sandbox-rs/src/cap.rs)), 쓰기를 허락할 폴더의 ACL에만 이 SID의 쓰기 허용 항목을 단다. 홈 폴더에 쓰려고 하면 첫 번째 검사는 통과한다. 나는 내 홈 폴더에 쓸 수 있기 때문이다. 하지만 홈 폴더 ACL에는 이 표식이 없어서 두 번째 검사에서 떨어진다. 그래서 작업 폴더 밖 쓰기가 거부된다.

내 PC에서 sandbox가 쓰는 작업 폴더의 ACL에도 이런 표식이 붙어 있었다. 관련 있는 두 줄만 옮긴다.

```text
C:\...\<작업 폴더>  S-1-…<표식 SID>:(OI)(CI)(W,D,DC)
                    <me>:(I)(OI)(CI)(F)
```

`(W,D,DC)`는 쓰기, 삭제, 하위 항목 삭제 권한이고, `(OI)(CI)`는 이 항목이 안쪽 파일과 폴더에 상속된다는 뜻이다. 같은 표식 SID는 홈 폴더 ACL에 없었다.

Codex에는 더 강한 방식도 있다. 관리자 권한으로 한 번 설정하면 sandbox 전용 로컬 계정(`CodexSandboxOffline`, `CodexSandboxOnline`)을 만들고, 명령을 내 계정이 아닌 그 계정으로 로그온해 실행한다. 이때도 같은 쓰기 제한 토큰을 만든다. 내 PC에 남아 있던 Codex 설정에는 Offline 계정만 대상으로 외부 통신을 막는 `codex_sandbox_offline_block_*` 방화벽 규칙도 있었다.

정리하면 이 sandbox를 이루는 부품은 토큰, 폴더 ACL, 로컬 계정, 방화벽 규칙이다. 모두 Windows 쪽에 있다. 그리고 이 부품들은 Windows가 이 프로세스의 토큰으로 파일이나 네트워크 접근을 검사할 때만 작동한다.

## wsl.exe는 일을 VM에 넘기는 창구다

WSL 2에서 `wsl.exe`는 명령을 직접 실행하지 않는다. WSL 서비스에 요청을 보내고, 서비스가 띄운 가벼운 가상머신(VM)의 Linux 커널이 명령을 실행한다. 내 PC에서 본 구성은 이랬다.

| 확인한 것 | 결과 |
| --- | --- |
| WSL 서비스 | `wslservice.exe`가 `NT AUTHORITY\SYSTEM`으로 실행 중 |
| 배포판 등록 위치 | 내 계정의 사용자 레지스트리(HKCU)에 Ubuntu-24.04 등록 |
| VM 안의 사용자 | Linux 계정 `<me>`(uid 1001), `sudo`·`docker` 그룹 포함 |
| `/mnt/c` | 9p 파일 시스템(drvfs)으로 읽기·쓰기 마운트 |

VM 안의 Linux 프로세스에는 Windows 토큰이 없다. Linux 커널이 uid와 그룹으로 권한을 검사할 뿐이다. 앞 절의 제한 SID와 폴더 표식은 Windows가 Windows 토큰을 검사할 때만 의미가 있다. VM 안의 `make`에는 그것이 붙을 자리가 없다.

그러면 VM 안에서 `/mnt/c`의 Windows 파일을 쓸 때는 누가 검사할까? [WSL 파일 권한 문서](https://learn.microsoft.com/en-us/windows/wsl/file-permissions)는 Windows 파일에 대한 읽기·쓰기가 Windows 사용자의 권한을 거쳐 처리된다고 설명한다. Linux 쪽에 보이는 권한 비트도 그 사용자의 실제 권한을 옮겨 적은 값이다. 여기서 Windows 사용자는 sandbox 계정이 아니다. 배포판을 등록하고 WSL을 띄운 내 계정이다.

WSL에는 출구가 하나 더 있다. interop(상호 운용) 기능이 켜져 있으면 Linux 셸에서 `powershell.exe` 같은 Windows 프로그램을 바로 실행할 수 있다. 이렇게 실행한 프로그램은 다시 Windows 프로세스가 된다. 내 PC에서 WSL 안에서 `powershell.exe`로 `whoami`를 실행하자, sandbox 계정이 아니라 WSL을 띄운 내 계정으로 실행됐다.

## 그래서 sandbox는 문 앞에서 막는다

두 절의 내용을 한 그림에 놓으면 명령이 갈 수 있는 길은 두 가지다.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 24
---
flowchart TD
    A[에이전트 앱<br/>내 계정] -->|일반 명령| B[sandbox<br/>제한 토큰<br/>작업 폴더만 쓰기]
    B -.->|wsl.exe 거부| D[WSL 서비스]
    A -->|승인한 wsl.exe<br/>sandbox 없음| D
    D --> E[VM 안<br/>Linux 프로세스]
    E -->|/mnt/c · interop| F[Windows 파일·프로그램<br/>내 계정 권한]
```

sandbox 안의 명령은 제한 토큰을 들고 실행되므로, 표식이 붙은 작업 폴더에만 쓸 수 있다. 같은 길에서 부른 `wsl.exe`는 WSL 서비스에 일을 넘기기 전에 거부된다. 승인한 `wsl.exe`는 sandbox를 거치지 않고 WSL 서비스에 닿는다. 그 뒤 VM 안의 Linux 프로세스가 `/mnt/c`와 interop으로 Windows에 닿을 때는, sandbox가 아니라 내 계정의 권한을 따른다.

sandbox 입장에서 WSL 명령은 안을 들여다볼 수 없는 명령이다. 그래서 할 수 있는 일은 `wsl.exe`가 일을 넘기는 순간을 막는 것뿐이다. 내가 본 `Wsl/E_ACCESSDENIED`가 그 결과다. 다만 이 거부를 만든 것은 앞 절의 폴더 표식이 아니었다.

`wsl.exe`는 WSL 서비스에 일을 넘기기 전에 COM으로 서비스 객체부터 받아 온다. COM은 Windows 프로그램이 다른 프로세스가 제공하는 객체를 불러 쓰는 방식이다. COM은 객체를 내주기 전에 호출한 프로세스의 토큰을 서비스의 실행·접근 권한과 대조한다. 같은 요청을 세 가지 맥락에서 보내 이 단계의 결과를 비교했다.

| 실행 맥락 | 무결성 수준 | 서비스 객체 | WSL 실행 |
| --- | --- | --- | --- |
| 내 에이전트의 sandbox 안 | Low | 거부 | 거부 |
| sandbox 밖, Low 레이블만 붙인 `cmd.exe` 사본 | Low | 거부 | 거부 |
| sandbox 밖, 에이전트 앱 권한 그대로 | Medium | 받음 | 실행 |

거부된 두 줄은 서비스 객체를 받는 단계에서 같은 접근 거부 코드(`0x80070005`)를 냈고, `wsl.exe`는 둘 다 `Wsl/E_ACCESSDENIED`로 끝났다.

무결성 수준은 Windows가 토큰과 객체에 붙이는 신뢰 등급이다. 낮은 쪽부터 Low, Medium, High, System이 있고, 일반 앱은 Medium으로 돈다. 내가 쓴 에이전트의 sandbox는 폴더 표식에 더해 명령을 Low로 낮춰 실행했다. 두 번째 줄은 이 차이만 떼어 본 실험이다. 실행 파일에 Low 레이블을 붙이면 그 파일로 띄운 프로세스가 Low로 돈다. 이 프로세스도 같은 단계에서 같은 코드로 거부됐으니, Low 하나로 이 거부가 재현된다.

WSL 서비스의 COM 권한에는 무결성 레이블이 없었다. [Microsoft 문서](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)에 따르면 레이블이 없는 객체는 Medium으로 취급된다. 이 규칙대로라면 Medium보다 낮은 Low는 서비스 객체를 받지 못하고, Medium은 받는다. 측정 결과도 그대로였다.

Codex의 sandbox는 이 점이 다르다. 앞 절의 토큰은 쓰기 검사만 제한하고, 확인한 커밋의 `windows-sandbox-rs`에는 무결성 수준을 바꾸는 코드가 없었다. 그러니 Codex sandbox 안의 `wsl.exe`가 무결성 수준 때문에 막히지는 않는다. 다른 검사에서 막히는지는 측정하지 않았다. 별도 sandbox 계정으로 실행하는 방식이라면 그 계정에는 쓸 배포판도 없다. 배포판은 사용자별 레지스트리에 등록되기 때문이다.

승인하면 무엇이 바뀔까? Codex의 기본 승인 정책(`on-request`)에서 막힌 명령은 이런 순서를 밟는다([`orchestrator.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/core/src/tools/orchestrator.rs), [`sandboxing.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/core/src/tools/sandboxing.rs)).

1. 명령을 sandbox 안에서 실행한다.
2. sandbox에 막히면 Codex는 스스로 다시 시도하지 않고, 거부된 결과를 모델에 돌려준다.
3. 모델이 같은 명령에 `sandbox_permissions: "require_escalated"`와 이유를 붙여 다시 요청한다.
4. 사용자에게 승인 창이 뜬다.
5. 승인하면 그 명령은 첫 실행부터 sandbox를 건너뛴다.

소스 주석도 이 요청의 뜻을 그대로 적는다. "`RequireEscalated` normally asks the executor to bypass the sandbox." 승인한 명령은 제한 토큰 없이 에이전트 앱의 권한, 곧 내 계정으로 실행된다. "normally"라는 단서가 붙는 경우도 있다. 정책에 읽기 금지 경로가 있으면 승격해도 sandbox를 벗기지 않는다. 읽기 금지는 sandbox 안에서만 지켜지기 때문이다. 정책이 `never`면 승인 창 없이 거부로 끝난다. 다른 정책에서는 묻는 시점이 다르지만, 승인된 재실행이 sandbox 없이 돈다는 점은 같다.

이제 처음 질문에 답할 수 있다. 승인으로 열린 WSL 안의 `make`가 `/mnt/c/Users/<me>/.ssh`에 쓰려 하면, Linux 쪽에는 막을 규칙이 없다. Windows 쪽은 내 계정의 권한으로 검사하는데, 나는 내 `.ssh`에 쓸 수 있다. 그러니 쓰기는 성공한다. 실제로 WSL 안에서 `test -w /mnt/c/Users/<me>/.ssh`는 쓰기 가능으로 나왔다. WSL의 [보안 모델 문서](https://github.com/microsoft/WSL/blob/6fe0bb5c8b5caa6bc6028202d5923400711172db/doc/docs/technical-documentation/security.md)도 같은 기준을 적는다. WSL 안에서 도는 코드는 WSL을 띄운 Windows 계정과 같은 신뢰 수준으로 다뤄야 하고, 배포판은 Windows 호스트와의 보안 경계가 아니라는 것이다.

## 문을 열면 손에 들어오는 것

승인 하나로 열리는 범위를 정리하면 이렇다.

| 경로 | 내 PC에서 확인한 것 | 의미 |
| --- | --- | --- |
| `/mnt/c` | 읽기·쓰기 마운트 | 내 계정이 쓸 수 있는 Windows 파일 전부(홈, `.ssh`, 시작 프로그램 폴더) |
| interop | 켜짐, `powershell.exe`가 내 계정으로 실행 | Windows 프로그램을 sandbox 없이 실행 |
| `docker` 그룹 | 내 Linux 계정이 소속, Docker Engine 29.8.1 동작 | root급 권한([Docker 문서](https://docs.docker.com/engine/install/linux-postinstall/)). `sudo`와 달리 비밀번호를 묻지 않는다 |
| systemd | `wsl.conf`에 `systemd=true` | 명령이 끝나도 서비스와 백그라운드 프로세스가 남을 수 있다 |

VM 안에서 root가 된다고 Windows 관리자가 되지는 않는다. `/mnt/c`는 여전히 Windows 사용자 권한으로 검사된다. 반대로 Windows 쪽 권한이 크면, VM 안의 일반 사용자도 그만큼 쓸 수 있다.

마지막 줄은 sandbox와 WSL이 다루는 시간 단위가 다르다는 뜻이다. sandbox는 명령 하나를 감싸고, 그 명령이 끝나면 할 일이 끝난다. WSL VM은 명령보다 오래 살고, systemd가 켜져 있으면 그 안에서 띄운 서비스도 남는다. 승인한 명령 하나가 남긴 프로세스는 그 뒤 sandbox 안에서 실행되는 명령과 상관없이 계속 돈다.

## 조건을 바꾸면 달라지는 것

**WSL을 관리자 권한으로 띄웠다면.** 같은 PC, 같은 VM에서 `wsl.exe`를 두 가지 권한으로 띄워 같은 검사를 했다. 하나는 에이전트 앱이 승인한 명령을 실행하는 권한(일반 권한, Medium 무결성 수준)이고, 다른 하나는 관리자 권한 원격 셸(High)이다.

| 확인한 것 | 에이전트 앱 권한(Medium) | 관리자 셸(High) |
| --- | --- | --- |
| `test -w /mnt/c/Windows/System32` | 쓰기 불가 | 쓰기 가능 |
| `test -w /mnt/c/Users/<me>/.ssh` | 쓰기 가능 | 쓰기 가능 |
| interop으로 실행한 `powershell.exe` | Medium | High |
| `mount`로 본 `/mnt/c` | 9p, `rfd=6` | 9p, `rfd=12` |

System32에는 Administrators 그룹의 수정 권한이 있으니, 관리자 셸에서 띄운 쪽만 쓸 수 있는 것이 맞다. 같은 VM인데도 `/mnt/c`는 연결 옵션이 다른 별개의 마운트였다. WSL 소스를 보면 VM 안의 init은 관리자 권한으로 띄운 프로세스와 일반 권한 프로세스에 mount namespace를 따로 둔다([`config.cpp`](https://github.com/microsoft/WSL/blob/6fe0bb5c8b5caa6bc6028202d5923400711172db/src/linux/init/config.cpp#L273-L274)). 그래서 에이전트 앱 권한으로 돈 `wsl.exe`에 열리는 범위는 내 계정의 일반 권한까지다. 앱을 관리자 권한으로 띄웠다면 관리자 권한까지 열린다.

이 분리를 보안 경계로 믿어서는 안 된다. [WSL 보안 모델 문서](https://github.com/microsoft/WSL/blob/6fe0bb5c8b5caa6bc6028202d5923400711172db/doc/docs/technical-documentation/security.md)는 관리자 세션이 VM에 열어 준 자원이 그 VM이 살아 있는 동안 남을 수 있다고 적는다. 판단 기준은 그대로다. WSL에 열리는 권한은 WSL을 누가, 어떤 권한으로 띄웠는가로 정해진다. 에이전트의 sandbox 설정은 여기에 영향을 주지 못한다.

**출구를 줄인다면.** [`wsl.conf`](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)의 `[automount] enabled=false`는 Windows 드라이브 자동 마운트를, `[interop] enabled=false`는 Linux에서 Windows 프로그램을 실행하는 기능을 끈다. 에이전트 전용 Linux 계정을 `docker` 그룹에서 빼면 VM 안에서 root로 가는 길도 하나 줄어든다. 하지만 이렇게 해도 WSL이 sandbox가 되지는 않는다. [WSL 보안 모델 문서](https://github.com/microsoft/WSL/blob/6fe0bb5c8b5caa6bc6028202d5923400711172db/doc/docs/technical-documentation/security.md)는 이 두 설정이 통합 기능을 끌 뿐 격리 수단이 아니라고 적는다. 배포판 안의 root는 이 설정을 다시 바꿀 수도 있다. 그러니 이 설정은 실수로 Windows 파일을 건드리는 일을 줄이는 정도로 보고, 격리가 필요하면 Windows 계정이나 VM을 따로 둬야 한다.

## 승인하기 전에 내 환경에서 확인하기

앞의 표는 내 PC의 결과다. WSL 설정은 배포판과 사용자마다 다르니, 승인하기 전에 자기 환경에서 같은 항목을 확인하는 편이 낫다. 아래 명령은 모두 읽기만 한다. Windows 쪽에서는 sandbox의 쓰기 표식과 배포판의 주인을 본다.

```powershell
# 쓰기 표식 SID가 작업 폴더에만 있고 홈 폴더에는 없는지
icacls C:\path\to\workspace
icacls $env:USERPROFILE

# 지금 계정에 등록된 배포판(HKCU라 계정마다 다르다)
Get-ChildItem HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss |
  ForEach-Object { (Get-ItemProperty $_.PSPath).DistributionName }
```

WSL 안에서는 표의 네 항목을 하나씩 본다.

```bash
mount | grep ' /mnt/c '                       # rw면 Windows 파일에 쓰는 길이 열려 있다
head -n1 /proc/sys/fs/binfmt_misc/WSLInterop*  # enabled면 Windows 프로그램을 실행할 수 있다
id                                            # docker, sudo 그룹 소속
ls -l /var/run/docker.sock                    # 소켓이 있고 docker 그룹이면 root급 권한
grep -A2 '\[boot\]' /etc/wsl.conf             # systemd=true면 명령 뒤에도 서비스가 남는다
powershell.exe -NoProfile -c whoami           # interop으로 실행한 프로그램의 계정
```

출력이 내 PC와 같다면, `wsl.exe` 하나를 승인하는 것은 내 계정의 권한 전체를 맡기는 것과 같다. 이 결과는 WSL을 띄운 셸의 권한에 따라 달라진다. 그러니 에이전트가 WSL을 띄울 때와 같은 권한의 셸에서 확인해야 한다. 에이전트가 일반 권한으로 돈다면, 관리자 셸에서 본 결과는 실제보다 넓다.

## 다음에 같은 선택을 한다면

sandbox가 막은 명령을 승인할지 판단할 때는 "이 명령이 일을 다른 실행 주체에 넘기는가"를 먼저 본다. WSL은 VM에 일을 넘긴다. 같은 구조를 가진 명령은 더 있다. Windows의 `docker`는 Docker 데몬에, `ssh`는 원격 셸에, `schtasks`는 작업 스케줄러 서비스에 일을 넘긴다. 이런 명령은 sandbox가 실제 작업을 볼 수 없으니, 승인을 "이 명령 하나 허용"이 아니라 "넘겨받는 쪽의 권한 전체 허용"으로 읽어야 한다. 이 목록은 같은 원리에서 끌어낸 추론이고, 각각을 sandbox에서 시험하지는 않았다.

나는 이 차이를 확인한 뒤, 에이전트에게 WSL 검사를 맡기는 작업은 처음부터 sandbox 없는 권한으로 돌리기로 했다. 대신 지시서에 쓰기 범위를 적었다. 그 작업의 worktree와 WSL 홈의 캐시만 쓰라는 것이다. 이렇게 하면 경계를 지키는 것은 운영체제가 아니라, 에이전트가 지시를 따르는지다. 그 위험을 받아들일 수 없다면 다른 길을 택해야 한다. 검사 도구를 Windows용으로 작업 폴더 안에 두고 sandbox 안에서 돌리거나, 에이전트 전용 VM이나 PC를 따로 두는 것이다.

## 참고 자료

- OpenAI Codex, [`windows-sandbox-rs/src/token.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/windows-sandbox-rs/src/token.rs), [`cap.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/windows-sandbox-rs/src/cap.rs), [`core/src/tools/orchestrator.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/core/src/tools/orchestrator.rs), [`core/src/tools/sandboxing.rs`](https://github.com/openai/codex/blob/970111f6cb62cc02fe36a82ea7d71b37a2889c97/codex-rs/core/src/tools/sandboxing.rs) (커밋 `970111f`)
- Microsoft Learn, [Restricted Tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/restricted-tokens), [CreateRestrictedToken](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-createrestrictedtoken), [Mandatory Integrity Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)
- Microsoft Learn, [File permissions for WSL](https://learn.microsoft.com/en-us/windows/wsl/file-permissions), [Advanced settings configuration in WSL](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
- Microsoft WSL, [WSL security model](https://github.com/microsoft/WSL/blob/6fe0bb5c8b5caa6bc6028202d5923400711172db/doc/docs/technical-documentation/security.md) (커밋 `6fe0bb5`)
- Docker Docs, [Linux post-installation steps for Docker Engine](https://docs.docker.com/engine/install/linux-postinstall/)
