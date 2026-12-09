# python-dateutil-rs (PyO3 port of python-dateutil)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) with a Python wrapper` · `MIT` · 🟢 active

> A PyO3 port of python-dateutil, installed under the same dateutil import name, that runs parsing, recurrence rules and relativedelta arithmetic one to two orders of magnitude faster per call.

| | |
|---|---|
| **Beats** | python-dateutil 2.9.0 (pure Python), the package this one replaces under the same dateutil import name |
| **Claimed result** | Current README vs python-dateutil: parse() 19.5x-36.0x, isoparse() 13.0x-38.4x, rrule 5.9x-63.7x, timezone 1.0x-896.7x, relativedelta 2.0x-28.1x, easter 5.0x-7.3x. April article (naive port, M3): isoparse with microseconds 2.67 µs vs 0.11 µs (23.5x); rrule weekly x52 105.33 µs vs 34.44 µs (3.1x); batch gettz() with cache 714.93 µs vs 7.59 µs (94.3x); convert chain 6.74 µs vs 4.08 µs (1.7x); general parser then only 1.3x-3.5x |
| **Workload** | pytest-benchmark microbenchmarks of single calls and small batches: parse() and isoparse() on several date formats, rrule and rrulestr expansions, relativedelta arithmetic, gettz()/timezone conversions and easter(). |
| **Metric** | time per call |
| **Hardware** | Apple M3 (article); 'Apple Silicon (M-series)' (README); python-dateutil baseline on macOS 26.3.0 arm64 |
| **OS** | macOS |
| **Toolchain** | Rust 1.86 stable, release build (article); workspace release profile opt-level 3, lto = "fat", codegen-units = 1; Python 3.13, maturin |
| **Measured** | 2026-04-16 |
| **Last commit** | 2026-11-21 |
| **Platforms** | CPython 3.10-3.14 on Linux, macOS and Windows (wheels on PyPI) |
| **Install** | pip install python-dateutil-rs (replaces python-dateutil under the same import name) |
| **Links** | [repository](https://github.com/wakita181009/dateutil-rs) · [benchmark](https://github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d046fc16e7efaaf7/README.md) |

## Verdict

Per-call microbenchmarks show the Rust port well ahead on every module the README lists: 13-38x on isoparse, 19.5-36x on parse() in the current version, 5.9-63.7x on rrule and 2-28x on relativedelta; the 94x-897x timezone headline is a batch gettz() through a cache, and tzlocal() is about level with upstream, as the author says.

**Why tier C:** First-party. The pytest-benchmark suite is in the repository and the April article states Python 3.13, an Apple M3, Rust 1.86 and a release build, but the current README gives only ranges with a vague 'Apple Silicon (M-series)' and the Rust-side tables behind them are not committed; since both packages now install as 'dateutil', the comparison can no longer be rerun side by side.

## Use it when

- Code that parses or generates many dates through dateutil (log ingestion, ETL, calendar expansion with rrule)
- You want the speed without changing imports: it installs as the dateutil package

## Skip it when

- You depend on tzstr, tzrange, tzical or the dateutil.zoneinfo tarball, which it intentionally leaves out
- tzlocal()-heavy code: it rereads /etc/localtime on every call and is about level with upstream
- Date handling is a negligible part of each request

## How it is fast

The parser, isoparser, rrule, relativedelta and tz modules are ported to Rust and exposed through PyO3, so per-call work runs compiled instead of in the interpreter; gettz() keeps a Rust-side RwLock<HashMap> cache much like python-dateutil's _TzFactory.

## What it costs

- A compiled wheel instead of a pure-Python package
- A few rarely used python-dateutil APIs are intentionally not supported

## Problems with the evidence

- Microbenchmarks of single calls; the end-to-end gain in an application is bounded by how much time it spends in dateutil
- The 94.3x and 896.7x timezone figures are batched gettz() lookups through a cache; uncached timezone operations were 1.7x-3.8x in the article
- The README's summary ranges come from a later, optimized version than the article's tables, and the Rust-side numbers behind them are not committed
- It cannot be installed next to python-dateutil, so the published comparison cannot be rerun side by side

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | Parser (parse) | **19.5x–36.0x** | | Parser (isoparse) | **13.0x–38.4x** | | RRule | **5.9x–63.7x** | | Timezone | **1.0x–896.7x** | | RelativeDelta | **2.0x–28.1x** | | Easter | **5.0x–7.3x** |
>
> — [github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d0…](https://github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d046fc16e7efaaf7/README.md)

> > Measured on Apple Silicon (M-series), Python 3.13, release build.
>
> — [github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d0…](https://github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d046fc16e7efaaf7/README.md)

> - **`tzlocal()`** reads `/etc/localtime` on each call (python-dateutil caches it). This is the only module where Rust can be slower than upstream (~1.0x). All other tz operations are 10x–897x faster.
>
> — [github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d0…](https://github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d046fc16e7efaaf7/README.md)

> > Last updated: 2026-04-16 | python-dateutil v2.9.0.post0
>
> — [github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d0…](https://github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d046fc16e7efaaf7/benchmarks/BASELINE.md)

> - **Platform:** macOS 26.3.0, Apple Silicon (arm64)
>
> — [github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d0…](https://github.com/wakita181009/dateutil-rs/blob/17283951a41ace03a12663c5d046fc16e7efaaf7/benchmarks/BASELINE.md)

> All benchmarks: Python 3.13, macOS Apple Silicon M3 (arm64), Rust 1.86 stable, release build (--release), measured with pytest-benchmark. Compared against python-dateutil 2.9.0.
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

> With microseconds 2.67 µs 0.11 µs 23.5x
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

> Weekly ×52 105.33 µs 34.44 µs 3.1x
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

> gettz various (×10) 714.93 µs 7.59 µs 94.3x
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

> convert chain 6.74 µs 4.08 µs 1.7x
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

> general parser 1.3x - 3.5x fuzzy parsing: 3.5x
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

> Without caching, pure timezone operations still see 1.7x–3.8x speedups.
>
> — [dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-…](https://dev.to/wakita181009/i-rewrote-python-dateutil-in-rust-even-a-naive-port-is-up-to-94x-faster-4n4e)

</details>
