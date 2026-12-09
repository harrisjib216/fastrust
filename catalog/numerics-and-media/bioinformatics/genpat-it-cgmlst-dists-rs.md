# cgmlst-dists-rs (cgMLST pairwise distance matrix)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (optional CUDA path)` · `GPL-3.0-only` · 🟢 active

> Rust port of cgmlst-dists with byte-identical output; about 18-20x faster than the C original on an AVX-512 machine thanks to a vectorized distance loop.

| | |
|---|---|
| **Beats** | Torsten Seemann's cgmlst-dists 0.6.0 (C, OpenMP, built with -Ofast -fopenmp) |
| **Claimed result** | Full matrix, best of three: 2 099 x 1 748 real Listeria, 1 thread: 0.72 s vs 13.2 s; 80 threads: 0.06 s vs 1.0 s; 20 000 x 3 000 synthetic, 80 threads: 5.2 s vs 106 s. |
| **Workload** | All-pairs Hamming distance (differing loci where both are present) between cgMLST allele profiles, writing the full N x N TSV matrix. |
| **Metric** | time |
| **Hardware** | 80-core x86-64 machine with AVX-512 (model not stated) |
| **Toolchain** | Release profile with LTO; README recommends RUSTFLAGS="-C target-cpu=native", but the benchmark build flags are not stated |
| **Last commit** | 2026-11-12 |
| **Platforms** | x86-64 and other targets; AVX-512 used where available; optional NVIDIA GPU |
| **Install** | conda install -c bioconda cgmlst-dists-rs, or cargo build --release |
| **Links** | [repository](https://github.com/genpat-it/cgmlst-dists-rs) · [documentation](https://genpat-it.github.io/cgmlst-dists-rs/) · [benchmark](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md) |

## Verdict

Computing full allele-distance matrices with md5-identical output, it took 0.72 s against 13.2 s single-threaded on a real Listeria table, and 5.2 s against 106 s at 80 threads on a 20,000 x 3,000 synthetic table. The README attributes the gap to the C inner loop staying scalar while the Rust loop vectorizes to AVX-512, so it will be smaller on CPUs without AVX-512.

**Why tier C:** First-party, best of three, with the C build flags and run options stated and a script to regenerate the synthetic inputs, but the machine is only described as an 80-core x86-64 box with AVX-512 and the Rust build flags for the run are not stated.

## Use it when

- You build distance matrices for thousands of cgMLST profiles (outbreak surveillance) with cgmlst-dists
- Your CPUs have AVX-512, or you have an NVIDIA GPU for 50k-sample matrices

## Skip it when

- Your matrices are small: the C tool already finishes in about a second

## How it is fast

The inner loop (differ and both present) is written so LLVM vectorizes it into packed compare, mask and add instructions (AVX-512 where available, confirmed in the disassembly), while the C original's loop stays scalar because of an early return and per-element abs(). rayon work-stealing balances the triangular workload, and only the upper triangle is stored.

## What it costs

- Best performance needs a target-cpu=native build or an AVX-512 machine

## Problems with the evidence

- Machine model, OS and date are not stated; first-party
- Gains depend on SIMD width; no AVX2-only numbers are given
- The C tool was run with its distance cap disabled (-x 100000) so both compute the full matrix

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Full matrix on an 80-core x86-64 box with AVX-512; both tools produce md5-identical output. tseemann `cgmlst-dists` 0.6.0 is built with its Makefile (`-Ofast -fopenmp`) and run with `-j` = core count and `-x 100000` (distance cap disabled, so it computes the same thing). Best of three.
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> | 2 099 × 1 748 (real Listeria, hashed) | 1 | **0.72 s** | 13.2 s |
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> | 2 099 × 1 748 (real Listeria, hashed) | 80 | **0.06 s** | 1.0 s |
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> | 20 000 × 3 000 (synthetic) | 80 | **5.2 s** | 106 s |
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> The C inner loop stays scalar (an early `return` inside the loop plus per-element `abs()` block auto-vectorization), while this one runs AVX-512.
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> the inner loop (`differ && both present`) is written so LLVM vectorizes it to packed compare + mask + packed-add (AVX-512 on capable CPUs). Verified in the disassembly (`vpcmpeqd`/`vptestmd`/`vpaddd`).
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> - **rayon** work-stealing parallelism over the (imbalanced) triangular workload.
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo build --release
>
> — [github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e…](https://github.com/genpat-it/cgmlst-dists-rs/blob/d5bf7d35360360736ca99945e56412510ac9229f/README.md)

</details>
