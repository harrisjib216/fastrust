# winner_tree (tournament tree for k-way merge, against BinaryHeap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Fixed-capacity tournament tree extracted from GreptimeDB that beat BinaryHeap in all 32 k-way merge configurations measured: 1.6x-2.5x with interleaved streams, 1.02x-1.49x with clustered ones.

| | |
|---|---|
| **Beats** | std::collections::BinaryHeap with Reverse keys and its peek_mut repair path, the usual structure for a k-way merge in Rust |
| **Claimed result** | 4,096 winner updates, Criterion medians in microseconds, WinnerTree vs BinaryHeap: interleaved, 16-byte keys, fan-in 512: 102.599 vs 256.699 (2.502x); interleaved, 16-byte keys, fan-in 8: 38.799 vs 82.736 (2.132x); clustered, 16-byte keys, fan-in 8: 29.712 vs 41.693 (1.403x); clustered, 64-byte keys, fan-in 512: 55.217 vs 56.301 (1.020x); geometric mean 1.993x interleaved, 1.242x clustered, 1.574x overall |
| **Workload** | k-way merge of binary keys (16-1,024 bytes, shared prefix, rank in the last 8 bytes) at fan-ins of 8, 32, 128 and 512, with interleaved and clustered stream distributions; 4,096 observable winner updates per iteration |
| **Metric** | time per 4,096 winner updates (Criterion median, µs) |
| **Hardware** | AMD Ryzen 9 9950X3D, boost enabled, no CPU pinning |
| **Toolchain** | cargo bench --bench merge (Criterion); rustc version not stated |
| **Measured** | 2026-09-07 |
| **Last commit** | 2026-09-07 |
| **Platforms** | Any Rust target; standard library only, no dependencies |
| **Install** | cargo add winner_tree |
| **Links** | [repository](https://github.com/v0y4g3r/winner-tree) · [documentation](https://docs.rs/winner_tree) · [benchmark](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md) |

## Verdict

In a 32-configuration k-way merge benchmark on a Ryzen 9 9950X3D, WinnerTree was faster than BinaryHeap in every case: 1.6x-2.5x when the winner moves to another stream on every step (geomean 1.993x) and 1.02x-1.49x when streams have runs of consecutive keys (geomean 1.242x). The win is specific to fixed fan-in merges; insertion is O(capacity).

**Why tier C:** First-party Criterion benchmark (benches/merge.rs) with an independent oracle checking results, a stated CPU and date, and 95% confidence intervals, but no rustc version or build flags, CPU boost on and no pinning.

## Use it when

- Merging a fixed set of sorted streams (SST or run merges, external sort) where the current winner is repeatedly advanced
- Keys are expensive to compare (long byte strings with shared prefixes), where fewer comparisons matter most

## Skip it when

- The number of entries grows dynamically or insertions are frequent: insertion is O(capacity) and the README recommends BinaryHeap there
- You need a general priority queue with arbitrary pushes and pops

## How it is fast

Each internal node caches the winner of its subtree, so advancing the winner replays only its leaf-to-root path with one comparison per level, where a binary heap's sift-down compares against both children at each level. When the next key from the same stream still beats the cached runner-up, the replay is skipped entirely, which is the clustered case.

## What it costs

- Fixed capacity allocated up front; push panics when full
- Callers must call replay_winner after mutating the winner, or ordering breaks

## Problems with the evidence

- One machine with boost on and no pinning; the README says the figures are not cross-platform guarantees
- Gains at large fan-in with clustered keys are within a few percent (1.020x-1.057x)
- A small 0.1 crate with one release, from September 2026

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> The following results were collected on 2026-09-07 on an AMD Ryzen 9 9950X3D with CPU boost enabled and without CPU pinning.
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> Each benchmark iteration performs 4,096 observable winner updates
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> | clustered | 16 | 8 | 29.712 [29.667, 29.747] | 41.693 [41.609, 41.776] | 1.403x |
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> | clustered | 64 | 512 | 55.217 [54.982, 55.586] | 56.301 [56.000, 56.559] | 1.020x |
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> | interleaved | 16 | 8 | 38.799 [38.753, 38.862] | 82.736 [82.643, 82.834] | 2.132x |
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> | interleaved | 16 | 512 | 102.599 [102.347, 103.775] | 256.699 [256.138, 257.046] | 2.502x |
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> Across all key lengths and fan-ins, the geometric-mean speedup was 1.993x for `interleaved`, 1.242x for `clustered`, and 1.574x overall. `WinnerTree` had the lower median in all 32 paired configurations.
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> Insertion searches for a free stable slot and is therefore `O(capacity)` in addition to the `O(log capacity)` replay.
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

> The implementation was extracted from the tournament tree introduced in [GreptimeDB PR #8989](https://github.com/GreptimeTeam/greptimedb/pull/8989).
>
> — [github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd1…](https://github.com/v0y4g3r/winner-tree/blob/6cb461d36b199710c8d23b23fe69dd18d34c23e9/README.md)

</details>
