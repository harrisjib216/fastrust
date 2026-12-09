# RustyCSV (NimbleCSV-compatible CSV NIF for Elixir)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust NIF (Rustler) with an Elixir API` · `MIT` · 🟢 active

> A NimbleCSV-compatible CSV NIF for Elixir; 3.5-18.6x faster on synthetic files, but only 13-28% faster on the real-world TSV in its own report.

| | |
|---|---|
| **Beats** | NimbleCSV 1.3.0, the standard pure-Elixir CSV parser and encoder |
| **Claimed result** | README: 'Same API, 3-9x faster on typical workloads'. Decode vs NimbleCSV, ips: simple 334 KB 772 vs 233 (3.5x), quoted 947 KB 449 vs 25 (18.6x), mixed 652 KB 497 vs 101 (5.2x), 6.82 MB 48.9 vs 4.3 (11.4x), 108 MB 2.5 vs 0.24 (12.7x); real-world Amazon TSV with 9,985-13,073 rows 46-84 ms vs 64-96 ms ('13-28% faster'), under 200 rows 2 ms each; File.stream! parse_stream 54 ms vs 117 ms (2.2x). Encode, plain UTF-8: 2.5x-5.1x |
| **Workload** | Benchee decode of synthetic CSV (plain, fully quoted with escapes, mixed, 100K and 1.5M rows) with the default :simd and the :parallel strategies, line-based streaming of a 6.8 MB file, real Amazon SP-API settlement reports in TSV, and encoding rows to iodata. |
| **Metric** | throughput |
| **Hardware** | Apple M1 Pro (10 cores, 16 GB RAM) |
| **OS** | macOS |
| **Toolchain** | Elixir 1.19.4, Erlang/OTP 28; RustyCSV 0.3.6 vs NimbleCSV 1.3.0 |
| **Measured** | 2026-02-02 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Erlang/OTP via rustler_precompiled binaries for common targets, including an AVX2 build for x86-64-v3 |
| **Install** | {:rusty_csv, "~> 0.5"} in mix.exs, then alias RustyCSV.RFC4180, as: CSV |
| **Links** | [repository](https://github.com/jeffhuen/rustycsv) · [documentation](https://hex.pm/packages/rusty_csv) · [benchmark](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md) |

## Verdict

The synthetic results hold: 3.5x faster on plain CSV, 5.2x on mixed, 11.4x to 12.7x on 7 MB and 108 MB files and 18.6x on fully quoted CSV, with encoding 2.5x to 5.1x faster for UTF-8. But the README's 'Same API, 3-9x faster on typical workloads' is contradicted by the same report's only real-world data, Amazon settlement TSV files, where RustyCSV is 13-28% faster at 10,000+ rows and level with NimbleCSV under 200 rows. The run was also made on 0.3.6; the current release is 0.5.0.

**Why tier A:** First-party, but the Benchee scripts are in the repository and the report states the CPU and RAM, Elixir and OTP versions, both library versions and the date.

## Use it when

- Large or quote-heavy CSV imports in Elixir where NimbleCSV parsing shows in profiles
- Encoding UTF-16 CSV exports, measured about 29-32x faster than NimbleCSV

## Skip it when

- Files of a few hundred rows, where both take about 2 ms
- Simple, unquoted real-world files, where the measured gain was 13-28%

## How it is fast

A portable-SIMD structural scan finds every unquoted separator and row end in one pass (prefix-XOR quote masking handles escapes), then the NIF returns BEAM sub-binaries pointing into the input rather than copying fields; parsing runs on dirty CPU schedulers. NimbleCSV splits with binary pattern matching in Elixir and copies quoted fields, which is why quote-heavy input shows the widest gap.

## What it costs

- A NIF: a long parse can't be preempted by the BEAM (it runs on dirty schedulers)
- Sub-binary fields keep the whole input binary alive until every field is released

## Problems with the evidence

- Measured on 0.3.6 and retained as a historical baseline; not re-verified for 0.4/0.5
- The README's '3-9x on typical workloads' rests on synthetic data
- The summary table lists 18.8x for quoted CSV where the detailed table says 18.6x

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-09</summary>

> # That's it. Same API, 3-9x faster on typical workloads.
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/README.md)

> - **Elixir**: 1.19.4 - **OTP**: 28 - **Hardware**: Apple Silicon M1 Pro (10 cores, 16 GB RAM) - **RustyCSV**: 0.3.6 - **Pure Elixir baseline**: NimbleCSV 1.3.0 - **Test date**: February 2, 2026
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | RustyCSV (simd) | 772 ips | **3.5x faster** |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Pure Elixir | 233 ips | baseline |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | RustyCSV (simd) | 449 ips | **18.6x faster** |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Pure Elixir | 25 ips | baseline |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | RustyCSV (simd) | 497 ips | **5.2x faster** |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Pure Elixir | 101 ips | baseline |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | RustyCSV (simd) | 48.9 ips | **11.4x faster** |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Pure Elixir | 4.3 ips | baseline |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | RustyCSV (simd) | 2.5 ips | **12.7x faster** |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Pure Elixir | 0.24 ips | baseline |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> ### Simple CSV (334 KB, 10K rows, no quotes)
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> ### Quoted CSV (947 KB, 10K rows, all fields quoted with escapes)
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> ### Mixed/Realistic CSV (652 KB, 10K rows)
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> ### Large CSV (6.82 MB, 100K rows)
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> ### Very Large CSV (108 MB, 1.5M rows)
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | RustyCSV | line-based | 54ms | **2.2x faster** | | Pure Elixir | line-based | 117ms | baseline |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | 9,985 | **46ms** | 64ms | 28% faster |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | 13,073 | **84ms** | 96ms | 13% faster |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> **Conclusion**: RustyCSV is consistently 13-28% faster than pure Elixir for large real-world files.
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> **Conclusion**: For small files, all approaches perform equivalently (~2ms).
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> ### Small Files (<200 rows)
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Plain UTF-8 | 2.5–5.1x faster | 0.2–0.3x |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

> | Quoted CSV | `:simd` | 18.8x |
>
> — [github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3…](https://github.com/jeffhuen/rustycsv/blob/66dc03baec80f67280599b96a2a5529a3141d891/docs/BENCHMARK.md)

</details>
