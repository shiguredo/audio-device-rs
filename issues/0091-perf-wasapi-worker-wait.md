# WASAPI ワーカーの 10 ms タイムアウト起床と WAIT_FAILED の再試行を修正する

- Created: 2026-11-25
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-wasapi-worker-wait
- Polished: 2026-11-29

## 目的

WASAPI のキャプチャ・再生ワーカーが、イベント駆動であるにもかかわらず
10 ms のタイムアウトで待機し、毎秒約 100 回起床している。停止要求の伝達は
`SetEvent` で行うため、停止のための 10 ms タイムアウトは不要である。ただし
`SetEvent` が失敗した場合に join が無限に待つことと、0089 のデバイス無効化
検出のため、監視用のタイムアウトは 100 ms 以上残す。あわせて `WAIT_FAILED`
を `continue` で握り潰しているため、イベントハンドルが無効になると 100% CPU
のビジーループになる。待機方法と異常系の扱いを修正する。

## 現状

`src/capture_wasapi.rs` の `capture_thread_func` と
`src/playback_wasapi.rs` の `playback_thread_func` は、どちらも
`WaitForSingleObject(event_handle, 10)` で 10 ms のタイムアウト付き待機を
行う。`src/capture_wasapi.rs` の `WasapiCaptureImpl::stop` /
`src/playback_wasapi.rs` の `WasapiPlaybackImpl::stop` は
`SetEvent(session.event_handle)` でワーカーを起こしているため、タイムアウトは
停止要求の伝達には使われていない。ただし `SetEvent` の戻り値は `let _ =` で
捨てており、失敗しても join する。ハンドルが有効なまま `SetEvent` が失敗すると、
タイムアウトを完全になくした場合にワーカーが待機したままになり、join が
無限に待つ。

待機結果が `WAIT_OBJECT_0` でも `WAIT_TIMEOUT` でもない場合、現在の実装は
`continue` で即座に次の待機へ進む。イベントハンドルが閉じられていると
`WaitForSingleObject` は `WAIT_FAILED` を即座に返すため、待機なしのループに
なる。イベントハンドルに対する `WaitForSingleObject` は `WAIT_ABANDONED` を
返さない（ミューテックス用）が、現在の条件は `WAIT_ABANDONED` も `continue`
にする。

0085 は「`IAudioClient::Start` が既に開始済みの場合は
`AUDCLNT_E_NOT_STOPPED` を返すため、二重起動は起きない」と結論して closed に
なっており、コード変更は行っていない。そのため detach されたスレッドが
閉じたハンドルに対して待機する経路は通常は起きない。それでも、ハンドルが
無効になった場合に `WAIT_FAILED` を即座に返し続ける構造は潜在的な欠陥として
残っている。`stop` の join 条件を `running` ではなくスレッドハンドルの有無に
変更する設計は 0060 にあるが、まだ実装されていない。

無音やデバイス無効化でエンジンがイベントを通知しない状況でも、10 ms ごとに
起床し続けるため、バッテリー駆動端末で消費電力が増える。

## 設計方針

- 待機のタイムアウトを 100 ms 以上に延ばす。`INFINITE` にはしない。
  - 10 ms 周期の起床をなくす
  - `SetEvent` が失敗した場合でも、タイムアウトの経過後にワーカーが
    `running` を確認して終了できるようにする
  - 0089 のデバイス無効化検出は、イベント待機のタイムアウトで定期的に
    HRESULT を確認する設計であり、100 ms 以上のタイムアウトを必要とする
- `WAIT_FAILED` を受けたら `continue` せず、ワーカーを終了する。0089 が
  実装済みの場合は、待機結果を 0089 の `Arc<AtomicI32>` に格納してから
  `running` を false にする。0089 が未実装の場合は、`running` を false に
  して終了する。`WAIT_ABANDONED` はイベントハンドルでは返らないが、防御的に
  同じ扱いにする
- イベントハンドルは、ワーカーがハンドルを使わなくなった後に閉じる。現行の
  `Drop` は `stop` の後に `CloseHandle` する。`stop` が join する通常経路では、
  ハンドルはワーカーの終了後に閉じられる。`WAIT_FAILED` でワーカーが自力
  終了する経路では、ワーカーは `running` を false にした後にハンドルを
  使わない。`stop` の join と停止処理（`IAudioClient::Stop` / `Reset`）の
  条件を `running` ではなくスレッドハンドルの有無に変更するのは 0060 の
  範囲とし、本 issue では変更しない
- 停止要求から join までの時間が、10 ms タイムアウトに依存しないことを
  確認する。`SetEvent` が失敗した場合は、監視用タイムアウトの経過後に
  join が戻る

## 完了条件

- キャプチャ・再生のワーカーが、イベント待機で 10 ms ごとに起床しない。
  待機のタイムアウトは 100 ms 以上である
- `WAIT_FAILED` / `WAIT_ABANDONED` を受けたワーカーがビジーループに入らず、
  `running` を false にして終了する
- 通常の停止経路では、`stop` が `SetEvent` でワーカーを起こし、join まで
  有限時間で戻る。`SetEvent` が失敗した場合も、監視用タイムアウトの経過後に
  join が戻る。`WAIT_FAILED` でワーカーが自力終了した場合は、`stop` は join
  しないが、ワーカーは既に待機を終えている
- 0089 が実装済みの場合は、`WAIT_FAILED` で停止したセッションの `error()` が
  `Some(Error::SessionInvalidated)` を返す
- Windows 実機で停止・再開始を繰り返すテスト、またはコードレビューで
  待機結果の分岐とハンドルの有効期間を確認する
- `cargo clippy --target x86_64-pc-windows-msvc` が通る
