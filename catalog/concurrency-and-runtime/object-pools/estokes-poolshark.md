# poolshark (thread-local and global object pools)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Object pools that hand back cleared Vec, String and HashMap allocations; the thread-local pool was up to 6.7x faster than allocating fresh in its report.

| | |
|---|---|
| **Beats** | Allocating a fresh Vec, String or HashMap each time through the system allocator |
| **Claimed result** | Mean time to take a container, fill it and drop it. Vec of 1: fresh 17.161 ns, local pool 9.7427 ns, global pool 26.630 ns. Vec of 10: 113.89 ns vs local 16.885 ns. Vec of 100: 366.00 ns, 90.792 ns, 85.692 ns. String of 100: 323.03 ns vs local 219.80 ns. HashMap of 1: 30.061 ns, 26.811 ns, 58.547 ns. HashMap of 100: 2.6244 µs, 1.0585 µs, 1.0822 µs. Local pools are 1.1x to 6.7x faster in these cases; the global pool is 1.95x slower for a one-entry HashMap (derived from page data). |
| **Workload** | Criterion pooling bench: each iteration takes a Vec<u64>, String or HashMap<u64, u64> (fresh, from the thread-local pool, or from a global pool), inserts 1 to 100 items and drops it |
| **Metric** | mean time per take-fill-drop cycle |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add poolshark |
| **Links** | [repository](https://github.com/estokes/poolshark) · [documentation](https://docs.rs/poolshark) · [benchmark](https://estokes.github.io/poolshark/report/index.html) |

## Verdict

In the published Criterion report the thread-local pool beat a fresh allocation in 35 of the 36 container-and-size cases, by up to 6.7x for a 10-element Vec, and the global pool was faster in 31 of 36, as the README says (derived from page data). The exceptions are small: for single-item containers the global pool was 1.55x to 1.95x slower than allocating, which is further from "close" than the README suggests (derived from page data).

**Why tier C:** Criterion reports published from the repository's own bench, with the bench code public, but no CPU, OS, allocator, rustc version or date stated; first-party.

## Use it when

- Hot loops repeatedly build and drop collections of similar size
- Producer threads allocate buffers that consumer threads drop (global pools)
- You want allocation behavior that depends less on the platform allocator

## Skip it when

- Containers hold one or two items and cross threads: the global pool was slower than a fresh allocation
- Memory held by idle pooled containers matters more than allocation time

## How it is fast

When a pooled container is dropped it is cleared and returned to a pool with its capacity intact, so the next take reuses the buffer instead of calling the allocator and growing again. Local pools are thread-local and need almost no atomics; global pools use lock-free queues so objects return to their origin pool whichever thread drops them.

## What it costs

- Pooled containers keep their capacity, so memory is held until pools are trimmed
- Global pools cost atomics on every take and return

## Problems with the evidence

- No machine, allocator or toolchain is named for the published report
- The fresh-allocation baseline grows each Vec from empty, so part of the measured win is reused capacity that Vec::with_capacity would also give

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> **Performance**: Will usually be faster than malloc/free. In cases where it isn't, it's usually close.
>
> — [github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0…](https://github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0e44bb12/README.md)

> - **It's fast**: View the [benchmarks](https://estokes.github.io/poolshark/report/index.html)
>
> — [github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0…](https://github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0e44bb12/README.md)

> When dropped, the HashMap is cleared and returned to the pool
>
> — [github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0…](https://github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0e44bb12/README.md)

> let mut v = Vec::new();                 for i in 0..size {                     v.push(black_box(i));
>
> — [github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0…](https://github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0e44bb12/benches/pooling.rs)

> let mut v: LPooled<Vec<u64>> = LPooled::take();
>
> — [github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0…](https://github.com/estokes/poolshark/blob/1f75d68e354410b5b7225b3cfebee3af0e44bb12/benches/pooling.rs)

> Mean 113.42 ns 113.89 ns 114.57 ns
>
> — [estokes.github.io/poolshark/vec/standard/10/report/index.html](https://estokes.github.io/poolshark/vec/standard/10/report/index.html)

> Mean 16.751 ns 16.885 ns 17.055 ns
>
> — [estokes.github.io/poolshark/vec/local_pooled/10/report/index.html](https://estokes.github.io/poolshark/vec/local_pooled/10/report/index.html)

> Mean 17.099 ns 17.161 ns 17.238 ns
>
> — [estokes.github.io/poolshark/vec/standard/1/report/index.html](https://estokes.github.io/poolshark/vec/standard/1/report/index.html)

> Mean 9.7048 ns 9.7427 ns 9.7902 ns
>
> — [estokes.github.io/poolshark/vec/local_pooled/1/report/index.html](https://estokes.github.io/poolshark/vec/local_pooled/1/report/index.html)

> Mean 26.583 ns 26.630 ns 26.696 ns
>
> — [estokes.github.io/poolshark/vec/global_pooled/1/report/index.html](https://estokes.github.io/poolshark/vec/global_pooled/1/report/index.html)

> Mean 364.65 ns 366.00 ns 367.55 ns
>
> — [estokes.github.io/poolshark/vec/standard/100/report/index.html](https://estokes.github.io/poolshark/vec/standard/100/report/index.html)

> Mean 90.622 ns 90.792 ns 91.002 ns
>
> — [estokes.github.io/poolshark/vec/local_pooled/100/report/index.html](https://estokes.github.io/poolshark/vec/local_pooled/100/report/index.html)

> Mean 85.382 ns 85.692 ns 86.100 ns
>
> — [estokes.github.io/poolshark/vec/global_pooled/100/report/index.html](https://estokes.github.io/poolshark/vec/global_pooled/100/report/index.html)

> Mean 320.36 ns 323.03 ns 326.73 ns
>
> — [estokes.github.io/poolshark/string/standard/100/report/index.html](https://estokes.github.io/poolshark/string/standard/100/report/index.html)

> Mean 219.02 ns 219.80 ns 220.66 ns
>
> — [estokes.github.io/poolshark/string/local_pooled/100/report/index.html](https://estokes.github.io/poolshark/string/local_pooled/100/report/index.html)

> Mean 29.973 ns 30.061 ns 30.167 ns
>
> — [estokes.github.io/poolshark/hashmap/standard/1/report/index.html](https://estokes.github.io/poolshark/hashmap/standard/1/report/index.html)

> Mean 26.659 ns 26.811 ns 27.006 ns
>
> — [estokes.github.io/poolshark/hashmap/local_pooled/1/report/index.html](https://estokes.github.io/poolshark/hashmap/local_pooled/1/report/index.html)

> Mean 58.440 ns 58.547 ns 58.685 ns
>
> — [estokes.github.io/poolshark/hashmap/global_pooled/1/report/index.html](https://estokes.github.io/poolshark/hashmap/global_pooled/1/report/index.html)

> Mean 2.6182 µs 2.6244 µs 2.6319 µs
>
> — [estokes.github.io/poolshark/hashmap/standard/100/report/index.html](https://estokes.github.io/poolshark/hashmap/standard/100/report/index.html)

> Mean 1.0555 µs 1.0585 µs 1.0619 µs
>
> — [estokes.github.io/poolshark/hashmap/local_pooled/100/report/index.html](https://estokes.github.io/poolshark/hashmap/local_pooled/100/report/index.html)

> Mean 1.0734 µs 1.0822 µs 1.0949 µs
>
> — [estokes.github.io/poolshark/hashmap/global_pooled/100/report/index.…](https://estokes.github.io/poolshark/hashmap/global_pooled/100/report/index.html)

</details>
