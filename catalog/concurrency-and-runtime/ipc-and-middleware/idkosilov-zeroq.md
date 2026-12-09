# zeroq (Rust shared-memory MPMC queue for Python, PyPI: zeroq)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, shared memory, atomics)` · `MIT` · 🟡 stale

> A Rust shared-memory bytes queue whose 'up to 90x faster than multiprocessing.Queue' is a same-process put/get chart.

| | |
|---|---|
| **Beats** | multiprocessing.Queue |
| **Claimed result** | 'Up to 90×' vs multiprocessing.Queue for put+get (chart only; same-process round trip) |
| **Workload** | put then get of one bytes payload (2 B to 32 MiB) in the same process, 1000 iterations |
| **Metric** | time per put+get |
| **Hardware** | GitHub Actions runner (Ubuntu latest) |
| **OS** | Ubuntu |
| **Toolchain** | Python 3.11 |
| **Last commit** | 2025-11-28 |
| **Platforms** | CPython wheels |
| **Install** | pip install zeroq |
| **Links** | [repository](https://github.com/idkosilov/ZeroQ) · [documentation](https://pypi.org/project/zeroq/) · [benchmark](https://github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b272243/README.md#benchmarks) |

## Verdict

The 'up to 90×' comes only from a chart (benchmark_plot.png) generated on a GitHub Actions runner with Python 3.11. The benchmark, tests/benchmarks/test_put_get.py, calls queue.put(item) and then queue.get() in the same process, 1000 iterations per payload size. No second process ever receives data, so the figure measures one process's put/get round trip: zeroq's preallocated shared-memory slot (fixed element_size, capacity 8) against multiprocessing.Queue's pickling, feeder thread and pipe. It does not measure the cross-process transfer the README advertises. The chart labels show about 39.1µs vs 409.9ns at 2 B, narrowing to 101.5ms vs 27.0ms at 32 MiB. No raw numbers are committed and the runner hardware is unknown. zeroq also accepts only bytes of a fixed maximum size, while multiprocessing.Queue takes any picklable object.

**Why tier D:** First-party chart only; shared CI runner; the harness measures a same-process round trip.

## Use it when

- You pass fixed-size byte buffers between local processes at high rates

## Skip it when

- You pass arbitrary Python objects
- You need a measured cross-process latency figure

## How it is fast

Copies fixed-size byte payloads into a preallocated shared-memory ring with atomic synchronisation, without pickling or a feeder thread.

## What it costs

- Bytes only, fixed element size and capacity

## Problems with the evidence

- Benchmark never crosses a process boundary
- Chart only, CI runner
- Fixed element size

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> - **Speed:** Up to 90× faster data transfer compared to `multiprocessing.Queue`.
>
> — [github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b2…](https://github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b272243/README.md)

> Tests were conducted  on a **GitHub Actions runner (Ubuntu latest)** with Python 3.11. Each test measures  the time for a complete `put`+`get` operation cycle (1000 iterations).
>
> — [github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b2…](https://github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b272243/README.md)

> queue.put(item)     queue.get()
>
> — [github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b2…](https://github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b272243/tests/benchmarks/test_put_get.py)

> capacity=8,
>
> — [github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b2…](https://github.com/idkosilov/ZeroQ/blob/5d52f34fcaf1e6e044e36859bf183f6b4b272243/tests/benchmarks/test_put_get.py)

</details>
