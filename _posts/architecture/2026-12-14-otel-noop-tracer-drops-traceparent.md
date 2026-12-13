---
title: "관측을 끈 서비스에서 traceparent가 사라진 이유"
description: "Collector가 없으면 아무것도 기록하지 않는 Python 관측 래퍼가, 들어온 trace를 다음 서비스로 넘기지 못했다. OpenTelemetry Python API 1.39 이하의 NoOpTracer가 돌려주는 무효 span이 부모를 가리는 과정을 두 버전으로 재현하고, 1.40.0에서 바뀐 동작과 버전을 고정한 프로젝트에서 고친 방법을 정리한다."
categories: [architecture, distributed systems]
tags: [opentelemetry, tracing, python, observability]
date: 2026-12-14
related:
  - slug: ubuntu-latest-playwright-install-failure
    reason: 같은 라이브러리라도 버전에 따라 동작이 달라 판단이 갈린 다른 사례입니다.
  - slug: ai-observability-signals-and-causes
    reason: trace와 로그 같은 관측 신호가 원인 분석에서 어떤 역할을 하는지 넓게 봅니다.
---

여러 서비스가 함께 쓰는 Python 관측 래퍼가 있다. Collector 주소가 비어 있거나 연결에 실패하면, 이 래퍼는 아무것도 기록하지 않는 상태로 뜬다. 설계는 이 상태에서도 들어온 trace를 다음 서비스로 넘기라고 정했다. 관측 데이터를 남기지 않는 서비스가 중간에 끼어도, 앞뒤 서비스의 trace는 하나로 이어져야 하기 때문이다.

그런데 테스트를 써 보니, 기록을 끈 상태에서 나가는 요청에는 `traceparent` 헤더가 아예 없었다. 이 글은 원인을 찾은 과정과, OpenTelemetry(OTel) Python API의 두 버전으로 같은 현상을 재현한 결과를 정리한다. 운영에서 겪은 장애가 아니라 구현을 검증하다 찾은 결함이다.

## trace는 헤더 하나로 이어진다

서비스 A가 B를 부르고 B가 C를 부를 때, 세 서비스의 span을 한 trace로 묶는 것은 W3C `traceparent` 헤더다. 헤더에는 trace ID, 보낸 쪽 span ID, 샘플링 여부가 들어 있다.

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
                 └─ trace ID ─────────────────────┘ └ 부모 span ┘ └ 플래그
```

B가 이 헤더를 C에 넘기지 않으면, C는 새 trace를 시작한다. 한 요청을 끝까지 따라가려던 화면에서 trace가 B에서 끊긴다.

OTel에서 이 전달은 두 단계로 일어난다. 들어온 헤더를 꺼내(extract) Context에 넣고, 나가는 요청을 만들 때 Context의 "지금 span"을 헤더로 쓴다(inject). Context는 지금 span을 하나만 들고 있고, 전파기는 그 span의 SpanContext(trace ID, span ID, 플래그)만 본다.

## 리뷰는 "동작은 맞고 테스트만 없다"고 했다

출발점은 독립 리뷰의 지적이었다. 같은 래퍼의 Go 버전에는 기록을 끈 상태의 전파 테스트가 있는데 Python 버전에는 없다는 것이었다. 리뷰는 OTel API 소스를 근거로 "동작은 맞고 테스트만 없다"고 판단했다.

Go 테스트와 같은 내용으로 Python 테스트를 썼더니 실패했다. 나가는 요청의 헤더에 `traceparent` 키가 없었다.

## 무효 span이 부모를 가린다

래퍼는 기록을 끈 상태에서 OTel API의 `NoOpTracer`를 쓴다. 나가는 HTTP 요청을 감싸는 코드는 span을 하나 열고, 그 span을 Context의 지금 span으로 넣은 뒤 헤더를 쓴다.

프로젝트가 고정한 OTel API 버전의 소스를 직접 읽었다. `NoOpTracer.start_span`은 부모와 상관없이 무효 span(`INVALID_SPAN`)을 돌려줬다. 무효 span의 trace ID와 span ID는 모두 0이다.

순서대로 보면 이렇다.

1. 들어온 헤더에서 꺼낸 부모가 Context의 지금 span 자리에 있다.
2. 나가는 요청을 감싸는 코드가 `start_span`으로 span을 연다. 무효 span이 돌아온다.
3. 그 무효 span이 Context의 지금 span 자리를 덮는다.
4. 전파기는 무효 SpanContext를 보고 "trace 없음"으로 판단해 헤더를 쓰지 않는다.

span을 하나 여는 것만으로 부모가 사라진 것이다. 리뷰가 근거로 읽은 소스는 로컬 패키지 캐시에 있던 것이었고, 프로젝트가 고정한 버전인지는 확인하지 않은 상태였다.

## 명세가 기대하는 동작과 버전별 차이

OTel 명세는 SDK가 없을 때의 API 동작을 따로 정해 두었다. 거의 모든 동작이 아무 일도 하지 않지만, 예외가 하나 있다. API는 부모 Context에 있던 SpanContext를 담은, 기록하지 않는 span을 돌려줘야 한다. 그래야 전파기가 들여온 SpanContext가 자식 span을 거쳐 inject까지 이어진다.

Python API의 `NoOpTracer`는 이 기대와 달랐다가 바뀌었다. 저장소 이력을 따라가 보니 2026-02-12에 병합된 PR #4861이 `start_span`을 고쳤고, 이 변경은 1.40.0 릴리스에 처음 들어갔다.

```python
# 1.39.x까지
def start_span(self, name, context=None, ...):
    return INVALID_SPAN

# 1.40.0부터 (요약)
def start_span(self, name, context=None, ...):
    current_span = get_current_span(context)
    if isinstance(current_span, NonRecordingSpan):
        return current_span
    return NonRecordingSpan(context=current_span.get_span_context())
```

리뷰가 읽은 캐시 소스가 새 버전이었다면 "동작은 맞다"는 판단이 그 버전에서는 옳다. 버전을 고정한 프로젝트에서는 틀렸다.

## 두 버전으로 재현하기

로컬에 있던 opentelemetry-api 1.39.1과 1.46.1로 같은 스크립트를 돌렸다. 들어온 헤더를 꺼내고, `NoOpTracer`로 span을 하나 연 뒤 그 span을 지금 span으로 두고 헤더를 쓴다.

```python
ctx = prop.extract({"traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"})

def outgoing(tracer):
    span = tracer.start_span("call downstream", context=ctx)
    out = {}
    prop.inject(out, context=trace.set_span_in_context(span, ctx))
    return type(span).__name__, span.get_span_context().is_valid, out.get("traceparent", "<없음>")
```

비교를 위해 span을 열지 않고 바로 쓴 경우와, 부모를 유지하는 Tracer로 바꾼 경우도 함께 찍었다.

```text
opentelemetry-api 1.39.1
  span 없이 바로 inject : 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
  NoOpTracer           : NonRecordingSpan False <없음>
  ParentKeepingTracer  : NonRecordingSpan True 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
opentelemetry-api 1.46.1
  span 없이 바로 inject : 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
  NoOpTracer           : NonRecordingSpan True 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
  ParentKeepingTracer  : NonRecordingSpan True 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

1.39.1에서도 span을 열지 않으면 헤더가 나갔다. 부모는 Context에 제대로 있었다. `NoOpTracer`로 span을 여는 순간 헤더가 사라졌다. 무효 span도 타입 이름은 `NonRecordingSpan`이라, 타입만 보고는 구별할 수 없고 `is_valid`가 `False`인 것으로 드러난다. 1.46.1에서는 같은 코드가 헤더를 그대로 넘겼다.

## 고친 곳은 한 군데였다

프로젝트는 1.39보다 낮은 버전에 고정돼 있었다. 버전을 올리는 것도 방법이지만, 다른 의존성과 함께 검토해야 하는 별도 작업이다. 그래서 래퍼 안에서 고쳤다.

래퍼에는 span을 여는 경로가 셋 있었다. 요청 관측기, 직접 span을 여는 함수, 나가는 HTTP 요청을 감싸는 transport다. 셋 모두 같은 함수로 Tracer를 받는다. 기록을 끈 상태일 때 그 함수가 부모를 유지하는 Tracer를 돌려주게 했다.

```python
class ParentKeepingTracer(NoOpTracer):
    """기록은 하지 않고, 부모의 SpanContext를 그대로 담은 span을 돌려준다."""
    def start_span(self, name, context=None, *args, **kwargs):
        return NonRecordingSpan(trace.get_current_span(context).get_span_context())
```

세 경로가 함께 쓰는 한 곳을 고쳤으므로, 로그에 trace ID를 붙이는 경로도 같이 고쳐졌다. 기존 `NoOpTracer`로 되돌리면 새 테스트 두 개가 실패하고, 고친 Tracer로는 통과하는 것을 확인했다. lock 파일과 같은 버전을 설치한 별도 환경에서도 들어온 `traceparent`가 그대로 나가는 것을 봤다. 확인은 로컬까지였고, 배포 전이었다.

들어온 헤더의 샘플링 플래그가 `00`이어도 부모 SpanContext를 그대로 넘기므로 `00`도 그대로 간다. 앞단이 기록하지 않기로 한 결정이 뒤로 이어진다. 앞단의 샘플링 결정을 존중하는 동작이다.

## 이 수정의 경계

`start_as_current_span`은 고치지 않았다. 래퍼 안에서 쓰는 곳이 없어서다. 누군가 기록을 끈 상태에서 이 메서드를 쓰면 같은 문제가 다시 생긴다.

기록을 끈 서비스는 자기 span을 만들지 않는다. 그래서 다음 서비스는 그 앞 서비스의 span을 부모로 본다. trace는 이어지지만, 기록을 끈 서비스의 구간은 trace에 나타나지 않는다.

OTel을 1.40.0 이상으로 올리면 이 Tracer는 지울 수 있다. 새 테스트 두 개는 그때도 남겨, 버전이 바뀌어도 전파가 유지되는지 확인하는 데 쓴다.

리뷰에서 라이브러리 소스를 근거로 들 때, 그 소스는 프로젝트의 lock 파일이 고정한 버전이었는가? 지금 쓰는 관측 래퍼를 Collector 없이 띄우면, 나가는 요청에 `traceparent`가 남아 있는가?

## 참고 자료

- OpenTelemetry Specification, [Behavior of the API in the absence of an installed SDK](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/trace/api.md#behavior-of-the-api-in-the-absence-of-an-installed-sdk).
- open-telemetry/opentelemetry-python, [PR #4861](https://github.com/open-telemetry/opentelemetry-python/pull/4861): `NoOpTracer.start_span`이 부모를 유지하도록 바뀐 변경.
- W3C, [Trace Context](https://www.w3.org/TR/trace-context/): `traceparent` 헤더 형식.
