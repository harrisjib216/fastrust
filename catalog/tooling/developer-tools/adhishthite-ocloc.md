# ocloc (line-of-code counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Line-of-code counter about 3x faster than scc and 4x faster than tokei on Linux, with a fraction of their peak memory.

| | |
|---|---|
| **Beats** | tokei 15.0.0 and scc 4.1.0 with default settings (cloc 2.12 as a reference) |
| **Claimed result** | Linux 8-vCPU, 16 repos: median 3.23× faster than scc and 4.35× faster than tokei, 6.8× and 3.8× less RAM; torvalds/linux 235.8 ms (13.3 MiB) vs scc 823.9 ms (258.0 MiB) vs tokei 1.076 s (170.0 MiB); microsoft/TypeScript 75.3 ms vs 408.0 ms vs 1.198 s. Linux 2-vCPU: median 3.00× vs scc, 3.74× vs tokei. Apple M1 Pro: 1.30×–6.75× vs scc, 1.19×–5.71× vs tokei; ripgrep 13.5 ms vs 17.6 ms vs 16.0 ms |
| **Workload** | Count lines in fresh --depth 1 clones of 16 real repositories (ripgrep to llvm-project) with each tool's default settings, warm cache |
| **Metric** | wall time (median of 5 interleaved rotated rounds) and peak RSS |
| **Hardware** | Linux VMs with 8 vCPU/16 GiB and 2 vCPU/4 GiB (Intel Xeon 2.50-2.90 GHz, XFS); Apple M1 Pro, 32 GiB, APFS |
| **OS** | Linux x86_64 and macOS arm64 |
| **Toolchain** | ocloc 2.1.0 --release, fat LTO, stripped |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux, macOS |
| **Install** | cargo install ocloc (or cargo binstall ocloc, brew) |
| **Links** | [repository](https://github.com/adhishthite/ocloc) · [documentation](https://docs.rs/ocloc) · [benchmark](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md) |

## Verdict

Across 16 repositories on an 8-vCPU Linux VM ocloc's median speedup is 3.23x over scc and 4.35x over tokei, and it wins all 35 runs across three machines; on the Linux kernel it took 235.8 ms vs 823.9 ms (scc) and 1.076 s (tokei) with 13.3 MiB peak RSS. Gains are smaller on an M1 Pro (1.30x over scc and 1.19x over tokei on ripgrep). Each tool ran with its own defaults, so file sets and totals are not identical (ocloc reports generated, vendored and minified files separately), and the macOS runs read unmodified files out of Git packfiles, a path the other tools don't have.

**Why tier A:** Benchmark scripts are in the repository, repository commits, tool versions, build flags (release, fat LTO) and machines (Intel Xeon VMs, Apple M1 Pro) are stated, with 5 interleaved rounds; first-party.

## Use it when

- You count lines on large repositories in CI or agent loops and want low memory
- You want generated, vendored and minified files separated from headline totals

## Skip it when

- You need exactly tokei's or cloc's language rules and totals
- The repository is small: on ripgrep it saves a few milliseconds

## How it is fast

A parallel walker with bounded work stealing scans files inline once queues fill, reuses directory descriptors through openat and per-worker buffers, counts lines with 32-byte NEON/AVX2 SIMD, streams files over 1 MiB in 64 KiB chunks, and on macOS reads unmodified tracked files straight from Git packfiles to avoid per-file open() calls.

## What it costs

- Requires Rust 1.95 to build from source; the Git features add binary size (about 5.3 MiB vs 2.5 MiB scan-only)

## Problems with the evidence

- First-party benchmark; each tool counts with its own defaults, so file sets differ
- Warm-cache runs; the macOS path reads Git pack objects rather than files
- The cloc comparison for elasticsearch mixes machines (cloc on M1 Pro, ocloc on Linux)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> **Median across all 16 repos:** **3.23× faster & 6.8× less RAM than `scc`** · **4.35× faster & 3.8× less RAM than `tokei`** *(16 / 16 sweep)*
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> | 14 | **`torvalds/linux`** | **233.5 / 235.8 ms** *(13.3 MiB)* | 823.9 ms *(258.0 MiB)* | 1.076 s *(170.0 MiB)* |
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> | 11 | **`microsoft/TypeScript`** | **72.8 / 75.3 ms** *(10.6 MiB)* | 408.0 ms *(120.4 MiB)* | 1.198 s *(55.7 MiB)* |
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> **Median across all 8 repos:** **3.00× faster & 10.9× less RAM than `scc`** · **3.74× faster & 4.7× less RAM than `tokei`**
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> **Range across all 11 repos:** **1.30×–6.75× faster & 2.4×–9.7× less RAM than `scc`** · **1.19×–5.71× faster & up to 22.9× less RAM than `tokei`**
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> | 1 | **`BurntSushi/ripgrep`** | `3e85c6c148` | 178 | **13.1 / 13.5 ms** *(10.2 MiB)* | 17.6 ms *(25.6 MiB)* | 16.0 ms *(7.5 MiB)* |
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> - **Linux x86_64**: Isolated Linux VMs — **8-vCPU / 16 GiB** and **2-vCPU / 4 GiB CI-sized** runners (Intel Xeon 2.50–2.90 GHz, XFS), warm page cache, 5 interleaved rounds with rotated tool order per round, Peak RSS via `/usr/bin/time -v`.
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> - **Tested binaries**: `ocloc 2.1.0` (`--release`, fat LTO, stripped), `scc 4.1.0`, `tokei 15.0.0`, `cloc 2.12` (where noted).
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> - **Commands**: `ocloc <dir>`, `scc <dir>`, `tokei <dir>` using each tool's default settings (`ocloc` uses stat-validated read-only Git pack reads on macOS and `openat` filesystem reads on Linux
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/documentation/BENCHMARKS.md)

> are excluded from headline totals and summarized in a footer. Pass `--all` to include them.
>
> — [github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923…](https://github.com/adhishthite/ocloc/blob/8206bce4c449db4460c9f47666e347923d1507d9/README.md)

</details>
