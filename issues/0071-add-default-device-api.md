# デフォルトデバイスを取得する API を追加する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/add-default-device-api
- Polished: 2026-12-05

## 目的

`device_id: None` が指すデフォルトデバイスを利用者が確認できるようにする。

## 現状

- `AudioCaptureConfig` / `AudioPlaybackConfig` の `device_id: None` は「デフォルトデバイス」と定義されているが、どのデバイスがデフォルトかを取得する公開 API が無い。
- `AudioDeviceList` にも `AudioDevice` にも、デフォルトを判別する API が無い。列挙結果の順序はデフォルトを表さないため、列挙結果からデフォルトを判別できない。
- 各バックエンドにはデフォルト取得手段があるが、現在の C / Win32 実装は公開していない。
  - WASAPI: `IMMDeviceEnumerator::GetDefaultAudioEndpoint`。`src/device_wasapi.rs` の `get_device_by_id` は `device_id: None` のときに `GetDefaultAudioEndpoint(eCapture/eRender, eConsole)` を使うが、`pub(crate)` で公開 API ではない。`GetDefaultAudioEndpoint` の失敗は `Error::DeviceNotFound` に写像される。
  - CoreAudio: `kAudioHardwarePropertyDefaultInputDevice` / `kAudioHardwarePropertyDefaultOutputDevice`。
  - PulseAudio: `pa_context_get_server_info` の `default_source_name` / `default_sink_name`。
  - PipeWire: metadata の `default.audio.source` / `default.audio.sink`。値は JSON で、`name` フィールドがノード名である。
- 現在の `src/audio_coreaudio.m` / `src/audio_pulse.c` / `src/audio_pipewire.c` は、セッション作成時に `device_id: NULL` を各バックエンドのデフォルト選択に委ねているだけで、デフォルトの `unique_id` を取得して返す関数を持たない。PipeWire は `PW_STREAM_FLAG_AUTOCONNECT` でセッションマネージャに委ね、metadata を直接参照していない。

## 関連 issue

- `issues/0065-test-add-coverage-gaps.md`: `tests/test_device.rs` の列挙テストを追加する。本 issue は同じファイルにデフォルト取得のテストを追加する。0065 が先に実装された場合は 0065 の gate とヘルパーを使う。
- `issues/0062-bug-examples-ci-build-and-error-handling.md`: examples の明示バックエンド構成のビルド。本 issue の完了条件にある `cargo check --workspace --all-targets --no-default-features --features <backend>` は、0062 の完了後に examples を含めて確認する。
- `issues/0072-doc-public-api-contracts.md`: 公開 API の rustdoc 契約。本 issue の新しい API の `# Errors` とブロック条件は 0072 の形式に合わせる。
- `issues/0075-update-ci-feature-matrix.md`: 明示バックエンド構成の CI。本 issue の完了条件にある明示バックエンド構成のコンパイル確認は 0075 の CI で行う。
- `issues/0082-update-device-info-contract.md`: デバイス情報の `channels` / `sample_rate` の意味と既定値。本 issue はデバイス自体がデフォルトかどうかを扱い、0082 の値の既定値フラグとは独立する。
- `issues/0084-change-device-id-detection-consistency.md`: 存在しない `device_id` の検出と `Error::DeviceNotFound` への統一。本 issue の `default_input()` / `default_output()` は `unique_id()` の照合を使うが、`new` のエラー統一は 0084 の範囲とする。

## 設計方針

- デフォルトデバイスを直接取得できる API を優先するため、`AudioDeviceList` に次の 2 メソッドを追加する。この issue では `AudioDevice::is_default()` は追加しない。
  - `pub fn default_input(&self) -> Result<Option<&AudioDevice>>`
  - `pub fn default_output(&self) -> Result<Option<&AudioDevice>>`
- 戻り値の契約:
  - `Ok(Some(device))`: `self.as_slice()` に含まれるデバイスへの参照を返す。`device.device_type()` は要求した方向と一致し、`device.unique_id()` は `Ok` かつ空文字列でない。
  - `Ok(None)`: 次のいずれか。リストが空、バックエンドがデフォルトデバイス無しを返した、デフォルトデバイスがリストに含まれない、デフォルトデバイスの `unique_id` が空文字列、リスト内のデバイスの `unique_id()` が `Err` または空文字列のため照合対象のデバイスが無い。リストが空の場合はバックエンドへ問い合わせず `Ok(None)` を返す。デバイス 0 件かどうかは `AudioDeviceList::is_empty()` で判別できる。
  - `Err`: バックエンドのデフォルト取得処理自体に失敗した。既存の `Error` の範囲で、列挙時と同じ方針で写像する。
- バックエンドが「デフォルトデバイスが無い」を返した場合は `Ok(None)` とし、取得処理自体の失敗だけを `Err` とする。空文字列の `unique_id` もデフォルト無しとして扱う。
- デフォルトの取得は、`device_id: None` のセッション作成で各バックエンドが使うデフォルト選択機構と同じものを参照する。CoreAudio / PulseAudio / WASAPI はセッション作成時と同じデフォルト選択 API を使い、PipeWire はセッションマネージャ (WirePlumber) がデフォルト選択に使う metadata を参照する。セッション作成側はデフォルト選択をバックエンドに委ねているため、ライブラリが選択結果をコード上で保証するものではないが、同じ選択機構に基づくことで一致させる。
- CoreAudio / PulseAudio / PipeWire に、指定した方向のデフォルトデバイスの `unique_id` を返す FFI 関数を追加する。WASAPI は Win32 API を呼び出す。FFI の契約は次のとおりとし、各ヘッダに明記する。
  - `int audio_<backend>_default_device_unique_id(int device_type, char** unique_id)`: 成功時は 0 を返し、`*unique_id` に呼び出し側が解放する文字列を設定する。デフォルトデバイスが無い場合は 0 を返し、`*unique_id` に NULL を設定する。空文字列もデフォルトデバイス無しとして扱う。失敗時は負の値を返す。`device_type` には `AUDIO_DEVICE_TYPE_INPUT` または `AUDIO_DEVICE_TYPE_OUTPUT` を渡す。
  - `void audio_<backend>_free_string(char* string)`: `default_device_unique_id` が返した文字列を解放する。
  - 返した文字列は呼び出し側が `audio_<backend>_free_string` で解放する。NULL はデフォルトデバイスが無いことを表す。
  - `build.rs` の bindgen allowlist は `audio_.*` なので、新しい関数は追加の allowlist 変更なしでバインディングに含まれる。
- `src/device_ffi.rs` の `DeviceOps` にデフォルト `unique_id` 取得関数と文字列解放関数を追加し、`OPS_COREAUDIO` / `OPS_PULSE` / `OPS_PIPEWIRE` を更新する。`src/audio_coreaudio.m` / `src/audio_pulse.c` / `src/audio_pipewire.c` と各ヘッダに実装を追加する。`FfiDeviceListImpl` にデフォルト `unique_id` を取得するメソッドを追加する。戻り値は次のように写像する。
  - 戻り値が 0 以外の場合は `Err(Error::DeviceAccessDenied)`。
  - 戻り値 0 で `*unique_id` が NULL、または空文字列の場合は `Ok(None)`。
  - 戻り値 0 で `*unique_id` が非 NULL かつ空文字列でない場合は `Ok(Some(String))`。
- WASAPI は `src/device_wasapi.rs` の `get_device_by_id(None, device_type)` を再利用し、`IMMDevice::GetId()` で `unique_id` を取得する。戻り値は次のように写像する。
  - `get_device_by_id(None, device_type)` が `Error::DeviceNotFound` を返した場合は、デフォルトデバイスが無いものとして `Ok(None)`。
  - `Error::ComInitFailed` / `Error::DeviceAccessDenied` はそのまま返す。
  - `IMMDevice::GetId()` が失敗した場合は `Err(Error::DeviceAccessDenied)`。
  - `GetId()` が空文字列を返した場合は `Ok(None)`。
- `AudioDeviceList::default_input()` / `default_output()` は、`AudioDeviceListInner` が保持するバックエンド情報 (`FfiDeviceListImpl` の `ops`、または `Wasapi` variant) が示すバックエンドへ問い合わせ、`self.as_slice()` のうち `device_type()` が要求した方向と一致するデバイスを対象に、`unique_id()` を照合する。`unique_id()` が `Err` または空文字列のデバイスは照合対象から除外する。`default-*` feature に依存せず、`AudioDeviceList` が利用できるすべての feature 構成で使える。
- 新しい公開 API には rustdoc を付け、次を書く。
  - `Ok(Some)` / `Ok(None)` / `Err` の条件。
  - 返すのは `AudioDeviceList` に含まれるデバイスだけであり、返した参照は `AudioDeviceList` の生存期間中だけ有効であること。
  - `Ok(Some)` の `device_type()` が要求した方向と一致し、`unique_id()` が空でないこと。
  - `device_id: None` のセッション作成で使われるデフォルトデバイスと同じ選択機構に基づくこと。
  - `initialize_thread()` の要件と、バックエンドの応答待ちでブロックし得ることが既存の列挙 API と同じであること。
  - `# Errors` に、FFI バックエンドの `Error::DeviceAccessDenied`、WASAPI の `Error::ComInitFailed` / `Error::DeviceAccessDenied` を書く。WASAPI のデフォルトデバイス無しは `Error::DeviceNotFound` ではなく `Ok(None)` になることを書く。
- `CHANGES.md` の `## develop` に `[ADD]` エントリを追加する。`AudioDeviceList::default_input()` / `default_output()` を追加する旨を書く。
- `tests/test_device.rs` に、デフォルトバックエンドの `AudioDeviceList::enumerate()` を使うテストを追加する。0065 が先に `tests/test_device.rs` を作成している場合はそのファイルに追加し、無ければ `#![cfg(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi))]` を付けて新規作成する。`initialize_thread()` を呼んでから列挙する。
  - `AudioDeviceList::enumerate()` がエラーを返した場合はテストを失敗させる。
  - 列挙結果が 0 件の場合は、`default_input()` / `default_output()` が `Ok(None)` を返すことを確認する。
  - 入力デバイスが 1 件以上ある場合は `default_input()` を呼ぶ。`Ok(Some(device))` の場合は、`device.device_type()` が `Input` であり、`device.unique_id()` が `Ok` かつ空でなく、`device` が `device_list.as_slice()` の要素であることを確認する。`Ok(None)` の場合は、デフォルトが未設定、または PulseAudio の monitor source のようにデフォルトが列挙対象外であり得るため、その方向の `new` の確認だけをスキップする。`Err` の場合はテストを失敗させる。
  - `Ok(Some)` の場合は、`device_id: None` の `AudioCapture::new` が成功することを確認する。マイク権限などの環境依存の理由で失敗する場合は、この確認だけをスキップする。
  - 出力デバイスが 1 件以上ある場合も同様に `default_output()` を呼ぶ。`Ok(Some(device))` の場合は、`device.device_type()` が `Output` であり、`device.unique_id()` が `Ok` かつ空でなく、`device` が `device_list.as_slice()` の要素であることを確認する。`Ok(None)` の場合は、その方向の `new` の確認だけをスキップする。`Err` の場合はテストを失敗させる。
  - `Ok(Some)` の場合は、`device_id: None` の `AudioPlayback::new` が成功することを確認する。
  - 方向ごとのデバイスが無い場合は、その方向の確認をスキップする。
  - `Ok(None)` を許容する理由: デフォルトが設定されていない環境や、列挙対象外のデフォルトがある環境では、`Ok(None)` が契約どおりの結果になるため。デフォルトが設定された環境では `Ok(Some)` を確認する。
  - `AudioCapture::new` / `AudioPlayback::new` は選択したデバイスを公開しないため、テストで一致を直接確認できない。一致は、同じデフォルト選択 API / metadata を参照することで担保する。

## 完了条件

- デフォルトの入力・出力デバイスを取得できる。`Ok(Some)` の場合は、返した参照が `AudioDeviceList` に含まれるデバイスであり、`device_type()` が要求した方向と一致し、`unique_id()` が空でない。
- `device_id: None` で使われるデバイスと API が返すデバイスが一致する（同じバックエンドのデフォルト選択 API / metadata に基づく）。セッション作成側がデフォルト選択をバックエンドに委ねているため、コード上の同一性ではなく、同じ選択機構の使用で担保する。
- テストで動作を確認できる。デバイスが 0 件の場合は `Ok(None)` を確認する。方向ごとのデバイスが無い場合、またはデフォルトが無い場合は `Ok(None)` を確認してその方向の `new` の確認をスキップする。デフォルトが設定された環境では `Ok(Some)` と返したデバイスの妥当性を確認する。
- 新しい公開 API の rustdoc が追加されている。`Ok(Some)` / `Ok(None)` / `Err` の条件、リスト内のデバイスだけを返すこと、`device_id: None` との一致、`initialize_thread()` とブロック条件、`# Errors` の写像が書かれている。
- C 側の `default_device_unique_id` / `free_string` の戻り値、NULL / 空文字列 / 負の戻り値の意味、返した文字列の解放方法が各ヘッダに明記されている。
- `src/device_ffi.rs` の `DeviceOps` にデフォルト `unique_id` 取得関数と文字列解放関数が追加され、`OPS_*` が更新されている。
- WASAPI の `get_device_by_id(None, device_type)` の `Error::DeviceNotFound` は `Ok(None)` に写像され、`IMMDevice::GetId()` の失敗は `Err(Error::DeviceAccessDenied)`、空文字列は `Ok(None)` になる。
- `unique_id()` が `Err` または空文字列のデバイスは照合対象から除外され、デフォルト側の `unique_id` が空文字列の場合も `Ok(None)` になる。
- `CHANGES.md` の `## develop` に `[ADD]` エントリが追加されている。
- `tests/test_device.rs` は `#![cfg(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi))]` で gate されている。
- `default-*` を有効にしない明示バックエンド構成でも、`AudioDeviceList` と新しい API がコンパイルできる。0075 の CI、または各プラットフォームで `cargo check --workspace --all-targets --no-default-features --features <backend>` を実行して確認する。
- `cargo fmt --all -- --check` / `cargo clippy --workspace --all-targets -- -D warnings` / `cargo test --workspace` が通る。
- `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` が通る。
