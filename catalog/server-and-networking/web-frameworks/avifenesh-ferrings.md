# ferrings (io_uring HTTP and TCP transport for Node.js, in Rust through napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (io_uring via napi-rs) with a JavaScript/TypeScript API` · `MIT OR Apache-2.0` · 🟢 active

> io_uring transport for Node.js in Rust: 2.0-2.5x the throughput of Node's http and net on loopback, with about half the syscalls per connection.

| | |
|---|---|
| **Beats** | Node.js v26.4.0's built-in http and net modules (libuv on epoll) |
| **Claimed result** | Loopback, 5,000 requests per case: fixed-response HTTP 17,302 vs 6,886 req/s (2.51x), p50 2.770 vs 8.054 ms, p99 16.731 vs 29.053 ms; TCP echo native worker 20,794 vs 8,869 req/s (2.34x) with p99 25.923 vs 13.386 ms; Node-style TCP facade 17,725 req/s (2.00x); 37-57% fewer server syscalls per connection |
| **Workload** | Fixed-response HTTP and TCP echo servers on loopback, 5,000 completed requests per case, server syscalls counted with strace -f -c; multishot accept/recv with provided buffer rings, zero-copy receive disabled |
| **Metric** | requests per second, latency percentiles, syscalls per connection |
| **Hardware** | Intel Core Ultra 9 275HX |
| **OS** | Linux 7.0.0-27-generic |
| **Toolchain** | Node v26.4.0, npm 11.17.0, Rust 1.96.0; ferrings 0.2.49 |
| **Measured** | 2026-06-29 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux with io_uring (8 MiB locked-memory limit used in the benchmark) |
| **Install** | npm install @avifen/ferrings |
| **Links** | [repository](https://github.com/avifenesh/ferrings) · [benchmark](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md) |

## Verdict

On loopback, a fixed-response HTTP server reached 17,302 req/s against Node http's 6,886 (2.51x) with lower p50 and p99 latency, and TCP echo 17,725-20,794 req/s against Node net's 8,869 (2.00-2.34x), with 37-57% fewer server syscalls per connection. One blemish: the native echo worker's p99 was 25.923 ms against Node net's 13.386 ms.

**Why tier A:** First-party, but the benchmark scripts are in the repository and the CPU, kernel, Node.js, npm and Rust versions, request counts and syscall tracing method are stated.

## Use it when

- High-concurrency Node services on Linux where syscall overhead dominates
- Simple HTTP or TCP servers that can use its own server API or TCP facade

## Skip it when

- Non-Linux hosts or kernels without io_uring
- Apps that depend on the full Node http module and its middleware ecosystem

## How it is fast

Accepts and receives with io_uring multishot operations and kernel-provided buffer rings, batching events across the napi boundary, so a connection costs about half the syscalls of libuv's epoll loop.

## What it costs

- Linux-only native addon; 0.x API may change

## Problems with the evidence

- First-party, loopback only, 5,000 requests per case
- Native TCP echo had a worse p99 than Node net in the same run

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> On Node `v26.4.0` it reached **2.51x** Node `http` throughput, **2.34x** Node `net` throughput on the native TCP path, **2.00x** throughput through the Node-style TCP facade, **2.02x** with facade batch sends, and **37-57% fewer server syscalls per completed connection** on the same host.
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> Setup: Node `v26.4.0`, npm `11.17.0`, Rust `1.96.0`, Linux `7.0.0-27-generic`, Intel Core Ultra 9 275HX, loopback traffic, 5,000 completed requests per case, `strace -f -c`, and an 8 MiB locked-memory limit.
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> | Fixed-response HTTP | Node `http` | `UringHttpServer` | 6,886 | 17,302 | **2.51x throughput**, **66% lower p50**, **42% lower p99**, **57% fewer syscalls/conn** |
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> | Node `http` | 6,886 | 8.054 | 16.280 | 29.053 | 9.665 | libuv/epoll |
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> | ferrings HTTP | 17,302 | 2.770 | 7.954 | 16.731 | 4.169 | `io_uring` accept/recv + provided buffers |
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> | Node `net` TCP echo | 8,869 | 6.770 | 10.251 | 13.386 | 9.474 | libuv/epoll |
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> | ferrings native TCP echo | 20,794 | 2.647 | 3.988 | 25.923 | 4.355 | native echo worker + provided buffers |
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

> | ferrings TCP facade | 17,725 | 3.178 | 5.069 | 20.459 | 5.915 | Node-style JS facade + batched native events |
>
> — [github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b90808…](https://github.com/avifenesh/ferrings/blob/c99f793f9e19e48ff143d64643b908087467795d/README.md)

</details>
