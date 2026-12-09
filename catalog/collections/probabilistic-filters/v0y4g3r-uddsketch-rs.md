# uddsketch-rs (UDDSketch quantile sketch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> UDDSketch quantile sketch with batch ingestion; 5.7x (scalar) to 7.9x (SIMD) faster than TimescaleDB Toolkit's uddsketch at 1K-8K values per batch.

| | |
|---|---|
| **Beats** | TimescaleDB Toolkit's uddsketch crate (revision ddcba39), the Rust implementation behind TimescaleDB's uddsketch aggregate, adding values one at a time with add_value |
| **Claimed result** | Ingest, 128 buckets, 1% initial error, mixed-sign log-uniform values: 32 values TimescaleDB add_value 924 ns vs add_batch 339 ns vs add_batch_simd 222 ns (2.73x, 4.17x); 1,024 values 31.90 µs vs 5.61 µs vs 4.12 µs (5.69x, 7.74x); 8,192 values 254.54 µs vs 43.67 µs vs 32.21 µs (5.83x, 7.90x) |
| **Workload** | Ingest batches of 32, 1,024 and 8,192 mixed-sign log-uniform values (about 9.1% zeroes) into a 128-bucket sketch with 1% initial error |
| **Metric** | time per batch (Criterion) |
| **Hardware** | AMD Ryzen 9 9950X3D, pinned to CPU 0 |
| **Toolchain** | rustc 1.94.0-nightly, -C target-cpu=native |
| **Measured** | 2026-08 |
| **Last commit** | 2026-08-24 |
| **Platforms** | Any Rust target; the simd feature needs nightly portable SIMD |
| **Install** | cargo add uddsketch-rs |
| **Links** | [repository](https://github.com/v0y4g3r/uddsketch-rs) · [documentation](https://docs.rs/uddsketch-rs) · [benchmark](https://github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f0636e331c0/README.md) |

## Verdict

In one Criterion run with pinned revisions, the scalar batch API ingested 1,024 values in 5.61 µs against 31.90 µs for TimescaleDB's per-value add (5.69x) and the SIMD batch API in 4.12 µs (7.74x); the gap was 2.73x and 4.17x at 32 values. The comparison is batch API against per-value calls, and the SIMD path needs nightly; the README says these describe one machine and workload.

**Why tier A:** Public benchmark code that fetches the baseline at a pinned revision, with CPU, core pinning, rustc version and flags stated; first-party.

## Use it when

- You ingest values into quantile sketches in batches, such as metrics pipelines
- You need sketches mergeable with the UDDSketch paper's collapsing-all store

## Skip it when

- Values arrive one at a time; the measured win is for the batch APIs
- You need TimescaleDB's exact serialized format interoperability without checking the codec

## How it is fast

Buckets are ordered sparse vectors instead of a hash table with linked-list metadata, and the batch APIs map and aggregate many values at once; the SIMD path vectorizes the log-bucket mapping and the safety masks before merging counts.

## What it costs

- The SIMD batch path is opt-in and nightly-only

## Problems with the evidence

- Batch API compared against the baseline's per-value add_value
- One machine, one target-cpu=native nightly build; the README says the SIMD gain depends on batch size and input distribution
- Brand-new crate with a single release

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Measurements used an AMD Ryzen 9 9950X3D pinned to CPU 0, `rustc 1.94.0-nightly` with `-C target-cpu=native`, 128 buckets, 1% initial error, and TimescaleDB Toolkit revision `ddcba39c2136db971a43eaffb204795c5896b067`.
>
> — [github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f…](https://github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f0636e331c0/README.md)

> | 32 | 924 ns | 339 ns | 222 ns | 2.73x | 4.17x | | 1,024 | 31.90 µs | 5.61 µs | 4.12 µs | 5.69x | 7.74x | | 8,192 | 254.54 µs | 43.67 µs | 32.21 µs | 5.83x | 7.90x |
>
> — [github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f…](https://github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f0636e331c0/README.md)

> The mixed-sign log-uniform workload contains approximately 9.1% zeroes.
>
> — [github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f…](https://github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f0636e331c0/README.md)

> These measurements describe this machine and workload, not portable performance guarantees.
>
> — [github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f…](https://github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f0636e331c0/README.md)

> timescaledb-uddsketch = { package = "uddsketch", git = "https://github.com/timescale/timescaledb-toolkit.git", rev = "ddcba39c2136db971a43eaffb204795c5896b067" }
>
> — [github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f…](https://github.com/v0y4g3r/uddsketch-rs/blob/1a0dabd7a644a926744034fb94638f0636e331c0/Cargo.toml)

</details>
