# skimtoken (statistical token-count estimator in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3 bindings)` · `MIT` · 🟡 stale

> Rust token-count estimator for Python that starts in milliseconds but, in its own benchmark, counts slightly slower than exact tiktoken at a 15% average error.

| | |
|---|---|
| **Beats** | tiktoken with the o200k_base encoding (exact token counts) |
| **Claimed result** | '421x faster startup' (Init Time 1.005490 s vs 0.002389 s) and '65x less memory'; Exec Time 6.689203 s (tiktoken) vs 6.911931 s (skimtoken), ratio 1.033x slower; Total Time 7.694694 s vs 6.914320 s (0.899x); Mean Error Rate 15.11% |
| **Workload** | Counting tokens for 100,726 CC-100 multilingual samples (13 million characters) with the multilingual-simple estimator, against exact tiktoken o200k_base encoding |
| **Metric** | Initialization and execution time (s); tracemalloc peak memory (MB); error rate |
| **Measured** | 2025-07-07 |
| **Last commit** | 2025-07-08 |
| **Platforms** | CPython 3.9+ wheels; Rust crate |
| **Install** | pip install skimtoken |
| **Links** | [repository](https://github.com/masaishi/skimtoken) · [documentation](https://pypi.org/project/skimtoken/) · [benchmark](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md) |

## Verdict

skimtoken bills itself as fast, but on the author's 100,726-sample benchmark its estimate took 6.91 s against 6.69 s for an exact tiktoken encode, so it is slightly slower per call while being wrong by 15.11% on average. Its only speed win is start-up: tiktoken's one-time import and encoding load (1.005 s) against 2.4 ms. The memory figures come from tracemalloc, which sees only Python-level allocations and misses memory held natively by either library.

**Why tier C:** First-party benchmark script in the repository (scripts/benchmark.py) on the CC-100 dataset, but no hardware or versions stated.

## Use it when

- Short-lived processes or memory-capped serverless functions where tiktoken's one-time vocabulary load dominates
- Rough pre-screening where overestimates are acceptable

## Skip it when

- Anything that needs exact counts (context limits, billing, chunking)
- Long-running services, where tiktoken's start-up is paid once and its counting is as fast or faster

## How it is fast

It skips loading a BPE vocabulary and estimates the count from character-class statistics with fitted coefficients, so import is near-instant and memory small; per-text work is still a pass over the string, which ends up no cheaper than tiktoken's native encoder.

## What it costs

- About 15% average error against exact counts
- Coefficients fitted to one dataset and one encoding

## Problems with the evidence

- Steady-state counting is 1.033x slower than exact tiktoken in the published run
- Memory figures come from tracemalloc, which does not see native allocations
- No hardware stated; project marked early beta and not updated since July 2025

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> - ✅ **65x less memory** (0.92MB vs 59.6MB) - ✅ **421x faster startup** (2.389ms vs 1,005ms) - ❌ **1.03x slowwer execute time** (6.689s vs 6.912s) for Multilingual single method - ❌ Trade-off: ~15.11% error rate vs exact counts
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md)

> │ Init Time    │ 1.005490 s │ 0.002389 s │ 0.002x │
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md)

> │ Exec Time    │ 6.689203 s │ 6.911931 s │ 1.033x │
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md)

> │ Total Time   │ 7.694694 s │ 6.914320 s │ 0.899x │
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md)

> Total Samples: 100,726
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md)

> Mean Error Rate: 15.11%
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/README.md)

> enc = tiktoken.get_encoding("o200k_base")
>
> — [github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7a…](https://github.com/masaishi/skimtoken/blob/96f9b31e64cde5dd42596dc815acde7ac0ca9599/scripts/benchmark.py)

</details>
