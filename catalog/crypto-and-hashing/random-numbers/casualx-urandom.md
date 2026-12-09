# urandom (rand alternative)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Random numbers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Single-crate rand alternative; against rand 0.10.2 it is tied on raw u64 and bytes and 1.06x to 1.31x faster on xoshiro u32/f64 and uniform integer sampling.

| | |
|---|---|
| **Beats** | rand 0.10.2: SmallRng (xoshiro256++), StdRng (ChaCha12), Uniform and random_range |
| **Claimed result** | Per bench iteration: Xoshiro f64 787.69 ns vs 1,032.61 ns (rand SmallRng); u32 787.75 vs 835.56 ns; uniform_range 941.54 vs 1,079.31 ns; uniform_sample 950.26 vs 1,097.90 ns. ChaCha u32 1,031.20 vs 984.90 ns (rand StdRng faster). About 1.31x, 1.06x, 1.15x, 1.16x and 0.96x (derived from page data) |
| **Workload** | Generating 1,000 u32/u64/f64 values, filling 1 KiB buffers, and sampling 1,000 integers in 500..20000, single core |
| **Metric** | ns per iteration (libtest #[bench]) |
| **Toolchain** | rustc 1.98.0-nightly (2026-06-01, LLVM 22.1.6); ChaCha runs with -C target-cpu=native |
| **Measured** | 2026-06 |
| **Last commit** | 2026-09-13 |
| **Platforms** | Any Rust target; tuned for 64-bit CPUs with fast full-width multiply |
| **Install** | cargo add urandom@1.0.0-alpha.3 |
| **Links** | [repository](https://github.com/CasualX/urandom) · [documentation](https://docs.rs/urandom) · [benchmark](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md) |

## Verdict

The author's pinned-core runs against rand 0.10.2 show small wins. Xoshiro f64 takes 787.69 ns against 1,032.61 ns per 1,000 values, uniform range sampling 941.54 ns against 1,079.31 ns, and reusable uniform sampling 950.26 ns against 1,097.90 ns. u64 and bulk byte filling are tied, and with ChaCha12 rand is ahead on u32 and byte filling. The doc explains where the wins come from: the u32 and f64 paths use xoshiro256+ instead of rand's full xoshiro256++ output, and rand's one-off range path uses Canon's method. The summary text in docs/rand.md (f64 about 14% higher, uniform sampling tied) does not match the published table.

**Why tier C:** Bench code in the repository and the rustc/LLVM version stated, but no hardware; first-party.

## Use it when

- You want explicit RNG state and a compact API, and modest gains on float and bounded-integer generation

## Skip it when

- You depend on the rand ecosystem (rand_distr and crates taking rand::Rng)
- ChaCha-based bulk byte generation, where rand was about 4% faster in the same run

## How it is fast

Uses xoshiro256+ (cheaper, lower-quality low bits) for u32 and f64 output instead of a full xoshiro256++ u64, and one unbiased multiply-and-reject integer sampler that computes its rejection threshold lazily so the modulo is rarely evaluated.

## What it costs

- Not API-compatible with rand
- 32-bit targets pay a cost because the generators are tuned for 64-bit multiply

## Problems with the evidence

- Wins are small and from one unnamed machine
- u32/f64 wins partly come from using xoshiro256+ rather than the same xoshiro256++ output
- The prose summary in docs/rand.md quotes different percentages from the table in docs/benchmarks-rand.md
- The 1.0 line is still an alpha on crates.io

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> 0.10.2. The results below were collected on my machine using rustc 1.98.0-nightly (2026-06-01, LLVM 22.1.6). The benchmark process was pinned to one core.
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md)

> test f64_rand           ... bench:       1,032.61 ns/iter (+/- 4.73) = 7751 MB/s test f64_urandom        ... bench:         787.69 ns/iter (+/- 64.72) = 10165 MB/s
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md)

> test u32_rand           ... bench:         835.56 ns/iter (+/- 4.78) = 4790 MB/s test u32_urandom        ... bench:         787.75 ns/iter (+/- 9.33) = 5082 MB/s
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md)

> test u32_rand           ... bench:         984.90 ns/iter (+/- 7.48) = 4065 MB/s test u32_urandom        ... bench:       1,031.20 ns/iter (+/- 8.86) = 3879 MB/s
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md)

> test uniform_range_rand     ... bench:       1,079.31 ns/iter (+/- 8.46) test uniform_range_urandom  ... bench:         941.54 ns/iter (+/- 48.85) test uniform_sample_rand    ... bench:       1,097.90 ns/iter (+/- 35.66) test uniform_sample_urandom ... bench:         950.26 ns/iter (+/- 41.07)
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md)

> Urandom's `u32` and `f64` paths use xoshiro256+ because those values do not need all 64 output bits.
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/benchmarks-rand.md)

> Xoshiro `f64` throughput was about 14% higher and `u32` throughput about 9% higher.
>
> — [github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc…](https://github.com/CasualX/urandom/blob/2394d00433ecae8cbc51b6a650697a418cc33339/docs/rand.md)

</details>
