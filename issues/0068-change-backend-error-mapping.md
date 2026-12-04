# バックエンドのエラーコードを公開エラーへ写像する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/change-backend-error-mapping
- Polished: 2026-12-05

## 目的

C バックエンドが返すエラーコードの情報を公開 API から観測できるようにし、原因切り分けを可能にする。

## 現状

- `FfiCaptureImpl::start` / `FfiPlaybackImpl::start` は戻り値の負値をすべて `Error::SessionStartFailed` にしている。`audio_pipewire.h` の `AudioPipeWireResult` は 12 個の負値コードを定義し「負の値は AudioPipeWireResult に対応する」と契約しているが、Rust からは区別できない。
- `FfiDeviceListImpl::enumerate` は C 側の負の戻り値をすべて `Error::DeviceAccessDenied` にしている。PulseAudio のサーバ未起動 (-3) やメモリ確保失敗 (-2) が同じエラーになる。PipeWire の列挙は -1 (引数不正)、-2 (main loop / context の確保失敗)、-3 (context 接続失敗)、-4 (registry 取得失敗) を返し、-9 (タイムアウト) はセッション開始の `wait_for_stream_ready` だけが返す。
- `build.rs` の bindgen allowlist は変数として `AUDIO_FORMAT_.*` と `AUDIO_DEVICE_TYPE_.*` だけを許可しており、`AudioPipeWireResult` の列挙値は Rust のバインディングに含まれていない。PulseAudio / CoreAudio の C ヘッダにはエラーコード定義自体が無い。
- `Error::DeviceAccessDenied` の Display は "audio access denied" であり、メモリ確保失敗や列挙失敗にも使われるため原因と一致しないケースがある。
- `Error::ComInitFailed` の Display は "thread has incompatible apartment model" に固定されているが、`CO_E_NOTINITIALIZED` にも使われる。
- `FfiCaptureImpl::stop` / `FfiPlaybackImpl::stop` は C の `session_stop` の戻り値を捨てている。公開 API の `AudioCaptureSession::stop` / `AudioPlaybackSession::stop` は戻り値を返さない。

## 関連 issue

- `issues/0058-bug-pipewire-boundary-handling.md`: PipeWire の列挙タイムアウトと core エラーを追加する。本 issue の列挙の写像で `Error::Timeout` / `Error::BackendUnavailable` にする。
- `issues/0059-bug-pulseaudio-liveness.md`: PulseAudio の start と列挙にタイムアウトを追加する。本 issue でタイムアウト専用の戻り値を定義し、`Error::Timeout` に写像する。
- `issues/0072-doc-public-api-contracts.md`: 列挙 API の `# Errors` を整備する。0072 が先に完了している場合は、本 issue でも列挙 API の `# Errors` に新しい variant を追加する。
- `issues/0084-change-device-id-detection-consistency.md`: 存在しない `device_id` を `Error::DeviceNotFound` に統一する。本 issue では `DeviceNotFound` を扱わない。
- `issues/0086-bug-pipewire-enumeration-errors.md`: PipeWire の列挙で `pw_core_sync` / `pw_main_loop_run` / `done_received` の失敗を負の値で返す。本 issue の列挙の写像で扱う。
- `issues/0087-bug-pulse-enumeration-errors.md`: PulseAudio の列挙で `eol < 0` と操作生成の失敗を負の値で返す。本 issue の列挙の写像で扱う。
- `issues/0081-test-remove-device-ffi-test-stubs.md`: `device_ffi` のテストからモック・スタブを除去する。本 issue の写像関数は FFI を呼ばない純粋関数として実装し、直接テストする。

## 設計方針

- `Error` に `BackendUnavailable` / `Timeout` / `ResourceExhausted` を追加する。`Error` は公開 enum であり、variant 追加は後方互換のない変更として `CHANGES.md` の `## develop` に `[CHANGE]` で記載する。
- 対象は `FfiCaptureImpl::start` / `FfiPlaybackImpl::start` / `FfiDeviceListImpl::enumerate` の戻り値とする。`FfiCaptureImpl::new` / `FfiPlaybackImpl::new` の `SessionCreateFailed` と、`stop` の戻り値は本 issue では扱わない。
- `CaptureOps` / `PlaybackOps` / `DeviceOps` にバックエンドごとの写像関数を持たせ、`start` / `enumerate` から呼ぶ。写像関数は FFI を呼ばない純粋関数とし、単体テストから直接呼べるようにする。C の戻り値の意味は各バックエンドのヘッダに定義する。
- `build.rs` の bindgen allowlist に `AudioPipeWireResult` と、追加する PulseAudio / CoreAudio のエラーコード enum を追加する。C 側の実装もヘッダで定義した enum の値を使う。PipeWire の列挙の戻り値は後述の列挙用の定義に従う。
- `audio_pipewire.h` の `AudioPipeWireResult` を次のように写像する。
  - `AUDIO_PIPEWIRE_ERROR_CONTEXT_CONNECT` / `AUDIO_PIPEWIRE_ERROR_CORE` は `Error::BackendUnavailable`
  - `AUDIO_PIPEWIRE_ERROR_TIMEOUT` は `Error::Timeout`
  - `AUDIO_PIPEWIRE_ERROR_THREAD_LOOP_START` / `AUDIO_PIPEWIRE_ERROR_PROPERTIES` / `AUDIO_PIPEWIRE_ERROR_STREAM_CREATE` は `Error::ResourceExhausted`
  - それ以外の負値は `Error::SessionStartFailed`
- PipeWire の列挙は -2 を `Error::ResourceExhausted`、-3 を `Error::BackendUnavailable`、-4 と -1 を `Error::DeviceAccessDenied` に写像する。issue 0058 で追加される列挙タイムアウトは `Error::Timeout`、core エラーは `Error::BackendUnavailable` に写像する。issue 0086 が返す値を含め、-1 / -2 / -3 / -4 / -9 / -12 以外の負値は `Error::DeviceAccessDenied` にフォールバックする。
- `audio_pipewire.h` の `AudioPipeWireResult` はセッション開始用である。列挙の -2 / -4 は `AUDIO_PIPEWIRE_ERROR_THREAD_LOOP_START` / `AUDIO_PIPEWIRE_ERROR_PROPERTIES` とは意味が異なるため、列挙の戻り値は `audio_pipewire_enumerate_devices` のコメントで定義する。列挙の C 実装はその定義に従い、-2 / -4 にセッション開始用の enum の名前を使わない。
- `audio_pulse.h` と `audio_coreaudio.h` に列挙・セッション開始それぞれの戻り値の enum を追加する。PulseAudio の列挙は -2 を `Error::ResourceExhausted`、-3 を `Error::BackendUnavailable`、-4 と -1 を `Error::DeviceAccessDenied` に写像する。issue 0087 が返す値を含め、列挙の写像で定義していない負値は `Error::DeviceAccessDenied` にフォールバックする。PulseAudio の start は -2 を `Error::ResourceExhausted`、-3 を `Error::BackendUnavailable`、-1 / -4 / -5 を `Error::SessionStartFailed` に写像する。CoreAudio は列挙の -2 を `Error::ResourceExhausted`、-1 を `Error::DeviceAccessDenied`、start の -1 を `Error::SessionStartFailed` に写像する。
- 権限不足は C 側が区別しないため、列挙では既存の `Error::DeviceAccessDenied` で表し、start では `Error::SessionStartFailed` にフォールバックする。CoreAudio の start は権限不足とリソース不足を区別できないため、`Error::SessionStartFailed` にフォールバックする。
- `FfiDeviceListImpl::enumerate` の `count < 0` と `count > 0` かつ `devices_ptr` が NULL の場合は、従来どおり `Error::DeviceAccessDenied` にする。
- C 側が新しいコードを追加した場合に備え、写像で定義していない負値は `start` では `Error::SessionStartFailed`、`enumerate` では `Error::DeviceAccessDenied` にフォールバックする。
- PulseAudio の start と列挙のタイムアウト (issue 0059) は `Error::Timeout` に写像する。タイムアウトを他の失敗と区別できるよう、`audio_pulse.h` にタイムアウト専用の戻り値を定義する。0059 が先に実装されている場合は、`audio_pulse.c` のタイムアウト経路が既存の負の値ではなくこの専用の戻り値を返すように変更する。0059 が未実装の場合は、0059 の実装時に同じ専用の戻り値を使う。0059 の完了条件にある `Error::SessionStartFailed` / `Error::DeviceAccessDenied` は、本 issue の完了後は `Error::Timeout` になる。存在しない `device_id` の `Error::DeviceNotFound` への写像は issue 0084 の範囲とし、本 issue では扱わない。
- `Error::DeviceAccessDenied` の Display を "failed to access audio device" に変更し、アクセス拒否以外の列挙失敗にも使える表現にする。`DeviceAccessDenied` の doc コメントも、アクセス拒否に限定しない説明に更新する。`ComInitFailed` の Display を "COM initialization failed" に変更し、HRESULT に依存しない表現にする。
- `audio.h` の共通仕様の「負の値の意味はバックエンド固有」という記述は維持し、負の値の意味が各バックエンドのヘッダで定義されることを明記する。
- `AudioCapture::start` / `AudioPlayback::start` の rustdoc の `# Errors` に新しい variant を追加し、`BackendUnavailable` / `Timeout` / `ResourceExhausted` は macOS / Linux の C バックエンドで返ることを明記する。列挙 API の `# Errors` は issue 0072 で整備する。0072 が先に完了している場合は、列挙 API の `# Errors` にも新しい variant を追加する。
- `skills/shiguredo-audio-device/SKILL.md` のエラー型の節、列挙のエラー、start のエラー、ブロッキングとタイムアウト、既知の制限事項の「エラー原因の区別」を、新しい variant と写像に合わせて更新する。

## 完了条件

- サーバ未起動、タイムアウト、リソース不足が、C 側が区別できる範囲で区別できる。権限不足は C 側が区別しないため、列挙では既存の `Error::DeviceAccessDenied`、start では `Error::SessionStartFailed` で表す。
- `audio_pipewire.h` / `audio_pulse.h` / `audio_coreaudio.h` のエラーコード定義と Rust の変換が一致しており、C の実装がヘッダで定義した値を使っている。PipeWire の列挙は `audio_pipewire.h` の列挙関数のコメントで定義した値を使う。`audio.h` の共通仕様に、負の値がバックエンド固有であり各バックエンドのヘッダで定義されることが記載されている。`audio_pipewire.h` の列挙関数のコメントには、-1 / -2 / -3 / -4 / -9 / -12 の意味が定義されている。
- `CaptureOps` / `PlaybackOps` / `DeviceOps` の写像関数を直接呼ぶ単体テストで、各バックエンドの全戻り値と写像で定義していない負値の写像を確認している。写像関数は FFI を呼ばない純粋関数として実装し、モックやスタブを使わない。
- `Error::DeviceAccessDenied` と `Error::ComInitFailed` の Display が原因に依存しない表現になっており、`DeviceAccessDenied` の doc コメントもアクセス拒否に限定しない説明になっている。
- `AudioCapture::start` / `AudioPlayback::start` の rustdoc の `# Errors` に新しい variant と、それが macOS / Linux の C バックエンドで返ることが記載されている。0072 が先に完了している場合は、列挙 API の `# Errors` にも新しい variant が記載されている。
- `skills/shiguredo-audio-device/SKILL.md` のエラー型の節、列挙のエラー、start のエラー、ブロッキングとタイムアウト、既知の制限事項が、新しい variant と写像に一致している。
- `pbt/tests/prop_error.rs` の `ERROR_SAMPLERS` に新しい variant を追加し、全 variant の Display を検証している。
- `CHANGES.md` の `## develop` に、新しい variant の追加と `DeviceAccessDenied` / `ComInitFailed` の Display の変更を `[CHANGE]` として記載したエントリが追加されている。
- `cargo fmt --all -- --check` / `cargo clippy --workspace --all-targets -- -D warnings` / `cargo test --workspace` が通り、CI の PulseAudio / PipeWire / CoreAudio / WASAPI 構成が成功する。
