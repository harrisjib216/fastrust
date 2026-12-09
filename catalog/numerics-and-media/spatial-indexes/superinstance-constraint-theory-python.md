# Constraint Theory Python (snap 2D vectors to exact Pythagorean points, PyPI: constraint-theory)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Spatial indexes](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> A Rust unit-circle snapping library whose flat '20x faster than scipy KDTree' table is approximate and has no benchmark code behind it.

| | |
|---|---|
| **Beats** | scipy.spatial.KDTree (figures given approximately, no harness) |
| **Claimed result** | '20x' vs scipy.spatial.KDTree: single snap ~100 ns vs ~2 μs; batch 1,000 ~74 μs vs ~1.5 ms; batch 10,000 ~740 μs vs ~15 ms (none measured in the repo) |
| **Workload** | Snap 2D points to the nearest exact Pythagorean point on the unit circle |
| **Metric** | time per snap or batch |
| **Hardware** | Apple M1 Max (ONBOARDING.md; Rust side only) |
| **Last commit** | 2026-05-21 |
| **Platforms** | CPython wheels |
| **Install** | pip install constraint-theory |
| **Links** | [repository](https://github.com/SuperInstance/constraint-theory-python) · [documentation](https://pypi.org/project/constraint-theory/) · [benchmark](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/README.md) |

## Verdict

The README's 'Performance Comparison' table gives every row as '**20x**' over scipy.spatial.KDTree, but each figure is approximate ('~100 ns' vs '~2 μs', '~74 μs' vs '~1.5 ms', '~740 μs' vs '~15 ms'). The scipy column is simply 20 times the Rust column, and the repository has no benchmark script and no scipy timing code. ONBOARDING.md gives the same Rust-side figures for an Apple M1 Max with no baseline at all. It also says batch operations are '2-5x faster than individual snaps', yet ~100 ns per single snap against ~74 μs per 1,000 is only about 1.35x (derived from page data). The scipy setup (number of reference points, single or batched query) is not stated.

**Why tier D:** First-party, approximate round figures; no published script for either side.

## Use it when

- You need deterministic snapping of 2D directions to exact rational points

## Skip it when

- You need a general nearest-neighbour index (use scipy.spatial.cKDTree or a spatial index crate)

## How it is fast

Queries a KD-tree built in Rust over precomputed Pythagorean triples, without Python per-point overhead.

## What it costs

- Only snaps to a fixed set of points on the unit circle

## Problems with the evidence

- Speedups are approximate and unmeasured in the repo
- Single vs batch figures contradict the '2-5x' batching claim

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Operation | Constraint Theory | scipy.spatial.KDTree | Speedup |
>
> — [github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c9…](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/README.md)

> | Single snap | ~100 ns | ~2 μs | **20x** |
>
> — [github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c9…](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/README.md)

> | Batch 1,000 | ~74 μs | ~1.5 ms | **20x** |
>
> — [github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c9…](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/README.md)

> | Batch 10,000 | ~740 μs | ~15 ms | **20x** |
>
> — [github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c9…](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/README.md)

> ### Benchmarks (Apple M1 Max)
>
> — [github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c9…](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/ONBOARDING.md)

> 2. **Use batch operations** - 2-5x faster than individual snaps
>
> — [github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c9…](https://github.com/SuperInstance/constraint-theory-python/blob/518cf8e877c923bf852ea0451a83e605164c3ddf/ONBOARDING.md)

</details>
