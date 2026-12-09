# flashmap (single-writer, eventually consistent concurrent map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> evmap-style left-right concurrent hash map with near Arc<HashMap>-cost reads that out-scales dashmap on almost read-only workloads and falls well behind it once writes are more than occasional.

| | |
|---|---|
| **Beats** | dashmap (sharded RwLock map), with evmap and flurry also charted; no Mutex/RwLock<HashMap> baseline is shown |
| **Claimed result** | Charts only: almost read-only workload (2500 reads per 1 write) and read-heavy workload (50 reads per 1 write) on a 12-core Ryzen 5900X; no numeric speedup stated |
| **Workload** | conc-map-bench / bustle mixed read-write workloads at 2500:1 and 50:1 read-write ratios, 1-35 threads |
| **Metric** | throughput (op/s) and latency vs thread count |
| **Hardware** | AMD Ryzen 9 5900X, 12 cores / 24 threads |
| **Measured** | 2022-07 |
| **Last commit** | 2026-02-08 |
| **Platforms** | Any std target; reads are wait-free only on platforms with the needed atomics |
| **Install** | cargo add flashmap |
| **Links** | [repository](https://github.com/Cassy343/flashmap) · [documentation](https://docs.rs/flashmap) · [benchmark](https://github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0698734a/README.md) |

## Verdict

The charts back the claim only for its stated niche: at 2500 reads per write flashmap reaches roughly 1.5-1.9e8 op/s against about 1e8 for dashmap past 16 threads, but at 50 reads per write it plateaus near 2-3e7 op/s while dashmap climbs to about 9e7, because writes must go through a mutex around the single writer. Readers also see writes only after their next guard, which dashmap does not impose.

**Why tier D:** First-party; the CPU and the harness (conc-map-bench, a modified bustle) are named, but every result is a chart image with no numbers in text, and no rustc version or raw data is published.

## Use it when

- Configuration, routing or lookup tables read on every request and changed rarely
- Writes can be batched from one thread and readers tolerate seeing them slightly late

## Skip it when

- Frequent small writes or writes from many threads: dashmap was several times faster at 50 reads per write
- Readers need to see a write immediately after it is made

## How it is fast

Keeps two copies of the map (the evmap left-right scheme): readers read one copy without locks or atomic read-modify-write in the common case, while the single writer mutates the other copy and swaps them on publish.

## What it costs

- Two copies of the map: about double the memory
- Single writer; multi-thread writes need an external mutex
- Eventual consistency for readers

## Problems with the evidence

- Results are chart images only; no tables or raw data
- Benchmarks compare other concurrent maps, not the Mutex/RwLock<HashMap> default
- Throughput drops sharply around 30 threads in the almost-read-only chart; the README says the cause was not determined

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Four performance charts are shown below. First is an almost read-only workload (2500 reads per 1 write), and the second is a read-heavy workload (50 reads per 1 write).
>
> — [github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0…](https://github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0698734a/README.md)

> These benchmarks were performed on an AMD 9 Ryzen 5900X 12-core CPU (12 physical cores, 24 logical cores), which uses the x86-64 architecture.
>
> — [github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0…](https://github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0698734a/README.md)

> In the second use-case, both `flashmap` and `evmap` suffer as concurrency increases. This is because they are single-writer maps, so in order for multiple threads to write concurrently the writer needs to be wrapped in a mutex.
>
> — [github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0…](https://github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0698734a/README.md)

> The trade-offs for extremely cheap reads are that a write can only be executed from one thread at a time, and eventual consistency.
>
> — [github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0…](https://github.com/Cassy343/flashmap/blob/a36e33d214fbb6de61d551a6fc1b95fa0698734a/README.md)

</details>
