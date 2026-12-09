# hypothesis-fast (Hypothesis property-testing engine reimplemented in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MPL-2.0` · 🟢 active

> A Rust Conjecture engine behind the Hypothesis API: about 9x faster example generation, 3-5x on whole test suites.

| | |
|---|---|
| **Beats** | Hypothesis (upstream hypothesis-python; its test suite is pinned at 6.152.9) |
| **Claimed result** | Generation: geometric mean 9.3×, range 3.8×–24.2× (e.g. email from_regex 917 vs 18,234 ex/s, 19.9×); trivial @given(st.integers()) 5,029 vs 166,428 ex/s (33×); end-to-end suites: cattrs 8.81s vs 2.05s (4.3×), attrs 0.76s vs 0.23s (3.3×), bidict 0.81s vs 0.28s (2.9×) |
| **Workload** | Generating examples for realistic strategies (regex emails/urls, nested builds, recursive JSON) and running real projects' Hypothesis test suites |
| **Metric** | examples per second (4 s fixed-time slice per strategy); suite wall time (pytest-fast --bench=4) |
| **Measured** | 2026-06-14 |
| **Last commit** | 2026-07-07 |
| **Platforms** | CPython 3.11-3.14 on Linux and macOS (per its parity baselines) |
| **Install** | pip install hypothesis-fast |
| **Links** | [repository](https://github.com/prostomarkeloff/hypothesis-fast) · [documentation](https://pypi.org/project/hypothesis-fast/) · [benchmark](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md) |

## Verdict

Generation speedups (geometric mean 9.3x over 12 realistic strategies, 33-38x on the per-example overhead of trivial tests) fit the design: upstream draws every choice and runs its Conjecture machinery in Python, while this engine walks a compiled strategy tree in Rust. The end-to-end numbers are much smaller (2.9-5.0x on cattrs, attrs, bidict and hyperlink suites) and the README says so, explaining that test bodies still run in Python. Upstream's own test files pass against it. No benchmark scripts or hardware are published, so the figures cannot be re-run as given.

**Why tier C:** First-party; methodology is described (same interpreter, same tests and settings, fixed-time slices, geometric mean) but the benchmark code, machine and upstream version used for the run are not published, and generation figures are single runs.

## Use it when

- Property-test suites dominated by generation: regex fields, nested builds, recursive JSON
- Many cheap @given tests where Hypothesis's per-example overhead dominates

## Skip it when

- Test bodies dominate wall time: the end-to-end gain shrinks toward 1x
- You depend on Hypothesis internals or plugins beyond the public API

## How it is fast

Each strategy is compiled into a typed node tree that Rust walks to emit the choice sequence, with sampling, the generate-and-shrink runner and the example database all native; only user map/filter/@composite callables and the test body run Python. The per-run test context is built once and reused across examples (~6 us per example vs ~200 us upstream).

## What it costs

- Alpha (0.0.x) reimplementation; one of 15 surveyed projects was not a drop-in (needed live HTTP servers)

## Problems with the evidence

- No benchmark scripts, hardware or upstream version for the timed runs
- Generation figures are single 4-second runs per strategy
- End-to-end suites were timed with the author's pytest-fast runner

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> **Speedup: geometric mean 9.3×, median 9.8×, range 3.8×–24.2×.**
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md)

> | email (`from_regex`) | 917 | 18,234 | **19.9×** | 0.280 |
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md)

> | `@given(st.integers())` | 5,029 ex/s | 166,428 ex/s | **33×** | 6.0 |
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md)

> | cattrs — 260 tests | 8.81s | 2.05s | **4.3×** | | hyperlink — 14 | 1.05s | 0.21s | **5.0×** | | attrs — 843 | 0.76s | 0.23s | **3.3×** | | bidict — 114 (stateful) | 0.81s | 0.28s | **2.9×** |
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md)

> Native Rust engine vs the real `hypothesis` package. Captured **2026-06-14**.
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md)

> Single run each (per-strategy fixed-time, 4 s/strategy); expect a few percent of run-to-run noise.
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/BENCHMARKS.md)

> hypothesis-python-6.152.9
>
> — [github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c4…](https://github.com/prostomarkeloff/hypothesis-fast/blob/3c2d2cc40e0e4cb64c48a33c10b3a7d7c4e87751/tests/hypothesis_compat/UPSTREAM_REF)

</details>
