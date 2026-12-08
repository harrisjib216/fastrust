# malachite (arbitrary-precision integers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `LGPL-3.0-only` · 🟢 active

> Pure-Rust port of GMP and FLINT algorithms; 2.4x to 22x faster than num-bigint 0.5 in an independent benchmark, and ahead of GMP via rug on large inputs.

| | |
|---|---|
| **Beats** | num-bigint 0.5.1 (BigUint/BigInt), after its July 2026 Burnikel-Ziegler division and divide-and-conquer base conversion; also num 0.4.3 in dashu's report. rug 1.30.0 (GMP) shown for reference. |
| **Claimed result** | Xeon w7-3565X, seconds, malachite 0.14.0 / rug 1.30.0 / num-bigint 0.5.1: e 100k 0.008 / 0.008 / 0.019; e 1m 0.130 / 0.146 / 0.582; e 10m 1.854 / 2.440 / 18.261; fib 100m 2.071 / 2.782 / 23.821; fib_hex 100m 0.242 / 0.483 / 5.430. Against num-bigint that is 2.4x, 4.5x, 9.8x, 11.5x and 22.4x, and 1.3x to 2.0x against rug on the largest inputs (derived from page data); Ryzen 5 7535U (dashu's report), malachite vs num 0.4.3: e 4M 0.601 vs 5.21 s, but factor 200-bit 0.070 vs 0.058 s (malachite slower) |
| **Workload** | bigint-benchmark-rs: n digits of e by binary splitting (addition, multiplication, division, exponentiation, base conversion), the n-th Fibonacci number by matrix exponentiation in decimal (with base conversion) and in hex (without); best of 5 runs of at least 10 seconds. dashu's report adds integer parsing and printing, Pollard-rho factoring of semiprimes and rational arithmetic. |
| **Metric** | time |
| **Hardware** | Intel Xeon w7-3565X (bigint-benchmark-rs); AMD Ryzen 5 7535U, 12 threads (dashu's report) |
| **OS** | Not stated for bigint-benchmark-rs; Pop!_OS 24.04 LTS, Linux 7.1.5 for dashu's report |
| **Toolchain** | bigint-benchmark-rs: cargo release profile with lto = true, rustc version not stated; dashu's report: rustc 1.98.1 (2026-09-01), cargo build --release |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Pure Rust, no_std; on x86 and x86_64 the FFT multiplication picks AVX2 and FMA kernels at run time (with std) since 0.14 |
| **Install** | cargo add malachite |
| **Links** | [repository](https://github.com/mhogrefe/malachite) · [documentation](https://docs.rs/malachite) · [benchmark](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md) |

## Verdict

In the independent bigint-benchmark-rs run of October 2026, malachite 0.14.0 is the fastest library in every column (tied with rug at 100k digits of e): 9.8x faster than num-bigint 0.5.1 for 10 million digits of e, 11.5x for fib 100m and 22.4x for fib_hex 100m, and ahead of GMP through rug as well. dashu's own October 2026 report agrees on large inputs; the exception is modular arithmetic on 200-bit numbers, where malachite was slower than num.

**Why tier A:** Independent, runnable benchmark (tczajka/bigint-benchmark-rs) with a committed Cargo.lock, exact crate versions, lto = true and the CPU stated; rustc version not stated. Corroborated by dashu's report (a competing library's benchmark) with CPU, OS and rustc 1.98.1 stated. malachite's own performance page is chart-only.

## Use it when

- You work with numbers of thousands to millions of digits (constants, exact combinatorics, big products, base conversion)
- You want GMP-class speed in pure Rust, without linking C, including no_std targets
- You also need rationals or arbitrary-precision floats from the same library

## Skip it when

- Your numbers stay below about 1000 bits: malachite's own page says the three libraries it compares are about equally fast there
- Your hot path is modular arithmetic and GCDs on numbers of a few hundred bits: in dashu's report malachite was slower than num, dashu and rug at factoring 200-bit semiprimes
- You cannot accept LGPL-3.0-only terms for a statically linked dependency

## How it is fast

malachite ports GMP's and FLINT's algorithms: 13 Toom-Cook multiplication variants, then a port of FLINT's small-prime FFT for the largest inputs (essentially O(n log n)), Lehmer GCD, Barrett-style division and divide-and-conquer base conversion. num-bigint stops at Toom-3 multiplication (about O(n^1.465)), which is why the gap grows with the size of the numbers.

## What it costs

- LGPL-3.0-only, unlike num-bigint's MIT OR Apache-2.0
- Since 0.14 malachite-nz contains unsafe code in the AVX2 FFT module (previously forbid(unsafe_code))
- Fast-moving API with frequent breaking releases (0.10 to 0.15 between July and November 2026), and malachite 0.15.0 requires rustc 1.100

## Problems with the evidence

- num-bigint's July 2026 releases (0.4.7, 0.5) added Burnikel-Ziegler division and divide-and-conquer base conversion; against the 0.4.6 of 2024 the same benchmark showed num-bigint taking 482.383 s for e 10m, so older comparisons overstate today's gap
- malachite 0.13.0 measured a day earlier in the same benchmark was slower than num-bigint (24.788 s for e 10m), most likely because its FFT made a library call for every fused multiply-add on default x86_64 builds; 0.14.0 fixed that with runtime AVX2/FMA dispatch. Builds without std or on other architectures do not get the dispatch
- The README's library table still lists num-bigint 0.4.6 and dashu 0.4.2, but the Cargo.toml and Cargo.lock at the pinned commit use num-bigint 0.5.1 and dashu 0.6.2, and the results changed in the same commit as that version bump
- One machine, three tasks, all at large sizes; the current malachite 0.15.0 has not been measured
- dashu's report comes from the author of a competing library; its num column is num 0.4.3 with no lockfile, so the num-bigint 0.4.x version is not recorded

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> All benchmarks are run on Intel(R) Xeon(R) w7-3565X.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Each benchmark is run 5 times, with the calculation repeated for at least 10 seconds each time. The fastest attempt is used as the result.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | Library | e 100k | e 1m | e 10m | fib 10m | fib 100m | fib_hex 100m |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [malachite](https://crates.io/crates/malachite) | 0.008 | 0.130 | 1.854 | 0.154 | 2.071 | 0.242 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [rug](https://crates.io/crates/rug) | 0.008 | 0.146 | 2.440 | 0.165 | 2.782 | 0.483 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.019 | 0.582 | 18.261 | 0.741 | 23.821 | 5.430 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Times in seconds.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.4.6 | MIT or Apache 2.0 | Pure Rust, no_std |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> num-bigint = "=0.5.1"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> malachite = "=0.14.0"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> [profile.release] lto = true
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> | [malachite](https://crates.io/crates/malachite) | 0.063 | 1.548 | 24.788 | 1.733 | 27.140 | 4.250 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/82e6e1baededdbd4bd2016a…](https://github.com/tczajka/bigint-benchmark-rs/blob/82e6e1baededdbd4bd2016a11fac19ab5d9b34d2/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.058 | 5.037 | 482.383 | 7.007 | 671.809 | 6.312 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc…](https://github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc6387cc4a3adb358af/README.md)

> [Use divide and conquer in `to_radix_digits`,][316] also implementing the Burnikel-Ziegler algorithm to speed up large divisions in general.
>
> — [github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0…](https://github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0f6439c26c/RELEASES.md)

> a default `cargo build` for x86_64 enables neither, so every one of them had been a library call, which made the FFT several times slower than on aarch64.
>
> — [github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72…](https://github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72234b5bd4/CHANGELOG.md)

> `malachite-nz` now contains `unsafe` code, in one module: the AVX2 instantiation of the FFT multiplication
>
> — [github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72…](https://github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72234b5bd4/CHANGELOG.md)

> For numbers of up to 1000 bits, all three libraries are about equally fast:
>
> — [github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72…](https://github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72234b5bd4/docs/performance.md)

> Malachite also uses a basecase quadratic algorithm, then 13 variants of Toom-Cook multiplication, and finally an [FFT over small primes](https://flintlib.org/doc/fft_small.html) for the largest inputs
>
> — [github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72…](https://github.com/mhogrefe/malachite/blob/a6bb4b1002e6d66e1499137b6ef13f72234b5bd4/docs/performance.md)

> | CPU | AMD Ryzen 5 7535U with Radeon Graphics (12 threads) |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | Rust | rustc 1.98.1 (48a229cea 2026-09-01) |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | n | dashu | rug | rust-gmp | malachite | ibig | num |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 4M | 3.71 | 0.846 | 0.868 | **0.601** | 5.38 | 5.21 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 200 | 0.044 | **0.033** | 0.035 | 0.070 | 0.042 | 0.058 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> num = "0.4.3"
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/Cargo.toml)

</details>
