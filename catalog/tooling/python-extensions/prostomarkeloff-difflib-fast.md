# difflib-fast (exact difflib ratio in Rust, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings, optional Metal GPU path)` · `MIT` · 🟢 active

> Exact difflib SequenceMatcher ratio via a suffix automaton in Rust; hundreds of times faster per call than pure-Python difflib on long code, with the 8,541x headline from 12 cores plus pruning.

| | |
|---|---|
| **Beats** | Python's stdlib difflib.SequenceMatcher(None, a, b, autojunk=False).ratio() (pure Python) |
| **Claimed result** | README, from Python on 12 cores: ratio(a, b) one call 2.4k pairs/s, 104x; ratio(pairs) batch 15k pairs/s, 628x; cluster_canonicals 199k pairs/s, 8,541x ('23 pairs/s → 199,000 pairs/s'). benchmarks.md vs stdlib difflib (autojunk=False): 245-1,069x single-threaded (sympy 24 vs 25,660 pairs/s; transformers 15 vs 3,670), 1,596-6,565x on 12 threads. |
| **Workload** | Exact Ratcliff-Obershelp ratio between pairs of AST-canonicalized top-level function bodies (about 1,100-2,100 characters) from mypy, django, Home Assistant, sympy and transformers; clustering at threshold 0.5 |
| **Metric** | Pairs scored per second |
| **Hardware** | Apple M3 Pro (6 performance + 6 efficiency cores) |
| **OS** | macOS |
| **Measured** | 2026-05 |
| **Last commit** | 2026-11-06 |
| **Platforms** | CPython 3.9+ (abi3 wheels for Linux, macOS, Windows); Rust crate |
| **Install** | pip install difflib-fast |
| **Links** | [repository](https://github.com/prostomarkeloff/difflib-fast) · [documentation](https://docs.rs/difflib-fast) · [benchmark](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/benchmarks.md) |

## Verdict

Single-threaded and computing the same exact ratio, the Rust benchmark measures 245-1,069x over pure-Python SequenceMatcher on long canonicalized function bodies, and the Python table shows 104x per call; on that workload the per-call speedup holds. The 8,541x headline is something else: cluster_canonicals runs on 12 cores and prunes most pairs with length and quick_ratio filters plus a threshold early exit, against Python computing every ratio in full. The baseline is also difflib with autojunk=False; difflib's default autojunk=True is faster on strings over 200 characters, though it returns different numbers.

**Why tier C:** First-party Rust and Python harnesses in the repository on a stated Apple M3 Pro, but no Python or rustc versions; the README's Python headline table has no committed output.

## Use it when

- Duplicate or clone detection over source code, logs or other long repetitive strings where you need difflib's exact ratio
- Scoring large batches of pairs from Python on many cores

## Skip it when

- Short strings, where difflib is already quick and the call overhead dominates
- You can accept autojunk=True results or a different metric (RapidFuzz's Indel ratio is faster still)

## How it is fast

difflib finds each longest matching block by rescanning every occurrence of each character, which goes quadratic on long small-alphabet text; difflib-fast finds it with a suffix automaton in linear time and reproduces difflib's tie-breaks. The batch and clustering APIs run on rayon with the GIL released, and clustering skips pairs that length and quick_ratio bounds rule out.

## What it costs

- Binary wheel dependency
- Only the ratio and clustering; no get_opcodes or diff output

## Problems with the evidence

- The 8,541x compares a 12-thread, threshold-pruned clustering run with pure Python scoring every pair
- Baseline uses autojunk=False, not difflib's default
- Measured on one Apple M3 Pro with no Python or rustc version stated; the workload is canonicalized code chosen because difflib degrades on it

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | `ratio(a, b)` — one call | 2.4k pairs/s | **104×** |
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/README.md)

> | `ratio(pairs)` — batch, all cores | 15k pairs/s | **628×** |
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/README.md)

> | `cluster_canonicals(corpus)` — the real workload | 199k pairs/s | **8,541×** |
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/README.md)

> *23 pairs/s → 199,000 pairs/s on the same task.
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/README.md)

> The original — `difflib.SequenceMatcher(None, a, b, autojunk=False).ratio()`, pure Python.
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/benchmarks.md)

> | sympy | 24 | 25,660 | 157,563 | **1,069×** | **6,565×** |
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/benchmarks.md)

> | transformers | 15 | 3,670 | 23,939 | 245× | 1,596× |
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/benchmarks.md)

> - **Machine:** Apple M3 Pro — 6 performance + 6 efficiency cores, no SMT (12 logical), macOS.
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/benchmarks.md)

> (length-block + `quick_ratio` filter + threshold-aware RO), rayon-parallel.
>
> — [github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf5317…](https://github.com/prostomarkeloff/difflib-fast/blob/12188fa0f954a728cf531720f058ae095db69623/benchmarks.md)

</details>
