# fast-croniter (Rust drop-in replacement for Python croniter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust reimplementation of croniter's API that iterates cron schedules 85-194x faster than the pure-Python original, with matching timestamps.

| | |
|---|---|
| **Beats** | croniter (pure Python, upstream kiorky/croniter source) |
| **Claimed result** | 10,000 get_next() calls per scenario: '0 0-23/2 * * mon-fri' 25,502 vs 4,941,932 ops/sec (193.8x); '*/5 * * * *' float 40,422 vs 7,128,092 (176.3x), datetime 32,879 vs 2,780,095 (84.6x); is_valid 8,002 vs 175,961 ops/sec (22.0x); croniter_range 36,388 vs 664,702 items/sec (18.3x) |
| **Workload** | Constructing one croniter per scenario and calling get_next() 10,000 times for six cron expressions (float and datetime results), plus is_valid and croniter_range over 10,000 steps |
| **Metric** | operations per second, best of 3 timeit repeats with GC disabled |
| **Last commit** | 2026-11-28 |
| **Platforms** | CPython 3.8+ |
| **Install** | pip install fast-croniter |
| **Links** | [repository](https://github.com/AkashPriyadarshii/fast-croniter) · [documentation](https://pypi.org/project/fast-croniter/) · [benchmark](https://github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba0141c92502dec7dbfc4fe43/README.md#performance-benchmarks) |

## Verdict

The README's table, from the committed benchmark.py, has get_next() iteration 85-194x faster than croniter depending on the expression and return type, is_valid 22x and croniter_range 18.3x, with 0 timestamp mismatches over 50,000 iterations. The benchmark is a tight loop of get_next() calls on one iterator, so programs that build a croniter per lookup will see the smaller construction-bound gains.

**Why tier C:** First-party; the harness is committed (best of 3 timeit repeats, GC disabled), but no hardware, Python version, croniter version or date is given.

## Use it when

- Schedulers that expand many cron schedules or long croniter_range windows
- Validating large numbers of cron expressions

## Skip it when

- A handful of get_next() calls per process, where croniter costs microseconds

## How it is fast

The cron expression is parsed once into Rust field sets and the next fire time is computed natively, instead of croniter's per-call Python date arithmetic and datetime object churn.

## What it costs

- Native wheels instead of a pure-Python dependency
- A new reimplementation whose edge-case behaviour rests on its own parity tests

## Problems with the evidence

- No hardware, Python or croniter version stated
- The benchmark imports croniter from a local checkout of the upstream source, not a PyPI release
- Single-author project measured on its own harness

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Measured over 10,000 iterations per scenario comparing `croniter` (pure Python upstream) against `fast-croniter` (Rust / PyO3) with GC isolation and 3-pass minimum execution:
>
> — [github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba01…](https://github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba0141c92502dec7dbfc4fe43/README.md)

> | Hourly with Days (`0 0-23/2 * * mon-fri`, float) | 25,502 ops/sec | **4,941,932 ops/sec** | **193.8x faster** | | Simple Step (`*/5 * * * *`, float) | 40,422 ops/sec | **7,128,092 ops/sec** | **176.3x faster** |
>
> — [github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba01…](https://github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba0141c92502dec7dbfc4fe43/README.md)

> | Simple Step (`*/5 * * * *`, datetime) | 32,879 ops/sec | **2,780,095 ops/sec** | **84.6x faster** | | Expression Validation (`is_valid`, 10k calls) | 8,002 ops/sec | **175,961 ops/sec** | **22.0x faster** | | Range Generation (`croniter_range`, 10k items) | 36,388 items/sec | **664,702 items/sec** | **18.3x faster** |
>
> — [github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba01…](https://github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba0141c92502dec7dbfc4fe43/README.md)

> Verified across 50,000 continuous iterations against upstream `kiorky/croniter`: **0 timestamp mismatches**
>
> — [github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba01…](https://github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba0141c92502dec7dbfc4fe43/README.md)

>     def run_py():         c = py_croniter(expr, base_dt, ret_type=ret_type, day_or=day_or)         for _ in range(N):             c.get_next(ret_type)
>
> — [github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba01…](https://github.com/AkashPriyadarshii/fast-croniter/blob/803965173192572ba0141c92502dec7dbfc4fe43/benchmark.py)

</details>
