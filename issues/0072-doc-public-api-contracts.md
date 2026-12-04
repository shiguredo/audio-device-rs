# 公開 API の契約を rustdoc に明記する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/update-public-api-docs
- Polished: 2026-12-05

## 目的

公開 API を rustdoc だけで正しく使えるように、エラー・`None`・スレッド要件・ブロック条件などの契約を明記する。

## 現状

- `src/device.rs` の `AudioDevice::name` / `unique_id`、`AudioDeviceList::enumerate*` に `# Errors` が無い。`AudioDevice::name` / `unique_id` は FFI バックエンドで `Error::NullPointer` を返し得る。`AudioDeviceList::enumerate*` は `Error::DeviceAccessDenied` / `Error::ComInitFailed` を返し得る。0068 の完了後は `Error::BackendUnavailable` / `Error::Timeout` / `Error::ResourceExhausted` も返り得る。
- `src/capture.rs` / `src/playback.rs` の `AudioCapture::new*` / `AudioPlayback::new*` に `# Errors` が無い。WASAPI では `Error::InvalidDeviceId` / `Error::SessionCreateFailed` / `Error::InvalidAudioFormat` / `Error::DeviceNotFound` / `Error::DeviceAccessDenied` / `Error::ComInitFailed` を返し得る。FFI バックエンドでは `Error::InvalidDeviceId` / `Error::SessionCreateFailed` を返し得る。0084 の完了後は FFI バックエンドでも `Error::DeviceNotFound` と、デバイス一覧の取得に失敗した場合の `Error::DeviceAccessDenied` を返し得る。`InvalidAudioFormat` は WASAPI 固有だが、`SessionCreateFailed` は全バックエンドで返り得る。どちらも `AudioCapture::new*` / `AudioPlayback::new*` の rustdoc には無い。README のキャプチャ節と再生節には `SessionCreateFailed` と `InvalidAudioFormat` の記載がある。
- `src/common.rs` の `AudioFrame::as_s16` / `as_f32` と `AudioFrameOwned::as_s16` / `as_f32` の `None` 条件 (フォーマット不一致 / `frames` または `channels` が 0 以下 / 長さ不足 / アライメント不一致 / フレーム数×チャンネル数×サンプルサイズが `usize` で表現できない場合) が doc に無い。
- `device_id` / `unique_id` の契約が不足している。`AudioDevice::unique_id()` の戻り値を `device_id` に渡すこと、同じ方向のデバイスを指定すること、CoreAudio では入出力の 2 エントリが同じ UID を持つことが書かれていない。WASAPI の現行実装では `IMMDevice::GetId()` の文字列化に失敗すると `unwrap_or_default()` により `unique_id()` が空文字列になる。0060 の完了後は `GetId()` に失敗したデバイスを列挙から除外するため、空文字列は通常現れないが、契約としては空文字列を許容する。
- `AudioCaptureSession::stop` / `AudioPlaybackSession::stop` がバックエンドの停止エラーを報告しないこと、`AudioFrame.data` がコールバック実行中だけ有効であること、`PlaybackFrame` の `data` が little-endian であることが書かれていない。`AudioCaptureSession` / `AudioPlaybackSession` を別スレッドへ move した場合に move 先で `initialize_thread()` が必要であることも書かれていない (0070 の範囲)。
- `AudioPlayback::config` がユーザー指定値をそのまま返すこと、実際のサンプルレート・チャンネル数は `sample_rate()` / `channels()` で取得することが書かれていない。`AudioPlayback::new` の doc にはデフォルト値 (再生は 48000 Hz / 2 ch) が無い。README の再生節には 0 以下の値を指定した場合に 48000 Hz / 2 ch になることが記載されている。`AudioPlaybackConfig` の doc には 0 以下の値の扱いがある。
- `AudioDeviceList::enumerate*` と `AudioCapture::start` / `AudioPlayback::start` はバックエンド API の応答待ちでブロックし得るが、rustdoc に記載がない。PulseAudio の start は C ヘッダに「サーバが応答しない場合、無期限にブロックする」とある。PipeWire の start は最大 10 秒待つが、`STREAM_STATE_TIMEOUT_SEC` のコメントにあるとおり厳密な上限ではない。列挙のブロックは C ヘッダにも記載がない。0059 は PulseAudio の start と列挙に約 10 秒のタイムアウトを追加し、0058 は PipeWire の列挙に約 10 秒のタイムアウトを追加する予定である。いずれも rustdoc のブロック条件を変更する。
- `unique_id` の安定性 (再起動・再接続をまたぐ同一性) は、バックエンドの API が保証する範囲を超えて保証されていない。`unique_id` は列挙時の識別子であり、再起動・再接続をまたいで同じ値を返すことをこのライブラリは保証しない。
- `AudioDeviceList::enumerate*` / `AudioCapture::new*` / `AudioPlayback::new*` / `AudioCapture::start` / `AudioPlayback::start` は Windows で `initialize_thread()` を呼んだスレッドで使う必要があるが、各 API の rustdoc にその要件が無い (README の例と `initialize_thread` の doc にはある)。

## 関連 issue

- PipeWire の列挙タイムアウトとセッション開始後の非同期障害: `issues/0058-bug-pipewire-boundary-handling.md`
- PulseAudio の start / 列挙のタイムアウトと非同期障害: `issues/0059-bug-pulseaudio-liveness.md`
- WASAPI の列挙で取得できないデバイスをスキップする: `issues/0060-bug-wasapi-device-and-session-correctness.md`
- コールバック panic 時の契約: `issues/0067-change-callback-panic-contract.md`
- バックエンドのエラーコードを公開エラーへ写像する: `issues/0068-change-backend-error-mapping.md`
- `ThreadGuard` と move 先スレッドの初期化要件: `issues/0070-update-thread-guard-contract.md`
- `AudioDeviceList` のデフォルトデバイス API: `issues/0071-add-default-device-api.md`
- README / docs / `CHANGES.md` の整合: `issues/0073-doc-repository-documentation-consistency.md`
- 音声設定の既定値と `AudioFrame.data` の endian: `issues/0078-update-audio-defaults-and-conversions.md`
- デバイス情報の意味と既定値: `issues/0082-update-device-info-contract.md`
- `PlaybackFrame` のフィールド非公開化: `issues/0083-change-playback-frame-private-fields.md`
- 存在しない `device_id` のエラー統一: `issues/0084-change-device-id-detection-consistency.md`
- CoreAudio の非同期停止後の再開始: `issues/0088-bug-coreaudio-async-stop.md`
- セッション無効化の `error()` と `Error::SessionInvalidated`: `issues/0089-bug-wasapi-device-invalidation.md`

## 設計方針

- 公開 API のうち `Result` を返す `AudioDevice::name` / `unique_id`、`AudioDeviceList::enumerate*`、`AudioCapture::new*` / `AudioPlayback::new*` に `# Errors` を追加し、各バックエンドで返り得る `Error` を列挙する。`AudioDevice::name` / `unique_id` は FFI バックエンドで `Error::NullPointer` を返し、WASAPI では失敗しないことを書く。`AudioDeviceList::enumerate*` は 0068 の完了後、`Error::BackendUnavailable` / `Error::Timeout` / `Error::ResourceExhausted` も返り得るため、その variant を含める。`AudioCapture::start` / `AudioPlayback::start`、`initialize_thread`、`PlaybackFrame::from_s16` / `from_f32` は既に `# Errors` / `# エラー` があるため、内容が実装と一致するか確認する。`AudioCapture::start` / `AudioPlayback::start` の `# Errors` には、0068 の完了後の `Error::BackendUnavailable` / `Error::Timeout` / `Error::ResourceExhausted` も含める。存在しない `device_id` のエラーは 0084 で `Error::DeviceNotFound` に統一される予定なので、0084 の完了後の挙動に合わせる。`AudioCapture::new*` / `AudioPlayback::new*` の `# Errors` はバックエンドごとに異なるため、WASAPI と FFI バックエンドで返り得る `Error` を分けて書く。
- `AudioFrame::as_s16` / `as_f32` と `AudioFrameOwned::as_s16` / `as_f32` に `# 戻り値` 節を追加し、`None` を返す条件 (フォーマット不一致 / `frames` または `channels` が 0 以下 / 長さ不足 / アライメント不一致 / 計算のオーバーフロー) を書く。
- `device_id` は `AudioDevice::unique_id()` が返す値を受け取り、同じ方向のデバイスを指定する。`unique_id` はバックエンド固有の識別子で、空文字列を返す場合がある。空文字列は有効な `device_id` として扱わない。WASAPI の現行実装では `IMMDevice::GetId()` の文字列化に失敗すると `unwrap_or_default()` により空文字列になるが、0060 の完了後はそのデバイスを列挙から除外する。CoreAudio では入出力の 2 エントリが同じ UID を持つため、リスト内で一意ではない。再起動・再接続をまたぐ同一性はバックエンドの保証範囲を超えて保証しない。
- セッション型の doc に、`AudioCaptureSession::stop` / `AudioPlaybackSession::stop` がバックエンドの停止エラーを報告しないこと、`stop` / Drop が実行中のコールバックの完了を待つこと (コールバックが戻らない限り戻らないこと) を書く。`stop` の戻り値は `()` のままとする。コールバック panic と move 先スレッドの初期化要件は 0067 / 0070 の範囲とし、本 issue では重複して詳細を書かず、既に書かれていない場合だけ最小限の記述を追加する。0088 が追加するデバイス取り外し後の再開始要件と、0089 が追加する `error()` の記述を上書きしない。
- コールバックに渡される `AudioFrame` の `data` はコールバック実行中だけ有効であること、`PlaybackFrame` の `data` は little-endian の PCM データであることを書く。0083 の完了後は `PlaybackFrame` のフィールドが非公開になり `data()` アクセサ経由になるため、endian の記述先を `data()` の doc にする。`AudioFrameOwned` は所有データなので寿命の制約はない。`AudioFrame.data` の endian は 0078 の範囲とし、本 issue では重複して書かない。
- `AudioPlayback::config` はユーザー指定値をそのまま返し、実際のサンプルレート・チャンネル数は `sample_rate()` / `channels()` で取得することを書く。`AudioPlayback::new` のデフォルト値は `AudioPlaybackConfig::default()` の値を正本とし、`AudioPlayback::new` から `AudioPlaybackConfig` / `AudioPlaybackConfig::default()` を参照する。0078 の完了後は `AudioPlaybackConfig` の doc が数値を繰り返さず `Default` を参照するため、`AudioPlayback::new` も同じ参照先にする。
- `AudioDeviceList::enumerate*` と `AudioCapture::start` / `AudioPlayback::start` のブロック条件を、実装時点のバックエンド実装に合わせて rustdoc に書く。現行実装では PulseAudio の start は無期限にブロックし得る。PipeWire の start は最大 10 秒待つが厳密な上限ではない。列挙のブロックは PulseAudio / PipeWire で特に注意が必要である。0058 の完了後は PipeWire の列挙、0059 の完了後は PulseAudio の start と列挙が約 10 秒でタイムアウトするため、完了後の挙動に合わせて書き換える。0058 / 0059 が未完了の場合は現行実装に合わせ、完了後にそれぞれの issue で rustdoc を更新する。0068 の完了後はタイムアウトが `Error::Timeout` になる。
- `AudioDeviceList::enumerate*` / `AudioCapture::new*` / `AudioPlayback::new*` / `AudioCapture::start` / `AudioPlayback::start` の rustdoc に、Windows で `initialize_thread()` を呼んだスレッドで使う必要があることを書く。返された `ThreadGuard` の保持期間と drop 順序は 0070 の範囲とし、本 issue では最小限の記述に留める。
- README と rustdoc の二重管理を避けるため、詳細は rustdoc を正本にする。README の使い方の節を rustdoc への参照と最小限の例に整理するかは 0073 と協調し、本 issue では rustdoc と矛盾する README の記述だけを直す。README / `CHANGES.md` の整合は 0073 と重複するため、本 issue では rustdoc の契約を優先する。

## 完了条件

- 公開 API の `Result` / `Option` / panic / ブロック / スレッド要件が rustdoc から読み取れる。panic と move 先スレッドの初期化要件は 0067 / 0070 を正本とし、本 issue ではそれらの issue が未完了の間だけ最小限の記述を追加する。
- `AudioDevice::name` / `unique_id`、`AudioDeviceList::enumerate*`、`AudioCapture::new*` / `AudioPlayback::new*` の `# Errors` に、各バックエンドで返り得る `Error` が列挙されている。`AudioDevice::name` / `unique_id` は FFI バックエンドの `Error::NullPointer` と、WASAPI では失敗しないことを含む。`AudioCapture::new*` / `AudioPlayback::new*` は WASAPI と FFI バックエンドで返り得る `Error` を分けて書く。
- `AudioCapture::start` / `AudioPlayback::start` の `# Errors` が実装と一致し、0068 の完了後は `Error::BackendUnavailable` / `Error::Timeout` / `Error::ResourceExhausted` も含まれている。
- `AudioFrame` / `AudioFrameOwned` の `as_s16` / `as_f32` の `None` 条件が rustdoc に書かれている。
- `device_id` / `unique_id` の契約 (同じ方向、空文字列は有効な `device_id` として扱わないこと、CoreAudio の重複、安定性の限界) が rustdoc に書かれている。
- `AudioCaptureSession::stop` / `AudioPlaybackSession::stop` が停止エラーを報告せず、戻り値が `()` であること、`AudioFrame.data` の寿命、`PlaybackFrame` の `data` (0083 完了後は `data()` アクセサ) の endian が rustdoc に書かれている。
- `AudioPlayback::config` が要求値をそのまま返し、実際の値は `sample_rate()` / `channels()` で取得できることが rustdoc に書かれている。`AudioPlayback::new` のデフォルト値の参照先は `AudioPlaybackConfig::default()` であり、0078 の完了後の `AudioPlaybackConfig` の記述と一致している。
- `AudioDeviceList::enumerate*` / `AudioCapture::start` / `AudioPlayback::start` のブロック条件が実装時点のバックエンド実装と一致し、0058 / 0059 / 0068 の完了後はタイムアウトと `Error::Timeout` を含む。
- Windows で `initialize_thread()` が必要な API の rustdoc にその要件が書かれている。`ThreadGuard` の保持期間と drop 順序は 0070 の範囲とし、本 issue では最小限の記述に留める。
- README と rustdoc の記述が矛盾しない。README の構成変更は 0073 の範囲とし、本 issue では矛盾する記述だけを直す。
- `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` が通る。
