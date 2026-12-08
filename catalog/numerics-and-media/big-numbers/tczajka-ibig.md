# ibig (pure-Rust big integers, 0.3.6)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Pure-Rust big integers whose large lead over num-bigint 0.4 is gone: num-bigint 0.5 now matches or beats ibig 0.3.6 on its author's own benchmark.

| | |
|---|---|
| **Beats** | num-bigint 0.5.1 in bigint-benchmark-rs (num-bigint 0.4.6 in the 2024 run); num 0.4.3 in dashu's report |
| **Claimed result** | Xeon w7-3565X, seconds, ibig 0.3.6 / num-bigint 0.5.1: e 100k 0.019 / 0.019; e 1m 0.602 / 0.582; e 10m 19.094 / 18.261; fib 10m 0.759 / 0.741; fib 100m 25.171 / 23.821; fib_hex 100m 5.193 / 5.430. num-bigint is 1.02x to 1.06x faster on four tasks and ibig 1.05x faster on fib_hex (derived from page data); the previous run, against num-bigint 0.4.6: e 10m 20.673 vs 482.383 s; Ryzen 5 7535U (dashu's report), ibig vs num 0.4.3 vs dashu: e 4M 5.38 vs 5.21 vs 3.71, io_int 5M 4.07 vs 22.2 vs 2.60, factor 5k 3.56 vs 4.19 vs 2.68 s |
| **Workload** | bigint-benchmark-rs: n digits of e by binary splitting (addition, multiplication, division, exponentiation, base conversion), the n-th Fibonacci number by matrix exponentiation in decimal and in hex; best of 5 runs of at least 10 seconds. dashu's report adds integer parsing and printing (io_int) and Pollard-rho factoring. |
| **Metric** | time |
| **Hardware** | Intel Xeon w7-3565X (bigint-benchmark-rs); AMD Ryzen 5 7535U, 12 threads (dashu's report) |
| **OS** | Not stated for bigint-benchmark-rs; Pop!_OS 24.04 LTS, Linux 7.1.5 for dashu's report |
| **Toolchain** | bigint-benchmark-rs: cargo release profile with lto = true, rustc version not stated; dashu's report: rustc 1.98.1 (2026-09-01) |
| **Measured** | 2026-10-13 |
| **Last commit** | 2026-07-23 |
| **Platforms** | Pure Rust, no_std; 0.3.6 has MSRV 1.49 |
| **Install** | cargo add ibig |
| **Links** | [repository](https://github.com/tczajka/ibig) · [documentation](https://docs.rs/ibig) · [benchmark](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md) |

## Verdict

ibig's README points to its author's benchmark for its 'good performance'. In the 2024 run of that benchmark ibig 0.3.6 was 23x faster than num-bigint 0.4.6 on 10 million digits of e, but num-bigint 0.5.1 (July 2026) is now faster than ibig on four of six tasks, ties on one and trails by 4% on the last. ibig keeps clear leads only on decimal parsing and factoring in dashu's report, where dashu, its maintained fork, is faster still. ibig has had no release since 2022, and its main branch is a ground-up rewrite.

**Why tier A:** Runnable benchmark with a committed Cargo.lock, exact versions, lto = true and the CPU stated, though it is maintained by ibig's own author; rustc version not stated. Cross-checked against dashu's report, which states CPU, OS and rustc 1.98.1.

## Skip it when

- You want a faster pure-Rust, permissively licensed alternative to num-bigint: dashu, ibig's maintained fork, is faster or level on every task in both benchmarks except 200-bit factoring, where ibig is 5% faster
- You need the fastest big integers: malachite (pure Rust, LGPL) and rug (GMP) are 8x to 21x faster than ibig at the largest sizes
- You want a maintained crate: 0.3.6 dates from 2022 and the repository's main branch is an incompatible rewrite

## How it is fast

ibig 0.3.6 multiplies with schoolbook, Karatsuba and Toom-3 (the same ceiling as num-bigint) and divides with a divide-and-conquer algorithm. Its 2024 lead came from num-bigint 0.4.6's slow division and base conversion; num-bigint 0.4.7 and 0.5 added Burnikel-Ziegler division and divide-and-conquer radix conversion, and the two now run neck and neck.

## What it costs

- No releases since September 2022
- Smaller ecosystem than num-bigint, which num-traits, num-integer and many crates build on

## Problems with the evidence

- The benchmark is maintained by ibig's author; it is still a fair comparison because every library is pinned and the code is public
- The README's library table still lists num-bigint 0.4.6, but the Cargo.toml and Cargo.lock at the pinned commit use num-bigint 0.5.1, and the results changed in the same commit as that version bump
- In dashu's report ibig is still 5.5x faster than num at parsing and printing 5-million-digit numbers and 1.2x to 1.4x faster at factoring, but that num is num 0.4.3 with no lockfile, so the num-bigint version is not recorded
- The ibig 0.4 rewrite on main has not been released or benchmarked

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> All benchmarks are run on Intel(R) Xeon(R) w7-3565X.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Each benchmark is run 5 times, with the calculation repeated for at least 10 seconds each time. The fastest attempt is used as the result.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | Library                                           | e 100k |  e 1m |   e 10m | fib 10m | fib 100m | fib_hex 100m |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [ibig](https://crates.io/crates/ibig)             |  0.019 | 0.602 |  19.094 |   0.759 |   25.171 |        5.193 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.019 | 0.582 |  18.261 |   0.741 |   23.821 |        5.430 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [malachite](https://crates.io/crates/malachite)   |  0.008 | 0.130 |   1.854 |   0.154 |    2.071 |        0.242 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [rug](https://crates.io/crates/rug)               |  0.008 | 0.146 |   2.440 |   0.165 |    2.782 |        0.483 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> Times in seconds.
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [ibig](https://crates.io/crates/ibig)             | 0.3.6   | MIT or Apache 2.0 | Pure Rust, no_std                                                                        |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.4.6   | MIT or Apache 2.0 | Pure Rust, no_std                                                                        |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/README.md)

> authors = ["Tomek Czajka <tczajka@gmail.com>"]
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> ibig = "=0.3.6"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> num-bigint = "=0.5.1"
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> [profile.release] lto = true
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa…](https://github.com/tczajka/bigint-benchmark-rs/blob/0ee2089102b5a4f45b186fa86b466c2ce677f191/Cargo.toml)

> | [ibig](https://crates.io/crates/ibig)             |  0.020 | 0.649 |  20.673 |   0.793 |   26.705 |        6.725 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc…](https://github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc6387cc4a3adb358af/README.md)

> | [num-bigint](https://crates.io/crates/num-bigint) | 0.058 | 5.037 | 482.383 | 7.007 | 671.809 | 6.312 |
>
> — [github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc…](https://github.com/tczajka/bigint-benchmark-rs/blob/84216ce297fd4f6016eaccc6387cc4a3adb358af/README.md)

> [Use divide and conquer in `to_radix_digits`,][316] also implementing the Burnikel-Ziegler algorithm to speed up large divisions in general.
>
> — [github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0…](https://github.com/rust-num/num-bigint/blob/41f0b035d12971c5c7f7501917e31f0f6439c26c/RELEASES.md)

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

> | 5M | 2.60 | 0.593 | 0.582 | **0.444** | 4.07 | 22.2 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 200 | 0.044 | **0.033** | 0.035 | 0.070 | 0.042 | 0.058 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 1k | 0.198 | **0.144** | 0.148 | 0.252 | 0.244 | 0.295 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> | 5k | 2.68 | **1.74** | 1.74 | 3.80 | 3.56 | 4.19 |
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/REPORT.md)

> num = "0.4.3"
>
> — [github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a35024…](https://github.com/cmpute/dashu/blob/dcdebfd9b4ba44adfb88c49179c24899a3502485/benchmark/Cargo.toml)

> A big integer library with good performance.
>
> — [github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec0683…](https://github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec068333/README.md)

> [Benchmarks](https://github.com/tczajka/bigint-benchmark-rs) contains a quick benchmark of Rust big integer libraries.
>
> — [github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec0683…](https://github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec068333/README.md)

> The repository is currently a **ground-up rewrite**.
>
> — [github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec0683…](https://github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec068333/CLAUDE.md)

> version = "0.4.0"
>
> — [github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec0683…](https://github.com/tczajka/ibig/blob/238fc95ba2d1886b03ed2ae442b82923ec068333/ibig/Cargo.toml)

</details>
