# ferro-hgvs (HGVS variant parsing and normalization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust HGVS nomenclature parser and normalizer that runs hundreds of times faster than biocommons/hgvs or Mutalyzer on the same local reference data.

| | |
|---|---|
| **Beats** | biocommons/hgvs (Python) and Mutalyzer, the usual HGVS normalizers, plus the Rust hgvs-rs, all run offline against a local UTA/SeqRepo |
| **Claimed result** | Normalize: ferro 78.1k/s (1 worker) and 260.2k/s (8 workers) vs biocommons 368/s and 818/s (320×), hgvs-rs 195/s and 1.3k/s (200×), mutalyzer 4/s (73,000×). Parse: ferro 5.1M/s and 12.2M/s vs biocommons 3.9k/s (3,100×), mutalyzer 352/s (35,000×), hgvs-rs 3.6M/s (3×); single-worker normalize about 212x faster than biocommons (derived from page data) |
| **Workload** | Parsing and normalizing HGVS expressions drawn from a stratified ClinVar population, every tool offline against local reference data |
| **Metric** | Median patterns per second over 5 reps |
| **Hardware** | Apple M2 Max (12 cores) |
| **OS** | macOS (aarch64) |
| **Toolchain** | cargo build --release --features benchmark; ferro 0.6.0, hgvs-rs 0.20.2, mutalyzer 3.1.1, biocommons fa02ca5 |
| **Measured** | 2026-07-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS; Python wheels on PyPI; Bioconda |
| **Install** | cargo install ferro-hgvs (or pip install ferro-hgvs) |
| **Links** | [repository](https://github.com/fulcrumgenomics/ferro-hgvs) · [documentation](https://docs.rs/ferro-hgvs) · [benchmark](https://github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b81262e6a636c5633/docs/src/reference/comparison.md) |

## Verdict

The project's generated tables give ferro 78.1k normalizations/s on one worker against 368/s for biocommons/hgvs, 195/s for hgvs-rs and 4/s for Mutalyzer, all offline with startup and reference loading excluded; the tables are produced by a published harness with a runbook. The headline "ferro speedup @ 8w" column sets ferro's rayon run against single-instance baselines for parsing, and against the Rust hgvs-rs the parse gap is only 5.1M vs 3.6M/s on one worker.

**Why tier A:** First-party, but the ferro-benchmark harness, build command, tool versions, corpus hash and machine (Apple M2 Max) are all published with the generated results.

## Use it when

- You normalize ClinVar-scale batches of HGVS strings and currently call biocommons/hgvs or Mutalyzer
- You want offline normalization without a UTA/SeqRepo service

## Skip it when

- You only parse a handful of variants: hgvs-rs parses within 1.4x of ferro on one thread
- You need a tool whose output is the clinical reference (Mutalyzer) rather than an emulation of it

## How it is fast

A zero-copy nom parser, a memoized cache of resolved transcripts, a 2-bit packed sequence store built once by ferro prepare, and rayon for batches; the Python tools pay interpreter costs per variant.

## What it costs

- Needs ferro prepare to download and build about a gigabyte of reference data

## Problems with the evidence

- The "@ 8w" speedups compare ferro with 8 rayon threads to single-instance parsing for the other tools
- Benchmarks are the authors' own, run on one Mac
- ferro's own parse throughput falls from 16.0M/s at 4 threads to 12.0M/s at 8 in the scaling table
- The biocommons build is an unpinned commit

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> _Median patterns/sec over 5 reps on an Apple M2 Max, local/offline.
>
> — [github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b…](https://github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b81262e6a636c5633/docs/src/reference/comparison.md)

> | ferro | 78.1k/s | 260.2k/s | — | | mutalyzer | 4/s | 4/s | 73,000× | | biocommons | 368/s | 818/s | 320× | | hgvs-rs | 195/s | 1.3k/s | 200× |
>
> — [github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b…](https://github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b81262e6a636c5633/docs/src/reference/comparison.md)

> | ferro | 5.1M/s | 12.2M/s | — | | mutalyzer | 352/s | single-threaded | 35,000× | | biocommons | 3.9k/s | single-threaded | 3,100× | | hgvs-rs | 3.6M/s | single-threaded | 3× |
>
> — [github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b…](https://github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b81262e6a636c5633/docs/src/reference/comparison.md)

> | ferro parse | 5.1M/s | 9.4M/s | 16.0M/s | 12.0M/s |
>
> — [github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b…](https://github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b81262e6a636c5633/docs/src/reference/comparison.md)

> cargo build --release --features benchmark,hgvs-rs --bin ferro-benchmark
>
> — [github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b…](https://github.com/fulcrumgenomics/ferro-hgvs/blob/15a74de774758cafba45975b81262e6a636c5633/docs/BENCHMARK_RUNBOOK.md)

</details>
