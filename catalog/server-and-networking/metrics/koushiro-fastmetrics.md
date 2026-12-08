# fastmetrics (OpenMetrics/Prometheus client)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Metrics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> OpenMetrics/Prometheus client that encodes scrapes 3.3x faster than the prometheus crate and 1.8x faster than prometheus-client in its own benchmark; updates tie.

| | |
|---|---|
| **Beats** | The prometheus crate 0.14 (tikv's rust-prometheus), prometheus-client 0.26 (the official OpenMetrics client) and metrics 0.25 with metrics-exporter-prometheus 0.19, in fastmetrics' own benchmark (December 2026); measured 0.1.0 in the same run |
| **Claimed result** | fastmetrics benchmarks, Apple M1 Pro, rustc 1.100.0, criterion median: text encode of 100 metrics * 100 fastmetrics 1.8690 ms vs prometheus 6.1496 ms vs prometheus_client 3.3218 ms vs metrics_exporter_prometheus 41.512 ms vs measured 2.1715 ms; protobuf encode of 100 metrics * 100 fastmetrics 631.88 µs vs prometheus 1.9075 ms vs prometheus_client 2.5705 ms vs metrics_exporter_prometheus 33.429 ms vs measured 502.76 µs; histogram::observe 6.0660 ns vs prometheus 12.255 ns vs prometheus_client 9.9521 ns vs metrics 13.367 ns; counter(u64)::inc 2.3194 ns vs prometheus 2.3292 ns vs prometheus_client 2.1994 ns; gauge(i64)::set 767.63 ps vs prometheus 689.17 ps; family with custom labels fastmetrics_dynamic 21.331 ns vs prometheus 26.917 ns vs prometheus_client 40.987 ns vs metrics_dynamic 113.93 ns, fastmetrics_cached 6.6907 ns vs metrics_cached 12.667 ns. Ratios: text encoding 3.3x faster than prometheus, 1.8x faster than prometheus_client and 22x faster than metrics_exporter_prometheus; protobuf 3.0x faster than prometheus and 1.3x slower than measured; histograms 2.0x faster than prometheus and 1.6x faster than prometheus_client; labelled lookups 1.26x faster than prometheus and 1.9x faster than prometheus_client (derived from page data) |
| **Workload** | Single-threaded criterion loops: one update through a held metric handle (counter, gauge, histogram with 10 exponential buckets); a counter-plus-histogram family looked up by an empty or one-value method label on every call (dynamic) or through handles fetched before the loop (cached); encoding 10 or 100 counter families plus as many histogram families, each holding up to 20 label sets (2 methods x 10 statuses) after 100 to 100,000 random observations, to Prometheus/OpenMetrics text and to Prometheus protobuf. |
| **Metric** | time per operation |
| **Hardware** | Apple M1 Pro |
| **Toolchain** | rustc 1.100.0 (0ef1bc386 2026-11-09), criterion 0.8; prometheus 0.14, prometheus-client 0.26, metrics 0.25, metrics-exporter-prometheus 0.19 and measured 0.1.0 resolved without a lockfile |
| **Measured** | 2026-12-08 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any std target; MSRV 1.95 |
| **Install** | cargo add fastmetrics |
| **Links** | [repository](https://github.com/koushiro/fastmetrics) · [documentation](https://docs.rs/fastmetrics) · [benchmark](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md) |

## Verdict

In fastmetrics' own run on an Apple M1 Pro, text encoding was 3.3x faster than prometheus, 1.8x faster than prometheus-client and 22x faster than metrics-exporter-prometheus, protobuf encoding 3.0x faster than prometheus, and histogram observations 2.0x faster than prometheus and 1.6x faster than prometheus-client. Plain counter and gauge updates through a held handle tie with prometheus and prometheus-client at about 0.7-2.4 ns, and measured's protobuf encoder beat fastmetrics by 1.3x.

**Why tier A:** Public criterion benchmarks covering all five crates, with the CPU and the exact rustc version stated; first-party, with no lockfile and no OS stated.

## Use it when

- Scrapes are large (thousands of series) and encoding time or allocation on the scrape path shows up in profiles
- Histogram observations are hot: 6.1 ns versus 10-13 ns for prometheus, prometheus-client, measured and metrics in this run
- You want the prometheus-client style of typed label structs and registries with OpenMetrics 1.0 and Prometheus text 1.0 escaping profiles

## Skip it when

- You only bump counters and gauges through held handles: prometheus, prometheus-client and measured were within a few tenths of a nanosecond
- Protobuf exposition is your format: measured's encoder was 1.3x faster in the same run
- Libraries need to emit metrics through the metrics facade without picking a backend

## How it is fast

Metrics are plain atomics updated with relaxed ordering, and a histogram observation is three atomic adds: count, sum, and the one bucket found by binary search over the bounds, with buckets stored non-cumulatively and summed at encode time. Families are keyed by your own label type (a struct or enum hashed directly) rather than a Vec of label strings.

## What it costs

- Histogram count, sum and buckets are separate atomics, so a scrape taken during an observation can see a count that does not match the buckets
- Young crate (0.x, about 91,000 downloads) with its own API; moving from prometheus or metrics means re-registering every metric
- MSRV 1.95

## Problems with the evidence

- First-party benchmark by the fastmetrics author, rerun on one machine the day it was published; no independent measurement
- The headline family numbers compare fastmetrics_cached, which fetches handles before the loop, against prometheus and prometheus_client looking up labels on every call; like for like (fastmetrics_dynamic) the gap is 1.26x and 1.9x
- Single-threaded only; no benchmark of contended updates from many threads, where measured's own run found the largest gaps between crates
- The tables are from the main branch after fastmetrics 0.7.1 (February 2026); the released crate may differ
- No lockfile and no OS stated

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> - Hardware: Apple M1 Pro - Toolchain: rustc 1.100.0 (0ef1bc386 2026-11-09)
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> text::encode/metrics_exporter_prometheus (prometheus 0.0.4): 100 metrics * 100 times                         time:   [39.657 ms 41.512 ms 44.426 ms] text::encode/measured (prometheus 0.0.4): 100 metrics * 100 times                         time:   [2.1261 ms 2.1715 ms 2.2288 ms] text::encode/prometheus (prometheus 0.0.4): 100 metrics * 100 times                         time:   [6.0765 ms 6.1496 ms …
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> protobuf::encode/metrics_exporter_prometheus (prost/prometheus): 100 metrics * 100 times                         time:   [32.732 ms 33.429 ms 34.043 ms] protobuf::encode/measured (self/prometheus): 100 metrics * 100 times                         time:   [490.65 µs 502.76 µs 524.08 µs] protobuf::encode/prometheus (protobuf/prometheus): 100 metrics * 100 times                         time:   [1.8819…
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> histogram::observe/metrics                         time:   [12.778 ns 13.367 ns 14.232 ns] histogram::observe/measured                         time:   [12.420 ns 12.681 ns 12.983 ns] histogram::observe/prometheus                         time:   [11.980 ns 12.255 ns 12.572 ns] histogram::observe/prometheus_client                         time:   [9.5885 ns 9.9521 ns 10.417 ns] histogram::observe/fas…
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> counter(u64)::inc/prometheus                         time:   [2.2976 ns 2.3292 ns 2.3661 ns] counter(u64)::inc/prometheus_client                         time:   [2.1800 ns 2.1994 ns 2.2209 ns] counter(u64)::inc/fastmetrics                         time:   [2.2744 ns 2.3194 ns 2.3912 ns]
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> gauge(i64)::set/prometheus                         time:   [667.00 ps 689.17 ps 717.00 ps]
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> gauge(i64)::set/fastmetrics                         time:   [739.36 ps 767.63 ps 803.50 ps]
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> family with custom labels/metrics_cached                         time:   [12.122 ns 12.667 ns 13.510 ns] family with custom labels/metrics_dynamic                         time:   [111.66 ns 113.93 ns 116.69 ns] family with custom labels/measured                         time:   [12.775 ns 13.078 ns 13.478 ns] family with custom labels/prometheus                         time:   [26.306 ns 26.917 ns …
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> let counter_get = families.counter.with_or_new(&labels_get, Clone::clone);
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/src/family.rs)

> families.counter.with_label_values(black_box(empty_labels)).inc();
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/src/family.rs)

> prometheus = "0.14" prometheus-client = { version = "0.26", features = ["prometheus_protobuf"] }
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/Cargo.toml)

> // Increment only the found bucket         let idx = self.bucket_index(value);         self.buckets[idx].inc();
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/fastmetrics/src/metrics/internal/histogram.rs)

> Fast encoding in both text and (optional) protobuf exposition format
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/README.md)

</details>
