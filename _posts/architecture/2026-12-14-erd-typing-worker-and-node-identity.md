---
title: "한 글자 고쳤는데 ERD 노드 200개를 모두 다시 처리한 이유"
description: "DBML 텍스트를 고치면 ERD가 따라 그려지는 앱에서, 테이블 200개 예제의 입력 지연을 줄였다. 메인 스레드가 막힌 시간을 MessageChannel 핑으로 재는 방법, 파서를 Web Worker로 옮기며 번들이 15.7MB가 된 이유, 내용이 같아도 새 객체면 React Flow가 노드를 다시 처리하는 원리, 파서를 바꾸며 조용히 잃은 기능을 정리한다."
categories: [architecture, frontend]
tags: [react-flow, web-worker, performance, dbml]
date: 2026-12-14
related:
  - slug: frontend-async-result-scope-and-generation
    reason: 늦게 도착한 비동기 결과를 버리는 조건을 더 자세히 다룹니다.
  - slug: nested-array-text-quadratic-copy
    reason: 입력 크기보다 구조가 비용을 정한 다른 성능 사례입니다.
---

왼쪽에 DBML 텍스트를 쓰면 오른쪽에 ERD가 따라 그려지는 로컬 앱을 만들고 있다. DBML은 테이블과 관계를 텍스트로 적는 언어이고, 그림은 React Flow로 그린다. 이 앱의 목표 중 하나가 "테이블 200개 예제에서 입력이 눈에 띄게 끊기지 않는다"였다.

재 보니 두 군데가 문제였다. 파싱 한 번이 약 100ms라 메인 스레드에서 돌리면 그동안 키 입력이 밀린다. 파싱을 Web Worker로 옮긴 뒤에도, 열 메모 하나만 고쳐도 메인 스레드가 73ms 막혔다. 두 번째 원인은 파싱 결과가 매번 새 객체라서 React Flow가 노드 200개를 모두 바뀐 것으로 본다는 데 있었다. 이 글은 막힌 시간을 어떻게 쟀고, 무엇을 바꿨고, 그 과정에서 무엇을 잃었는지 정리한다. 앱은 개인 프로젝트이고, 수치는 그 앱에서 잰 값과 이 글을 위해 따로 만든 작은 예제의 값을 나누어 적는다.

## 무엇을 관측했나

입력에서 화면까지의 흐름은 이렇다. 입력이 0.25초 멈추면 텍스트를 파싱하고, 파싱 결과를 앱의 ERD 모델로 바꾸고, 모델에서 React Flow의 노드와 선 목록을 만들어 넘긴다.

테스트 예제는 테이블 200개, 1,800줄, 35KB였다. Node에서 네 번 파싱하니 98ms에서 143ms가 걸렸다. 사람은 반응이 대략 100ms 넘게 밀리면 끊김을 느낀다. 메인 스레드에서 파싱하면 그동안 키 입력 처리가 밀리므로, 파싱을 메인 스레드 밖으로 옮겨야 했다.

## 막힌 시간을 무엇으로 잴까

먼저 측정 방법을 정해야 했다. 처음 쓴 두 방법은 둘 다 믿을 수 없었다.

`requestAnimationFrame`으로 프레임 간격을 재면, 창이 다른 창에 가려졌을 때 브라우저가 콜백을 멈추거나 늦춘다. 앱 창을 띄워 둔 채 다른 창에서 측정 스크립트를 돌리면 이 상태가 된다. React의 `useLayoutEffect`로 재면 7ms가 나왔는데, 이 시점은 React Flow가 내부에서 노드를 처리하기 전이라 너무 작았다.

그래서 메인 스레드에 `MessageChannel` 메시지를 쉬지 않고 보내고, 메시지가 도착한 간격 중 가장 긴 값을 쟀다. 메시지 콜백과 키 입력은 같은 이벤트 루프에서 처리된다. 메인 스레드가 무언가로 막혀 있으면 둘 다 기다린다. 그래서 이 최대 간격이 그 구간에서 키 입력이 최대로 밀릴 수 있는 시간이다.

```js
function measureGap(run) {
  return new Promise((resolve) => {
    const ch = new MessageChannel();
    let last = performance.now(), max = 0, stop = false;
    ch.port1.onmessage = () => {
      const now = performance.now();
      max = Math.max(max, now - last); last = now;
      if (!stop) ch.port2.postMessage(0); else resolve(max);
    };
    ch.port2.postMessage(0);
    run().then(() => setTimeout(() => { stop = true; }, 50));
  });
}
```

이 방법이 정말 메인 스레드의 막힘을 잡는지 작은 예제로 확인했다. 파싱 대신 정해진 시간 동안 CPU를 쓰는 작업을 메인 스레드와 Worker에서 각각 돌리고 최대 간격을 쟀다. 브라우저 탭은 화면에 보이는 상태였고, 같은 측정을 세 번 반복했다.

| CPU 작업 | 메인 스레드에서 | Worker에서 |
| --- | --- | --- |
| 0ms | 0.1~4.8ms | 0.1~0.2ms |
| 30ms | 30.0~35.0ms | 0.1ms |
| 100ms | 100.0ms | 0.2~3.3ms |

메인 스레드에서 돌린 작업은 그 길이만큼 간격을 만들었다. Worker에서 돌린 작업은 메인 스레드의 간격에 거의 나타나지 않았다. 측정 방법이 원하는 것을 잡는다는 확인이다.

## 파싱을 Worker로 옮겼더니 번들이 15.7MB가 됐다

DBML 파서로 `@dbml/core`를 쓰고 있었다. 이것을 Worker에 넣자 Worker 번들이 15.7MB가 됐다. `@dbml/core`는 DBML 외에 SQL 가져오기와 내보내기를 위한 SQL 방언 파서를 함께 싣고 있었다. 13.1.1 기준으로 패키지 안의 ANTLR 생성 파서 폴더만 35.2MB였고, 그 아래에 PostgreSQL, MySQL, SQL Server, Oracle, Snowflake 파서가 있었다.

파싱에 필요한 것은 그중 DBML 컴파일러뿐이었다. `@dbml/core`의 소스를 보니, 쓰고 있던 `parseDBMLToJSONv2`는 내부 패키지 `@dbml/parse`의 `Compiler`를 만들어 결과를 돌려주는 얇은 함수였다.

```js
// @dbml/core 13.1.1의 parseDBMLToJSONv2를 풀어 쓴 것
const layout = new MemoryProjectLayout();
layout.setSource(DEFAULT_ENTRY, text);
const compiler = new Compiler(layout);
// 오류가 있으면 던지고, 없으면
return compiler.parse.rawDb(DEFAULT_ENTRY);
```

Worker가 `@dbml/parse`를 직접 쓰게 바꾸자 번들이 490KB로 줄었다. SQL 가져오기와 내보내기는 다음 단계 기능이라, 그때 `@dbml/core`를 필요할 때만 동적으로 불러오기로 했다.

Worker로 옮기면 결과가 늦게 도착할 수 있다. 요청마다 번호를 붙이고 마지막 번호의 결과만 반영해, 이전 요청의 결과가 나중에 와도 화면을 덮지 않게 했다. Worker가 죽으면 그 요청을 오류로 끝내고 다음 요청에 새로 띄운다.

## 같은 내용인데 새 객체라서 다시 처리했다

파싱이 메인 스레드를 떠나자 다음 병목이 보였다. Worker가 결과를 넘긴 뒤 메인 스레드가 한 번에 가장 오래 막힌 시간을 재니, 열 메모 하나만 고쳐도 73ms였다.

원인은 객체의 동일성이었다. React Flow는 넘겨받은 노드가 이전에 받은 것과 같은 객체이면 내부 노드를 그대로 쓴다. 다른 객체이면 내부 노드를 새로 만들고 위치와 연결점을 다시 계산한다. React Flow의 내부 패키지(`@xyflow/system` 1.0.2)에서 그 부분은 이렇다.

```ts
for (const userNode of nodes) {
  let internalNode = tmpLookup.get(userNode.id);

  if (_options.checkEquality && userNode === internalNode?.internals.userNode) {
    nodeLookup.set(userNode.id, internalNode);
  } else {
    internalNode = { ..._options.defaults, ...userNode, /* 위치, 연결점 등 다시 계산 */ };
    // ...
  }
}
```

비교는 `===`, 즉 같은 객체인지만 본다. 파싱 결과는 매번 새로 만든 객체이므로, 테이블 하나만 바뀌어도 노드 200개와 선 199개가 모두 새 객체로 들어간다. 내용이 같아도 비용은 전부 낸다. React의 `memo`가 객체 props를 값이 아니라 참조로 비교하는 것과 같은 원리다.

그래서 React Flow에 넘기기 전에, 바뀌지 않은 노드는 이전 객체를 그대로 넘기게 했다.

```js
// 같은 id, 같은 내용이면 이전 객체를 그대로 돌려준다.
function keepUnchanged(prev, next, same) {
  const byId = new Map(prev.map((item) => [item.id, item]));
  return next.map((item) => {
    const old = byId.get(item.id);
    return old && same(old, item) ? old : item;
  });
}
```

노드는 위치와 테이블 내용을 JSON으로 바꿔 비교하고, 선은 선 전체를 JSON으로 비교했다. 선택 상태도 유지한다. 이 글을 위해 테이블 200개짜리 입력을 만들어 7번 테이블의 열 메모만 바꿔 돌려 보면, 199개는 이전 객체가 그대로 남고 7번만 새 객체가 된다. 내용이 하나도 바뀌지 않은 입력이면 200개 모두 이전 객체가 남는다.

앱에서 같은 방식으로 다시 쟀다. 열 메모 하나를 고쳤을 때 최장 막힘은 73ms에서 12ms가 됐다(두 번 측정). 열을 추가해 관계 id(`ref-0`, `ref-1`…)가 모두 하나씩 밀리는 경우도 14ms에서 15ms였다. 선 199개가 모두 새 객체가 되는 최악의 경우인데도 감당할 만했다. 앱을 처음 열 때는 97ms에서 106ms가 걸렸다.

## 파서를 바꾸며 잃은 것

`@dbml/core`에서 `@dbml/parse`로 바꾼 일에는 대가가 있었다. 독립 검토가 이것을 찾았다.

DBML에는 여러 테이블이 공유하는 열 묶음을 따로 정의하고 `~이름`으로 끼워 넣는 TablePartial 문법이 있다. `@dbml/core`는 컴파일러 결과에 이 partial을 합쳐 주지만, `@dbml/parse`의 `rawDb`는 partial을 따로 둔다. 그래서 partial을 쓴 테이블은 그 열과 관계가 오류 없이 빠진 채 그려졌다. 내 테스트 예제와 앱의 예제에 partial이 하나도 없어서 놓쳤다.

파싱 결과를 모델로 바꾸는 한 곳에서 partial의 열, 인덱스, 머리글 색, partial 열의 인라인 관계를 합치게 했다. 그리고 "partial로 쓴 관계"와 "테이블에 직접 쓴 관계"가 같은 결과를 내는지 관계 기호 여섯 가지로 비교하는 테스트를 더했다. 앱에서도 partial 예제가 제대로 그려지는 것을 확인했다.

바깥 패키지를 걷어 내고 안쪽 패키지를 직접 쓸 때는, 바깥 패키지가 결과에 무엇을 더 해 주고 있었는지를 먼저 목록으로 만들어야 했다. 오류 없이 빠지는 기능은 그 기능을 쓰는 예제가 없으면 테스트로 잡히지 않는다.

## 이 해결책의 경계

앱에서 잰 값은 모두 창이 다른 창에 가려진 상태에서 잰 것이다. 이 상태에서 글자를 하나씩 연달아 치면 Worker 파싱이 718ms에서 1,068ms로 평소(78ms에서 81ms)보다 7~10배 느려졌고, 최장 막힘도 104ms에서 237ms로 튀었다. 가려진 창의 웹 콘텐츠 프로세스가 CPU를 제한받아 Worker와 메인 스레드가 나눠 쓴 것으로 추정하지만 확인하지는 못했다. 창을 앞에 둔 상태의 연속 입력은 아직 재지 않았다.

비교 비용도 있다. 노드와 선을 JSON으로 바꿔 비교하는 데 한 번에 400번의 직렬화가 들고, 수 ms가 걸린다. `@dbml/parse`는 공개 패키지지만 `@dbml/core`의 내부 부품에 가까워서, 버전을 올릴 때 API가 바뀔 수 있다. 버전을 고정하고 쓰는 곳을 파싱 모듈 하나로 묶었다.

테이블이 2,000개로 늘면 파싱이 1초 가까이 걸릴 것이다. Worker 덕분에 입력은 끊기지 않지만 그림이 1초 늦게 따라온다. 그때는 화면 밖 노드를 그리지 않는 React Flow의 `onlyRenderVisibleElements`를 켜고, 지금 메인 스레드에서 도는 자동 배치 계산도 Worker로 옮겨야 한다.

내용이 같은데 매번 새 객체를 만드는 경로가 지금 쓰는 화면에도 있는가? 파싱이나 API 응답을 그대로 상태에 넣고 있다면, 바뀐 항목 하나에 목록 전체가 다시 처리되고 있을 수 있다.

## 참고 자료

- React Flow 문서, [Performance](https://reactflow.dev/learn/advanced-use/performance).
- xyflow 소스, [packages/system/src/utils/store.ts](https://github.com/xyflow/xyflow/blob/main/packages/system/src/utils/store.ts)의 `adoptUserNodes`.
- DBML 문서, [TablePartial](https://dbml.dbdiagram.io/docs/#tablepartial).
- MDN, [MessageChannel](https://developer.mozilla.org/en-US/docs/Web/API/MessageChannel), [Using Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers), [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame).
