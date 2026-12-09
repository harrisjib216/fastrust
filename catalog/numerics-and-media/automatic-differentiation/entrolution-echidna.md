# echidna (automatic differentiation: forward, reverse, bytecode tape, Taylor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Automatic differentiation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust AD library with an Adept-style reverse tape; about 1.8x faster than ad_trait's reverse mode on Rosenbrock gradients, and 13x faster than forward-mode num-dual at 100 inputs.

| | |
|---|---|
| **Beats** | num-dual 0.14 (forward-mode dual numbers, the common Rust AD crate) and ad_trait 0.3.1 (forward and reverse) |
| **Claimed result** | Rosenbrock gradient: n=100 echidna reverse 11 µs vs num-dual 149 µs, ad-trait fwd 103 µs, ad-trait rev 20 µs ('13x faster than num-dual and 9x faster than ad-trait forward mode'); n=10 1.1 µs vs 5.7, 2.1 and 2.0 µs; n=2 184 ns vs 601, 171 and 320 ns |
| **Workload** | Gradient of the n-dimensional Rosenbrock function for n = 2, 10 and 100 |
| **Metric** | time per gradient (Criterion) |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS |
| **Toolchain** | cargo bench --features bytecode --bench comparison (rustc version not stated) |
| **Last commit** | 2026-08-20 |
| **Platforms** | Any Rust target (MSRV 1.93); optional wgpu and CUDA GPU backends |
| **Install** | cargo add echidna |
| **Links** | [repository](https://github.com/Entrolution/echidna) · [documentation](https://docs.rs/echidna) · [benchmark](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/README.md) |

## Verdict

The Criterion table on an M4 Pro is real, but the headline '13x faster than num-dual and 9x faster than ad-trait forward mode' at 100 inputs pits echidna's reverse mode against forward-mode gradients, which need work proportional to the input count; that gap is algorithmic. Against ad_trait's reverse mode, the like-for-like comparison, echidna was 11 µs vs 20 µs at n=100 and 1.1 µs vs 2.0 µs at n=10 (about 1.8x), and at n=2 ad_trait forward (171 ns) beat it (184 ns).

**Why tier C:** First-party Criterion benchmark with public code and a named CPU; no rustc version or build flags, and a single synthetic function.

## Use it when

- You need gradients of scalar functions with many inputs, where reverse mode beats dual numbers
- You need Hessians, sparse Jacobians, Taylor-mode or GPU-batched derivatives from one library

## Skip it when

- Few inputs (n around 2): forward-mode duals were as fast or faster
- You only need simple forward derivatives and want the smallest dependency

## How it is fast

An Adept-style two-stack tape with 12-byte Copy variables keeps reverse-mode recording cheap and allocation-light, and reverse mode computes a full gradient in one backward sweep instead of one forward pass per input.

## What it costs

- Tape recording has memory and setup costs; the bytecode tape adds opcode dispatch overhead

## Problems with the evidence

- Headline ratios compare reverse mode with forward mode
- One synthetic function; real models with branching or large tapes may differ
- First-party benchmark, no toolchain stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | 2 | **184 ns** | 353 ns | 601 ns | 171 ns | 320 ns | | 10 | **1.1 µs** | 1.7 µs | 5.7 µs | 2.1 µs | 2.0 µs | | 100 | **11 µs** | 18 µs | 149 µs | 103 µs | 20 µs |
>
> — [github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b0…](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/README.md)

> At 100 inputs it is 13x faster than num-dual and 9x faster than ad-trait forward mode.
>
> — [github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b0…](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/README.md)

> Results from `cargo bench --bench comparison` on Apple M4 Pro.
>
> — [github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b0…](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/README.md)

> **Reverse mode** -- Adept-style two-stack tape with `Copy` AD variables (12 bytes for f64)
>
> — [github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b0…](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/README.md)

> num-dual = "0.14"
>
> — [github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b0…](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/Cargo.toml)

> ad_trait = "0.3.1"
>
> — [github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b0…](https://github.com/Entrolution/echidna/blob/b73a19dd7eaa34ade6e88e8ed3a77b065769d7bd/Cargo.toml)

</details>
