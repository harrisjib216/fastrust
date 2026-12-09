# RustyGraph (visibility graphs from time series, against ts2vg)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 bindings)` · `MIT` · 🟢 active

> Visibility-graph library for time series with Python bindings: about 5-13x faster than ts2vg on one thread, 10-50x with all cores.

| | |
|---|---|
| **Beats** | ts2vg 1.2.4, the Cython visibility-graph package for Python, timed on build() only |
| **Claimed result** | Apple M4, ts2vg vs RustyGraph 1 thread vs 10 threads: NVG white noise, 1,000,000 points 244 ms vs 49 ms (4.9×) vs 23 ms (10.5×); random walk 5.81 s vs 1.03 s (5.7×) vs 0.24 s (24.7×); monotone worst case at 50,000 points 3.04 s vs 457 ms (6.7×) vs 102 ms (30.5×); HVG white noise 139 ms vs 10.8 ms (12.9×); 10k windows of 23 points 95 ms vs 7.1 ms (13.4×) vs 2.1 ms (52×) |
| **Workload** | Natural and horizontal visibility graphs of seeded white-noise, random-walk, sine-plus-noise and monotone series (1K-1M points), and 10,000 windows of 23 points, called from Python |
| **Metric** | wall time (best of 3-5 runs) |
| **Hardware** | Apple M4 (10 cores) |
| **OS** | macOS |
| **Last commit** | 2026-09-30 |
| **Platforms** | Python wheels and a Rust crate; SIMD on x86_64 AVX2 and ARM64 NEON |
| **Install** | pip install pyrustygraph (import rustygraph), or cargo add rustygraph |
| **Links** | [repository](https://github.com/paulmagos/rustygraph) · [documentation](https://docs.rs/rustygraph) · [benchmark](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/README.md) |

## Verdict

On one thread RustyGraph built natural visibility graphs of 1M-point series 4.9-5.7x faster than ts2vg and horizontal visibility graphs 12.9x faster, with identical output apart from a few edges ts2vg drops; the 10-30x figures add rayon on 10 cores, which ts2vg does not use, so the single-thread column is the fair one.

**Why tier A:** First-party, but the comparison script is in the repository, seeds its data, pins the ts2vg version and the Apple M4 is named; output is checked against ts2vg. No rustc version is given, and the script takes the best of 3 runs (not 5) at 1M points.

## Use it when

- Building visibility graphs from long series or many short windows in Python
- You want exact edges (ts2vg drops a few that exact arithmetic confirms)

## Skip it when

- Small one-off series, where both libraries finish in well under a millisecond

## How it is fast

Natural visibility uses a divide-and-conquer on the maximum without recursion: monotone stacks find each point's segment in O(n), each point scans only its own segment so every edge is found once, scans run in parallel without synchronisation, and slopes are compared by cross-multiplication instead of division; horizontal visibility is a single O(n) monotone stack.

## What it costs

- A compiled extension instead of ts2vg's long-established package

## Problems with the evidence

- The headline 10-52x figures use 10 threads against single-threaded ts2vg
- One machine (Apple M4); no rustc version
- Best-of-N timing, 3 runs at 1M points

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Measured against [ts2vg](https://github.com/CarlosBergillos/ts2vg) 1.2.4 on an Apple M4 (10 cores), using `scripts/benchmark_vs_ts2vg.py`. Times are best of 5; ts2vg is timed on `build()` only. Output is identical, except that ts2vg drops a few edges that exact arithmetic confirms are visible.
>
> — [github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680…](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/README.md)

> | NVG, white noise | 1,000,000 | 244 ms | 49 ms (**4.9×**) | 23 ms (**10.5×**) | | NVG, random walk | 1,000,000 | 5.81 s | 1.03 s (**5.7×**) | 0.24 s (**24.7×**) |
>
> — [github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680…](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/README.md)

> | NVG, monotone (worst case) | 50,000 | 3.04 s | 457 ms (**6.7×**) | 102 ms (**30.5×**) |
>
> — [github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680…](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/README.md)

> | HVG, white noise | 1,000,000 | 139 ms | 10.8 ms (**12.9×**) | — | | NVG, 10k windows of 23, `natural_visibility_batch` | 23 × 10k | 95 ms | 7.1 ms (**13.4×**) | 2.1 ms (**52×**) |
>
> — [github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680…](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/README.md)

> Every edge is found exactly once, from its taller endpoint, and the scans are independent, so large series run in parallel with no synchronisation.
>
> — [github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680…](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/README.md)

> r = 3 if n >= 1_000_000 else R
>
> — [github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680…](https://github.com/paulmagos/rustygraph/blob/16ffd1ebed2e7b3dfa46b99c86a680ef3e627db5/scripts/benchmark_vs_ts2vg.py)

</details>
