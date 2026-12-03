# キャプチャの無音・データ穴の扱いをバックエンド間で揃える

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-capture-silence-frame-handling
- Polished: 2026-12-04

## 目的

キャプチャ時に無音やデータ穴が発生した場合の挙動をバックエンド間で統一し、フレームが届かないことによるタイムスタンプの飛びとテストの不安定化を解消する。

## 現状

- WASAPI キャプチャは `AUDCLNT_BUFFERFLAGS_SILENT` のパケットを `ReleaseBuffer` して
  `continue` するため、ユーザーコールバックが呼ばれない。Microsoft の
  [`_AUDCLNT_BUFFERFLAGS`](https://learn.microsoft.com/en-us/windows/win32/api/audioclient/ne-audioclient-_audclnt_bufferflags)
  は SILENT を「パケットの全データを無音として扱い、実際のデータ値を無視する」と定義している。
- PulseAudio キャプチャは `pa_stream_peek` の穴 (`data == NULL`, `length > 0`) を読み飛ばし、コールバックを呼ばずに `read_bytes` だけを加算する。
- CoreAudio は無音を含むデータをそのままコールバックへ渡す。PipeWire も `chunk->size > 0` の間はデータをそのまま渡すため、無音はゼロデータとして届く。WASAPI と PulseAudio だけが無音・穴のフレームを落としている。
- `capture.rs` の doc は「キャプチャしたフレームごとに呼ばれる」と書いているが、無音・穴の扱いが書かれていない。`common.rs` の `AudioFrame` と `audio.h` のコールバック共通仕様にも、無音・穴の扱いが書かれていない。
- `skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節は「WASAPI の無音パケット
  (`AUDCLNT_BUFFERFLAGS_SILENT`) と PulseAudio のデータの穴はコールバックへ渡されないため、
  その区間はタイムスタンプが飛ぶ」と書き、既知の制限事項は
  「無音・データの穴の扱いがバックエンドで異なる」と書いている。コールバックの契約にも
  無音・穴の扱いが書かれていない。
- `tests/test_device_timing.rs` の `verify_capture_timestamps` は連続フレームのタイムスタンプ差が直前フレームの音声時間と 1 ms 以内であることを全ペアで要求するため、無音パケットや穴が 1 つ発生するだけで失敗し得る。Windows のミュート中などに SILENT が発生し得る。

## 設計方針

- 無音パケットと穴もゼロ埋めした `AudioFrame` としてコールバックへ渡し、バックエンド間で挙動を揃える。WASAPI の SILENT パケットと PulseAudio の穴を対象にし、CoreAudio と PipeWire は現状のゼロデータを渡す動作を維持する。
- ゼロ埋めしたフレームは、元のパケットまたは穴の位置に対応するフレーム数・チャンネル数・
  サンプルレート・フォーマット・タイムスタンプを持ち、`data` はすべて 0 とし、データ長は
  `frames * channels * 1 サンプルあたりのバイト数` とする。WASAPI の SILENT パケット
  (`src/capture_wasapi.rs` の `capture_thread_func`) では `AUDCLNT_BUFFERFLAGS_SILENT` を
  無音として扱い、`data_ptr` を読まずにゼロ埋めする。
  コールバックへ渡した SILENT パケットは `last_timestamp_us` にも記録し、次のパケットの
  タイムスタンプのクランプに使う。SILENT でないパケットで `data_ptr` が NULL または
  `data_size == 0` の場合は従来どおりそのパケットをスキップする。PulseAudio の穴
  (`src/audio_pulse.c` の `stream_read_callback`) では `length` から求めたフレーム数を
  ゼロ埋めし、フレーム境界に満たない端数は切り捨てる。
  ゼロ埋めした穴も `capture_timestamp_us` に渡して `last_timestamp_us` と `last_frames` を
  更新する。
- ゼロ埋めして渡す仕様を `capture.rs` の rustdoc と、`common.rs` の
  `AudioFrame` / `AudioFrameOwned` の rustdoc、`audio.h` のコールバック共通仕様に明記する。`audio.h` にはキャプチャの `data` が
  NULL にならないことも書く。`skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節、
  コールバックの契約、既知の制限事項を、無音・穴もゼロ埋めしたフレームとして渡される記述に
  更新する。`CHANGES.md` にはキャプチャの無音・穴をゼロ埋めして渡すようにする FIX エントリを
  追加する。
- `issues/closed/0044-bug-wasapi-capture-timestamp.md` では `AUDCLNT_BUFFERFLAGS_SILENT` の扱いを変更しないとしていたが、本 issue ではバックエンド間の挙動を揃えるため、ゼロ埋めして渡す方針に変更する。
- `verify_capture_timestamps` は、ゼロ埋めしたフレームが届く前提で、連続フレームのタイムスタンプ差が直前フレームの音声時間と 1 ms 以内で一致することを検証する。WASAPI のゼロ埋め処理は `src/capture_wasapi.rs` の `#[cfg(test)] mod tests` で単体テストし、PulseAudio の穴は実機テストで確認する。

## 完了条件

- 無音・穴の区間がゼロ埋めしたフレームとしてコールバックへ渡され、バックエンド間で同じ扱いになる。
- `capture.rs` の rustdoc と、`common.rs` の `AudioFrame` / `AudioFrameOwned` の rustdoc、`audio.h` のコールバック共通仕様に、無音・穴をゼロ埋めして渡すことと、キャプチャの `data` が NULL にならないことが書かれている。
- `skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節、コールバックの契約、既知の制限事項が、無音・穴もゼロ埋めしたフレームとして渡される実装と一致している。
- `CHANGES.md` に FIX エントリが追加されている。
- 実機テストがミュート中やデータ穴発生時に失敗しない。
- 無音・穴のケースでゼロ埋めしたフレームが渡り、タイムスタンプ差が直前フレームの音声時間と 1 ms 以内で一致することを検証するテストが追加されている。WASAPI は `src/capture_wasapi.rs` の `#[cfg(test)] mod tests` で `data` がすべて 0 であることも確認し、PulseAudio は実機テストで確認する。
- `cargo fmt --all -- --check`、`cargo clippy --workspace --all-targets -- -D warnings`、`cargo test --workspace` が、CI の Windows / Linux (PulseAudio / PipeWire) / macOS 構成で通る。
