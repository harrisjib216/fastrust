# faster-chars-count (UTF-8 char counting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Counts UTF-8 chars by counting non-continuation bytes a word or 32 bytes at a time; std's chars().count() adopted the word-at-a-time approach in Rust 1.60, so the published lead is out of date.

| | |
|---|---|
| **Beats** | std's str::chars().count() as of 2021 |
| **Claimed result** | Repeated 'a': length 10000 std 4.7231 us vs chars_count 604.66 ns and AVX2 91.757 ns; length 1000 475.17 ns vs 67.364 ns and 17.839 ns. Repeated '錆': length 1000 std 1.4210 us vs 193.98 ns |
| **Workload** | Count chars in strings of repeated one-byte or three-byte UTF-8 characters, lengths 1 to 10000 |
| **Metric** | Time per count |
| **Last commit** | 2021-11-18 |
| **Platforms** | Any Rust target; AVX2 path on x86_64 |
| **Install** | cargo add faster-chars-count |
| **Links** | [repository](https://github.com/aobatact/faster_chars_count) · [documentation](https://docs.rs/faster-chars-count) · [benchmark](https://github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4a58e4c83150e344d9/README.md) |

## Verdict

The 2021 table shows the crate's word-at-a-time count 7.8x faster than std on 10,000 ASCII bytes (604.66 ns vs 4.7231 us) and its AVX2 path faster still. Rust 1.60 then gave Chars::count its own word-at-a-time counter of non-continuation bytes, the same idea as the crate's portable path, so the std baseline in the table no longer exists. Only the AVX2 path might still lead on long strings, and nobody has measured it against current std. The table also has an implausible row: AVX2 takes 14.206 us for 10,000 three-byte characters, slower than for 1,000. The crate has not changed since 2021.

**Why tier C:** First-party criterion numbers with no hardware or toolchain, measured before std's change.

## Use it when

- Pinned toolchains older than Rust 1.60

## Skip it when

- Any current toolchain: str::chars().count() already counts a word at a time

## How it is fast

Counts bytes that are not UTF-8 continuation bytes (0b10xxxxxx) eight bytes at a time in a u64, or 32 at a time with AVX2, instead of decoding each char.

## What it costs

- Extra dependency for a few nanoseconds at best

## Problems with the evidence

- Baseline is pre-1.60 std
- One AVX2 measurement in the table is clearly off
- Unmaintained since 2021

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Library for counting length of chars faster than `Chars::count()`
>
> — [github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4…](https://github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4a58e4c83150e344d9/README.md)

> |1000|475.17 ns|67.364 ns|17.839 ns| |10000|4.7231 us|604.66 ns|91.757 ns|
>
> — [github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4…](https://github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4a58e4c83150e344d9/README.md)

> |1000|1.4210 us |193.98 ns|40.435 ns | |10000|1.8505 us|270.60 ns|14.206 us|
>
> — [github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4…](https://github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4a58e4c83150e344d9/README.md)

> Idea is that we only needs to count the byte witch is not a continuation byte.
>
> — [github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4…](https://github.com/aobatact/faster_chars_count/blob/2ae9c735d9fc5ddc6a100e4a58e4c83150e344d9/src/lib.rs)

> To count the number of characters, we can just count the number of bytes in //! the string which are not continuation bytes, which can be done many bytes at //! a time fairly easily.
>
> — [github.com/rust-lang/rust/blob/7737e0b5c4103216d6fd8cf941b7ab9bdbaa…](https://github.com/rust-lang/rust/blob/7737e0b5c4103216d6fd8cf941b7ab9bdbaace7c/library/core/src/str/count.rs)

> fn count(self) -> usize {         super::count::count_chars(self.as_str())
>
> — [github.com/rust-lang/rust/blob/7737e0b5c4103216d6fd8cf941b7ab9bdbaa…](https://github.com/rust-lang/rust/blob/7737e0b5c4103216d6fd8cf941b7ab9bdbaace7c/library/core/src/str/iter.rs)

</details>
