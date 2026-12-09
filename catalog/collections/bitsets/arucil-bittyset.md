# bittyset

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bitsets and bit vectors](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> BitSet that inserted and removed about 3x faster than the bit-set crate in a 2020 benchmark.

| | |
|---|---|
| **Beats** | The bit-set crate's BitSet (0.5 at the time of the benchmark) |
| **Claimed result** | Random values below 2^12: insert 10000 values 19206 ns vs bit-set 55976 ns (2.9x); remove 9013 vs 26914 ns; contains 4200 vs 8498 ns; union 1670 vs 2897 ns; is_subset 87 vs 88 ns; is_subset(self) 33 vs 1344 ns (ratio derived from page data) |
| **Workload** | Criterion micro-benchmarks of insert, remove, contains and set algebra on sets of random integers below 4096 |
| **Metric** | Time per iteration (ns/iter) |
| **Measured** | 2020-10 |
| **Last commit** | 2024-08-13 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add bittyset |
| **Links** | [repository](https://github.com/arucil/bittyset) · [documentation](https://docs.rs/bittyset) · [benchmark](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md) |

## Verdict

The October 2020 Criterion run has bittyset 2.9x faster than bit-set at inserting 10000 random values and 3.0x at removing, 1.4-2x on set operations, and equal on is_subset (ratios derived from page data). The README's premise that bit-set is abandoned no longer holds: bit-set has had a run of releases since 2024, and the comparison was never repeated. The bench file still uses Criterion's old Fun/bench_functions API while Cargo.toml now pins Criterion 0.5, so it is unlikely to build as published.

**Why tier C:** First-party Criterion results with the bench code in the repository, but no hardware, rustc version or bit-set version in the README.

## Use it when

- You insert and remove many small integers in a dense range

## Skip it when

- You already use fixedbitset or a current bit-set release and have not measured a difference
- You need an actively maintained crate

## How it is fast

bittyset stores words of a chosen integer type directly and works on them with simple word-level loops, while bit-set goes through bit-vec's generic BitVec with extra length bookkeeping and bounds handling on every insert and remove. is_subset(self) short-circuits on identical sets.

## What it costs

- Smaller API surface than bit-set

## Problems with the evidence

- Measured against bit-set 0.5 in 2020; bit-set has had many releases since (0.11 in 2026)
- Bench code uses Criterion's Fun API, which was removed before the Criterion 0.5 the crate now pins
- No hardware or compiler details

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> This project aims to replace [bit-set](https://crates.io/crates/bit-set), which is not under active development anymore.
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> test insert/bit_set ... bench:       55976 ns/iter (+/- 2456) test insert/bittyset ... bench:       19206 ns/iter (+/- 1622)
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> test remove/bit_set ... bench:       26914 ns/iter (+/- 975) test remove/bittyset ... bench:        9013 ns/iter (+/- 359)
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> test contains/bit_set ... bench:        8498 ns/iter (+/- 175) test contains/bittyset ... bench:        4200 ns/iter (+/- 34)
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> test union/bit_set ... bench:        2897 ns/iter (+/- 483) test union/bittyset ... bench:        1670 ns/iter (+/- 272)
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> test is_subset/bit_set ... bench:          88 ns/iter (+/- 19) test is_subset/bittyset ... bench:          87 ns/iter (+/- 21)
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> test is_subset(self)/bit_set ... bench:        1344 ns/iter (+/- 95) test is_subset(self)/bittyset ... bench:          33 ns/iter (+/- 10)
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/README.md)

> b.iter_with_large_setup(|| random_vec(10000, 12), |input| {
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/benches/bitset.rs)

> (0..len).map(|_| rng.gen_range(0usize, 1 << nbits)).collect()
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/benches/bitset.rs)

> criterion = "0.5.1"
>
> — [github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9f…](https://github.com/arucil/bittyset/blob/a096b6476f7f578c21263603f4320e03d9fd6e29/Cargo.toml)

</details>
