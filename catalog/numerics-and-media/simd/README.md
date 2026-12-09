# SIMD

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Scalar loops left to LLVM's auto-vectorizer.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cute-nucleotides (SIMD 2-bit DNA encoding)**](daniel-liu-c0deb0t-cute-nucleotides.md) | Bit-twiddling AVX2/BMI2 routines that pack DNA into 2-bit codes about 15x faster than a scalar lookup table, faster than memcpy. | A | ✅ Holds up |
| [**hamming-bitwise-fast (Hamming distance between bit vectors)**](emschwartz-hamming-bitwise-fast.md) | Auto-vectorised Hamming distance for binary embeddings; 4.6x faster than a plain u64 loop on 128-byte vectors on Zen 5 and ahead of simsimd and triple_accel when the size is a compile-time constant. | C | ✅ Holds up |
| [**slipstream**](vorner-slipstream.md) | Stable-Rust "vector" array types that steer LLVM's auto-vectorizer; a float sum ran about 3.7x faster than the plain iterator and near hand-written SSE. | C | ✅ Holds up |
| [**packed_simd (portable SIMD vector types, the std::simd prototype)**](rust-lang-packed-simd.md) | The 2018 prototype of std::simd; its example ports ran 4x to 6x faster single-threaded than scalar Rust built for the native CPU, but the crate is nightly-only and superseded by std::simd. | A | 🟡 Holds up in part |
| [**wide (f32x4/f32x8 SIMD types, measured through ultraviolet and nalgebra/simba AoSoA types)**](lokathor-wide.md) | Stable-Rust SIMD vector types; AoSoA math built on them runs 4-12x faster than one-at-a-time glam in mathbench, with target-cpu=native. | A | 🟡 Holds up in part |
| [**f32/f64 algebraic_add, algebraic_mul and friends (algebraic float operators)**](std-f64-algebraic-ops.md) | Stable float methods that let the compiler reassociate arithmetic; in an independent test they turned a scalar float reduction into SIMD code about 1.7x faster, and a pairwise sum faster than NumPy's. | B | 🟡 Holds up in part |
| [**argminmax (SIMD argmin and argmax)**](jvdd-argminmax.md) | SIMD argmin/argmax for slices, ndarray and arrow; 3x to 20x over a scalar loop for 32-bit and smaller types, little or nothing for 64-bit types on older CPUs and ARM. | C | 🟡 Holds up in part |
| [**argmm (SSE argmin/argmax for slices)**](minimalrust-argmm.md) | SSE argmin/argmax that is 3.5x faster than a scalar loop for f32 but only 1.3-1.5x for i32 and u16, on 512 elements; superseded by argminmax. | C | 🟡 Holds up in part |
| [**black_scholes_pricer (SIMD Black-Scholes)**](ronniec95-black-scholes.md) | Black-Scholes pricer with an 8-wide f32 SIMD path that priced 10 million options about 7.5x faster than its own scalar code built with the same CPU features. | C | 🟡 Holds up in part |
| [**NumKong, formerly SimSIMD (SIMD distance kernels)**](ashvardanian-numkong.md) | SIMD distance kernels in C with Rust bindings; up to 118x faster than GCC's f16 loops, but 1.15-2.1x faster than GCC's auto-vectorized f32 loops, and never measured against Rust. | C | 🟡 Holds up in part |
| [**std::simd (portable SIMD, nightly only)**](std-simd-portable-simd.md) | Portable SIMD vector types in std; can beat auto-vectorized loops, but still nightly-only and with little published Rust benchmark data. | C | 🟡 Holds up in part |
| [**simd-slice (std::simd reductions and math on slices)**](elbaro-simd-slice.md) | Extension trait adding std::simd reductions and elementwise math to slices; its 4.8x over a naive sum comes from an unpublished baseline loop. | D | 🟡 Holds up in part |
| [**arrow-rs `simd` feature (hand-written packed_simd arithmetic kernels)**](apache-arrow-rs-simd-feature.md) | Arrow's hand-written packed_simd kernels lost to auto-vectorized scalar loops (1.5-2.1x slower) and were removed; the default won. | A | ❌ Doesn't hold up |
| [**faster (SIMD iterators)**](adamniederer-faster.md) | A 2018 nightly-only SIMD iterator library that showed up to about 8x over scalar loops in its own microbenchmarks but no longer builds on current Rust. | C | ❌ Doesn't hold up |
| [**memcmp (memcmp for integer slices)**](daramos-rust-memcmp.md) | 2015 workaround that compared integer slices with memcmp, 67x faster than the slice == of the time; std now does the same itself. | C | ❌ Doesn't hold up |
| [**newel (vectorized column evaluator)**](graydon-newel.md) | Bulk SIMD column operations for interpreters; its 6x 'SIMD over scalar' numbers come from a baseline that calls a non-inlined function per element. | C | ❌ Doesn't hold up |
| [**unroll (#[unroll_for_loops] proc macro)**](gitlab-com-elrnv-unroll.md) | Proc macro that textually unrolls constant-bound for loops; its 3x matrix-vector speedup comes from a benchmark with loop-invariant, non-black_boxed inputs. | C | ❌ Doesn't hold up |
| [**polynomial-simd (portable-SIMD polynomial evaluation)**](tiagocavalcante-polynomial-simd.md) | Nightly std::simd polynomial evaluator whose "~2x faster than a simple loop" comes from a single timing that the optimizer can reduce to one call. | D | ❌ Doesn't hold up |
