# CoreAudio が AudioQueue の非同期停止を検出できない

- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-coreaudio-async-stop
- Polished: 2026-11-29

## 目的

CoreAudio はデバイス取り外しやハードウェア再構成で `AudioQueue` が自発的に
停止しても、C 側の `AudioSession` / `PlaybackSession` の `running` を
実行中のまま保持する。Rust 側の `FfiCaptureImpl` / `FfiPlaybackImpl` の
`running` も `stop` するまで真のままである。コールバックが止まったことを
利用者が取得する手段がなく、セッションガードを保持したまま待ち続けることに
なる。キューが実際に動作しているかを検出し、`start` で再開始できるように
する。再開始できない場合は `start` が失敗を返す。

## 現状

`audio_coreaudio_session_start` / `audio_coreaudio_playback_session_start` は
`atomic_load(&session->running)` が真なら 0 を返す。`audio_coreaudio.m` には
`AudioQueueAddPropertyListener` と `kAudioQueueProperty_IsRunning` の参照がなく、
`AudioQueueGetProperty` でキューの実際の状態を取得する箇所もない。

macOS SDK の `AudioQueue.h` は、`kAudioQueueProperty_IsRunning` の値が
「システムによるオーディオデバイスの停止・開始」でも変化し得ると記載している。
`AudioQueueAddPropertyListener` は、このプロパティの変化時に listener を呼ぶ。
デバイス取り外しなどでキューが停止しても、listener がないため `session->running`
は 1 のまま残る。

セッションガードが生存している間は `start` を呼べないため、利用者は
コールバックが止まったことに気づいて `stop` するまで待つしかない。
`stop` を呼べばローカルの `running` は 0 になり、`AudioQueueStop(queue, true)` が
呼ばれるが、その必要があることを利用者が知る手段がない。セッションガードを
`std::mem::forget` した場合や、C のセッション API を直接使う場合は
`session->running` が 1 のままなので、次の `start` は 0 を返して
`AudioQueueStart` を呼ばず、コールバックが来ない状態を残す。

0056 は start 失敗後のバッファ回収を扱っている。0056 はまだ実装されておらず、
`audio_coreaudio.m` に `AudioQueueReset` は存在しない。本 issue は、
start / stop の呼び出しとは独立に起きるキューの停止を検出する部分を扱う。

## 設計方針

- `AudioSession` / `PlaybackSession` の作成時に `kAudioQueueProperty_IsRunning` を
  監視する property listener を登録する。`AudioQueueAddPropertyListener` が
  失敗した場合は、キューを dispose して `create` が NULL を返す
- listener は通知を受けたら `AudioQueueGetProperty(kAudioQueueProperty_IsRunning)`
  で実際の値を取得する。0 のときだけ `running` を 0 にして
  `AudioQueueReset` を呼び、enqueue 済みのバッファを回収する。1 のときは
  何もしない。`running` を 1 にするのは `start` の責務とする。
  `AudioQueueGetProperty` が失敗した場合は `running` を変更しない
- `running` を 0 にしてから `AudioQueueReset` を呼ぶ。逆順にすると、reset 中に
  呼ばれるコールバックがバッファを再 enqueue する可能性がある
- property listener は start / stop と非同期に呼ばれる。start が enqueue した
  バッファを listener の `AudioQueueReset` が消さないように、セッションに
  mutex を持たせ、start / stop と listener の状態更新および
  `AudioQueueReset` を排他する。listener が mutex を取得できない場合は
  何もしない。次の start が実際の状態を確認して `AudioQueueReset` するため、
  取りこぼしても回復できる
- `start` はローカルの `running` だけで判断せず、
  `AudioQueueGetProperty(kAudioQueueProperty_IsRunning)` で実際の状態を
  確認する。ローカルの `running` が真で実際に動作中なら 0 を返す。停止して
  いる場合とローカルの `running` が偽の場合は、`running` を 0 にして
  `AudioQueueReset` でバッファを回収し、3 本を enqueue して
  `AudioQueueStart` を呼ぶ。これにより、システムがキューを再開して
  ローカルの `running` が偽のまま実際に動作している場合や、前回の start
  失敗でバッファが残っている場合も、二重 enqueue を起こさない。
  `AudioQueueGetProperty` が失敗した場合は -1 を返す。enqueue または
  `AudioQueueStart` が失敗した場合は、`running` を 0 にしてから
  `AudioQueueReset` を呼び、-1 を返す
- `stop` はローカルの `running` が偽でも
  `AudioQueueGetProperty(kAudioQueueProperty_IsRunning)` で実際の状態を
  確認する。`running` を 0 にし、実際に動作中なら
  `AudioQueueStop(queue, true)` を呼ぶ。取得に失敗した場合は
  `AudioQueueStop(queue, true)` を呼ぶ。`AudioQueueStop` が失敗した場合は
  -1 を返す。これにより、listener が `running` を 0 にした後や、システムが
  キューを再開した後でも、`stop` が成功して戻った後にコールバックが来ない
  ことを保証する
- property listener は `audio_coreaudio_session_destroy` /
  `audio_coreaudio_playback_session_destroy` で解除する。`destroy` は
  `running` の値にかかわらず listener を解除し、その後に
  `AudioQueueDispose` を呼ぶ。`stop` では listener を解除しない
- 新しい公開 API は追加しない。`start` が実際の状態を確認して再開始し、
  失敗時は `Error::SessionStartFailed` を返す。`AudioCapture::start` /
  `AudioPlayback::start` と `AudioCaptureSession` / `AudioPlaybackSession` の
  rustdoc に、デバイス取り外しなどでコールバックが止まった場合はセッション
  ガードを drop（`stop`）してから `start` を呼び直す必要があること、
  `start` が失敗する場合はデバイスが利用できないことを明記する
- 0056 の start 失敗時の `AudioQueueReset` と同じ順序を使い、二重 enqueue を
  起こさない。0056 はまだ実装されていないため、本 issue は 0056 と独立に
  実装できる。0056 が先に実装された場合はその reset を再利用する。同じ関数を
  変更するため、ブランチの競合に注意する
- `CHANGES.md` の `## develop` に FIX エントリを追加する。文言は
  `shiguredo-changelog` に従う

## 完了条件

- 外部要因で `AudioQueue` が停止した後、property listener が
  `kAudioQueueProperty_IsRunning` を取得して `running` を 0 にし、
  `AudioQueueReset` で enqueue 済みのバッファを回収する
- 非同期停止の後、利用者がセッションガードを drop（`stop`）してから
  `start` を呼ぶと、再開始に成功するか `Error::SessionStartFailed` を返す。
  `running` が 1 のままの no-op でコールバックが来ない状態を残さない。
  セッションガードを `std::mem::forget` した場合も、`start` が実際の状態を
  確認して再開始するかエラーを返す
- `start` はローカルの `running` が偽のときも `AudioQueueReset` してから
  enqueue し、二重 enqueue を起こさない
- `start` の enqueue または `AudioQueueStart` が失敗した場合、`running` を
  0 にして `AudioQueueReset` してから -1 を返す
- `stop` はローカルの `running` が偽でも実際に動作中なら
  `AudioQueueStop(queue, true)` を呼び、成功した場合は戻った後に
  コールバックが来ない
- property listener と `start` / `stop` の状態更新が排他され、`start` が
  enqueue したバッファを listener が消さない
- `destroy` で property listener が解除され、解除後に `AudioQueueDispose` が
  呼ばれる
- `AudioQueueAddPropertyListener` が失敗した場合に `create` が NULL を返し、
  `AudioQueueGetProperty` が失敗した場合に `start` が -1 を返す
- 新しい公開 API を追加せず、`AudioCapture::start` / `AudioPlayback::start` と
  `AudioCaptureSession` / `AudioPlaybackSession` の rustdoc に、デバイス
  取り外し後に `stop` して `start` し直す必要があることを明記する
- `CHANGES.md` の `## develop` に FIX エントリが追加されている
- デバイス取り外しを再現できる macOS 実機テスト、またはコードレビューで、
  listener の登録・解除、`kAudioQueueProperty_IsRunning` の取得、
  `start` / `stop` の状態確認と `AudioQueueReset` の順序を確認する
- macOS の CI で `cargo fmt --all -- --check`、
  `cargo clippy --workspace --all-targets -- -D warnings`、
  `cargo test --workspace` が通る
