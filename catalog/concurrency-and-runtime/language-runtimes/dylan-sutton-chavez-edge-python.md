# Edge Python (Python 3.13 subset compiler/VM in Rust, now the interpreter crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · No open-source license · `Rust` · `MIT OR Apache-2.0 (the current interpreter crate is Apache-2.0)` · 🔴 abandoned

> A small Rust Python VM whose 10,000x fib(45) win over CPython comes from caching function results; its loop benchmark ties CPython.

| | |
|---|---|
| **Beats** | CPython 3.13 |
| **Claimed result** | fib(45): Edge Python 0m0.011s vs CPython 3.13 1m56.345s (forum: 'fib(45) in 11ms where CPython takes nearly 2 minutes'); fib(90) 0m0.013s. One-million-iteration counter loop: 0m0.056s vs 0m0.058s |
| **Workload** | Naive recursive fib(45) (and fib(90)) printed from a script, and a loop adding 1 to a counter one million times; whole-process time |
| **Metric** | wall time (time builtin) |
| **Toolchain** | edge-python 0.1.0 built with cargo build --release (opt-level z, LTO); CPython 3.13 |
| **Measured** | 2026-04 |
| **Last commit** | 2026-11-20 |
| **Platforms** | Native CLI and wasm32-unknown-unknown |
| **Install** | git clone, then cargo build --release in compiler/ (no published package for the Python VM) |
| **Links** | [repository](https://github.com/dylan-sutton-chavez/edge-python) · [benchmark](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/README.md) |

## Verdict

The headline 'fib(45) in 11ms where CPython takes nearly 2 minutes' does not measure a faster interpreter: the VM caches every function's result by argument values once a call has been seen four times, so the exponential recursion collapses to a few dozen calls. The call path looks up that cache before running the function without any purity check. The same README's only other benchmark, a one-million-iteration loop, is a tie (0m0.056s vs CPython's 0m0.058s). The runtime also lacked classes, exceptions and runtime imports, and the repository has since become a generic Lox-based interpreter crate.

**Why tier C:** First-party README timings from the shell's time builtin with no hardware stated; the memoization is read from the source at the same commit.

## Skip it when

- You want a faster Python: the published speedup is result caching that CPython code can get with functools.cache
- Your functions have side effects or read mutable state: the VM returns cached results without checking purity

## How it is fast

It is not faster at running Python in general. 'Template memoization' records each function's result keyed by its argument values and, after four identical calls, returns the cached value without executing the body, which turns naive recursive Fibonacci from exponential to linear work. Plain loops, where nothing can be cached, run at CPython's speed.

## What it costs

- Automatic memoization of impure functions can return stale results
- Small WASM binary and sandbox limits in exchange for no standard library

## Problems with the evidence

- fib(45) finishing in 11 ms is evidence of memoization, not interpretation speed
- No hardware or methodology beyond the shell's time output
- The VM lacked classes, exceptions and runtime imports when the claim was made
- The repository now hosts a different project (a Lox-based interpreter-building crate)

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> It runs fib(45) in 11ms where CPython takes nearly 2 minutes.
>
> — [discuss.python.org/t/building-a-python-compiler-in-rust-that-runs-f…](https://discuss.python.org/t/building-a-python-compiler-in-rust-that-runs-faster-than-cpython-with-a-160kb-wasm-binary/106860)

> | Runtime      | fib(45) real | fib(45) user | sys      | fib(90) real |
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/README.md)

> | CPython 3.13 | 1m56.345s    | 1m56.324s    | 0m0.009s | n/a          | | Edge Python  | 0m0.011s     | 0m0.000s     | 0m0.003s | 0m0.013s     |
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/README.md)

> One Million Iterations
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/README.md)

> | CPython 3.13 | 0m0.058s | 0m0.041s | 0m0.008s | | Edge Python  | 0m0.056s | 0m0.054s | 0m0.001s |
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/README.md)

> Caches pure function results by argument signature after four repeated calls.
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/src/modules/vm/cache.rs)

> const TPL_THRESH: u32 = 4;
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/src/modules/vm/cache.rs)

> if let Some(cached) = self.templates.lookup(fi, &args) {                         self.push(cached); continue;                     }
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/src/modules/vm/mod.rs)

> self.templates.record(fi, &args, result);
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/src/modules/vm/mod.rs)

> Not production-ready, it’s a real project with real benchmarks, but still missing features (classes, exceptions, imports at runtime).
>
> — [discuss.python.org/t/building-a-python-compiler-in-rust-that-runs-f…](https://discuss.python.org/t/building-a-python-compiler-in-rust-that-runs-faster-than-cpython-with-a-160kb-wasm-binary/106860)

> `interpreter` is a Rust crate for building language runtimes.
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/7c9f9853c84ef5cfe64…](https://github.com/dylan-sutton-chavez/edge-python/blob/7c9f9853c84ef5cfe640fa428b750bc925f17b0d/README.md)

> license = "MIT OR Apache-2.0"
>
> — [github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea…](https://github.com/dylan-sutton-chavez/edge-python/blob/6d7bc418cd10ee99aea9c6d79e9847e29d0c014c/compiler/Cargo.toml)

</details>
