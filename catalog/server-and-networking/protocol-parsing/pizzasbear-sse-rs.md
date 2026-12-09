# sse-core (Server-Sent Events parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Resumable state-machine parser for Server-Sent Events; 4x to 246x eventsource-stream's throughput and far less sensitive to fragmented reads.

| | |
|---|---|
| **Beats** | eventsource-stream 0.2.3 (the SSE parser under reqwest-eventsource) and sse-stream 0.3.0 |
| **Claimed result** | Throughput, sse-core vs eventsource-stream vs sse-stream: large events (40KiB) ~16.9 GiB/s vs ~70.3 MiB/s vs ~1.43 GiB/s; small events (9B) ~483 MiB/s vs ~118 MiB/s vs ~316 MiB/s; keepalives ~1.55 GiB/s vs ~151 MiB/s vs ~1.53 GiB/s; high fragmentation (4KiB data in 10-byte chunks) ~574 MiB/s vs ~5.00 MiB/s vs ~69.6 MiB/s. Run-to-run spread 3–7% for most entries |
| **Workload** | Parse SSE streams of large, small, keepalive-only and heavily fragmented events, fed in 1460-byte chunks unless stated |
| **Metric** | throughput (bytes of stream per second) |
| **Hardware** | AMD Ryzen 9 5900X |
| **OS** | Linux |
| **Toolchain** | Fat LTO with RUSTFLAGS="-C llvm-args=-align-all-functions=6 -C llvm-args=-align-all-nofallthru-blocks=6" |
| **Measured** | 2026-07 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any Rust target; no_std with alloc for the raw decoder |
| **Install** | cargo add sse-core |
| **Links** | [repository](https://github.com/PizzasBear/sse-rs) · [documentation](https://docs.rs/sse-core) · [benchmark](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/README.md) |

## Verdict

With input split at 1460-byte TCP packet boundaries, sse-core parsed 40 KiB events at ~16.9 GiB/s against eventsource-stream's ~70.3 MiB/s and small events at ~483 MiB/s against ~118 MiB/s, and stayed at ~574 MiB/s when data arrived in 10-byte chunks where eventsource-stream fell to ~5.00 MiB/s. Against sse-stream the gain is smaller and keepalives are a tie, as the README says.

**Why tier C:** First-party Criterion suite with public code, CPU, build flags and run method (medians of seven pinned runs) stated, but no rustc version.

## Use it when

- You consume SSE streams (LLM token streams, live feeds) and parsing shows up in profiles
- Your transport delivers small or irregular chunks

## Skip it when

- Event rates are low enough that parsing cost is irrelevant
- Your stream is mostly keepalive comments, where sse-stream is just as fast

## How it is fast

The decoder is a resumable state machine over the incoming bytes, so a line split across network chunks is continued in place instead of being re-buffered and re-split, and event data is assembled with little per-event copying.

## What it costs

- Many-lines-per-byte input such as keepalive comments is the state machine's worst case

## Problems with the evidence

- First-party benchmark on one desktop CPU; the alignment flags used to stabilize results are not what ordinary builds use
- No rustc version given

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> The benchmarks were ran with realistic network fragmentation across standard 1460-byte TCP packet boundaries unless said otherwise.
>
> — [github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f3842…](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/README.md)

> | **Large Events (40KiB)**                           | **~16.9 GiB/s** | ~70.3 MiB/s          | ~1.43 GiB/s  | | **Small Events (9B)**                              | **~483 MiB/s**  | ~118 MiB/s           | ~316 MiB/s   | | **Keepalives**                                     | **~1.55 GiB/s** | ~151 MiB/s           | ~1.53 GiB/s  | | **High Fragmentation (4KiB data, 10-byte chunks)** | **~574 MiB/s…
>
> — [github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f3842…](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/README.md)

> These benchmarks were run using `cargo bench` on a Ryzen 5900x Linux PC.
>
> — [github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f3842…](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/README.md)

> `RUSTFLAGS="-C llvm-args=-align-all-functions=6 -C llvm-args=-align-all-nofallthru-blocks=6"`
>
> — [github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f3842…](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/README.md)

> runs — 3–7% for most entries, and up to 24% for `sse-stream` on large events —
>
> — [github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f3842…](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/README.md)

> eventsource-stream = "0.2.3"
>
> — [github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f3842…](https://github.com/PizzasBear/sse-rs/blob/42695dbef2449ea659fd422f5536f38429b00455/sse-core/Cargo.toml)

</details>
