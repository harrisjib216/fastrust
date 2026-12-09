# tac (SIMD rewrite of GNU tac)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> A Rust rewrite of GNU tac with SIMD newline search over memory-mapped files, claimed 2.55x to 3x faster than GNU tac with no published timings.

| | |
|---|---|
| **Beats** | GNU Coreutils tac |
| **Claimed result** | README: 2.55x faster than GNU Coreutils tac with mitigations disabled, "more otherwise"; tac 2.0 release post: up to 3x faster than GNU tac with speculative-execution mitigations disabled |
| **Workload** | Reversing the lines of large files (the author mentions 100 GiB+ log files and ~40 GiB test payloads); the inputs and timings behind the ratios are not given. |
| **Metric** | time |
| **Measured** | 2021-08 |
| **Last commit** | 2024-01-22 |
| **Platforms** | Cross-platform (Linux, macOS, Windows); AVX2 on x86-64 detected at run time, NEON on aarch64 only with the nightly feature |
| **Install** | cargo install tac |
| **Links** | [repository](https://github.com/neosmart/tac) · [documentation](https://neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-the-worlds-fastest-tac/) · [benchmark](https://neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-the-worlds-fastest-tac/) |

## Verdict

The README says 2.55x faster than GNU tac with speculative-execution mitigations off and more with them on, and the 2.0 release post says up to 3x, but neither publishes a single timing, file size, CPU or command line, so the figure can't be checked or put in context. The design (AVX2/NEON newline search over a memory-mapped file) makes a large win on big files plausible, and the speed only applies to files: piped input is buffered first, spilling to disk past 4 MiB.

**Why tier D:** First-party ratios with no data behind them: no timings, inputs, hardware or benchmark script are published (the post only mentions hyperfine).

## Use it when

- Reversing very large log files read from disk, e.g. tac --line-buffered access.log | grep foo to get the newest matches first
- You want an MIT-licensed tac on Windows or macOS as well as Linux

## Skip it when

- Input comes from a pipe: it must be buffered completely before the first line is printed, and past 4 MiB it spills to disk
- Files are small; the startup cost dominates and GNU tac is already instant

## How it is fast

The file is memory-mapped and scanned backwards for newlines with AVX2 (runtime-detected) or NEON, so it finds line ends 32 bytes at a time and avoids read() syscalls, which are costlier with speculative-execution mitigations enabled; lines are then written out in reverse order without copying the file.

## What it costs

- aarch64 NEON acceleration needs the nightly compiler and the nightly feature
- stdin input is buffered in memory and then on disk before output starts

## Problems with the evidence

- No timings, file sizes, CPU, OS or command lines are published for the 2.55x or 3x figures
- The README and the release post give different ratios (2.55x vs up to 3x) for the same comparison
- The speedup is stated with mitigations disabled; with them enabled it is claimed to be larger but is not quantified
- Last release (2.1.0) and commit were in January 2024

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> It is significantly (2.55x if mitigations disabled, more otherwise) faster than the version of `tac` that ships with GNU Coreutils, in addition to being more liberally licensed.
>
> — [github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef…](https://github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef59/README.md)

> This `tac` implementation uses simd-acceleration for new line detection
>
> — [github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef…](https://github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef59/README.md)

> utilizes memory-mapped files on all supported operating systems
>
> — [github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef…](https://github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef59/README.md)

> `tac` will try to buffer in memory, but once it exceeds a certain high-water mark (currently 4 MiB), it switches to disk-based buffering
>
> — [github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef…](https://github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef59/README.md)

> Currently arm64 (aarch64) NEON acceleration is only available with the nightly compiler.
>
> — [github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef…](https://github.com/neosmart/tac/blob/90860f1e2ba55c757c2d53f77464bfaa2c0bef59/README.md)

> Our tac 2.0 release is up to 3x faster than the GNU Coreutils version of tac if benchmarking with speculative execution mitigations disabled.
>
> — [neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-th…](https://neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-the-worlds-fastest-tac/)

> I used hyperfine for this
>
> — [neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-th…](https://neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-the-worlds-fastest-tac/)

> proceeded to benchmark the two on some large (~40 GiB) payloads
>
> — [neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-th…](https://neosmart.net/blog/2021/using-simd-acceleration-in-rust-to-create-the-worlds-fastest-tac/)

</details>
