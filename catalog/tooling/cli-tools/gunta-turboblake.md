# turboblake (b3sum drop-in with a Bend2 parallel BLAKE3 engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, C generated from Bend2, Metal and CUDA kernels` · `CC0-1.0 OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception` · 🟢 active

> BLAKE3 b3sum replacement that is 3.5-10.7x faster on batches of files because b3sum hashes them serially, but level with rayon-parallel hashing.

| | |
|---|---|
| **Beats** | Official b3sum and the blake3 crate 1.8.7 (NEON + rayon); for the daemon test, the official crate parallelized across files with rayon |
| **Claimed result** | b3sum one-shot, 2,000 x 64 KiB files: 25.7 vs 275.4 ms (10.7x); 8,000 cargo sources 73.5 vs 259.5 ms (3.53x); 5 GiB file 242.0 vs 249.4 ms (1.03x); 101.5 GB file 7.65 vs 211.4 s (27.6x). Against rayon across files (daemon), 2,000 x 64 KiB: Bend CPU 16.0 vs 16.3 ms; one-shot library hash of 1 GiB: 37.8 ms vs update_rayon 31.9 ms |
| **Workload** | Hashing many small files, single large files and model-weight shards with the b3sum CLI; in-memory hashing through the libraries; a long-running re-hash daemon |
| **Metric** | wall time (median) |
| **Hardware** | Apple M5 Pro (6 Super + 12 Performance cores, 20-core GPU), 64 GB RAM |
| **OS** | macOS |
| **Toolchain** | Bend2 2.0.39; official BLAKE3 1.8.7; clang |
| **Last commit** | 2026-12-07 |
| **Platforms** | macOS, Linux (arm64, x86-64); Windows falls back to the official b3sum |
| **Install** | cargo install turboblake (or brew install gunta/tap/turboblake) |
| **Links** | [repository](https://github.com/gunta/turboblake) · [documentation](https://docs.rs/turboblake) · [benchmark](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md) |

## Verdict

The large factors are against b3sum hashing files one after another: 25.7 ms against 275.4 ms for 2,000 64 KiB files (10.7x). Against the official crate run in parallel across files with rayon the same workload is 16.0 ms against 16.3 ms, and single large files are level (242.0 against 249.4 ms for 5 GiB; 26.9 against 27.8 ms for 1 GiB in memory on all cores). The library's one-shot 1 GiB hash (37.8 ms) is slower than blake3's update_rayon (31.9 ms). The 27.6x on a 101.5 GB file larger than RAM is b3sum's memory-mapped read path against streamed reads, on one Mac.

**Why tier C:** First-party, one Apple M5 Pro; scripts are in the repository and BLAKE3/Bend2 versions are stated, but no compiler version, and the medians come from separate suites.

## Use it when

- Checksumming many small and medium files with the b3sum command line
- Hashing files much larger than RAM on macOS

## Skip it when

- Your code already hashes files in parallel with the blake3 crate (Rayon), where it is level
- Hashing single large in-memory buffers, where blake3's update_rayon was faster in the library table

## How it is fast

Hashes many files at once across all cores (b3sum processes files in order), memory-maps or streams big files in 1 GiB segments, and uses an 8-lane compress function from Bend2-generated C that clang vectorizes; GPU kernels for data already in GPU memory.

## What it costs

- Generated C from a niche language (Bend2) in the build; needs clang to build from source

## Problems with the evidence

- The headline factors compare against b3sum's serial per-file processing
- Library tables predate a later change and were not rerun
- One machine; no compiler version
- The lead's 10.9x is 10.7x in the current README

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Apple M5 Pro, macOS, Bend2 2.0.39, official BLAKE3 1.8.7
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | 2,000 x 64 KiB | 275.4 ms | 25.7 ms | 10.7x |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | cargo sources (8,000 files) | 259.5 ms | 73.5 ms | 3.53x |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | 5 GiB file | 249.4 ms | 242.0 ms | 1.03x |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | shard 48, 101.5 GB (bigger than this Mac's 64 GB of RAM) | 211.4 s (526 s first run) | **7.65 s** | 27.6x |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | 2,000 x 64 KiB | 422.5 | 16.3 | 16.0 | **14.1** |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | Rust | 37.8 ms | `blake3::hash` 507 ms; `update_rayon` **31.9 ms** |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

> | hash 1 GiB in memory, all CPU cores | 27.8 ms (NEON + rayon) | 26.9 ms |
>
> — [github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382a…](https://github.com/gunta/turboblake/blob/be195183e280ef35edd8b55b1e96c5382af27dab/README.md)

</details>
