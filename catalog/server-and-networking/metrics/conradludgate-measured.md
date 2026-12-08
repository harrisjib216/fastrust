# measured (typed Prometheus metrics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Metrics](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Typed Prometheus metrics with integer-encoded labels; labelled updates 2-3x faster than prometheus and prometheus-client single-threaded, up to 31x under contention.

| | |
|---|---|
| **Beats** | The prometheus crate (tikv's rust-prometheus 0.13.3), prometheus-client 0.22.2 and metrics 0.23 with metrics-exporter-prometheus 0.15.1 in measured's own benchmark (July 2024); prometheus 0.14, prometheus-client 0.26 and metrics 0.25 with metrics-exporter-prometheus 0.19 in fastmetrics' independent run (December 2026) |
| **Claimed result** | measured README, Ryzen 9 7950x (32 threads), median: labelled counter increment measured 147.5 ns vs metrics 1.233 µs vs prometheus 4.543 µs vs prometheus_client 4.332 µs; M2 Max (12 threads): 154.7 ns vs 1.121 µs vs 4.361 µs vs 3.885 µs. Labelled histogram observe (Ryzen): 346.6 ns vs 847.1 ns vs 1.662 µs vs 2.442 µs. Unlabelled timer histogram (Ryzen): 3.331 µs vs 1.204 µs vs 3.242 µs vs 23 µs; M2 Max: 7.143 µs vs 2 µs vs 5.121 µs vs 2.194 µs. Encoding 100,000 counters (Ryzen): 2.566 ms vs 65.06 ms vs 65.59 ms vs 5.265 ms. fastmetrics benchmarks, Apple M1 Pro, one thread: counter(u64)::inc measured 2.2959 ns vs prometheus 2.3292 ns vs prometheus_client 2.1994 ns vs metrics 7.5893 ns; gauge(f64)::inc_by 11.836 ns vs prometheus_client 6.3652 ns; family with custom labels 13.078 ns vs prometheus 26.917 ns vs prometheus_client 40.987 ns vs metrics_dynamic 113.93 ns; text encode of 100 metrics * 100 2.1715 ms vs prometheus 6.1496 ms vs prometheus_client 3.3218 ms vs metrics_exporter_prometheus 41.512 ms. Ratios: labelled counters 31x faster than prometheus and 29x faster than prometheus_client on the Ryzen, 28x and 25x on the M2 Max; encoding 26x faster than prometheus and 2.1x faster than prometheus_client; timer histogram 2.8x slower than metrics on the Ryzen; in fastmetrics' run 2.1x and 3.1x faster than prometheus and prometheus_client with labels and 2.8x and 1.5x faster at encoding (derived from page data) |
| **Workload** | measured's benchmarks: divan with every hardware thread incrementing a counter vector keyed by 2 labels with 18 label combinations (6 * 3) chosen at random per call; observing into a labelled histogram; starting and stopping a timer on one unlabelled histogram (very high contention); and encoding a counter family of 100 to 100,000 series to Prometheus text. fastmetrics' benchmarks: single-threaded criterion loops updating one metric handle, a counter-plus-histogram family looked up by a two-value label on every call, and encoding 10 or 100 counter and histogram families of up to 20 label sets each to text. |
| **Metric** | time per operation |
| **Hardware** | AMD Ryzen 9 7950X (32 threads) and MacBook Pro M2 Max (12 threads) for measured's tables; Apple M1 Pro for fastmetrics' run |
| **OS** | Linux (Ryzen); macOS (M2 Max); not stated for the M1 Pro |
| **Toolchain** | measured: divan 0.1.14, rustc not stated, Cargo.lock pins measured 0.0.22, prometheus 0.13.3, prometheus-client 0.22.2, metrics 0.23.0 and metrics-exporter-prometheus 0.15.1. fastmetrics: criterion 0.8, rustc 1.100.0 (0ef1bc386 2026-11-09), measured 0.1.0, prometheus 0.14, prometheus-client 0.26, metrics 0.25, no lockfile |
| **Measured** | 2024-07-03 |
| **Last commit** | 2026-10-31 |
| **Platforms** | Any std target; MSRV 1.98 for 0.1 |
| **Install** | cargo add measured measured-prometheus-text |
| **Links** | [repository](https://github.com/conradludgate/measured) · [documentation](https://docs.rs/measured) · [benchmark](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md) |

## Verdict

measured's own tables (0.0.22, 2024) show labelled counter increments 28x to 31x faster than prometheus and 25x to 29x faster than prometheus-client under 12- to 32-thread contention, and text encoding of 100,000 series 25x faster than prometheus and metrics. fastmetrics' 2026 run of measured 0.1.0 on one thread finds smaller gaps: labelled updates 2.1x faster than prometheus and 3.1x faster than prometheus-client, encoding 2.8x and 1.5x faster, no gain on unlabelled counters, and slower f64 gauges. measured's own timer-histogram row is the slowest or near it on both machines.

**Why tier A:** measured's divan benchmarks are public, with Cargo.lock pinning every crate in the 2024 run and the CPU and thread count stated, but no rustc version. fastmetrics, an unrelated metrics crate, reran the comparison with public criterion code, rustc 1.100.0 and an Apple M1 Pro stated, with no lockfile.

## Use it when

- Hot paths update labelled counters or histograms whose label values come from a fixed set (enums, a known list of routes)
- Services with many threads updating the same metric vector, where prometheus's RwLock-guarded HashMap and prometheus-client's family map contended in measured's run
- Scrapes of tens of thousands of series, where measured encoded 25x faster than prometheus and metrics-exporter-prometheus

## Skip it when

- You update one unlabelled metric through a held handle: every crate in fastmetrics' run took about 2.2-2.3 ns per counter increment except metrics
- Most of your observations are timers on a single unlabelled histogram: measured was 2.8x slower than metrics on the Ryzen and slowest on the M2 Max
- You use the metrics facade so libraries can emit metrics without choosing a backend: measured is its own API
- You are on a toolchain older than 1.98

## How it is fast

Labels are typed: enums with a fixed set of values and strings interned with lasso are encoded to compact integers. Dense metric vectors use those integers as indices into one array of series stored back to back, and sparse vectors hash the integers with FxHash into a sharded map, so a labelled update does no string hashing, no Vec of label strings and no per-series Arc. The text encoder writes into a reusable buffer.

## What it costs

- Label types must be declared ahead of time (derive macros for label groups and fixed-cardinality enums); arbitrary runtime label sets need a sparse vector or an interner
- A separate API from prometheus, prometheus-client and the metrics facade; migrating means re-declaring every metric
- Pre-1.0 history with breaking releases; 0.1 needs Rust 1.98

## Problems with the evidence

- measured's own tables are from 0.0.22 in July 2024 and were not rerun for the 0.1.0 rewrite (October 2026); the only numbers for 0.1.0 are fastmetrics'
- The 25x-31x counter gaps come from every thread hitting 18 label groups at once with a label lookup per call; single-threaded in fastmetrics' run the gap was 2.1x to 3.1x
- In measured's counter benchmark, prometheus and metrics build label slices from strings on every call, which is how their documentation shows labelled use; with handles cached ahead of the loop, metrics was 3% faster than measured in fastmetrics' run (12.667 vs 13.078 ns)
- fastmetrics is a competing crate and leads most of its own tables; measured is second in most of them
- No rustc version for measured's run; no lockfile and no OS for fastmetrics' run

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> Increment a counter. Keyed with 2 labels and 18 distinct label groupings (6 * 3). Runs concurrently among multiple threads. Medium contention.
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> #### Linux Ryzen 9 7950x (32 Threads)  ``` Timer precision: 41 ns counters              fastest       │ slowest       │ median        │ mean          │ samples │ iters ├─ measured           60.55 ns      │ 190.3 ns      │ 147.5 ns      │ 149.2 ns      │ 504     │ 50400000 ├─ measured_sparse    380.4 ns      │ 538.5 ns      │ 497.9 ns      │ 495.6 ns      │ 504     │ 50400000 ├─ metrics            …
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> #### Macbook Pro M2 Max (12 Threads)  ``` Timer precision: 41 ns counters              fastest       │ slowest       │ median        │ mean          │ samples │ iters ├─ measured           79.55 ns      │ 243.9 ns      │ 154.7 ns      │ 154.7 ns      │ 504     │ 50400000 ├─ measured_sparse    396.3 ns      │ 551.6 ns      │ 488.4 ns      │ 486.6 ns      │ 504     │ 50400000 ├─ metrics            8…
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> * `no_cardinality` - Start a timer and immediately stop it, record that time into a single histogram (no labels). Runs concurrently among multiple threads. Very high contention.
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> │  ├─ measured           212.4 ns      │ 402.9 ns      │ 346.6 ns      │ 342.5 ns      │ 512     │ 51200000 │  ├─ measured_sparse    382.5 ns      │ 586.6 ns      │ 510 ns        │ 506.3 ns      │ 512     │ 51200000 │  ├─ metrics            745.5 ns      │ 998.9 ns      │ 847.1 ns      │ 848.7 ns      │ 512     │ 51200000 │  ├─ prometheus         1.509 µs      │ 1.779 µs      │ 1.662 µs      │ 1.6…
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

>    ├─ measured           3.636 µs      │ 7.291 µs      │ 7.143 µs      │ 6.945 µs      │ 504     │ 50400000    ├─ metrics            1.733 µs      │ 2.053 µs      │ 2 µs          │ 1.988 µs      │ 504     │ 50400000    ├─ prometheus         1.81 µs       │ 5.23 µs       │ 5.121 µs      │ 4.882 µs      │ 504     │ 50400000    ╰─ prometheus_client  1.813 µs      │ 2.271 µs      │ 2.194 µs      │ 2.1…
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> Encode a counter family into a prometheus text format. With the extra dimension of number of counters in the counter family.
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> │  ╰─ 100000          2.486 ms      │ 3.594 ms      │ 2.566 ms      │ 2.604 ms      │ 100     │ 1000
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> │  ╰─ 100000          63.26 ms      │ 77.02 ms      │ 65.06 ms      │ 65.96 ms      │ 100     │ 1000
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> │  ╰─ 100000          62.62 ms      │ 67.59 ms      │ 65.59 ms      │ 65.49 ms      │ 100     │ 1000
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

>    ╰─ 100000          5.184 ms      │ 5.347 ms      │ 5.265 ms      │ 5.261 ms      │ 100     │ 1000
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/README.md)

> name = "measured" version = "0.0.22"
>
> — [github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8…](https://github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8859a4523fad7/Cargo.lock)

> name = "prometheus" version = "0.13.3"
>
> — [github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8…](https://github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8859a4523fad7/Cargo.lock)

> name = "prometheus-client" version = "0.22.2"
>
> — [github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8…](https://github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8859a4523fad7/Cargo.lock)

> counter_vec.with_label_values(&[kind.to_str(), route]).inc();
>
> — [github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8…](https://github.com/conradludgate/measured/blob/34880799a344bf77fcf448e58ea8859a4523fad7/core/benches/counters.rs)

> `measured` first encodes label values into compact integers. Dense vectors use these integers
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/core/src/docs/details.rs)

> - Hardware: Apple M1 Pro - Toolchain: rustc 1.100.0 (0ef1bc386 2026-11-09)
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> counter(u64)::inc/metrics                         time:   [7.5099 ns 7.5893 ns 7.6778 ns] counter(u64)::inc/measured                         time:   [2.2583 ns 2.2959 ns 2.3496 ns] counter(u64)::inc/prometheus                         time:   [2.2976 ns 2.3292 ns 2.3661 ns] counter(u64)::inc/prometheus_client                         time:   [2.1800 ns 2.1994 ns 2.2209 ns]
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> gauge(f64)::inc_by/measured                         time:   [11.381 ns 11.836 ns 12.358 ns]
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> gauge(f64)::inc_by/prometheus_client                         time:   [6.2138 ns 6.3652 ns 6.5513 ns]
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> family with custom labels/metrics_cached                         time:   [12.122 ns 12.667 ns 13.510 ns] family with custom labels/metrics_dynamic                         time:   [111.66 ns 113.93 ns 116.69 ns] family with custom labels/measured                         time:   [12.775 ns 13.078 ns 13.478 ns] family with custom labels/prometheus                         time:   [26.306 ns 26.917 ns …
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> text::encode/metrics_exporter_prometheus (prometheus 0.0.4): 100 metrics * 100 times                         time:   [39.657 ms 41.512 ms 44.426 ms] text::encode/measured (prometheus 0.0.4): 100 metrics * 100 times                         time:   [2.1261 ms 2.1715 ms 2.2288 ms] text::encode/prometheus (prometheus 0.0.4): 100 metrics * 100 times                         time:   [6.0765 ms 6.1496 ms …
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/README.md)

> measured = "0.1.0"
>
> — [github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd47…](https://github.com/koushiro/fastmetrics/blob/f4d10a9ced455866ddf99cf6f3bd4786a36170c1/benchmarks/Cargo.toml)

> rust-version = "1.98"
>
> — [github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba…](https://github.com/conradludgate/measured/blob/b72e05d8be0684b08b5d37777dba44831b09b73d/core/Cargo.toml)

</details>
