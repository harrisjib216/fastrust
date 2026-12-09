# blast-rs (LLM-assisted Rust translation of NCBI BLAST+)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Unlicense` · 🟢 active

> Rust translation of NCBI BLAST+ for library and WebAssembly use; its own benchmarks show it 1.4x to 11.7x slower than BLAST+.

| | |
|---|---|
| **Beats** | NCBI BLAST+ 2.17.0 (C/C++), single-threaded |
| **Claimed result** | None claimed; measured slower: blastn 2.65 s vs 0.31 s (Rust 8.5x slower), blastx 8.78 s vs 0.81 s (10.8x slower), tblastn 4.22 s vs 0.36 s (11.7x slower), AMRFinderPlus blastp 2.373 s vs 1.731 s (1.37x slower), blastx 12.637 s vs 6.579 s (1.92x slower) |
| **Workload** | Small real-data BLAST searches (20 nucleotide or 30 protein queries against fixture databases) and the AMRFinderPlus test sets against the AMRProt database, one thread |
| **Metric** | wall time and peak RSS (single run) |
| **OS** | Linux |
| **Toolchain** | release build, no LTO (rustc version not stated) |
| **Measured** | 2026-06-01 |
| **Last commit** | 2026-06-22 |
| **Platforms** | Any Rust target |
| **Install** | cargo install blast-rs |
| **Links** | [repository](https://github.com/henriksson-lab/blast-rs) · [documentation](https://docs.rs/blast-rs) · [benchmark](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md) |

## Verdict

There is no speed advantage to find: the project's own single-threaded runs show blast-rs slower than NCBI BLAST+ in every case, from 1.37x slower on an AMRFinderPlus blastp workload to 8.5x slower on blastn and 11.7x slower on tblastn, with up to about 5x more peak memory on the AMR workloads. The README itself says not to trust its benchmarks and that the port accepts performance losses in exchange for fewer dependencies.

**Why tier C:** First-party, one run per case with /usr/bin/time -v, release build without LTO; the commands are given but the host CPU and the query files under /tmp/bench are not.

## Use it when

- You need BLAST-style search inside a Rust program or in the browser without shipping the NCBI toolkit

## Skip it when

- You want speed: NCBI BLAST+ was faster in every published case
- You need exact parity on translated searches (blastx, tblastn, tblastx), where hit sets still differ slightly

## How it is fast

It is not faster: it re-scans the database once per query, where NCBI BLAST+ concatenates all queries into one lookup table and scans the database once, and it keeps more lookup state resident.

## What it costs

- Higher peak memory than NCBI on the AMRFinderPlus workloads (~478-493 MB vs ~76-88 MB)

## Problems with the evidence

- The README says 'Do not trust the benchmarks on this page'; they are regression baselines
- Single runs on small fixtures; the gap may change with database size
- LLM-mediated translation; the authors call it experimental

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> **Do not trust the benchmarks on this page**. They are used to help evaluate the translation.
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> We generally accept performance losses in order to reduce our dependency issues
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> | 2.65 s / 87 MB | 0.31 s / 74 MB | Rust 8.5x slower |
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> | 8.78 s / 9 MB | 0.81 s / 28 MB | Rust 10.8x slower |
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> | 4.22 s / 9 MB | 0.36 s / 26 MB | Rust 11.7x slower |
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> | 2.373 s / 477.8 MB | 1.731 s / 75.9 MB | Rust 1.37x slower |
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> | 12.637 s / 493.1 MB | 6.579 s / 87.9 MB | Rust 1.92x slower |
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> - Build used for this run: release build, no LTO - Host date: 2026-06-01 - Threads: 1
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> The gap is especially visible for multi-query   workloads because blast-rs re-scans the database once per query, while NCBI   concatenates all queries into one lookup table and scans the database once.
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

> (~478-493 MB vs ~76-88 MB for NCBI in the run above)
>
> — [github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252…](https://github.com/henriksson-lab/blast-rs/blob/d8b86bbdbb25d0d47f6f8c13252ce9f2a26ca26c/README.md)

</details>
