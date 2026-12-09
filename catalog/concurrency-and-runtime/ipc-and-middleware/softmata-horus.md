# HORUS (robotics middleware)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, with Python and C++ bindings` · `Apache-2.0` · 🟢 active

> Robotics middleware that swaps DDS for shared-memory rings: 171 ns cross-process and 3.9x faster than iceoryx2 on small round trips, but its 30x over ROS 2 is cited, not measured.

| | |
|---|---|
| **Beats** | ROS 2 with its default DDS middleware (the REP 2014 reference figure, cited rather than measured); iceoryx2 is the only middleware measured side by side |
| **Claimed result** | IPC latency: 171 ns one-way cross-process vs ROS 2's ~5 µs (REP 2014, cited, not measured), 'roughly 30x'; 91 ns same-process pub/sub, 80 ns 1 pub to 3 subs. Coordinate transforms '10-33x faster than ROS TF2' (no benchmark published). Measured vs iceoryx2, medians: cross-process RTT (8 B) 413 ns vs 1622 ns, 3.9x, 3.4x in the tail; cross-thread RTT 371 ns vs 1716 ns, 4.6x; same-thread (8 B) 55 ns vs 416 ns, 7.6x; same-thread (4 KB) 574 ns vs 550 ns, 0.96x; throughput 37.8 M/s vs 3.0 M/s, 12.8x |
| **Workload** | Topic publish/subscribe latency for small plain-old-data messages (8 B to 4 KB) through shared-memory ring buffers, timed with RDTSC, calibrated overhead subtraction, Tukey IQR outlier fences and bootstrap confidence intervals: same-thread, cross-thread and cross-process round trips, MPMC receive cost, and throughput in one loop; plus zero-copy image frames of 4 KB to 2 MB. |
| **Metric** | latency (median and p99, ns) and messages per second |
| **Hardware** | Intel i9-14900K for the headline table; Intel Core i7-10750H @ 2.60 GHz (powersave governor) for the tables in benchmarks/README.md |
| **OS** | Linux (not stated further) |
| **Toolchain** | cargo run --release -p horus_benchmarks; rust-version 1.90 or later |
| **Measured** | 2026 |
| **Last commit** | 2026-09-28 |
| **Platforms** | Linux primarily; install scripts for Windows (install.ps1) are also provided |
| **Install** | install.sh / install.ps1 for the horus CLI, then horus new && horus run; Python bindings build from source until 0.4.x reaches PyPI |
| **Links** | [repository](https://github.com/softmata/horus) · [documentation](https://docs.horusrobotics.dev) · [benchmark](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md) |

## Verdict

The headline 'roughly 30x' over ROS 2 sets HORUS's 171 ns cross-process latency against a ~5 µs ROS 2 figure the README cites from REP 2014 and says it does not measure, and the '10-33x faster than ROS TF2' transform claim has no benchmark in the repository. What is measured head to head is iceoryx2, another shared-memory middleware, where HORUS is 3.9x faster on an 8-byte cross-process round trip and 12.8x on throughput but about even at 4 KB, so the speed comes from shared-memory rings rather than being a measured win over ROS 2.

**Why tier C:** First-party; the harnesses (all_paths_latency, iceoryx2_comparison) are in the repository and the CPU is named, but the ROS 2 side is a cited constant and the headline i9-14900K table has no published raw percentiles.

## Use it when

- Control loops with small, fixed-size messages where microseconds of IPC latency matter
- Rust, Python and C++ nodes that should share memory directly on one machine

## Skip it when

- You depend on the ROS 2 ecosystem (packages, rviz, bag tooling, DDS interop across machines)
- Bulk payloads sent by value: at 4 KB HORUS is even with iceoryx2, and the README says to use its pool-backed types instead
- You need a speedup over ROS 2 measured on your own hardware: none is published

## How it is fast

Topics are lock-free ring buffers in shared memory carrying fixed-size POD messages, so publishing is a copy into the ring and an atomic publish with no serialization or network stack; large payloads (images, point clouds, tensors) live in a shared-memory pool and only a 224-byte descriptor goes on the topic, and a deterministic scheduler runs nodes in one process where possible.

## What it costs

- Fixed-size POD messages: variable-length data needs the pool-backed types or a different design
- A young, single-vendor stack (0.4.x) rather than the ROS 2 standard
- Image::new zero-fills each frame (~82 us at 1080p) so pool slots are scrubbed between processes

## Problems with the evidence

- The ROS 2 number is cited from REP 2014, not measured; the README says a binary that synthesised ROS 2, CycloneDDS and FastDDS results from constants was deleted
- '10-33x faster than ROS TF2' appears twice in the README with no benchmark behind it
- The headline table (i9-14900K) and the benchmarks/README.md tables (i7-10750H) come from different machines and are not comparable row to row
- An earlier iceoryx2 comparison (6.3x / 2.1x / 4.3x) was withdrawn because the two sides used different topologies; the current table is the corrected one

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> | IPC latency | **171 ns** one-way, cross-process (`cross_process_benchmark`) | ~5 µs (REP 2014)                            |
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> Measured with RDTSC cycle counting, Tukey IQR outlier filtering, bootstrap 95% CIs on Intel i9-14900K.
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> | Same-process pub/sub | **91 ns**  | producer-side `send()` | | Cross-process        | **171 ns** | end-to-end, one-way    | | 1 pub → 3 subs       | **80 ns**  | producer-side `send()` |
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> taken on an Intel Core i7-10750H @ 2.60 GHz under the `powersave` governor. The two sets are not comparable row to row
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> end-to-end cross-process 171 ns — the harder case for HORUS, and therefore the conservative comparison — that is roughly **30x**. HORUS does not measure ROS 2 itself, and no longer ships a benchmark that quotes it
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> // Lock-free coordinate transforms (10-33x faster than ROS TF2)
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> | Same-thread (8 B)         |   55 ns   |  416 ns  | **7.6x**  | **5.8x** | | Cross-thread RTT (8 B)    |  371 ns   | 1716 ns  | **4.6x**  | **3.9x** | | Cross-process RTT (8 B)   |  413 ns   | 1622 ns  | **3.9x**  | **3.4x** |
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> | Same-thread (4 KB)        |  574 ns   |  550 ns  | 0.96x     | 0.93x    |
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> | Throughput (same loop)    | 37.8 M/s  |  3.0 M/s | **12.8x** | —        |
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> This table replaces one claiming 6.3x / 2.1x / 4.3x.
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

> zero-initialises the buffer, which for a 1920x1080 frame costs ~82 us.
>
> — [github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b51938…](https://github.com/softmata/horus/blob/39dfb3e713158fb0fc3674ead24ec3b5193805d2/README.md)

</details>
