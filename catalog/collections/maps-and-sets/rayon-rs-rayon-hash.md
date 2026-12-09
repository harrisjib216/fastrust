# rayon-hash (HashMap/HashSet with native Rayon iterators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0/MIT` · 🔴 abandoned

> Deprecated copy of the pre-2019 std HashMap with native Rayon splitting: 5x faster parallel iteration than std via rayon, but 2.2x slower than hashbrown's.

| | |
|---|---|
| **Beats** | std HashSet iterated with rayon's par_iter (which collects into an intermediate Vec), and hashbrown's own rayon feature |
| **Claimed result** | Summing a HashSet of 1024 * 1024 random u32 values, rustc 1.36.0-nightly: parallel rayon-hash 1,368,058 ns vs std HashSet par_iter 6,869,490 ns vs hashbrown par_iter 617,405 ns; serial 7,558,175 vs 7,591,704 vs 2,655,882 ns. rayon-hash was 5.0x faster than std's parallel path but 2.2x slower than hashbrown's (derived from page data). |
| **Workload** | par_iter().map(\|&x\| x as u64).sum() over a HashSet<u32> filled with 1024 * 1024 XorShift values |
| **Metric** | time per sum (ns/iter) |
| **Toolchain** | rustc 1.36.0-nightly (e938c2b9a 2019-04-23) |
| **Measured** | 2019-04 |
| **Last commit** | 2019-04-25 |
| **Platforms** | Any target supported by rayon |
| **Install** | cargo add rayon-hash (deprecated; use hashbrown with the rayon feature) |
| **Links** | [repository](https://github.com/rayon-rs/rayon-hash) · [documentation](https://docs.rs/rayon-hash) · [benchmark](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/README.md) |

## Verdict

The crate is deprecated by its own README. Its benchmark shows it summing a large set in parallel 5.0x faster than std's HashSet through rayon, but hashbrown's rayon support was 2.2x faster still, and hashbrown has been std's HashMap since Rust 1.36, so there is no case left for it.

**Why tier C:** First-party libtest benchmark in the repository with the rustc version stated; no hardware.

## Skip it when

- Always: use hashbrown with its rayon feature, which the same benchmark measured 2.2x faster

## How it is fast

It copies the old std hash table into the crate so parallel iterators can split the raw bucket array directly, where rayon's impl for std's HashSet has to collect the entries into a Vec first.

## What it costs

- A separate HashMap type from std, with no #[may_dangle], so contents must strictly outlive the map

## Problems with the evidence

- Deprecated by its authors; it duplicates the Robin Hood table std replaced in Rust 1.36
- Iteration-only benchmark; no lookup or insert comparison

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> This crate is now **deprecated**, because the [new implementation in `std`] also exists as the [`hashbrown`] crate with its own "rayon" feature.
>
> — [github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e…](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/README.md)

> Rayon does provide iterators for these standard types already, but since it can't access internal fields, it has to collect to an intermediate vector to be split into parallel jobs.
>
> — [github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e…](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/README.md)

> Benchmarks using `rustc 1.36.0-nightly (e938c2b9a 2019-04-23)`, before the `hashbrown` implementation had merged into `std`:
>
> — [github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e…](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/README.md)

> test hashbrown_set_sum_parallel  ... bench:     617,405 ns/iter (+/- 58,565) test hashbrown_set_sum_serial    ... bench:   2,655,882 ns/iter (+/- 15,104) test rayon_hash_set_sum_parallel ... bench:   1,368,058 ns/iter (+/- 75,984) test rayon_hash_set_sum_serial   ... bench:   7,558,175 ns/iter (+/- 190,545) test std_hash_set_sum_parallel   ... bench:   6,869,490 ns/iter (+/- 47,897) test std_hash_…
>
> — [github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e…](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/README.md)

> let set: $ty = default_set(1024 * 1024);
>
> — [github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e…](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/benches/set_sum.rs)

> fn default_set<C: FromIterator<u32>>(n: usize) -> C {
>
> — [github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e…](https://github.com/rayon-rs/rayon-hash/blob/744d5c3c790316b5e91fcbe29dc698e37c5fc74b/benches/set_sum.rs)

</details>
