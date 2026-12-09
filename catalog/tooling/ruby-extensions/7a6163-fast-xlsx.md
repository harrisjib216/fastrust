# fast_xlsx (Ruby .xlsx writer on rust_xlsxwriter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (rust_xlsxwriter; Ruby extension through magnus)` · `MIT` · 🟢 active

> Ruby .xlsx writer on rust_xlsxwriter: 75-85 ms for 20,000 rows vs 592-671 ms for write_xlsx and caxlsx, and 3.2x the C-backed fast_excel.

| | |
|---|---|
| **Beats** | caxlsx 4.5 and write_xlsx 1.15, the usual pure-Ruby .xlsx writers (rubyXL 3.4, xlsxtream 3.1 and the libxlsxwriter-backed fast_excel 0.5 also timed) |
| **Claimed result** | 20,000 rows x 5 columns, build and serialize, median of 7: fast_xlsx 75-85 ms vs caxlsx 4.5 671 ms (8.9x), write_xlsx 1.15 592 ms (7.9x), rubyXL 3.4 2571 ms (34.1x), fast_excel 0.5 238 ms (3.2x). 200,000 rows saved, extra peak RSS with unique strings: default mode +271 MB vs fast_excel +182 MB; constant mode +1 MB |
| **Workload** | 20,000 rows of integer, string, integer, Time and float written with each library's idiomatic row-append API and serialized to a String; memory measured on 200,000 rows saved to a file |
| **Metric** | time (ms) and Ruby objects allocated; extra peak RSS |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Toolchain** | Ruby 4.0.5; fast_xlsx with rust_xlsxwriter via magnus (release profile with fat LTO, codegen-units = 1) |
| **Last commit** | 2026-12-03 |
| **Platforms** | CRuby 3.3+; precompiled for Linux (glibc and musl), macOS and Windows |
| **Install** | gem install fast_xlsx |
| **Links** | [repository](https://github.com/7a6163/fast_xlsx) · [documentation](https://rubygems.org/gems/fast_xlsx) · [benchmark](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md) |

## Verdict

Building and serializing 20,000 rows x 5 columns took 75-85 ms against 671 ms for caxlsx 4.5 (8.9x) and 592 ms for write_xlsx 1.15 (7.9x), and 238 ms for the C-backed fast_excel (3.2x), with a handful of Ruby allocations instead of hundreds of thousands. The default mode's memory is higher than fast_excel's at 200,000 rows (+271 MB vs +182 MB with unique strings), which the README says itself; the constant mode stays at +1 MB.

**Why tier C:** First-party; the bench scripts are in the repository and versions of every gem and Ruby are given, but the machine is only described as Apple Silicon and the date is not stated.

## Use it when

- Rails or background-job exports that write large spreadsheets
- Threaded servers (Puma, Sidekiq), since saving does not hold the GVL

## Skip it when

- You need to read or edit existing workbooks: it only writes
- JRuby or TruffleRuby

## How it is fast

Rows go straight into rust_xlsxwriter cells without building Ruby cell objects, and the XML generation and zip compression in to_xlsx/save run in Rust with the GVL released.

## What it costs

- Native extension in place of pure Ruby
- Default mode builds worksheet XML in memory; use memory: :constant or :low for large files

## Problems with the evidence

- First-party; hardware only given as Apple Silicon and the run date is not stated
- Each library used its own API; xlsxtream is a streaming writer with fewer features
- The default memory mode uses more RAM than fast_excel on large exports

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Apple Silicon, Ruby 4.0.5. Each library uses its own idiomatic row-append API; xlsxtream is a streaming writer with fewer features.
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> 20,000 rows × 5 columns (integer, string, integer, `Time`, float), build + serialize to a String, median of 7 runs (3 for rubyXL):
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | **fast_xlsx** (`memory: :constant`) | **75 ms** | 1.0x | 7 |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | **fast_xlsx** | **85 ms** | 1.1x | 10 |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | [fast_excel](https://github.com/Paxa/fast_excel) 0.5 | 238 ms | 3.2x | 320,076 |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | [write_xlsx](https://github.com/cxn03651/write_xlsx) 1.15 | 592 ms | 7.9x | 1,483,899 |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | [caxlsx](https://github.com/caxlsx/caxlsx) 4.5 | 671 ms | 8.9x | 745,122 |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | [rubyXL](https://github.com/weshatheleopard/rubyXL) 3.4 | 2571 ms | 34.1x | 8,700,448 |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> 200,000 rows × 5 columns saved to a file; extra peak RSS over a process that only builds the data, median of 3 runs.
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | **fast_xlsx** (`memory: :constant`) | **+1 MB** | **+1 MB** |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | **fast_xlsx** | +271 MB | +217 MB |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

> | fast_excel 0.5 | +182 MB | +151 MB |
>
> — [github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a2…](https://github.com/7a6163/fast_xlsx/blob/71d6b07b3c5d5e58e1f8a29f14b3e3e4a254e0cd/README.md)

</details>
