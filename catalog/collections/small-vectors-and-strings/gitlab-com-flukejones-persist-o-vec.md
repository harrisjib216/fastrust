# persist-o-vec (Vec with stable indices and memory locations)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> Slot-stable Vec alternative whose only benchmark win over Vec compares slot removal with Vec::remove's element shifting; Vec iterates 4.3x faster.

| | |
|---|---|
| **Beats** | std Vec |
| **Claimed result** | pst_remove_and_push 51 ns/iter vs vec_remove_and_push 22,673 ns/iter (Vec::remove shifting); pst_iter 19,105 vs vec_iter 4,476 ns/iter; pst_populate_to_capacity 65,173 (fast path 42,507) vs vec 18,886 ns/iter |
| **Workload** | Iterate, populate to capacity, and remove ten elements then push from a container of Velocity structs |
| **Metric** | Time per iteration (libtest bench) |
| **Toolchain** | nightly (libtest #[bench] via bencher-style harness) |
| **Measured** | 2020 |
| **Last commit** | 2020-07-11 |
| **Platforms** | Any Rust target |
| **Install** | cargo add persist-o-vec |
| **Links** | [repository](https://gitlab.com/flukejones/persist-o-vec) · [documentation](https://docs.rs/persist-o-vec) · [benchmark](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/README.md) |

## Verdict

The only win over Vec in the README is remove-and-push: 51 ns against 22,673 ns. But the Vec benchmark calls Vec::remove, which shifts every later element, while Persist only marks a slot empty, so it compares O(1) slot vacating with O(n) shifting. Swap_remove or a Vec<Option<T>> would be the fair baseline. On everything comparable Vec is faster: iteration 4,476 ns against 19,105 ns (4.3x) and populating to capacity 18,886 ns against 42,507-65,173 ns. The author warns the numbers 'should be taken lightly', and the crate has been untouched since July 2020.

**Why tier C:** First-party libtest output with the benchmark code in the repository; no hardware or toolchain stated.

## Use it when

- You need stable element addresses with O(1) removal and reuse in a fixed-capacity buffer

## Skip it when

- Iteration speed matters: Vec was 4.3x faster
- You can use slab, slotmap or stable-vec, which are maintained

## How it is fast

Removal marks a slot as free in a fixed-capacity buffer instead of moving later elements, and a free list lets push reuse slots; nothing is reallocated, so pointers stay valid.

## What it costs

- At least 24 extra bytes per entry
- Fixed capacity; iteration order is not insertion order

## Problems with the evidence

- Vec baseline uses Vec::remove (O(n)) rather than swap_remove or Option slots
- Author says the benchmarks should be taken lightly
- No hardware or toolchain

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> test pst_iter                      ... bench:      19,105 ns/iter (+/- 798)
>
> — [gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527…](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/README.md)

> test pst_populate_to_capacity      ... bench:      65,173 ns/iter (+/- 2,484) test pst_populate_to_capacity_fast ... bench:      42,507 ns/iter (+/- 2,122) test pst_remove_and_push           ... bench:          51 ns/iter (+/- 7) test vec_iter                      ... bench:       4,476 ns/iter (+/- 253)
>
> — [gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527…](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/README.md)

> test vec_populate_to_capacity      ... bench:      18,886 ns/iter (+/- 1,143) test vec_remove_and_push           ... bench:      22,673 ns/iter (+/- 1,244)
>
> — [gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527…](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/README.md)

> The benchmarks above should be  taken lightly although they did help with some optimizations.
>
> — [gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527…](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/README.md)

> let x = vec.remove(10);
>
> — [gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527…](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/benches/bench.rs)

> The space use is at least 24 extra bytes per entry.
>
> — [gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527…](https://gitlab.com/flukejones/persist-o-vec/-/raw/0fca83aeb1e1c8b93ce495527da1dabab7e67ed3/README.md)

</details>
