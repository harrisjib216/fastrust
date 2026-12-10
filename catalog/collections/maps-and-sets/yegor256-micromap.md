# micromap (fixed-capacity linear-scan map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Stack-allocated map that scans an array instead of hashing; 5-32x faster than std HashMap up to 16 slots, slower than it at 128.

| | |
|---|---|
| **Beats** | std::collections::HashMap<u32, i64> (SipHash-1-3), also hashbrown and FxHashMap |
| **Claimed result** | Time of each map relative to micromap::Map (over 1.0 means micromap is faster), for capacities 2 / 4 / 8 / 16 / 32 / 64 / 128: std HashMap 31.64 / 15.84 / 5.09 / 5.16 / 2.51 / 1.36 / 0.48; FxHashMap 29.65 / 12.26 / 3.67 / 3.15 / 1.07 / 0.56 / 0.21; heapless::LinearMap 1.01 / 1.79 / 0.68 / 1.20 / 0.98 / 1.07 / 0.88. Previous run (2026-08): std HashMap 32.69 / 16.30 / 5.23 / 4.06 / 1.54 / 0.79 / 0.67 |
| **Workload** | One loop repeated 1,000,000 times per map with u32 keys and i64 values: clear, insert key 0, then for keys 1 to capacity-2 insert and get each, remove them all, and scan for a value twice. Capacity N therefore holds at most N-1 keys (one key at capacity 2). Each map is timed once with Instant. |
| **Metric** | time (ratio to micromap) |
| **Hardware** | GitHub Actions ubuntu-24.04 hosted runner (CPU not stated) |
| **OS** | Linux (Ubuntu 24.04) |
| **Toolchain** | cargo build --release with default profile; rustc version not stated |
| **Measured** | 2026-11-03 |
| **Last commit** | 2026-12-05 |
| **Platforms** | All Rust targets; no_std, no heap allocation; MSRV 1.79 |
| **Install** | cargo add micromap |
| **Links** | [repository](https://github.com/yegor256/micromap) · [documentation](https://docs.rs/micromap) · [benchmark](https://github.com/yegor256/micromap#benchmark) |

## Verdict

In the author's table micromap is 5x to 32x faster than std's HashMap for maps of up to 16 slots, but the lead shrinks to 2.5x at 32 and HashMap is about 2x faster at 128. The gain comes from skipping hashing and allocation, so other linear maps (heapless::LinearMap, linear_map) match or beat it at several sizes, contradicting the 'faster than all others' headline, and single-shot runs on a shared CI runner swing enough to flip the 64-slot result between runs.

**Why tier B:** The author's table is first-party, with public code but single wall-clock timings on a GitHub-hosted runner and no CPU model or rustc version. An independent Criterion run by the competing small-map crate, on a named CPU against std's HashMap at seven sizes, reproduces the same pattern: micromap far ahead up to 16 keys, still ahead at 32, and behind from 64.

## Use it when

- Maps with a small, known upper bound on keys (roughly under 16-32), created and cleared often, for example per request or per node.
- no_std or allocation-free code that needs map semantics.

## Skip it when

- The number of keys is unbounded or can exceed the compile-time capacity: insert panics when the map is full.
- Maps grow past about 32-64 keys: lookups are O(n), and std HashMap was about 2x faster at 128 slots.
- You already use heapless::LinearMap or linear_map, which measured within noise of micromap.

## How it is fast

Map<K, V, N> is a length plus an inline array of N slots. A lookup compares the key against each occupied slot with PartialEq, with no hash function, and the map never allocates or grows. For a handful of keys a linear scan of one or two cache lines costs less than computing SipHash and probing a heap table, which is why other array-backed maps perform about the same.

## What it costs

- Capacity is a compile-time constant and the whole array lives inline, so a large N makes the value big to move or keep on the stack.
- Uses unsafe code around MaybeUninit slots; insert_unchecked is undefined behaviour when the map is full.
- Keys need only PartialEq, so there is no hashing and no HashDoS concern, but lookups are linear in the number of keys.

## Problems with the evidence

- First-party benchmark on a shared GitHub-hosted runner; each number is a single wall-clock timing, with no warm-up, repetitions or variance reported.
- Results move between runs: std HashMap at 64 slots was 0.79 (HashMap faster) in the August 2026 run and 1.36 in November, and heapless::LinearMap swings above and below 1.0 at neighbouring sizes.
- The 2-slot column times a map holding a single key, so its 31.64x mostly measures SipHash and HashMap overhead on one insert.
- Only u32 keys are measured; with larger keys or expensive PartialEq a linear scan costs more.
- An independent Criterion run in the README of the competing small-map crate (ihciah, AMD Ryzen 9 7950X, target-cpu=native, u8 keys, insert n keys then get each; its bench now depends on micromap 0.3) has the same shape as the author's table: micromap at 8.73, 24.99, 95.65 and 354.12 ns for 4, 8, 16 and 32 keys against 89.84, 176.52, 328.57 and 644.75 ns for std's HashMap (about 10x, 7.1x, 3.4x and 1.8x faster), but 1545.18 vs 1274.57 ns at 64 and 5269.52 vs 2551.81 ns at 128, where HashMap is 1.2x and 2.1x faster (ratios derived from page data).

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-10</summary>

> | | 2 | 4 | 8 | 16 | 32 | 64 | 128 |
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> | `std::collections::HashMap` | 31.64 | 15.84 | 5.09 | 5.16 | 2.51 | 1.36 | 0.48 |
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> | `rustc_hash::FxHashMap` | 29.65 | 12.26 | 3.67 | 3.15 | 1.07 | 0.56 | 0.21 |
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> | `heapless::LinearMap` | 1.01 | 1.79 | 0.68 | 1.20 | 0.98 | 1.07 | 0.88 |
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> | `linear_map::LinearMap` | 1.94 | 1.84 | 0.87 | 0.98 | 0.83 | 1.19 | 1.02 |
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> the numbers over 1.0 indicate a gain for `micromap::Map` (the baseline, 1.00),
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> The experiment [was performed][action] on 03-11-2026.
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> There were 1000000 repetitions.
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> and _all_ others.
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/README.md)

> | `std::collections::HashMap` | 32.69 | 16.30 | 5.23 | 4.06 | 1.54 | 0.79 | 0.67 |
>
> — [github.com/yegor256/micromap/blob/a96c7f13308b91e0988d981d7761606d8…](https://github.com/yegor256/micromap/blob/a96c7f13308b91e0988d981d7761606d88eef739/README.md)

> The experiment [was performed][action] on 03-08-2026.
>
> — [github.com/yegor256/micromap/blob/a96c7f13308b91e0988d981d7761606d8…](https://github.com/yegor256/micromap/blob/a96c7f13308b91e0988d981d7761606d88eef739/README.md)

> for i in 1..$capacity - 1 {
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/tests/benchmark.rs)

> let start = Instant::now();
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/tests/benchmark.rs)

> runs-on: ubuntu-24.04
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/.github/workflows/benchmark.yml)

> cargo build --release
>
> — [github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1…](https://github.com/yegor256/micromap/blob/db58347855d4f1046b303ef2769e1ade1148ed17/rebuild_benchmark.sh)

> %22labels%22%3A%5B4%2C8%2C16%2C32%2C64%2C96%2C128%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22micromap%22%2C%22data%22%3A%5B8.73%2C24.99%2C95.65%2C354.12%2C1545.18%2C3439.17%2C5269.52%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22std%20HashMap%22%2C%22data%22%3A%5B89.84%2C176.52%2C328.57%2C644.75%2C1274.57%2C1965.68%2C2551.81%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> > The lower the time(ns), the better the performance. You can find the benchmark source code in the `benches` folder. > > Benchmark with u8 key/value on AMD Ryzen 9 7950X.
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo bench --bench simple
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/benches/README.md)

> micromap = "0.3"
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/Cargo.toml)

</details>
