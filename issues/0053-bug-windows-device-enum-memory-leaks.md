# Windows のデバイス列挙で GetId の戻り値を解放する

- Created: 2026-11-02
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-windows-device-enum-memory-leaks
- Polished: 2026-12-04

## 目的

Windows のデバイス列挙で `IMMDevice::GetId` の戻り値 `PWSTR` が解放されず、
呼び出しごとにメモリがリークする問題を修正する。

## 現状

- `device_wasapi.rs` の `enumerate_devices_by_type` は `IMMDevice::GetId` の戻り値 `PWSTR` を
  `to_string()` で読むだけで、`CoTaskMemFree` を呼んでいない。Microsoft Learn の
  [`IMMDevice::GetId`](https://learn.microsoft.com/en-us/windows/win32/api/mmdeviceapi/nf-mmdeviceapi-immdevice-getid)
  では、戻り値の文字列は呼び出し側が `CoTaskMemFree` で解放する契約になっている。
- `windows` クレート 0.62.2 の `PWSTR` は Drop を持たないため、この文字列は解放されない。
  同じモジュールの `get_device_format` は `GetMixFormat` の戻り値を `CoTaskMemFree` で
  解放しており、`GetId` の戻り値だけが取りこぼされている。
- `AudioDeviceList::enumerate()` は入力と出力で `enumerate_devices_by_type` を呼ぶため、
  列挙のたびにデバイス 1 件につき 1 個の文字列がリークし、繰り返すアプリケーションで
  リークが累積する。
- `enumerate_devices_by_type` から呼ばれる `get_device_name` は `IPropertyStore::GetValue` の
  戻り値 `PROPVARIANT` を読むだけで、`PropVariantClear` を明示的に呼んでいない。
  `PKEY_Device_FriendlyName` は `VT_LPWSTR` 型のプロパティであり、値が存在する場合は
  `CoTaskMemAlloc` された文字列が返る。Microsoft Learn の
  [`Device Properties`](https://learn.microsoft.com/en-us/windows/win32/coreaudio/device-properties)
  の例でも `GetValue` の後に `PropVariantClear` を呼んでいる。しかし、`windows` クレート
  0.62.2 の `extensions/Win32/System/StructuredStorage.rs` にある
  `impl Drop for PROPVARIANT` が `PropVariantClear` を呼ぶため、`pv` が `get_device_name` の
  スコープを抜けるときに解放される。`Cargo.toml` で `Win32_System_Com_StructuredStorage` と
  `Win32_System_Variant` を有効にしているため、この Drop 実装は有効である。

## 設計方針

- `GetId` の戻り値は、`to_string()` の成功・失敗にかかわらず、`to_string()` の呼び出し
  直後に `CoTaskMemFree(Some(id.0 as *const _))` を呼ぶ。`to_string()` が失敗した場合は、
  解放後にデバイスをスキップする。`to_string()` の失敗を `unwrap_or_default()` で潰さない。
- `GetId` が失敗した場合も現行どおりデバイスをスキップする。
- `CoTaskMemFree` は既に `get_device_format` で使われており、`Win32::System::Com::*` から
  インポートされているため、`use` の変更は不要である。
- `get_device_name` のロジックは変更しない。`PROPVARIANT` の Drop が `PropVariantClear` を
  呼ぶため、`PropVariantClear` の明示呼び出しは追加しない。

## 完了条件

- `GetId` の戻り値がすべての経路で解放される。
- `get_device_name` に `PropVariantClear` の明示呼び出しを追加していない。
- 列挙を繰り返してもメモリ使用量が増えないことをコードレビューで確認できる。
- Windows 実機の device-test でデバイス列挙が成功する。
- Windows で `cargo fmt --all -- --check` と
  `cargo clippy --target x86_64-pc-windows-msvc --workspace -- -D warnings` が通る。
