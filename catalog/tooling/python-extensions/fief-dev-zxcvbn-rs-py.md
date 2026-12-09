# zxcvbn-rs-py (password strength estimation, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core (PyO3, zxcvbn-rs) with a Python API` · `MIT` · 🟡 stale

> Python bindings to zxcvbn-rs; scores passwords 6.4-16.5x faster than the pure-Python zxcvbn in its committed benchmark data, more than the ~5x the README claims.

| | |
|---|---|
| **Beats** | zxcvbn (zxcvbn-python), the pure-Python port of Dropbox's zxcvbn |
| **Claimed result** | README: ~5 times faster. benchmark.dat, ms per call zxcvbn vs zxcvbn_rs_py: Length 4 0.1100 vs 0.00667; Length 8 0.3304 vs 0.0407; Length 16 0.6488 vs 0.0832; Length 32 2.0829 vs 0.3269; Repetition 0.8670 vs 0.0900 (16.5x, 8.1x, 7.8x, 6.4x, 9.6x, ratios derived from page data) |
| **Workload** | Score one password per call (lengths 4, 8, 16 and 32 plus a 16-character repetition), best of 5 repeats of 500 calls. |
| **Metric** | latency |
| **Last commit** | 2025-11-29 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install zxcvbn-rs-py |
| **Links** | [repository](https://github.com/fief-dev/zxcvbn-rs-py) · [documentation](https://fief-dev.github.io/zxcvbn-rs-py/) · [benchmark](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat) |

## Verdict

The README says about 5x; the committed benchmark data is better than that, with zxcvbn-rs-py 6.4x-16.5x faster per call than zxcvbn-python across five passwords (0.0067 vs 0.110 ms for a 4-character password, 0.327 vs 2.083 ms for 32 characters). The claim holds, conservatively stated.

**Why tier C:** First-party; the timeit script and raw data are in the repository, but no hardware, Python version or library versions are stated.

## Use it when

- You check password strength server-side on every signup or password change and the check shows in latency
- You score passwords in bulk (audits, breach analysis)

## Skip it when

- Scoring is rare enough that a few milliseconds per call do not matter
- You depend on zxcvbn-python's exact feedback strings or scores: it is a different implementation

## How it is fast

Matching against the frequency dictionaries, keyboard patterns and dates, and the minimum-guesses search, run in compiled Rust over prebuilt tables; zxcvbn-python does the same pattern matching and dynamic programming in interpreted loops.

## What it costs

- A compiled dependency in place of a pure-Python one
- Last commit November 2025

## Problems with the evidence

- No hardware, Python or library versions are given; the data was last regenerated in December 2024 (per the repository history)
- Five single-password cases; long passwords are where the absolute time grows

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Thanks to its Rust core, zxcvbn-rs-py is **~5 times faster** than the pure Python implementation, [zxcvbn-python](https://github.com/dwolfhub/zxcvbn-python).
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/README.md)

> "Case"	"zxcvbn"	"zxcvbn_rs_py"
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat)

> "Length 4"	0.11003966799999998	0.0066710000000000935
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat)

> "Length 8"	0.3304292499999999	0.04077016600000016
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat)

> "Length 16"	0.6488995840000005	0.08322083399999958
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat)

> "Length 32"	2.0829839999999997	0.3269414159999968
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat)

> "Repetition"	0.8670672499999981	0.0900664159999991
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/benchmark.dat)

> NB_LOOP = 500 REPEAT = 5
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/run.py)

> row.append(result / NB_LOOP * 1000)
>
> — [github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa80…](https://github.com/fief-dev/zxcvbn-rs-py/blob/ce3cfd6bb67b460e4cb767cb9aa807d83fcabdd3/benchmark/run.py)

</details>
