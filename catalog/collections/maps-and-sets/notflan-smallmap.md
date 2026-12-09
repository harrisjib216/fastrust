# smallmap

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Map for tiny keys indexed by a single byte per page; about 4.8x faster than std HashMap at counting characters in its author's benchmark.

| | |
|---|---|
| **Beats** | std HashMap (default SipHash-1-3 RandomState) and BTreeMap |
| **Claimed result** | Counting each char of a test string: smallmap 1,739 ns/iter (get/insert) vs HashMap 8,367 and BTreeMap 6,329; 4,416 vs 8,418 and 9,742 with the entry API; single char key 7 vs 16 ns/iter; u8 key 2 vs 15 ns/iter. About 4.8x over HashMap on get/insert (derived from page data) |
| **Workload** | Insert-or-increment a count for every char of a short Japanese text (TEST_STRING in src/tests.rs), plus single char and u8 key operations |
| **Metric** | Time per iteration (ns/iter, libtest bench) |
| **Toolchain** | nightly (libtest #[bench]) |
| **Measured** | 2020-09 |
| **Last commit** | 2023-10-24 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo add smallmap |
| **Links** | [repository](https://github.com/notflan/smallmap) · [documentation](https://docs.rs/smallmap) · [benchmark](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md) |

## Verdict

The author's "crude and basic" nightly benches do show smallmap ahead: counting the characters of a short text took 1,739 ns/iter with get/insert against 8,367 for HashMap and 6,329 for BTreeMap, about 4.8x faster than HashMap (derived from page data), and single u8 lookups 2 vs 15 ns. That falls short of the README's "order of magnitude or more", the HashMap baseline uses the slow default SipHash rather than a fast hasher, and the numbers come from 2020 with no hardware or compiler stated.

**Why tier C:** First-party libtest #[bench] results with the bench code in the repository (src/tests.rs), but no hardware, rustc version or date beyond the commit.

## Use it when

- Keys are small primitives (u8, char, small integers) whose low byte rarely collides
- You count or look up a small set of keys in a hot loop

## Skip it when

- Keys are complex or collide heavily on one byte
- Inputs are untrusted (no protection against collision attacks)
- The map holds many entries

## How it is fast

Each key is reduced to one byte that indexes directly into a 256-slot page, so a lookup is an array index plus one equality check with no hashing; a collision moves on to the next page.

## What it costs

- Each page is a 256-entry array, so memory use is high for few keys
- Performance collapses when keys share a byte index

## Problems with the evidence

- "Crude and basic" benchmarks with no hardware or compiler version
- Baseline is HashMap with SipHash; a fast hasher such as FxHash or foldhash narrows the gap
- The README's "order of magnitude or more" is not shown in its own tables (best case 15 vs 2 ns)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Performance can greately outpace hash-based by an order of magnitude or more in these cases.
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

> Some crude and basic benchmarks
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

> | `HashMap`       | 16      | | `smallmap::Map` | 7       |
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

> | `HashMap`       | 8,418           | 8,367                |
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

> | `BTreeMap`      | 9,742           | 6,329                |
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

> | `smallmap::Map` | 4,416           | 1,739                |
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

> | `HashMap`       | 15      | | `smallmap::Map` | 2       |
>
> — [github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf02…](https://github.com/notflan/smallmap/blob/139f0963143c6bfe99786bb3667f4ccf022b03b6/README.md)

</details>
