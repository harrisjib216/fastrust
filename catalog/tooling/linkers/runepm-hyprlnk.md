# hyprlnk (linker for Windows, macOS and Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Linkers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Cross-platform linker that drops in for ld-prime, lld-link and GNU ld: 2.3x faster than Apple's linker, 1.8-1.9x faster than lld-link, behind wild but ahead of mold on Linux.

| | |
|---|---|
| **Beats** | Apple ld (ld-prime) on macOS, lld-link (and rust-lld, which it says performs the same) on Windows, mold and lld on Linux; wild as the fastest Linux reference |
| **Claimed result** | macOS, Apple M5, 609 MB input: hyprlnk 75 ms, Apple ld 172 ms, ld64.lld 23.1 310 ms (median of 7). Windows, Core i5-10400F, 715 MB input: executable only 440 ms vs lld-link 845 ms (1.9×), with PDB 1.09 s vs 1.93 s (1.8×). Linux, same CPU, tmpfs, Igel dev link: hyprlnk 258 ms, wild 255 ms, mold 427 ms, lld 478 ms; -S link 138 ms vs wild 100 ms, mold 256 ms, lld 311 ms |
| **Workload** | Linking the Igel build tool's dev-profile executable (2,337-3,640 Rust objects, 600-715 MB of input, with full debug info, PDB on Windows) and a stripped -S variant, replayed from captured link command lines |
| **Metric** | wall time including process start-up (median of 7 or 11 interleaved rounds; best of 7 on Windows) |
| **Hardware** | Apple M5 (10 cores, MacBook Air); Intel Core i5-10400F (6 cores, 12 threads) for Windows and Linux |
| **OS** | macOS 27, Windows 11, Linux 7.2 |
| **Toolchain** | Rust MSRV 1.89; linkers compared: ld-prime ld-27037, ld64.lld 23.1, lld-link 22.1, wild 0.10, mold 3.0, lld 23.1 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-25 |
| **Platforms** | Windows (x64, ARM64, x86, PE/COFF with PDB), macOS (arm64, arm64e, x86_64), Linux ELF (x86-64, x86, AArch64, ARM, RISC-V 64, ppc64le, s390x, LoongArch) |
| **Install** | cargo install hyprlnk |
| **Links** | [repository](https://github.com/runepm/hyprlnk) · [documentation](https://docs.rs/hyprlnk) · [benchmark](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md) |

## Verdict

Linking the Igel build tool's dev binary, it was 2.3x faster than Apple's ld-prime (75 ms vs 172 ms) and 1.8x-1.9x faster than lld-link on Windows, and on Linux it took 55-70% of mold's time while being honest that wild is 1-5% faster with debug info and a third faster without. MSVC's own link.exe, which the crate description says it is 'the fastest' against on Windows, is not in the tables.

**Why tier C:** First-party measurements on named CPUs with interleaved rounds and a documented capture-and-replay method, but one machine per OS, no raw data or scripts committed, and the linked program is the author's own build tool.

## Use it when

- Debug builds on macOS or Windows where linking a large Rust binary is a noticeable share of each edit-build cycle
- You want one linker across Windows, macOS and Linux

## Skip it when

- Linux, where wild was as fast or faster in every measured case
- You depend on link.exe-specific behaviour; link.exe itself was not benchmarked

## How it is fast

Inputs are memory-mapped and parsed in parallel waves with symbol names hashed once on the parsing threads into sharded tables; garbage collection uses work-stealing marking that classifies relocations as it goes; sections are written in parallel into a mapped output, with the PDB built alongside the image on Windows and code signing hashed while helper threads write the file on macOS. Teardown is left to process exit.

## What it costs

- A young linker compared with ld64, lld and GNU ld for edge-case compatibility

## Problems with the evidence

- Benchmarks link the author's own build tool on one machine per OS
- link.exe is not measured on Windows; lld-link is usually already faster than it
- Released with version number 2027.0.0 in October 2026

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> running roughly **twice as fast** as the fastest alternatives
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/README.md)

> Apple M5 (10 cores, MacBook Air), macOS 27, inputs in the file cache; the three linkers take turns, 7 rounds, wall-clock time including process startup.
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> | Median | **75 ms** | 172 ms | 310 ms |
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> | | hyprlnk | Apple `ld` (ld-prime, ld-27037) | ld64.lld 23.1 |
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> a 189 MB PDB. Intel Core i5-10400F (6 cores, 12 threads), Windows 11, inputs in the file cache, best of 7 runs, wall-clock time including process startup (about 70 ms per process here).
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> | Executable only (`/DEBUG:NONE`) | **440 ms** | 845 ms | 1.9× | | Executable + PDB | **1.09 s** | 1.93 s | 1.8× |
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> Intel Core i5-10400F (6 cores, 12 threads), Linux 7.2, inputs in the file cache, outputs on tmpfs; the linkers take turns, 11 rounds after a warm-up, wall-clock time including process startup.
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> | Igel, dev (3,640 objects, 600 MB in, 308 MB out) | 258 ms | **255 ms** | 427 ms | 478 ms |
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> | Igel, `-S` (77 MB out) | 138 ms | **100 ms** | 256 ms | 311 ms |
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> hyprlnk links in 55–70 % of mold's time and 45–65 % of lld's. wild is ahead: by 1–5 % with debug info and by a third without it.
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> Linking Igel's own `igl` (dev profile): 258 objects and 202 rlibs on the command line (2,561 objects loaded, 445,000 atoms), libSystem, Security and CoreFoundation from the SDK's text stubs, 609 MB of input
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> Linking Igel's own `igl.exe` (dev profile): 2,337 objects from 221 archives (250 crates plus the standard library), 715 MB of input
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

> | | hyprlnk | wild 0.10 | mold 3.0 | lld 23.1 |
>
> — [github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16…](https://github.com/runepm/hyprlnk/blob/906367aa9715ecd9401278d5d122b4405c16fcde/docs/performance.md)

</details>
