# VFCSV (SIMD CSV parser with Ruby CSV's API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Ruby extension through magnus)` · `MIT` · 🟡 stale

> A Rust CSV parser behind Ruby CSV's API (Row, Table, converters); 2.2-5.6x faster on an M1, but its SIMD path is ARM-only and x86-64 falls back to scalar code.

| | |
|---|---|
| **Beats** | Ruby's bundled csv library (CSV.parse), Ruby 4.0 without YJIT |
| **Claimed result** | README: '2-6x faster parsing'. Apple M1, Ruby 4.0, no YJIT, CSV stdlib vs VFCSV: simple CSV 40 vs 90 MB/s (2.2x), quoted CSV 21 vs 120 MB/s (5.6x), with headers 10.7 vs 27.0 i/s (2.5x) |
| **Workload** | Parse generated CSV strings (unquoted value cells, every field quoted with an embedded comma, and parse with headers: true into a Table) with CSV.parse and VFCSV.parse under benchmark-ips. |
| **Metric** | throughput |
| **Hardware** | Apple M1 |
| **OS** | macOS |
| **Toolchain** | Ruby 4.0 (no YJIT); VFCSV 1.0.0 via magnus, release profile with fat LTO |
| **Measured** | 2026-01 |
| **Last commit** | 2026-01-19 |
| **Platforms** | CRuby 3.0+; compiled at install, so a Rust toolchain is needed; NEON fast path on ARM64 only |
| **Install** | gem 'vfcsv' (then require 'vfcsv' and use VFCSV in place of CSV) |
| **Links** | [repository](https://github.com/khasinski/vfcsv) · [documentation](https://rubygems.org/gems/vfcsv) · [benchmark](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md) |

## Verdict

The README's three measurements on an Apple M1 fit its 2-6x range: 2.2x on simple CSV, 5.6x on quoted CSV and 2.5x with headers. But the 'SIMD acceleration (NEON on ARM64, AVX2 on x86_64)' it attributes the speed to exists only on ARM: the x86-64 AVX2 function is a stub that falls back to the portable scalar parser, so no number covers Linux x86-64 servers. The table gives only throughputs, with no raw benchmark output, input sizes or run count.

**Why tier C:** First-party; the benchmark script is in the repository and the chip and Ruby version are named, but the README shows only a three-row summary with no raw output, and the input sizes behind the MB/s figures aren't stated.

## Use it when

- You want faster CSV.parse/CSV.read on ARM64 (Apple Silicon, Graviton) without rewriting code that uses CSV::Row and CSV::Table
- Quote-heavy files, where the measured gain was largest (5.6x)

## Skip it when

- You deploy on x86-64 and expect the SIMD speedup: the AVX2 path is not implemented
- Files larger than memory: the whole input is parsed at once (the README points to other gems for streaming)

## How it is fast

Ruby's CSV tokenises in Ruby with String scanning and regular expressions. VFCSV parses the whole input in Rust, on ARM64 using NEON to find commas, quotes and newlines 16 bytes at a time, then builds the Ruby arrays; Row, Table and converters stay in Ruby so existing code keeps working.

## What it costs

- A native extension built from source at install
- Whole-input parsing holds every row in memory before Ruby sees it

## Problems with the evidence

- Only three summary rows, on one Apple M1, with no raw output or stated input sizes
- The README advertises AVX2 on x86-64, but parse_csv_avx2 calls the portable scalar parser
- No commits since the 1.0.0 release in January 2026

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> delivers 2-6x faster parsing through SIMD acceleration (NEON on ARM64, AVX2 on x86_64)
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md)

> Benchmarks on Apple M1 (Ruby 4.0, no YJIT):
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md)

> | Simple CSV | 40 MB/s | 90 MB/s | **2.2x** |
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md)

> | Quoted CSV | 21 MB/s | 120 MB/s | **5.6x** |
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md)

> | With Headers | 10.7 i/s | 27.0 i/s | **2.5x** |
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md)

> - You need streaming for files larger than memory
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/README.md)

> // For now, fall back to portable - AVX2 can be added later
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/ext/vfcsv_rust/src/lib.rs)

> (1..cols).map { |c| "\"value #{r}, col #{c}\"" }.join(",")
>
> — [github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5…](https://github.com/khasinski/vfcsv/blob/61fd7006ad572e8a617d3c916cc52a290a5bc5b1/bench/vs_stdlib.rb)

</details>
