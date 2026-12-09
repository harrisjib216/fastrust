# divsufsort-rs (pure-Rust libdivsufsort port, against the C library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Faithful pure-Rust libdivsufsort with optional rayon parallelism: 1.3-1.9x faster than single-threaded C on 16 threads, but about 1.2x slower than C on one thread.

| | |
|---|---|
| **Beats** | C libdivsufsort 2.0.2 compiled at -O3 (single-threaded, no OpenMP), built by the crate's own bench_compare harness |
| **Claimed result** | 1,000,000 bytes, Apple M4 Max: random_binary 10.4 ms vs C 13.3 ms (1.28× faster); text_26 12.3 ms vs 22.7 ms (1.85× faster); fibonacci 28.9 ms vs 26.9 ms (0.93×). Serial (no rayon) at 1M: random_binary 16.9 ms, text_26 27.5 ms; at 1K, text_26 224 µs with rayon vs 88 µs serial |
| **Workload** | Suffix-array construction of 1 KB-1 MB LCG-random bytes, random lowercase text and a Fibonacci string |
| **Metric** | time per construction (Criterion, sample_size = 10) |
| **Hardware** | Apple M4 Max (16 logical cores) |
| **OS** | macOS 26.7.1 |
| **Toolchain** | Rust 1.99.1; C libdivsufsort compiled at -O3 by the cc crate |
| **Last commit** | 2026-11-24 |
| **Platforms** | Any Rust target; no_std + alloc without default features |
| **Install** | cargo add divsufsort-rs (default features include rayon) |
| **Links** | [repository](https://github.com/hirosassa/divsufsort-rs) · [documentation](https://docs.rs/divsufsort-rs) · [benchmark](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md) |

## Verdict

The README's 1.28x and 1.85x wins over C libdivsufsort on 1 MB inputs come from the default rayon feature, which parallelises the B*-bucket sort across a 16-thread M4 Max, against single-threaded C. The README's own serial numbers put the Rust port behind C on one thread: 16.9 ms vs 13.3 ms on random bytes and 27.5 ms vs 22.7 ms on 26-letter text, about 1.2-1.3x slower (derived from page data, from separate tables), and on repetitive input it is 0.93x even in parallel. Rayon also makes small inputs slower (224 µs vs 88 µs serial at 1 KB).

**Why tier A:** First-party, but the Criterion harness (bench_compare, with the C library vendored as a submodule and compiled by build.rs) is in the repository, and the CPU, OS and rustc version are stated; sample_size is only 10 and the serial and C numbers come from different tables.

## Use it when

- You need libdivsufsort's exact algorithm without a C toolchain (no_std, wasm, cross-compiling)
- Large, diverse inputs on a many-core machine, where the parallel bucket sort helps

## Skip it when

- Single-threaded or small (KB-sized) inputs, where it is slower than C and rayon adds overhead
- Maximum suffix-array speed: libsais and its Rust bindings are generally much faster than any divsufsort

## How it is fast

It follows Yuta Mori's algorithm closely and, with the rayon feature, sorts the B*-buckets in parallel; inputs with many distinct buckets benefit, while repetitive inputs with one or two buckets get nothing.

## What it costs

- The rayon feature is on by default and pulls in a thread pool; disable it for small inputs or no_std

## Problems with the evidence

- The headline comparison is multi-threaded Rust against single-threaded C
- sample_size = 10 and the serial and C figures come from separate runs
- One machine (Apple M4 Max); no x86 numbers

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | CPU | Apple M4 Max (16 logical cores) | | OS | macOS 26.7.1 | | Rust | 1.99.1 |
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> ### Results — Rust vs C libdivsufsort (1,000,000 bytes)
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> Compared against the original **C libdivsufsort** compiled at `-O3`.
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> | random_binary | 10.4 ms (91.3 MiB/s) | 13.3 ms (71.5 MiB/s) | **1.28× faster** | | text_26 | 12.3 ms (77.6 MiB/s) | 22.7 ms (42.1 MiB/s) | **1.85× faster** | | fibonacci | 28.9 ms (33.0 MiB/s) | 26.9 ms (35.4 MiB/s) | 0.93× |
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> The parallel B\*-bucket sort drives the speedup for `random_binary` and `text_26`.
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> | random_binary | 1M | 10.8 ms | 16.9 ms | **1.57×** |
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> | text_26 | 1M | 13.1 ms | 27.5 ms | **2.10×** |
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> at 1K bytes, `text_26` takes about 224 µs with `rayon` versus 88 µs serial
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> Benchmarks run with [criterion](https://github.com/bheisler/criterion.rs) (`sample_size = 10`).
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/README.md)

> // Enable the same optimization flags used by the default cmake Release build.             .opt_level(3)
>
> — [github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d9…](https://github.com/hirosassa/divsufsort-rs/blob/64b3488291f15e6bfbc4542e1d98f9123e0652de/build.rs)

</details>
