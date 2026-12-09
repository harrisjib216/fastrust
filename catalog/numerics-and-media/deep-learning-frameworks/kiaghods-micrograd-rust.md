# micrograd-rust (Rust port of Karpathy's micrograd scalar autograd engine, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Deep learning frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3 bindings for Python)` · `MIT` · 🟢 active

> Educational Rust port of micrograd whose 13-75x speedup is the native Rust binary over pure-Python micrograd; PyTorch, the actual default, is faster than it on all but the smallest network.

| | |
|---|---|
| **Beats** | Karpathy's micrograd (pure Python teaching engine); PyTorch, the default autograd framework, is in the same table |
| **Claimed result** | Per forward+backward pass, Python micrograd vs Rust (native binary) vs PyTorch: 41 params 0.13ms vs 0.01ms vs 0.08ms (13x); 353 params 1.32 vs 0.12 vs 0.07 ms (11x); 1,217 params 5.95 vs 0.38 vs 0.09 ms (16x); 4,481 params 30.41 vs 1.18 vs 0.08 ms (26x); 17,153 params 271.22 vs 4.51 vs 0.10 ms (60x); 67,073 params 1,496.61 vs 19.96 vs 0.12 ms (75x); 1,054,721 params Rust 389.09 ms vs PyTorch 0.86 ms (Python overflows the stack). PyPI summary: '13-75x faster' |
| **Workload** | 50 forward+backward passes of tanh MLPs with 3 inputs and two hidden layers of 4 to 1024 units on one input vector |
| **Metric** | time per forward+backward pass (lower is better) |
| **Toolchain** | Rust built with --release; PyO3 0.23 for the Python package |
| **Last commit** | 2026-11-18 |
| **Platforms** | Rust crate and CPython wheels |
| **Install** | pip install micrograd-rust |
| **Links** | [repository](https://github.com/kiaghods/micrograd-rust) · [documentation](https://pypi.org/project/micrograd-rust/) · [benchmark](https://github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf649f79a2e577faf/README.md) |

## Verdict

The 13-75x figures time the standalone Rust binary (rust/src/main.rs) against pure-Python micrograd, not the micrograd-rust Python package that PyPI advertises as '13-75x faster', where every scalar operation crosses PyO3. Against the default for autograd, the README's own PyTorch column is 1.3x to about 450x faster than the Rust engine on every network but the smallest.

**Why tier C:** First-party; the Python, Rust and PyTorch benchmark programs are in the repository, but no hardware, Python, PyTorch or Rust version is given.

## Use it when

- Learning how reverse-mode autodiff works, in Rust

## Skip it when

- Training or evaluating real networks: use PyTorch or another tensor framework
- You expect the README's speedups from the Python package; they were measured on the Rust binary

## How it is fast

The same scalar-graph algorithm as micrograd, but each node is a Rust struct and operations run as compiled code without interpreter dispatch or per-node Python objects; topological sort is not recursive, so large graphs do not overflow the stack.

## What it costs

- Scalar-valued graphs only; no tensors, GPU or batching

## Problems with the evidence

- The 'Rust' column is the native benchmark binary, not the Python package
- No hardware or software versions published
- Each benchmark uses a single input vector, a scalar-at-a-time workload that tensor frameworks are not built for

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> A Rust-backed scalar autograd engine. Drop-in replacement for Karpathy's micrograd, but 13-75x faster.
>
> — [pypi.org/pypi/micrograd-rust/json](https://pypi.org/pypi/micrograd-rust/json)

> 50 forward+backward passes per network size. Rust compiled with `--release`. PyTorch included for context.
>
> — [github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf64…](https://github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf649f79a2e577faf/README.md)

> | 3->4->4->1 | 41 | 0.13ms | 0.01ms | 0.08ms | **13x** | | 3->16->16->1 | 353 | 1.32ms | 0.12ms | 0.07ms | **11x** | | 3->32->32->1 | 1,217 | 5.95ms | 0.38ms | 0.09ms | **16x** | | 3->64->64->1 | 4,481 | 30.41ms | 1.18ms | 0.08ms | **26x** | | 3->128->128->1 | 17,153 | 271.22ms | 4.51ms | 0.10ms | **60x** | | 3->256->256->1 | 67,073 | 1,496.61ms | 19.96ms | 0.12ms | **75x** |
>
> — [github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf64…](https://github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf649f79a2e577faf/README.md)

> | 3->1024->1024->1 | 1,054,721 | stack overflow | 389.09ms | 0.86ms | - |
>
> — [github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf64…](https://github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf649f79a2e577faf/README.md)

>     println!("Rust micrograd benchmark ({n} forward+backward passes each)");
>
> — [github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf64…](https://github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf649f79a2e577faf/rust/src/main.rs)

>     benchmark("3->1024->1024->1", 3, &[1024, 1024, 1], n);
>
> — [github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf64…](https://github.com/kiaghods/micrograd-rust/blob/3db37d0da0019e14f947991cf649f79a2e577faf/rust/src/main.rs)

</details>
