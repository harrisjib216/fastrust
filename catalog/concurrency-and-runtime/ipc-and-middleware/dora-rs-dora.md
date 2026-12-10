# dora-rs (dataflow robotics framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Inter-process communication and messaging middleware](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (Python, C and C++ node APIs)` · `Apache-2.0` · 🟢 active

> Dataflow framework for robotics with Arrow messages and shared memory; much faster than ROS 2 for multi-megabyte messages in its own benchmark, slower than ROS 2 at 4-40 KB.

| | |
|---|---|
| **Beats** | ROS 2 with rclpy (Python) and rclcpp (C++) on its default Fast DDS middleware |
| **Claimed result** | README: '10-17x faster than ROS2 Python'. dora-benchmark CPU table, average latency in µs per message at 8 B, 4 KB, 40 KB, 400 KB, 4 MB and 40 MB: Dora Python 398, 824, 844, 864, 1170, 3187 vs ROS2 Python 428, 341, 473, 1201, 18422, DNF; Dora Rust 104, 347, 428, 349, 889, 2523 vs ROS2 C++ 279, 283, 321, 349, 20899, DNF. ROS 2 Python's latency is 1.08x, 0.41x, 0.56x, 1.39x and 15.7x Dora Python's; ROS 2 C++'s is 2.7x, 0.82x, 0.75x, 1.0x and 23.5x Dora Rust's (derived from page data). |
| **Workload** | One publisher and one subscriber node on the same machine, a timestamp in the first bytes of each payload, 1,000 samples per payload size from 8 B to 40 MB at a 20 ms publish interval; Python nodes on both frameworks for the Python comparison, Rust nodes against rclcpp for the native one. A separate table measures GPU-to-GPU CUDA IPC handles. |
| **Metric** | latency |
| **Toolchain** | dora run with a fresh daemon per run, dora built from a feat/unix-domain-sockets branch; ROS 2 Humble or Jazzy containers; rustc not stated |
| **Measured** | 2026-04-14 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (x86_64, ARM64, ARM32) first-class; macOS ARM64; Windows x86_64 best effort |
| **Install** | cargo install dora-cli; pip install dora-rs |
| **Links** | [repository](https://github.com/dora-rs/dora) · [documentation](https://docs.rs/dora-node-api) · [benchmark](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md) |

## Verdict

The '10-17x faster than ROS2 Python' headline matches only multi-megabyte messages: in the project's own table, Dora Python is 15.7x faster than ROS 2 Python at 4 MB, and ROS 2 could not keep up at 40 MB. At 4 KB and 40 KB ROS 2 Python was faster than Dora Python (341 vs 824 µs), and ROS 2 C++ beat Dora Rust from 4 KB to 40 KB. An independent 2026 paper (Retriever) also found dora faster than process-based ROS 2 in a latency sweep, but published only a plot.

**Why tier C:** First-party: the benchmark code is public (dora-rs/dora-benchmark) and the results are text tables, but no CPU, OS or rustc version is stated and the April 2026 run used a pre-release Unix-domain-socket branch of dora.

## Use it when

- Nodes pass camera frames, point clouds or tensors of megabytes on one machine, where dora's table shows ROS 2 15x to 24x slower or failing
- Python nodes exchanging large arrays, where Arrow avoids per-message serialization

## Skip it when

- Messages of a few to a few tens of kilobytes, where ROS 2 (Python and C++) had lower latency in dora's own run
- You depend on the ROS 2 ecosystem of drivers, tools and message types; dora's ROS 2 bridge is marked experimental
- Data already lives on the GPU: with CUDA IPC handles all frameworks were within about 100 µs in the same benchmark

## How it is fast

Messages are Apache Arrow arrays, so nodes in different languages read the same bytes without CDR serialization; large messages go through shared memory so the receiver maps the sender's pages instead of copying them. ROS 2 serializes each message with CDR and copies it through the DDS stack, which the dora authors blame for ROS 2's collapse at 4 MB and above.

## What it costs

- A different programming model (YAML dataflows, operators and nodes) and a smaller ecosystem than ROS 2.
- Shared memory only within one machine; cross-machine traffic goes over Zenoh.

## Problems with the evidence

- All numbers in text are first-party, from one unnamed machine; the only independent comparison found (the Retriever paper below) is a plot without numbers.
- The 2026 run used an unreleased Unix-domain-socket branch of dora; the original 2023 '10-17x' figure was a chart for 40 MB messages only, with no numbers in text.
- The project's own March 2026 audit lists the 10-17x claim as unsubstantiated, with no ROS 2 comparison benchmark in the repository at the time.
- Dora's latency is not flat from 4 KB to 4 MB in this table (347 to 889 µs for Rust), despite the README's 'flat latency' line.
- Averages only for the CPU table; ROS 2's large-message failures are partly Fast DDS defaults that can be tuned.
- Independent: the Retriever paper (arXiv 2607.17213, July 2026, Stanford, MIT and Northeastern authors who use dora as one transport backend and do not develop it) ran a producer-consumer latency sweep over payload sizes and reported Retriever on dora, which closely matched native dora-rs, faster than process-based ROS 2 Python and C++ nodes; the results are only a log-log plot with no numbers in text or hardware stated, and a single-process ROS 2 C++ components baseline was plotted separately.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-10</summary>

> **10-17x faster than ROS2 Python** -- 100% Rust internals with zero-copy shared memory IPC for messages >4KB, flat latency from 4KB to 4MB payloads
>
> — [github.com/dora-rs/dora/blob/9bd2d96c04217c8695b59ee64f0d53fba9a061…](https://github.com/dora-rs/dora/blob/9bd2d96c04217c8695b59ee64f0d53fba9a061ce/README.md)

> - **10-17x ROS2 claim**: credible but no ROS2 comparison benchmarks in repo
>
> — [github.com/dora-rs/dora/blob/9bd2d96c04217c8695b59ee64f0d53fba9a061…](https://github.com/dora-rs/dora/blob/9bd2d96c04217c8695b59ee64f0d53fba9a061ce/docs/audit-report-2026-03-13.md)

> Latency benchmark with Python API for both framework, sending 40M of random bytes.
>
> — [github.com/dora-rs/dora/blob/b56884441c249ed5d0a6e4d066dea16a246d57…](https://github.com/dora-rs/dora/blob/b56884441c249ed5d0a6e4d066dea16a246d578d/README.md)

> Values are average latency in µs per message, 1000 samples per bracket.
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | Size | Dora Rust | Dora Python | ROS2 C++ | ROS2 Python |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | 8 B | **104** | 398 | 279 | 428 |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | 4 KB | 347 | 824 | **283** | 341 |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | 40 KB | 428 | 844 | **321** | 473 |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | 400 KB | **349** | 864 | 349 | 1201 |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | 4 MB | **889** | 1170 | 20899 | 18422 |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> | 40 MB | **2523** | 3187 | DNF | DNF |
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> ROS2 C++ and ROS2 Python both failed to sustain the 20 ms publish rate at 40 MB
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> FastDDS+CDR serialization of variable-size arrays is quadratic-ish at large sizes.
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> **Dora uses Unix domain sockets** for local IPC
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> (everyone within ~100 µs)
>
> — [github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa…](https://github.com/dora-rs/dora-benchmark/blob/ef3bd8341d22d186e0e42d7079aa7e2be24ff1bb/README.md)

> Retriever: Composing the Perception-Reasoning-Action Loop for Long-Horizon Manipulation
>
> — [arxiv.org/html/2607.17213v2](https://arxiv.org/html/2607.17213v2)

> Retriever with the Dora backend closely matches native Dora and is faster than ROS 2 process-based Python/C++ baselines.
>
> — [arxiv.org/html/2607.17213v2](https://arxiv.org/html/2607.17213v2)

> The comparison includes Retriever in one process, across processes, and with Dora, alongside native dora-rs and ROS 2 C++/Python baselines.
>
> — [arxiv.org/html/2607.17213v2](https://arxiv.org/html/2607.17213v2)

> This producer--consumer benchmark isolates abstraction overhead rather than full robot throughput.
>
> — [arxiv.org/html/2607.17213v2](https://arxiv.org/html/2607.17213v2)

</details>
