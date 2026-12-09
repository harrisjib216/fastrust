# sdset (set operations on sorted deduplicated slices)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Set operations directly on sorted, deduplicated slices, charted well ahead of BTreeSet and HashSet on 100-element inputs.

| | |
|---|---|
| **Beats** | std BTreeSet, and HashSet with the fnv hasher (set operations collected into a Vec) |
| **Claimed result** | Charts only, no figures in text: on ranges such as 0..100 and 1..101, the duo (two-set) routines take a fraction of the BTreeSet and fnv HashSet times for difference, intersection, union and symmetric difference |
| **Workload** | Intersection, union, difference and symmetric difference over two or three runs of 100 integers with varying overlap |
| **Metric** | ns/iter (libtest bench, charted) |
| **Toolchain** | nightly (unstable feature for benches) |
| **Measured** | 2018-08 |
| **Last commit** | 2022-10-10 |
| **Platforms** | Any |
| **Install** | cargo add sdset |
| **Links** | [repository](https://github.com/Kerollmops/sdset) · [documentation](https://docs.rs/sdset) · [benchmark](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md) |

## Verdict

The published results are bar charts only, on ranges of 100 integers. They show the two-set routines well ahead of BTreeSet and fnv HashSet, and the multi-set routine ahead on three-set cases but close to them on several two-set cases. Building the BTreeSet and HashSet is excluded, while sdset's precondition of already sorted, deduplicated input is likewise free, and nothing larger was measured.

**Why tier D:** Numbers appear only in PNG charts; the benchmark code is public but no machine or toolchain is given.

## Use it when

- Your data is already sorted and deduplicated in slices and you need set operations on it

## Skip it when

- Your data has to be sorted and deduplicated first just for this
- You need incremental inserts and lookups rather than bulk set operations

## How it is fast

Merges the sorted slices in one linear pass (galloping in places) and writes results into a Vec, with no tree or hash table to build, probe or allocate per element.

## What it costs

- Inputs must be sorted and deduplicated, which the type wrappers check or assume

## Problems with the evidence

- Chart-only results on 100-element inputs
- Set construction is excluded for the BTreeSet and HashSet baselines

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Set theory applied on sorted and deduplicated slices. Much performance! Such Wow!
>
> — [github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d94726223…](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md)

>   - `two_slices_big`, the first slice contains `0..100` and the second has `1..101`
>
> — [github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d94726223…](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md)

> `_btree` are benchmarks that uses *two* or *three* `BTreeSet`s which contains runs of integers (see above), the `BTreeSet`s creations are not taken into account.
>
> — [github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d94726223…](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md)

> it uses [a custom `Hasher` named `fnv`](https://github.com/servo/rust-fnv) that is specialized for little values like integers, the `HashSet`s creations are not taken into account.
>
> — [github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d94726223…](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md)

> The `duo` and `multi` measurements are the implementations that are part of this crate
>
> — [github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d94726223…](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md)

> !intersection benchmarks
>
> — [github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d94726223…](https://github.com/Kerollmops/sdset/blob/e86d44b195061834acf5d40b0d947262237b9edc/README.md)

</details>
