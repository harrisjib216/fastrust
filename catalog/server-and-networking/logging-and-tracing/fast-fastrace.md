# fastrace (formerly minitrace)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Span-based tracing library whose '100x faster than tracing' comes from 2022 runs on the slowest of four VMs; elsewhere 29-36x at 100 spans and about 5x for one span.

| | |
|---|---|
| **Beats** | tracing 0.1 spans recorded by tracing-subscriber 0.2's Registry with the tracing-opentelemetry 0.15 layer, as of March 2022 |
| **Claimed result** | README: fastrace is '100x faster' than other tracing libraries. 100 spans: tokio-tracing 124x slower on Intel Broadwell, 33x on Skylake, 36x on AMD Zen and 29x on AWS Graviton2, with fastrace at 3.4us, 3.2us, 3.8us and 4.2us. By span count (Broadwell): 19x, 61x, 124x and 151x slower for 1, 10, 100 and 1000 spans, fastrace at 0.4us, 0.8us, 3.4us and 27.8us. A single span on Skylake, Zen and Graviton2: 1.93, 2.51 and 2.24 us for tracing vs 0.38, 0.44 and 0.51 us for fastrace, 4.4x to 5.7x (derived from page data). |
| **Workload** | Single thread: open a root span, then N child spans in a loop (N = 1, 10, 100, 1000). fastrace creates LocalSpans and collects the finished trace in memory; the tracing side creates and enters tracing::span! spans recorded by a tracing-subscriber Registry with a tracing-opentelemetry layer. |
| **Metric** | time |
| **Hardware** | AWS EC2 m4.2xlarge (Intel Broadwell), m5.2xlarge (Intel Skylake), m5a.2xlarge (AMD Zen), m6g.2xlarge (AWS Graviton2); 8 vCPU, 32 GiB each |
| **OS** | Ubuntu Server 20.04 LTS |
| **Toolchain** | Stable Rust from rustup at the time (version not stated); bench profile opt-level 3, LTO on; cargo-criterion 1.0.0-alpha3 |
| **Measured** | 2022-03 |
| **Last commit** | 2026-10-17 |
| **Platforms** | Any std target; MSRV 1.91 |
| **Install** | cargo add fastrace (libraries); applications also enable the enable feature and set a reporter |
| **Links** | [repository](https://github.com/fast/fastrace) · [documentation](https://docs.rs/fastrace) · [benchmark](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md) |

## Verdict

The README's '100x faster' rests on 2022 runs against tracing-subscriber 0.2 and tracing-opentelemetry 0.15, and its 124x headline is the oldest of four VMs (Intel Broadwell). On Skylake, Zen and Graviton2 the same 100-span test shows 29x to 36x, and a trace with a single span is only 4.4x to 5.7x faster. The benchmark has since been rewritten against current tracing with an OTLP exporter on both sides, and no results for it are published.

**Why tier A:** Public criterion benchmark (minitrace/benches/compare.rs at the 2022 commit) with the EC2 instance types, OS, bench profile (opt-level 3, LTO) and reproduction commands stated; rustc version not stated. First-party.

## Use it when

- Instrumenting a library or hot path where per-span cost matters, and libraries should cost nothing when the application doesn't enable tracing
- Exporting distributed traces (OpenTelemetry, Jaeger, Datadog) from a high-throughput service

## Skip it when

- You rely on the tracing ecosystem's structured events, per-span levels, filtering or fmt logging: fastrace has no levels and uses the log crate for log lines
- Your spans are coarse (one or a few per request): the 2022 single-span gap was about 5x on current-generation CPUs, small next to the work being traced

## How it is fast

LocalSpans are recorded on a thread-local span stack with timestamps from fastant's TSC-based clock, so opening and closing a span touches only thread-local state. Finished traces go to a global collector thread over a lock-free single-producer, single-consumer ring buffer and are reported in batches off the hot path. Without the enable feature in the final binary, the instrumentation compiles away; with sampling, an unsampled trace costs 'merely an integer load, comparison, and jump'.

## What it costs

- A separate ecosystem from tracing; the fastrace-tracing compatibility layer brings tracing spans across
- No span levels or built-in event macros
- MSRV 1.91

## Problems with the evidence

- The published numbers date from March 2022 (minitrace, tracing-subscriber 0.2, tracing-opentelemetry 0.15); tracing-subscriber is now 0.3 and the comparison has not been rerun
- The README tables are criterion results from benches/results; the current compare benchmark is a divan rewrite that exports over OTLP on both sides and has no published results, and the results README still describes the old cargo criterion command
- The headline 124x and the span-count table are from the m4.2xlarge (Broadwell) VM, the slowest of the four for tracing
- The two sides do different work: tracing builds OpenTelemetry span data in a subscriber layer, while fastrace only collects spans in memory
- A microbenchmark of empty spans with no fields and no work inside them

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-05</summary>

> Fastrace is a tracing library [100x faster](#benchmarks) than others:
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> |                     | x86-64 (Intel Broadwell) | x86-64 (Intel Skylake) | x86-64 (AMD Zen) | ARM (AWS Graviton2) |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> | tokio-tracing       | 124x slower              | 33x slower             | 36x slower       | 29x slower          |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> | fastrace (baseline) | 1x (3.4us)               | 1x (3.2us)             | 1x (3.8us)       | 1x (4.2us)          |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> |                     | 1 span     | 10 spans   | 100 spans   | 1000 spans  |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> | tokio-tracing       | 19x slower | 61x slower | 124x slower | 151x slower |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> | fastrace (baseline) | 1x (0.4us) | 1x (0.8us) | 1x (3.4us)  | 1x (27.8us) |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> Detailed results are available in [benches/results]
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/README.md)

> This directory contains results of the `compare` benchmark runs in different AWS EC2 VMs (Ubuntu Server 20.04 LTS).
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/README.md)

> | m4.2xlarge    | x86-64       | Intel Broadwell       | 8    | 32           |
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/README.md)

> cargo install --version=1.0.0-alpha3 cargo-criterion
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/README.md)

> "typical":{"estimate":1932.5481152826433
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/compare-m5.2xlarge.txt)

> "typical":{"estimate":383.7096957888758
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/compare-m5.2xlarge.txt)

> "typical":{"estimate":2510.8079919130355
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/compare-m5a.2xlarge.txt)

> "typical":{"estimate":437.94243588089404
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/compare-m5a.2xlarge.txt)

> "typical":{"estimate":2243.5978544537365
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/compare-m6g.2xlarge.txt)

> "typical":{"estimate":510.09668101518685
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/results/compare-m6g.2xlarge.txt)

> let opentelemetry = tracing_opentelemetry::layer();
>
> — [github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956…](https://github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956973/minitrace/benches/compare.rs)

> tracing-opentelemetry = "0.15"
>
> — [github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956…](https://github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956973/minitrace/Cargo.toml)

> tracing-subscriber = "0.2"
>
> — [github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956…](https://github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956973/minitrace/Cargo.toml)

> [profile.bench] opt-level = 3 lto = true
>
> — [github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956…](https://github.com/fast/fastrace/blob/a4107b04d3326e7500f1e3728c6ab7e23b956973/Cargo.toml)

> .with_batch_exporter(exporter)
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/benches/benches/compare.rs)

> merely an //!   integer load, comparison, and jump.
>
> — [github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539b…](https://github.com/fast/fastrace/blob/45e58b94264dd2134b4b08be36f8378a4539bb50/crates/fastrace/src/lib.rs)

</details>
