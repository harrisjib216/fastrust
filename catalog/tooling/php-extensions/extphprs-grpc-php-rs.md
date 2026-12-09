# grpc-php-rs (drop-in ext-grpc replacement on tonic)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PHP extension through ext-php-rs, on tonic and rustls)` · `MIT` · 🟢 active

> A tonic-based drop-in for PHP's ext-grpc that roughly halves small-RPC latency on loopback and works under threaded SAPIs.

| | |
|---|---|
| **Beats** | ext-grpc 1.83.0, the official C-core gRPC extension from PECL |
| **Claimed result** | Median latency, grpc-php-rs vs ext-grpc 1.83.0, PHP 8.5, loopback (ratio < 1 means faster): cold channel + first unary 366.5 vs 925.1 µs (0.40); unary 1 KB 71.8 vs 151.8 µs (0.47); unary 100 KB 182.1 vs 230.5 µs (0.79); server stream of 1000 messages 2540.4 vs 5516.5 µs (0.46); 50 concurrent async unary 255.7 vs 257.9 ms (0.99); CPU per RPC ~31 vs ~104 µs; unary ratios range 0.45–0.70 across runs |
| **Workload** | A matrix of gRPC client calls (cold channel, unary 0 B-100 KB, server streams of 10-1000 messages, 50 concurrent async unary calls) from PHP CLI against a local test server in the same container; medians of 30-50 runs per scenario, each result checked. |
| **Metric** | latency (median per call) |
| **Hardware** | Apple Silicon Mac (model not stated), Docker Desktop |
| **OS** | Linux (php:8.5-cli containers) |
| **Toolchain** | PHP 8.5 CLI; ext-grpc 1.83.0 (PECL); grpc-php-rs main (tonic, h2, rustls) through ext-php-rs |
| **Measured** | 2026-08-20 |
| **Last commit** | 2026-11-25 |
| **Platforms** | PHP 8.2-8.6 on Linux glibc and musl (x86_64, ARM64; NTS and ZTS), macOS ARM64 and Windows x86_64 (NTS) |
| **Install** | pie install bsn4/grpc, or copy /usr/local from the ghcr.io/extphprs/grpc-php-rs image into a php image |
| **Links** | [repository](https://github.com/extphprs/grpc-php-rs) · [documentation](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/README.md) · [benchmark](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md) |

## Verdict

Under one harness running unchanged on both extensions, small unary RPCs take 71.8 µs against 151.8 µs (ratio 0.47, about 2.1x faster) and cold channel setup 366.5 µs against 925.1 µs; the gap closes at 100 KB payloads (0.79) and with 50 concurrent async calls (0.99), and the maintainer reports large transfers over a slower virtual network 20-30% slower. The main pitch is thread safety and no BoringSSL conflict; the speed claim is stated with its limits.

**Why tier C:** First-party; the harness (./test.sh bench) is in the repository and versions are stated, but the machine is only 'Docker Desktop, Apple Silicon' and unary ratios move between 0.45 and 0.70 across runs.

## Use it when

- PHP services calling gRPC APIs (Google Cloud client libraries through gax, internal services) with many small RPCs
- Threaded SAPIs such as FrankenPHP or Swoole, where ext-grpc crashes

## Skip it when

- Large messages over real networks, where the maintainer measured 20-30% slower transfers
- You depend on ext-grpc behaviour the drop-in does not cover yet; check the compatibility notes

## How it is fast

Each PHP thread owns a current-thread tokio runtime that it drives itself while waiting for a call, so a unary RPC needs no hand-off between PHP, worker and I/O threads; the maintainer's profiles put it at about 31 µs of CPU per RPC against about 104 µs for ext-grpc's C-core. TLS is rustls, so there is no bundled BoringSSL to clash with PHP's OpenSSL.

## What it costs

- h2 writes smaller frames than C-core, which costs throughput on large transfers over higher-latency links
- A newer, smaller project than Google's official extension

## Problems with the evidence

- First-party numbers from Docker on an Apple Silicon laptop; unary ratios vary from 0.45 to 0.70 across runs
- On loopback only; WAN round trips dwarf the per-call savings
- Nothing progresses while PHP is outside a gRPC call in the default runtime model

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> A Rust-based gRPC extension for PHP — **drop-in replacement** for the official `ext-grpc`.
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/README.md)

> **ZTS/TSRM crashes** — segfaults under FrankenPHP, Swoole, and other threaded SAPIs
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/README.md)

> Measured 2026-08-20 · grpc-php-rs `main` vs ext-grpc 1.83.0 (pecl) · PHP 8.5 ·
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> | cold: channel construct + first unary | 366.5 µs | 925.1 µs | **0.40** |
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> | unary payload 1 KB | 71.8 µs | 151.8 µs | **0.47** |
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> | unary payload 100 KB | 182.1 µs | 230.5 µs | **0.79** |
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> | server stream, 1000 messages | 2540.4 µs | 5516.5 µs | **0.46** |
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> | 50 concurrent async unary (250 ms server delay) | 255.7 ms | 257.9 ms | **0.99** |
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> the same build the unary ratios have ranged roughly 0.45–0.70 and the cold
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> instead run 20–30% slower while still using less CPU
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> Per RPC we now spend ~31 µs CPU to ext-grpc's ~104 µs.
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

> Numbers are from the maintainer's machine (Docker Desktop, Apple Silicon) and
>
> — [github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0…](https://github.com/extphprs/grpc-php-rs/blob/0f519d20122f35c1ff17ab6eeb37d0be070009fc/BENCHMARK.md)

</details>
