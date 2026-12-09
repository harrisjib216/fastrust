# whenever (typed, DST-safe datetimes for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust extension with a pure-Python fallback backend` · `MIT` · 🟢 active

> Typed, DST-safe datetimes for Python with a Rust core; 5.1x faster than stdlib datetime on a mixed workload and 90x faster than Arrow, with some single operations tied.

| | |
|---|---|
| **Beats** | The standard library's datetime/zoneinfo (with dateutil for calendar arithmetic); also Arrow and Pendulum |
| **Claimed result** | README chart, seconds: Whenever 0.37, datetime 1.88, Whenever (pure python) 9.1, Arrow 34, Pendulum 89. Docs per operation, whenever vs datetime: now() 67 ns vs 152 ns, shift 118 ns vs 483 ns, format ISO 54 ns vs 635 ns, parse ISO 59 ns vs 108 ns, instantiate ZDT 251 ns vs 254 ns, time difference 30 ns vs 31 ns |
| **Workload** | Common datetime operations (now, ISO parse and format, zoned construction, exact and calendar shifts, time-zone conversion, UTC normalization, differences), timed with pyperf; the README chart chains several of them 1M times. |
| **Metric** | time |
| **Hardware** | Apple M1 Pro (32 GB) for the docs charts |
| **OS** | macOS 26.5 |
| **Toolchain** | Python 3.14.6 (PGO+LTO build) |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython wheels for Linux, macOS and Windows; pure-Python wheel elsewhere |
| **Install** | pip install whenever |
| **Links** | [repository](https://github.com/ariebovenberg/whenever) · [documentation](https://whenever.readthedocs.io/) · [benchmark](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/performance.md) |

## Verdict

The README chart for a mixed workload (parse, normalize, compare to now, shift, change time zone and format, 1M times) puts whenever's Rust extension at 0.37 s against 1.88 s for the standard library (5.1x), 34 s for Arrow and 89 s for Pendulum. The per-operation chart in the docs is consistent with 'usually the standard library as well': whenever wins clearly on ISO formatting (54 vs 635 ns), shifting and time-zone conversion, but construction of a zoned datetime and instant subtraction are ties (251 vs 254 ns, 30 vs 31 ns).

**Why tier C:** First-party; the pyperf scripts are in the repository and the docs state the machine and a PGO+LTO Python build, but results are published only as chart labels and the README chart does not state its environment.

## Use it when

- You do time-zone-aware arithmetic and parsing/formatting in hot paths (event processing, scheduling)
- You are on Arrow or Pendulum, which were 90-240x slower on the README workload

## Skip it when

- Your code only constructs datetimes and subtracts instants, where stdlib was level
- You must pass stdlib datetime objects through a framework and would convert at every boundary

## How it is fast

Each value stores its UTC offset when it is built, so normalizing, comparing and subtracting are integer arithmetic with no time-zone lookup, and parsing and formatting use single-pass byte-level code in Rust. Arrow and Pendulum wrap datetime objects and add Python layers on every call.

## What it costs

- A different API and types from datetime
- A compiled extension (the pure-Python backend is about 5x slower than stdlib on the README workload)

## Problems with the evidence

- First-party charts; the README chart's environment is not stated
- Numbers are chart labels, not tables

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-09</summary>

> It's also **way faster** than other third-party libraries, and usually the standard library as well.
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/README.md)

> Parse, normalize, compare to now, shift, change time zone, and format (1M times)
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/README.md)

> time: 0.37; tool: Whenever; timeFormat: 0.4s
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/benchmarks/comparison/graph-light.svg)

> time: 1.88; tool: datetime; timeFormat: 1.9s
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/benchmarks/comparison/graph-light.svg)

> time: 9.1; tool: Whenever (pure python); timeFormat: 9.1s
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/benchmarks/comparison/graph-light.svg)

> time: 34; tool: Arrow; timeFormat: 34s
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/benchmarks/comparison/graph-light.svg)

> time: 89; tool: Pendulum; timeFormat: 91s
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/benchmarks/comparison/graph-light.svg)

> All benchmarks on this page were run on an Apple M1 Pro (32 GB, macOS 26.5) using Python 3.14.6 (PGO+LTO build).
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/performance.md)

> >now()</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >67 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >152 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >118 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >483 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >54 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >635 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >59 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >108 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >251 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >254 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >30 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

> >31 ns</text>
>
> — [github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c3…](https://github.com/ariebovenberg/whenever/blob/f481fb5fcf9ac8c867b2a18bc1c36f1726ba7cb3/docs/_static/benchmarks/timing-light.svg)

</details>
