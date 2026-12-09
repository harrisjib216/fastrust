# pygrpc-native (gRPC server for Python with a Rust HTTP/2 core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3) with a grpcio-compatible Python API` · `Apache-2.0` · 🟢 active

> Drop-in gRPC server for Python doing HTTP/2 in Rust outside the GIL; 1.45x grpcio's calls/s from one client and 5.1x from 32, but slower at 1 MiB payloads.

| | |
|---|---|
| **Beats** | grpcio 1.85.1's grpc.server() and grpc.aio.server() (C-core HTTP/2 with Python-side call handling) |
| **Claimed result** | Calls/s, empty unary handler, 1 client thread / 32 client threads: grpc.server() 7,449 / 11,192; grpc.aio.server() 4,766 / 10,214; pygrpc_native.server() 10,790 / 56,834; pygrpc_native.aio.server() 9,736 / 60,869. Unary at 8x4 by payload (64 B / 1 MiB): grpc sync 11,335 / 5,779 vs pygrpc_native.server() 55,531 / 4,496. README: about 1.5x from one client thread and about 5x from 32 |
| **Workload** | benchmarks/echo.py: an empty unary (and server-streaming) handler called by grpcio clients on the same machine for 5 s per run, at 1x1, 4x4 and 8x4 client processes x threads, payloads 64 B to 1 MiB. |
| **Metric** | throughput |
| **Hardware** | Apple M4 Pro (14 cores) |
| **OS** | macOS 27.0.1 |
| **Toolchain** | Python 3.12.15, grpcio 1.85.1, pygrpc-native 0.8.0 |
| **Last commit** | 2026-12-07 |
| **Platforms** | CPython wheels for Linux and macOS |
| **Install** | pip install pygrpc-native |
| **Links** | [repository](https://github.com/LMCache/pygrpc-native) · [documentation](https://pypi.org/project/pygrpc-native/) · [benchmark](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md) |

## Verdict

With an empty unary handler on an Apple M4 Pro, pygrpc_native.server() answers 10,790 calls/s against grpc.server()'s 7,449 from one client thread (1.45x), and 56,834 against 11,192 from 32 client threads (5.1x), matching the README's 'about 1.5x' and 'about 5x'. The benchmark README also reports where it loses: at 1 MiB payloads grpcio's sync server was faster in all five runs, and for 1024 slow token streams the aio servers are tied.

**Why tier A:** First-party, but the benchmark script is in the repository with the command lines, and the CPU, OS, Python, grpcio and pygrpc-native versions and median-of-five method are stated.

## Use it when

- A Python gRPC service is CPU-bound on request handling overhead with many concurrent clients
- You want the gain without changing servicers, interceptors or generated code

## Skip it when

- Messages are around 1 MiB or larger: grpcio's sync server was faster there
- You rely on bidirectional streaming or reflection, which fall back to a grpcio server behind it

## How it is fast

HTTP/2 framing, flow control, deadlines and per-call bookkeeping run on Rust threads without the GIL, and the Python servicer is invoked only for the handler body. grpcio's C-core does HTTP/2 but hands each call's events to Python one at a time under the GIL, which caps throughput as clients are added.

## What it costs

- Some behaviour differs from grpcio (SO_REUSEPORT default, concurrency limits)
- Only unary and server-streaming are served natively

## Problems with the evidence

- Empty handlers on one machine with clients on the same host; real handlers shrink the relative gain
- An earlier 12x figure on a 40-vCPU Linux container used version 0.1.0

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> With an empty handler it answers about 1.5x as   many calls per second as grpcio from one client thread, and about 5x from   32.
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/README.md)

> | `grpc.server()` | 7,449 | 11,192 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/README.md)

> | `grpc.aio.server()` | 4,766 | 10,214 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/README.md)

> | `pygrpc_native.server()` | 10,790 | 56,834 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/README.md)

> | `pygrpc_native.aio.server()` | 9,736 | 60,869 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/README.md)

> Apple M4 Pro (14 cores), macOS 27.0.1, Python 3.12.15, grpcio 1.85.1, pygrpc-native 0.8.0, median of five runs:
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

> | server | 64 B | 1 KiB | 64 KiB | 1 MiB |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

> | grpc sync | 11,335 | 11,154 | 10,565 | 5,779 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

> | pygrpc_native.server() | 55,531 | 55,199 | 42,717 | 4,496 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

> At 1 MiB grpc sync was faster than every pygrpc-native server, in all five runs.
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

> | grpc aio | 48,602 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

> | pygrpc_native.aio.server() | 50,358 |
>
> — [github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffa…](https://github.com/LMCache/pygrpc-native/blob/d9d7625c8cbefdebf1177134d4ffaeb8b8959f33/benchmarks/README.md)

</details>
