# newline_normalizer (CRLF/LF normalization, against newline-converter and regex)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String and byte search](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Converts text to LF or CRLF line endings 2.5-7.6x faster than newline-converter and 3x faster than a regex, returning the input borrowed when nothing changes.

| | |
|---|---|
| **Beats** | The newline-converter crate 0.3 (dos2unix/unix2dos) and a regex replace_all of \r\n? |
| **Claimed result** | To LF, 608 KB: 89.150 µs vs newline-converter 680.12 µs vs regex 289.84 µs; pre-normalized 2.5146 µs vs 318.83 µs vs 7.7864 µs. To CRLF, 608 KB: 138.26 µs vs 345.27 µs; small paragraph 88.789 ns vs 685.46 ns |
| **Workload** | Normalizing a small mixed-script paragraph and The Adventures of Sherlock Holmes (608 KB) to LF or CRLF, both raw and already normalized |
| **Metric** | time per call (Criterion) |
| **Hardware** | AMD Ryzen 9 9900X, 64 GB RAM |
| **Toolchain** | rustc 1.86.0 |
| **Measured** | 2025-04 |
| **Last commit** | 2025-04-26 |
| **Platforms** | Any Rust target (memchr SIMD where available) |
| **Install** | cargo add newline_normalizer |
| **Links** | [repository](https://github.com/digitalcortex/newline_normalizer) · [documentation](https://docs.rs/newline_normalizer) · [benchmark](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md) |

## Verdict

On a 608 KB text (Sherlock Holmes with CRLF endings), converting to LF took 89.150 µs against 680.12 µs for newline-converter and 289.84 µs for regex replace_all, and converting to CRLF 138.26 µs against 345.27 µs (2.5-7.6x over newline-converter, 3.3x over regex; derived from page data). On already-normalized input it returns a borrowed Cow, so those rows (2.5146 µs) measure a scan with no allocation; regex is also close there (7.7864 µs).

**Why tier A:** First-party Criterion benches in the repository with both competitors as dev-dependencies and asserts that all outputs match; CPU and rustc version stated.

## Use it when

- Normalizing line endings of large text or many strings, especially when most input is already normalized

## Skip it when

- You need U+2028/U+2029 line separators handled (only ASCII newlines are converted)

## How it is fast

Uses memchr's SIMD search to jump between \r and \n bytes and copies the runs in between, and returns Cow::Borrowed without allocating when the text already has the target endings.

## What it costs

- Extension-trait API on str; output is Cow<str>

## Problems with the evidence

- Single machine, first-party
- Pre-normalized rows measure the borrowed fast path, not a conversion

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Hardware: AMD Ryzen 9 9900X 12-Core Processor with 64 GB RAM. Rust version: rustc 1.86.0 (05f9846f8 2025-03-31)
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> Small Unicode paragraph | ~685.46 ns | ~88.789 ns 🚀
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> The Adventures of Sherlock Holmes (608kb) | ~345.27 µs | ~138.26 µs 🚀
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> | Case | `newline-converter` | `regex` replace all | This crate (`newline_normalizer`) |
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> The Adventures of Sherlock Holmes (608kb) | ~680.12 µs | ~289.84 µs | ~89.150 µs 🚀
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> The Adventures of Sherlock Holmes (608kb) pre-normalized | ~318.83 µs | ~7.7864 µs | ~2.5146 µs 🚀
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> Extremely low latency (e.g., ~4.66 ns) is achieved by using `Cow::Borrowed`, avoiding an allocation of a new string when the input does not change.
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> assert_eq!(large_input.to_unix_newlines(), newline_converter::dos2unix(&large_input));
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/benches/to_unix.rs)

> newline-converter = "0.3.0"
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/Cargo.toml)

</details>
