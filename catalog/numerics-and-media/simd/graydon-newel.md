# newel (vectorized column evaluator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Bulk SIMD column operations for interpreters; its 6x 'SIMD over scalar' numbers come from a baseline that calls a non-inlined function per element.

| | |
|---|---|
| **Beats** | Scalar loops in the same bench file that call a #[inline(never)] function per element |
| **Claimed result** | Single thread (README): add_u8_newel 346,318 ns/iter = 3027 MB/s, add_u8_scalar 2,089,541 ns/iter = 501 MB/s; lt_u8_newel 335,296 = 3127 MB/s vs lt_u8_scalar 2,105,158 = 498 MB/s; add_u64_newel 2,265,895 = 3702 MB/s vs add_u64_scalar 2,202,050 = 3809 MB/s. 40 threads: add_u8_newel 78,888 ns/iter = 13291 MB/s vs scalar 2,099,180 ns/iter = 499 MB/s. About 6x, 6.3x and 0.97x single-threaded (derived from page data) |
| **Workload** | Element-wise add and less-than over pairs of 1,048,576-element u8/u16/u32/u64 vectors |
| **Metric** | ns/iter and MB/s (libtest bencher) |
| **Hardware** | Not stated (a machine running 40 rayon threads) |
| **Toolchain** | Nightly Rust with packed_simd 0.3.3; release profile with lto = true, codegen-units = 1, opt-level 3 |
| **Last commit** | 2020-04-26 |
| **Platforms** | Nightly Rust only (packed_simd) |
| **Install** | cargo add newel (needs a nightly toolchain old enough for packed_simd 0.3) |
| **Links** | [repository](https://github.com/graydon/newel) · [documentation](https://docs.rs/newel) · [benchmark](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md) |

## Verdict

The README reports single-thread SIMD speedups such as add_u8 at 346,318 ns against 2,089,541 ns (about 6x) and lt_u8 at 335,296 ns against 2,105,158 ns (about 6.3x), with add_u64 no faster (2,265,895 ns against 2,202,050 ns) (derived from page data). The scalar baseline in benches/perf.rs calls an #[inline(never)] helper for every element, so it cannot be auto-vectorized and pays a call per element; every scalar case lands near 2.1 ms whatever the width. That measures call overhead, not SIMD against the auto-vectorized loop a plain zip would produce. The 40-thread table then compares rayon-parallel newel with the same single-threaded scalar loop. The crate depends on packed_simd 0.3, which no longer builds.

**Why tier C:** First-party libtest bench output with the bench code public; the machine is not described beyond RAYON_NUM_THREADS=40, and no compiler version is given.

## Use it when

- Studying the vectorized-interpreter design from Kersten et al. (PVLDB 2018)

## Skip it when

- You need something that builds on a current toolchain: packed_simd 0.3 does not
- Your loops are plain slice zips that LLVM already auto-vectorizes

## How it is fast

Each operation on two homogeneous slices is compiled once per type into a packed_simd loop, with dynamic dispatch only at the outer column level, and large columns are split across rayon threads.

## What it costs

- Dynamic dispatch per column operation
- Needs scratch buffers supplied through EvalCtx

## Problems with the evidence

- The scalar baseline uses #[inline(never)] helpers per element, which blocks auto-vectorization
- add_u64 shows no single-thread gain, consistent with a memory-bound loop
- The 40-thread numbers compare parallel newel with a single-threaded loop
- The README says 16MB columns; the bench vectors hold 0x100000 elements

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Benchmarks operating on pairs of 16MB columns.
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md)

> SIMD speedup over scalar loops:
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md)

> test add_u64_newel  ... bench:   2,265,895 ns/iter (+/- 300,628) = 3702 MB/s test add_u64_scalar ... bench:   2,202,050 ns/iter (+/- 84,681) = 3809 MB/s test add_u8_newel   ... bench:     346,318 ns/iter (+/- 58,334) = 3027 MB/s test add_u8_scalar  ... bench:   2,089,541 ns/iter (+/- 52,697) = 501 MB/s
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md)

> test lt_u8_newel    ... bench:     335,296 ns/iter (+/- 45,917) = 3127 MB/s test lt_u8_scalar   ... bench:   2,105,158 ns/iter (+/- 57,694) = 498 MB/s
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md)

> $ RAYON_NUM_THREADS=40 cargo bench
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md)

> test add_u8_newel   ... bench:      78,888 ns/iter (+/- 19,092) = 13291 MB/s test add_u8_scalar  ... bench:   2,099,180 ns/iter (+/- 70,613) = 499 MB/s
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/README.md)

> #[inline(never)] fn add_u8(a: &u8, b: &u8, c: &mut u8) {     *c = *a + *b; }
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/benches/perf.rs)

> for ((av, bv), cv) in a.iter().zip(b.iter()).zip(c.iter_mut()) {             add_u8(av, bv, cv)         }
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/benches/perf.rs)

> (0..0x100000u32).map(|x| (x as u8) * scale).collect()
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/benches/perf.rs)

> packed_simd = "0.3.3"
>
> — [github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efa…](https://github.com/graydon/newel/blob/c13158c7b30fc02d4afd661e0104d81ba6efad89/Cargo.toml)

</details>
