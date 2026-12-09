# quantogram (streaming quantiles with log-sized histogram bins)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bloom filters and sketches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Histogram-based streaming quantile estimator with a relative-error bound that queries about 30x faster than the quantiles crate's CKMS at 50,000 samples on the author's benchmark.

| | |
|---|---|
| **Beats** | The quantiles crate's CKMS sketch (0.7) and zw-fast-quantile, all configured for 1% error |
| **Claimed result** | Insert plus median after each insert, 50,000 samples: quantogram 15,898,549 ns vs CKMS 491,125,737 ns (30x faster than CKMS and 489x faster than ZW). Insert only, 50,000 samples: 6,046,822 ns vs CKMS 111,633,379 ns; ZW inserts faster (2.26x slower than ZW at 100,000 samples). |
| **Workload** | Adding N random f64 samples and querying the median after each insertion (and an insert-only variant), N from 1,000 to 100,000 |
| **Metric** | time per benchmark iteration (ns/iter) |
| **Measured** | 2022-03 |
| **Last commit** | 2022-03-08 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add quantogram |
| **Links** | [repository](https://github.com/paulchernoch/quantogram) · [documentation](https://docs.rs/quantogram) · [benchmark](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md) |

## Verdict

On the author's benchmark (code in the repository) quantogram answers a median after every insert about 30x faster than CKMS at 50,000 samples and inserts about 18x faster, while zw-fast-quantile inserts faster but queries far slower. The 1% targets are not the same guarantee: CKMS bounds rank error, quantogram bounds relative error of the value. The crate has not changed since March 2022, and the numbers carry no hardware or compiler details.

**Why tier C:** First-party bencher output with the benchmark source in the repository; no CPU, OS or rustc version given.

## Use it when

- Monitoring loops that compare each new reading against a running median or percentile
- Streams where a bounded relative error on the value is the accuracy you want

## Skip it when

- You need a rank-error guarantee, mergeable sketches or a maintained crate: t-digest, DDSketch or UDDSketch implementations cover these
- Insert-heavy workloads that query rarely, where ZW-style summaries or a sorted Vec win

## How it is fast

Samples go into logarithmically sized bins (a coarse power-of-two level plus a fine skip map), so insertion is a bin increment and a quantile query walks cumulative counts at the coarse level before scanning only the matching fine range, instead of maintaining and compressing a CKMS tuple list.

## What it costs

- Up to several hundred KB per sketch at the default 1% accuracy
- The mode estimate is skewed by the logarithmic bin widths

## Problems with the evidence

- CKMS's 1% is a rank-error bound and quantogram's 1% a relative value error, so equal error settings are not equal accuracy
- No hardware, OS or compiler details; numbers from 2022
- The quantiles crate is itself old; newer sketches were not compared

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> By the time you reach 50,000 insertions and queries, `Quantogram` is 30x faster than CKMS and 489x faster than ZW.
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> test bench_median_050000_qg   ... bench:  15,898,549 ns/iter (+/- 1,154,243)
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> test bench_median_050000_ckms ... bench: 491,125,737 ns/iter (+/- 18,854,159)
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> test bench_insert_050000_qg   ... bench:   6,046,822 ns/iter (+/- 539,280)
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> test bench_insert_050000_ckms ... bench: 111,633,379 ns/iter (+/- 7,329,546)
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> At 100,000 samples, the ratio is Quantogram being 2.26x slower than ZW
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> All are tuned to an error of 1%.
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/readme.md)

> let mut ckms = CKMS::<f64>::new(0.01);
>
> — [github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c…](https://github.com/paulchernoch/quantogram/blob/65bf841126acbec91c8dcc4d83c5005a2aebde00/benches/quantiles.rs)

</details>
