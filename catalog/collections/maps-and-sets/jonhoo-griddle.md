# griddle (HashMap with incremental resizing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> hashbrown-based HashMap that moves entries to the new table a few per insert: the worst insert fell 21x (38 ms to 1.8 ms), but the mean insert ran 34% slower.

| | |
|---|---|
| **Beats** | hashbrown::HashMap 0.8 with its default hasher (the SwissTable behind std's HashMap), resizing all at once |
| **Claimed result** | Worst single insert while growing to 1 << 22 u32 keys: hashbrown::HashMap max: 38.335088ms, mean: 94ns; griddle::HashMap max: 1.846561ms, mean: 126ns. The worst insert is about 21x shorter and the average insert about 34% slower (derived from page data). An earlier run of the same program: max 25.481194ms vs 1.700794ms. |
| **Workload** | One loop inserting the keys 0 to 4,194,304 (1 << 22) as u32 key and value into an empty map with no reserved capacity, timing each insert with Instant; reports the longest and the mean insert time. Inserts only: no lookups or removals. |
| **Metric** | worst-case and mean latency of a single insert |
| **Toolchain** | cargo bench (release); rustc not stated; hashbrown 0.8 patched from the author's fork |
| **Measured** | 2020-07-04 |
| **Last commit** | 2024-12-31 |
| **Platforms** | All Rust targets; no_std with alloc |
| **Install** | cargo add griddle |
| **Links** | [repository](https://github.com/jonhoo/griddle) · [documentation](https://docs.rs/griddle) · [benchmark](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md) |

## Verdict

The claim is about the worst single insert while a map grows, not throughput, and on that it holds: the slowest of 4.2 million inserts took 1.8 ms against hashbrown's 38 ms. But the only numbers are one 2020 run on an unnamed machine, and the mean insert was 34% slower. Even griddle's worst insert was still about 15,000 times its mean, so it does not make every insert cost about the same.

**Why tier C:** First-party; the benchmark program is public, but the README gives no CPU, OS or rustc version, and each figure is one run.

## Use it when

- A map grows without bound in a latency-sensitive service, and a single multi-millisecond stall on insert is unacceptable
- You cannot size the map up front with with_capacity or reserve

## Skip it when

- Throughput or mean latency matters more than the worst insert: inserts averaged 34% slower than hashbrown
- You know the final size: HashMap::with_capacity avoids the resizes altogether
- Reads dominate right after growth: lookups of old or missing keys check two tables until the move finishes
- You need a current hashbrown: griddle depends on hashbrown 0.14's raw API, which was removed in 0.15

## How it is fast

It is not faster on average; it is smoother. When hashbrown's table fills, it allocates a table twice the size and moves every entry in the same insert call, so that one insert grows with the map, to tens of milliseconds at millions of entries. griddle allocates the new table but leaves the entries in the old one, and each later insert moves another 8 of them across. Until the move is done, lookups and removals check both tables, and the old table's memory is not yet freed.

## What it costs

- The old table stays allocated alongside the new one until the last of its entries has moved, instead of being freed inside the resizing insert
- Reads and removals of old or missing keys are slower until the move finishes
- The map is slightly larger on the stack, and an incremental resize does more total work than an all-at-once one
- Pinned to hashbrown 0.14 (a second copy for most projects); uses unsafe code via hashbrown's raw table

## Problems with the evidence

- One run from July 2020 against hashbrown 0.8, with no hardware, OS or rustc version stated; the README calls it a silly, but illustrative benchmark
- The benchmark prints one line per insert to stdout, outside the timed region but inside the loop, which disturbs caches between inserts for both maps
- Each figure is a single maximum over 4.2 million inserts, so one preemption or page fault can set it; the remaining 1.8 ms griddle spike is not explained beyond a 'small linear component'
- The earlier run (2^21 inserts) had both means near 1.35 µs because the timer then also covered the print, so only its maxima are comparable
- No independent run was found

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> hashbrown::HashMap max: 38.335088ms, mean: 94ns
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> griddle::HashMap max: 1.846561ms, mean: 126ns
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> There is a silly, but illustrative benchmark in `benches/vroom.rs`. It just runs lots of inserts back-to-back, and measures how long each one takes.
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> Resizes happen less frequently as the map grows, but they also take longer _when_ they occur. With griddle, those spikes are mostly gone. There is a small linear component left
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> Inserts all take approximately the same time.
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> Reads and removals of **old** or **missing** keys are slower for a while after a resize.
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> Griddle is stuck on 0.14 for now.
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/README.md)

> const N: u32 = 1 << 22;
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/benches/vroom.rs)

> println!("{} hashbrown {} ms", i, took.as_secs_f64() * 1000.0);
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/benches/vroom.rs)

> const R: usize = 8;
>
> — [github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc…](https://github.com/jonhoo/griddle/blob/0c3b3b2afe72c540126efd89f3da8976fcbc55d4/src/raw/mod.rs)

> hashbrown::HashMap max: 25.481194ms, mean: 1.349µs griddle::HashMap max: 1.700794ms, mean: 1.362µs
>
> — [github.com/jonhoo/griddle/blob/617bd74369a5fdf82e3cb9c51966ff557b29…](https://github.com/jonhoo/griddle/blob/617bd74369a5fdf82e3cb9c51966ff557b29246d/README.md)

> hashbrown = { version = "0.8", default-features = false, features = ["raw"] }
>
> — [github.com/jonhoo/griddle/blob/0a3ef1cea071289ccbee15f90dc8a72ddd6e…](https://github.com/jonhoo/griddle/blob/0a3ef1cea071289ccbee15f90dc8a72ddd6e8949/Cargo.toml)

</details>
