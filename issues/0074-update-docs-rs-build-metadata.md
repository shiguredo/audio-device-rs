# docs.rs 向けのビルド設定を追加する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/update-docs-rs-build-metadata
- Polished: 2026-12-05

## 目的

docs.rs のビルド対象を `x86_64-unknown-linux-gnu` に限定し、macOS ターゲットのクロスコンパイルで失敗しないようにする。

## 現状

- `Cargo.toml` に `[package.metadata.docs.rs]` が無い。docs.rs の metadata 仕様 (<https://docs.rs/about/metadata>) では `targets` を省略すると `x86_64-unknown-linux-gnu` / `aarch64-apple-darwin` / `x86_64-pc-windows-msvc` / `aarch64-unknown-linux-gnu` / `i686-pc-windows-msvc` の 5 ターゲットをビルドする。2026.4.0 の docs.rs ビルドログでは `x86_64-unknown-linux-gnu` のみをビルドしている。
- `build.rs` の `build_coreaudio` は `audio_coreaudio.m` を `cc` でコンパイルし、AudioToolbox / CoreAudio / Foundation をリンクする。docs.rs が `aarch64-apple-darwin` をビルド対象に含めると、Linux ホストからのクロスビルドになり、crates-build-env の linux イメージに Apple SDK が無いため失敗する。README の docs.rs バッジのリンク先がビルド失敗ページになる恐れがある。
- `x86_64-unknown-linux-gnu` は docs.rs のビルド環境 (crates-build-env の linux イメージ) に `libclang-dev`、`libpulse-dev`、`pkg-config` が含まれ、2026.4.0 の docs.rs ビルドで成功している。`build.rs` は `DOCS_RS` を考慮した分岐を持たない。

## 設計方針

- `[package.metadata.docs.rs]` に次の設定を追加し、`targets` を省略した場合の仕様上の既定値 (5 ターゲット) に依存せず、既定ターゲットだけをビルドする。

  ```toml
  [package.metadata.docs.rs]
  default-target = "x86_64-unknown-linux-gnu"
  targets = []
  ```

- `all-features`、`no-default-features`、`features` は指定せず、デフォルト feature のみをビルドする。docs.rs のビルド環境 (crates-build-env の linux イメージ) には `libpipewire-0.3-dev` が含まれないため、`pipewire` を有効にしない。
- `build.rs` に `DOCS_RS` 分岐は追加しない。docs.rs のビルド環境 (crates-build-env の linux イメージ) には `libclang-dev`、`libpulse-dev`、`pkg-config` が含まれ、`x86_64-unknown-linux-gnu` のみをビルドするため、C コンパイルと bindgen はそのまま実行できる。docs.rs のビルドが失敗した場合にのみ、`DOCS_RS` を見て C コンパイルと bindgen を省略する分岐を検討する。追加する場合はバックエンドの cfg と矛盾しないようにする。
- 本 issue では `Cargo.toml` の `include` を変更しない。`cargo package --list` で `build.rs` と `src/` 配下のファイルが含まれることを確認する。README の `docs/LINUX.md` へのリンクは GitHub の絶対 URL であり、`docs/` を同梱しなくても解決できる。README のリンクと `docs/` の同梱は本 issue の対象外とする。
- この変更を含むリリース後に docs.rs のビルド結果と README の docs.rs バッジを確認する。

## 完了条件

- `Cargo.toml` に `[package.metadata.docs.rs]` が追加され、`default-target = "x86_64-unknown-linux-gnu"` と `targets = []` が設定され、`all-features`、`no-default-features`、`features` は指定されていない。
- `cargo package --list` に `build.rs` と `src/` 配下のファイルが含まれ、docs.rs のビルドに必要なファイルが欠けていない。
- この変更を含むリリース後に docs.rs のビルドが成功し、README の docs.rs バッジのリンク先がビルド成功したドキュメントを表示することを確認する。
