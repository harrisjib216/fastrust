# parasailors

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust bindings to C (parasail)` · `MIT` · 🔴 abandoned

> 2016 Rust bindings to the parasail SIMD alignment library; alignment scores came out 70x to 109x faster than rust-bio's scalar aligner, but rust-bio was computing full alignments.

| | |
|---|---|
| **Beats** | rust-bio 0.4.0's scalar pairwise Aligner (global, local and semiglobal) |
| **Claimed result** | Two 5,000-nucleotide sequences: rust-bio 992,524,365 ns/iter (global), 1,041,005,609 (local) and 990,937,047 (semiglobal); parasailors 14,096,259 / 11,006,416 / 13,909,503 ns/iter with a fresh profile and 12,647,865 / 9,543,404 / 12,465,250 reusing the profile. The README calls this a 98.7% - 98.9% speedup. About 70x to 80x for global and semiglobal and 95x to 109x for local (derived from page data). |
| **Workload** | Pairwise global, local (Smith-Waterman) and semiglobal alignment of two random 5,000 bp DNA sequences |
| **Metric** | time per alignment (ns/iter) |
| **Hardware** | Intel Xeon E5-2603 v3 @ 1.60GHz (AVX2) |
| **OS** | Linux (from /proc/cpuinfo; distribution not stated) |
| **Toolchain** | rustc 1.8.0-nightly (3c9442fc5 2016-02-04), cargo bench |
| **Measured** | 2016-02 |
| **Last commit** | 2016-07-25 |
| **Platforms** | Unix-like systems that can build parasail with autotools; SIMD dispatch at runtime |
| **Install** | cargo add parasailors |
| **Links** | [repository](https://github.com/dikaiosune/parasailors) · [documentation](https://docs.rs/parasailors) · [benchmark](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md) |

## Verdict

The 70x to 109x gap is mostly not like for like: parasailors calls parasail's score-only SIMD kernels with an identity matrix and gap costs of 1, while the rust-bio bench computes full alignments with traceback under different scoring. The speed comes from the parasail C library itself, which the bindings wrap, and the numbers are from a February 2016 nightly.

**Why tier A:** Both benchmarks are public (parasailors benches and rust-bio's tagged v0.4.0 benches), and the README states the rustc nightly and the Xeon E5-2603 v3 CPU.

## Use it when

- You only need alignment scores for many sequences against one query, and you can build parasail's C library; today, prefer maintained bindings or a pure-Rust SIMD aligner

## Skip it when

- You need the alignment itself (CIGAR, traceback); these bindings only return scores
- You cannot ship a C toolchain and autotools build

## How it is fast

It calls parasail's striped SIMD dynamic-programming kernels (SSE or AVX2, chosen at run time, with saturation checks to pick the narrowest integer width that doesn't overflow) and lets a query profile be built once and reused across many database sequences.

## What it costs

- C dependency built with autotools
- unsafe FFI and a small, score-only API

## Problems with the evidence

- Score-only parasail kernels vs rust-bio computing full alignments with traceback
- Different scoring: parasailors used an identity matrix with gap open and extend of 1; the rust-bio bench used match +1, mismatch -1 and its own gap parameters
- The rust-bio and parasailors runs are separate cargo bench invocations from February 2016; rust-bio's aligner has changed since
- The crate has not been updated since 2016 and calls itself immature

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Using the same 5kb random sequences on the same machine (CPU supports AVX2).
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md)

> rustc 1.8.0-nightly (3c9442fc5 2016-02-04)
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md)

> model name	: Intel(R) Xeon(R) CPU E5-2603 v3 @ 1.60GHz
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md)

> A *very* rough estimate suggests that on my machine, parasailors achieves a 98.7% - 98.9% speedup vs [rust-bio](https://github.com/rust-bio/rust-bio)'s sequential alignment, with the obvious tradeoff of needing to call out to native C code to achieve the speedup.
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md)

> test bench_aligner_wc_global     ... bench: 992,524,365 ns/iter (+/- 12,619,674) test bench_aligner_wc_local      ... bench: 1,041,005,609 ns/iter (+/- 14,608,932) test bench_aligner_wc_semiglobal ... bench: 990,937,047 ns/iter (+/- 7,047,941)
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md)

> test bench_global_fresh_profile     ... bench:  14,096,259 ns/iter (+/- 50,964) test bench_global_reuse_profile     ... bench:  12,647,865 ns/iter (+/- 55,200) test bench_local_fresh_profile      ... bench:  11,006,416 ns/iter (+/- 35,788) test bench_local_reuse_profile      ... bench:   9,543,404 ns/iter (+/- 49,748) test bench_semiglobal_fresh_profile ... bench:  13,909,503 ns/iter (+/- 30,403) …
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/README.md)

> // 5,000 random nucleotides, GC content = .55
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/benches/pairwise.rs)

> b.iter(|| local_alignment_score(&profile, STR_2, 1, 1));
>
> — [github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3…](https://github.com/dikaiosune/parasailors/blob/24c7c91b18723c537155f6c93cb3e27a27a54508/benches/pairwise.rs)

> let score = |a: u8, b: u8| if a == b {1i32} else {-1i32};
>
> — [github.com/rust-bio/rust-bio/blob/d856d662274262dfd29e6373421e9f13f…](https://github.com/rust-bio/rust-bio/blob/d856d662274262dfd29e6373421e9f13fd449131/benches/pairwise.rs)

> b.iter(|| { aligner.local(STR_1, STR_2) });
>
> — [github.com/rust-bio/rust-bio/blob/d856d662274262dfd29e6373421e9f13f…](https://github.com/rust-bio/rust-bio/blob/d856d662274262dfd29e6373421e9f13fd449131/benches/pairwise.rs)

</details>
