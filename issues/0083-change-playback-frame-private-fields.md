# PlaybackFrame のフィールドを非公開にして不変条件を強制する

- Created: 2026-11-03
- Completed: {YYYY-MM-DD}
- Branch: feature/change-playback-frame-private-fields
- Polished: 2026-12-05

## 目的

`PlaybackFrame` のフィールドがすべて public であり、構造体リテラルで `data` / `frames` / `channels` / `format` の間の不整合を作れる。フィールドを非公開にして `from_s16` / `from_f32` だけから構築させ、これらの不整合を型で防ぐ。`sample_rate` は渡された値をそのまま保持し、`from_s16` / `from_f32` では範囲を検証しない。

## 現状

- `src/common.rs` の `PlaybackFrame` は `data` / `frames` / `channels` / `sample_rate` / `format` をすべて `pub` で公開している。
- `PlaybackFrame::from_s16` / `from_f32` は `channels > 0` と `data.len() % channels == 0` を検証し、`frames` を `data` のサンプル数から計算する。構造体リテラルで直接構築すると、この不変条件を破れる。
- 再生経路は `frame.format` を変換元として使い、`frame.data` の実際の形式が `frame.format` と異なる場合は検出できない。`src/playback_ffi.rs` / `src/playback_wasapi.rs` は `frame.data` / `frame.format` を直接参照している。
- `pbt/tests/prop_common.rs` は `frame.data` / `frame.frames` / `frame.channels` / `frame.sample_rate` / `frame.format` を直接読んでいる。
- `skills/shiguredo-audio-device/SKILL.md` の再生の節の API 表は `PlaybackFrame` のフィールドを `data: Vec<u8>` / `frames: i32` / `channels: i32` / `sample_rate: i32` / `format: AudioFormat` という public フィールドとして列挙している。

## 設計方針

- `PlaybackFrame` のフィールドを private にし、`data()` (`&[u8]`)、`frames()` (`i32`)、`channels()` (`i32`)、`sample_rate()` (`i32`)、`format()` (`AudioFormat`) のアクセサを追加する。
- `from_s16` / `from_f32` を唯一の構築経路にする。`PlaybackFrame` の rustdoc にフレームのデータ表現と不変条件を書き、`data()` / `frames()` / `channels()` / `sample_rate()` / `format()` の rustdoc に返す値の意味を書く。
- `sample_rate` は渡された値をそのまま保持し、`from_s16` / `from_f32` では範囲を検証しない。`sample_rate()` の doc にこのことを書く。
- `src/playback_ffi.rs` / `src/playback_wasapi.rs` と `pbt/tests/prop_common.rs` の `PlaybackFrame` のフィールド参照をアクセサに置き換える。
- 後方互換のない変更として `CHANGES.md` の `## develop` に `[CHANGE]` を追記する。
- `skills/shiguredo-audio-device/SKILL.md` の再生の節の API 表にある `PlaybackFrame` の `data: Vec<u8>` / `frames: i32` / `channels: i32` / `sample_rate: i32` / `format: AudioFormat` を、`data()` / `frames()` / `channels()` / `sample_rate()` / `format()` に置き換える。`.md` の変更のため `CHANGES.md` には含めない。

## 完了条件

- `PlaybackFrame` のフィールドが private であり、`data()` / `frames()` / `channels()` / `sample_rate()` / `format()` のアクセサ経由でのみ読み取れる。
- `src/common.rs` の `PlaybackFrame` の定義モジュール外から構造体リテラルで直接構築しようとするとコンパイルエラーになる。
- `src/playback_ffi.rs` / `src/playback_wasapi.rs` と `pbt/tests/prop_common.rs` の `PlaybackFrame` のフィールド参照がアクセサに置き換わっている。
- `PlaybackFrame` と `from_s16` / `from_f32` の rustdoc に、フィールドの意味と整合条件が書かれている。`data()` / `frames()` / `channels()` / `sample_rate()` / `format()` の rustdoc にも、返す値の意味が書かれている。
- `CHANGES.md` の `## develop` に `[CHANGE]` が追記されている。
- `skills/shiguredo-audio-device/SKILL.md` の再生の節の API 表の `PlaybackFrame` の行が、`data()` / `frames()` / `channels()` / `sample_rate()` / `format()` のアクセサと一致している。
- `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` が通る。
- `cargo fmt --all -- --check` / `cargo clippy --workspace --all-targets -- -D warnings` / `cargo test --workspace` が、CI の全構成 (PulseAudio / PipeWire / CoreAudio / WASAPI) で通る。
