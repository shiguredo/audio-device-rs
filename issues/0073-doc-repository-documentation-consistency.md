# ドキュメントとコード内のコメントやメッセージの記述を実装に合わせる

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/update-repository-documentation
- Polished: 2026-12-05

## 目的

リポジトリ内のドキュメント、コード内のコメント、設定ファイルのコメント、`build.rs` の panic メッセージのうち、実装と食い違っている箇所を修正する。

## 現状

- `docs/LINUX.md` はビルドコマンドと feature の説明を README と重複して持っている。ビルドコマンドの内容は現時点で一致しているが、`default-*` の記述だけが食い違っている。
- `docs/LINUX.md` の「`default-*` feature はプラットフォームごとに 1 つだけ有効にすること。」は、`build.rs` が 0 個を許容し、README が「1 つまで有効にできます」「1 つも有効にしない場合」と書いている実態と一致しない。
- `build.rs` の `enable_default_count >= 2` の panic メッセージは `Multiple default backends selected. Enable exactly one default-* feature.` で、0 個を許容する実装と一致しない。
- `CHANGES.md` の `## 2026.4.0` にある NUL バイトを含む `device_id` の `[CHANGE]` は macOS / Linux だけを対象にしており、`src/device_wasapi.rs` の `get_device_by_id` が Windows でも NUL バイトを拒否して `Error::InvalidDeviceId` を返すことを記載していない。
- `audio_coreaudio.m` / `audio_pulse.c` / `audio_pipewire.c` の `written > 0` の分岐のコメント「Rust 側の共通変換関数がバッファ末尾をゼロ埋めしている」は、C バックエンドが知り得ない Rust の実装を説明しており、`CODEBASE.md` のモジュール責務の原則に反する。
- `audio_pipewire.c` の `enum_registry_global` のコメント「Audio/Source と Audio/Sink を対象にする (monitor を除外する)」は、実装に monitor を判定する条件が無いため一致しない。`media.class` が `Audio/Source` / `Audio/Sink` のノードを対象にするだけである。
- `Cargo.toml` の `nojson` のコメント「テスト用途で利用」は、`nojson` を使っているのが `examples/device_info.rs` と `examples/device_list.rs` だけである実態と一致しない。

README の次の記述と、`CHANGES.md` の MSRV の記述は既に整合しているため、本 issue では変更しない。

- README のランタイム依存、ビルド要件、`docs/LINUX.md` へのリンク、`default-*` の記述は実装と一致している。
- `CHANGES.md` の `## develop` は空で、MSRV は `## 2026.4.0` に 1.95、`## 2026.3.0` に 1.93 と別セクションに分かれており、重複は無い。

PulseAudio の「start はサーバが応答しない場合、無期限にブロックする」という記述は C ヘッダにあり、公開 rustdoc には無い。公開 rustdoc へのブロック条件の記載は 0059 と 0072 が担う。`CHANGES.md` の `## 2026.4.0` の `### misc` にある `[UPDATE] ... ドキュメントに記載する` はリリース済みの記録であり、0059 の方針に従って変更しない。本 issue では扱わない。

## 設計方針

- `docs/LINUX.md` の `default-*` の記述を「プラットフォームごとに 1 つまで (0 個でもよい) 有効にできる。同じプラットフォームで 2 つ以上有効にするとビルドに失敗する。」に合わせ、README の「1 つまで有効にできます」「1 つも有効にしない場合」の記述と矛盾しないようにする。
- `build.rs` の panic メッセージを `Multiple default backends selected. Enable at most one default-* feature.` にする。`enable_default_count >= 2` の条件は変更しない。
- `CHANGES.md` の `## 2026.4.0` の NUL バイトの `[CHANGE]` を、macOS / Linux / Windows を対象にした記述に変更する。macOS / Linux の `Error::NullPointer` の記述はサブ項目に残す。新しいエントリは追加しない。
- `audio_coreaudio.m` / `audio_pulse.c` / `audio_pipewire.c` の 3 箇所のコメントを、C バックエンドから見た契約に直す。例: 「written > 0 の場合はバッファ全体が有効なデータで埋まっている前提で再生する」。Rust の関数名や実装には触れない。
- `audio_pipewire.c` の列挙コメントから「(monitor を除外する)」を削除し、「Audio/Source と Audio/Sink を対象にする」にする。monitor を除外する実装の追加は本 issue では行わない。
- `Cargo.toml` の `nojson` のコメントを「依存ゼロの軽量 JSON パーサ／シリアライザ。examples の JSON 出力で利用」に変更する。
- 本 issue では README を変更しない (rustdoc との突き合わせは 0072 が担う)。`Cargo.toml` の `include` も変更しない。README の `docs/LINUX.md` へのリンクは GitHub の絶対 URL であり、`docs/` を同梱しなくても crates.io で解決できる。
- `docs/LINUX.md` と README のビルドコマンドの重複は解消しない。両方の記述が実装と一致していることだけを確認する。

## 完了条件

- `docs/LINUX.md` の `default-*` の記述が「1 つまで (0 個でもよい)」であり、README の記述と矛盾しない。
- `docs/LINUX.md` と README のビルドコマンドが一致している。
- `build.rs` の panic メッセージが `at most one` であり、0 個を許容する条件と一致する。
- `CHANGES.md` の `## 2026.4.0` の NUL バイトの `[CHANGE]` が macOS / Linux / Windows を対象にしており、macOS / Linux の `Error::NullPointer` の記述がサブ項目に残っている。
- `audio_coreaudio.m` / `audio_pulse.c` / `audio_pipewire.c` の `written > 0` のコメントが、Rust の実装を参照せず C バックエンドの契約だけを説明している。
- `audio_pipewire.c` の列挙コメントが `media.class` による対象の説明だけになっており、monitor を除外するという記述が無い。
- `Cargo.toml` の `nojson` のコメントが examples の利用実態と一致している。
- `CHANGES.md` の `## 2026.4.0` の `### misc` にある PulseAudio の `[UPDATE]` エントリは変更されていない。
- README と `Cargo.toml` の `include` は変更されていない。
- `cargo test --workspace` と `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps` が通る。

## 関連 issue

- PulseAudio の start / 列挙のタイムアウトと rustdoc の記述: `issues/0059-bug-pulseaudio-liveness.md`
- 公開 API の rustdoc の契約 (ブロック条件を含む): `issues/0072-doc-public-api-contracts.md`
- docs.rs のビルド設定と `Cargo.toml` の `include`: `issues/0074-update-docs-rs-build-metadata.md`
- `build.rs` の他の panic メッセージ: `issues/0077-update-dev-tooling-and-build-script.md`
- 他のコメント修正: `issues/0080-remove-dead-code-and-unused-configs.md`
