# workclock (business-time arithmetic for Rust, Python and JavaScript)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Dates and times](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 and napi bindings)` · `MIT` · 🟢 active

> A Rust business-hours calculator that is 43-620x faster than businesstimedelta, but only 1-8x faster than a hand-written datetime loop.

| | |
|---|---|
| **Beats** | businesstimedelta 1.0.1 (pure Python), plus a hand-written datetime/zoneinfo loop |
| **Claimed result** | vs businesstimedelta 1.0.1: 5½-hour span 169 µs vs 3.96 µs (43×); year with bank holidays 53 ms vs 85.4 µs (620×); 1,000,000 pairs 9.9 min vs 2.13 s (280×). vs hand-written stdlib loop: 1×, 8.4× and 4.7× |
| **Workload** | Business-hours duration between two datetimes for a working-hours schedule with holidays: one short span, one year, and a million pairs |
| **Metric** | median wall time |
| **Hardware** | AMD EPYC 7763 (GitHub-hosted runner, 4 logical cores, 16 GiB) |
| **OS** | Ubuntu 24.04 (Linux 6.17 Azure kernel) |
| **Toolchain** | rustc 1.99.1; Python 3.15.1; Node.js v26.12.1 |
| **Measured** | 2026-10-26 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crate, Python wheels, npm package |
| **Install** | pip install workclock |
| **Links** | [repository](https://github.com/Karthik-beta/workclock) · [documentation](https://pypi.org/project/workclock/) · [benchmark](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/benchmarks/RESULTS.md) |

## Verdict

Against businesstimedelta 1.0.1 the 43x-620x figures come from a public CI run with full machine details. The README also times a hand-written stdlib loop for the same schedule and reports it honestly: for one short span workclock is no faster (3.96 vs 4.01 us), it is 8.4x faster over a year with holidays and 4.7x on a million pairs with between_many. So the large multipliers reflect a slow incumbent library; the gain over a simple loop is real but more modest.

**Why tier A:** First-party, but run on a GitHub-hosted runner with CPU, OS, rustc 1.99.1, Python 3.15.1 and Node versions recorded alongside the public benchmark code.

## Use it when

- Replacing businesstimedelta (a compat module keeps its API)
- SLA or shift computations over long spans or large batches

## Skip it when

- Single short spans on one simple schedule: a stdlib loop is as fast

## How it is fast

Schedules are compiled once into Rust and spans are computed by stepping over whole working intervals and holidays rather than iterating day by day in Python; between_many takes NumPy arrays so a million pairs cross the Python boundary once.

## What it costs

- Native dependency in place of a pure-Python package

## Problems with the evidence

- CI runner timings move between runs; the ratios are measured within one run
- The stdlib loop handles only one schedule, without overnight shifts or per-rule time zones

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | One call, a 5½-hour span | 169 µs | 4.01 µs | 3.96 µs | 43× | 1× | | One call, a year with bank holidays | 53 ms | 719 µs | 85.4 µs | 620× | 8.4× | | 1,000,000 pairs | 9.9 min | 9.95 s | 2.13 s (`between_many` on NumPy arrays) | 280× | 4.7× |
>
> — [github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5…](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/README.md)

> For one short span the hand-written loop keeps up: most of workclock's call goes on converting datetimes into and out of Rust.
>
> — [github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5…](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/README.md)

> | Date | 2026-10-26 |
>
> — [github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5…](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/benchmarks/RESULTS.md)

> | CPU | AMD EPYC 7763 64-Core Processor, 4 logical cores |
>
> — [github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5…](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/benchmarks/RESULTS.md)

> | Rust | rustc 1.99.1 (58cf8f9c3 2026-10-13) | | Python | 3.15.1 | | Node.js | v26.12.1 |
>
> — [github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5…](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/benchmarks/RESULTS.md)

> against businesstimedelta 1.0.1 and against a loop written by hand for this one schedule with `datetime` and `zoneinfo`
>
> — [github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5…](https://github.com/Karthik-beta/workclock/blob/2f15db54d8d42b9fd702c6447ef5cfdd3e4e8e47/README.md)

</details>
