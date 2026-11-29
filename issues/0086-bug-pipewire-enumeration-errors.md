# PipeWire の列挙が同期要求と main loop の失敗を検査しない

- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-pipewire-enumeration-errors
- Polished: 2026-11-29

## 目的

`audio_pipewire_enumerate_devices` が `pw_core_sync` と `pw_main_loop_run` の
戻り値を捨てているため、同期要求の送信に失敗すると列挙が永久に戻るか、
エラーで終了した main loop を「デバイス 0 件の成功」として返す。呼び出し側が
ハングや空リストの成功を区別できるようにする。

## 現状

`audio_pipewire_enumerate_devices` は `pw_core_sync` の戻り値を
`ctx.pending_sync` にそのまま代入し、`enum_core_done` は
`seq == ctx.pending_sync` のときだけ `pw_main_loop_quit` を呼ぶ。

PipeWire の `pw_core_sync` は失敗時に `-ENOTSUP` などの負の値を返す。負の値は
`done` の `seq` と一致しないため、`pw_main_loop_run` が永久に戻らない。
`ctx.pending_sync` は 0 で初期化され、`enum_core_done` は「未設定」と
「設定済み」を明示的に区別していない。

また `pw_main_loop_run` の戻り値を捨てている。エラーで戻った場合も
`*devices` / `*count` を設定して 0 を返すため、Rust 側の
`FfiDeviceListImpl::enumerate` は列挙成功として扱う。

0058 はサーバ切断時の `done` 未到着とタイムアウトを扱っている。本 issue は
同じ関数のうち、同期要求そのものの失敗と main loop の失敗を扱う。

## 設計方針

- `ctx.pending_sync` を「未設定」を表す `-1` で初期化する
- `EnumerateContext` に `done_received` を追加する
- `enum_core_done` は `ctx.pending_sync >= 0 && seq == ctx.pending_sync` の
  ときだけ `done_received` を真にし、`pw_main_loop_quit` を呼ぶ
- `pw_core_sync` の戻り値が負なら、列挙済みの `ctx.devices` を
  `audio_pipewire_free_devices` で解放し、`AudioPipeWireResult` の負の値を返す
- `pw_main_loop_run` の戻り値を保持し、負なら `ctx.devices` を解放して
  負の値を返す。0 以上でも `done_received` が偽なら、列挙が完了していない
  ものとしてエラーにする
- エラー終了時は `audio_pipewire_free_devices` を呼び、Rust 側の
  `FfiDeviceListImpl::enumerate` が `ret < 0` で受け取れるようにする。
  戻り値は既存の `AudioPipeWireResult` の負の値を使う。現行の Rust 側は
  `ret < 0` だけを判定するため、この issue の範囲では値の種類を問わない。
  値ごとの `Error` への写像は 0068 で扱う
- エラーで戻る場合も、正常終了と同じ順序で `registry_listener` の remove、
  `registry` proxy の destroy、`core_listener` の remove、`core` の
  disconnect、`context` の destroy、`main_loop` の destroy を行う
- エラーで戻る場合、`*devices` は NULL、`*count` は 0 のままにする。
  解放済みの `ctx.devices` を `*devices` へ代入しない
- 0058 の core error listener とタイムアウト導入とは独立に実装できるが、
  同じ `audio_pipewire_enumerate_devices` を変更するため、ブランチの競合に
  注意する

## 完了条件

- `pw_core_sync` が負の値を返した場合、`audio_pipewire_enumerate_devices` が
  有限時間で負の値を返し、列挙済みデバイスと PipeWire のリソースを解放する
- `pw_main_loop_run` が負の値を返した場合、同じく負の値を返し、列挙済み
  デバイスと PipeWire のリソースを解放する
- `done_received` が偽のまま `pw_main_loop_run` が戻った場合、空リストを
  成功として返さず負の値を返す
- エラーで戻る場合、`*devices` は NULL、`*count` は 0 のままである
- `FfiDeviceListImpl::enumerate` が負の戻り値をエラーとして返す
- `cargo test --workspace --no-default-features --features default-pipewire` が通る
