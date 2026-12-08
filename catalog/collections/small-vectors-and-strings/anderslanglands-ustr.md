# ustr (global string interner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `BSD-2-Clause-Patent` · 🟡 stale

> Global, never-freed string cache whose handles copy, compare and hash at pointer cost; slower than String::from to create, and its only published comparison is a chart.

| | |
|---|---|
| **Beats** | String (String::from) for strings used as identifiers, and HashMap<String, _> keys |
| **Claimed result** | No numbers published in text. The README's chart of creating 100,000 cycled copies of ~20,000 path strings shows Ustr::from well ahead of string-interner and string-cache as threads increase, but slower than String::from throughout; equality is a single pointer comparison and the hash is precomputed (unmeasured). |
| **Workload** | Creation only: 100,000 strings taken cyclically from about 20,000 paths in raft-large-directories.txt, interned (or copied into a String) single-threaded and across 1 to 12 threads, against String::from, string-interner and string-cache (chart only). |
| **Metric** | time (chart only) |
| **Measured** | 2020-02-12 |
| **Last commit** | 2024-10-01 |
| **Platforms** | 64-bit targets; 32-bit passed Miri but is not checked regularly; needs std; wasm32-unknown-unknown supported |
| **Install** | cargo add ustr |
| **Links** | [repository](https://github.com/anderslanglands/ustr) · [documentation](https://docs.rs/ustr) · [benchmark](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md) |

## Verdict

The only measurement against a default goes the other way: the README's chart shows creating a Ustr slower than String::from at every thread count, and the README says so. The claimed wins (copy, equality and hashing at pointer cost) follow from the design but have no published numbers, and the chart's comparison is with other interners, string-interner and string-cache, as they were in 2019-2020.

**Why tier D:** Numbers exist only in a chart image (ustring_bench_raft.png, last regenerated in February 2020) with no hardware or toolchain; the Criterion benchmark that produced it is public but no results are published in text.

## Use it when

- A bounded set of identifier strings (names, paths, attribute keys) is copied, compared and used as map keys far more often than new strings are created.
- You pass the same strings to C: a Ustr is already null-terminated.

## Skip it when

- Strings are mostly created once and dropped, or come from untrusted input: nothing is ever freed, so the cache grows without bound.
- Many threads create strings in tight loops: the README warns of lock contention on the global cache.
- You need the string text more than its identity (concatenation, parsing, character work).

## How it is fast

Each distinct string is stored once, null-terminated with its precomputed hash, in a global cache sharded into bins behind parking_lot mutexes. A Ustr is one pointer, so copying is a pointer copy, equality is a pointer comparison, and UstrMap/UstrSet use an identity hasher that reads the stored hash instead of rehashing the text. Creating one costs a hash and a locked lookup, plus a copy into the cache the first time.

## What it costs

- Interned strings are never freed: a deliberate leak sized by the number of distinct strings.
- A significant amount of unsafe code (checked under Miri in CI).
- Ordering is lexicographic, so sorting Ustrs costs a string comparison, not a pointer comparison.

## Problems with the evidence

- The only numbers are in a chart image from 2019-2020 with no hardware, rustc version or axis values in text.
- The chart compares creation only; no benchmark measures the copy, equality or hashing wins against String or HashMap<String, _>.
- The string-interner and string-cache versions in the chart are from 2019-2020; both have changed since.
- No commits since October 2024.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-05</summary>

> `Ustr`s are significantly faster to create than `string-interner` or `string-cache`. Creating 100,000 cycled copies of ~20,000 path strings of the
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> !raft bench
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> Creating a `Ustr` is slower than `String::from()` on a single thread, and performance will be worse if trying to create many `Ustr`s in tight loops from multiple threads due to lock contention for the global cache.
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> Extremely fast string assignment and comparisons.
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> Equality testing (do the strings contain the same characters) is a single operation, the comparison of the pointer.
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> the precomputed hash is stored with the string.
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> The downside is no strings are ever freed
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> This crate contains a significant amount of unsafe but usage has been checked
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/README.md)

> black_box(String::from(s));
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/benches/creation.rs)

> for num_threads in [1, 2, 4, 6, 8, 12].iter() {
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/benches/creation.rs)

> pub type UstrMap<V> = HashMap<Ustr, V, BuildHasherDefault<IdentityHasher>>;
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/src/hash.rs)

> Lexicographic ordering will be slower than pointer comparison
>
> — [github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d…](https://github.com/anderslanglands/ustr/blob/4c1fde840807f8af9d4bfd38805c3d89ac51baeb/src/lib.rs)

</details>
