# aquatic (aquatic_udp BitTorrent tracker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [BitTorrent trackers](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Multithreaded in-memory BitTorrent tracker (UDP, HTTP, WebTorrent); aquatic_udp serves 1.24-1.37x opentracker's request rate on 16 cores in its author's load test.

| | |
|---|---|
| **Beats** | opentracker (the C open BitTorrent tracker, commit 110868e); chihaya (Go) also measured |
| **Claimed result** | Average responses per second, best result: 16 cores aquatic_udp 2,037,713 (mio) and 2,258,321 (io_uring) vs opentracker 1,645,828 and chihaya 127,256; 1 core 186,939 and 226,065 vs opentracker 190,540; 1.24x and 1.37x over opentracker at 16 cores (ratios derived from page data) |
| **Workload** | aquatic_udp_load_test against each tracker with aquatic_bencher --cpu-mode subsequent-one-per-pair, 1 to 16 cores |
| **Metric** | Average UDP tracker responses per second (best result) |
| **Hardware** | Hetzner CCX63: 48 dedicated vCPUs (AMD Milan Epyc 7003) |
| **OS** | Debian 12.4, Linux 6.5.10 |
| **Toolchain** | rustc 1.76.0 (GCC 12.2.0 for opentracker, Go 1.19.8 for chihaya) |
| **Measured** | 2024-02-10 |
| **Last commit** | 2026-07-13 |
| **Platforms** | aquatic_udp on Unix-like systems; aquatic_http and aquatic_ws need Linux 5.8 or later |
| **Install** | cargo install aquatic_udp (or build from the repository) |
| **Links** | [repository](https://github.com/greatest-ape/aquatic) · [documentation](https://docs.rs/aquatic_udp) · [benchmark](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md) |

## Verdict

The February 2024 load test, with tracker commits, OS, compilers and a 48-vCPU Hetzner host stated, shows aquatic_udp at 2,037,713 responses/s (mio) and 2,258,321 (io_uring) on 16 cores against 1,645,828 for opentracker, about 1.24x and 1.37x, and far ahead of chihaya. At one to four cores the mio build is level with opentracker (186,939 vs 190,540 on one core), so the lead is in multi-core scaling and the io_uring backend, not per-core efficiency.

**Why tier A:** Automated benchmark harness (aquatic_bencher) in the repository, with commits, rustc/GCC/Go versions, OS and hardware listed; run by the aquatic author.

## Use it when

- Public trackers with hundreds of thousands of announces per second on many cores
- You want Prometheus metrics and IPv4/IPv6 in one daemon

## Skip it when

- Small trackers on one or two cores, where opentracker is just as fast
- HTTP or WebTorrent tracking on kernels older than Linux 5.8

## How it is fast

Splits work between socket workers that handle connections and parsing and swarm workers that each own a shard of the torrent table, keeps all state in memory, and can optionally use io_uring for batched UDP I/O.

## What it costs

- The io_uring backend is an experimental feature that needs Linux 6.0 or later
- All state is in memory and lost on restart

## Problems with the evidence

- Run by the aquatic author with aquatic's own load generator
- No per-core advantage over opentracker at 1-4 cores with the mio backend

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> High-performance open BitTorrent tracker
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/README.md)

> Hetzner CCX63: 48 dedicated vCPUs (AMD Milan Epyc 7003)
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> | Debian | 12.4 |
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> | rustc | 1.76.0 |
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> | GCC | 12.2.0 |
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> | go | 1.19.8 |
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> Benchmarks were run using aquatic_bencher, with `--cpu-mode subsequent-one-per-pair`.
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> <th>1</th>             <td><span title="socket workers: 1, avg cpu utilization: 95.3%">186,939</span></td>             <td><span title="socket workers: 1, avg cpu utilization: 95.3%">226,065</span></td>             <td><span title="workers: 1, avg cpu utilization: 95.3%">190,540</span></td>
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

> <th>16</th>             <td><span title="socket workers: 16, avg cpu utilization: 1126%">2,037,713</span></td>             <td><span title="socket workers: 16, avg cpu utilization: 1109%">2,258,321</span></td>             <td><span title="workers: 16, avg cpu utilization: 1422%">1,645,828</span></td>             <td><span title="avg cpu utilization: 487%">127,256</span></td>
>
> — [github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ff…](https://github.com/greatest-ape/aquatic/blob/a2ddc4b323c5aaf844ce32b655b0ffc8c4836cde/documents/aquatic-udp-load-test-2024-02-10.md)

</details>
