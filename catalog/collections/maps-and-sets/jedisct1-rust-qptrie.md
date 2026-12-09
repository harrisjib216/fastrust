# qptrie (QP-trie map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `ISC` · 🟢 active

> Compact qp-trie map with prefix iteration; its 2016 run matched the pre-SwissTable HashMap on lookups and beat BTreeMap about 2x.

| | |
|---|---|
| **Beats** | std HashMap and BTreeMap as of rustc 1.15.0-dev (December 2016) |
| **Claimed result** | About 500,000 4-byte keys in random order: get takes qptrie 51,843,861 ns/iter, HashMap 52,239,122 and BTreeMap 112,349,209; insert takes qptrie 67,449,566, HashMap 60,889,965 and BTreeMap 115,952,204. qptrie lookups are about 2.2x faster than BTreeMap and level with HashMap; inserts are 1.7x faster than BTreeMap and about 10% slower than HashMap (derived from page data). |
| **Workload** | Insert and look up about 500,000 4-byte keys in random order |
| **Metric** | time per benchmark iteration (ns/iter) |
| **Toolchain** | rustc 1.15.0-dev (d9aae6362 2016-12-08), cargo bench |
| **Measured** | 2016-12 |
| **Last commit** | 2026-11-26 |
| **Platforms** | Any platform Rust targets |
| **Install** | cargo add qptrie |
| **Links** | [repository](https://github.com/jedisct1/rust-qptrie) · [documentation](https://docs.rs/qptrie) · [benchmark](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md) |

## Verdict

The README's December 2016 run has qptrie lookups level with HashMap and about 2.2x faster than BTreeMap, with inserts about 10% slower than HashMap. That HashMap predates std's switch to the hashbrown SwissTable in Rust 1.36, and the run has not been repeated, so 'roughly as fast as HashMap' is unverified for any current toolchain.

**Why tier C:** First-party; the rustc version is stated and the benchmark source is linked as a gist, but there is no hardware and only one 2016 run.

## Use it when

- You need prefix queries over byte-string keys with memory close to a hash map's

## Skip it when

- You only need point lookups: today's std HashMap (hashbrown since Rust 1.36) has not been compared

## How it is fast

A qp-trie branches on 4-bit nibbles of the key and stores each node's children in a popcount-indexed sparse array, so a lookup walks a few compact nodes without hashing and compares the full key only at the leaf.

## What it costs

- Inserts were slower than HashMap in the same run

## Problems with the evidence

- One 2016 run with no hardware stated
- std's HashMap was replaced by hashbrown in Rust 1.36 (2019), and BTreeMap has also changed since

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> ~500,000 4-bytes keys accessed in random order
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> using `rustc 1.15.0-dev (d9aae6362 2016-12-08)`:
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> test test::bench_btreemap_get    ... bench: 112,349,209 ns/iter (+/- 9,450,753)
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> test test::bench_btreemap_insert ... bench: 115,952,204 ns/iter (+/- 7,066,195)
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> test test::bench_hashmap_get     ... bench:  52,239,122 ns/iter (+/- 2,225,861)
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> test test::bench_hashmap_insert  ... bench:  60,889,965 ns/iter (+/- 27,314,557)
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> test test::bench_qptrie_get      ... bench:  51,843,861 ns/iter (+/- 18,878,702)
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> test test::bench_qptrie_insert   ... bench:  67,449,566 ns/iter (+/- 16,887,173)
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

> qp-tries are more than twice as fast as Rust's `BTreeMap`, and roughly as fast as Rust's excellent `HashMap` implementation while being more compact and allowing range queries.
>
> — [github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb…](https://github.com/jedisct1/rust-qptrie/blob/45f95699269cf0609ef16e42e2ddcb4e61fc3786/README.md)

</details>
