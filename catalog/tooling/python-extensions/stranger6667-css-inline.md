# css-inline (CSS inliner for HTML email, Python package)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (html5ever and Servo's CSS parser, through PyO3) with a Python API; also published as a Rust crate and for other languages` · `MIT` · 🟢 active

> Rust-backed CSS inliner for HTML email; 16x-38x faster than premailer on emails and 993x on a large page, in its own reproducible benchmark.

| | |
|---|---|
| **Beats** | premailer 3.10.0, the most used Python CSS inliner (lxml and cssutils), plus toronado 0.1.0 and pynliner 0.8.0 |
| **Claimed result** | Feature list: 18x to 1115x faster than premailer. Performance table (mean time, css_inline vs premailer): Basic 230 B 4.02 µs vs 91.63 µs (22.79x), Realistic-1 8.58 KB 71.06 µs vs 1.13 ms (15.89x), Realistic-2 4.30 KB 40.61 µs vs 1.53 ms (37.70x), GitHub page 1.81 MB 11.80 ms vs 11.72 s (993.17x); toronado 136.98x and 172.75x, pynliner 248.88x and 182.47x, both failing on the other inputs |
| **Workload** | Inline the CSS of four HTML documents (a 230 B snippet, two real emails of 8.58 KB and 4.30 KB, and a 1.81 MB GitHub page) into style attributes with each library's default inline/transform call, timed with pytest-benchmark (mean). |
| **Metric** | latency |
| **Hardware** | AMD Ryzen 9 9950X |
| **Toolchain** | rustc 1.100 stable, Python 3.14.8, css_inline 0.26.0 |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython wheels (abi3, 3.11+) and PyPy for Linux, macOS and Windows; WebAssembly through Pyodide |
| **Install** | pip install css-inline |
| **Links** | [repository](https://github.com/stranger6667/css-inline) · [documentation](https://pypi.org/project/css-inline/) · [benchmark](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md) |

## Verdict

The Python package's table has css_inline 0.26.0 16x-38x faster than premailer on three email-sized inputs and 993x on a 1.81 MB GitHub page, and 137x-249x faster than toronado and pynliner where those run at all. The feature list's '18x to 1115x' is left over from the 0.23.1 table of October 2026; the current table's 16x-993x is the one to use.

**Why tier A:** First-party, but the pytest-benchmark code and inputs are public, and the CPU, rustc version, Python version and every library version are stated.

## Use it when

- You inline CSS for transactional or bulk email from Python
- You inline CSS into large documents, where premailer's time grows the fastest (11.72 s for a 1.81 MB page)

## Skip it when

- You rely on premailer options css-inline lacks; its README notes it has fewer configuration options
- You inline a handful of small emails, where premailer's sub-2 ms cost may not matter

## How it is fast

css-inline parses the document with html5ever and the stylesheets with Servo's cssparser and selectors crates, matches every rule against the tree once in Rust and writes the merged style attributes out, without building Python objects. premailer does the same job through lxml and cssutils with selector matching driven from Python, and its cost grows steeply with document size.

## What it costs

- Fewer configuration options than premailer
- A compiled dependency (abi3 wheels for CPython 3.11 and later)

## Problems with the evidence

- The feature list still says 18x to 1115x, the range from the 0.23.1 benchmarks of October 2026; the performance table was updated for 0.26.0 to 15.89x-993.17x without changing it
- First-party benchmark; no independent measurement found
- toronado and pynliner fail on two of the four inputs, so only two rows compare all libraries
- The 993x row is a 1.81 MB web page rather than an email; on the email-sized inputs the gain over premailer is 16x-38x

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> - 18x to 1115x faster than `premailer`, the fastest Python alternative (see [Performance](#performance))
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> `css-inline` is 16x to 993x faster than the next fastest Python inliner, `premailer`, on the inputs below:
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> |             | Size    | `css_inline 0.26.0` | `premailer 3.10.0`     | `toronado 0.1.0`        | `pynliner 0.8.0`        |
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> | Basic       | 230 B   | 4.02 µs             | 91.63 µs (**22.79x**)  | 550.70 µs (**136.98x**) | 1.00 ms (**248.88x**)   |
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> | Realistic-1 | 8.58 KB | 71.06 µs            | 1.13 ms (**15.89x**)   | 12.28 ms (**172.75x**)  | 12.97 ms (**182.47x**)  |
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> | Realistic-2 | 4.30 KB | 40.61 µs            | 1.53 ms (**37.70x**)   | ERROR                   | ERROR                   |
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> | GitHub page | 1.81 MB | 11.80 ms            | 11.72 s (**993.17x**)  | ERROR                   | ERROR                   |
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> Benchmark code: [`benches/bench.py`](https://github.com/Stranger6667/css-inline/blob/master/crates/css-inline-python/benches/bench.py) (`pytest-benchmark`, mean time). Environment: `rustc 1.100` (stable), Python `3.14.8`, Ryzen 9 9950X.
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/README.md)

> all_functions = parametrize_functions(     css_inline.inline,     premailer.transform,     pynliner.fromString,     toronado.from_string, )
>
> — [github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66…](https://github.com/stranger6667/css-inline/blob/27fab2453208cc97fc2f3eb1b66417f262878efa/crates/css-inline-python/benches/bench.py)

</details>
