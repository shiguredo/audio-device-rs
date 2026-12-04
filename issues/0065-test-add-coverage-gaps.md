# テストカバレッジの不足を解消する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/add-test-coverage-gaps
- Polished: 2026-12-05

## 目的

公開 API と FFI 境界の未検証箇所を洗い出し、リグレッションを検出できるテストを追加する。

## 現状

- `src/capture_ffi.rs` の `frame_callback` には単体テストが 1 件も無い。同じ境界の `playback_callback` には NULL・境界値・変換・無音のテストが 14 件あり、非対称である。`frame_callback` の NULL 引数、`frames <= 0`、`channels <= 0`、未知フォーマット、サイズ計算のオーバーフロー分岐が未検証。サイズ計算のオーバーフロー分岐は、64 bit 環境では `frames` と `channels` が i32 の正の値である限り `usize` の範囲を超えないため到達しない。32 bit 環境でのみ到達する。
- `tests/session_lifecycle.rs` の `wait_for_process` は `recv_timeout` のタイムアウトを無視して続行するため、`start()` が `Ok` を返してもコールバックが一度も来ない実装を検出できない。10 サイクルの再開始テストも最終的な `assert_no_process_after_stop` も、コールバックが 0 回なら自明に通る。macOS のキャプチャはマイクへのアクセス許可が無いため `skip_capture()` でスキップされる。
- `tests/session_lifecycle.rs` の `input_device_count` / `output_device_count` と `tests/test_device_timing.rs` の列挙ヘルパーは件数または空判定しか見ておらず、列挙したデバイスの `device_type()` が期待どおりかを検証していない。WASAPI のフィルタ不具合のような問題を検出できない。CoreAudio は同じ `unique_id` を持つ入力と出力の 2 エントリを返すため、重複の判定は `unique_id` 単独ではなく `(unique_id, device_type)` の組で行う必要がある。
- `sample_rate: 0` / `channels: 0` の既定値クランプを確認するテストが無い。既定値の実装がバックエンドごとに存在するため回帰しやすい。既定値は 48000 Hz、キャプチャ 1 ch、再生 2 ch である。
- `AudioDevice::name()` が `Ok` かつ非空であること、`unique_id()` が `Ok` であること、`Err(Error::NullPointer(...))` 経路が Rust の実機テストで検証されていない。`unique_id()` はバックエンド固有の識別子であり、WASAPI では成功時に空文字列を返し得るため、非空を必須にしない。`Err(Error::NullPointer(...))` は FFI バックエンドの `device_ffi.rs` にのみ存在し、実機で C 側が NULL を返さない限り到達しない。CI の device-test は examples の JSON で名前と ID の非空を確認しているが、これは実機ランナーでの実行時の確認であり、`unique_id()` の契約を非空に限定するものではない。
- README のコード例はコンパイル検証の対象になっていない。examples は `cargo test --workspace` でコンパイルされ、CI の device-test で `device_list` / `device_info` が実行される。

## 設計方針

- `src/capture_ffi.rs` の `#[cfg(test)]` モジュールに、`playback_ffi.rs` と同種のテストを追加する。NULL 引数、`frames <= 0`、`channels <= 0`、未知フォーマット、正常系のデータ長・フィールドを検証する。`frame_callback` は `sample_rate` を検証しないため、`sample_rate <= 0` の拒否テストは追加しない。サイズ計算は private の純粋関数に切り出し、64 bit では `checked_mul` が `Some(期待値)` を返すことを検証する。32 bit では `#[cfg(target_pointer_width = "32")]` のテストで `None` を返すことを検証する。CI は 64 bit のみのため、32 bit のテストはローカルで確認する。
- `tests/session_lifecycle.rs` で、実行されるキャプチャ・再生の各テストについて、最初のサイクルで `start()` 後に 5 秒以内に 1 回以上のコールバックが届くことを必須にし、デバイス 0 件のスキップとコールバック不来を区別する。2 サイクル目以降は既存どおりタイムアウトを許容する。macOS のキャプチャは `skip_capture()` でスキップされるため、再生側でコールバック到着を必須にする。`capture_stop_from_other_thread` / `playback_stop_from_other_thread` は既にコールバック到着を必須にしているため変更しない。
- 列挙検証は `tests/test_device.rs` に新しいテストとして追加し、`AudioDeviceList::enumerate()` / `enumerate_input()` / `enumerate_output()` を直接呼ぶ。`tests/test_device.rs` は他の実機テストと同様に `#![cfg(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi))]` で gate し、デフォルトバックエンドが無い feature 構成でもコンパイルできるようにする。0064 で `tests/test_device_timing.rs` は `tests/device_timing.rs` にリネームされ、列挙ヘルパーは bool を返す形に変更されるが、このテストはそのリネームに依存しない。テストの先頭で `initialize_thread()` を呼び、Windows でも列挙できるようにする。デバイスが 0 件の場合はスキップし、列挙エラーは失敗させる。入力列挙の全件が `AudioDeviceType::Input`、出力列挙の全件が `AudioDeviceType::Output` であることを検証する。全列挙が入力列挙と出力列挙の和集合と一致することを、`(unique_id, device_type)` の組で比較して検証する。CoreAudio で同じ `unique_id` を持つ入力と出力の 2 エントリが返ることは許容する。`unique_id` が空文字列のデバイスは一意な識別子を持たないため、重複判定と集合比較から除外し、全列挙の件数が入力列挙と出力列挙の件数の合計と一致することだけを検証する。
- 既定値クランプの実機テストを、`tests/test_capture.rs` と `tests/test_playback.rs` に追加する。`AudioCaptureConfig { device_id: None, sample_rate: 0, channels: 0 }` / `AudioPlaybackConfig { device_id: None, sample_rate: 0, channels: 0 }` を `AudioCapture::new` / `AudioPlayback::new` に渡し、直後に `sample_rate()` / `channels()` を検証する。キャプチャは 48000 Hz / 1 ch、再生は 48000 Hz / 2 ch になることを確認する。start は不要である。デバイスが無い場合はスキップし、列挙エラーと `new` のエラーは失敗させる。
- デバイス名・ID の実機テストは `tests/test_device.rs` の列挙テストで行う。デバイスが 1 件以上ある場合に限り、`AudioDevice::name()` が `Ok` かつ非空であること、`AudioDevice::unique_id()` が `Ok` であることを検証する。`unique_id()` は WASAPI で空文字列を返し得るため、非空を必須にしない。デバイスが 0 件の場合はスキップする。
- `Err(Error::NullPointer(...))` 経路は `src/device_ffi.rs` の `#[cfg(test)]` でテスト用の `DeviceOps` を使った単体テストとして検証する。`device_name` が NULL を返す場合に `Error::NullPointer("device name")`、`device_unique_id` が NULL を返す場合に `Error::NullPointer("device unique_id")` になることを検証する。テスト用の `DeviceOps` は FFI 関数ポインタを差し替えるスタブであるため、AGENTS.md のモック・スタブ禁止の例外として、0081 の指示に従い `CODEBASE.md` に理由を明文化する。
- README の代表サンプルをコンパイル検証の対象にする。対象は README の「デバイス列挙」「キャプチャ」「再生」の 3 つの完全なコード例とし、「セッションの開始と停止」と「Linux で複数バックエンドを有効にしている場合」の断片は `rust,ignore` にするか、完全な例に書き換える。
- doctest にする場合は、`?` をトップレベルで使っているため `fn main() -> shiguredo_audio_device::Result<()>` で包み、`use` 宣言も `fn main` の中に置く。`enable_default_*` が無い feature 構成では `#[cfg(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi))] fn main() -> shiguredo_audio_device::Result<()>` と `#[cfg(not(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi)))] fn main() {}` の組で gate し、空の `main` にフォールバックしてコンパイルできるようにする。`#![cfg(...)]` だけだと `fn main` が消えて E0601 になるため使わない。実機デバイスが無い CI ランナーで `AudioCapture::new` / `AudioPlayback::new` が失敗しないよう、代表サンプルには `rust,no_run` を付け、コンパイルだけを検証する。
- examples から生成する場合は、README の代表サンプルが examples と一致することをテストで確認する。

## 完了条件

- `frame_callback` の NULL 引数、`frames <= 0`、`channels <= 0`、未知フォーマット、正常系のデータ長・フィールドにテストがある。サイズ計算を純粋関数に切り出し、64 bit では `checked_mul` が `Some(期待値)` を返すこと、32 bit では `#[cfg(target_pointer_width = "32")]` のテストで `None` を返すことを検証している。CI は 64 bit のみのため、32 bit のテストはローカルで確認する。
- コールバックが来ない実装が `session_lifecycle` で失敗する。最初のサイクルで `start()` 後に 5 秒以内に 1 回以上のコールバックが届くことを必須にし、デバイス 0 件のスキップとコールバック不来が区別されている。2 サイクル目以降は既存どおりタイムアウトを許容する。
- `tests/test_device.rs` に、`initialize_thread()` を呼んだうえで `AudioDeviceList::enumerate()` / `enumerate_input()` / `enumerate_output()` を直接列挙するテストがある。`tests/test_device.rs` は `#![cfg(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi))]` で gate されている。デバイスが 0 件の場合はスキップし、列挙エラーは失敗させる。入力列挙の全件が `AudioDeviceType::Input`、出力列挙の全件が `AudioDeviceType::Output` であること、全列挙が入力列挙と出力列挙の和集合と一致することが検証されている。重複は `(unique_id, device_type)` の組で判定し、CoreAudio で同じ `unique_id` を持つ入力と出力の 2 エントリが返ることを許容する。`unique_id` が空文字列のデバイスは重複判定と集合比較から除外し、全列挙の件数が入力列挙と出力列挙の件数の合計と一致することだけを検証する。
- `tests/test_capture.rs` / `tests/test_playback.rs` に、`sample_rate: 0` / `channels: 0` を明示的に渡す実機テストがあり、キャプチャ 48000 Hz / 1 ch、再生 48000 Hz / 2 ch になることが検証されている。デバイスが無い場合はスキップし、列挙エラーと `new` のエラーは失敗させる。
- `tests/test_device.rs` の列挙テストで、デバイスが 1 件以上ある場合に限り、`AudioDevice::name()` が `Ok` かつ非空であること、`AudioDevice::unique_id()` が `Ok` であることが検証されている。`unique_id()` は WASAPI で空文字列を返し得るため、非空を必須にしない。デバイスが 0 件の場合はスキップする。
- `Err(Error::NullPointer(...))` 経路が `src/device_ffi.rs` の単体テストで検証されている。`device_name` が NULL を返す場合に `Error::NullPointer("device name")`、`device_unique_id` が NULL を返す場合に `Error::NullPointer("device unique_id")` になることを検証している。テスト用の `DeviceOps` を使う理由が `CODEBASE.md` にモック・スタブ禁止の例外として明文化されている。
- README の「デバイス列挙」「キャプチャ」「再生」の 3 つの完全なコード例がコンパイル検証の対象になっている。「セッションの開始と停止」と「Linux で複数バックエンドを有効にしている場合」の断片は `rust,ignore` になっているか、完全な例に書き換えられている。
- doctest にする場合、代表サンプルは `rust,no_run` でコンパイルだけを検証し、`enable_default_*` が無い feature 構成では空の `main` にフォールバックしてコンパイルできる。examples から生成する場合は、README の代表サンプルが examples と一致することがテストで確認されている。
- 追加したテストがローカルと CI で通る。
