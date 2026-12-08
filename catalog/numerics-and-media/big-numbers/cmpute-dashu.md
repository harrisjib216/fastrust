# dashu (dashu-int arbitrary-precision integers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust, permissively licensed big integers (the ibig successor); 1.2x to 1.9x faster than num-bigint 0.5 on million-digit inputs, level with it below that.

| | |
|---|---|
| **Beats** | num-bigint 0.5.1 in bigint-benchmark-rs; num 0.4.3 (num-bigint 0.4.x) in dashu's own report. Both after num-bigint's July 2026 division and base-conversion speedups. |
| **Claimed result** | Xeon w7-3565X, seconds, dashu 0.6.2 / num-bigint 0.5.1: e 100k 0.019 / 0.019; e 1m 0.497 / 0.582; e 10m 10.324 / 18.261; fib 10m 0.609 / 0.741; fib 100m 14.500 / 23.821; fib_hex 100m 2.798 / 5.430; malachite e 10m 1.854. That is 1.0x, 1.17x, 1.77x, 1.22x, 1.64x and 1.94x, with malachite 5.6x faster than dashu on e 10m (derived from page data); Ryzen 5 7535U (dashu's report), dashu vs num 0.4.3: e 100k 0.035 vs 0.036, e 4M 3.71 vs 5.21, fib_hex 100M 3.44 vs 6.11, io_int 5M 2.60 vs 22.2, factor 5k 2.68 vs 4.19 s; the earlier run against num-bigint 0.4.6: e 10m 19.943 vs 482.383 s |
| **Workload** | bigint-benchmark-rs: n digits of e by binary splitting (addition, multiplication, division, exponentiation, base conversion), the n-th Fibonacci number by matrix exponentiation in decimal and in hex; best of 5 runs of at least 10 seconds. dashu's report adds integer parsing and printing (io_int), Pollard-rho factoring and rational arithmetic, best of 3 process runs. |
| **Metric** | time |
| **Hardware** | Intel Xeon w7-3565X (bigint-benchmark-rs); AMD Ryzen 5 7535U, 12 threads (dashu's report) |
| **OS** | Not stated for bigint-benchmark-rs; Pop!_OS 24.04 LTS, Linux 7.1.5 for dashu's report |
| **Toolchain** | bigint-benchmark-rs: cargo release profile with lto = true, rustc version not stated; dashu's report: rustc 1.98.1 (2026-09-01), cargo build --release |
| **Measured** | 2026-10-12 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Pure Rust, full no_std support; MSRV 1.68 |
| **Install** | cargo add dashu (or dashu-int for integers only) |
| **Links** | [repository](https://github.com/cmpute/dashu) · [documentation](https://docs.rs/dashu) · [benchmark](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md) |

## Verdict

dashu 0.6.2 still beats num-bigint, but only on large inputs and by less than 2x: 1.77x for 10 million digits of e and 1.94x for fib_hex 100m in the independent run, a tie at 100k digits. The 24x lead it had in 2024 came from num-bigint 0.4.6's slow division and base conversion, which num-bigint fixed in July 2026. At the largest sizes malachite is 5.6x to 11.6x and rug 4.2x to 5.8x faster than dashu.

**Why tier A:** Independent, runnable benchmark (tczajka/bigint-benchmark-rs) with a committed Cargo.lock, exact crate versions, lto = true and the CPU stated; rustc version not stated. dashu's own report adds a second machine with CPU, OS, rustc 1.98.1 and the run script.

## Use it when

- You need numbers of a million digits or more and want a pure-Rust, MIT/Apache-licensed library that is faster than num-bigint
- You want integers, floats, decimals, rationals and complex numbers from one no_std family with an old MSRV (1.68)

## Skip it when

- Your numbers are below roughly 100k digits: dashu and num-bigint tie there
- Raw speed on very large numbers is what matters and LGPL is acceptable: malachite (pure Rust) and rug (GMP) were 4x to 12x faster than dashu at the largest e and Fibonacci sizes in both benchmarks (dashu did beat malachite at factoring)
- You depend on the num-traits/num-integer ecosystem built around num-bigint's types

## How it is fast

dashu-int switches from schoolbook to Karatsuba, Toom-3 and Toom-4 multiplication and, for the largest operands, number-theoretic-transform (NTT) multiplication, added in dashu-int 0.4.3 in 2026; num-bigint stops at Toom-3, so the gap grows with operand size.

## What it costs

- Several times slower than malachite and GMP on very large inputs
- Pre-1.0: the API changed between 0.4 and 0.6

## Problems with the evidence

- The gap shrank in 2026: num-bigint 0.4.7 and 0.5 (July 2026) added Burnikel-Ziegler division and divide-and-conquer base conversion. The 2024 run of the same benchmark, against num-bigint 0.4.6, showed dashu 24x faster on e 10m; that comparison is obsolete
- The README's library table still lists dashu 0.4.2 and num-bigint 0.4.6, but the Cargo.toml and Cargo.lock at the pinned commit use dashu 0.6.2 and num-bigint 0.5.1, and the results changed in the same commit as that version bump
- dashu's own report is first-party, builds dashu from the working tree rather than a release, and uses num 0.4.3 with no lockfile, so the num-bigint 0.4.x version is not recorded
- Few tasks, all dominated by multiplication, division and base conversion of very large numbers; nothing measures small-number arithmetic, where most programs spend their time

## Evidence

<details>
<summary>26 quotes from the sources, checked 2026-12-05</summary>

> All benchmarks are run on Intel(R) Xeon(R) w7-3565X.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Each benchmark is run 5 times, with the calculation repeated for at least 10 seconds each time. The fastest attempt is used as the result.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | Library | e 100k | e 1m | e 10m | fib 10m | fib 100m | fib_hex 100m |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [dashu](https://crates.io/crates/dashu) | 0.019 | 0.497 | 10.324 | 0.609 | 14.500 | 2.798 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.019 | 0.582 | 18.261 | 0.741 | 23.821 | 5.430 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [malachite](https://crates.io/crates/malachite) | 0.008 | 0.130 | 1.854 | 0.154 | 2.071 | 0.242 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Times in seconds.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [dashu](https://crates.io/crates/dashu) | 0.4.2 | MIT or Apache 2.0 | Fork of [ibig](https://crates.io/crates/ibig). Pure Rust, no_std |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> num-bigint = "=0.5.1"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> dashu = "=0.6.2"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> [profile.release] lto = true
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> | [dashu](https://crates.io/crates/dashu) | 0.019 | 0.756 | 19.943 | 0.773 | 26.224 | 6.718 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc…](https://github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc6387cc4a3adb358af/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.058 | 5.037 | 482.383 | 7.007 | 671.809 | 6.312 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc…](https://github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc6387cc4a3adb358af/README.md)

> # Release 0.4.7 (2026-07-02)
>
> — [github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0…](https://github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0f6439c26c/RELEASES.md)

> [Use divide and conquer in `to_radix_digits`,][316] also implementing the Burnikel-Ziegler algorithm to speed up large divisions in general.
>
> — [github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0…](https://github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0f6439c26c/RELEASES.md)

> | OS | Pop!_OS 24.04 LTS · Linux 7.1.5-76070105-generic x86_64 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | CPU | AMD Ryzen 5 7535U with Radeon Graphics (12 threads) |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | Rust | rustc 1.98.1 (48a229cea 2026-09-01) |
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

> | 5k | 2.68 | **1.74** | 1.74 | 3.80 | 3.56 | 4.19 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> num = "0.4.3"
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/Cargo.toml)

> Focus on ergonomics & readability, and then efficiency.
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/README.md)

</details>
