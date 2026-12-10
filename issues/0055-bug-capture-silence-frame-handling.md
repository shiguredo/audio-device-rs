# キャプチャの無音・データ穴の扱いをバックエンド間で揃える

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-capture-silence-frame-handling
- Polished: 2026-12-04

## 目的

キャプチャ時に無音やデータ穴が発生した場合の扱いをバックエンド間で揃える。WASAPI の SILENT は実際の無音としてフレームを届け、PulseAudio などのデータ穴は欠落として `AudioGap` で通知する。穴をゼロ埋めして隠さず、利用側が PLC、クロスフェード、時間伸長などを選べるようにする。タイムスタンプは既知の穴を即時に反映し、1 ms の平滑化の対象にしない。

## 現状

- WASAPI キャプチャは `AUDCLNT_BUFFERFLAGS_SILENT` のパケットを `ReleaseBuffer` して `continue` するため、ユーザーコールバックが呼ばれない。Microsoft の [`_AUDCLNT_BUFFERFLAGS`](https://learn.microsoft.com/en-us/windows/win32/api/audioclient/ne-audioclient-_audclnt_bufferflags) は SILENT を「パケットの全データを無音として扱い、実際のデータ値を無視する」と定義している。また、`AUDCLNT_BUFFERFLAGS_DATA_DISCONTINUITY` は `timestamp_for_packet` で補間をスキップする判定にだけ使われ、利用者へは通知されていない。
- PulseAudio キャプチャは `pa_stream_peek` の穴 (`data == NULL`, `length > 0`) を読み飛ばし、コールバックを呼ばずに `read_bytes` だけを加算する。穴の長さは分かっているが、利用者へ渡す手段がない。
- CoreAudio は無音を含むデータをそのままコールバックへ渡す。PipeWire も `chunk->size > 0` の間はデータをそのまま渡す。CoreAudio はホスト時刻だけを使い、サンプル時刻を使っていない。PipeWire は `pw_buffer.time` を使うが、穴専用のフラグはない。
- `common.rs` の `AudioFrame` / `AudioFrameOwned` には無音や穴を表す情報がない。`capture.rs` の rustdoc と `audio.h` のコールバック共通仕様にも、無音・穴の扱いが書かれていない。
- `skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節は「WASAPI の無音パケットと PulseAudio のデータの穴はコールバックへ渡されないため、その区間はタイムスタンプが飛ぶ」と書いているが、穴を通知する手段がない。
- `tests/test_device_timing.rs` の `verify_capture_timestamps` は、連続フレームのタイムスタンプ差が直前フレームの音声時間と 1 ms 以内であることを全ペアで要求する。穴の区間を表す情報がないため、穴が発生するとテストの前提が崩れる。
- `src/audio_pulse.c` の `capture_timestamp_us` は、実測値と予測値の差を最大 1 ms/パケットで補正する。これは latency 推定の揺らぎを抑えるためのもので、既知の穴まで平滑化してはいけない。

## 設計方針

### `AudioGap` と `AudioFrame`

- `common.rs` に次の enum を追加する。`#[non_exhaustive]` は付けない。variant を追加するときは破壊的変更として扱う。

  ```rust
  /// フレームの直前に発生したデータ欠落の情報。
  #[derive(Debug, Clone, Copy, PartialEq, Eq)]
  pub enum AudioGap {
      /// 欠落したフレーム数が分かっている。
      Frames { frames: u32 },
      /// 欠落したことは分かっているが、フレーム数は分からない。
      Unknown,
  }
  ```

- `AudioFrame` / `AudioFrameOwned` に `pub gap: Option<AudioGap>` を追加する。
  - `None`: 欠落を検出しなかった。検出機能がないバックエンドでは、欠落がないことを保証しない。
  - `Some(AudioGap::Frames { frames })`: このフレームの直前に `frames` フレームの欠落がある。
  - `Some(AudioGap::Unknown)`: 欠落は検出したが、長さは分からない。
- `gap` はフレームの実データを変更しない。`data` は実データのまま、`frames` は実フレーム数のまま。穴をゼロ埋めしない。
- `AudioFrame` の公開フィールド追加は破壊的変更なので、`CHANGES.md` に `[CHANGE]` を追加する。

### C 側のコールバック

- `audio.h` の `AudioFrameCallback` に `uint32_t gap_kind` と `uint32_t gap_frames` を追加する。
  - `gap_kind`: 0 = なし、1 = `Frames`、2 = `Unknown`。
  - `gap_frames`: `gap_kind == 1` のときだけ有効。
- `capture_ffi.rs` の `frame_callback` で `Option<AudioGap>` に変換する。`capture_wasapi.rs` は `AudioFrame` を直接構築するので、`gap` を設定する。
- `pbt` と `fuzz` の `AudioFrameOwned` リテラルに `gap: None` を追加する。

### PulseAudio

- `stream_read_callback` で `pa_stream_peek` が `data == NULL` かつ `length > 0` を返したら、`gap_frames = length / frame_size` を求めて `pending_gap_frames` に加算する。フレーム境界に満たない端数は切り捨てる。
- 穴の区間はコールバックを呼ばず、ゼロ埋めもしない。次の実フレームのコールバックに `gap = Some(AudioGap::Frames { frames: pending_gap_frames })` を載せる。複数の穴が続く場合は合算する。
- 既知の穴は `last_timestamp_us` に即時反映し、`capture_timestamp_us` の 1 ms の補正対象にはしない。次のフレームのタイムスタンプは実際の録音時刻になる。
- 穴の直後に実フレームが来ずに停止した場合、その穴は通知されない。専用コールバックは追加しない。
- タイミング情報が取得できない場合でも、穴の長さは `pa_stream_peek` の `length` から分かる。

### WASAPI

- `AUDCLNT_BUFFERFLAGS_DATA_DISCONTINUITY` を `gap` に変換する。`device_position` と直前の `device_position + frames` の差から欠落フレーム数を求め、`Some(AudioGap::Frames { frames })` とする。位置が無効または後退していて長さが分からない場合は `Some(AudioGap::Unknown)` とする。
- `AUDCLNT_BUFFERFLAGS_SILENT` は実際の無音なので、ゼロ埋めしたフレームをコールバックへ渡す。これは欠落データのゼロ埋めではなく、デバイスが無音と定義したパケットをそのまま無音として渡す扱いであり、`gap = None` とする。現在の `continue` をやめる。
- SILENT でないパケットで `data_ptr` が NULL または `data_size == 0` の場合は従来どおりスキップする。
- `last_device_position` と `last_frames` を保持し、`timestamp_for_packet` の近くで gap を計算する。

### CoreAudio

- `kAudioTimeStampSampleTimeValid` がある場合は `mSampleTime` の差分から `Some(AudioGap::Frames { frames })` を求める。
- ない場合は `kAudioTimeStampHostTimeValid` の `mHostTime` の差分から推定し、`Some(AudioGap::Frames { frames })` または `Some(AudioGap::Unknown)` とする。ホスト時刻が無効な場合は `None` とする。
- 無音はそのままデータとして渡し、`gap = None` とする。

### PipeWire

- `spa_chunk` の `SPA_CHUNK_FLAG_EMPTY` は無音、`SPA_CHUNK_FLAG_CORRUPTED` は破損であり、データ穴の長さを表すフラグではない。
- `pw_buffer.time` の跳びから gap を推定できるが、グラフの再構成や quantum の変更でも跳ぶため誤検出の可能性がある。初期実装では `gap = None` とする。
- `gap = None` は「欠落がないことを保証しない」と rustdoc と SKILL.md に明記する。

### タイムスタンプとテスト

- `verify_capture_timestamps` は次のように gap を考慮する。
  - `gap == None`: 既存どおり、連続フレームのタイムスタンプ差が直前フレームの音声時間と 1 ms 以内であることを検証する。
  - `gap == Some(AudioGap::Frames { frames })`: タイムスタンプ差が「前フレームの音声時間 + `frames / sample_rate`」と 1 ms 以内であることを検証する。
  - `gap == Some(AudioGap::Unknown)`: タイムスタンプの単調性だけを検証し、1 ms の判定はスキップする。
- WASAPI の SILENT は、ゼロ埋めフレームが届き、`gap == None` で、タイムスタンプ差がフレームの音声時間と一致することを `capture_wasapi.rs` の `#[cfg(test)]` で検証する。ゼロ埋めフレームの生成は純粋関数に切り出してテストする。
- WASAPI の DATA_DISCONTINUITY は、`Some(AudioGap::Frames)` または `Some(AudioGap::Unknown)` になることを `capture_wasapi.rs` の `#[cfg(test)]` で検証する。
- PulseAudio の穴は C 側の処理なので、gap の計算を純粋関数に切り出せる場合は単体テストを追加する。難しければ実機テストで確認する。
- `pbt/tests/prop_common.rs` の `prop_audio_frame_owned_roundtrip` に `gap` の roundtrip を追加する。

### ドキュメント

- `capture.rs` の rustdoc: WASAPI の SILENT は無音フレームとして届くこと、データ穴は `AudioFrame::gap` で通知されゼロ埋めされないこと、`data` が NULL にならないことを書く。
- `common.rs` の `AudioFrame` / `AudioFrameOwned` / `AudioGap` の rustdoc: `gap` の意味とバックエンドごとの検出可否を書く。
- `audio.h`: `gap_kind` / `gap_frames` の契約と、`data` が NULL にならないことを書く。
- `skills/shiguredo-audio-device/SKILL.md`: タイムスタンプ節、コールバックの契約、既知の制限事項を更新する。バックエンドごとの gap 検出の表を追加する。
- `CHANGES.md`: `AudioFrame` / `AudioFrameOwned` の `gap` 追加を `[CHANGE]`、SILENT の無音フレーム化とデータ穴の `gap` 通知を `[FIX]` として追加する。

## 完了条件

- `AudioGap` が追加され、`AudioFrame` / `AudioFrameOwned` に `gap: Option<AudioGap>` がある。`#[non_exhaustive]` は付いていない。
- gap 専用のコールバックは追加せず、既存のフレームコールバックの `AudioFrame::gap` で通知している。
- WASAPI の SILENT がゼロ埋めフレームとしてコールバックへ渡り、`gap == None` になる。
- WASAPI の DATA_DISCONTINUITY が `Some(AudioGap::Frames)` または `Some(AudioGap::Unknown)` として通知される。
- PulseAudio の穴が `Some(AudioGap::Frames)` として通知され、ゼロ埋めされない。穴の長さがタイムスタンプに即時反映され、1 ms の補正対象にならない。
- CoreAudio は `mSampleTime` または `mHostTime` から gap を設定し、検出できない場合は `None` になる。
- PipeWire は `gap = None` で、検出できないことがドキュメントに書かれている。
- `verify_capture_timestamps` が `Frames` / `Unknown` / `None` を考慮している。
- WASAPI の SILENT と DATA_DISCONTINUITY の単体テスト、PulseAudio の gap のテスト、`AudioFrameOwned` の gap の PBT が追加されている。
- `capture.rs`、`common.rs`、`audio.h`、`SKILL.md`、`CHANGES.md` が更新されている。
- `cargo fmt --all -- --check`、`cargo clippy --workspace --all-targets -- -D warnings`、`cargo test --workspace` が通る。

## テスト

- WASAPI の SILENT パケットがゼロ埋めフレームとして届き、`gap == None` で、タイムスタンプ差がフレームの音声時間と一致すること。
- WASAPI の DATA_DISCONTINUITY が `Frames` または `Unknown` になること。
- PulseAudio の穴が `Frames` になり、タイムスタンプが穴の分だけ進むこと。可能なら C 側の純粋関数の単体テスト、難しければ実機テスト。
- `verify_capture_timestamps` が `Frames` のときに「前フレーム + gap」を検証し、`Unknown` のときに 1 ms 判定をスキップすること。
- `AudioFrameOwned` の `gap` が `to_owned` / `as_frame` で保持されること。
- CoreAudio と PipeWire は実機またはコードレビューで確認する。PipeWire は `gap = None` を確認する。

## 関連 issue

- `issues/closed/0044-bug-wasapi-capture-timestamp.md`: WASAPI のタイムスタンプ計算。
- `issues/0057-bug-timestamp-monotonicity.md`: タイムスタンプの契約と CoreAudio のフォールバック。
- `issues/0072-doc-public-api-contracts.md`: 公開 API の rustdoc。
