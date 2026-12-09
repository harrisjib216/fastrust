# bitvector (bitset with set operators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bitsets and bit vectors](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Small Vec<u64> bitset with set operators; its README beats std's HashSet and BTreeSet about 5x on tiny sets but never compares other bitset crates.

| | |
|---|---|
| **Beats** | std HashSet and BTreeSet (the README's comparison); fixedbitset and bit-set, the usual bitset crates, are not compared |
| **Claimed result** | Intersection, union and difference of two small sets over 0..65 (GitHub README): bitvector 610 ns/iter, in place 377 ns, BTreeSet 2,782 ns, HashSet 3,490 ns. The crates.io README shows 222, 122, 1,675 and 1,748 ns. On the GitHub numbers bitvector is about 4.6x faster than BTreeSet and 5.7x faster than HashSet, or 7.4x and 9.3x in place (derived from page data). |
| **Workload** | Build two sets of 12 and 16 integers below 65, then compute intersection, union and difference (std sets collect each result into a new set) |
| **Metric** | time per benchmark iteration (ns/iter) |
| **Measured** | 2019-12 |
| **Last commit** | 2019-12-03 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo add bitvector |
| **Links** | [repository](https://github.com/zhaihj/bitvector) · [documentation](https://docs.rs/bitvector) · [benchmark](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/Readme.md) |

## Verdict

The README shows intersection, union and difference on sets in a 65-bit universe about 4.6x faster than BTreeSet and 5.7x faster than HashSet (7-9x in place). That compares a bitset with general-purpose sets that collect each result into a new allocation; it never compares another bitset crate, which would use the same word-wise operations, and the GitHub and crates.io READMEs give different numbers with no hardware or toolchain.

**Why tier C:** First-party cargo bench output with the benchmark code in src/lib.rs; no hardware or toolchain, and two README versions disagree.

## Use it when

- Dense sets of small integers with frequent set algebra

## Skip it when

- You want a maintained bitset: fixedbitset or bit-set provide the same word-wise operations

## How it is fast

Elements are bits in a Vec<u64>, so union, intersection and difference are word-wise OR, AND and AND-NOT over a couple of words instead of hashing or tree walks that allocate a new set; the in-place variants skip the result allocation too.

## What it costs

- Capacity is fixed by the bit count given to BitVector::new

## Problems with the evidence

- The baseline is HashSet/BTreeSet, not another bitset
- The GitHub and crates.io READMEs show different numbers for the same benchmarks
- No hardware or toolchain stated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> ### Performance Comparison against std::collections::{HashSet,BTreeSet}
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/Readme.md)

> test bench::bench_bitset_operator         ... bench:         610 ns/iter (+/- 114)
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/Readme.md)

> test bench::bench_bitset_operator_inplace ... bench:         377 ns/iter (+/- 21)
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/Readme.md)

> test bench::bench_btreeset_operator       ... bench:       2,782 ns/iter (+/- 169)
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/Readme.md)

> test bench::bench_hashset_operator        ... bench:       3,490 ns/iter (+/- 395)
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/Readme.md)

> let mut vec1 = BitVector::new(65);
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/src/lib.rs)

> let _ = vec1.intersection(&vec2).cloned().collect::<HashSet<_>>();
>
> — [github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aef…](https://github.com/zhaihj/bitvector/blob/e0970690057841b2cf11f9c91b186b2aefc49996/src/lib.rs)

> test bench::bench_bitset_operator         ... bench:         222 ns/iter (+/- 22)
>
> — [static.crates.io/readmes/bitvector/bitvector-0.1.5.html](https://static.crates.io/readmes/bitvector/bitvector-0.1.5.html)

> test bench::bench_bitset_operator_inplace ... bench:         122 ns/iter (+/- 5)
>
> — [static.crates.io/readmes/bitvector/bitvector-0.1.5.html](https://static.crates.io/readmes/bitvector/bitvector-0.1.5.html)

> test bench::bench_btreeset_operator       ... bench:       1,675 ns/iter (+/- 115)
>
> — [static.crates.io/readmes/bitvector/bitvector-0.1.5.html](https://static.crates.io/readmes/bitvector/bitvector-0.1.5.html)

> test bench::bench_hashset_operator        ... bench:       1,748 ns/iter (+/- 37)
>
> — [static.crates.io/readmes/bitvector/bitvector-0.1.5.html](https://static.crates.io/readmes/bitvector/bitvector-0.1.5.html)

</details>
