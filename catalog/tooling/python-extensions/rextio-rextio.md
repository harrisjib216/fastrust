# Rextio (compile typed Python functions to Rust/PyO3 with Python fallback, PyPI: rextio)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (generated PyO3 from typed Python)` · `MIT` · 🟢 active

> A typed-Python-to-Rust compiler with a rigorous benchmark harness: 58-66x on pure-Python loops, about parity on PyTorch/TensorFlow, and published losses.

| | |
|---|---|
| **Beats** | The untouched Python source of each benchmark case, run in a fresh CPython 3.11.9 process |
| **Claimed result** | Core hybrid 57.729×; NumPy mixed fusion 2.523×; NetworkX Dijkstra 3.679×; pandas Series.map 66.143×; PyTorch CPU 1.017×; TensorFlow CPU 1.040×; retained losses 0.248× to 0.587× |
| **Workload** | Six predeclared CPU workloads: integer loop, NumPy elementwise fusion, NetworkX Dijkstra, pandas Series.map chain, PyTorch/TensorFlow CPU |
| **Metric** | three-run median source/native speedup |
| **Hardware** | Apple M4 Pro (Mac16,11) |
| **OS** | macOS |
| **Toolchain** | CPython 3.11.9 |
| **Measured** | 2026-07-26 |
| **Last commit** | 2026-08-03 |
| **Platforms** | CPython 3.11 only, with a Rust toolchain |
| **Install** | pip install rextio |
| **Links** | [repository](https://github.com/rextio/rextio) · [documentation](https://pypi.org/project/rextio/) · [benchmark](https://github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da115cff317fe075c/README.md) |

## Verdict

The README's six figures match the canonical cohort in the separate rextio-benchmark repository. That run is three chronological runs on an Apple M4 Pro, each lane in a fresh process, every output checked, the native route verified before timing, and max deviation at most 3.88%. The same report keeps the losses: NumPy non-fused phase 0.248×, NumPy dot (BLAS) 0.587×, F64 direct-sink boundary 0.305×, TensorFlow small batch 0.494×. PyTorch and TensorFlow headlines are parity (1.017×, 1.040×). The big wins come from pure-Python baselines. 'Core hybrid' (57.729×) is a nested integer loop. 'pandas Series.map' (66.143×) chains three Series.map calls with plain Python functions, where idiomatic vectorised pandas arithmetic would avoid the per-element Python calls. Numba and Cython, the usual compilers for such loops, are not compared. Only CPython 3.11 is supported.

**Why tier A:** First-party, with a separate auditable harness, hashed raw evidence, stated hardware, Python version and commit.

## Use it when

- You have typed Python hot loops on CPython 3.11 and want a native build with a checked fallback

## Skip it when

- Your code is already vectorised NumPy/pandas or framework calls (gains near 1x or below)
- You need Python 3.12+

## How it is fast

Lowers accepted typed functions to Rust via PyO3 and generates import-compatible wrappers, keeping a Python fallback.

## What it costs

- Supported subset only; build step and Rust toolchain required

## Problems with the evidence

- Big wins are against pure-Python loops and Series.map with Python functions
- Numba/Cython not compared
- CPython 3.11 only

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Three-run medians on **Mac16,11 / Apple M4 Pro**, **2026-07-26**, CPython **3.11.9**:
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> | Core hybrid | 57.729× |
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> | NumPy mixed fusion | 2.523× |
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> | NetworkX Dijkstra | 3.679× |
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> | pandas `Series.map` | 66.143× |
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> | PyTorch CPU deep MLP | 1.017× |
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> | TensorFlow CPU eager chain | 1.040× |
>
> — [github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a19…](https://github.com/rextio/rextio/blob/694845d7673b3bd5248ba509b91d214b44a193b0/README.md)

> NumPy non-fused phase 1 **0.248×**, NumPy `dot` BLAS negative control **0.587×**, NumPy F64 direct-sink boundary **0.305×**, and TensorFlow small-batch pre/post **0.494×**
>
> — [github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da11…](https://github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da115cff317fe075c/README.md)

> | NumPy mixed fusion | 2.523× | 3.88% |
>
> — [github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da11…](https://github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da115cff317fe075c/README.md)

> scaled = series.map(scale)     shifted = scaled.map(shift)     return shifted.map(predicate)
>
> — [github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da11…](https://github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da115cff317fe075c/cases/pandas/src/pandas_case/workload.py)

> CPython **3.11 only**
>
> — [github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da11…](https://github.com/rextio/rextio-benchmark/blob/d564edac3d057daef8123d4da115cff317fe075c/README.md)

</details>
