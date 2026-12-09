# range-set-blaze (integer sets stored as disjoint ranges)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Integer sets stored as sorted disjoint ranges in a BTreeMap: 18 to 34 times faster than HashSet or BTreeSet on clumpy data, about 2x slower on uniform random integers, by its author's benchmarks.

| | |
|---|---|
| **Beats** | std BTreeSet and HashSet, plus the range and bitmap crates rangemap 1.8.0 and roaring 0.11.5 |
| **Claimed result** | Clumpy ingest of 1M integers: about 2.5 times slower than HashSet with no clumps, best from clump size 10, and roughly 18 to 34 times faster than HashSet and BTreeSet (5 to 21 times faster than Roaring) past clump size 1000. Ranges as input: roughly 3x faster than rangemap (1.1x to 6.3x by clump size). Union of two sets: about 6 times faster than rangemap at the largest clump counts. Set operations vs Roaring: thousands of times faster with very few ranges, 10 to 900 times faster in the hundreds to low thousands, comparable at the largest counts. Uniform random integers: 1.5 to 4 times slower than BTreeSet and HashSet (geometric mean around 2x); Roaring 2 to 9 times faster for intersections. |
| **Workload** | Integer sets built from random uniform integers or from clumps (1M integers covering about 10% of a span of about 10M), inserted one at a time or as ranges; unions, intersections and other set operations on sets of 1 to about 90K ranges |
| **Metric** | time (read from criterion plots) |
| **Toolchain** | cargo bench (criterion); stable Rust, with a nightly-only from_slice and cursor-insert variant |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any Rust target; no_std and WASM supported; MSRV 1.89 |
| **Install** | cargo add range-set-blaze |
| **Links** | [repository](https://github.com/CarlKCarlK/range-set-blaze) · [documentation](https://docs.rs/range-set-blaze) · [benchmark](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md) |

## Verdict

The claim is scoped to clumpy integers, and there the author's benchmarks back it: ingesting 1M clumpy integers one at a time was roughly 18 to 34 times faster than HashSet and BTreeSet once clumps passed 1000, and set operations on few ranges were thousands of times faster than roaring. The same document shows it about 2x slower than BTreeSet and HashSet on uniform random integers and 2 to 9 times slower than roaring for intersections of uniform data.

**Why tier C:** First-party criterion benchmarks with public code and named crate versions, but the figures are the author's approximate readings of criterion charts and no CPU, OS or rustc version is given.

## Use it when

- Sets of integers that come in runs: IP ranges, genomic intervals, time slots, allocated IDs
- You need full set algebra (union, intersection, difference, complement) on such sets

## Skip it when

- Integers are spread uniformly, where BTreeSet and HashSet were about twice as fast to build
- Large uniform u32/u64 sets with frequent intersections, where roaring was 2 to 9 times faster
- You need overlapping intervals rather than a set (use an interval tree such as iset)

## How it is fast

Only range endpoints are stored, in a BTreeMap, so a run of consecutive integers costs one entry. Integer input is batched into ranges as it arrives, and set operations merge two sorted range iterators in one pass with constant extra memory, switching to one-at-a-time inserts when the second set is small.

## What it costs

- Element types must be integer-like (integers, char, IPv4, IPv6)
- Point lookups and inserts go through a BTreeMap of ranges, slower than a hash set for non-clumpy data

## Problems with the evidence

- First-party; most results are criterion plots described in prose with approximate ratios, not tables
- No hardware or rustc version stated
- The biggest 'faster than roaring' numbers come from sets with very few ranges, where roaring's per-operation fixed overhead dominates

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Benchmarks below (except #2b, which was already current) were re-run in September 2026 against updated crate versions: `rangemap` 1.7.1 → 1.8.0, `roaring` 0.10.12 → 0.11.5, and `range-set` 0.0.11 → 0.1.1
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> * **Details**: We generate 1M integers with clumps. We ingest the integers one at a time.
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> With no clumps, `RangeSetBlaze` is about 2.5 times slower than `HashSet`. By clump size 10, `RangeSetBlaze` is already the best performer. As the average clump size goes past 1000, `RangeSetBlaze` is roughly 18 to 34 times faster than `HashSet` and `BTreeSet`, and roughly 5 to 21 times faster than `Roaring`
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> is roughly 3× faster than `rangemap` (geometric mean across clump sizes; the per-size ratio ranges from about 1.1× to 6.3×) in these benchmarks.
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> This allows it to be about 6 times faster than `rangemap` at the largest clump counts tested.
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> When the number of ranges (or clumps) is very small, `RangeSetBlaze` operates on the data thousands of times faster than `Roaring`. As the number of clumps goes into the hundreds and low thousands, it is still roughly 10 to 900 times faster. At the largest clump counts tested, the two are roughly comparable
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> `RangeSetBlaze` is consistently slower than `BTreeSet` and `HashSet`, by roughly 1.5 to 4 times depending on *n* (geometric mean around 2×).
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

> Over almost the whole range `Roaring` is best — roughly 2 to 9 times faster than `RangeSetBlaze` while the number of integers is 100,000 or fewer.
>
> — [github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd781…](https://github.com/CarlKCarlK/range-set-blaze/blob/452a3e5373559b3c9addd78157078809336c2910/docs/bench.md)

</details>
