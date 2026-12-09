# rapidvalidators

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> Drop-in Rust (PyO3) replacement for Python's validators package, 19-47x faster on the 10 validators benchmarked.

| | |
|---|---|
| **Beats** | validators (pure-Python validation library) |
| **Claimed result** | Per batch of 10 validations: ipv4 45.65 vs 0.97 µs (47.0x); url 75.13 vs 2.09 µs (35.9x); email 52.14 vs 1.83 µs (28.5x); sha256 20.69 vs 1.11 µs (18.6x); average 29.1x |
| **Workload** | benchmarks/benchmark_comparison.py: 10 validators (ipv4, ipv6, url, email, domain, mac_address, md5, slug, uuid, sha256), each called on 5 valid and 5 invalid strings for 10,000 iterations after 100 warm-up iterations, timed with perf_counter_ns. |
| **Metric** | time per batch of 10 validations |
| **Measured** | 2026-01-25 |
| **Last commit** | 2026-01-26 |
| **Platforms** | CPython 3.8-3.13 wheels |
| **Install** | pip install rapidvalidators |
| **Links** | [repository](https://github.com/vivekkalyanarangan30/rapidvalidators) · [benchmark](https://github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e00ff48516005298be9d1c265fed/benchmarks/benchmark_report.md) |

## Verdict

Over 10,000 iterations of 5 valid and 5 invalid inputs per validator, the Rust versions are 18.6x (sha256) to 47.0x (ipv4) faster than the validators package, 29.1x on average across the 10 benchmarked functions. The script and report are in the repository; the machine isn't stated, and only 10 of its 48+ validators are measured.

**Why tier C:** First-party script and report in the repository; no hardware or Python version stated.

## Use it when

- You validate large volumes of emails, URLs or IPs in Python with the validators API

## Skip it when

- Validation is a negligible share of your request time
- You rely on exact edge-case behaviour of validators for inputs its test suite doesn't cover

## How it is fast

Each check is a compiled Rust function over the string, where validators runs Python regexes and builds its result through a decorator on every call.

## What it costs

- A compiled dependency; Python 3.14 and PyPy build from source

## Problems with the evidence

- Machine and Python version not stated
- Only 10 of 48+ validators benchmarked, on 10 short strings each

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> | ipv4 | 45.65 | 0.97 | **47.0x** |
>
> — [github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e0…](https://github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e00ff48516005298be9d1c265fed/benchmarks/benchmark_report.md)

> | url | 75.13 | 2.09 | **35.9x** | | email | 52.14 | 1.83 | **28.5x** |
>
> — [github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e0…](https://github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e00ff48516005298be9d1c265fed/benchmarks/benchmark_report.md)

> | sha256 | 20.69 | 1.11 | **18.6x** |
>
> — [github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e0…](https://github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e00ff48516005298be9d1c265fed/benchmarks/benchmark_report.md)

> - **Average speedup:** 29.1x faster
>
> — [github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e0…](https://github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e00ff48516005298be9d1c265fed/benchmarks/benchmark_report.md)

> **Date:** 2026-01-25 00:50:31 **Iterations:** 10,000 per test **Test values:** 10 per validator (5 valid + 5 invalid)
>
> — [github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e0…](https://github.com/vivekkalyanarangan30/rapidvalidators/blob/40a09a7b91a3e00ff48516005298be9d1c265fed/benchmarks/benchmark_report.md)

</details>
