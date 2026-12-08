# rav1d (AV1 decoder, Rust port of dav1d)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust, with dav1d's x86 and Arm assembly linked in when the asm feature is on (the default)` · `BSD-2-Clause` · 🟢 active

> Memory-safe Rust port of the dav1d AV1 decoder; it aims for parity with dav1d but runs about 5-9% slower in every published measurement.

| | |
|---|---|
| **Beats** | dav1d, the C AV1 decoder rav1d was ported from (dav1d 1.5.1 built with Clang 20 in the independent run; Clang 18 in the project's own measurements), with the same hand-written assembly in both |
| **Claimed result** | Goal: "Performance on par with the C implementation". Independent run, Apple M3, 1 thread: rav1d 73.914 s vs dav1d 67.912 s, "about 9% (6 seconds) slower"; after two merged rav1d fixes 72.182 s, "a gap of about 6%" remaining. Project's figures: "about 6% slower" (port write-up; overhead cut from a peak of about 11% to under 6% on x86_64) and "about 5% slower" (bounty announcement) |
| **Workload** | Decoding Netflix's Chimera AV1 8-bit 1920x1080 6736 kbps sample with the dav1d command-line tool built from either codebase, output discarded; the independent run is single-threaded (--threads 1) with hyperfine, 2 warmup runs and 10 timed runs; the project's runs use 8 threads. |
| **Metric** | wall time (mean), and rav1d's overhead relative to dav1d |
| **Hardware** | MacBook Air M3, 8 cores (independent run); AMD Ryzen 7 7700X (project's runs) |
| **OS** | macOS (independent run); not stated for the project's runs |
| **Toolchain** | Independent run: rustc 1.88.0-nightly (2025-04-30, LLVM 20.1.2) for rav1d, Homebrew Clang 20.1.4 and meson for dav1d 1.5.1. Project's runs: rustc 1.81-nightly against dav1d built with Clang 18 |
| **Measured** | 2025-05-22 |
| **Last commit** | 2026-10-27 |
| **Platforms** | x86, x86_64 and aarch64 on stable Rust; arm and riscv64 need nightly; nasm is needed for x86 assembly |
| **Install** | cargo build --release to produce librav1d.a, a drop-in for libdav1d's C API (the crates.io crate rav1d 1.1.0 exposes the same C-style API; a Rust API is planned) |
| **Links** | [repository](https://github.com/memorysafety/rav1d) · [documentation](https://docs.rs/rav1d) · [benchmark](https://ohadravid.github.io/posts/2025-05-rav1d-faster/) |

## Verdict

rav1d does not claim to beat dav1d; its stated goal is parity, and every published measurement has it close to but short of that. An independent single-threaded run on an Apple M3 had it about 9% slower (73.914 s vs 67.912 s), and still about 6% slower after that author's two merged fixes; the project itself put the gap at about 6% in September 2024 and about 5% when it opened a $20,000 parity bounty in May 2025. The bounty ended on December 31, 2025, and no result showing parity has been published.

**Why tier A:** The headline numbers come from a developer outside the project who published the commands, the rav1d commit, the dav1d tag, the public Netflix test file, rustc and Clang versions and the machine. The project's own 5% and 6% figures are first-party, with CPU, thread count, test file and compilers stated but no tabulated timings.

## Use it when

- You decode untrusted AV1 streams and want the parsing and control code in safe Rust, and can afford a few percent of decode time
- You already link libdav1d's C API and want a drop-in, memory-safe replacement without sandboxing

## Skip it when

- Decode throughput is the priority: dav1d through bindings was faster in every published comparison
- You want an idiomatic Rust API: rav1d still exposes dav1d's C-style API
- You expect full memory safety: the assembly kernels shared with dav1d are still unsafe code

## How it is fast

rav1d keeps dav1d's speed mostly by keeping dav1d's work: it was transpiled from dav1d's C with c2rust, calls the same hand-written SIMD assembly for the low-level decoding kernels, and keeps dav1d's threading design, with relaxed atomics and a DisjointMut wrapper instead of locks so threads don't contend. The remaining gap is in the Rust parts. The project measured the transpiled code at 3.8% slower than C with about 7% more instructions executed; removing every bounds check recovered less than 1%.

## What it costs

- Slower than dav1d by roughly 5-9% in the published measurements
- The default toolchain is nightly Rust; the library builds on stable only for x86, x86_64 and aarch64
- The latest crates.io release (1.1.0, May 2025) tracks dav1d 1.5.1

## Problems with the evidence

- The independent run is one 1080p file, single-threaded, on one Apple M3; the 9% gap there is larger than the project's 5-6% from multithreaded x86_64 runs
- The project's 6% and 5% figures come without tabulated timings or per-platform results, and the project says the amount differs by benchmark, input and platform
- The $20,000 bounty to reach parity ran from May 14 to December 31, 2025; rav1d has since merged several perf commits and added a benchmark script, but no updated rav1d-vs-dav1d number has been published
- The project measured dav1d built with Clang 18 about 3% slower than with Clang 17, so the gap depends on which compiler builds the C baseline

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> So rav1d is about 9% (6 seconds) slower than dav1d for that sample file, at least on an M3 chip.
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> Measured on a MacBook Air M3 with 8 cores.
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> Time ( mean ± σ ) : 73.914 s ± 0.151 s
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> Time ( mean ± σ ) : 67.912 s ± 0.541 s
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> Time ( mean ± σ ) : 72.182 s ± 0.289 s
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> There is still a gap of about 6% between the two implementations
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> rustc 1.88.0-nightly ( b45dd71d1 2025-04-30 )
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> Homebrew clang version 20.1.4
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> git checkout 1.5.1
>
> — [ohadravid.github.io/posts/2025-05-rav1d-faster/](https://ohadravid.github.io/posts/2025-05-rav1d-faster/)

> Performance on par with the C implementation
>
> — [memorysafety.org/blog/porting-c-to-rust-for-av1/](https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/)

> Our rav1d implementation is currently about 6% slower than the current dav1d C implementation.
>
> — [memorysafety.org/blog/porting-c-to-rust-for-av1/](https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/)

> 8-bit, 1080p AV1 reference video on a Ryzen 7700X with 8 threads.
>
> — [memorysafety.org/blog/rav1d-performance-optimization/](https://www.memorysafety.org/blog/rav1d-performance-optimization/)

> All percentage performance comparisons use dav1d compiled with Clang 18 as a baseline. We baselined with Clang 18 because this is the same compiler backend used in the version of rustc we were using (1.81-nightly).
>
> — [memorysafety.org/blog/rav1d-performance-optimization/](https://www.memorysafety.org/blog/rav1d-performance-optimization/)

> we found that this initial transpiled version was 3.8% slower than the original C code, after we enabled all of the available assembly routines in both versions.
>
> — [memorysafety.org/blog/rav1d-performance-optimization/](https://www.memorysafety.org/blog/rav1d-performance-optimization/)

> we have reduced performance overhead from a peak of about 11% when we started optimizing the safe Rust implementation in earnest to under 6% now on x86_64.
>
> — [memorysafety.org/blog/rav1d-performance-optimization/](https://www.memorysafety.org/blog/rav1d-performance-optimization/)

> Our Rust-based rav1d decoder is currently about 5% slower than the C-based dav1d decoder (the exact amount differs a bit depending on the benchmark, input, and platform).
>
> — [memorysafety.org/blog/rav1d-perf-bounty/](https://www.memorysafety.org/blog/rav1d-perf-bounty/)

> 2025.12.31 Notice: This program has concluded.
>
> — [memorysafety.org/blog/rav1d-perf-bounty/](https://www.memorysafety.org/blog/rav1d-perf-bounty/)

> about 5% slower than dav1d. We need it to be at least as fast as dav1d.
>
> — [memorysafety.org/initiative/av1/](https://www.memorysafety.org/initiative/av1/)

> `librav1d` is designed to be a drop-in replacement for `libdav1d`, so it primarily exposes a C API with the same usage as `libdav1d`'s.
>
> — [github.com/memorysafety/rav1d/blob/2e7216c20ac2a75de204d6c8d7268b75…](https://github.com/memorysafety/rav1d/blob/2e7216c20ac2a75de204d6c8d7268b75a45959b4/README.md)

</details>
