# crossbeam-arccell (epoch-based updatable Arc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Locks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Read-mostly updatable Arc on crossbeam-epoch: loads 3x faster than std RwLock uncontended, updates 18x slower, and every release is yanked.

| | |
|---|---|
| **Beats** | std::sync::RwLock (and parking_lot's RwLock, std Arc clone) |
| **Claimed result** | Uncontended: cb_arc_load 9 ns vs std rwlock_load 26 ns, parking_lot 16 ns, Arc load 11 ns; cb_arc_update 456 ns vs std rwlock_update 25 ns and parking_lot 9 ns (update_no_reclaim 74 ns) |
| **Workload** | Single-threaded load and update of a shared value through ArcCell, std RwLock, parking_lot RwLock and std Arc |
| **Metric** | ns/iter (libtest bench) |
| **Toolchain** | nightly libtest #[bench] |
| **Measured** | 2018-08 |
| **Last commit** | 2018-08-07 |
| **Platforms** | Any |
| **Install** | Not installable: every crates.io version is yanked |
| **Links** | [repository](https://github.com/k3d3/crossbeam-arccell) · [documentation](https://docs.rs/crossbeam-arccell) · [benchmark](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md) |

## Verdict

Uncontended loads took 9 ns against 26 ns for std's RwLock and 16 ns for parking_lot's, but updates took 456 ns against 25 ns and 9 ns, and there are no contended numbers although contention is what the design is for. All published versions are now yanked.

**Why tier C:** First-party libtest benchmarks in the repo, single-threaded only; machine and toolchain not stated.

## Use it when

- You need a read-mostly shared value with very cheap uncontended loads and rare writes; take the pattern from a maintained crate such as arc-swap

## Skip it when

- Any new code: all versions are yanked
- Write-heavy state: updates cost hundreds of ns and may re-run the closure

## How it is fast

A load is an epoch pin plus one atomic pointer read, with no lock word to write; updates clone the value, compare-and-swap the pointer and defer freeing the old one to epoch reclamation.

## What it costs

- Writes clone the whole value and can retry
- Reclamation is deferred, or manual with the _no_reclaim methods

## Problems with the evidence

- No contended benchmarks despite the design targeting contended reads
- 2018 numbers on an unstated machine

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> test cb_arc_load              ... bench:           9 ns/iter (+/- 0)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test cb_arc_update            ... bench:         456 ns/iter (+/- 4)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test cb_arc_update_no_reclaim ... bench:          74 ns/iter (+/- 0)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test arc_load                 ... bench:          11 ns/iter (+/- 0)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test rwlock_load              ... bench:          26 ns/iter (+/- 0)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test rwlock_update            ... bench:          25 ns/iter (+/- 0)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test pl_rwlock_load           ... bench:          16 ns/iter (+/- 1)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> test pl_rwlock_update         ... bench:           9 ns/iter (+/- 0)
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

> Note that these benchmarks exist without any contention.
>
> — [github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef15…](https://github.com/k3d3/crossbeam-arccell/blob/1630c621525dd8cd55e40451ef157b97adc3f5d7/README.md)

</details>
