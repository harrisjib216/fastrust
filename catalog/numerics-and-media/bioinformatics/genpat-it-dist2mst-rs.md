# dist2mst-rs (minimum spanning trees from distance matrices)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Bioinformatics formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust rewrite of the Python/Numba dist2mst that builds minimum spanning trees from distance matrices 65-912x faster, mostly by fixing an O(V^3) loop.

| | |
|---|---|
| **Beats** | dist2mst, the same group's Python + Numba tool |
| **Claimed result** | ~900x speedup; 1,000 x 1,000: 0.26s vs 0.004s (65x); 5,000 x 5,000: 2m 53s vs 0.19s (912x); 20,000 x 20,000 in 3.4s |
| **Workload** | Building a minimum spanning tree from a symmetric TSV distance matrix |
| **Metric** | Wall time |
| **Hardware** | 4x Intel Xeon Gold 6252N @ 2.30GHz (192 threads) |
| **OS** | Linux x86_64 |
| **Last commit** | 2026-04-15 |
| **Platforms** | Linux (Bioconda, Docker), static binary |
| **Install** | conda install -c bioconda dist2mst-rs |
| **Links** | [repository](https://github.com/genpat-it/dist2mst-rs) · [benchmark](https://github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a125734b9db022/README.md) |

## Verdict

The table gives 0.26 s vs 0.004 s on a 1,000-sample matrix and 2m 53s vs 0.19 s on 5,000 (65x and 912x). The README itself attributes the bulk to replacing an O(V^3) Prim's loop with the O(V^2) min_dist version, so the ~900x is an algorithmic fix that a Python rewrite could largely match, not a language effect.

**Why tier C:** First-party table with the machine named; no benchmark script, repeat counts or versions.

## Use it when

- You build MSTs from cgMLST or SNP distance matrices with thousands of samples

## Skip it when

- Small matrices where the Python tool already returns in under a second

## How it is fast

O(V^2) Prim's with a min_dist array instead of scanning all pairs each step, a flat row-major matrix, memory-mapped and rayon-parallel TSV parsing.

## Problems with the evidence

- Most of the gain comes from an algorithmic fix, not Rust
- The 20,000-sample Python time is an estimate, not a measurement
- Rust run used a 192-thread machine for parallel parsing

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Rust rewrite of [dist2mst](https://github.com/genpat-it/dist2mst) with **~900x speedup**.
>
> — [github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a12…](https://github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a125734b9db022/README.md)

> | 1,000 x 1,000 | 0.26s | **0.004s** | 65x | | 5,000 x 5,000 | 2m 53s | **0.19s** | 912x | | 20,000 x 20,000 | hours* | **3.4s** | - |
>
> — [github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a12…](https://github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a125734b9db022/README.md)

> **System:** 4x Intel Xeon Gold 6252N @ 2.30GHz (192 threads), Linux x86_64
>
> — [github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a12…](https://github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a125734b9db022/README.md)

> 1. **O(V²) Prim's with min_dist array** — the Python version runs O(V³) by scanning all (unused, used) pairs each step.
>
> — [github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a12…](https://github.com/genpat-it/dist2mst-rs/blob/43f5f9dda637707edbbcdc5b27a125734b9db022/README.md)

</details>
