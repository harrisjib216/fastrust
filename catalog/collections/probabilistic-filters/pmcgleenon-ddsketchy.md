# ddsketchy (DDSketch quantile sketch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (with Python bindings)` · `Apache-2.0 OR MIT` · 🟢 active

> DDSketch quantile sketch bit-exact with Datadog's mapping; merges 7.2x and queries up to 14x faster than sketches-ddsketch on the author's EC2 run.

| | |
|---|---|
| **Beats** | sketches-ddsketch, the long-standing Rust port of Datadog's sketches-go (quantile-sketch also measured) |
| **Claimed result** | 1,000,000 inserts at 1% relative error: ddsketchy 16.4 ns per insert with the default Logarithmic mapping and 10.5 ns with the Cubic mapping, against 19.7 ns for sketches-ddsketch and 8.8 ns for quantile-sketch. Merging two sketches of about 690 bins: 59 ns vs 426 ns (quantile-sketch 922 ns). quantile() on a 100,000-value sketch, p50: uniform 34 ns vs 340 ns, log-uniform 67 ns vs 233 ns, lognormal 85 ns vs 277 ns, Pareto 30 ns vs 42 ns. Merge is 7.2x and default-mapping inserts 1.2x faster than sketches-ddsketch (derived from page data). |
| **Workload** | Criterion comparison benches: 1,000,000 inserts, merging one sketch of values 1..1,000,000 into a reused destination, and quantile() at p01 to p99 on 100,000-value sketches drawn from uniform, log-uniform, lognormal and Pareto distributions, all at 1% relative error |
| **Metric** | time per insert, per merge and per quantile query |
| **Hardware** | AWS c6a.xlarge (AMD EPYC 7R13, 4 vCPU) |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native" |
| **Last commit** | 2026-10-18 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ddsketchy |
| **Links** | [repository](https://github.com/pmcgleenon/ddsketchy) · [documentation](https://docs.rs/ddsketchy) · [benchmark](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md) |

## Verdict

On an AWS c6a.xlarge, ddsketchy merged sketches 7.2x faster than sketches-ddsketch and answered quantile queries 1.4x to 14x faster in 19 of 20 cells, with sketches-ddsketch ahead only on Pareto p10 (27 ns against 28 ns); with its default mapping it inserts only 1.2x faster, and the 1.9x insert figure needs the opt-in cubic mapping (derived from page data). The README itself warns that sketches-ddsketch's quantile times moved by up to 1.8x between builds of the same source.

**Why tier C:** First-party benchmarks with the instance type, CPU and RUSTFLAGS stated and the comparison benches in the repository, but no rustc version, OS or date.

## Use it when

- You aggregate many latency sketches, such as per-host or per-interval ones, into one, where merge cost dominates
- You query quantiles often, for dashboards or SLO checks

## Skip it when

- Raw insert throughput is all that matters: quantile-sketch inserted faster (8.8 ns) in the same run, though it needs a fixed value range
- You need sketches byte-compatible with another implementation's serialization; check the format first

## How it is fast

Bins live in a dense Vec<u64> addressed by bucket index minus an offset and grown in 128-bin chunks, so merging two sketches is an element-wise add over two arrays and a quantile query is a linear walk over contiguous counts. An opt-in Cubic index mapping replaces f64::ln() on every insert with a cubic interpolation on the float's bits, trading some mapping precision within the error bound for insert speed.

## What it costs

- The Cubic mapping gives up some mapping precision, still within the configured relative-error bound, and is not bit-exact with Datadog's logarithmic mapping

## Problems with the evidence

- The author's own benchmarks on one 4-vCPU cloud instance, with no rustc version
- The README reports that sketches-ddsketch's quantile times moved by up to 1.8x between rebuilds of the same source; its bars are one sample from that range
- The fastest insert figure uses the non-default Cubic mapping

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on an AWS `c6a.xlarge` (AMD EPYC 7R13, 4 vCPU) against
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> (a lock-free, atomics-based DDSketch), all configured for 1% relative error and built with `RUSTFLAGS="-C target-cpu=native"`.
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> Mean insert time per value (N = 1,000,000 inserts, lower is better):
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> | ddsketchy (`Cubic`) | 10.5 | 95.1 Melem/s | | ddsketchy (`Logarithmic`, default) | 16.4 | 61.1 Melem/s | | quantile-sketch | 8.8 | 113.4 Melem/s | | sketches-ddsketch | 19.7 | 50.8 Melem/s |
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> relative error (about 690 bins).
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> | ddsketchy | 59 ns | | sketches-ddsketch | 426 ns | | quantile-sketch | 922 ns |
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> Time per `quantile()` call on a 100,000-value sketch.
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> sketches-ddsketch's quantile times are sensitive to code layout: rebuilding the same benchmark source on the same machine moved them by up to 1.8x (uniform p50 measured 188 ns in one build and 340 ns in this one).
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> | ddsketchy | 62 ns | 45 ns | 34 ns | 32 ns | 26 ns | | sketches-ddsketch | 232 ns | 295 ns | 340 ns | 357 ns | 359 ns |
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> | ddsketchy | 25 ns | 43 ns | 67 ns | 40 ns | 32 ns | | sketches-ddsketch | 40 ns | 77 ns | 233 ns | 385 ns | 420 ns |
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> | ddsketchy | 62 ns | 69 ns | 85 ns | 69 ns | 48 ns | | sketches-ddsketch | 149 ns | 206 ns | 277 ns | 349 ns | 407 ns |
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> | ddsketchy | 11 ns | 28 ns | 30 ns | 41 ns | 56 ns | | sketches-ddsketch | 21 ns | 27 ns | 42 ns | 91 ns | 154 ns |
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

> ddsketchy ships two index-mapping strategies: `Logarithmic` (the default, bit-exact with Datadog's reference implementation) and an opt-in `Cubic` mapping that replaces `f64::ln()` with a cubic-interpolated IEEE-754 bit-manipulation approximation
>
> — [github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a…](https://github.com/pmcgleenon/ddsketchy/blob/a48633a513bf7b42fe87bc2f64880a5804fff685/README.md)

</details>
