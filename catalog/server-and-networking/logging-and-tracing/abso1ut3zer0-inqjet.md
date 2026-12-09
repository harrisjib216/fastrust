# InqJet (low-latency logging, against tracing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Logging macros that copy raw arguments into a ring buffer and format on a background thread: 3-20x lower per-call latency than tracing's non-blocking appender.

| | |
|---|---|
| **Beats** | tracing with tracing_subscriber::fmt writing through tracing_appender::non_blocking to a file |
| **Claimed result** | Median producer latency, inqjet vs tracing: static message 0.16us vs 0.99us (6.2x), single integer 0.11us vs 1.03us (9.4x), float {:.4} 0.08us vs 1.62us (20.3x), Debug Vec 0.46us vs 1.20us (2.6x) |
| **Workload** | 100,000 info-level log calls per scenario with 0-6 arguments of integers, strings, floats and Debug values, written to a file |
| **Metric** | per-call latency percentiles (HDR histogram) |
| **Last commit** | 2026-05-25 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add inqjet |
| **Links** | [repository](https://github.com/Abso1ut3Zer0/inqjet) · [documentation](https://docs.rs/inqjet) · [benchmark](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md) |

## Verdict

Measured as the producer's cost per log call (p50 over 100,000 calls), inqjet took 0.08-0.48 µs against tracing's 0.99-1.62 µs, 2.6-20.3x less, with p99.9 of 1-9 µs against 15-21 µs. The gain comes from moving formatting to a busy-spinning consumer thread, so the total work is not reduced; the hardware is not stated.

**Why tier C:** First-party; the benchmark tests, both configurations and the methodology are public, but no CPU, OS or rustc version is given and only producer-side latency is measured.

## Use it when

- Latency-sensitive hot paths (trading, network services) where the logging thread's latency matters
- You can spare a core for the consumer

## Skip it when

- You need tracing's spans, structured fields or subscriber ecosystem
- Throughput-bound systems where total CPU, not caller latency, matters

## How it is fast

Arguments that are plain data or strings are memcpy'd into a 1 MB ring buffer and formatted later on a consumer thread (busy-spinning in the benchmark); only Debug arguments are formatted eagerly, into a thread-local buffer.

## What it costs

- A dedicated consumer core when busy-spinning; ring buffer memory

## Problems with the evidence

- Producer latency only; formatting cost moves to the consumer
- Consumer busy-spins on a dedicated core in the benchmark
- No hardware stated; 25 ms drain sleeps every 1,000 calls

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | static_msg | 0.16us | 0.99us | **6.2x** | | single_int | 0.11us | 1.03us | **9.4x** |
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> | float_precision | 0.08us | 1.62us | **20.3x** | | debug_vec | 0.46us | 1.20us | **2.6x** |
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> 100,000 iterations per scenario | 1MB ring buffer | busy-spin consumer
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> 100,000 iterations per scenario | non_blocking(262K) | file sink
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> - `tracing_subscriber::fmt` with `tracing_appender::non_blocking`
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> The producer memcpy's raw bytes instead of formatting.
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> - **Drain**: 25ms sleep every 1,000 iterations to let consumers keep up
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

> The p99.9 gap widens further: inqjet 1-5us vs tracing 15-20us
>
> — [github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6e…](https://github.com/Abso1ut3Zer0/inqjet/blob/7a1826a3c3f8d565ad24038122c6f6ef57dc8c9f/BENCHMARKS.md)

</details>
