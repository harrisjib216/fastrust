# bitvec_simd (SIMD bit vector)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bitsets and bit vectors](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Bit vector stored as 256-bit SIMD lanes; 4.1x faster than bit-vec on one AND benchmark from 2022, and 1280x faster than a slow bitvec 1.0.0 path.

| | |
|---|---|
| **Beats** | bit-vec 0.6.3 (u32 blocks) and bitvec 1.0.0, on a bitwise AND |
| **Claimed result** | AND of an all-ones bit vector with an all-zeros one of the same length into a new vector, AMD Ryzen 7 3700X: bitvec_simd 468.04 ns, bit-vec 0.6 1.9129 us, bitvec 1.0 599.30 us. Including creating both inputs: 1.6455 us, 2.4696 us and 220.81 us. That is 4.1x and 1280x faster without creation, 1.5x and 134x with it (derived from page data). |
| **Workload** | One criterion benchmark per crate: AND of a 100,000-bit vector of ones with a 100,000-bit vector of zeros, returning a new vector (bit-vec clones the left operand, bitvec clones both); a second variant also builds both inputs inside the timed loop. |
| **Metric** | time per operation (criterion) |
| **Hardware** | AMD Ryzen 7 3700X |
| **Toolchain** | cargo bench with criterion 0.3; rustc and flags not stated; bit-vec 0.6.3, bitvec 1.0.0 |
| **Measured** | 2022-03-22 |
| **Last commit** | 2022-03-22 |
| **Platforms** | All Rust targets; SIMD through the wide crate, chosen at compile time; no_std without the std feature; MSRV 1.56 |
| **Install** | cargo add bitvec_simd |
| **Links** | [repository](https://github.com/gccfeli/bitvec_simd) · [documentation](https://docs.rs/bitvec_simd) · [benchmark](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md) |

## Verdict

The README's one benchmark does show bitvec_simd ANDing two 100,000-bit vectors in 468 ns against 1.91 µs for bit-vec 0.6 (4.1x) and 599 µs for bitvec 1.0 (1280x), but that is a single operation on all-ones and all-zeros inputs measured in March 2022. The 1280x is bitvec 1.0.0 spending about 6 ns per bit, a slow path in that release (bitvec 1.0.1 restored #[inline] across the crate after reported regressions), not a measure of SIMD. Including construction the lead over bit-vec shrinks to 1.5x, the crate has not changed since 2022, and fixedbitset, the most-used bitset, added explicit SIMD set operations in its 0.5 series.

**Why tier B:** The README benchmark is first-party with the CPU stated but no rustc version, OS or flags; bitsvec's author independently re-ran the same criterion AND benchmark on another CPU and reproduced the 4.1x lead over bit-vec, though the gap to bitvec 1.0 came out at 87x rather than 1280x.

## Use it when

- Your hot path is whole-vector AND, OR or XOR on long bit vectors and you need a growable vector rather than a fixed-size set
- Vectors are usually under about 1,024 bits and you want them inline without allocation

## Skip it when

- You want a maintained crate: there have been no commits since March 2022
- You use fixedbitset, which has had explicit SIMD set operations since 0.5.2, or bitvec 1.0.1 or later; neither was measured against bitvec_simd
- Your workload is mostly single-bit get, set or iteration, which the benchmark did not measure

## How it is fast

The default BitVec stores bits in u64x4 lanes from the wide crate inside a SmallVec with room for four lanes inline, so whole-vector AND, OR, XOR and NOT process 256 bits per step and vectors up to 1,024 bits need no heap allocation. bit-vec 0.6.3 walked u32 blocks one at a time while also accumulating which bits changed, and bitvec 1.0.0's operator path in this benchmark worked at about 6 ns per bit (derived from page data). wide selects instructions at compile time, so a default x86_64 build uses SSE2 unless target-cpu enables AVX2.

## What it costs

- Unmaintained since 2022
- Exposes unsafe raw-pointer constructors (from_raw_copy, set_raw); the safe API does not need them
- Storage is rounded up to whole 256-bit lanes, so small vectors take at least 32 bytes and the inline buffer makes the struct itself large

## Problems with the evidence

- One microbenchmark: a single AND with fixed all-ones and all-zeros inputs, so it measures streaming throughput, not mixed bit-level access.
- Measured against bitvec 1.0.0; bitvec's 1.0.1 changelog says performance regressions from 0.20 to 1.0 were traced at least partly to missing #[inline] attributes and added them everywhere, so the 1280x figure is stale.
- Measured against bit-vec 0.6.3; bit-vec is now 0.10 and bit-set 0.11, and its block loop has been rewritten since.
- The comparisons allocate differently: bitvec_simd's and_cloned builds one new vector, bit-vec clones one operand and bitvec clones both.
- No rustc version, OS or target-cpu stated; wide's SIMD width depends on compile-time target features.
- The only independent run found (bitsvec, below) reuses the same single benchmark.
- Independent: the README of bitsvec 0.1.1 (February 2022, a portable-SIMD fork of bitvec_simd by another author) ran the same 100,000-bit AND on an AMD Ryzen 9 5900HS: bitvec_simd 0.15.0 372.23 ns vs bit-vec 0.6 1.52 µs (4.1x) and bitvec 1.0 32.25 µs (87x, not 1280x), and with creation 970.82 ns vs 1.6527 µs (1.7x) (derived from page data).

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-10</summary>

> Compared on AMD Ryzen 7 3700X, aginst:
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> * [bit\_vec 0.6.3](https://crates.io/crates/bit-vec) * [bitvec 1.0.0](https://crates.io/crates/bitvec)
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> bitvec_simd(this crate) time: [465.32 ns 468.04 ns 471.35 ns]
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> bit-vec 0.6 time: [1.9115 us 1.9129 us 1.9147 us]
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> bitvec 1.0 time: [598.79 us 599.30 us 599.99 us]
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> bitvec_simd(this crate) with creation time: [1.6427 us 1.6455 us 1.6491 us]
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> bit-vec 0.6 with creation time: [2.4678 us 2.4696 us 2.4716 us]
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> bitvec 1.0 with creation time: [220.12 us 220.81 us 221.71 us]
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/README.md)

> let b1 = bitvec_simd::BitVec::ones(100_000); let b2 = bitvec_simd::BitVec::zeros(100_000);
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/benches/comparison.rs)

> black_box(b1.clone().and(&b2));
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/benches/comparison.rs)

> black_box(b1.clone() & b2.clone());
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/benches/comparison.rs)

> criterion = "0.3"
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/Cargo.toml)

> pub type BitVec = BitVecSimd<[u64x4; 4], 4>;
>
> — [github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8da…](https://github.com/gccfeli/bitvec_simd/blob/7940b9adedb7ce2e682ff70ac9ca8dad9e4933c3/src/lib.rs)

> Performance regressions have been reported between the development series `0.20` onwards and `1.0`. It appears at least some of these regressions are due to the removal of the `#[inline]` attribute on `bitvec` public functions.
>
> — [github.com/bitvecto-rs/bitvec/blob/5fb855073acc2ed045094ed89d8daf8c…](https://github.com/bitvecto-rs/bitvec/blob/5fb855073acc2ed045094ed89d8daf8c765f0135/CHANGELOG.md)

> 0.5.2 (yanked) - [#86](https://github.com/petgraph/fixedbitset/pull/86): Explicit SIMD vectorization for set operations by @james7132.
>
> — [github.com/petgraph/fixedbitset/blob/c2aa9b71f6255699ef79788ecc29c3…](https://github.com/petgraph/fixedbitset/blob/c2aa9b71f6255699ef79788ecc29c31a777aca98/README.md)

> pub struct BitVec<B=u32> {
>
> — [github.com/contain-rs/bit-vec/blob/975189772f60f87ee84b77b8cd648bea…](https://github.com/contain-rs/bit-vec/blob/975189772f60f87ee84b77b8cd648beac6b86703/src/lib.rs)

> changed_bits = changed_bits | (*a ^ w);
>
> — [github.com/contain-rs/bit-vec/blob/975189772f60f87ee84b77b8cd648bea…](https://github.com/contain-rs/bit-vec/blob/975189772f60f87ee84b77b8cd648beac6b86703/src/lib.rs)

> Compared on AMD Ryzen 9 5900hs, aginst:
>
> — [docs.rs/crate/bitsvec/0.1.1/source/README.md](https://docs.rs/crate/bitsvec/0.1.1/source/README.md)

> bitvec_simd 0.15.0      time:   [371.96 ns 372.23 ns 372.53 ns]
>
> — [docs.rs/crate/bitsvec/0.1.1/source/README.md](https://docs.rs/crate/bitsvec/0.1.1/source/README.md)

> bit-vec 0.6             time:   [1.5177 us 1.5200 us 1.5224 us]
>
> — [docs.rs/crate/bitsvec/0.1.1/source/README.md](https://docs.rs/crate/bitsvec/0.1.1/source/README.md)

> bitvec 1.0              time:   [32.119 us 32.254 us 32.390 us]
>
> — [docs.rs/crate/bitsvec/0.1.1/source/README.md](https://docs.rs/crate/bitsvec/0.1.1/source/README.md)

> bitvec_simd 0.15.0 with creation                         time:   [970.09 ns 970.82 ns 971.67 ns]
>
> — [docs.rs/crate/bitsvec/0.1.1/source/README.md](https://docs.rs/crate/bitsvec/0.1.1/source/README.md)

> bit-vec 0.6 with creation time: [1.6515 us 1.6527 us 1.6539 us]
>
> — [docs.rs/crate/bitsvec/0.1.1/source/README.md](https://docs.rs/crate/bitsvec/0.1.1/source/README.md)

> c.bench_function("bitvec_simd 0.15.0", |b| {
>
> — [docs.rs/crate/bitsvec/0.1.1/source/benches/comparison.rs](https://docs.rs/crate/bitsvec/0.1.1/source/benches/comparison.rs)

</details>
