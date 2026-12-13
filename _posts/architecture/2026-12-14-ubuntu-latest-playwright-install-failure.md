---
title: "코드를 바꾸지 않았는데 Playwright 설치에서 배포가 깨진 이유"
description: "lockfile로 Playwright 버전을 고정했는데도 블로그 배포가 브라우저 설치 단계에서 실패했다. ubuntu-latest가 24.04에서 26.04로 넘어간 것을 실행 기록으로 확인하고, Playwright 1.59.1이 25.10과 처음 보는 배포판에는 24.04 빌드를 대신 쓰면서 26.04에서는 왜 멈추는지 가짜 os-release로 재현한다."
categories: [architecture, operations]
tags: [github-actions, playwright, ci, ubuntu]
date: 2026-12-14
related:
  - slug: git-worktree-runtime-inputs
    reason: 커밋이 같아도 실행에 들어가는 입력이 다를 수 있다는 점을 로컬 worktree 쪽에서 봅니다.
  - slug: macos-signed-binary-inplace-overwrite
    reason: 코드와 상관없이 실행 환경의 규칙 때문에 프로그램이 멈춘 다른 사례입니다.
---

이 블로그에 새 글을 push했는데 배포가 1분도 안 돼 실패했다. 실패한 곳은 글과 상관없는 Playwright 브라우저 설치 단계였다. 커밋은 글 파일 하나와 주제 목록 한 줄만 바꿨고, Playwright 버전은 lockfile에 1.59.1로 고정돼 있었다. 바뀐 것이 없는데 무엇이 깨졌을까?

답은 실행 환경이었다. 이 글은 원인을 찾은 순서와, 같은 판정을 컨테이너에서 재현한 결과를 정리한다. 버전에 기대는 CI를 운영한다면 어디를 고정했고 어디를 고정하지 않았는지 점검하는 데 쓸 수 있다.

## 배포 구조와 첫 증상

블로그는 GitHub Pages로 배포한다. master에 push하면 build job이 Playwright Chromium 설치, lint, build, verify, 실제 브라우저로 화면을 확인하는 검사를 차례로 돌린다. 모두 통과해야 deploy job이 사이트를 갱신한다.

실패한 실행의 로그는 세 줄로 끝났다.

```text
BEWARE: your OS is not officially supported by Playwright; installing dependencies for ubuntu26.04-x64 as a fallback.
Cannot install dependencies for ubuntu26.04-x64 with Playwright 1.59.1!
Error: ERROR: Playwright does not support chromium on ubuntu26.04-x64
```

deploy job은 돌지 않았다. 글은 master에 있는데 사이트에는 없었고, 고치기 전까지는 어떤 push도 배포되지 않는 상태였다.

## 의심을 하나씩 지운 순서

먼저 글 커밋을 의심했다. 하지만 실패는 빌드보다 앞선 설치 단계에서 났고, 커밋은 설치에 영향을 줄 파일을 건드리지 않았다.

다음은 Playwright 버전이다. lockfile은 1.59.1 그대로였고, CI는 `pnpm install --frozen-lockfile`로 lockfile과 다른 버전을 받지 않는다.

남은 것은 실행 환경이었다. 마지막으로 성공한 실행과 이번 실행의 로그 첫머리에는 러너 이미지 정보가 찍힌다.

| 실행 | 날짜 | 러너 이미지 | 결과 |
| --- | --- | --- | --- |
| 마지막 성공 | 2026-11-09 | `ubuntu-24.04` | 설치부터 배포까지 통과 |
| 이번 실패 | 2026-12-08 | `ubuntu-26.04` | Playwright 설치에서 실패 |

workflow는 `runs-on: ubuntu-latest`였다. `ubuntu-latest`는 특정 OS가 아니라, GitHub가 그때 최신 정식 버전으로 지정한 이미지를 가리키는 라벨이다. 지금 runner-images 저장소의 표에는 `ubuntu-latest`가 Ubuntu 26.04 x64로 적혀 있다. 라벨을 옮기기 전에 공지한다는 정책도 같은 문서에 있다. 두 실행 사이에 다른 실행이 없어, 이 저장소의 빌드가 26.04에서 처음 돈 날짜는 모른다.

lockfile은 "무엇을 설치하나"를 고정한다. "어디에서 실행하나"는 고정하지 않는다. 같은 커밋이라도 실행한 날에 따라 다른 OS에서 돌 수 있다.

## Playwright는 OS를 어떻게 판정하나

Playwright는 브라우저 빌드를 OS별로 따로 내려받는다. 그래서 설치하기 전에 지금 OS가 무엇인지 판정하고, 그 이름으로 다운로드 표를 찾는다. 1.59.1의 판정 코드는 `/etc/os-release`의 배포판 이름과 버전을 읽어 Ubuntu 계열을 이렇게 나눈다.

```js
const major = parseInt(distroInfo.version, 10);
if (major < 20) return { hostPlatform: "ubuntu18.04" + archSuffix, ... };
if (major < 22) return { hostPlatform: "ubuntu20.04" + archSuffix, ... };
if (major < 24) return { hostPlatform: "ubuntu22.04" + archSuffix, ... };
if (major < 26) return { hostPlatform: "ubuntu24.04" + archSuffix, ... };
return { hostPlatform: "ubuntu" + distroInfo.version + archSuffix, isOfficiallySupportedPlatform: false };
```

25.10처럼 아는 버전 사이에 있는 Ubuntu는 바로 아래 지원 버전의 빌드를 쓴다. 처음 보는 배포판도 함수 끝에서 `ubuntu24.04`로 떨어진다. 그런데 26 이상은 버전 문자열을 그대로 붙여 `ubuntu26.04`라는 이름을 만든다. 다운로드 표에는 이 이름이 없다. 설치 코드는 내려받을 주소가 하나도 없으면 바로 멈춘다.

```js
const downloadURLs = this._downloadURLs(descriptor);
if (!downloadURLs.length)
  throw new Error(`ERROR: Playwright does not support ${descriptor.name} on ${hostPlatform}`);
```

로그의 첫 줄 "fallback"은 시스템 의존성 설치 쪽 경고다. 이 경로도 `ubuntu26.04`의 의존성 목록이 없어 아무것도 설치하지 못했다. 이름만 보면 대체 경로가 있는 것 같지만, 26.04에서는 대체할 대상이 없다.

## 같은 판정을 재현하기

코드를 읽은 결과가 실제 동작과 같은지 확인했다. 로컬에 있던 `node:22.23.4-alpine` 이미지를 네트워크 없이 띄우고, 저장소의 playwright-core 1.59.1을 읽기 전용으로 붙였다. `/etc/os-release`에는 Ubuntu 버전만 바꾼 가짜 파일을 덮었다. 이 Mac의 컨테이너는 arm64라서 이름 끝이 `-arm64`로 나온다.

```text
=== VERSION_ID=24.04
hostPlatform=ubuntu24.04-arm64 official=true
Downloading Chrome for Testing 147.0.7727.15 (playwright chromium v1217) from https://cdn.playwright.dev/...
Error: getaddrinfo EAI_AGAIN cdn.playwright.dev

=== VERSION_ID=26.04
hostPlatform=ubuntu26.04-arm64 official=false
Failed to install browsers
Error: ERROR: Playwright does not support chromium on ubuntu26.04-arm64
```

24.04는 다운로드 주소를 찾았고, 네트워크가 없어 접속에서 실패했다. 26.04는 네트워크에 닿기도 전에 지원하지 않는다는 오류로 끝났다. CI에서 본 것과 같은 판정이다.

판정만 따로 찍어 보면 차이가 더 분명하다.

| `/etc/os-release` | 판정한 이름 | 공식 지원 | 결과 |
| --- | --- | --- | --- |
| `ubuntu 24.04` | `ubuntu24.04-arm64` | 예 | 24.04 빌드 설치 |
| `ubuntu 25.10` | `ubuntu24.04-arm64` | 아니요 | 24.04 빌드로 대신 설치 |
| `fedora 44` | `ubuntu24.04-arm64` | 아니요 | 24.04 빌드로 대신 설치 |
| `ubuntu 26.04` | `ubuntu26.04-arm64` | 아니요 | 다운로드 주소 없음, 실패 |

공식 지원하지 않는 OS라는 점은 25.10과 26.04가 같다. 결과를 가른 것은 판정 코드가 26 이상을 "아직 모르는 미래 버전"으로 따로 취급한다는 점이다.

새 버전도 확인했다. npm에서 받은 playwright-core 1.65.2에는 `ubuntu26.04` 문자열이 있었고, 지금 Playwright 문서의 시스템 요구 사항에도 Ubuntu 26.04가 있다. 업그레이드하면 이 판정 자체는 풀릴 것으로 보지만, 1.65.2로 CI를 돌려 보지는 않았다.

## 고른 해결과 남긴 것

선택지는 두 가지였다. Playwright를 올려 26.04를 지원하게 하거나, build job의 러너를 마지막으로 성공한 `ubuntu-24.04`로 고정하는 것이다.

업그레이드가 근본 해결이다. 하지만 1.59에서 1.65로 가면 Chromium도 함께 바뀐다. 화면 검사의 렌더링이나 타이밍이 달라질 수 있고, 그 차이를 가리는 데 시간이 든다. 그동안 배포는 계속 막혀 있다. 그래서 먼저 배포를 풀고 업그레이드는 따로 하기로 했다.

```yaml
build:
  # shortcut: Playwright 1.59 cannot install Chromium on ubuntu-26.04; return to ubuntu-latest after upgrading Playwright.
  runs-on: ubuntu-24.04
```

Playwright를 쓰지 않는 deploy job은 `ubuntu-latest`로 두었다. 바꾼 줄 위의 주석에는 이 고정이 우회라는 점과 되돌릴 조건을 적었다. 두 번째 배포는 설치부터 화면 검사, 배포까지 모두 통과했다.

이 고정은 마지막으로 성공한 OS와 라이브러리 조합으로 되돌린 것일 뿐이다. GitHub가 24.04 이미지를 종료하면 build job은 러너를 받지 못하고 다시 멈춘다. 되돌릴 조건은 주석에만 있고 날짜나 이슈로는 남기지 않았다. 그 전에 Playwright 업그레이드와 고정 해제를 한 커밋으로 처리해야 한다.

러너 이미지는 실패 로그에서 가장 먼저 비교할 값이 됐다. 설치는 됐는데 새 OS의 글꼴 차이로 화면 검사만 깨지는 경우라면, 오류가 OS를 말해 주지 않아 찾기 더 어렵다. 그때도 성공한 실행과 실패한 실행의 러너 이미지부터 본다.

지금 운영하는 CI에서 lockfile이 고정하지 않는 입력은 무엇인가? 러너 OS, 설치 스크립트가 내려받는 바이너리, 외부 서비스의 기본값 중 하나가 바뀌었을 때 실패 로그만 보고 알아챌 수 있을까?

## 참고 자료

- actions/runner-images, [Available Images와 Label scheme](https://github.com/actions/runner-images#available-images): `ubuntu-latest`가 가리키는 이미지와 라벨 이동 정책.
- GitHub Docs, [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners).
- Playwright Docs, [Installation의 System requirements](https://playwright.dev/docs/intro#system-requirements): 지원하는 OS 목록.
