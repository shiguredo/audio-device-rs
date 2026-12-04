# テストの構成とテストコードの品質を整理する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/refactor-test-organization-and-hygiene
- Polished: 2026-12-05

## 目的

テストファイルの命名・分割・重複・誤解を招くテスト名を整理し、テストコードの保守性を上げる。

## 現状

- `tests/test_device_timing.rs` は対応する `src/device_timing.rs` が存在しない横断テストなのに `test_` プレフィックスを持ち、`tests/session_lifecycle.rs` と扱いが不統一である。
- `tests/test_device_timing.rs` は 576 行で `mod` 分割が無く、デバイス不要の純粋関数テスト (`estimate_frame_rate` / `is_measurement_sufficient` など) が `#![cfg(enable_default_*)]` に巻き込まれている。`--no-default-features` や明示バックエンドのみの構成ではコンパイルされず、純粋関数のテストが実行されない。
- `DEVICE_TEST_LOCK` はテストが panic すると poisoned になり、もう一方のテストが原因と無関係なメッセージで失敗する。
- `tests/test_device_timing.rs` の `enumerate_input_devices` / `enumerate_output_devices` は空判定のためだけに `AudioDeviceList` を返し、呼び出し側が即 `drop` している。
- `tests/test_capture.rs` と `tests/test_playback.rs` の `accepts_callback_*` はほぼ同一のコンパイル確認テストが重複しており、結果を `let _ =` で捨てるため実行時の受理は検証していない。
- `src/playback_ffi.rs` の `fills_buffer_with_silence_when_callback_returns_none` はバッファを検証しておらず、名前と検証内容が一致しない。確保しているバッファ長 480 バイトも、引数の `frames` / `channels` / S16 から計算した 960 バイトと一致していない。`returns_zero_when_buffer_size_overflows` も、64 bit では i32 入力でこの乗算が `usize` を超えないため、実際にはオーバーフロー経路を通っていない。
- `tests/test_error.rs` の Display 検証は部分文字列の `contains` のみで、規約が想定する insta のスナップショットになっていない。
- `AudioDeviceType::from_ffi` / `AudioFormat::from_ffi` のテストが `src/device_ffi.rs` にあり、定義元の `src/common.rs` と対応していない。
- `tests/session_lifecycle.rs` の 4 テストは同じ実機デバイスを並列に開き得る。`test_device_timing` には直列化ロックがあるが、こちらには無い。
- `tests/session_lifecycle.rs` の `stop_while_callback_blocked` の引数名 `release` はコールバックの送信完了を待つ受信側であり、コメント内の `release.send` も実態と合わない。サイクル数の偶奇に依存したコメントも残っている。

## 設計方針

- `tests/test_device_timing.rs` を横断テストとして `tests/device_timing.rs` にリネームする。ファイル先頭の `#![cfg(...)]` を外し、デバイスを使うテストとヘルパーを `#[cfg(any(enable_default_coreaudio, enable_default_pulse, enable_default_pipewire, enable_default_wasapi))]` 付きの `mod` にまとめる。純粋関数とそのテストは cfg なしの `mod` に分け、feature 構成に関係なくコンパイル・実行できるようにする。バックエンド feature で gate される `AudioCapture` / `AudioDeviceList` / `AudioPlayback` の `use` はデバイス用 `mod` の中に置き、純粋関数用 `mod` の `use` には含めない。ファイル先頭のモジュール doc は、実機テストと純粋関数テストの両方を含む内容に更新する。
- `tests/device_timing.rs` の `enumerate_input_devices` / `enumerate_output_devices` は、空判定だけを行う `bool` を返すヘルパーに置き換え、呼び出し側で `AudioDeviceList` を即 `drop` しないようにする。
- `DEVICE_TEST_LOCK` は `unwrap_or_else(|e| e.into_inner())` で poison を回復する。`tests/session_lifecycle.rs` にも `static Mutex<()>` を追加し、4 テストを直列化する。ロックはテスト実行の排他制御であり、共有データの保護ではないことをコメントに書く。テストバイナリをまたぐ共有は不要である。
- `tests/test_capture.rs` と `tests/test_playback.rs` の `accepts_callback_*` は、`AudioCapture` と `AudioPlayback` でコールバックの型が異なり、共有ヘルパーでは両方を検証できないため、それぞれのファイルに残す。各テストのコメントに、コンパイル確認だけを目的とし、デバイスが無い環境でも境界を確認するために `new` の結果を `Ok` / `Err` のどちらでも成功扱いにする理由を書く。
- `src/playback_ffi.rs` の `fills_buffer_with_silence_when_callback_returns_none` は、バッファを埋めないため `returns_zero_when_callback_returns_none` に改名する。`returns_zero_when_callback_returns_none` のテストで確保するバッファ長は `frames` / `channels` / フォーマットから計算した長さに合わせ、コールバックが `None` を返す場合は Rust 側がバッファを埋めず C 側が無音を埋めることをコメントに書く。`returns_zero_when_buffer_size_overflows` は、64 bit では `i32` の最大値同士の乗算が `usize` を超えないため、`returns_zero_with_maximum_frame_and_channel_counts` に改名する。`i32::MAX` 同士の計算上のバッファ長は確保できないため、このテストは小さなバッファを渡し、コールバックが `None` を返すことでスライスを作らずに 0 を返すことをコメントに書く。コメントには、32 bit ではサイズ計算のオーバーフロー経路を通り、64 bit ではサイズ計算が成立したうえでコールバックが `None` を返すため 0 になることも書く。
- `tests/test_error.rs` の Display 検証は、`insta` を用途コメント付きで dev-dependencies に追加し、インラインスナップショット (`assert_snapshot!`) に置き換える。`insta` のバージョンはマイナーまで指定する。`tests/test_common.rs` の `try_from_int_error_display_contains_data_too_large` も、`tests/test_error.rs` へ移動する前後を問わずスナップショットに置き換え、スナップショット検証に合わせた名前に変更する。移動・改名したテストには、検証内容を説明する日本語のコメントを付ける。
- `AudioDeviceType::from_ffi` / `AudioFormat::from_ffi` のテストは、`src/common.rs` に新設する `#[cfg(all(test, any(enable_coreaudio, enable_pulse, enable_pipewire)))] mod ffi_tests` へ移す。既存の `write_playback_frame_to_buffer` のテストモジュール (`mod tests`、0063 実装後は `mod buffer_tests`) の feature gate は変更しない。移動したテストには、各値が何を検証するかを説明する日本語のコメントを付ける。WASAPI のみの構成では `from_ffi` が存在しないため、`enable_wasapi` だけの構成でコンパイルしないようにする。
- `tests/session_lifecycle.rs` の `stop_while_callback_blocked` の引数名を、コールバックの送信完了を待つ受信側であることが分かる名前に変更する。引数名を変更したら、コメント中の `release` への参照もすべて新しい名前に合わせる。`release.send` というコメントは、受信側がコールバックの送信を完了させることを示すコメントに変更する。サイクル数の偶奇に依存したコメントは、最後のサイクルが `stop` とガードの `Drop` のどちらで停止しても `assert_no_process_after_stop` が成立することを踏まえ、`LIFECYCLE_CYCLES` の偶奇に依存しない表現にする。

## 完了条件

- テストファイル名と分割が規約に沿っている。
- 純粋関数テストが feature 構成に関係なく実行される。バックエンド feature で gate される型の `use` がデバイス用 `mod` にまとまっており、`cargo test --no-default-features` で実行できることを確認する。
- `accepts_callback_*` の重複が、`AudioCapture` と `AudioPlayback` でコールバックの型が異なるため共有ヘルパーにできないこととして説明され、結果を捨てる理由もコメントされている。`src/playback_ffi.rs` の 2 つのテスト名とコメントが検証内容と一致し、`returns_zero_when_callback_returns_none` のバッファ長が計算値と一致している。
- 列挙ヘルパーが `AudioDeviceList` を返さず、空判定だけを行う。
- `DEVICE_TEST_LOCK` と `tests/session_lifecycle.rs` のロックが poison を回復し、`tests/session_lifecycle.rs` の 4 テストが直列化されている。
- `tests/test_error.rs` の Display 検証がインラインスナップショットになっている。`insta` が用途コメント付きで dev-dependencies に追加され、バージョンがマイナーまで指定されている。
- `try_from_int_error_display_contains_data_too_large` に相当するテストが、`tests/test_common.rs` または `tests/test_error.rs` のどちらにあってもスナップショット検証になっている。
- `AudioDeviceType::from_ffi` / `AudioFormat::from_ffi` のテストが `src/common.rs` の `mod ffi_tests` にあり、既存の `write_playback_frame_to_buffer` のテストモジュールの feature gate が変わっておらず、WASAPI のみの構成でもコンパイルできる。
- コメント・引数名・コメントの前提が実装と一致している。`tests/session_lifecycle.rs` のコメントが `LIFECYCLE_CYCLES` の偶奇に依存していない。
- `cargo test --workspace` が通る。
