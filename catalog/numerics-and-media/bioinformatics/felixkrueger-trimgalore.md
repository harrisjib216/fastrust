# Trim Galore v2 (Rust rewrite of the adapter and quality trimmer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Single-binary Rust rewrite of Trim Galore; 4.5x faster and 5.9x less CPU than Perl Trim Galore + Cutadapt at 8 cores, measured with lighter gzip output.

| | |
|---|---|
| **Beats** | Trim Galore v0.6.11 (Perl wrapper around Cutadapt 5.2, with pigz and igzip), as installed from bioconda in nf-core pipelines |
| **Claimed result** | 84M paired-end reads (SRR24827373), Perl 0.6.11 vs Rust v2.1.0-beta.7: 1 core 2,717s vs 329s wall (8.26×), 4,437s vs 329s CPU (13.49×); 4 cores 409s vs 81s (5.06×); 8 cores 257s vs 57s (4.54×), CPU 2,972s vs 501s (5.93×); 16 cores 231s vs 61s (3.77×), CPU 3,100s vs 706s (4.39×). |
| **Workload** | Adapter auto-detection, adapter and quality trimming, pair validation and gzip output of an 84M-read paired-end whole-genome bisulfite-seq run (SRR24827373, about 4.4 GiB gzipped), at 1 to 24 cores |
| **Metric** | wall time and CPU time (user + system), hyperfine --warmup 1 --runs 10 |
| **Hardware** | Intel Xeon 6975P-C server; laptop rerun of the Rust build on an Apple M1 Pro (10 cores, 32 GiB) |
| **Toolchain** | Rust v2.1.0-beta.7 release build (rustc version not stated); Perl Trim Galore 0.6.11 with Cutadapt 5.2, pigz and igzip |
| **Measured** | 2026-04-29 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux and macOS (single static binary; Homebrew, bioconda, Cargo, Docker) |
| **Install** | brew install trim-galore (or conda install -c bioconda trim-galore, cargo install trim-galore) |
| **Links** | [repository](https://github.com/felixkrueger/trimgalore) · [documentation](https://www.trimgalore.com/) · [benchmark](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md) |

## Verdict

On an 84M-read paired-end WGBS dataset, with hyperfine and committed raw data, the Rust v2.1.0-beta.7 binary was 8.26x faster single-threaded and 4.54x faster at the nf-core default of 8 cores than Perl Trim Galore + Cutadapt, using 5.9x to 13.5x less CPU. But the Rust runs wrote gzip level 1, about 75% larger output than the level-6 output of the Perl version; the shipped default is now level 2, which the authors measured at 14% more CPU on Linux x86-64 than level 1. The speedup is real but partly bought with output size, and was measured on a beta (the current release is 2.7.0).

**Why tier A:** First-party, but scripts/benchmark.sh reproduces the full matrix, all 20 hyperfine JSON files and logs are committed, the dataset is a public SRA run and the server (Intel Xeon 6975P-C) and tool versions are stated; the rustc version is not.

## Use it when

- You run Trim Galore in nf-core or similar pipelines and pay for CPU-hours: the same flags and output names carry over
- You want deterministic thread counts instead of Cutadapt and pigz subprocess fan-out

## Skip it when

- You need gzip output as small as the Perl version's level-6 files without extra CPU; raise --compression and expect some of the gap to close
- You rely on one of the documented deliberate departures from Perl 0.6.x behaviour

## How it is fast

Adapter detection, trimming, filtering and compression run in one pass in one process with a worker pool (N workers, 2 decompressors, a batcher and a writer), instead of Perl driving Cutadapt and pigz as separate pipelined processes; a Myers bit-parallel prefilter skips the scalar alignment when no adapter match is possible, and records are written with one buffered write each.

## What it costs

- Larger .fq.gz files at the default compression level unless --compression or --clumpify is used

## Problems with the evidence

- Rust runs used gzip level 1, whose output is about 75% larger than the level-6 output of the Perl/gzip default; the current default level 2 costs 14% more CPU than level 1 on Linux x86-64
- Measured on v2.1.0-beta.7; later releases (2.7.0 now) were not rerun on the same matrix
- Gains flatten past 8 cores because gzip output I/O to the disk overlay becomes the bottleneck
- The Perl comparison was not rerun on the M1 Pro laptop

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | 1 | 2,717s | 329s | **8.26×** | 4,437s | 329s | **13.49×** | | 4 | 409s | 81s | **5.06×** | 2,927s | 389s | **7.52×** | | 8 | 257s | 57s | **4.54×** | 2,972s | 501s | **5.93×** | | 16 | 231s | 61s | **3.77×** | 3,100s | 706s | **4.39×** |
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> 84M paired-end reads — Buckberry et al. 2023 [`SRR24827373`](https://www.ncbi.nlm.nih.gov/sra/?term=SRR24827373)
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> ### Trim Galore v0.6.11 (Perl 5 + Cutadapt 5.2 + igzip + pigz)
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> ## Server benchmark: Intel Xeon 6975P-C (dockyard-oxy-0)
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> The v2.1.0-beta.7 numbers above were measured at gzip level 1, whose `.fq.gz` output is roughly 75% larger than gzip-level-6 output (the older Perl/`gzip(1)` default). The default output level is 2.
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> Relative to level 1 it costs 3% more CPU on Apple M-series and 14% more CPU (18% more wall time at `--cores 2`) on Linux x86-64
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> Tested with `hyperfine --warmup 1 --runs 10` per condition.
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

> **Myers' bit-parallel adapter alignment prefilter** (beta.7)
>
> — [github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f8…](https://github.com/FelixKrueger/TrimGalore/blob/76c0da7e2ee2c01cf8d0b05f2f84acd821fa96ce/docs/src/content/docs/performance/benchmarks.md)

</details>
