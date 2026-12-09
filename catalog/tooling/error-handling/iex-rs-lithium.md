# Lithium (lightweight exceptions)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Error handling and error context](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Typed exceptions thrown through Rust's unwinder without panic machinery; the author's prototype was 4.3x faster than panic plus catch_unwind, and the README claims over 2x on nightly.

| | |
|---|---|
| **Beats** | Rust panics used as exceptions: panic!/std::panic::resume_unwind caught with std::panic::catch_unwind, on Linux (Itanium unwinding) |
| **Claimed result** | Launch post prototype: panic! caught by catch_unwind 2.3814 µs per throw and catch, optimized to 556.32 ns, a 4.3× speedup. Crate README: more than 2x faster than Rust panics on nightly on Result-like usecases |
| **Workload** | Criterion loop that throws and catches one exception (a string payload) per iteration; the repository benchmark rethrows through five nested frames, with a &str payload and with an anyhow::Error that gains context at each level. |
| **Metric** | latency |
| **OS** | Linux (Itanium exception-handling ABI) |
| **Toolchain** | Nightly rustc for the fast path (it relies on std internals); stable falls back to panics; version not stated |
| **Measured** | 2024-11-06 |
| **Last commit** | 2026-10-05 |
| **Platforms** | Linux, macOS, Windows (SEH), Emscripten and WASI; #![no_std] supported; the speedup needs nightly |
| **Install** | cargo add lithium (use lithium::{throw, catch, intercept}; throw is unsafe and must be caught with lithium::catch) |
| **Links** | [repository](https://github.com/iex-rs/lithium) · [documentation](https://docs.rs/lithium) · [benchmark](https://purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/) |

## Verdict

The only published numbers are from the author's prototype in the launch post, which cut a panic-and-catch from 2.3814 us to 556.32 ns (4.3x); the crate's README claims only 'more than 2x faster than Rust panics' on nightly and points at a Criterion benchmark without results. The comparison is also against panics, which few programs use for errors; against Result, the normal default, unwinding is still far slower on the error path.

**Why tier C:** First-party: a blog post with criterion timings of a prototype and a README claim backed by a benchmark file in the repository but no published table; hardware and rustc version are not given.

## Use it when

- You already use panics or unwinding for control flow (deep error propagation in interpreters, parsers, coroutine-like early exits) and the throw path is hot
- You are on nightly and can accept unsafe throw/catch pairing rules

## Skip it when

- Ordinary error handling: Result with ? is the default and avoids unwinding entirely
- Stable Rust, where Lithium falls back to panics and the speedup disappears
- Code where something else might catch with std::panic::catch_unwind, which makes lithium::throw unsound

## How it is fast

A panic runs the panic hook, formats and boxes a type-erased payload, bumps the global panic counter and goes through several non-inlined cross-crate calls before the unwinder even starts. Lithium starts unwinding directly with a statically typed exception stored in a thread-local, skipping the hook, the dyn payload, the counters and the boxing, and inlines the catch path; the system unwinder itself is unchanged.

## What it costs

- throw is unsafe: it must be paired with lithium::catch or intercept, never std::panic::catch_unwind
- Unwinding remains far slower than returning a Result; this only narrows the gap with panics

## Problems with the evidence

- The 4.3x figure is the blog prototype, which the post says doesn't handle nested or large exceptions; the released crate's own speedup has no published numbers beyond 'more than 2x'
- Nightly-only fast path that depends on std and rustc implementation details
- Single-machine criterion results with no hardware or compiler version

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Starting at 2.3814 µs, we’ve optimized down to 556.32 ns – a 4.3× speedup without loss in functionality.
>
> — [purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/](https://purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/)

> Compatibility with the stable compiler, falling back to panics
>
> — [purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/](https://purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/)

> Using lithium::throw inside std::panic::catch_unwind (rather than lithium::catch) is unsound.
>
> — [purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/](https://purplesyringa.moe/blog/bringing-faster-exceptions-to-rust/)

> Compared to Rust panics, this mechanism is allocation-free, avoids indirections and RTTI, and is hence faster, if less applicable.
>
> — [github.com/iex-rs/lithium/blob/86b854e235f1571d7d42716c3e6fd121c5d1…](https://github.com/iex-rs/lithium/blob/86b854e235f1571d7d42716c3e6fd121c5d15e5f/README.md)

> On nightly, Lithium is more than 2x faster than Rust panics on common `Result`-like usecases. See the benchmark.
>
> — [github.com/iex-rs/lithium/blob/86b854e235f1571d7d42716c3e6fd121c5d1…](https://github.com/iex-rs/lithium/blob/86b854e235f1571d7d42716c3e6fd121c5d15e5f/README.md)

> std::panic::resume_unwind(Box::new("Hello, world!"));
>
> — [github.com/iex-rs/lithium/blob/86b854e235f1571d7d42716c3e6fd121c5d1…](https://github.com/iex-rs/lithium/blob/86b854e235f1571d7d42716c3e6fd121c5d15e5f/benches/bench.rs)

</details>
