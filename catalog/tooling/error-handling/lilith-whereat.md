# whereat (error location tracking)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Error handling and error context](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Error wrapper that records #[track_caller] locations as errors propagate; about 100x cheaper than capturing a backtrace per error, but it records call sites, not a stack trace.

| | |
|---|---|
| **Beats** | Capturing a stack trace for each error with the backtrace crate (and anyhow or panic + catch_unwind with RUST_BACKTRACE=1) |
| **Claimed result** | Same-depth comparison, 10 frames, 10k iterations: whereat .at() 1.2ms vs panic + catch_unwind 27ms vs backtrace crate 119ms (labelled 100x faster than backtrace). Per error creation: whereat 18ns with 1 frame, 67ns with 10 frames; with RUST_BACKTRACE=1, anyhow 2,500ns and backtrace crate 6,300ns. Benchmark table, 10,000 String errors: whereat_outer_1fr 525µs vs backtrace 61,611µs, anyhow 463µs. The README headline is 150x faster than backtrace. |
| **Workload** | Nested-loop error propagation through 3 or 10 call levels with errors on 5% or 100% of 10,000 iterations, with Copy and heap-allocated String error types |
| **Metric** | time per batch and per error (criterion) |
| **Hardware** | Linux x86_64 machine under WSL2 (CPU not stated) |
| **OS** | Linux (WSL2) |
| **Toolchain** | Rust 1.85+ (edition 2024), cargo bench |
| **Measured** | 2026-01-18 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Any Rust target; no_std with alloc; MSRV 1.85 |
| **Install** | cargo add whereat |
| **Links** | [repository](https://github.com/lilith/whereat) · [documentation](https://docs.rs/whereat) · [benchmark](https://github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656a54b/PERFORMANCE.md) |

## Verdict

The gap over the backtrace crate is real (1.2 ms vs 119 ms for 10k ten-frame errors), but the README headline says 150x while the benchmark page says 100x, and the two record different things: whereat stores only the file:line:col of each call site that calls .at(), with no stack walk or symbol resolution. In the project's own 100%-error table anyhow (which captures a backtrace only with RUST_BACKTRACE=1) was faster than whereat's one-frame case, 463µs vs 525µs.

**Why tier C:** First-party criterion benches in the repo with reproduce commands; the machine is only described as Linux x86_64 under WSL2 and the Rust version as 1.85+.

## Use it when

- Errors are frequent (parsing, validation, network retries) and you want to know where they came from in production without enabling RUST_BACKTRACE
- You want no_std-friendly error locations with a pointer-sized overhead on the error type

## Skip it when

- You need full stack traces through code you don't annotate (dependencies, panics), which only a real backtrace gives
- Errors are rare: backtrace capture cost then doesn't matter and anyhow/eyre are the established choice

## How it is fast

#[track_caller] puts each call site's file:line:col into the binary as static data, so recording a frame pushes one &'static Location pointer into a 4-slot inline vector inside a boxed trace; nothing walks the stack or reads DWARF, and the Ok path does no work.

## What it costs

- Every propagation site needs an explicit .at() call to be recorded
- One heap allocation per error for the trace box

## Problems with the evidence

- Headline 150x in the README vs 100x on the performance page for the same comparison
- Apples to oranges: whereat records only frames where .at() is called; the backtrace crate walks and resolves the whole stack
- In the project's 100% error table anyhow (463µs) beat whereat_outer_1fr (525µs); anyhow only captures a backtrace when RUST_BACKTRACE=1
- CPU and exact rustc version not recorded (the benchmark page leaves placeholders for them)

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> **150x faster than `backtrace`**, zero overhead on the Ok path, ~18ns per frame on error.
>
> — [github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656…](https://github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656a54b/README.md)

> Ok path (no error)      █ <1ns            ← ZERO overhead on success plain enum error        █ <1ns whereat (1 frame)       ███ 18ns          ← file:line:col captured whereat (3 frames)      ███ 19ns whereat (10 frames)     ██████████ 67ns  With RUST_BACKTRACE=1: anyhow                  █████████████████████████████████████████████████ 2,500ns backtrace crate         ██████████████████████████████…
>
> — [github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656…](https://github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656a54b/PERFORMANCE.md)

> **Same-depth comparison (10 frames, 10k iterations):**  ```text whereat .at()           █ 1.2ms           ← 100x faster than backtrace panic + catch_unwind    ██████████████████████ 27ms backtrace crate         ████████████████████████████████████████████████████████████████████████████████████████████████████ 119ms ```  *anyhow/panic only capture backtraces when `RUST_BACKTRACE=1`. whereat always…
>
> — [github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656…](https://github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656a54b/PERFORMANCE.md)

> ### 100% Error Rate (10,000 errors)  | Method | Time | vs baseline | Per-error | |--------|------|-------------|-----------| | plain_enum | 360µs | 1.00x | 36ns | | thiserror | 361µs | 1.00x | 36ns | | whereat_0_frames | 360µs | 1.00x | 36ns | | whereat_outer_1fr | 525µs | 1.46x | 52.5ns | | whereat_inner_3fr | 612µs | 1.70x | 61.2ns | | anyhow | 463µs | 1.29x | 46.3ns | | backtrace | 61,611µs | 1…
>
> — [github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656…](https://github.com/lilith/whereat/blob/c314de57e550df625dbb3274bf4356f22656a54b/docs/BENCHMARK.md)

</details>
