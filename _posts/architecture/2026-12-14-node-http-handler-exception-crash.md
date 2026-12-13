---
title: "잘못된 경로 한 줄에 Node 서버가 통째로 내려가는 이유"
description: "Node.js http 서버의 async handler에서 new URL('//')이 던진 예외가 프로세스를 끝내는 과정을 Node 24로 재현한다. 요청 경로를 값으로 실패시키고 한 번만 해석해 라우팅 판단을 맞추는 방법까지 정리한다."
categories: [architecture, http]
tags: [node, http, url, error-handling, security]
date: 2026-12-14
related:
  - slug: multipart-file-and-body-limits
    reason: 요청이 핸들러에 닿기 전에 크기와 형식을 거르는 다른 입력 경계를 함께 봅니다.
  - slug: timeout-unknown-outcome-and-idempotency
    reason: 응답을 받지 못한 클라이언트가 서버 상태를 어떻게 판단해야 하는지 이어서 살펴봅니다.
---

Node.js로 만든 HTTP 서버에 토큰 없이 `GET //` 한 줄을 보냈더니 서버 프로세스가 exit code 1로 끝났다. 인증도, 라우팅도 시작하기 전이었다. 요청 하나의 실패가 프로세스 전체의 종료로 번지는 경로는 생각보다 짧다. Node 서버를 직접 다루거나 프레임워크 없이 경로를 해석하는 코드를 쓴다면, 신뢰할 수 없는 입력을 예외가 아니라 값으로 실패시켜야 하는 이유를 이 사례로 확인할 수 있다.

개인 프로젝트로 만드는 에이전트 기억 저장 서버를 점검하다가 찾은 결함이다. 운영 사고로 이어지기 전에 찾았다. 아래 코드는 같은 구조를 Node.js 24.22로 다시 만든 최소 예제다.

## 무엇을 관측했나

서버는 요청마다 async 함수를 handler로 실행했다. handler의 첫 줄에서 요청 대상을 `new URL()`로 해석해 경로를 얻었고, 그 줄은 `try` 블록 바깥에 있었다.

```js
const server = http.createServer(async (req, res) => {
  const { pathname } = new URL(req.url, 'http://localhost') // try 밖
  try {
    if (pathname === '/ok') return res.end('ok\n')
    res.statusCode = 404
    res.end('not found\n')
  } catch (err) {
    res.statusCode = 500
    res.end('error\n')
  }
})
```

이 서버를 자식 프로세스로 띄웠다. 그리고 raw socket으로 요청을 세 번 보냈다. HTTP 클라이언트 라이브러리는 이런 경로를 미리 정리할 수 있어서, 바이트를 그대로 보냈다.

```text
GET /ok -> HTTP/1.1 200 OK
GET //  -> (연결이 응답 없이 닫힘)
GET /ok -> error ECONNREFUSED
server: { code: 1, sig: null }
stderr: TypeError: Invalid URL
```

두 번째 요청이 응답도 받지 못한 채 연결을 잃었고, 세 번째 요청은 접속 자체가 거부됐다. 서버가 이미 종료됐기 때문이다.

## 원인 하나: `//`는 경로가 아니라 주소로 읽힌다

HTTP 요청의 대상(request-target)은 보통 `/`로 시작하는 경로다. HTTP 문법에서 경로는 `/`와 세그먼트의 반복이라 빈 세그먼트도 허용된다. 그래서 `GET //`는 문법상 이상한 요청이 아니다.

반면 `new URL(input, base)`의 첫 인자는 WHATWG URL 표준의 **상대 URL**로 해석된다. `//`로 시작하는 상대 URL은 scheme만 생략하고 host를 적은 주소, 흔히 말하는 protocol-relative URL이다. 같은 문자열이 HTTP에서는 경로인데 URL 파서에게는 주소가 된다.

```text
new URL('//', base)          -> ERR_INVALID_URL (host가 비어 있음)
new URL('//x/metrics', base) -> host=x, pathname=/metrics
new URL('/..//', base)       -> host=localhost, pathname=//
```

첫 줄이 이번 종료를 일으킨 예외다. 둘째 줄은 예외 없이 더 조용한 문제를 보여 준다. 클라이언트가 보낸 경로는 `//x/metrics`인데 서버는 `/metrics`로 라우팅한다. 실제 프로젝트에서도 `//x/metrics`가 metrics 응답 200을 받았다. 셋째 줄은 해석을 두 번 할 때의 위험이다. `/..//`는 첫 해석에서 `..`가 풀려 `//`가 된다. 이 결과를 다른 함수가 다시 `new URL()`에 넣으면 첫 줄과 같은 예외가 난다. 실제 코드에도 이미 해석한 경로를 OAuth 메타데이터 경로 판단에서 한 번 더 해석하는 함수가 있었다.

## 원인 둘: Node `http`는 handler의 실패를 잡아 주지 않는다

예외가 났다고 프로세스가 꼭 죽을 필요는 없다. 죽은 이유는 이 예외를 받을 곳이 없었기 때문이다.

`http.createServer`에 넘긴 함수는 `request` 이벤트의 리스너다. Node는 리스너가 돌려준 값을 쓰지 않으므로 async 함수가 돌려준 Promise를 아무도 기다리지 않는다. 그 Promise가 거부되면 처리되지 않은 거부(unhandled rejection)가 된다. Node 공식 문서에 따르면 v15부터 기본 모드가 `throw`로 바뀌었다. `unhandledRejection` 훅이 없으면 거부가 잡히지 않은 예외(uncaught exception)로 올라가고, 프로세스는 종료된다.

그렇다면 동기 handler였다면 괜찮았을까. 같은 서버에서 `async`만 지우고 다시 보냈다.

```text
동기 handler에서 GET // -> 연결이 응답 없이 닫힘, server exit code 1
```

결과는 같았다. 동기 리스너에서 던진 예외도 이벤트를 발생시킨 Node 내부 코드를 거슬러 올라가 잡히지 않은 예외가 된다. Node의 `http` 모듈에는 요청 하나의 실패를 그 요청 안에 가두는 경계가 없다. async 여부는 종료가 어떤 경로로 나는지만 바꾼다. 요청 단위로 오류를 가두는 일은 애플리케이션이나 프레임워크가 해야 한다. 프레임워크마다 동기 예외와 거부된 Promise를 잡는 범위가 다르니, 쓰는 버전의 오류 처리 문서를 확인해야 한다.

## 종료를 막는 설정은 해결이 아니다

`--unhandled-rejections=warn`으로 바꾸면 프로세스는 살아남는다. 같은 요청을 다시 보냈다.

```text
GET /ok -> HTTP/1.1 200 OK
GET //  -> (3초 동안 응답 없음)
GET /ok -> HTTP/1.1 200 OK
stderr: UnhandledPromiseRejectionWarning: TypeError: Invalid URL
```

서버는 계속 응답하지만 `GET //`는 응답을 받지 못하고 매달린다. handler가 응답을 쓰기 전에 끝났기 때문이다. 이런 요청이 쌓이면 연결과 메모리를 붙잡는다. 프로세스 종료는 증상이고, 원인은 응답을 책임질 코드가 실패를 놓친 데 있다.

Node에는 이 거부를 서버가 받게 하는 선택 옵션도 있다. `events.captureRejections`를 켜면 async 리스너가 거부한 Promise를 이벤트 발생기 쪽에서 받는다. v17.4부터 실험 기능에서 벗어났다. 서버를 만들기 전에 켜고 다시 시험했다.

```js
import { EventEmitter } from 'node:events'
EventEmitter.captureRejections = true // 이후에 만드는 EventEmitter에 적용
```

```text
async handler: GET // -> HTTP/1.1 500 Internal Server Error, 서버 유지, stderr 없음
동기 handler:  GET // -> 연결이 응답 없이 닫힘, server exit code 1
```

async handler에서는 `http` 서버가 거부를 받아 500으로 답했고 프로세스도 살았다. 하지만 이 옵션은 Promise 거부만 다룬다. 동기 handler의 예외는 여전히 프로세스를 끝냈다. 오류 로그도 남지 않았고, 잘못된 요청을 보낸 클라이언트가 서버 결함을 뜻하는 500을 받았다. 마지막 안전망으로는 쓸 수 있어도 입력 검증을 대신하지는 못한다.

## 바꾼 부분: 해석은 한 번, 실패는 값으로

수정의 핵심은 요청 대상을 해석하는 함수를 하나로 모으는 것이다. 이 함수는 예외를 던지지 않고 실패하면 `null`을 돌려준다.

```js
// 신뢰 경계의 입력은 예외 대신 값으로 실패시킨다.
function parseRequestPath(target) {
  if (/^[/\\]{2}/.test(target)) return null
  try {
    return new URL(target, 'http://localhost').pathname
  } catch {
    return null
  }
}

const server = http.createServer(async (req, res) => {
  const pathname = parseRequestPath(req.url ?? '')
  if (pathname === null) {
    res.statusCode = 400
    return res.end('invalid request target\n')
  }
  // 이후 인증·라우팅·metrics 이름은 모두 이 pathname 하나를 쓴다
})
```

`//`나 `/\`로 시작하는 대상은 URL 파서에 넣기 전에 거른다. 백슬래시도 포함한 이유는 WHATWG URL 파서가 `http:` 같은 특수 scheme에서 `\`를 `/`처럼 다루기 때문이다. 파서가 거절하는 다른 입력도 `catch`에서 `null`이 된다. `null`이면 인증 전에 400을 보낸다. 실제 프로젝트에서는 기존 오류 응답 형식을 그대로 쓰고, metrics의 경로 이름표를 `unknown`으로 남겼다.

같은 서버에 다시 보낸 결과다.

```text
GET /ok -> HTTP/1.1 200 OK
GET //  -> HTTP/1.1 400 Bad Request
GET /ok -> HTTP/1.1 200 OK
server: 아직 실행 중
```

해석을 한 번으로 줄인 데에는 또 다른 이유가 있다. 앞의 `/..//`처럼 해석할 때마다 결과가 달라질 수 있는 입력에서, 라우터·인증·metrics가 서로 다른 경로를 보면 판단이 어긋난다. 실제 코드에서는 다시 해석하던 구조 때문에 인증 없이 보낸 `/..//<임의 문자열>/...` 요청이 metrics 이름표 종류를 호출자 마음대로 늘릴 수 있었다. 해석 결과 하나를 모든 판단에 넘기자 이 문제도 함께 사라졌다.

검토한 다른 방법은 기준 주소를 문자열로 이어 붙이는 것이었다. `new URL('http://localhost' + req.url)`은 `//`를 경로로 읽는다. `//x/metrics`도 `/metrics`로 바뀌지 않고 원래 경로로 남는다. 하지만 절대 형식의 요청 대상(`GET http://x/a`)을 넣으면 host가 `localhosthttp`, 경로가 `//x/a`로 해석된다. 이 서버에는 `//`로 시작하는 정상 경로가 없었으므로, 입구에서 400으로 거절하는 쪽이 더 단순했다.

## 같은 조건으로 다시 확인하기

실제 프로젝트에서는 실제 서버를 자식 프로세스로 띄우고 raw socket으로 요청을 보내는 회귀 테스트를 먼저 썼다. 추가한 7개 테스트가 수정 전에는 모두 실패했다. 2개는 시간 초과, 1개는 401, 3개는 200, 1개는 해석 실패였다. 수정 뒤에는 이 테스트를 포함한 패키지 전체 테스트 2,917건이 통과했다. 이 확인은 로컬 검사까지이며, 배포 환경에서 관측한 결과는 아니다.

테스트를 HTTP 클라이언트 라이브러리가 아니라 raw socket으로 쓴 이유가 있다. 클라이언트가 경로를 정규화하면 서버는 문제의 바이트를 받지 못하고 테스트가 거짓으로 통과한다. 입력 경계를 시험할 때는 공격자가 보낼 수 있는 바이트를 그대로 보내야 한다.

## 이 해결책의 경계

이 수정이 막는 것은 요청 대상 해석에서 시작하는 종료와 라우팅 불일치다. handler의 다른 부분에서 예외가 나면 여전히 같은 경로로 프로세스가 끝날 수 있다. 그래서 두 가지를 함께 본다.

- 신뢰 경계의 해석 함수는 예외 대신 값을 돌려준다. 요청 경로, 헤더, 쿼리, 본문처럼 클라이언트가 정하는 입력을 해석하는 곳이 대상이다. 호출하는 쪽은 실패 값을 처리해야만 다음 단계로 갈 수 있다.
- handler 전체를 감싸는 마지막 경계를 둔다. 예상하지 못한 예외라도 그 요청에 500을 보내고 로그를 남긴 뒤 연결을 닫게 한다. 이 경계는 해석 함수의 실패 처리를 대신하지 않는다. 400으로 답해야 할 잘못된 요청과 서버 결함인 500을 구분할 수 없게 되기 때문이다.

같은 입력을 여러 곳에서 다시 해석하는 코드가 보이면 결과 하나를 넘기도록 바꾼다. 해석할 때마다 결과가 같다는 보장이 없는 입력에서는, 해석 횟수가 곧 판단이 어긋날 수 있는 자리의 수다.

## 참고 자료

- [Node.js CLI — `--unhandled-rejections`](https://nodejs.org/api/cli.html#--unhandled-rejectionsmode): v15의 기본값 변경과 각 모드의 동작
- [Node.js HTTP — `http.createServer`](https://nodejs.org/api/http.html#httpcreateserveroptions-requestlistener)
- [WHATWG URL Standard](https://url.spec.whatwg.org/): 상대 URL과 특수 scheme의 백슬래시 처리
- [RFC 9112 — HTTP/1.1 request-target](https://www.rfc-editor.org/rfc/rfc9112#section-3.2)
