# croniter-rs (PyO3 reimplementation of croniter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A clean-room Rust reimplementation of croniter with the same Python API that runs cron parsing and next/previous-occurrence iteration 14-55x faster per call.

| | |
|---|---|
| **Beats** | croniter (pallets-eco), the pure-Python cron-expression iterator, imported under the same API |
| **Claimed result** | Constructor 83.79 μs vs 6.09 μs (13.8x); get_next() 24.62 μs vs 0.52 μs (47.0x); get_prev() 24.37 μs vs 0.49 μs (49.9x); is_valid() 15.1x; match() 19.7x; 1000 iterations 24.93 ms vs 0.45 ms (55.3x) |
| **Workload** | Single croniter calls (construct, get_next, get_prev, is_valid, match) and a 1000-step iteration, 10,000 iterations per operation |
| **Metric** | time per call |
| **Hardware** | not stated |
| **OS** | Linux 6.8.0 |
| **Toolchain** | Python 3.10; pyo3 0.27 |
| **Last commit** | 2026-02-14 |
| **Platforms** | CPython wheels (PyPI) |
| **Install** | pip install croniter-rs |
| **Links** | [repository](https://github.com/souls-r/croniter-rs) · [documentation](https://pypi.org/project/croniter-rs/) · [benchmark](https://github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d56ec27aef/README.md) |

## Verdict

Per-call times of 13.8x (constructor) to 49.9x (get_prev) and 55.3x for 1000 iterations are what moving croniter's datetime arithmetic out of the interpreter would be expected to give, and the README backs drop-in compatibility with differential fuzzing against croniter; the numbers are microbenchmarks with no script in the repository.

**Why tier C:** First-party table with only the kernel version, Python 3.10 and the iteration count; no CPU, croniter version, date or committed benchmark script.

## Use it when

- Schedulers that expand many cron expressions or iterate far ahead (calendar views, backfills, job planners)
- You already use croniter and can swap the import with a fallback

## Skip it when

- You evaluate a handful of cron expressions per minute, where croniter's microseconds do not matter
- You rely on croniter behaviour listed in the project's known-divergences document

## How it is fast

Each cron field is parsed once into a sorted Vec<u32> of allowed values and next/previous occurrences are found with chrono and chrono-tz date arithmetic in Rust, instead of croniter's Python loops over datetime objects; only the resulting datetime crosses back into Python.

## What it costs

- A compiled wheel instead of a pure-Python package
- A separate maintainer and codebase from croniter, with a documented list of divergences

## Problems with the evidence

- No benchmark script, CPU or croniter version is published
- Microbenchmarks of single calls; a scheduler spends most of its time elsewhere

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> A high-performance Rust implementation of [croniter](https://github.com/pallets-eco/croniter), providing up to **50x faster** cron expression parsing and datetime iteration. Drop-in compatible with the original Python API.
>
> — [github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d…](https://github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d56ec27aef/README.md)

> | Operation | croniter (Python) | croniter-rs (Rust) | Speedup | |-----------|-------------------|---------------------|---------| | Constructor | 83.79 μs | 6.09 μs | **13.8x** | | get_next() | 24.62 μs | 0.52 μs | **47.0x** | | get_prev() | 24.37 μs | 0.49 μs | **49.9x** | | is_valid() | 79.77 μs | 5.27 μs | **15.1x** | | match() | 114.97 μs | 5.85 μs | **19.7x** | | 1000 iterations | 24.93 ms |…
>
> — [github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d…](https://github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d56ec27aef/README.md)

> *Benchmarks: Linux 6.8.0, Python 3.10, 10,000 iterations per operation.*
>
> — [github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d…](https://github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d56ec27aef/README.md)

> **Validated against 2.3 million differential fuzz tests with zero correctness bugs.**
>
> — [github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d…](https://github.com/Souls-R/croniter-rs/blob/c1776ca2e6e8d0be0cf73262057d60d56ec27aef/README.md)

</details>
