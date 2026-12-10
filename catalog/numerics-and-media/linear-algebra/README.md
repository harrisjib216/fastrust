# Linear algebra

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** nalgebra and ndarray.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**la-stack (fixed-dimension stack-allocated linear algebra)**](acgetchell-la-stack.md) | Small fixed-dimension f64 linear algebra on stack arrays, with LU, LDLT and certified determinants; 1.3x to 3.2x faster than nalgebra's SMatrix for LU solves up to D=8. | A | ✅ Holds up |
| [**nalgebra with SIMD AoSoA types (f32x4/f32x8/f32x16)**](dimforge-nalgebra.md) | nalgebra's generic SIMD AoSoA types (Vector3<f32x4> and friends) ran 2x to 4x faster than plain f32 nalgebra on batched math in a 2020 benchmark, on par with ultraviolet. | A | ✅ Holds up |
| [**CFAVML (SIMD vector math, against ndarray with OpenBLAS and SimSIMD)**](chillfish8-cfavml.md) | no_std SIMD vector math: ties OpenBLAS on dot, 2.4-3.7x ndarray on distances and sums, but SimSIMD wins on cosine. | C | ✅ Holds up |
| [**glam (SIMD 3D math types)**](bitshifter-glam-rs.md) | 3D math library with SIMD-backed Vec4/Mat4/Quat; 2-12x faster than nalgebra on matrix and transform ops, slower on some vector ops. | A | 🟡 Holds up in part |
| [**OxiBLAS**](cool-japan-oxiblas.md) | Pure-Rust BLAS/LAPACK that runs GEMM at 92-120% of OpenBLAS on one Apple M3 core; its bigger multi-thread wins come from OpenBLAS scaling poorly onto efficiency cores. | A | 🟡 Holds up in part |
| [**ultraviolet (scalar and SoA "wide" graphics math)**](fu5ha-ultraviolet.md) | Non-generic graphics math with scalar and SoA "wide" types; 1.5-17x faster than nalgebra on matrix inverse and determinant, about even elsewhere. | A | 🟡 Holds up in part |
| [**vek (generic 2D-4D game math)**](yoanlcq-vek.md) | Generic 2D-4D math for game engines; 1.2-4x faster than nalgebra on 4x4 determinant, inverse, multiply and transforms in mathbench, even elsewhere. | A | 🟡 Holds up in part |
| [**faer (dense linear algebra)**](sarah-quinones-faer-rs.md) | Pure-Rust dense linear algebra; 5-13x faster than nalgebra on large decompositions, about even on matmul and slower on tiny matrices. | C | 🟡 Holds up in part |
| [**iter_num_tools (linspace and numeric range iterators)**](conradludgate-iter-num-tools.md) | linspace/logspace/arange iterators for floats that beat itertools-num by about 1.8x but are level with a hand-written std map. | C | 🟡 Holds up in part |
| [**micro_ndarray (minimal n-dimensional array)**](tudbut-micro-ndarray.md) | Dependency-free n-dimensional array that is slower than ndarray in 2D to 4D and only wins in 7D against ndarray's dynamic-dimension path with a different loop body. | C | 🟡 Holds up in part |
| [**numeris**](ssmichael1-numeris.md) | no_std numerics library whose small-matrix QR, SVD and eigendecompositions beat nalgebra by 1.5-2.5x, while nalgebra keeps the edge on matmul, LU and Cholesky. | C | 🟡 Holds up in part |
| [**Rust kernels for the Python Tensor Toolbox (pyttb), Sandia study, against Python loops, Numba and pyttb's NumPy code**](arxiv-org-abs-2510-01495.md) | Study of Rust extension kernels for pyttb: 100x+ over pure-Python loops but level with Numba, and about 10x over pyttb's NumPy sparse tensor-times-vector, figures only. | D | 🟡 Holds up in part |
| [**cgmath (computer graphics math)**](rustgd-cgmath.md) | Graphics math library with 2D-4D types; 17x faster than nalgebra on 4x4 determinant but 1.8-3.2x slower on 3x3 and transform ops in mathbench. | A | ❌ Doesn't hold up |
| [**SciRS2 (SciPy-style scientific computing in pure Rust)**](cool-japan-scirs.md) | Large pure-Rust SciPy-style library whose README speedup table (1.15x to 30x) never names what it was compared against. | D | ❌ Doesn't hold up |
| [**spaceform (SIMD 3D math, against cgmath)**](sparkypotato-spaceform.md) | SIMD 3D math library whose 'blows cgmath out of the water' table times loop-invariant work at about one cycle per op. | D | ❌ Doesn't hold up |
