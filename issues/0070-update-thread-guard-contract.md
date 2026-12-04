# ThreadGuard の契約を must_use とドキュメント、コンパイルテストで守る

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/update-thread-guard-contract
- Polished: 2026-12-05

## 目的

`ThreadGuard` の保持忘れと、`AudioCaptureSession` / `AudioPlaybackSession` を別スレッドへ move した際の初期化要件の抜けを防ぐ。あわせて、`ThreadGuard` をオーディオオブジェクトより先に drop した場合の COM 解放順序をドキュメントで明示する。

## 現状

- `src/runtime.rs` の `ThreadGuard` に `#[must_use]` が無い。`initialize_thread()?;` と書くと戻り値がその場で drop され、`ThreadGuard` が保持する `ComGuard` の `Drop` が `CoUninitialize` を呼ぶため、Windows ではそのスレッドの COM 初期化カウンタが減る。他に `ThreadGuard` を保持していなければ、以降の COM 呼び出しは `CO_E_NOTINITIALIZED` になる。また、`initialize_thread` の doc には `let _guard = ...;` の例が無い。
- `src/runtime.rs` の `ThreadGuard` は `PhantomData<*const ()>` により既に `!Send` / `!Sync` だが、その性質を固定するコンパイルテストが無い。
- `src/capture.rs` / `src/playback.rs` の `AudioCaptureSession` / `AudioPlaybackSession` の doc は「ガードは別のスレッドへ move できる」と述べているが、move 先のスレッドで `initialize_thread()` を呼ぶ必要があることと、返された `ThreadGuard` をセッションの `stop` / `drop` の後まで保持する必要があることは書いていない。Windows では `AudioCaptureSession` / `AudioPlaybackSession` の `Drop` が `AudioCapture::stop_session` / `AudioPlayback::stop_session` を経て `WasapiCaptureImpl::stop` / `WasapiPlaybackImpl::stop` を呼び、`IAudioClient::Stop` などの COM 呼び出しを行う。`tests/session_lifecycle.rs` の `stop_while_callback_blocked` は停止スレッドで `initialize_thread()` を呼び、返されたガードを停止処理の後まで保持している。README の「セッションの開始と停止」の例も move 先で `initialize_thread()` を呼んでいるが、テキストでは必須であることと保持期間が書かれていない。
- `src/runtime.rs` の `initialize_thread` の doc は「返された `ThreadGuard` はスレッドの終了まで保持すること」と述べているが、`AudioCapture` / `AudioPlayback` と、その `Drop` で COM を呼ぶ `AudioCaptureSession` / `AudioPlaybackSession` より先に drop してはいけないことを明示していない。型でも強制していない。

## 関連 issue

- `issues/0072-doc-public-api-contracts.md`: 公開 API の rustdoc 契約。0072 はセッション型の doc に停止エラーや `AudioFrame.data` の寿命などを追加する。move 先スレッドの初期化要件は 0072 が本 issue の範囲と明記しており、本 issue で扱う。セッション型の doc を編集するときは 0072 と重複しないよう、本 issue は `ThreadGuard` の契約と move 先スレッドの初期化要件に限定する。
- `issues/0073-doc-repository-documentation-consistency.md`: README / docs / `CHANGES.md` の整合。0070 が README に追加する move 先スレッドの初期化要件は、0073 の README 整理後も残す。rustdoc を契約の正本とし、README は最小限の説明と例に留める。

## 設計方針

- `src/runtime.rs` の `ThreadGuard` に `#[must_use = "..."]` を付け、`initialize_thread` の doc に `let _guard = initialize_thread()?;` のように名前付きで保持する例を追加する。`let _ = ...;` では即時 drop されるため、`_guard` という名前で保持する例にする。`#[must_use]` のメッセージは、このスレッドで使うオーディオオブジェクトをすべて drop するまでガードを保持する必要があることを英語で説明する。
- `initialize_thread` の doc に、返された `ThreadGuard` は、このガードを取得したスレッドで drop する `AudioCapture` / `AudioPlayback` と、その `Drop` で COM を呼ぶ `AudioCaptureSession` / `AudioPlaybackSession` をすべて drop した後に drop することを明記する。Rust は宣言と逆順に drop するため、doc では `_guard` をオーディオオブジェクトより先に宣言し、オーディオオブジェクトの後に drop されるように書く。型で強制する API 変更は行わない。`AudioCapture` / `AudioPlayback` が `ThreadGuard` を借用すると、`ThreadGuard` が `!Sync` のため `&ThreadGuard` が `!Send` になり、`AudioCapture` / `AudioPlayback` が `!Send` になる。その結果、`&mut AudioCapture` / `&mut AudioPlayback` を保持する `AudioCaptureSession` / `AudioPlaybackSession` も `!Send` になり、セッションガードを別スレッドへ move して停止できなくなるためである。
- `src/capture.rs` / `src/playback.rs` の `AudioCaptureSession` / `AudioPlaybackSession` の doc と README の「セッションの開始と停止」に、Windows で move 先のスレッドでも `initialize_thread()` を呼び、返された `ThreadGuard` をセッションの `stop` / `drop` の後まで保持する必要があることを明記する。README の例は既に move 先で `initialize_thread()` を呼び、ガードを `stop` の後まで保持しているため、例だけでなくテキストでも必須であることを書く。
- `skills/shiguredo-audio-device/SKILL.md` の「スレッド初期化」とセッションガードの記述にも、`ThreadGuard` の drop 順序と move 先スレッドの `initialize_thread()` の要件を反映する。このファイルは公開 API のリファレンスであり、rustdoc / README と矛盾しない状態にする。
- `src/runtime.rs` の `ThreadGuard` の doc に `compile_fail` doctest を追加し、`Send` と `Sync` をそれぞれ要求する関数へ `ThreadGuard` を渡すとコンパイルエラーになることを固定する。既存の `AudioCapture::start` / `AudioPlayback::start` の `compile_fail` doctest と同じ方式で、エラーコード `E0277` を指定する。
- `Drop` から COM を呼ばない設計 (停止専用スレッドへの委譲など) は本 issue では採用しない。現状の Drop 停止を維持し、move 先スレッドの初期化要件を doc で明示する。

## 完了条件

- `initialize_thread()?;` のように結果を捨てると `unused_must_use` 警告が出る。
- `ThreadGuard` の `#[must_use]` メッセージが、このスレッドで使うオーディオオブジェクトをすべて drop するまでガードを保持する必要があることを英語で説明している。
- `initialize_thread` の doc に `let _guard = ...;` で保持する例が追加され、`_guard` をオーディオオブジェクトより先に宣言して後に drop する説明がある。
- `initialize_thread` の doc に、`ThreadGuard` を `AudioCapture` / `AudioPlayback` と `AudioCaptureSession` / `AudioPlaybackSession` より後に drop する要件が書かれている。
- move 先スレッドの初期化要件が `AudioCaptureSession` / `AudioPlaybackSession` の doc と README に書かれている。move 先のスレッドで `initialize_thread()` を呼び、返された `ThreadGuard` をセッションの `stop` / `drop` の後まで保持することを含む。
- README の例が move 先で `initialize_thread()` を呼び、返されたガードを `stop` の後まで保持している。
- `ThreadGuard` が `!Send` / `!Sync` であることが `compile_fail` doctest で固定されている。`Send` と `Sync` のそれぞれについて `E0277` を指定する。
- `skills/shiguredo-audio-device/SKILL.md` の `ThreadGuard` とセッションガードの記述が、rustdoc / README の契約と一致している。
- README と rustdoc の記述が矛盾しない。
- `cargo test --workspace` が通る。
