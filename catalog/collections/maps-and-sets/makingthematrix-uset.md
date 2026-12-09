# uset (USet/UMap for small unsigned keys)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Vec<bool>-backed set and Vec<Option<T>>-backed map for small integer keys; its '3.5-4x faster than HashSet' has no published results.

| | |
|---|---|
| **Beats** | std HashSet<usize> (SipHash) in the same random map-generation routine |
| **Claimed result** | README: 3.5-4.0x performance boost of USet over a similar code using HashSet (no results table) |
| **Workload** | Generate a random 1,000-city tree map using set difference and random removal from the set of free cities |
| **Metric** | Time per map generation (criterion, results not published) |
| **Measured** | 2019 |
| **Last commit** | 2019-09-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add uset |
| **Links** | [repository](https://github.com/makingthematrix/uset) · [documentation](https://docs.rs/uset) · [benchmark](https://github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52d82e6b42c3/README.md) |

## Verdict

The README asserts 'a 3.5-4.0x performance boost of USet over a similar code using HashSet', but publishes no results. The criterion benchmark times a whole random city-map generator in which RNG calls, set difference and an nth()-style random pop dominate, not individual set operations. A Vec<bool> indexed directly by the key beating a SipHash HashSet on small dense integer keys is expected; the relevant default for that job is a bitset such as fixedbitset or a plain Vec<bool>, which the benchmark does not include. The crate has had one release, in 2019.

**Why tier D:** A single unsupported ratio in the README; the criterion code exists but no output, hardware or toolchain is given.

## Use it when

- Keys are small, dense unsigned integers such as entity ids in a game

## Skip it when

- Keys are sparse or large: memory grows with the key range
- You want a maintained dense set: fixedbitset or bit-set uses one bit per key instead of a byte

## How it is fast

USet stores membership in a Vec<bool> indexed by key minus an offset and tracks min, max and length, so insert, remove and lookup are direct indexing with no hashing; UMap does the same with Vec<Option<T>>.

## What it costs

- One byte per possible key (a bool), not per element
- Set algebra scans the whole key range

## Problems with the evidence

- No benchmark output published
- The benchmark times map generation including RNG, not set operations
- No comparison with a bitset or Vec<bool>, the natural baseline for dense integer keys

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> but for smaller amounts the benchmarks show a 3.5-4.0x performance boost of `USet` over a similar code using `HashSet`.
>
> — [github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52…](https://github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52d82e6b42c3/README.md)

> `USet` is built around a vector of booleans.
>
> — [github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52…](https://github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52d82e6b42c3/README.md)

> b.iter({ || gen_cities_hashset(1000, 75) })
>
> — [github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52…](https://github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52d82e6b42c3/benches/criterion_tests.rs)

> let &new_city = free_cities.iter().nth(remove_index).unwrap();
>
> — [github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52…](https://github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52d82e6b42c3/benches/criterion_tests.rs)

> let mut free_cities = &all_cities - &used_cities;
>
> — [github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52…](https://github.com/makingthematrix/uset/blob/2c30b194a8d8b6bd2cda832b03bd52d82e6b42c3/benches/criterion_tests.rs)

</details>
