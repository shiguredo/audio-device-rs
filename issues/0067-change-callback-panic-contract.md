# コールバック panic 時の契約を定義する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/change-callback-panic-contract
- Polished: 2026-12-05

## 目的

利用者コールバックの panic 時の挙動が未定義かつプラットフォーム間で非対称な状態を、最終的な挙動を契約として rustdoc と `CHANGES.md` に明記する。プラットフォーム間の挙動を揃えることは目標とするが、実現できない場合は差異を明示する。

## 現状

- macOS / Linux の `frame_callback` / `playback_callback` は `extern "C" fn` の中で利用者の `FnMut` を直接呼ぶため、panic するとプロセスが abort する。
- WASAPI ではワーカースレッド上で panic するとスレッドだけが終了し、`running` は真のまま残り、`stop()` の `let _ = handle.join()` が panic を捨てるため API からはエラーとして観測できない。取得済みバッファが `ReleaseBuffer` されないままにもなる。キャプチャでは以後のコールバックが呼ばれず、再生は新しいデータが供給されず無音になる。
- `AudioCapture::new*` / `AudioPlayback::new*` の rustdoc には panic 禁止の契約も挙動の記載も無い。
- `skills/shiguredo-audio-device/SKILL.md` の「コールバックの契約」には、macOS / Linux の abort と Windows のワーカースレッド停止が既に書かれているが、公開 rustdoc には無い。
- 過去に FFI 境界での `catch_unwind` 使用がプロジェクトオーナーに許可されず、コード変更を行わずに closed にした経緯がある (`issues/closed/0029-bug-extern-c-callback-panic.md`)。panic を契約として明文化する必要が生じた場合は別途扱うとされていた。

## 設計方針

- `catch_unwind` は採用しない。理由は次の 3 点である。`shiguredo-rust` は `std::panic::catch_unwind` を許可がない限り使わないと定めている。`issues/closed/0029-bug-extern-c-callback-panic.md` でプロジェクトオーナーが FFI 境界での使用を許可しなかった。`skills/shiguredo-audio-device/SKILL.md` の「コールバックの契約」は、既に macOS / Linux の abort と Windows のワーカースレッド停止を契約として書いている。将来 `catch_unwind` を採用する場合は別 issue で扱う。
- macOS / Linux の `frame_callback` / `playback_callback` はコード変更を行わず、panic 時にプロセスが abort する現状の挙動を rustdoc に書く。WASAPI のワーカースレッドも `catch_unwind` を追加せず、panic 時にスレッドが終了する現状の挙動を rustdoc に書く。
- WASAPI の `join()` の `Err` は panic の発生を示す。`stop()` の戻り値は `()` のままとし、`Err` でも `audio_client.Stop()` を呼んでセッションを停止済みとして扱う（現行の `stop()` の動作を変えない）。rustdoc には「コールバックの panic は `stop()` では報告されない」と明記する。
- rustdoc は `AudioCapture::new*` / `AudioPlayback::new*` に panic 禁止の契約と最終的な panic 時の挙動を書き、`AudioCaptureSession::stop` / `AudioPlaybackSession::stop` には panic が報告されないことを書く。`AudioCaptureSession::stop` / `AudioPlaybackSession::stop` の記述では、macOS / Linux ではプロセスが abort するため `stop()` は戻らず、Windows ではワーカースレッドが停止した後に `stop()` が `()` を返すことを区別する。`issues/0072-doc-public-api-contracts.md` と重複する panic の記述は、本 issue ではコールバック panic に限定する。
- `CHANGES.md` の `## develop` の `### misc` に `[UPDATE]` で契約を記載する。挙動を変えないため `[CHANGE]` は使わない。
- rustdoc の記述は `skills/shiguredo-audio-device/SKILL.md` の「コールバックの契約」と矛盾しないようにする。

## 完了条件

- rustdoc と `CHANGES.md` に、`catch_unwind` を採用しない前提での最終的な panic 時の挙動が明記されている。
- rustdoc には、`AudioCapture::new*` / `AudioPlayback::new*` のコールバックについて、panic 禁止の契約と、panic 時の挙動（macOS / Linux はプロセスが abort する。Windows はワーカースレッドが停止し、キャプチャは以後のコールバックが呼ばれず、再生は無音になる）が書かれている。
- `AudioCaptureSession::stop` / `AudioPlaybackSession::stop` の rustdoc には、コールバックの panic が `stop()` では報告されないこと、macOS / Linux では `stop()` が戻らないこと、Windows では `stop()` が `()` を返すことが書かれている。
- `CHANGES.md` の `## develop` の `### misc` に `[UPDATE]` のエントリが追加されている。
- rustdoc の panic の記述が `skills/shiguredo-audio-device/SKILL.md` の「コールバックの契約」と矛盾しない。
- プラットフォーム間の挙動の差異が rustdoc に明示されている。
- `cargo test --workspace` と `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` が通る。
