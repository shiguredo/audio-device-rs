# 開発ツール設定と build.rs のメッセージを整備する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/update-dev-tooling-and-build-script
- Polished: 2026-12-05

## 目的

Makefile / prek / build.rs の設定とメッセージを整え、開発環境の挙動を prek と揃える。あわせて、prek のフック構成と Python の設定を追加し、CI の clippy 対象も Makefile / prek と揃える。

## 現状

- `Makefile` の `fuzzing` / `fuzzing-parallel` は `nproc` を使っており、標準の macOS には `nproc` が無い。`make fuzzing` は `nproc` が見つからない旨のエラーを表示したうえで `FORKS=1` にフォールバックして処理を続けるため失敗はしないが、コア数に応じた fork 数を使えず、`echo "Using fork=$$FORKS on $$(nproc) cores"` のコア数も空になる。
- `Makefile` の `fuzzing-parallel` は `FORKS` を計算して表示するが、実際の `cargo fuzz run` には `-fork=1` を渡しており、`FORKS` を使っていない。並列化は `-P <ターゲット数>` で行っている。コメントの「fork 数はコア数に応じて自動調整」も実態と一致しない。
- `Makefile` の `clippy` ターゲットは `cargo clippy --workspace -- -D warnings` で、prek の `cargo clippy --workspace --all-targets -- -D warnings` と対象が異なる。CI の clippy も `cargo clippy --workspace ... -- -D warnings` で `--all-targets` が無い。
- `Makefile` の `fuzzing-parallel` は `fuzz/logs` を生成するが、`.gitignore` に対象が無く、実行前にログを消去していない。`fuzz: fuzzing` は `fuzzing` を呼ぶだけの別名である。
- `prek.toml` の先頭 2 行が英語コメントで `AGENTS.md` の「コメントは全て日本語にすること」に反する。C / Objective-C の formatter と Python の ruff / ty フックが無い。`pyproject.toml` も無いため、ty のフック (`uv check`) はそのままでは動かない。`.markdownlint.jsonc` はどのフックからも参照されていない。
- `build.rs` はサポート外の `target_os` で `panic!` する。メッセージは対象 OS 名だけを示し、対応プラットフォームを示さない。bindgen の `Err` に対するメッセージは `Failed to generate bindings` で、エラー内容は付くがどのバックエンドで失敗したかは示さない。libclang が見つからない場合は bindgen が `Unable to find libclang` で panic するため、これは特定できる。
- `build.rs` は同じ `CARGO_FEATURE_*` の判定と `match target_os` を 2 回書いており、バックエンド追加時に 3 箇所 (check-cfg、1 回目、2 回目) を同期する必要がある。2 回目の `match` の `_` 分岐は 1 回目で panic 済みのため到達しない。片方だけ直す事故が起きやすい。

## 設計方針

- Makefile の `fuzzing` でコア数を 1 回取得し、`nproc 2>/dev/null || sysctl -n hw.ncpu` のフォールバックを使う。取得できない場合は 1 にする。`FORKS` と `echo` の両方で同じコア数を使う。`fuzzing-parallel` の未使用の `FORKS` 計算と `echo` を削除し、コメントを実態 (ターゲットごとに `-fork=1`、ターゲット数を `-P` の並列度にする) に合わせる。
- `Makefile` の `clippy` に `--all-targets` を付け、CI の clippy にも `--all-targets` を付けて、prek の `cargo clippy --workspace --all-targets -- -D warnings` と対象を揃える。
- `.gitignore` に `/fuzz/logs`、`/.venv/`、`/.ruff_cache/`、`/uv.lock` を追加し、`fuzzing-parallel` の実行前に `fuzz/logs` を削除する。`fuzz: fuzzing` を削除し、`.PHONY` から `fuzz` を外す。
- `prek.toml` の先頭 2 行の英語コメントを日本語に置き換える。`#:schema` 行はそのまま残す。
- `prek run --all-files` の既存の指摘として、`CODEBASE.md` の末尾に改行を追加する。
- `.clang-format` を追加し、既存の C / Objective-C コードのスタイル (4 スペースインデント、ポインタは型側) に合わせる。既存の C / Objective-C / ヘッダを `.clang-format` で整形する。prek には clang-format の外部フック (例: `https://github.com/pre-commit/mirrors-clang-format`) を追加し、C / C++ / Objective-C を対象にする。
- prek には ruff の check / format と ty の check の外部フック (例: `https://github.com/astral-sh/ruff-pre-commit` / `https://github.com/astral-sh/ty-pre-commit`) を追加する。ruff の check / format は `canary.py` に限定する。ty のフックは `always_run` と `pass_filenames = false` のためプロジェクト全体を検査するが、Python ファイルは `canary.py` だけなので実質 `canary.py` が対象になる。
- `pyproject.toml` を追加し、`[project]` の `requires-python`、`[tool.ruff]` の `target-version`、`[tool.ruff.lint]` の `select` (UP を含む)、`[tool.ty]` を設定する。ty のフックは `uv check` 経由で動き `pyproject.toml` を必要とするため、これが無いと `prek run --all-files` が失敗する。
- ruff の check / format と ty のフックには `priority` を設定し、`ruff-format` -> `ruff-check` -> `ty` の順に実行する。ty のフックには `args = ["--isolated"]` を付け、`.venv` を生成しない。
- `canary.py` は ruff の指摘 (UP015 / UP045) を解消し、ruff / ty が通る状態にする。`ruff format --check` は現状で通っているため、format の変更は不要である。
- markdownlint は使わない。`.markdownlint.jsonc` を削除する。prek のフックも CI も markdownlint を参照しておらず、現行の設定で既存の `.md` を検査すると既存ファイルが多数失敗するためである。
- `build.rs` は `target_os` と feature からバックエンドの有効状態を 1 つの構造体にまとめ、その結果を cfg の出力と C コンパイル / bindgen の両方で使う。2 回目の `match target_os` と到達しない `_` 分岐を削除する。check-cfg の宣言は cfg 名の一覧から出力する。
- サポート外の `target_os` では、対応プラットフォーム (`macos` / `linux` / `windows`) を明示したメッセージで panic する。bindgen の `Err` にはバックエンド名を含め、libclang の確認を促すメッセージにする。

## 完了条件

- macOS で `make clippy` / `make fuzzing` がエラーなく動作し、`make fuzzing` がコア数に応じた `FORKS` を使う。
- `fuzz/logs` が git 管理対象外になり、`make fuzzing-parallel` の実行前に古いログが削除される。
- `fuzz: fuzzing` の別名が削除され、`.PHONY` に `fuzz` が残っていない。
- `Makefile` の `clippy` と CI の clippy が `--all-targets` で実行される。
- `.gitignore` に `/fuzz/logs`、`/.venv/`、`/.ruff_cache/`、`/uv.lock` が追加されている。
- `prek.toml` の先頭 2 行のコメントが日本語になり、`#:schema` 行は残り、`prek validate-config` が通る。
- `.clang-format` が追加され、C / Objective-C / ヘッダが整形されている。clang-format フックが C / C++ / Objective-C を対象にする。
- `pyproject.toml` が追加され、`[tool.ruff]` / `[tool.ty]` の設定が ruff / ty のフックから参照される。
- ruff の check / format と ty のフックが `priority` で `ruff-format` -> `ruff-check` -> `ty` の順に実行され、ty のフックが `--isolated` で `.venv` を生成しない。
- ruff の check / format が `canary.py` に限定して追加され、ty の check がプロジェクト全体 (Python ファイルは `canary.py` だけ) に対して追加され、`canary.py` が ruff / ty を通る。
- `.markdownlint.jsonc` が削除されている。
- `prek run --all-files` が通る。
- サポート外の `target_os` では、対応プラットフォームを明示したメッセージで panic する。
- bindgen の `Err` では、バックエンド名を含むメッセージで panic する。
- `build.rs` のバックエンド判定が 1 箇所にまとまり、2 回目の `match target_os` が無い。
- `cargo fmt --all -- --check` / `cargo clippy --workspace --all-targets -- -D warnings` が通る。
