# softfpu (software IEEE and x87 80-bit floating point, against Berkeley SoftFloat 3e)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Software floating point](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Safe-Rust, no_std soft-float library for 32-, 64- and 80-bit arithmetic and x87 transcendentals that beat Berkeley SoftFloat 3e in 39 of 40 native comparisons, mostly by 1.2x-2x.

| | |
|---|---|
| **Beats** | Berkeley SoftFloat 3e (C, 8086-SSE specialization, -O2 -flto), the reference software floating-point library used by emulators |
| **Claimed result** | Throughput relative to Berkeley SoftFloat 3e, native: f64 add 1.31×-1.61×; f64 multiply 1.02×-2.09×; f64 divide 1.22×-1.59×; 80-bit multiply 1.57×-2.98× (Zen 4 3.2 vs 8.1 ns/op; M3 Max 2.0 vs 5.9 ns/op); 80-bit divide 1.10×-2.23×. WebAssembly under V8: 80-bit multiply 1.11×-2.37×, 80-bit divide 1.27×-1.95× |
| **Workload** | Add, multiply, divide and square root on 2^20 (native) or 2^18 (wasm32) random operand pairs within 30 binades of 1, round to nearest with x86 NaN rules, for 64-bit and 80-bit extended precision |
| **Metric** | ns per operation (best of 7 passes natively, best of 9 in wasm32) and throughput ratio |
| **Hardware** | AMD EPYC Genoa cloud VM (Zen 4), Intel Core i5-6200U (Skylake), Intel N100 (Gracemont), Raspberry Pi 5 (Cortex-A76), Apple M3 Max; pinned to one core except on the M3 Max |
| **OS** | Linux and macOS |
| **Toolchain** | softfpu with fat LTO and one codegen unit for the default target (baseline x86-64); Berkeley with GCC 14.2 (Linux) or Apple clang 17; wasm32: Rust 1.100 and Zig 0.17, V8 15.6 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target including no_std and wasm32 (uses only core; no allocation) |
| **Install** | cargo add softfpu |
| **Links** | [repository](https://github.com/robertothais/softfpu) · [documentation](https://docs.rs/softfpu) · [benchmark](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md) |

## Verdict

On five CPUs softfpu had higher throughput than Berkeley SoftFloat in 39 of 40 native comparisons and tied the last (f64 multiply on an M3 Max): 1.02x-2.09x for f64 operations and 1.10x-2.98x for 80-bit ones, with matching checksums. Under V8 in wasm32 it was 1.11x-2.37x faster on all 24 comparisons. Gains are real but mostly below 2x outside 80-bit multiply.

**Why tier C:** First-party with a detailed method (operand distribution, best-of passes, core pinning, compilers and flags for both sides, five named machines), but only softfpu's side of the harness is in the repository and each native timing is the mean of two runs.

## Use it when

- Emulators or virtual machines that must reproduce x87 80-bit or IEEE results bit for bit, including flags
- Deterministic floating point on targets without an FPU, or in wasm32

## Skip it when

- You can use the hardware FPU: native f64 operations are far faster than any soft float
- You need formats softfpu does not cover; it implements 32-, 64- and 80-bit encodings only

## How it is fast

Every format is decoded into one representation (sign, exponent, 64-bit normalized significand), and kernels return an intermediate rounded to odd at two extra bits, so one rounding step serves every precision and range response. Common cases (normal operand pairs for add and multiply) run inline with rare cases moved to cold paths, and division, square root and reciprocals use the dedicated algorithms documented in its doc folder.

## What it costs

- A different API from SoftFloat's C functions; not a drop-in for code that links SoftFloat
- The convenient math module rounds to nearest; other rounding modes, tininess rules and precision control go through the lower-level x86 API

## Problems with the evidence

- The Berkeley timing harness is not in the repository
- Native timings are the mean of two runs (five on the M3 Max, whose runs varied by up to 9%)
- Young crate (0.3.0)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Across five processors, softfpu had higher throughput in 39 of 40 comparisons and effectively tied Berkeley on the remaining one.
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

> | f64 add            | 1.35× |   1.31× |     1.31× |      1.45× |        1.61× | | f64 multiply       | 2.01× |   2.09× |     1.95× |      1.79× |        1.02× | | f64 divide         | 1.59× |   1.22× |     1.45× |      1.41× |        1.47× | | f64 square root    | 1.43× |   1.59× |     1.42× |      1.36× |        1.60× | | 80-bit add         | 1.45× |   1.30× |     1.35× |      1.22× |        1.7…
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

> | 80-bit multiply    |   3.2 / 8.1 |  9.3 / 14.6 |  5.4 / 12.9 |  8.3 / 14.0 |    2.0 / 5.9 |
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

> For 80-bit division, throughput ranged from 1.27× Berkeley's on Gracemont to 1.95× on the Apple M3 Max. For 80-bit multiplication, the range was wider, from 1.11× on Zen 4 to 2.37× on the M3 Max.
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

> The machines are an AMD EPYC Genoa cloud VM (Zen 4), an Intel Core i5-6200U   (Skylake), an Intel N100 (Gracemont), a Raspberry Pi 5 (Cortex-A76) and an   Apple M3 Max.
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

> Native Berkeley builds use its `8086-SSE` specialization with `-O2 -flto`, compiled   by GCC 14.2 on Linux and Apple clang 17 on macOS.
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

> A native   timing is the mean of two runs, or of five on the Apple M3 Max, whose runs   varied by up to 9%.
>
> — [github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739b…](https://github.com/robertothais/softfpu/blob/ad4975304554a005e373601792739bed129bb78a/doc/performance.md)

</details>
