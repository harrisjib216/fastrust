# rug (GMP big integers through Rust bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust bindings to C and assembly (GMP, MPFR, MPC)` · `LGPL-3.0+` · 🟢 active

> Safe Rust API over GMP; 2.4x to 11x faster than num-bigint 0.5 in an independent benchmark, and the fastest library at factoring-sized numbers.

| | |
|---|---|
| **Beats** | num-bigint 0.5.1 (BigUint/BigInt), after its July 2026 Burnikel-Ziegler division and divide-and-conquer base conversion; num 0.4.3 in dashu's report |
| **Claimed result** | Xeon w7-3565X, seconds, rug 1.30.0 / num-bigint 0.5.1 / malachite 0.14.0: e 100k 0.008 / 0.019 / 0.008; e 1m 0.146 / 0.582 / 0.130; e 10m 2.440 / 18.261 / 1.854; fib 10m 0.165 / 0.741 / 0.154; fib 100m 2.782 / 23.821 / 2.071; fib_hex 100m 0.483 / 5.430 / 0.242. Against num-bigint that is 2.4x, 4.0x, 7.5x, 4.5x, 8.6x and 11.2x, while malachite is 1.3x to 2.0x faster than rug on the largest inputs (derived from page data); Ryzen 5 7535U (dashu's report), rug vs num 0.4.3: e 100k 0.011 vs 0.036, e 4M 0.846 vs 5.21, fib_hex 100M 0.525 vs 6.11, io_int 5M 0.593 vs 22.2, factor 200-bit 0.033 vs 0.058, factor 5k-bit 1.74 vs 4.19 s |
| **Workload** | bigint-benchmark-rs: n digits of e by binary splitting (addition, multiplication, division, exponentiation, base conversion), the n-th Fibonacci number by matrix exponentiation in decimal (with base conversion) and in hex (without); best of 5 runs of at least 10 seconds. dashu's report adds integer parsing and printing (io_int) and Pollard-rho factoring of semiprimes, whose operands are hundreds to thousands of bits. |
| **Metric** | time |
| **Hardware** | Intel Xeon w7-3565X (bigint-benchmark-rs); AMD Ryzen 5 7535U, 12 threads (dashu's report) |
| **OS** | Not stated for bigint-benchmark-rs; Pop!_OS 24.04 LTS, Linux 7.1.5 for dashu's report |
| **Toolchain** | bigint-benchmark-rs: cargo release profile with lto = true, gmp-mpfr-sys 1.7.1, rustc version not stated; dashu's report: rustc 1.98.1 (2026-09-01), GMP 6.3.0 |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-09-17 |
| **Platforms** | GNU/Linux, macOS and Windows with the Rust GNU toolchain and MSYS2; builds GMP from source through gmp-mpfr-sys; needs std |
| **Install** | cargo add rug (default features also pull in MPFR and MPC; use default-features = false, features = ["integer"] for GMP only) |
| **Links** | [repository](https://gitlab.com/tspiteri/rug) · [documentation](https://docs.rs/rug) · [benchmark](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md) |

## Verdict

In the independent bigint-benchmark-rs run of October 2026, rug 1.30.0 is 2.4x to 11.2x faster than num-bigint 0.5.1 in every column, and dashu's October 2026 report agrees on a second machine, from 1.8x on 200-bit factoring to 37x on parsing and printing 5-million-digit numbers. It is the fastest library at factoring, i.e. at a few hundred to a few thousand bits; on the largest e and Fibonacci inputs the pure-Rust malachite 0.14 is 1.3x to 2x faster.

**Why tier A:** Independent, runnable benchmark (tczajka/bigint-benchmark-rs) with a committed Cargo.lock, exact crate versions, lto = true and the CPU stated; rustc version not stated. Corroborated by dashu's report (a competing library's benchmark) with CPU, OS, rustc 1.98.1 and GMP 6.3.0 stated.

## Use it when

- You work with numbers from a few hundred bits up (modular arithmetic, factoring, cryptographic or number-theory experiments) and want the fastest option measured there
- You also need arbitrary-precision floats or complex numbers (MPFR and MPC) from the same crate
- Your build already has a C toolchain and you can accept LGPL terms

## Skip it when

- You need pure Rust, no_std or a build without a C toolchain (including MSVC on Windows): malachite is faster on the largest inputs and needs no C
- You cannot ship LGPL-3.0 code in your binary, or relink obligations for a statically linked GMP are a problem
- Your numbers fit in u128 or a few machine words, where none of these benchmarks measured anything

## How it is fast

rug calls GMP, which has hand-written assembly inner loops for each CPU family and switches from schoolbook to Karatsuba, several Toom-Cook variants and finally Schönhage-Strassen FFT multiplication, with subquadratic division, GCD and base conversion on top. num-bigint stops at Toom-3 and has no assembly, so the gap is smallest on small numbers and grows with operand size.

## What it costs

- LGPL-3.0+ for rug, and GMP itself is LGPL-3.0 or GPL-2.0
- The first build compiles GMP, MPFR and MPC from C source, which takes some time (the result is cached in the user's cache directory); Windows needs the GNU toolchain and MSYS2
- FFI and unsafe code underneath, and no no_std support

## Problems with the evidence

- bigint-benchmark-rs is run by the author of ibig, a competing library, and dashu's report by dashu's author; neither is rug's author, but neither is a neutral third party either
- num-bigint's July 2026 releases (0.4.7, 0.5) added Burnikel-Ziegler division and divide-and-conquer base conversion; older comparisons such as the 2024 run of the same benchmark (num-bigint 0.4.6: 482.383 s for e 10m) overstate today's gap
- The README's library table still lists num-bigint 0.4.6, but the pinned Cargo.toml and Cargo.lock use num-bigint 0.5.1
- dashu's report uses num 0.4.3 with no lockfile, so its num-bigint 0.4.x version is not recorded; the 37x io_int gap is far larger than any gap in bigint-benchmark-rs
- Tasks are dominated by multiplication, division and base conversion of large numbers; nothing measures single-word arithmetic

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> All benchmarks are run on Intel(R) Xeon(R) w7-3565X.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Each benchmark is run 5 times, with the calculation repeated for at least 10 seconds each time. The fastest attempt is used as the result.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | Library                                           | e 100k |  e 1m |   e 10m | fib 10m | fib 100m | fib_hex 100m |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [rug](https://crates.io/crates/rug)               |  0.008 | 0.146 |   2.440 |   0.165 |    2.782 |        0.483 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.019 | 0.582 |  18.261 |   0.741 |   23.821 |        5.430 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [malachite](https://crates.io/crates/malachite)   |  0.008 | 0.130 |   1.854 |   0.154 |    2.071 |        0.242 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Times in seconds.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [rug](https://crates.io/crates/rug)               | 1.30.0  | LGPL 3.0          | Links to [GMP](https://gmplib.org/)                                                      |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.4.6   | MIT or Apache 2.0 | Pure Rust, no_std                                                                        |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> rug = "=1.30.0"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> num-bigint = "=0.5.1"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> [profile.release] lto = true
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> name = "gmp-mpfr-sys" version = "1.7.1"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.lock)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.058 | 5.037 | 482.383 | 7.007 | 671.809 | 6.312 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc…](https://github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc6387cc4a3adb358af/README.md)

> | CPU | AMD Ryzen 5 7535U with Radeon Graphics (12 threads) |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | Rust | rustc 1.98.1 (48a229cea 2026-09-01) |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | GMP | 6.3.0 (rug / rust-gmp backends) |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | n | dashu | rug | rust-gmp | malachite | ibig | num |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 100k | 0.035 | **0.011** | 0.011 | 0.018 | 0.036 | 0.036 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 4M | 3.71 | 0.846 | 0.868 | **0.601** | 5.38 | 5.21 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 100M | 3.44 | 0.525 | 0.510 | **0.288** | 5.83 | 6.11 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 5M | 2.60 | 0.593 | 0.582 | **0.444** | 4.07 | 22.2 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 200 | 0.044 | **0.033** | 0.035 | 0.070 | 0.042 | 0.058 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 5k | 2.68 | **1.74** | 1.74 | 3.80 | 3.56 | 4.19 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> num = "0.4.3"
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/Cargo.toml)

> [Use divide and conquer in `to_radix_digits`,][316] also implementing the Burnikel-Ziegler algorithm to speed up large divisions in general.
>
> — [github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0…](https://github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0f6439c26c/RELEASES.md)

> Building the C libraries can take some time.
>
> — [docs.rs/gmp-mpfr-sys/1.7.1/gmp_mpfr_sys/index.html](https://docs.rs/gmp-mpfr-sys/1.7.1/gmp_mpfr_sys/index.html)

> You can build on Windows with the Rust GNU toolchain and an up-to-date MSYS2 installation.
>
> — [docs.rs/gmp-mpfr-sys/1.7.1/gmp_mpfr_sys/index.html](https://docs.rs/gmp-mpfr-sys/1.7.1/gmp_mpfr_sys/index.html)

</details>
