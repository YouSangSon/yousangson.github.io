---
title: "Tauri 앱을 Cmd+Q로 끄면 마지막 입력이 저장되지 않던 이유"
description: "0.5초 뒤 자동 저장하는 Tauri 2 앱에서 창 닫기 버튼은 JS 닫기 처리기를 기다렸지만, Cmd+Q는 닫기 요청 없이 곧바로 끝났다. 수명 이벤트 로그와 tao 소스로 두 종료 경로의 차이를 확인하고, Quit 메뉴를 직접 만들어 저장한 뒤 끝내는 구조와 5초 강제 종료의 세대 번호, 여전히 저장 없이 끝나는 경로를 정리한다."
categories: [projects, architecture]
tags: [tauri, rust, macos, desktop]
date: 2026-12-14
related:
  - slug: macos-signed-binary-inplace-overwrite
    reason: 같은 macOS에서 앱 실행 파일이 예상과 다르게 끝난 다른 사례입니다.
  - slug: node-http-handler-exception-crash
    reason: 처리기가 끝나기 전에 프로세스가 종료되는 문제를 서버 쪽에서 봅니다.
---

입력이 0.5초 멈추면 자동 저장하는 편집 앱이 있다. 마지막 입력 뒤 0.5초 안에 앱이 꺼지면 그 입력은 디스크에 없다. 그래서 앱이 꺼지기 전에 대기 중인 저장을 끝내야 한다. 창 닫기 버튼으로 끄면 이 저장이 끝났다. 그런데 Cmd+Q로 끄면 저장 처리기가 아예 실행되지 않았다.

개인 프로젝트로 만드는 Tauri 2 데스크톱 앱에서 겪은 일이다. ERD와 화이트보드를 오프라인으로 편집하는 1인용 앱이고, 구현 전 위험 점검 단계에서 이 문제를 찾았다. 확인은 macOS의 디버그 앱 번들에서 했고, 쓴 버전은 Tauri 2.12.7과 그 아래의 창 라이브러리 tao 0.37.3이다.

## 무엇을 관측했나

종료 순서를 보려고 프런트엔드 로그와 Rust 쪽의 창·앱 수명 이벤트를 같은 stdout에 시간순으로 찍었다. Rust 쪽에서 본 이벤트는 네 가지다. 창 닫기 요청(`CloseRequested`), 창이 없어짐(`Destroyed`), 앱 종료 요청(`ExitRequested`), 앱 종료(`Exit`)다. 프런트엔드의 닫기 처리기는 1.5초를 기다리는 것으로 저장을 흉내 냈다.

| 끄는 방법 | 로그에 남은 순서 | JS 닫기 처리기 |
| --- | --- | --- |
| 창 닫기 버튼 | `CloseRequested` → 처리기 시작 → 1.5초 뒤 완료 → `Destroyed` → `ExitRequested` → `Exit` | 실행되고 끝까지 기다림 |
| Cmd+Q | `Exit` | 실행되지 않음 |

창 닫기 버튼은 처음에 창을 없애는 단계에서 멈췄다. 창을 없앨 권한(`core:window:allow-destroy`)이 앱 설정에 없다는 오류였다. 권한을 더하자 위 표의 순서대로 끝났다. Tauri 2는 프런트엔드가 쓸 수 있는 창 기능을 권한으로 하나씩 열어 줘야 한다.

Cmd+Q의 로그에는 `Exit` 한 줄만 남았다. 닫기 요청도, 종료 요청도 없었다. 처리기가 기다려 주지 않은 것이 아니라 불리지도 않았다.

## 원인을 가르는 단서: 창 닫기와 앱 종료는 다른 길이다

macOS에서 창 닫기와 앱 종료는 다른 경로다. 닫기 버튼을 누르면 운영체제가 그 창에게 닫아도 되는지 묻는다. Tauri는 이 질문을 `CloseRequested` 이벤트로 프런트엔드에 넘기고, 처리기가 끝날 때까지 기다린다.

Cmd+Q는 기본 메뉴의 Quit 항목이다. Quit은 앱 전체 종료를 요청하고, AppKit은 앱의 델리게이트에게 `applicationShouldTerminate:`로 지금 끝내도 되는지 묻는다. 이 메서드는 종료를 취소하거나, "나중에 답하겠다"고 미룰 수 있다. 저장할 시간을 벌 수 있는 자리는 여기다. 그다음 실제로 끝나기 직전에 `applicationWillTerminate:`가 불린다.

tao의 macOS 델리게이트를 읽어 보니 앞의 메서드가 없었다. 뒤의 메서드에서는 곧바로 앱을 끝낸다.

```rust
#[unsafe(method(applicationWillTerminate:))]
fn application_will_terminate(&self, _: Option<&AnyObject>) {
  trace!("Triggered `applicationWillTerminate`");
  AppState::exit();
  trace!("Completed `applicationWillTerminate`");
}
```

tao 0.37.3과 0.38.0, 그리고 2026년 12월 14일 기준 개발 브랜치 모두 같았다. 종료를 미룰 수 있는 질문 단계가 없으니, 프런트엔드에 저장을 부탁할 틈도 없다. 이 경로에서 `ExitRequested`조차 오지 않은 것은 관찰한 사실이다. 그것이 버그인지 의도된 동작인지는 확인하지 않았다.

같은 길로 들어오는 종료는 Cmd+Q만이 아니다. Dock의 "종료"와 AppleScript의 `quit`도 AppKit의 `terminate:`로 들어온다. 이 중 AppleScript의 `quit`은 뒤의 단계에서 실제로 확인했다.

## 바꾼 부분과 그 이유

종료 순서를 앱이 직접 쥐기로 했다. 기본 메뉴 대신 앱 메뉴를 만들고, `CmdOrCtrl+Q` 단축키를 가진 Quit 항목을 넣었다. 이 항목을 누르면 Rust가 바로 끝내지 않고 프런트엔드에 `flush-and-quit` 이벤트를 보낸다. 프런트엔드가 저장을 마친 뒤 `quit` 명령을 부르면 그때 Rust가 앱을 끝낸다.

프런트엔드가 멈춰 있으면 영원히 꺼지지 않을 수 있다. 그래서 Rust는 이벤트를 보내면서 5초 뒤 강제 종료를 예약한다. 이 예약은 세대 번호로 취소한다.

```rust
fn request_quit<R: Runtime>(app: &AppHandle<R>) {
    let generation = app.state::<QuitRequest>().0.fetch_add(1, Ordering::SeqCst) + 1;
    if app.emit("flush-and-quit", ()).is_err() {
        app.exit(0);  // 이벤트를 보내지 못하면 바로 끝낸다
        return;
    }
    let app = app.clone();
    std::thread::spawn(move || {
        std::thread::sleep(QUIT_FALLBACK);  // 5초
        if app.state::<QuitRequest>().0.load(Ordering::SeqCst) == generation {
            app.exit(0);  // 그사이 아무도 응답하지 않았다
        }
    });
}

#[tauri::command]
fn cancel_quit(request: State<'_, QuitRequest>) {
    request.0.fetch_add(1, Ordering::SeqCst);
}
```

종료를 요청할 때마다 번호가 1 오르고, 5초 뒤의 스레드는 번호가 그대로일 때만 끝낸다. 프런트엔드가 `cancel_quit`을 부르면 번호가 바뀌어 강제 종료가 꺼진다.

취소 여부를 불리언 하나로 표시하면 어떻게 될까? 두 번째 Cmd+Q가 그 값을 다시 "취소 안 됨"으로 돌려놓는다. 첫 번째 요청의 타이머가 그 직후에 깨어나면, 프런트엔드가 두 번째 요청에 응답하기도 전에 앱을 끝낸다. 번호를 쓰면 옛 타이머는 이미 지난 번호를 들고 있으므로 아무것도 하지 않는다.

프런트엔드는 이벤트를 받자마자 응답부터 한다.

```ts
listen("flush-and-quit", async () => {
  await api.cancelQuit();               // 강제 종료를 먼저 끈다
  if (await saveAll()) await api.quit(); // 저장하지 못한 내용이 있으면 끄지 않는다
});
```

처음에는 저장을 마친 뒤에 응답했다. 독립 검토에서 이 순서의 문제가 지적됐다. 큰 폴더 목록을 읽는 작업이 저장 잠금을 쥐고 있으면 저장이 5초를 넘길 수 있고, 그러면 강제 종료가 진행 중인 저장을 끊는다. 지금은 강제 종료가 "프런트엔드가 응답하지 못함"만 뜻한다. 대신 저장이 영원히 멈추면 Cmd+Q로는 앱이 꺼지지 않는다. 같은 검토 뒤에 파일 읽기와 목록 작업도 저장 잠금 밖으로 옮겼다.

저장하지 못한 내용이 있으면 끄지 않는다는 규칙도 이 자리에 있다. 앱 밖에서 같은 파일이 바뀌어 충돌이 나면, 앱은 내 변경을 기억만 하고 디스크에는 쓰지 않는다. 그때 Cmd+Q를 누르면 종료가 취소되고 앱이 남는다.

기본 메뉴를 버리면 함께 사라지는 것이 있다. Edit 메뉴가 없으면 macOS의 WebView에서 Cmd+C와 Cmd+V가 동작하지 않을 수 있다. 실행 취소부터 모두 선택까지의 Edit 항목을 미리 정의된 메뉴 항목으로 같이 넣고, 붙여넣기가 되는지 다시 확인했다.

## 같은 조건으로 다시 확인하기

1.5초 대기로 흉내 낸 저장에서, 직접 만든 Quit의 로그는 `menu quit → flush start → 1.5초 → flush done → quit → Exit` 순서였다. 다음 단계에서는 흉내 대신 실제 파일로 확인했다. 입력하고 곧바로 Cmd+Q나 창 닫기 버튼을 눌러도 마지막 입력이 디스크에 있었다. 충돌로 저장하지 못한 내용이 있는 상태에서 Cmd+Q를 누르면 7초 뒤에도 앱이 살아 있었다.

확인은 이 Mac의 디버그 앱 번들에서 실제 키 입력으로 했다. 배포용 빌드에서는 확인하지 않았다.

## 이 해결책의 경계

AppleScript의 `quit`은 직접 만든 메뉴를 거치지 않으므로 여전히 저장 없이 곧바로 끝난다. Dock의 "종료"도 같은 길이라 같을 것으로 본다. 충돌이 남은 상태에서 AppleScript로 `quit`을 보내자 앱이 바로 꺼졌고, 디스크에는 앱 밖에서 고친 내용만 남았다. 내 입력은 사라졌다. 보통은 대기 중인 자동 저장이 이미 끝나 있으므로, 실제로 잃는 것은 충돌을 해결하지 못한 입력이다. 로그아웃과 재시동도 같은 길로 들어올 것으로 보지만 확인하지 않았다.

이 경로까지 막으려면 tao가 `applicationShouldTerminate:`에서 종료를 미루고, 저장이 끝난 뒤 답하는 구조를 지원해야 한다. 앱 쪽에서 고칠 수 있는 범위를 넘어서 이번에는 다루지 않았다.

창을 여러 개 열게 되면 지금 구조로는 모자란다. 지금은 창 하나에 이벤트를 보낸다. 창마다 저장이 끝났는지 모은 뒤에 끝내야 한다.

메뉴를 직접 관리하는 비용도 남는다. 운영체제가 기본으로 넣어 주던 항목을 앱이 하나씩 챙겨야 한다.

지금 만드는 앱이 꺼지는 길은 몇 가지인가? 그중 저장을 끝낼 때까지 기다려 주는 길은 어느 것인가?

## 참고 자료

- Apple Developer Documentation, [applicationShouldTerminate(_:)](https://developer.apple.com/documentation/appkit/nsapplicationdelegate/applicationshouldterminate(_:)), [NSApplication.TerminateReply](https://developer.apple.com/documentation/appkit/nsapplication/terminatereply).
- tauri-apps/tao, [macOS app delegate 소스](https://github.com/tauri-apps/tao/blob/dev/src/platform_impl/macos/app_delegate.rs).
