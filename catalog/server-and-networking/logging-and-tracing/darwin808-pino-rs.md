# pino-rs (Rust pino-compatible logger with Node.js bindings, against pino)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Logging and tracing](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust reimplementation of pino with Node.js bindings whose 'faster than pino.js' headline is contradicted by its own with-fields result and by the repository's benchmark page, which has it 2.4x slower.

| | |
|---|---|
| **Beats** | pino 10 (pino.js), the fastest mainstream Node.js JSON logger |
| **Claimed result** | README, 100K iterations on Apple Silicon: simple logging 3.57M/s vs pino.js 1.64M/s (2.18x), child logger 2.38M/s vs 1.75M/s (1.36x), mixed levels 5.00M/s vs 4.55M/s (1.10x), with fields 735K/s vs 1.23M/s (0.60x), average 1.28x. BENCHMARKS.md: simple logging 792,623 vs 1,723,394 ops/s, with fields 361,484 vs 1,095,263, child logger 692,328 vs 1,849,591, mixed levels 1,084,956 vs 3,110,307, complex objects 324,339 vs 585,077, average 0.41x |
| **Workload** | 100,000 log calls per case (plain message, message with two fields, child logger, mixed levels, complex objects) with output to /dev/null |
| **Metric** | log calls per second |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | pino-rs 0.3 (napi-rs), pino ^10.1.0; Node.js version not stated |
| **Last commit** | 2025-12-13 |
| **Platforms** | Rust crate (pino-core) and Node.js addon (napi-rs) |
| **Install** | npm install pino-rs |
| **Links** | [repository](https://github.com/darwin808/pino-rs) · [documentation](https://www.npmjs.com/package/pino-rs) · [benchmark](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/README.md) |

## Verdict

The README says pino-rs is now faster than pino.js (1.28x on average, 2.18x for a plain message) but its own table has it at 0.60x when logging with fields, the usual structured-logging call. The repository's BENCHMARKS.md reports it 2.4x slower than pino.js across five cases and recommends pino.js for Node.js applications.

**Why tier C:** First-party microbenchmarks with scripts in the repository; hardware is only 'Apple Silicon', with no Node.js version or date, and the two published tables contradict each other.

## Use it when

- You log from Rust and want pino-compatible JSON output for the same log pipeline

## Skip it when

- You log from Node.js: the project's own BENCHMARKS.md recommends pino.js there
- Your log calls carry structured fields, where even the favourable table shows 0.60x

## How it is fast

The README attributes the later numbers to a background writer thread fed through a crossbeam channel, a hand-written JSON serializer with itoa and ryu, a 64 KB write buffer and LTO. Each log call still crosses the JavaScript-to-Rust boundary and converts its argument object, which is why calls with fields lose to pino's JavaScript serializer.

## What it costs

- A native addon per platform
- An extra writer thread and buffering mean logs can be lost on a hard crash unless flushed

## Problems with the evidence

- README and BENCHMARKS.md in the same commit disagree (1.28x faster vs 0.41x)
- The README's gains rely on handing writes to a background thread, so the timed loop may end before output is flushed
- No date, Node.js version or exact hardware is recorded

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> **pino-rs is now FASTER than pino.js!** 🚀
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/README.md)

> ### Benchmark Results (100K iterations, Apple Silicon)
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/README.md)

> | Simple logging | 1.64M/s | **3.57M/s** | **2.18x faster** 🚀 | | Child logger   | 1.75M/s | **2.38M/s** | **1.36x faster** ✨ | | Mixed levels   | 4.55M/s | **5.00M/s** | **1.10x faster** ✨ | | With fields    | 1.23M/s | 735K/s      | 0.60x               | | **Average**    | 2.29M/s | **2.92M/s** | **1.28x faster** ⚡ |
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/README.md)

> 1. **Async Channel-Based Writes**: Non-blocking logging with background writer thread
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/README.md)

> | Simple logging | 1,723,394 | 792,623 | 0.46x | | With fields | 1,095,263 | 361,484 | 0.33x | | Child logger | 1,849,591 | 692,328 | 0.37x | | Mixed levels | 3,110,307 | 1,084,956 | 0.35x | | Complex objects | 585,077 | 324,339 | 0.55x | | **Average** | **1,673,126** | **651,146** | **0.41x** |
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/BENCHMARKS.md)

> **pino-rs is currently ~2.4x slower than pino.js** when used from Node.js.
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/BENCHMARKS.md)

> ### Use pino.js if: - You're writing a Node.js application - You need maximum logging performance
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/BENCHMARKS.md)

> "pino": "^10.1.0"
>
> — [github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477f…](https://github.com/darwin808/pino-rs/blob/8db77d4dc424eb2c56675dda712c1477fa569be6/pino-node/package.json)

</details>
