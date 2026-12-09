# tters / tte-expand (target trial emulation data expansion for R, Rust and Polars)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Polars; R binding through extendr)` · `Apache-2.0` · 🟢 active

> Rust/Polars engine for TrialEmulation's data expansion, exposed to R: about 200x faster and 5x lighter than R at 1M rows, with identical output rows.

| | |
|---|---|
| **Beats** | TrialEmulation::data_preparation() (the CRAN R package's sequential trial emulation expansion) |
| **Claimed result** | 995k input rows: R 49.6 s and 2,170 MiB vs Rust 0.234 s and 437 MiB (about 212x faster; derived from page data). 9.4k rows: 0.50 s vs 0.01 s. 10.0M rows: R out of memory under an 8 GiB cap, Rust 2.54 s and 2.74 GiB |
| **Workload** | Expanding seeded person-time data into sequential emulated trials (fan-out about 3.8x), reading the same Parquet input in both engines; R timed with system.time around data_preparation(), Rust as the whole expand_parquet process |
| **Metric** | wall time and peak RSS |
| **Hardware** | 12 cores, ~28 GiB RAM |
| **OS** | Linux |
| **Toolchain** | Rust 1.95+ with Polars 0.54; R TrialEmulation (version not stated) |
| **Measured** | 2026-06 |
| **Last commit** | 2026-07-03 |
| **Platforms** | R via r-universe (builds from source with Cargo); Rust crate |
| **Install** | install.packages("tters", repos = "https://oldschoolcool2.r-universe.dev") |
| **Links** | [repository](https://github.com/oldschoolcool2/rust-tte) · [documentation](https://oldschoolcool2.r-universe.dev/tters) · [benchmark](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md) |

## Verdict

On 995k input rows the Rust engine expanded to the same 3.78M rows in 0.234 s and 437 MiB against R's 49.6 s and 2,170 MiB, and it handled 10M input rows in 2.54 s where R ran out of memory under an 8 GiB cap from 5M rows. Output row counts match R exactly. The timing is of the Rust binary, not of calls through the tters R binding, and the R timing excludes R's startup.

**Why tier C:** First-party; scripts and a reproducibility certificate are in the repository, but the host is only described as 12 cores and 28 GiB, and the timed Rust side is the standalone binary.

## Use it when

- Sequential target trial emulation on cohorts large enough that data_preparation is slow or runs out of memory

## Skip it when

- Clone-censor-weight designs, which it does not implement
- Small cohorts where R's seconds are acceptable

## How it is fast

The expansion is a Polars lazy plan over Parquet in Rust instead of materializing the full long frame in R data.table structures, so time and memory stay linear in the output.

## What it costs

- Rust toolchain needed to build from source; eager collect uses more memory than the streaming sink would

## Problems with the evidence

- First-party; host CPU not named
- The benchmark times the Rust binary, not calls through the R binding
- Statistics stay in R; only the expansion step is replaced

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Host:** 12 cores, ~28 GiB RAM (Linux).
>
> — [github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b…](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md)

> **OOM safety:** each run is wrapped in `ulimit -v 8 GiB`
>
> — [github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b…](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md)

> **Wall time:** R is the `data_preparation()`-only `system.time` elapsed; Rust is the whole-process `expand_parquet` time
>
> — [github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b…](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md)

> | 9.4 k | 37.8 k | 0.50 s | 251 MiB | 0.01 s | 41 MiB | ok |
>
> — [github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b…](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md)

> | 995 k | 3.78 M | 49.6 s | 2,170 MiB | **0.234 s** | **437 MiB** | ok |
>
> — [github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b…](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md)

> | 10.0 M | 38.1 M | unreachable (≈19 GiB projected) | — | **2.54 s** | **2.74 GiB** | **OOM** |
>
> — [github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b…](https://github.com/oldschoolcool2/rust-tte/blob/b99deb88b2ec386cd7f8ce3b10b45422433834c7/report/benchmark.md)

</details>
