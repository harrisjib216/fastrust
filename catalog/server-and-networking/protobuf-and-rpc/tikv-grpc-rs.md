# grpcio (gRPC-rs, Rust bindings to gRPC's C core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust bindings over gRPC's C/C++ core (built from source by grpcio-sys)` · `Apache-2.0` · 🟢 active

> Rust bindings to gRPC's C core; led tonic by up to 1.5x in 2021, but tonic 0.7 matched or beat it in grpc_bench's last wiki run (2022).

| | |
|---|---|
| **Beats** | tonic, multi-threaded Tokio runtime (grpc_bench's rust_tonic_mt): tonic 0.4.1 in April 2021, tonic 0.7.0 in April 2022 |
| **Claimed result** | README: gRPC is 'a high performance, open source universal RPC framework'. grpc_bench 2021-04-13 (Xeon E5-1650 v3, grpcio 0.8.0 vs tonic 0.4.1), req/s rust_grpcio vs rust_tonic_mt: 1 CPU 37320 vs 31947, 2 CPUs 55100 vs 42605, 3 CPUs 72265 vs 49191. grpc_bench 2022-04-23 (same machine, grpcio 0.10.1 vs tonic 0.7.0): 1 CPU 31035 vs 35443 (rust_tonic_st 41546), 2 CPUs 54498 vs 53832, 3 CPUs 68377 vs 64091; average memory 17.37 vs 14.05 MiB, 35.8 vs 17.24 MiB and 25.3 vs 18.16 MiB. Ratios: 1.17x, 1.29x and 1.47x in 2021; 0.88x, 1.01x and 1.07x in 2022; tonic_st 1.34x grpcio on one CPU (derived from page data) |
| **Workload** | grpc_bench unary SayHello RPC served in Docker with the server limited to 1, 2 or 3 CPUs and 512 MB, loaded by ghz on 9 CPUs. 2021: 5 connections, 50 concurrent requests, 100-byte payload, 300 s per suite. 2022: 50 connections, 1,000 concurrent requests, complex_proto request, 30 s warmup and 120 s measured. |
| **Metric** | throughput |
| **Hardware** | Intel Xeon E5-1650 v3 @ 3.50GHz, 32 GB RAM |
| **OS** | Linux, in Docker (Debian-based rust images) |
| **Toolchain** | 2022: rust:1.59 Docker image for both servers, release profile with opt-level 3, codegen-units 1 and LTO, jemalloc; grpcio 0.10.1 (gRPC core 1.44.0) and tonic 0.7.0 with hyper 0.14.18. 2021: rust:1.50 (grpcio 0.8.0) and rust:1.51 (tonic 0.4.1) |
| **Measured** | 2022-04-23 |
| **Last commit** | 2026-10-19 |
| **Platforms** | Linux and macOS are the supported build targets; needs CMake, a C++ compiler and Go or Perl for BoringSSL when built from source |
| **Install** | cargo add grpcio (and a protobuf or prost code generator) |
| **Links** | [repository](https://github.com/tikv/grpc-rs) · [documentation](https://docs.rs/grpcio) · [benchmark](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md) |

## Verdict

grpcio wraps the C core of the official gRPC implementation, and in April 2021 grpc_bench did measure it ahead of tonic 0.4: 1.17x on one server CPU and 1.29x to 1.47x on two and three. By the last run grpc_bench published in its wiki (April 2022, tonic 0.7) the lead was gone: grpcio was 12% slower than tonic on one CPU, 1% ahead on two and 7% ahead on three, with up to twice tonic's memory. tonic's single-threaded build beat grpcio by 1.34x on one CPU.

**Why tier A:** grpc_bench is a public harness maintained independently of both projects; the result pages state the CPU, the harness commit and the load parameters, and the Dockerfiles and Cargo files at that commit pin the Rust version (rust:1.59 image), opt-level 3, LTO and the locked library versions.

## Use it when

- You need gRPC core features or exact behaviour parity with other gRPC-core languages (load-balancing policies, channel arguments) more than a pure-Rust build

## Skip it when

- You picked it for speed: in the newest published grpc_bench wiki run tonic matched it on two and three CPUs and beat it on one
- You want a pure-Rust build, quick compiles or easy cross-compiling: grpcio-sys compiles the gRPC C++ core with CMake
- Memory per process matters: grpcio used up to twice tonic's memory in the same runs

## How it is fast

The HTTP/2 transport, flow control and completion-queue polling run in gRPC's C core, the same engine behind the C++, Python and Ruby implementations; Rust code only builds messages and handles completions. Each CPU gets its own completion-queue poller thread. tonic does the same work in Rust on hyper's h2 and Tokio, and the gap closed as those matured.

## What it costs

- Builds the gRPC C++ core from source: CMake and a C++ toolchain, long first builds, harder cross-compilation
- Unsafe FFI boundary and a C++ dependency to keep patched
- Last crates.io release, 0.13.0, is from August 2023

## Problems with the evidence

- The latest run in the grpc_bench wiki is from April 2022 (grpcio 0.10.1, tonic 0.7.0, Rust 1.59). grpc_bench now posts results to GitHub Discussions, which this entry does not cite; the repository currently benchmarks grpcio 0.13 against tonic 0.14
- Unary calls with a tiny message on a 6-core 2014 Xeon, server capped at three CPUs; streaming and larger messages are not covered
- The 2021 and 2022 runs use different connection counts, concurrency and request payloads, so the change between them is partly the harness
- grpc_bench's own 2022-02-18 run had every Rust server at about 17,000 req/s, a sign that the client, not the servers, was the limit in some runs

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> `gRPC-rs` is a Rust wrapper of [gRPC Core](https://github.com/grpc/grpc). [gRPC](http://www.grpc.io) is a high performance, open source universal RPC framework that puts mobile and HTTP/2 first.
>
> — [github.com/tikv/grpc-rs/blob/06effd8893e941678a0ab4cbfa0fa978c811b9…](https://github.com/tikv/grpc-rs/blob/06effd8893e941678a0ab4cbfa0fa978c811b94f/README.md)

> Benchmarked on: **Intel(R) Xeon(R) CPU E5-1650 v3 @ 3.50GHz, 32G RAM**
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> Commit: `a7ae82c Fri, 9 Apr 2021 12:06:54 +0200 GitHub Merge pull request #116 from LesnyRumcajs/bench-config-in-results`
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> GRPC_BENCHMARK_DURATION=300s GRPC_SERVER_CPUS=<1-3> GRPC_SERVER_RAM=512m GRPC_CLIENT_CONNECTIONS=5 GRPC_CLIENT_CONCURRENCY=50 GRPC_CLIENT_QPS=0 GRPC_CLIENT_CPUS=9 GRPC_REQUEST_PAYLOAD=100B
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> | rust_grpcio        |   37320 |        1.29 ms |        1.54 ms |        1.64 ms |        2.09 ms |  101.85% |      9.96 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> | rust_tonic_mt      |   31947 |        1.51 ms |        2.28 ms |        2.51 ms |        2.97 ms |  101.33% |      3.97 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> | rust_grpcio        |   55100 |        0.86 ms |        1.10 ms |        1.20 ms |        1.68 ms |  204.61% |      14.7 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> | rust_tonic_mt      |   42605 |        1.12 ms |        1.68 ms |        1.86 ms |        2.27 ms |  195.87% |      4.68 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> | rust_grpcio        |   72265 |        0.64 ms |        0.89 ms |        1.09 ms |        2.05 ms |  267.75% |     16.11 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> | rust_tonic_mt      |   49191 |        0.96 ms |        1.44 ms |        1.61 ms |        2.12 ms |  269.38% |      5.12 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2021-04-13-bench-results.md)

> Benchmarked on: **Intel(R) Xeon(R) CPU E5-1650 v3 @ 3.50GHz, 32G RAM**
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> 14a8435 Fri, 22 Apr 2022 10:53:45 +0200 GitHub Update Java version (#232) - GRPC_BENCHMARK_DURATION=120s - GRPC_BENCHMARK_WARMUP=30s - GRPC_SERVER_RAM=512m - GRPC_CLIENT_CONNECTIONS=50 - GRPC_CLIENT_CONCURRENCY=1000 - GRPC_CLIENT_QPS=0 - GRPC_CLIENT_CPUS=9 - GRPC_REQUEST_SCENARIO=complex_proto
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_tonic_st               |   41546 |       23.77 ms |       26.06 ms |       28.66 ms |       33.24 ms |  101.05% |     12.03 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_tonic_mt               |   35443 |       27.98 ms |       12.08 ms |       13.37 ms |      668.38 ms |  101.02% |     14.05 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_grpcio                 |   31035 |       32.04 ms |       35.33 ms |       36.46 ms |       38.97 ms |  102.08% |     17.37 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_grpcio                 |   54498 |       16.89 ms |       26.14 ms |       29.20 ms |       35.30 ms |  214.73% |      35.8 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_tonic_mt               |   53832 |       17.29 ms |       46.74 ms |       67.39 ms |      102.35 ms |  201.71% |     17.24 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_grpcio                 |   68377 |       12.11 ms |       18.79 ms |       22.81 ms |       32.61 ms |  259.81% |      25.3 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_tonic_mt               |   64091 |       13.53 ms |       23.42 ms |       28.17 ms |       37.61 ms |  277.41% |     18.16 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-04-23-bench-results.md)

> | rust_grpcio                 |   16797 |       27.99 ms |       64.95 ms |      143.83 ms |      237.68 ms |   75.02% |     16.09 MiB |
>
> — [raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-02-18-b…](https://raw.githubusercontent.com/wiki/LesnyRumcajs/grpc_bench/2022-02-18-bench-results.md)

> FROM rust:1.59
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e576046…](https://github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e5760464fcc471d0b405/rust_grpcio_bench/Dockerfile)

> FROM rust:1.59
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e576046…](https://github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e5760464fcc471d0b405/rust_tonic_mt_bench/Dockerfile)

> [profile.release] opt-level = 3 codegen-units = 1 lto = true
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e576046…](https://github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e5760464fcc471d0b405/rust_grpcio_bench/Cargo.toml)

> name = "grpcio-sys" version = "0.10.1+1.44.0"
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e576046…](https://github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e5760464fcc471d0b405/rust_grpcio_bench/Cargo.lock)

> name = "tonic" version = "0.7.0"
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e576046…](https://github.com/LesnyRumcajs/grpc_bench/blob/14a84357abfed5d5d639e5760464fcc471d0b405/rust_tonic_mt_bench/Cargo.lock)

> name = "grpcio" version = "0.8.0"
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/a7ae82cc98fb57e57efa06863af…](https://github.com/LesnyRumcajs/grpc_bench/blob/a7ae82cc98fb57e57efa06863af5302015bb06a8/rust_grpcio_bench/Cargo.lock)

> name = "tonic" version = "0.4.1"
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/a7ae82cc98fb57e57efa06863af…](https://github.com/LesnyRumcajs/grpc_bench/blob/a7ae82cc98fb57e57efa06863af5302015bb06a8/rust_tonic_mt_bench/Cargo.lock)

> New results will be posted to [discussions](https://github.com/LesnyRumcajs/grpc_bench/discussions/categories/benchmark-results)
>
> — [github.com/LesnyRumcajs/grpc_bench/blob/dc80ca94640f92d289b44811592…](https://github.com/LesnyRumcajs/grpc_bench/blob/dc80ca94640f92d289b4481159224c7af5b6e08d/README.md)

</details>
