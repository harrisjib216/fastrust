# pyre (Python in Rust with a PyPy-style tracing JIT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Language interpreters and VMs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> An experimental Python 3.15t in Rust with a PyPy-style meta-tracing JIT; 1.24x to 28.5x faster than CPython on ten synthetic loops, but most of Python is not implemented yet.

| | |
|---|---|
| **Beats** | CPython 3.14 (PyPy 7.3 also in the table) |
| **Claimed result** | User CPU time, CPython 3.14 vs PyPy 7.3 vs pyre native JIT: int_loop 8.90s / 0.25s / 0.32s (~27.8x faster than CPython); nested_loop 8.47s / 0.20s / 0.30s (~28.2x); raise_catch 16.81s / 0.51s / 0.59s (~28.5x); inline_helper 5.06s / 0.16s / 0.21s (~24.1x); spectral_norm 3.07s / 0.08s / 0.15s (~20.5x); float_loop 3.79s / 0.25s / 0.22s (~17.2x, 1.25x faster than PyPy); nbody 1.28s / 0.12s / 0.24s (~5.33x); fannkuch 1.01s / 0.19s / 0.41s (~2.46x, 2.0x slower than PyPy); fib_recursive 0.67s / 0.24s / 0.33s (~2.03x); fib_loop 0.21s / 0.11s / 0.17s (~1.24x) |
| **Workload** | Ten small Python scripts in pyre/bench (integer, float and nested loops, inlined helper calls, raise/catch in a loop, recursive and iterative Fibonacci, spectral-norm, n-body, fannkuch), run by pyre/check.py with CPython, PyPy and pyre; times are user CPU seconds, with PyPy ratios computed on execution time after subtracting measured startup. |
| **Metric** | time (user CPU) |
| **Toolchain** | pyre built with cargo build --release (thin LTO, codegen-units = 1) using the default dynasm backend; rustc version not stated |
| **Last commit** | 2026-12-09 |
| **Platforms** | native JIT backends (dynasm, cranelift) and a wasm backend; Homebrew, Cargo and GitHub release binaries |
| **Install** | cargo install pyrex (or brew install youknowone/tap/pyrex) |
| **Links** | [repository](https://github.com/youknowone/pyre) · [documentation](https://pyre-lang.org/) · [benchmark](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md) |

## Verdict

The README's table has pyre's native JIT about 1.24x to 28.5x faster than CPython 3.14 on all ten programs and within 2.0x of PyPy, but every program is a small synthetic loop chosen to exercise a JIT path, which the README itself says not to read as application performance; the project is labelled experimental and many Python features are not implemented, so it cannot run most real programs that CPython runs.

**Why tier C:** First-party; the ten benchmark scripts and the check.py harness are in the repository, but the README gives no CPU, OS, rustc version or date, reports a single run, and rounds times to 10 ms.

## Use it when

- Experimenting with tracing-JIT performance for loop-heavy pure-Python code in a Rust-built runtime
- Following or contributing to an RPython-in-Rust research effort

## Skip it when

- Running real applications or anything that depends on C extensions or the wider standard library: many Python features are not yet implemented
- You need a JIT for Python today: PyPy was faster on nine of the ten benchmarks
- Your code is not dominated by tight interpreted loops

## How it is fast

pyre is a structural port of PyPy's interpreter to Rust, and its MaJIT framework reproduces RPython's meta-tracing JIT: hot loops are traced through the interpreter, run through PyPy's optimizer passes (integer bounds, virtualization of short-lived objects, guard and heap optimizations) and compiled to machine code, so boxed integers, floats and frames in tight loops disappear from the compiled trace.

## What it costs

- Incomplete Python semantics and standard library
- Building from source needs a pinned Charon install and a generated LLBC artifact step
- The free-threaded (no-GIL) mode is opt-in and not yet wired through the shared JIT

## Problems with the evidence

- The README calls the project experimental and 'not ready for prime time'
- Ten synthetic microbenchmarks selected to exercise specific JIT paths; the README says not to read them as application-performance claims
- No hardware, OS, toolchain or date is given, the table is a single run, and the CPython ratios are quotients of rounded times
- The PyPy ratios subtract startup time while the CPython ratios do not

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> **Experimental** - This project is still in development, and not ready for prime time.
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | Benchmark | CPython 3.14 | PyPy 7.3 | pyre (native) | native JIT vs CPython | native JIT vs PyPy | pyre (wasm) | wasm vs native JIT |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | int_loop | 8.90s | 0.25s | 0.32s | ~27.8x faster | 1.2x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | float_loop | 3.79s | 0.25s | 0.22s | ~17.2x faster | 1.25x faster |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | fib_loop | 0.21s | 0.11s | 0.17s | ~1.24x faster | 1.2x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | inline_helper | 5.06s | 0.16s | 0.21s | ~24.1x faster | 1.2x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | fib_recursive | 0.67s | 0.24s | 0.33s | ~2.03x faster | 1.3x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | nested_loop | 8.47s | 0.20s | 0.30s | ~28.2x faster | 1.4x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | raise_catch | 16.81s | 0.51s | 0.59s | ~28.5x faster | 1.1x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | spectral_norm | 3.07s | 0.08s | 0.15s | ~20.5x faster | 1.5x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | nbody | 1.28s | 0.12s | 0.24s | ~5.33x faster | 1.8x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> | fannkuch | 1.01s | 0.19s | 0.41s | ~2.46x faster | 2.0x slower |
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> These are small synthetic benchmarks selected to exercise specific JIT paths, not a representative sample of general Python workloads; do not read these ratios as overall application-performance claims.
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> The PyPy comparisons use `check.py`'s execution-only ratios, which subtract pypy's measured startup from both sides
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> Many Python features are not yet implemented.
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> `dynasm` is the default backend of the `pyre` binary
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/README.md)

> [profile.release] lto = "thin" codegen-units = 1
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/Cargo.toml)

> while i < 500000000:
>
> — [github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5f…](https://github.com/youknowone/pyre/blob/68d6e14ef38d763ac060516623484f5ba5faca44/pyre/bench/int_loop.py)

</details>
