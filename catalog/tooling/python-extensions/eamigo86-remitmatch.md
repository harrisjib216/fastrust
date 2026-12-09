# remitmatch (payment-to-invoice reconciliation engine in Rust for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, Arrow inputs)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust reconciliation engine that matches payments to invoices about as fast as a good pandas + rapidfuzz script, faster only by using all cores.

| | |
|---|---|
| **Beats** | A vectorized pandas + rapidfuzz matcher and a pure-Python (difflib) matcher, both single-threaded and written for the benchmark |
| **Claimed result** | 1,000,000 payments, one-to-one, four scopes: remitmatch 0.998 s (16 threads) / 2.753 s (1 thread) vs pandas + rapidfuzz 2.265 s and pure Python 4.428 s; 100,000: 0.093 s / 0.228 s vs 0.179 s and 0.351 s. Overall from 1.04 times slower to 2.27 times faster than the vectorized script on all cores |
| **Workload** | Matching synthetic bank payments to open invoices (exact reference pass plus fuzzy scoring of reference, amount, payer and date) |
| **Metric** | wall time of the matching call (best of 3 up to 100,000 payments, single run at 1,000,000) |
| **Hardware** | Apple M3 Max, 16 threads, 128 GB (shared machine) |
| **OS** | macOS 27.2.1 |
| **Toolchain** | maturin develop --release at commit fccde22 (0.1.0a7); Python 3.14.0, pandas 3.1.1, numpy 2.5.5, pyarrow 26.0.1, rapidfuzz 3.14.6 |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-01 |
| **Platforms** | CPython wheels |
| **Install** | pip install --pre remitmatch |
| **Links** | [repository](https://github.com/eamigo86/remitmatch) · [documentation](https://pypi.org/project/remitmatch/) · [benchmark](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/benchmarks/README.md) |

## Verdict

The project's own claim is deliberately modest and holds: on one-to-one data it ranges from 1.04x slower to 2.27x faster than a vectorized pandas + rapidfuzz script using 16 threads against one. In the like-for-like one-thread run it is slower than pandas + rapidfuzz at 100,000 and 1,000,000 payments (0.228 s vs 0.179 s, 2.753 s vs 2.265 s) and 1.24-1.61x faster than pure Python, and with one scope on mixed data it is 2.1-3.0x slower. Its advantages are recall on grouped/partial payments and explanations, not speed.

**Why tier A:** First-party, with public baselines and harness, a results file of every run, the commit measured, and the machine and library versions; the machine was shared (load average 4.3-10.3) and the 1M-payment figures are single runs.

## Use it when

- You need one-to-many and many-to-one matches with per-signal explanations rather than raw speed
- Data spans many scopes or currencies that parallelize

## Skip it when

- You want a large speedup over an existing vectorized pandas + rapidfuzz matcher: it is at most 2.27x faster, and slower on one thread at scale
- Memory is tight: its peak is higher than pandas + rapidfuzz at every size

## How it is fast

Partitions (scope and currency) are matched in parallel with rayon over Arrow inputs; within one partition the work still grows quadratically, so single-threaded speed is close to a vectorized pandas pipeline.

## What it costs

- Higher peak memory (2,036 MB vs 1,637 MB at 1,000,000 payments)
- Alpha API

## Problems with the evidence

- Benchmarks ran on a shared machine under load
- Speedups over pandas compare 16 threads with one

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> On one-to-one data and all cores it runs about as fast as a vectorized script or faster, from 1.04 times slower to 2.27 times faster, and not an order of magnitude
>
> — [github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b224…](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/README.md)

> | 100,000 | remitmatch | 16 | 0.093 s | 398 MB | 100.000 % | 94.79 % | 100.000 % (75,681) | | 100,000 | remitmatch | 1 | 0.228 s | 342 MB | 100.000 % | 94.79 % | 100.000 % (75,681) | | 100,000 | Pure Python | 1 | 0.351 s | 405 MB | 99.999 % | 94.88 % | n/a | | 100,000 | pandas + rapidfuzz | 1 | 0.179 s | 298 MB | 99.999 % | 94.88 % | n/a |
>
> — [github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b224…](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/README.md)

> | 1,000,000 | remitmatch | 16 | 0.998 s | 2,036 MB | 100.000 % | 94.80 % | 100.000 % (758,206) | | 1,000,000 | remitmatch | 1 | 2.753 s | 1,757 MB | 100.000 % | 94.80 % | 100.000 % (758,206) | | 1,000,000 | Pure Python | 1 | 4.428 s | 2,742 MB | 99.999 % | 94.91 % | n/a | | 1,000,000 | pandas + rapidfuzz | 1 | 2.265 s | 1,637 MB | 99.999 % | 94.91 % | n/a |
>
> — [github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b224…](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/README.md)

> **Machine.** Apple M3 Max, 16 threads, 128 GB, macOS 27.2.1, Python 3.14.0, pandas 3.1.1, numpy 2.5.5, pyarrow 26.0.1, rapidfuzz 3.14.6.
>
> — [github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b224…](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/benchmarks/README.md)

> The run was made on 2026-12-01, from 05:42 to about 05:47 UTC.
>
> — [github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b224…](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/benchmarks/README.md)

> so `remitmatch` is 2.1 times slower than pandas + rapidfuzz there, with higher recall (93.08 % against 88.43 %); it is 2.57 and 3.00 times slower at 10,000 and 100,000 payments.
>
> — [github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b224…](https://github.com/eamigo86/remitmatch/blob/5ef4dd02eb2808f78c0e9127e40b2245452d2cc9/README.md)

</details>
