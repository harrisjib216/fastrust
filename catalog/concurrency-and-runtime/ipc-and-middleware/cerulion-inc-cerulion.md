# Cerulion (robotics runtime and rmw_cerulion)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust, with Python bindings and a ROS 2 rmw layer` · `AGPL-3.0-only` · 🟢 active

> A Rust robotics runtime with loaned shared-memory messages and a ROS 2 rmw; it measures 4 µs round trips against stock ROS 2's 311 µs at 64 B and 11 ms at 1 MiB, but stays behind raw iceoryx2.

| | |
|---|---|
| **Beats** | ROS 2 Jazzy with rmw_fastrtps_cpp defaults (three node processes), plus ROS 2 composed into one process with intra-process communication |
| **Claimed result** | Round trip p50 / p99 at 100 Hz: 64 B, Cerulion 2 worker processes 4.07 µs / 6.61 µs, single process 2.69 µs / 9.41 µs, ROS 2 Jazzy rmw_fastrtps_cpp defaults 311.11 µs / 568.17 µs, ROS 2 composed with intra-process 24.64 µs / 31.47 µs; 1 MiB, 4.08 µs / 7.38 µs vs 11.0 ms / 43.4 ms vs composed 29.79 µs / 36.99 µs; 16 MiB, 4.43 µs / 10.45 µs vs 103.9 ms / 156.9 ms vs composed 33.41 µs / 37.34 µs. ROS 2 Jazzy nodes on rmw_cerulion with loaned messages: 11.12 µs / 37.21 µs at 1 MiB. Raw iceoryx2: 2.42 µs / 3.02 µs at 64 B. About 76x faster than stock ROS 2 at 64 B, 6x faster than composed ROS 2 (derived from page data) |
| **Workload** | A ping, pong and latency node chain exchanging messages of 64 B to 16 MiB at a fixed 100 Hz, timed with an embedded timestamp; five repetitions of 2,000 samples per size. Native Cerulion runs with its always-on Flashback recorder; ROS 2 runs either as three processes with default transports and QoS, composed on one executor with intra-process communication, or over the rmw_cerulion transport with loaned messages. |
| **Metric** | latency (round-trip p50 and pooled p99) |
| **Hardware** | Intel Core Ultra 9 285K (24 cores), performance governor, no real-time tuning; also published for NVIDIA Jetson Orin NX and Apple M4 |
| **OS** | Linux (x86-64 desktop) |
| **Toolchain** | Rust 1.95 or newer; suite SHA a68a2a987; ROS 2 Jazzy |
| **Measured** | 2026-09-16 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Linux x86-64 and ARM64 (including NVIDIA Jetson), macOS on Apple Silicon; rmw_cerulion for ROS 2 Jazzy on Linux |
| **Install** | The install script (cerulion 2.1.0 or later), which also adds rmw_cerulion for ROS 2 Jazzy on Linux |
| **Links** | [repository](https://github.com/cerulion-inc/cerulion) · [documentation](https://docs.cerulion.com) · [benchmark](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md) |

## Verdict

Measured head to head on one desktop, Cerulion's native two-process round trip (4.07 µs at 64 B, 4.08 µs at 1 MiB) is about 76x faster than stock ROS 2 at 64 B and about 2,700x at 1 MiB, and ROS 2 nodes on rmw_cerulion with loaned messages take 11.12 µs at 1 MiB against 11.0 ms. But the largest gaps are against untuned defaults that copy and serialize large messages, the native two-process lane crosses a process boundary once where the ROS 2 lane crosses twice, ROS 2 composed into one process is only about 6x slower (24.64 µs), raw iceoryx2 is faster than Cerulion, and the rmw figure needs code changes to loan messages.

**Why tier A:** First-party, but the latency suite, raw samples and run manifests (git SHA, host, governor) are committed under docs/benchmarks/results, the CPU and governor are stated, the boundary differences between lanes are documented, and rows where others win (iceoryx2) are published.

## Use it when

- Robot software moving large messages (images, point clouds) between nodes, where stock ROS 2 copies and serializes them
- Existing ROS 2 Jazzy nodes that can switch to loaned publishing and the rmw_cerulion transport

## Skip it when

- You can already compose your nodes into one ROS 2 process: the remaining gap is about 6x at 64 B
- Absolute minimum latency on one host: raw iceoryx2 was faster in the same suite
- The AGPL is a problem for your product and the commercial license isn't an option

## How it is fast

Nodes exchange loaned messages in shared memory, so a message of any size is passed by reference with no serialization or receive-side copy, and the runtime wakes the receiving worker directly instead of going through a DDS executor; nodes in the same process group run in one scheduler step with no wake at all.

## What it costs

- AGPL-3.0-only (client crates MIT OR Apache-2.0) with a paid commercial license
- A different node model from rclcpp; the ROS 2 path needs the rmw plugin and loaned publishing for its best numbers

## Problems with the evidence

- One desktop at 100 Hz with no real-time tuning; the README says figures are not a guarantee and the largest gap is against ROS 2 defaults, not a tuned setup
- Lanes differ in process crossings: the native two-process lane crosses once in the timed window, stock ROS 2 twice
- From 1 MiB up, a stock ROS 2 round trip outlasts the 10 ms pacing interval, so requests overlap and inflate its numbers
- The rmw_cerulion figure is for nodes that loan their messages; there is no published figure for nodes that do not

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Round trips, **p50 / p99**, on one x86-64 Linux desktop (24-core Intel Core Ultra 9 285K, performance governor, no real-time tuning) at a nominal 100 Hz.
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md)

> In the timed window, the 2-process native lane crosses processes once and ROS 2 defaults twice
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md)

> | 64 B | 4.07 µs / 6.61 µs | 2.69 µs / 9.41 µs | 311.11 µs / 568.17 µs | 24.64 µs / 31.47 µs | | 1 MiB | 4.08 µs / 7.38 µs | 2.76 µs / 10.74 µs | 11.0 ms / 43.4 ms | 29.79 µs / 36.99 µs | | 16 MiB | 4.43 µs / 10.45 µs | 2.80 µs / 14.23 µs | 103.9 ms / 156.9 ms | 33.41 µs / 37.34 µs |
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md)

> Jazzy nodes on `rmw_cerulion` that publish and take loaned messages read **11.12 µs / 37.21 µs** at 1 MiB, against **11.0 ms / 43.4 ms** on `rmw_fastrtps_cpp` defaults. Loaned publishing is a code change in your nodes, and the package has no figure for nodes that do not loan.
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md)

> The figures come from one desktop and are not a guarantee, and the largest gap is against ROS 2 defaults, not a tuned setup. From 1 MiB up (11.0 ms at 1 MiB), a stock ROS 2 round trip outlasts the 10 ms pacing interval, so requests overlap. Raw iceoryx2 is faster than native Cerulion, at 2.42 µs / 3.02 µs at 64 B
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md)

> Cerulion is AGPL-3.0-only, with a commercial license available.
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/README.md)

> suite SHA `a68a2a987`; sampling n=2000/size/rep; x86-64 Linux desktop (24-core Intel Core Ultra 9 285K), performance governor.
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/docs/benchmarks/results/8a84baf25d5d1710-2026-09-16-fixed100-heroes/HEADLINE.md)

> # fixed100 hero re-measure -- ON pass (k=5)
>
> — [github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882…](https://github.com/cerulion-inc/cerulion/blob/8e1564bb8ccfe4b095291f2b75882f09de6a05e1/docs/benchmarks/results/8a84baf25d5d1710-2026-09-16-fixed100-heroes/HEADLINE.md)

</details>
