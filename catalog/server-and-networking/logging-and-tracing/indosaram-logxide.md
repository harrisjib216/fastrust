# LogXide (stdlib-compatible Python logging with Rust handlers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A drop-in replacement for Python's logging whose Rust file handlers write records about 5-14x faster than the stdlib's, falling back to stdlib behaviour for features it does not replicate.

| | |
|---|---|
| **Beats** | The standard library's logging module (FileHandler, RotatingFileHandler, StreamHandler) |
| **Claimed result** | vs stdlib logging: native FileHandler simple and structured ~7–9×, %-args ~5–6×; cross-library sink test FILE ~6–11×, ROTATING ~8–14×, STREAM ~5× (asynchronous, can drop records) |
| **Workload** | Logging through FileHandler, RotatingFileHandler and StreamHandler with simple, structured and %-argument messages, counting records the sink confirmed after flush (20,200 records in the cross-library test) |
| **Metric** | sink-verified durable throughput relative to stdlib |
| **Hardware** | Apple M4 Max |
| **OS** | macOS |
| **Toolchain** | CPython 3.12.11 and 3.14.2; release build |
| **Last commit** | 2026-12-04 |
| **Platforms** | CPython wheels (3.12 and 3.14 measured) |
| **Install** | pip install logxide |
| **Links** | [repository](https://github.com/Indosaram/logxide) · [documentation](https://pypi.org/project/logxide/) · [benchmark](https://github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf58fd2f5/README.md#benchmarks) |

## Verdict

The README's sink-verified benchmarks, counting only records confirmed written after flush(), put the native FileHandler at about 7-9x the stdlib on simple and structured messages and 5-6x with %-args, and rotating files at 8-14x. The author reports only rounded ranges because baselines vary about ±40% run to run, and warns that the asynchronous StreamHandler can drop records under sustained bursts.

**Why tier C:** First-party; machine, Python versions and the two benchmark scripts are named, but results are given only as rounded ranges with no raw numbers in the README and no date.

## Use it when

- Services that log heavily to files through the stdlib logging API
- You want the speed without changing logging calls or dictConfig

## Skip it when

- Logging is a small share of runtime
- You rely on custom Formatter subclasses or handler filters, which take the slower Python path
- You need guaranteed delivery from StreamHandler under sustained bursts

## How it is fast

For supported formats, native Rust handlers format and write a record on a GIL-released path without materializing a Python LogRecord; custom Formatter subclasses, {/$ formats and handler filters switch to the Python path.

## What it costs

- Intercepts the stdlib logging module, which changes behaviour process-wide
- Native wheels

## Problems with the evidence

- Results are reported only as rounded ranges, with about ±40% run-to-run noise in the baselines
- The asynchronous StreamHandler can drop records when its bounded queue fills
- Measured on one Apple machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Two sink-verified benchmarks, both re-run this session on **macOS M4 Max, release build**, across **Python 3.12.11 and 3.14.2**.
>
> — [github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf…](https://github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf58fd2f5/README.md)

> Numbers are machine-specific and rounded to ranges; baselines are noisy run-to-run (roughly ±40%), so treat the ranges as the signal, not any single figure.
>
> — [github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf…](https://github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf58fd2f5/README.md)

> | simple     | **~7–9×**         | | structured | **~7–9×**         | | `%`-args   | **~5–6×**         |
>
> — [github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf…](https://github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf58fd2f5/README.md)

> | FILE     | **~6–11×**                | | ROTATING | **~8–14×**                | | STREAM   | **~5×** (async, see note) |
>
> — [github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf…](https://github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf58fd2f5/README.md)

> under a sustained max-rate burst the bounded queue can drop records
>
> — [github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf…](https://github.com/Indosaram/logxide/blob/0293748d6b83a6b7a86d64ac3e893ccdf58fd2f5/README.md)

</details>
