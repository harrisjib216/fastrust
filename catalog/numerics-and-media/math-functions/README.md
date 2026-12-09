# Elementary math functions

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** std's f32/f64 methods, which call the platform libm.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**strength_reduce (division by a runtime-constant divisor via multiply and shift)**](ejmahler-strength-reduce.md) | Runtime-constant integer division by multiply and shift; independently 5.5x faster than hardware u64 division on a 2017 Intel, 2.2x when divisors vary. | B | ✅ Holds up |
| [**fast-srgb8 (linear f32 to and from 8-bit sRGB)**](thomcc-fast-srgb8.md) | Table-driven linear-float/sRGB-u8 conversion that skips powf; 6.7x to about 50x faster than the naive formula in its own benchmarks, and spec-exact. | C | ✅ Holds up |
| [**fastdiv (division by a runtime-constant divisor)**](kitegi-fastdiv.md) | Precomputes a multiplier for a divisor known only at run time so u32/u64 division and remainder run about 3x faster than the hardware divide on an i5-11400. | C | ✅ Holds up |
| [**core-math (Rust API for the correctly rounded CORE-MATH C library)**](jdh8-core-math.md) | Rust API for the correctly rounded CORE-MATH C library; faster than glibc on 39 of 54 float/double functions, but slower on exp, log and pow. | C | 🟡 Holds up in part |
| [**fast-math (approximate f32 log2, exp, exp2, atan, atan2)**](huonw-fast-math.md) | Approximate f32 log2, exp and atan; its one timing (2015) shows log2 3.6x faster than std at up to 2.2% relative error. | C | 🟡 Holds up in part |
| [**fast-powi**](mikem8891-fast-powi.md) | Integer powers through hard-coded shortest multiplication chains for i8/u8 exponents, about 10x faster than f64::powi with runtime exponents in the author's run. | C | 🟡 Holds up in part |
| [**fast_inv_sqrt**](emkw-rust-fast-inv-sqrt.md) | The Quake III fast inverse square root as a Rust trait; its 2016 README times it 2.2x to 3.3x faster than an exact 1/sqrt, at the cost of about 0.2% error. | C | 🟡 Holds up in part |
| [**fastapprox (port of Paul Mineiro's fastapprox: fast and faster f32 approximations)**](loony-bean-fastapprox-rs.md) | Rust port of fastapprox's f32 approximations; the 15%-error "faster" set beats std 1.2x-5.6x, the 1%-error "fast" set wins on log and pow only. | C | 🟡 Holds up in part |
| [**specialized-div-rem (u128/i128 division algorithms)**](aaronkutch-specialized-div-rem.md) | u128/i128 division algorithms that ran up to 11x faster than Rust's built-in division in 2020; compiler-builtins adopted them, so / is now the same code. | A | ❌ Doesn't hold up |
| [**erydanos (scalar and SIMD math routines)**](awxkee-erydanos.md) | Scalar, NEON, SSE and AVX math routines (sin, pow, asin and others) whose published speedups over libm come from a broken benchmark. | D | ❌ Doesn't hold up |
