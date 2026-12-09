# blazehash (forensic file hasher, hashdeep successor in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> hashdeep-compatible forensic hasher in Rust: 1.1-2x faster on large files on Apple silicon, slower on many small files.

| | |
|---|---|
| **Beats** | hashdeep 4.4 (C, Homebrew build), the standard forensic recursive hashing and audit tool |
| **Claimed result** | 1 GiB, blazehash vs hashdeep: SHA-256 2.182 s vs 2.485 s (1.14x), MD5 1.447 s vs 2.135 s (1.48x), SHA-1 0.879 s vs 1.803 s (2.05x). SHA-256 at 64 MiB: 0.97x. BLAKE3 1,640 MB/s, 2.8× hashdeep's SHA-1 at 595 MB/s. Many 2 KiB files, SHA-256: 0.51x (100 files) to 0.78x (5,000 files) |
| **Workload** | Hashing single deterministic files of 64 MiB to 1 GiB from warm cache with one algorithm at a time (MD5, SHA-1, SHA-256, BLAKE3), and batches of 100 to 10,000 2 KiB files with SHA-256 |
| **Metric** | wall time, mean of 7 runs (5 for small files) with 95% CI; speedup = hashdeep mean / blazehash mean |
| **Hardware** | Apple MacBook Pro, M4 Pro (14-core), 24 GiB, APFS on internal NVMe |
| **OS** | macOS 15.7.5 |
| **Toolchain** | blazehash 0.2.2 built with cargo build --release on rustc 1.88.0; hashdeep 4.4 from Homebrew |
| **Measured** | 2026-04-10 |
| **Last commit** | 2026-11-04 |
| **Platforms** | macOS, Linux and Windows |
| **Install** | cargo install blazehash, or brew tap SecurityRonin/tap && brew install blazehash |
| **Links** | [repository](https://github.com/SecurityRonin/blazehash) · [documentation](https://github.com/SecurityRonin/blazehash#readme) · [benchmark](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md) |

## Verdict

The README's performance table shows only the 1 GiB rows (1.14x SHA-256, 1.48x MD5, 2.05x SHA-1) and a BLAKE3 figure, 2.8x faster than hashdeep's best algorithm, that compares a different hash function. The full benchmark page is more candid: SHA-256 is 0.97x-1.14x across file sizes, the SHA-1 doubling comes from ARM SHA instructions the Homebrew hashdeep build does not use and, by the page's own warning, will not reproduce on x86-64, and on many small files blazehash is slower, 0.51x-0.78x of hashdeep's speed.

**Why tier A:** First-party, but the harness script and raw results are in the repository and the page states the machine, OS, filesystem, both tool versions, the Rust toolchain, run counts with confidence intervals and the date; one machine only.

## Use it when

- Hashing large evidence images on Apple silicon, especially with SHA-1 or MD5
- You can choose BLAKE3 for new manifests
- You want its extra features (signed manifests, remote storage, fuzzy hashes) on top of hashdeep-style audit

## Skip it when

- Triage over many small files, where hashdeep was faster in the same benchmark
- x86-64 machines expecting the SHA-1 doubling, which the page says will not reproduce there
- SHA-256 is the required algorithm and the files are under a few hundred MB: the gain is 0.97x-1.13x

## How it is fast

It uses the RustCrypto hash implementations, which LLVM compiles to ARMv8 SHA-1 instructions on Apple silicon, hashes files on a Rayon thread pool, and offers BLAKE3, which is several times faster than any algorithm hashdeep supports.

## What it costs

- Thread-pool dispatch costs about 20-40 µs per file, which dominates on tiny files

## Problems with the evidence

- Measured on blazehash 0.2.2; the repository is at 0.2.6
- One Apple silicon machine; hashdeep was the Homebrew build without -march=native

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> | **Machine** | Apple MacBook Pro, M4 Pro (14-core) | | **OS** | macOS 15.7.5 (Sequoia) |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | **blazehash** | 0.2.2 (`cargo build --release`, Rust 1.88.0) | | **hashdeep** | 4.4 (Homebrew) |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | **Run date** | 2026-04-10 |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | 64 MiB | 0.145 ± 0.002 | 0.140 ± 0.003 | 0.97x |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | **1 GiB** | **2.182 ± 0.148** | **2.485 ± 0.230** | **1.14x** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | **1 GiB** | **1.447 ± 0.032** | **2.135 ± 0.405** | **1.48x** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | **1 GiB** | **0.879 ± 0.006** | **1.803 ± 0.136** | **2.05x** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> **This 2× speedup is ARM-specific and will not reproduce on x86-64.**
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> Compared to hashdeep's fastest supported algorithm (SHA-1 at 595 MB/s), BLAKE3 is **2.8× faster** on this hardware.
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | **1 GiB** | **0.655 ± 0.110** | **1,640 MB/s** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | 100 | 268 | 137 | **0.51x** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | 5,000 | 49 | 39 | **0.78x** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> **blazehash is slower on small-file workloads.**
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> - blazehash is **1.3–2× slower** on small-file batches (100–10,000 × 2 KiB)
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> Rayon's per-file dispatch overhead (~20-40 µs) is significant relative to hashing 2 KiB of data (~4 µs).
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/docs/benchmarks.md)

> | 1 GiB, SHA-256 | 2,182 ms | 2,485 ms | **1.14x** | | 1 GiB, MD5 | 1,447 ms | 2,135 ms | **1.48x** | | 1 GiB, SHA-1 | 879 ms | 1,803 ms | **2.05x** |
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/README.md)

> BLAKE3 runs at **1,640–1,780 MB/s** — 2.8x faster than hashdeep's best algorithm.
>
> — [github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a849…](https://github.com/SecurityRonin/blazehash/blob/33f8d3a8c62967a15debdb2a84940c806a835903/README.md)

</details>
