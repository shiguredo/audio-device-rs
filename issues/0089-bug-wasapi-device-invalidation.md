# WASAPI がデバイス無効化を検出せず無音のまま動作し続ける

- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-wasapi-device-invalidation
- Polished: 2026-11-29

## 目的

USB デバイスの抜去や既定デバイスの変更で WASAPI が恒久的なエラーを返すと、
現在の実装はエラーを捨てて待機ループに戻る。`running` は真のまま、
コールバックは来なくなり、利用者は無音になった理由を取得できない。
恒久的なエラーを検出してワーカーを終了させ、利用者が
`AudioCaptureSession` / `AudioPlaybackSession` から異常を取得できるようにする。

## 現状

`capture_thread_func` は `IAudioCaptureClient::GetNextPacketSize` が
エラーを返すと内側のパケットループを抜けるだけで、10 ms 待機の外側ループに
戻る。`IAudioCaptureClient::GetBuffer` のエラーも同じ経路で内側のループを
抜ける。`playback_thread_func` は `IAudioClient::GetCurrentPadding` と
`IAudioRenderClient::GetBuffer` がエラーを返すと `continue` で同じループを
繰り返す。

USB デバイスの抜去や既定デバイス変更では `AUDCLNT_E_DEVICE_INVALIDATED`、
`AUDCLNT_E_RESOURCES_INVALIDATED`、`AUDCLNT_E_SERVICE_NOT_RUNNING` が
返り続ける。これらは共有モードのキャプチャ・再生では、同じクライアントを
使い続けても解消しない恒久的なエラーとして扱う必要がある。`running` は
真のままなので `stop` を呼ぶまでワーカーは回り続け、コールバックは
呼ばれない。`AudioCaptureSession` / `AudioPlaybackSession` から異常を
取得する API もない。

`WasapiCaptureImpl::stop` / `WasapiPlaybackImpl::stop` は `running` が真の
ときだけ join と `IAudioClient::Stop` を行う。ワーカーが恒久エラーで
`running` を 0 にすると、`stop` は join も `Stop` も行わない。0060 は
`running` が偽でもスレッドが残っていれば join する設計を挙げているが、
まだ実装されていない。

0060 は「パケット処理ループ内の COM 呼び出しは失敗時にそのパケットの処理を
中断する現行の扱いを維持する」としているが、恒久的なエラーの検出と通知は
対象外である。0068 は FFI バックエンドの開始・列挙のエラーコードを公開
エラーへ写像する。WASAPI のワーカーが返す HRESULT は 0068 の対象外である。

## 設計方針

- `IAudioCaptureClient::GetNextPacketSize` /
  `IAudioCaptureClient::GetBuffer` / `IAudioClient::GetCurrentPadding` /
  `IAudioRenderClient::GetBuffer` のエラーを、一時的なエラーと恒久的な
  セッション無効化に分類する
- 恒久的なエラーは `AUDCLNT_E_DEVICE_INVALIDATED`、
  `AUDCLNT_E_RESOURCES_INVALIDATED`、`AUDCLNT_E_SERVICE_NOT_RUNNING` の
  3 つだけとする。これら以外の HRESULT は一時的なエラーとして扱う
- 恒久的なエラーを受けたら、ワーカーは HRESULT を保持してから `running` を
  0 にし、ワーカーを終了する。次のイベント待ちに戻って同じエラーを
  再試行し続けない
- 一時的なエラーでは従来どおりパケット処理を中断し、次のイベントを待つ。
  キャプチャの `GetNextPacketSize` / `GetBuffer` は内側のループを抜け、
  再生の `GetCurrentPadding` / `GetBuffer` は次の待機へ進む
- 恒久エラーの検出はイベント待機のタイムアウトで定期的に HRESULT を
  確認して行う。デバイス無効化ではオーディオエンジンがイベントを通知しない
  場合があり、タイムアウトなしではワーカーが待機したまま HRESULT を
  検出できない。0091 が `INFINITE` を採用する場合でも、0089 の検出のために
  監視用の 100 ms 以上のタイムアウトを残す（0091 の設計方針では、
  タイムアウトを残す場合は 100 ms 以上に延ばすことが許容されている）
- ワーカーが保持する HRESULT は `Arc<AtomicI32>` に置く。`Mutex` は使わない。
  ワーカーは `Ordering::Release` で HRESULT を書き、その後 `Ordering::Release`
  で `running` を 0 にする。取得側は `Ordering::Acquire` で読む。
  `start` は HRESULT を 0 にリセットしてからワーカーを起動する
- 公開 API は `AudioCaptureSession::error()` / `AudioPlaybackSession::error()`
  を追加し、`Option<Error>` を返す。ワーカーが恒久エラーで停止した場合は
  `Some(Error::SessionInvalidated)`、それ以外は `None` を返す。0091 が実装され、
  `WAIT_FAILED` / `WAIT_ABANDONED` でワーカーが停止した場合も、同じ
  `SessionInvalidated` を返す。`start` の失敗は `start` の戻り値で返し、
  `error()` はワーカーの停止だけを表す。一時的なエラーは保持しない
- `Error::SessionInvalidated` を追加する。これは `AUDCLNT_E_DEVICE_INVALIDATED` /
  `AUDCLNT_E_RESOURCES_INVALIDATED` / `AUDCLNT_E_SERVICE_NOT_RUNNING` を
  受けてワーカーが停止したことを表す。`Display` は
  "audio session invalidated" とする。`Error` は網羅的な enum であるため
  variant の追加は後方互換のない変更であり、`CHANGES.md` の `[CHANGE]` に
  記載する
- `stop` の戻り値は `()` のままにする。0067 と 0072 が `stop` の戻り値を
  `()` と定めており、0068 も `stop` を対象外にしている。`Drop` は戻り値を
  返せないため、`stop` を `Result` にしても Drop 経由の停止ではエラーを
  取得できない。セッションが生存している間に `error()` で取得する
- `error()` はすべてのバックエンドで定義する。WASAPI 以外のバックエンドは
  常に `None` を返す。0088 の CoreAudio の再開始契約は変えない
- `error()` はセッションが生存している間だけ取得できる。`stop` / drop 後は
  取得できない。`error()` が `Some(Error::SessionInvalidated)` を返したら、
  セッションを `stop` し、`AudioCapture` / `AudioPlayback` を drop して
  `AudioCapture::new` / `AudioPlayback::new` で作り直してから `start` する。
  同じオブジェクトの `start` は無効になった `IAudioClient` を使うため
  `Error::SessionStartFailed` を返す
- `stop` の join は 0060 の範囲とする。本 issue は `stop` の戻り値と join を
  変更しない。ワーカーは HRESULT の格納と `running` のクリアの後に
  コンテキストとイベントハンドルへアクセスしないため、`stop` が join しなくても
  コンテキストの解放後使用は起きない。0060 が先に実装される場合はその join を
  前提にする
- 0091 は待機方法を変更し、`WAIT_FAILED` / `WAIT_ABANDONED` をワーカー終了に
  する。本 issue の HRESULT の格納を関数に分け、0091 からも同じ経路で
  通知できるようにする。0091 が先に実装される場合は、待機結果の異常も
  同じ `Arc<AtomicI32>` に格納し、0089 の `error()` で通知できるようにする
- `CHANGES.md` の `## develop` に
  `[CHANGE] Error::SessionInvalidated を追加する` と
  `[ADD] AudioCaptureSession::error / AudioPlaybackSession::error を追加する`
  を記載する。rustdoc には `# 戻り値` とセッション無効化後の再作成手順を書く
- `skills/shiguredo-audio-device/SKILL.md` のセッション API 表、
  セッションのライフサイクル、既知の制限事項、エラー表を更新する
- `pbt/tests/prop_error.rs` の `ERROR_SAMPLERS` に
  `Error::SessionInvalidated` を追加する
- 0060 / 0068 / 0091 と同じファイルを変更するため、ブランチの競合に注意する。
  0068 は FFI バックエンドの写像だけを対象とし、本 issue の
  `SessionInvalidated` とは独立に追加できる

## 完了条件

- `AUDCLNT_E_DEVICE_INVALIDATED` / `AUDCLNT_E_RESOURCES_INVALIDATED` /
  `AUDCLNT_E_SERVICE_NOT_RUNNING` を受けたワーカーが、HRESULT を保持して
  `running` を 0 にし、終了する。同じエラーで待機ループを回り続けない
- 一時的な HRESULT では従来どおりパケット処理を中断し、次のイベントを待つ
- イベント待機に監視用のタイムアウトがあり、デバイス無効化を検出できる。
  0091 が `INFINITE` を採用する場合でも 100 ms 以上のタイムアウトを残す
- `AudioCaptureSession::error()` / `AudioPlaybackSession::error()` が、
  恒久エラーで停止した後に `Some(Error::SessionInvalidated)` を返す。
  一時的なエラーだけの場合は `None` を返す。WASAPI 以外は `None` を返す
- `error()` の rustdoc に、セッション生存中だけ取得できること、無効化後は
  セッションを stop して `AudioCapture::new` / `AudioPlayback::new` で
  作り直す必要があること、同じオブジェクトの `start` は
  `Error::SessionStartFailed` を返すことを書く
- `Error::SessionInvalidated` の Display が "audio session invalidated" になり、
  `pbt/tests/prop_error.rs` の `ERROR_SAMPLERS` に追加されている
- `CHANGES.md` の `## develop` に `[CHANGE]` と `[ADD]` のエントリがある
- `skills/shiguredo-audio-device/SKILL.md` が現在の公開 API と一致している
- HRESULT の分類を単体テストで確認する。Windows 実機でデバイスを取り外す
  テストが可能なら実施し、できない場合はコードレビューで HRESULT の分類と
  終了経路を確認する
- `cargo fmt --all -- --check`、
  `cargo clippy --workspace --all-targets -- -D warnings`、
  `cargo test --workspace` が通る。Windows ターゲットでは
  `cargo clippy --target x86_64-pc-windows-msvc` も通る
- `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` が通る
