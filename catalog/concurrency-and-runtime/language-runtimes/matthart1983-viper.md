# Viper (matthart1983; Python interpreter written in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust` · `MIT` · 🟡 stale

> From-scratch Python bytecode interpreter in Rust claiming 9/10 wins over CPython 3.12 on tiny microbenchmarks, four of them within 8% and recursive calls 0.60x.

| | |
|---|---|
| **Beats** | CPython 3.12 |
| **Claimed result** | Viper vs CPython 3.12: 5k arithmetic ops 13.9ms vs 13.7ms (1.02x); recursive fib(20) 870µs vs 526µs (0.60x); iterative fib(10k) 598µs vs 1733µs (2.90x); list build+sum (500) 76µs vs 245µs (3.22x); 500 variable lookups 426µs vs 1596µs (3.75x); 20-deep nesting 18µs vs 80µs (4.44x). |
| **Workload** | Ten small generated Python snippets (arithmetic, loops, recursion, string concatenation, list building, function calls, variable lookups, nesting, branching) |
| **Metric** | time per run (µs/ms) |
| **Hardware** | Apple Silicon (M-series) |
| **OS** | macOS |
| **Toolchain** | cargo --release |
| **Last commit** | 2026-04-14 |
| **Platforms** | Any Rust target |
| **Install** | cargo build --release |
| **Links** | [repository](https://github.com/matthart1983/viper) · [documentation](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md) · [benchmark](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md) |

## Verdict

'Beats CPython 3.12 on 9 out of 10 benchmarks' rests on sub-millisecond microbenchmarks on an unspecified Apple M-series machine: four of the nine wins are 1.02x-1.08x (within noise at these durations), the largest are on contrived snippets (3.75x on 500 variable lookups, 4.44x on 20-deep nesting), and recursive fib(20), the one test of function-call-heavy code, is 0.60x. Only the CPython side's script is published; it times exec() of a source string, so CPython's compile step is included, and how Viper was timed is not shown.

**Why tier D:** First-party; one table of single figures with no run counts or exact hardware, and no Viper-side harness in the repository.

## Use it when

- You are studying interpreter design in Rust

## Skip it when

- You need to run real Python programs or libraries: it is a partial implementation, and CPython 3.12+ (or PyPy) remains the default

## How it is fast

Hand-rolled lexer and recursive-descent parser, a bytecode compiler with peephole optimization and a register-style VM, per the README; it implements a subset of Python, so it skips much of CPython's object-model generality.

## What it costs

- No C-extension compatibility or standard library parity

## Problems with the evidence

- Sub-millisecond timings with no run counts or variance
- CPython timings include exec() compilation of source strings; the Viper timing method is unpublished
- Contrived snippets chosen by the author

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> A fast Python interpreter written from scratch in Rust. Hand-rolled lexer, recursive-descent parser, bytecode compiler with peephole optimization, and a register-style VM that beats CPython 3.12 on 9 out of 10 benchmarks.
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

> Benchmarked on Apple Silicon (M-series), `--release` mode:
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

> | 5k arithmetic ops | 13.9ms | 13.7ms | **1.02×** ✅ |
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

> | recursive fib(20) | 870µs | 526µs | 0.60× | | iterative fib(10k) | 598µs | 1733µs | **2.90×** ✅ |
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

> | list build+sum (500) | 76µs | 245µs | **3.22×** ✅ |
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

> | 500 variable lookups | 426µs | 1596µs | **3.75×** ✅ | | 20-deep nesting | 18µs | 80µs | **4.44×** ✅ |
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

> exec(code, {})
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/bench_cpython.py)

> - **Supported Python subset**: integers, floats, strings, booleans, lists, dicts, `None`, functions
>
> — [github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1…](https://github.com/matthart1983/viper/blob/4426f8fa725c701fdb6ee2163d742df1642d4643/README.md)

</details>
