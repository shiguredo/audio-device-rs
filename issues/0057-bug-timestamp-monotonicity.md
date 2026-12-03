# CoreAudio のタイムスタンプ 0 フォールバックを修正し契約を明文化する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-timestamp-monotonicity
- Polished: 2026-12-04

## 目的

CoreAudio がホスト時刻を取得できない場合に `timestamp_us = 0` を返すことで、セッション途中でタイムスタンプの単調増加が壊れる問題を修正し、`timestamp_us` の契約を明文化する。あわせて、`skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ記述を実装に合わせる。

## 現状

- `src/audio_coreaudio.m` の `audio_input_callback` は、`start_time->mFlags` に `kAudioTimeStampHostTimeValid` が無い場合、`timestamp_us` を 0 のままコールバックへ渡す。`mach_timebase_info` が失敗した場合も 0 のままになる。
- 他のバックエンドは、`src/audio_pulse.c` の `monotonic_time_us` / `capture_timestamp_us` が `CLOCK_MONOTONIC` を、`src/audio_pipewire.c` の `capture_timestamp_us` / `stream_time_us` が `pw_buffer.time` / `pw_stream_get_nsec` を、`src/capture_wasapi.rs` の `timestamp_for_packet` / `qpc_position_to_micros` が QPC を基点とする単調時計を使っており、0 はキャプチャ時刻を表さない。セッション途中で 0 が混入すると、直前のタイムスタンプより小さくなり単調増加が壊れる。
- `src/common.rs` の `AudioFrame.timestamp_us` / `AudioFrameOwned.timestamp_us` の doc は単位 (マイクロ秒) だけを書き、`src/audio.h` のコールバック共通仕様にはタイムスタンプの記述自体が無い。基準時刻・単調性・バックエンド依存性が書かれておらず、利用者が壁時計と比較したり、バックエンド間で比較したりする誤用を招く。
- `skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節は、CoreAudio の基準を `AudioTimeStamp::mHostTime` (ホスト時刻) とし、ホスト時刻が無効なパケットは 0 になると記載している。既知の制限事項にも「CoreAudio のタイムスタンプ 0」があり、修正後は実装と食い違う。
- 同節は PulseAudio / PipeWire / WASAPI について「セッション内で狭義単調増加」「`start` のたびに補間の状態をリセットする」と記載しており、CoreAudio も同じ契約に揃える必要がある。
- `tests/test_device_timing.rs` の `verify_capture_timestamps` は、連続するフレームのタイムスタンプが単調増加し、直前のフレームの音声時間と 1 ms 以内で一致することを検証している。ただし、`timestamp_us` が 0 でないことは明示的に検証していない。

## 設計方針

- `src/audio_coreaudio.m` の `struct AudioSession` に、直前のタイムスタンプ、直前のフレーム数、および直前の値の有無を保持するフィールドを追加する。
- `audio_coreaudio_session_start` で、`running` を 1 にする前に前回の実行のタイムスタンプ状態をリセットする。PulseAudio の `audio_pulse_session_start`、PipeWire の `audio_pipewire_session_start`、WASAPI の `capture_thread_func` も `start` のたびに状態をリセットしており、契約の「1 回の `start` から `stop` まで」と揃える。
- `audio_input_callback` のタイムスタンプ算出を次のとおり変更する。
  - `kAudioTimeStampHostTimeValid` が立ち、`mach_timebase_info` が成功し、`timebase.denom` が 0 でない場合は、`start_time->mHostTime` をマイクロ秒へ換算した値を使う。
  - ホスト時刻が無効な場合、または `mach_timebase_info` が失敗した場合、または `timebase.denom` が 0 の場合は、直前のタイムスタンプに直前のフレーム数の音声時間を加えた値を使う。
  - セッション先頭で直前の値が無く、ホスト時刻を使えない場合（`kAudioTimeStampHostTimeValid` が無い、`mach_timebase_info` が失敗する、または `timebase.denom` が 0）は、`mach_absolute_time` をマイクロ秒へ換算した値から、そのコールバックのフレーム数の音声時間を引いた値を使う。`mach_timebase_info` が失敗した場合、または `timebase.denom` が 0 の場合は `clock_gettime(CLOCK_MONOTONIC)` で取得した時刻をマイクロ秒へ換算した値から、同じ音声時間を引いた値を使う。コールバックはバッファが埋まった後に呼ばれるため、現在時刻からバッファ長を引くことでパケット先頭フレームの時刻を近似する。
  - 直前のタイムスタンプに音声時間を加える計算は、`INT64_MAX` を超える場合は `INT64_MAX` に飽和させる。算出した値が直前のタイムスタンプ以下になる場合は、直前のタイムスタンプ + 1 マイクロ秒にクランプする。`INT64_MAX` に達している場合は `INT64_MAX` を返す。
  - 算出した値が 0 以下の場合は 1 にする。
  - ホスト時刻と `mach_absolute_time` のマイクロ秒換算は、`uint64_t` の乗算がオーバーフローしないよう 128 bit の中間値を使い、`INT64_MAX` を超える場合は `INT64_MAX` に飽和させる。`clock_gettime` を使うため、`src/audio_coreaudio.m` に `<time.h>` を include する。
- `src/audio.h` のコールバック共通仕様と、`src/common.rs` の `AudioFrame.timestamp_us` / `AudioFrameOwned.timestamp_us` の doc に、次の契約を明記する。
  - キャプチャのコールバックで渡される値は、パケット先頭フレームのキャプチャ時刻を表すマイクロ秒値であり、0 より大きいこと。
  - 値は 1 回の `start` から `stop` までの間で狭義単調増加すること。ただし `INT64_MAX` に達した場合は `INT64_MAX` を返すこと。`stop` 後に再度 `start` した場合は、直前の実行の値との大小関係を保証しないこと。
  - 基準時刻はバックエンド固有であり、壁時計ではなく、バックエンド間でも比較できないこと。
  - `AudioFrameOwned.timestamp_us` は、キャプチャのコールバックで渡された `AudioFrame` を `AudioFrame::to_owned()` で変換した場合、同じ契約を引き継ぐこと。利用者が手動で構築した `AudioFrame` / `AudioFrameOwned` の値には適用しないこと。
- `skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節を更新し、CoreAudio の基準と単調性を実装に合わせる。既知の制限事項から「CoreAudio のタイムスタンプ 0」を削除する。この節は `issues/0055-bug-capture-silence-frame-handling.md` も更新するため、無音・データ穴の記述と統合する。
- `tests/test_device_timing.rs` の `verify_capture_timestamps` に、先頭フレームを含む各フレームの `timestamp_us` が 0 より大きいことを検証するアサーションを追加する。macOS の Device Test ではマイクのアクセス許可がないため `capture_timestamps_track_audio_time` がスキップされ、`ci` の macOS も入力デバイスが無い場合はスキップする。CoreAudio の通常経路も、コードレビューと macOS 実機での手動確認で補う。フォールバック分岐自体は実機でホスト時刻が無効になる状況を再現しにくいため、`audio_input_callback` のコードレビューで確認する。
- `CHANGES.md` の `## develop` に `[FIX]` エントリを追加する。

## 関連 issue

- `issues/closed/0044-bug-wasapi-capture-timestamp.md`: WASAPI 側のタイムスタンプ修正。
- `issues/closed/0046-test-device-timing.md`: 実機のタイムスタンプ検証テストの追加。
- `issues/0055-bug-capture-silence-frame-handling.md`: 無音・データ穴の扱い。`skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節、`common.rs` / `audio.h` のコールバック契約も更新するため、実装時は本 issue の記述と統合する。
- `issues/0056-bug-coreaudio-session-robustness.md` と `issues/0088-bug-coreaudio-async-stop.md`: `audio_coreaudio_session_start` / `audio_coreaudio_session_stop` の状態管理を変更する。先に実装された場合は、その状態管理に合わせてタイムスタンプ状態のリセットを追加する。
- `issues/0072-doc-public-api-contracts.md`: 公開 API の rustdoc 契約。`AudioFrame` の他の契約を扱うため、本 issue のタイムスタンプ契約と整合させる。

## 完了条件

- CoreAudio のキャプチャで `timestamp_us` が 0 にならず、1 回の `start` から `stop` までの間で狭義単調増加する。`start` のたびにタイムスタンプ状態がリセットされる。macOS 実機でこれを確認する。
- 契約が rustdoc と `audio.h` に書かれ、`AudioFrameOwned.timestamp_us` の手動構築時の扱いも明記されている。
- `skills/shiguredo-audio-device/SKILL.md` のタイムスタンプ節と既知の制限事項が実装と一致している。
- ホスト時刻と `mach_absolute_time` の換算が `uint64_t` の乗算でオーバーフローせず、`INT64_MAX` を超える場合は飽和する。
- `tests/test_device_timing.rs` に `timestamp_us > 0` の検証が追加され、`cargo fmt --all -- --check` / `cargo clippy --workspace --all-targets -- -D warnings` / `cargo test --workspace` が通る。
- `CHANGES.md` の `## develop` に `[FIX]` エントリが追加されている。
