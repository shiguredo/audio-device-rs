# 音声設定の既定値と変換の契約を統一する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/update-audio-defaults-and-conversions
- Polished: 2026-12-05

## 目的

`sample_rate` / `channels` の既定値が Rust / C / README に散在している状態と、
フォーマット変換のスケール・丸め・endian・境界の契約が不明な状態を整理する。
既定値の実装を Rust 側の 1 箇所に集約し、C 側は確定値を受け取る契約に変更する。
あわせて、変換の契約を doc とテストで固定し、サポート対象のアーキテクチャと
endian を明記する。

## 現状

- 次の箇所で、`sample_rate` が 0 以下なら 48000、`channels` が 0 以下なら
  キャプチャ 1 / 再生 2 という同じ契約が独立に実装・記述されている。
  片方だけ変更しても他が追随しない。
  - `src/audio.h` のセッション API 共通仕様の create のコメント
  - `src/common.rs` の `AudioCaptureConfig` / `AudioPlaybackConfig` の
    フィールド doc と `Default` 実装
  - `src/capture.rs` の `AudioCapture::new` の doc
  - `README.md` のキャプチャ節と再生節
  - `src/audio_pulse.c` の `audio_pulse_session_create` /
    `audio_pulse_playback_session_create`
  - `src/audio_pipewire.c` の `audio_pipewire_session_create` /
    `audio_pipewire_playback_session_create`
  - `src/audio_coreaudio.m` の `audio_coreaudio_session_create` /
    `audio_coreaudio_playback_session_create`
  - `src/capture_wasapi.rs` の `WasapiCaptureImpl::new` /
    `src/playback_wasapi.rs` の `WasapiPlaybackImpl::new`
- `src/common.rs` の `write_playback_frame_to_buffer` の F32 → S16 は
  `(clamped * 32767.0) as i16`、S16 → F32 は `sample as f32 / 32768.0` で、
  スケールが非対称である。F32 の `-1.0` は S16 の `-32767` になり、
  S16 の `-32768` を F32 に変換して戻すと `-32767` になって最下位ビットが変わる。
  変換式と丸め方法が doc に無い。
- `src/common.rs` の `PlaybackFrame::from_s16` / `from_f32` は `to_le_bytes` で
  格納するが、`write_playback_frame_to_buffer` は `*const f32` / `*const i16` を
  `read_unaligned` で native-endian として読む。`AudioFrame::as_s16` / `as_f32` も
  native-endian として読む。C バックエンドは PulseAudio / PipeWire で
  `PA_SAMPLE_S16LE` / `SPA_AUDIO_FORMAT_S16_LE` を要求する。`data` の表現契約と
  サポート対象の endian が doc に無く、big-endian では無警告でバイト順が壊れる。
- 32 bit ターゲットでは、`write_playback_frame_to_buffer` の
  `dst_channels * bytes_per_sample` が `usize` でオーバーフローし得る。
  release ビルドでは wrap して `copy_len / sample_size` がゼロ除算になり得る、
  debug ビルドでは乗算オーバーフローで panic する。PulseAudio / PipeWire の
  C 側でも `frame_size = bytes_per_sample * session->channels` が `int` で
  オーバーフローし得る。サポート方針が書かれていない。
- C 側の `int frames = (int)(length / frame_size)`（PulseAudio / PipeWire）や
  `int frames = (int)(buffer->mAudioDataByteSize / bytes_per_frame)`（CoreAudio）は、
  商が `int` の範囲を超えると切り詰める。PulseAudio の `size_t` は `INT_MAX` を
  超え得る。PipeWire / CoreAudio の `uint32_t` は `frame_size` が 2 以上であるため
  現行では `INT_MAX` を超えないが、契約として上限を定める。実際のパケット長では
  到達しにくいが、境界の契約が無い。
- デバイス列挙の `channels` / `sample_rate` の既定値（CoreAudio / PulseAudio /
  PipeWire / WASAPI のデバイス情報）は issue 0082 の範囲であり、
  本 issue では扱わない。

## 関連 issue

- `issues/0051-bug-channels-range-validation.md`: `channels` / `sample_rate` の
  共通上限検証と C 側のフレームサイズ計算の防御を扱う。本 issue の
  `channels` 上限 `INT_MAX / 2` は、C の `frame_size` が `int` でオーバーフロー
  しないための暫定上限であり、0051 の共通上限（`channels <= 32`、
  `sample_rate <= 384000`）が最終的な正本である。0051 が先に完了している場合は
  0051 の上限と共通ヘルパーを維持し、本 issue で `INT_MAX / 2` に戻さない。
  0051 が未完了の場合は本 issue で暫定上限を検証し、0051 の完了後に共通
  ヘルパーへ置き換える。C 側の `frames` が `int` に収まらない場合の扱いは、
  0051 が先に完了している場合は 0051 のパケット破棄方針に従い、未完了の場合は
  本 issue のクランプ方針（再生では残りをゼロ埋め）を実装する。
- `issues/0054-bug-playback-frame-metadata-ignored.md`: `PlaybackFrame` の
  `data` / `frames` の意味と `channels` / `sample_rate` の契約は 0054 の範囲。
  0054 は `data` の endian を 0072、変換スケールを本 issue の正本としている。
  本 issue は 0054 が追記する `PlaybackFrame` と `AudioPlayback::new*` の契約を
  消さない。
- `issues/0072-doc-public-api-contracts.md`: 公開 API の rustdoc の契約
  （`PlaybackFrame.data` の endian、`AudioPlayback::new` の既定値など）は
  0072 を正本とし、本 issue では重複して詳細を書かない。0072 の
  `AudioCapture::new*` / `AudioPlayback::new*` の `# Errors` には、本 issue と
  0051 の完了後に FFI バックエンドが返す `Error::InvalidAudioFormat`
  （`channels` / `sample_rate` の上限超過）を含める必要がある。
- `issues/0073-doc-repository-documentation-consistency.md`: README / docs /
  `CHANGES.md` 全体の整合は 0073 の範囲だが、0073 は README を変更しないため、
  README のキャプチャ・再生の節の既定値の記述は本 issue で変更する。
- `issues/0075-update-ci-feature-matrix.md`: CI の feature 組合せと
  プラットフォーム検証を扱う。本 issue の CI 完了条件は、0075 が追加する
  バックエンド 0 個・共存構成を含む。32-bit ターゲットの CI ジョブは本 issue
  では追加しない。
- `issues/0079-refactor-deduplicate-platform-code.md`: C のセッション開始処理を
  共通化する。0079 が先に完了している場合は、共通化後の関数から既定値処理を
  削除する。
- `issues/0082-update-device-info-contract.md`: デバイス情報の意味と既定値は
  0082 の範囲。本 issue ではセッション設定の既定値だけを扱う。
- `issues/0083-change-playback-frame-private-fields.md`: `PlaybackFrame` の
  フィールド非公開化とアクセサ追加は 0083 の範囲。本 issue の endian の doc と
  競合しない。
- `issues/0084-change-device-id-detection-consistency.md`: `src/audio.h` の
  create / start の契約に存在しない `device_id` の扱いを追記する。本 issue の
  create の既定値・上限の契約と同時に反映する。

## 設計方針

- 既定値の正本を `src/common.rs` の 1 箇所に置く。`DEFAULT_SAMPLE_RATE` /
  `DEFAULT_CAPTURE_CHANNELS` / `DEFAULT_PLAYBACK_CHANNELS` の定数と、
  `sample_rate` / `channels` が 0 以下の場合に既定値を返す `pub(crate)` 関数を
  定義する。`channels` の既定値はキャプチャと再生で異なるため、方向ごとの
  関数または引数で方向を指定する関数にする。`AudioCaptureConfig::default` /
  `AudioPlaybackConfig::default` と、`FfiCaptureImpl::new` /
  `FfiPlaybackImpl::new`、`WasapiCaptureImpl::new` / `WasapiPlaybackImpl::new`
  はこの定数・関数を使う。0051 が先に完了している場合は、0051 の共通ヘルパーで
  `channels` / `sample_rate` の上限を検証し、本 issue の関数は既定値の解決だけを
  行う。C 側の `*_session_create` から既定値処理を削除し、`src/audio.h` の
  create の契約を「呼び出し側が 1 以上の確定値を渡す」に変更する。C 側で 0 以下
  または `channels` の上限を超える値を受け取った場合は `NULL` を返す。0051 が
  先に完了している場合は、0051 が `audio.h` に書いた上限を維持する。
- 変換のスケールは、既存の変換結果とテストを維持するため、現行の
  `(clamped * 32767.0) as i16` / `sample as f32 / 32768.0` を正本として doc に
  明記する。丸めは `as i16` の 0 方向への切り捨て（truncation）であること、
  `NaN` は 0、`±Inf` は clamp 後に ±32767 になることを書く。スケール自体の
  変更は本 issue の範囲外とする。
- `PlaybackFrame::data` と `AudioFrame::data` は little-endian の PCM データと
  する。`write_playback_frame_to_buffer` は native-endian で読み書きするが、
  サポート対象を little-endian に限定することで契約と実装を一致させる。
  `PlaybackFrame::from_s16` / `from_f32` の `to_le_bytes` はそのまま維持し、
  `to_ne_bytes` には変更しない（C バックエンドが `PA_SAMPLE_S16LE` /
  `SPA_AUDIO_FORMAT_S16_LE` を要求しているため）。サポート対象は 32-bit /
  64-bit の little-endian とし、big-endian はサポート外とする。big-endian では
  `src/lib.rs` に `#[cfg(target_endian = "big")] compile_error!` を置いて
  ビルドを失敗させ、無警告の破壊を防ぐ。README の対応プラットフォームに、
  サポート対象のアーキテクチャと endian を明記する。
- 32-bit もサポート対象とする。`write_playback_frame_to_buffer` の
  `dst_channels * bytes_per_sample` は `checked_mul` で計算し、オーバーフロー時は
  何も書き込まずに 0 を返す。`channels` の上限は、0051 が未完了の間は
  `INT_MAX / 2`（S16 の `bytes_per_sample` は 2）を暫定上限とし、0051 が完了して
  いる場合は 0051 の `channels <= 32` を正本とする。0051 が未完了の場合は上限を
  超える値に `Error::InvalidAudioFormat` を返し、0051 が完了している場合は
  0051 の共通ヘルパーを呼んで同じエラーを返す。`src/audio.h` の create の契約に
  `channels` の上限を書き、Rust 側の既定値解決関数でも上限を検証する。32-bit
  ターゲットの CI ジョブは本 issue では追加しない。`checked_mul` のオーバー
  フロー経路は `dst_channels = usize::MAX` の単体テストで固定する。
- C 側の `frames` は `int` の範囲を超えない契約とする。0051 が先に完了している
  場合は 0051 のパケット破棄方針に従う。未完了の場合は `length / frame_size` が
  `INT_MAX` を超えるときに `INT_MAX` にクランプし、超過分は破棄する。キャプチャ
  では `frames` を超えるデータをコールバックが読まないことで破棄する。再生では、
  クランプ後の `frames` に対応するバイト数だけを書き込み、残りのバッファを
  ゼロで埋める（または書き込み長をクランプ後のバイト数に合わせる）ことで超過分を
  破棄する。`frame_size` は `channels` の上限により `int` に収まる。
  `src/audio.h` のコールバックの契約に、`frames` が `INT_MAX` 以下であることと、
  超過分が破棄されることを書く。
- `src/common.rs` の `write_playback_frame_to_buffer` の doc に、変換式、丸め、
  `NaN` / `±Inf` の扱い、`dst_channels` が 0 の場合と `dst_channels *
  bytes_per_sample` が `usize` で表現できない場合の戻り値を書く。
  `PlaybackFrame::from_s16` / `from_f32` はサンプル値を変換せずに格納するため、
  doc には格納形式（S16 / F32、little-endian）と、再生時の変換スケール・丸めは
  `write_playback_frame_to_buffer` の契約に従うことを書く。`PlaybackFrame.data`
  の endian は 0072 を正本とし、0072 が未完了の間だけ `from_s16` / `from_f32` の
  doc に書く。0054 が追記する `PlaybackFrame` の `data` / `frames` /
  `channels` / `sample_rate` の契約は消さない。`AudioFrame` の doc に、
  `data` が little-endian であることを書く。`AudioCaptureConfig` /
  `AudioPlaybackConfig` の doc は、既定値の数値を繰り返さず
  `AudioCaptureConfig::default()` / `AudioPlaybackConfig::default()` を参照する。
  0051 が追記した上限・エラーの記述は消さない。`src/capture.rs` の
  `AudioCapture::new` の doc は、既定値の数値を繰り返さず
  `AudioCaptureConfig::default()` を参照する。`src/playback.rs` の
  `AudioPlayback::new` の doc は 0072 の方針に従い
  `AudioPlaybackConfig::default()` を参照し、0054 が追記したコールバックの
  `channels` / `sample_rate` 一致契約を消さない。README のキャプチャ・再生の節は
  rustdoc を正本とし、既定値の数値を繰り返さない（0072 / 0073 / 0051 の方針に
  合わせる）。
- 公開動作が変わる変更を行う場合は、`CHANGES.md` の `## develop` に追記する。
  少なくとも、`channels` の上限超過時に `Error::InvalidAudioFormat` を返すこと、
  big-endian でビルドが失敗すること、32-bit で
  `write_playback_frame_to_buffer` がオーバーフロー時に 0 を返すことを対象に
  する。0051 が既に `channels` / `sample_rate` の上限のエントリを追加している
  場合は、重複して追加しない。

## 完了条件

- 既定値の実装が `src/common.rs` の 1 箇所に集約され、
  `AudioCaptureConfig::default` / `AudioPlaybackConfig::default`、
  `FfiCaptureImpl::new` / `FfiPlaybackImpl::new`、
  `WasapiCaptureImpl::new` / `WasapiPlaybackImpl::new` が同じ定数・関数を
  使っている。C 側の `*_session_create` から既定値処理が削除され、
  `src/audio.h` の create の契約が「呼び出し側が 1 以上の確定値を渡す」に
  変更され、C 側で 0 以下または `channels` の上限を超える値を受け取った場合は
  `NULL` を返す。`channels` の上限は、0051 が未完了なら `INT_MAX / 2`、
  0051 が完了済みなら 0051 の `channels <= 32` を正本とし、`INT_MAX / 2` に
  戻っていない。`src/audio.h` の create の契約は、0051 が先に完了している場合は
  0051 の上限を維持する。
- `src/common.rs` の `write_playback_frame_to_buffer` の doc に、変換式、丸め、
  `NaN` / `±Inf` の扱い、`dst_channels` が 0 の場合と `dst_channels *
  bytes_per_sample` が `usize` で表現できない場合の戻り値が書かれている。
  `PlaybackFrame::from_s16` / `from_f32` の doc に、格納形式（S16 / F32、
  little-endian）と、再生時の変換スケール・丸めは
  `write_playback_frame_to_buffer` の契約に従うことが書かれている。
  `PlaybackFrame.data` の endian は 0072 を正本とし、0072 が未完了の間だけ
  ここに書く。0054 が追記する `PlaybackFrame` の `data` / `frames` /
  `channels` / `sample_rate` の契約が残っている。`AudioFrame` の doc に、
  `data` が little-endian であることが書かれている。
- `AudioCaptureConfig` / `AudioPlaybackConfig` の doc、`src/capture.rs` の
  `AudioCapture::new` の doc、`src/playback.rs` の `AudioPlayback::new` の doc、
  README のキャプチャ・再生の節が、既定値の数値を繰り返さず、
  `AudioCaptureConfig::default()` / `AudioPlaybackConfig::default()` または
  rustdoc を参照している。0051 が追記した上限・エラーの記述と、0054 が追記した
  コールバックの `channels` / `sample_rate` 一致契約が残っている。
- README の対応プラットフォームに、サポート対象のアーキテクチャと endian
  （32-bit / 64-bit の little-endian、big-endian はサポート外）が書かれている。
  `src/lib.rs` の `compile_error!` により、big-endian ではビルドが失敗する。
- `src/audio.h` の create / コールバックの契約に、`channels` の上限、
  `frames` が `INT_MAX` 以下であること、`length / frame_size` が `INT_MAX` を
  超える場合の扱いが書かれている。0051 が先に完了している場合は 0051 のパケット
  破棄方針（キャプチャはコールバックを呼ばず、再生はバッファ全体を無音で埋める）
  に従う。未完了の場合は `INT_MAX` にクランプし、キャプチャでは `frames` を超える
  データをコールバックが読まないこと、再生ではクランプ後のフレーム数に対応する
  バイト数だけを書き込み、残りのバッファをゼロで埋める（または書き込み長を
  クランプ後のバイト数に合わせる）ことを書く。
- `src/common.rs` の `#[cfg(test)]` に、F32 → S16 → F32 と S16 → F32 → S16 の
  往復変換テストが追加され、`-1.0` / `-32768` / `+1.0` / `32767` の契約値と、
  `dst_channels` が大きく `sample_size` がオーバーフローする場合の戻り値が
  検証されている。
- 既定値の解決関数の単体テストが追加され、0 以下と正値の扱いが固定されている。
  0051 が未完了の場合は `channels` の上限超過時の `Error::InvalidAudioFormat` も
  固定する。0051 が完了済みの場合は 0051 の共通ヘルパーのテストを正本とし、
  本 issue では上限のテストを重複して追加しない。
- `cargo fmt --all -- --check` /
  `cargo clippy --workspace --all-targets -- -D warnings` /
  `cargo test --workspace` が、CI の全構成（PulseAudio / PipeWire / CoreAudio /
  WASAPI、および 0075 が追加するバックエンド 0 個・共存構成・明示バックエンド
  構成）で通る。32-bit ターゲットの CI ジョブは本 issue では追加しない。
- 公開動作が変わる変更を行う場合は、`CHANGES.md` の `## develop` に
  追記されている。少なくとも、`channels` の上限超過時の
  `Error::InvalidAudioFormat`、big-endian のビルド失敗、32-bit の
  オーバーフロー時の 0 返却が含まれている。0051 が既に上限のエントリを追加して
  いる場合は、重複して追加していない。
