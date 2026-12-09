# tdxrs (Rust TDX market-data client and local file reader for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust replacement for tdxpy that parses local TDX market-data files about 10x faster; network fetches gain only 1.3-1.5x because round trips dominate.

| | |
|---|---|
| **Beats** | tdxpy (pure-Python TDX client and reader) |
| **Claimed result** | Local parse: daily 1000 records 0.3ms vs 2.8ms (9×), minute 0.5ms vs 5.1ms (10×), sectors 10×, financials 0.8ms vs 8.5ms (11×); network: K-line 100 73ms vs 110ms (1.5×), quotes 1.3× |
| **Workload** | Parse local TDX daily, minute, sector and financial files, and fetch K-lines and quotes from a TDX server |
| **Metric** | wall time per call |
| **OS** | Windows 11 |
| **Toolchain** | Rust 1.95.0 (x86_64-pc-windows-gnu), Python 3.13 |
| **Last commit** | 2026-11-06 |
| **Platforms** | CPython wheels |
| **Install** | pip install tdxrs |
| **Links** | [repository](https://github.com/jiangtaovan/tdxrs) · [documentation](https://pypi.org/project/tdxrs/) · [benchmark](https://github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a5219b62/docs/public/BENCHMARKS.md) |

## Verdict

The claims are modest and explained. Local TDX file parsing is 9×-11× faster than tdxpy: daily bars, 1000 records, 0.3ms vs 2.8ms. Network calls improve only 1.3×-1.5×, and the docs explain that TCP round trips of about 50-100 ms dominate and parsing is a small share. The comparison script (tests/bench_performance.py) is committed. The times are rounded to 0.1 ms, there is no CPU model or repetition count, and the README's 60-thread table shows the pooled and async modes slowing about 12× at 60 threads.

**Why tier C:** First-party with committed scripts, Windows 11, Rust 1.95.0 and Python 3.13 stated, but no CPU model, run counts or raw results.

## Use it when

- You read large local TDX data directories from Python

## Skip it when

- Your workload is mostly network fetches (1.3-1.5x)
- You fetch with many threads through the pool or async modes (they slow down at 60 threads)

## How it is fast

Binary record parsing in Rust with zero-copy layouts, returning tuples or dicts to Python.

## What it costs

- Direct connections scale better than the pool at high thread counts

## Problems with the evidence

- Rounded times, no CPU or run counts
- Network figures depend on the server and route

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | 日线解析 (1000 条) | 0.3ms | 2.8ms | **9×** | | 分钟线解析 (1000 条) | 0.5ms | 5.1ms | **10×** | | 板块解析 (500 条) | 1.2ms | 12.0ms | **10×** | | 财务解析 (500 条) | 0.8ms | 8.5ms | **11×** |
>
> — [github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a…](https://github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a5219b62/docs/public/BENCHMARKS.md)

> | K 线 (100 条) | 73ms | 110ms | **1.5×** | | 行情 (3 只) | 75ms | 95ms | **1.3×** |
>
> — [github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a…](https://github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a5219b62/docs/public/BENCHMARKS.md)

> > 测试环境: Windows 11, Rust 1.95.0 (x86_64-pc-windows-gnu), Python 3.13
>
> — [github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a…](https://github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a5219b62/docs/public/BENCHMARKS.md)

> | 连接池 (Pool) | 337ms | 4110ms | 12.2× |
>
> — [github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a…](https://github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a5219b62/README.md)

> 网络 API 端到端延迟主要由 TCP 往返主导（~50-100ms/请求），解析仅占 5-15ms。
>
> — [github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a…](https://github.com/jiangtaovan/tdxrs/blob/d07543be738015ef9ef699ddcb5f9930a5219b62/docs/public/BENCHMARKS.md)

</details>
