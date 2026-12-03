# PipeWire の列挙ハング・バッファ境界処理・非同期障害通知の不備を修正する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-pipewire-boundary-handling
- Polished: 2026-12-04

## 目的

PipeWire バックエンドの次の不備を修正する。

- デバイス列挙がサーバ切断時に永久に戻らない
- キャプチャのバッファ境界処理が `spa_chunk` の契約に従っていない
- `spa_format_audio_raw_build` の失敗が検査されていない
- `pw_buffer.requested` のバージョン判定が誤っている
- セッション開始後の非同期障害が利用者へ伝わらず、そのことが rustdoc に書かれていない

## 現状

- `audio_pipewire_enumerate_devices` は `pw_main_loop_run` を `enum_core_done` だけで終了させており、core の error listener もタイムアウトも無い。サーバが `done` を返す前に切断すると永久に戻らない。`enum_core_events` は `.done` のみを登録している。
- `on_process` (キャプチャ) は `spa_buf->datas[0].data` から直接読み、`chunk->size` を `maxsize` にクランプするだけで、`chunk->offset` と `chunk->stride` を参照していない。PipeWire の `spa_chunk.offset` は「有効データの先頭」であり、`data + (offset % maxsize)` から読む必要がある。`offset` を考慮しないため、`offset` が 0 でないバッファでは先頭の無効データを読む。`SPA_CHUNK_FLAG_CORRUPTED` などの flags も確認していない。
- `spa_format_audio_raw_build` の戻り値 (失敗時 NULL) を検査せず、`params[0]` に入れて `pw_stream_connect` へ渡している。
- `SPA_CHUNK_FLAG_EMPTY` は PipeWire 0.3.53 で追加されたため、0.3.49 のヘッダには存在しない。0.3.49 でビルドするには、このフラグを判定に使わないか、`PW_CHECK_VERSION(0, 3, 53)` で囲む必要がある。
- `pw_buffer.requested` のバージョン判定が `PW_CHECK_VERSION(0, 3, 49)` になっているが、`requested` フィールドは 0.3.50 で追加された。0.3.49 のヘッダではコンパイルできない。
- セッションの非同期障害 (`core_error`) は開始待ちの `wait_for_stream_ready` の中でしか参照されず、開始成功後の障害は利用者へ伝わらない。`on_stream_state_changed` も `PW_STREAM_STATE_ERROR` / `PW_STREAM_STATE_UNCONNECTED` で thread loop をシグナルするだけで、開始成功後に状態を確認する経路が無い。Rust 側の `FfiCaptureImpl::stop` / `FfiPlaybackImpl::stop` は C の `session_stop` の戻り値を捨てているため、C 側で `stop` からエラーを返しても公開 API には届かない。

## 設計方針

- デバイス列挙に core の error listener とタイムアウト (ウォッチドッグ) を追加し、サーバ切断時にエラーで戻るようにする。タイムアウトは既存の `STREAM_STATE_TIMEOUT_SEC` と同じ 10 秒を上限とする。タイムアウトまたは core エラーで戻る場合は、列挙済みの `ctx.devices` を `audio_pipewire_free_devices` で解放してから負の値を返す。戻り値はタイムアウトが `AUDIO_PIPEWIRE_ERROR_TIMEOUT` (-9)、core エラーが `AUDIO_PIPEWIRE_ERROR_CORE` (-12) とし、0068 の写像と一致させる。エラー時は `*devices` を NULL、`*count` を 0 のままにする。`pw_core_sync` の戻り値と `pw_main_loop_run` の戻り値の検査は 0086 で扱う。
- キャプチャの process コールバックで `chunk->offset` を `maxsize` で剰余した値を `offset` とし、`data + offset` から読む。`size` は `maxsize - offset` にクランプする。`maxsize` が 0 の場合はそのバッファをスキップする。
- `stride` が 0 以外で `frame_size` (`2 * channels`) と異なる場合は、そのバッファをスキップする。`stride` が 0 の場合は `frame_size` として扱う。
- `SPA_CHUNK_FLAG_CORRUPTED` が立つバッファはスキップする。`SPA_CHUNK_FLAG_EMPTY` が立つバッファもスキップせず、そのまま渡す。`SPA_CHUNK_FLAG_EMPTY` は PipeWire 0.3.53 で追加されたため、0.3.49 でもビルドできるよう判定には使わない（`SPA_CHUNK_FLAG_CORRUPTED` のみを検査する）。
- `spa_format_audio_raw_build` の NULL を検査して失敗させる。キャプチャ・再生の両方の `start` で `params[0]` を検査し、NULL の場合は `pw_stream_connect` を呼ばない。戻り値は `AUDIO_PIPEWIRE_ERROR_STREAM_CONNECT` (-6) とし、0068 の写像で `Error::SessionStartFailed` になるようにする。
- `PW_CHECK_VERSION(0, 3, 49)` を `PW_CHECK_VERSION(0, 3, 50)` に修正する。0.3.49 では `requested` を使わず、`max_frames` にフォールバックする。
- 開始後の非同期障害 (core エラーやストリーム状態の ERROR / UNCONNECTED) は公開 API では通知しない。`core_error` は開始待ちの `wait_for_stream_ready` で使う既存の動作を維持し、`AudioCaptureSession` / `AudioPlaybackSession` の rustdoc に「開始後の非同期障害は通知されない」ことと、非同期障害が起きた後に `stop` して `start` し直す必要があることを明記する。`FfiCaptureImpl::stop` / `FfiPlaybackImpl::stop` と `AudioCaptureSession::stop` / `AudioPlaybackSession::stop` のシグネチャは変更しない。
- `CHANGES.md` の `## develop` に、列挙のタイムアウト・core エラー、バッファ境界処理、format pod の NULL 検査、`requested` のバージョン判定の修正を `[FIX]` エントリとして追加する。公開 API のシグネチャは変更しないため `[CHANGE]` は追加しない。rustdoc の変更は `CHANGES.md` のエントリに含めない。

## 完了条件

- PipeWire サーバが列挙中に切断しても `AudioDeviceList::enumerate_pipewire()` が有限時間でエラーを返す。タイムアウトは `AUDIO_PIPEWIRE_ERROR_TIMEOUT`、core エラーは `AUDIO_PIPEWIRE_ERROR_CORE` を返す。エラー時は列挙済みのデバイスが解放され、`*devices` は NULL、`*count` は 0 のままである。
- `chunk->offset` を `maxsize` で剰余した値を考慮し、剰余後の `offset` とクランプ後の `size` の和が `maxsize` を超えないデータ読み出しになっている。`maxsize` が 0 の場合はスキップする。
- `stride` が 0 以外で `frame_size` と異なるバッファはスキップされる。`stride` が 0 の場合は `frame_size` として扱う。
- `SPA_CHUNK_FLAG_CORRUPTED` のバッファはスキップされる。`SPA_CHUNK_FLAG_EMPTY` のバッファはスキップせず、そのまま渡す。
- キャプチャ・再生の両方で、NULL の format pod を `pw_stream_connect` に渡さない。
- PipeWire 0.3.49 でビルドが壊れない。`requested` の判定は `PW_CHECK_VERSION(0, 3, 50)` とし、0.3.49 のヘッダに存在しない `SPA_CHUNK_FLAG_EMPTY` を判定に使わない。
- 開始後の非同期障害 (core エラーやストリーム状態の ERROR / UNCONNECTED) が通知されないことと、非同期障害が起きた後に `stop` して `start` し直す必要があることが `AudioCaptureSession` / `AudioPlaybackSession` の rustdoc に明記されている。`stop` のシグネチャは変更しない。
- `CHANGES.md` の `## develop` に `[FIX]` エントリが追加されている。公開 API のシグネチャは変更しないため `[CHANGE]` は追加されていない。rustdoc の変更は `CHANGES.md` のエントリに含まれていない。
- テストまたは再現手順が追加され、CI の PipeWire ジョブと同じ `cargo test --workspace --no-default-features --features default-pipewire` が通る。
