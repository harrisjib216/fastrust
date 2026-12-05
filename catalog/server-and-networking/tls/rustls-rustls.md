# rustls (with the aws-lc-rs provider)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [TLS](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (the default aws-lc-rs crypto provider is C + assembly)` · `Apache-2.0 OR ISC OR MIT` · 🟢 active

> Memory-safe TLS stack that out-handshakes OpenSSL 3.6 by 1.3x to 3.2x and moves 18-27% more TLS 1.3 data on x86_64; bulk transfer is at parity on arm64.

| | |
|---|---|
| **Beats** | OpenSSL 3.6.1 built from source and driven directly through openssl-bench (x86_64, 2026); OpenSSL 3.3.2 on arm64 (2024). Not measured through native-tls, and not against the older OpenSSL that Linux distributions ship. |
| **Claimed result** | Xeon E-2386G, rustls 0.23.37 (aws-lc-rs) vs OpenSSL 3.6.1: TLS 1.3 AES-256-GCM transfer 7421.02 vs 5844.35 MB/s sending and 7332.91 vs 6237.52 MB/s receiving; TLS 1.3 server full handshakes 2357.36 vs 1712.64 per second (RSA) and 6786.26 vs 3176.58 (ECDSA); TLS 1.2 resumed server handshakes 72,480.52 vs 22,647.1 per second. Ampere Altra, rustls 0.23.15 vs OpenSSL 3.3.2: TLS 1.3 receiving 1935.8 vs 1953.49 MB/s and TLS 1.2 AES-128-GCM sending 2077.19 vs 2101.23 MB/s (rustls slower), TLS 1.3 RSA server handshakes 599.39 vs 312.446 per second. Ratios: 1.27x and 1.18x transfer, 1.38x and 2.14x full handshakes, 3.2x resumption on x86_64, 1.9x RSA server handshakes on arm64 (derived from page data). |
| **Workload** | rustls-bench and openssl-bench: a client and server in one process connected through memory buffers (no network or system calls), single-threaded. Bulk transfer with TLS 1.2 AES-128-GCM and TLS 1.3 AES-256-GCM; full handshakes with RSA and ECDSA certificates; resumed handshakes (session ID and tickets), client and server sides measured separately. |
| **Metric** | throughput |
| **Hardware** | Intel Xeon E-2386G (AVX-512), 32 GB, hyper-threading and frequency scaling disabled (2026); Ampere Altra Q80-30, 80 cores (2024 arm64 rows) |
| **OS** | Debian 12 (Bookworm) |
| **Toolchain** | Rust 1.94.0, bench profile (lto = true, codegen-units = 1) via admin/bench-measure.mk; C libraries built with GCC 12.2.0 / Clang 14.0.6. Rust version not stated for the 2024 arm64 run |
| **Measured** | 2026-03-07 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Wherever its crypto provider builds: aws-lc-rs needs a C toolchain and is harder to build on some targets; the ring provider is easier to build but lacks post-quantum key exchange |
| **Install** | cargo add rustls (0.23 enables the aws-lc-rs provider by default); from 0.24 add rustls-aws-lc-rs or rustls-ring and pass the provider explicitly |
| **Links** | [repository](https://github.com/rustls/rustls) · [documentation](https://docs.rs/rustls) · [benchmark](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md) |

## Verdict

In the project's March 2026 run on a Xeon E-2386G, rustls 0.23.37 beats OpenSSL 3.6.1 in all 16 rows: 18-27% more bulk-transfer throughput with TLS 1.3, 1.4x to 2.1x the TLS 1.3 server full-handshake rate and 3.2x the TLS 1.2 resumption rate. The one exception on record is bulk transfer on arm64 (Ampere Altra, 2024), where the project itself says rustls 'trails a little'; handshakes there were still 1.9x to 3.5x faster.

**Why tier A:** Public benchmark code (rustls-bench and admin/bench-measure.mk in the repository, ctz/openssl-bench for the C libraries) with the exact commands, library versions, CPU, OS and Rust version stated. First-party: run by the rustls maintainers.

## Use it when

- Servers doing many handshakes or resumptions, where the gap over OpenSSL is largest
- You want to drop the OpenSSL system dependency (static builds, cross-compiling, containers) and get a faster stack as well
- High-concurrency servers on Linux distributions that ship OpenSSL 3.0, which the project's threading report shows scaling poorly

## Skip it when

- Bulk-transfer throughput on arm64 is all that matters: rustls trailed OpenSSL 3.3.2 slightly in the 2024 Ampere Altra run
- You need TLS 1.0/1.1, DTLS, or other protocol features rustls does not implement
- You must use the platform's TLS stack and certificate store on macOS or Windows (native-tls there is Secure Transport or SChannel, which these reports did not measure)

## How it is fast

The cryptography is AWS-LC's hand-tuned assembly (through aws-lc-rs), which the project measured at the same AES-GCM speed as OpenSSL and BoringSSL, so the gap is in the protocol layer's per-record and per-handshake overhead. Shared state on the handshake path is kept off locks: a mutex around the ticket keys became a rwlock in 0.23.17 after the project's 80-thread scaling run.

## What it costs

- The fast provider, aws-lc-rs, is C and assembly and needs a C toolchain (and CMake on some targets)
- No TLS 1.0/1.1 or DTLS support
- 0.24 makes the crypto provider an explicit choice, which changes how configs are built

## Problems with the evidence

- First-party benchmarks run by the rustls maintainers on their own hardware
- The baseline is a freshly built OpenSSL 3.6.1 called directly from C, not native-tls over a distribution's OpenSSL; Debian 12 itself ships OpenSSL 3.0, which the 2024 threading report shows scaling worse than 3.4 (in charts only)
- Client and server run in one process over memory buffers, so network and system-call costs that dominate real deployments are excluded
- The x86_64 CPU supports AVX-512, which AWS-LC uses for AES-GCM; CPUs without it will see different transfer numbers
- The arm64 numbers are from October 2024 (rustls 0.23.15, OpenSSL 3.3.2) and have not been rerun
- Only the aws-lc-rs provider was measured; the ring provider has no published comparison

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-05</summary>

> - CPU: [Xeon E-2386G]
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> - Rust toolchain: 1.94.0
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> - OS: Debian 12 (Bookworm).
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> This was used with aws-lc-rs 1.16.0 / aws-lc-sys 0.37.1.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> $ BENCH_MULTIPLIER=16 setarch -R make -f admin/bench-measure.mk measure
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> Transfer measurements are in megabytes per second.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> |  | BoringSSL 30cd935 | OpenSSL 3.6.1 | rustls 0.23.37 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> transfer, 1.3, aes-256-gcm, sending   | 7564.71 | 5844.35 | 7421.02 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> transfer, 1.3, aes-256-gcm, receiving | 6217.68 | 6237.52 | 7332.91 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> full handshakes, 1.3, rsa, server   | 1302.03 | 1712.64 | 2357.36
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> full handshakes, 1.3, ecdsa, server | 4981.38 | 3176.58 | 6786.26
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> resumed handshakes, 1.2, server | 44,429   | 22,647.1 | 72,480.52
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> - CPU: Ampere Altra Q80-30, 80 cores.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> |  | BoringSSL 76968bb3 | OpenSSL 3.3.2 | rustls 0.23.15
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> transfer, 1.2, aes-128-gcm, sending | 2211.53 | 2101.23 | 2077.19
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> transfer, 1.3, aes-256-gcm, receiving | 1899.72 | 1953.49 | 1935.8
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> full handshakes, 1.3, rsa, server | 330.484 | 312.446 | 599.39
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> rustls trails a little in throughput tests.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> That is 2268, 2267 and 2264 MB/s for BoringSSL, aws-lc and OpenSSL respectively.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> We also include measurements using OpenSSL 3.0.14, as packaged by Debian
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-11-28-threading/index.md)

> This graph shows the OpenSSL 3 scalability problems, the improvements
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-11-28-threading/index.md)

> In [PR #2193](https://github.com/rustls/rustls/pull/2193) this was improved
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-11-28-threading/index.md)

> cargo build --profile=bench -p rustls-bench --features $(PROVIDER)
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/admin/bench-measure.mk)

> [profile.bench] codegen-units = 1 lto = true
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/Cargo.toml)

</details>
