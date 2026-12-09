# Bald (ELF, Mach-O, PE/COFF and WebAssembly linker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Linkers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> New multi-format linker in Rust: 1.56x faster than Mold on large ELF links, about 1.6x faster than Apple ld, and 4.84x faster than LLD for WebAssembly in the author's paired benchmarks.

| | |
|---|---|
| **Beats** | The fast linkers people move to from the platform default: Mold 3.0 (and Wild) on Linux, Apple ld 1230.1 and ld64.lld 23.1.0 on macOS, RAD 0.9.28-alpha and LLD on Windows, LLD 23.1.4 and Wild for WebAssembly |
| **Claimed result** | README cold-link geomeans: ELF '1.56×' vs Mold (7 links); Mach-O '1.62×' vs Apple ld and '2.49×' vs ld64.lld (13 links); PE/COFF '1.3×' vs RAD and '1.8×' vs LLD; WebAssembly '4.84×' vs LLD (49 workloads) and '1.72×' vs Wild (36). Per row: Mold/Bald 1.24× (Chrome release) to 1.87× (Godot release); rustc driver link 274 ms vs 313 ms (1.169) at 4 threads; macOS ripgrep release 16 ms, Apple ld 2.01x and ld64.lld 2.56x slower; Windows Clang 22.1.8 0.653 s, fastest RAD 2.06x slower. |
| **Workload** | Cold full links to a fresh output with warm inputs and Bald's cache and incremental layout disabled: Clang, ClickHouse, Firefox, Godot and Chrome from the Mold README corpus; librustc_driver.so; LLVM, swift-format, ruff, typst, rust-analyzer and ripgrep on macOS; SQLite to DuckDB on Windows; a 49-workload Wasm scorecard |
| **Metric** | link wall time (median), ratio of other linker's time to Bald's |
| **Hardware** | AMD EPYC 9454P (Linux ELF and Wasm), Apple M4 4P+6E (Mach-O), AMD EPYC 9254 24-core (Windows PE) |
| **OS** | Linux on ext4; macOS 26.1; Windows Server 2025 |
| **Toolchain** | All linkers as plain release builds (no PGO); Bald requires rustc 1.97+ |
| **Measured** | 2026-12-09 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Runs on Linux, macOS and Windows; links ELF, Mach-O, PE/COFF and WebAssembly |
| **Install** | npm install -g --allow-scripts=@bald-linker/bald @bald-linker/bald, or cargo install --locked --git https://github.com/kevinheavey/bald bald |
| **Links** | [repository](https://github.com/kevinheavey/bald) · [documentation](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/README.md) · [benchmark](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md) |

## Verdict

The benchmark document backs every README headline with paired, order-balanced runs and 95% intervals: 1.56x over Mold (geomean of seven Mold-corpus links, 1.24x to 1.87x), 1.35x to 2.01x over Apple ld and 2.06x to 3.22x over ld64.lld on 13 macOS links, 1.45x to 2.34x over the faster RAD mode on 12 Windows applications, and 4.84x over LLD on 49 Wasm workloads. Gains are workload-dependent and recent: on 2026-12-04 Bald was still slower than Mold (0.743) on the rustc driver link before same-day changes made it 1.17x faster.

**Why tier A:** Public harness scripts, CPUs, operating systems, filesystems and rival versions are stated, all linkers built as plain release builds, with paired rounds and bootstrap intervals; first-party, and raw benchmark evidence is kept outside Git.

## Use it when

- Link time dominates your edit-build-test loop on large C++ or Rust binaries
- You already use Mold, LLD or ld64 and want a faster drop-in that accepts the same command lines (it runs as ld.lld, ld64.lld, lld-link, wasm-ld or ld.bfd)

## Skip it when

- You need a mature, widely deployed linker; Bald's crates say 'External use not supported'
- Peak memory matters: on the rustc driver link Bald used 911 MiB against 711 MiB for Mold and 568 MiB for Wild

## How it is fast

Bald is multithreaded throughout on its own fork of rayon and memory-maps its inputs (memmap2), and on Windows it uses large pages when the process holds the lock-memory privilege; it also has an incremental relinking layout and a link cache, which were disabled for these cold-link comparisons.

## What it costs

- Higher peak memory than Wild on most rows and than Mold on some
- A very young project tracking rustc 1.97+; the full build needs a shared LLVM SDK and a C++17 compiler

## Problems with the evidence

- First-party; raw benchmark evidence is kept outside Git
- Results move fast: the same day as the rustc-driver table, an earlier Bald was 0.743x Mold's speed on that link
- The README's PE/COFF line (1.3x vs RAD, 6 applications) does not match the current 12-application table, where the fastest RAD mode was 1.45x to 2.34x slower
- Windows numbers use large pages, which an ordinary non-elevated terminal does not get; without them Bald was 1.12x to 1.30x slower

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | ELF | **1.56×** vs Mold | 7 Linux application links | | Mach-O | **1.62×** vs Apple `ld`, **2.49×** vs `ld64.lld` | 13 macOS links | | PE/COFF | **1.3×** vs RAD, **1.8×** vs LLD | 6 Windows applications | | WebAssembly | **4.84×** vs LLD, **1.72×** vs Wild |…
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/README.md)

> On 2026-12-03, `scripts/bench-large-cpp.py` compared Bald `bf090fac41` with Mold on seven workloads from the Mold README corpus. Each workload used 12 paired rounds with fresh outputs on ext4, warm inputs, fork mode, and Bald's cache disabled. The equal-workload geometric mean speedup was **1.56×**.
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> | Godot release | 1.87× | | Chrome x86-64 release | 1.24× |
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> | 4 each | 274 ms | 313 ms | 1.169 [1.114, 1.227] | | Linker defaults | 211 ms | 265 ms | 1.270 [1.208, 1.335] |
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> The same day, before the changes `f3f3521781` to `7083d662e7`, the 4-thread ratio was 0.743 [0.724, 0.763] and the default-thread ratio 0.755 [0.726, 0.784].
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> Bald's peak memory on this row, 911 MiB, is above Mold's (711 MiB) and Wild's (568 MiB).
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> 2026-12-03, Apple M4 (4P+6E, APFS), macOS 26.1 with SDK 26.1. Bald is the release build of `68366dbe15`. The other linkers are Apple `ld` 1230.1 and Homebrew `ld64.lld` 23.1.0.
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> | ripgrep, release | 16 ms | 2.01 [1.97, 2.04] | 2.56 [2.50, 2.57] |
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> | Clang 22.1.8 | 0.653 s | 1.29 [1.26, 1.30] | 2.06 [2.03, 2.08] | 2.27 |
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> 2026-12-09, AMD EPYC 9254 (24 cores, 48 threads, Windows Server 2025)
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> | LLD | 49 | 4.84× | 4.79–4.89× | | Wild | 36 | 1.72× | 1.70–1.73× |
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> Raw benchmark evidence stays outside Git.
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

> It rebuilds Bald from the measured tree and builds Wild and Mold, all as plain release builds (no PGO for any linker).
>
> — [github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b1025…](https://github.com/kevinheavey/bald/blob/654e80b799baaec27f5da592302b8b102551280b/clanker-docs/BENCHMARKS.md)

</details>
