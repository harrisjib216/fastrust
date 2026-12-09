# zaw (zero-allocation WebAssembly interop, against wasm-bindgen)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [FFI binding generators](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Shared-buffer WebAssembly calling convention: 4-7x more calls per second than wasm-bindgen when returning arrays, with the same Rust kernel.

| | |
|---|---|
| **Beats** | wasm-bindgen exports taking slices and returning Vec, calling the same Rust kernel; plain JavaScript for reference |
| **Claimed result** | XOR Int32Array (Ryzen 9 9950X3D), calls/s zaw vs wasm-bindgen vs JS: 100 elements 9,831,208.13 vs 1,584,821.62 vs 1,631,622.42 (6.2x / 6.0x); 1,000 elements 6,150,536.15 vs 893,865.28 vs 539,915.19 (6.9x / 11.4x); 100,000 elements 104,868.29 vs 24,278.83 vs 7,628.23 (4.3x / 13.8x); 10 elements JS 17,681,821.08 vs zaw 10,647,196.94 (JS 1.6x faster). Transfer in, 10 elements: wasm-bindgen 20,230,511.47 vs zaw 16,528,150.55 |
| **Workload** | Passing an Int32Array and a scalar into WASM, XOR-ing every element and returning the result, at 10 to 100,000 elements; plus Float64Array transfer in/out and batched 4x4 matrix multiplication |
| **Metric** | calls per second (vitest bench, hz) |
| **Hardware** | AMD Ryzen 9 9950X3D |
| **Toolchain** | Rust 1.99.1 (rust-toolchain.toml); release profile opt-level 3, LTO, codegen-units 1, panic=abort |
| **Last commit** | 2026-11-09 |
| **Platforms** | wasm32-unknown-unknown with a TypeScript host; Rust and Zig guest implementations |
| **Install** | cargo add zaw (guest) and npm install zaw (host) |
| **Links** | [repository](https://github.com/stylearcade/zaw) · [documentation](https://github.com/stylearcade/zaw/blob/main/docs/getting-started.md) · [benchmark](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md) |

## Verdict

With the same auto-vectorised Rust XOR kernel behind both interfaces, zaw's shared-buffer protocol ran 6.2x as many calls per second as wasm-bindgen at 100 elements (9,831,208 vs 1,584,821 hz) and 4.3x at 100,000, on a Ryzen 9 9950X3D. The win is on returning data: transferring a Float64Array in, wasm-bindgen is slightly faster (20.2M vs 16.5M hz at 10 elements), while transferring out zaw is 4-11x faster. Below about 100 elements plain JavaScript beats both.

**Why tier A:** First-party, but the vitest bench harness, both Rust bindings over one shared kernel, the release profile (opt-level 3, LTO, codegen-units 1), the pinned Rust toolchain and the CPU are all public; the JS engine version and benchmark date are not stated.

## Use it when

- Hot WASM functions that return arrays or buffers to JavaScript
- Calling many small kernels where per-call interop overhead dominates

## Skip it when

- Mostly passing data into WASM, where wasm-bindgen is as fast or faster
- Tiny inputs (about 10 elements) where plain JS wins

## How it is fast

Host and module share fixed input/output regions in linear memory, so a call writes arguments in place and reads results as a typed-array view; wasm-bindgen's Vec return allocates in WASM and copies the result out on every call.

## What it costs

- Lower-level API with manually laid-out buffers instead of wasm-bindgen's generated glue

## Problems with the evidence

- JS engine (Node/V8) version and date not stated
- Benchmark kernels are deliberately cheap to expose interop cost

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> | 10            | `js`   | 1.6x faster | -            | 2.4x faster       | | 100           | `zaw`  | -           | 6.0x faster  | 6.2x faster       | | 1,000         | `zaw`  | -           | 11.4x faster | 6.9x faster       | | 10,000        | `zaw`  | -           | 12.8x faster | 3.3x faster       | | 100,000       | `zaw`  | -           | 13.8x faster | 4.3x faster       |
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/README.md)

> Running on AMD Ryzen 9 9950X3D 16-Core Processor
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · js            1,631,622.42  0.0002  8.1147  0.0006  0.0005  0.0038  0.0051  0.0140  ±3.43%   815813    · zig           9,785,143.82  0.0001  0.0854  0.0001  0.0001  0.0001  0.0001  0.0003  ±0.16%  4892572    · rust          9,831,208.13  0.0001  1.0151  0.0001  0.0001  0.0001  0.0002  0.0003  ±0.43%  4915605   fastest    · rust-bindgen  1,584,821.62  0.0003  0.5330  0.0006  0.0006  0.0030  0.…
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · js              539,915.19  0.0012  0.6530  0.0019  0.0016  0.0106  0.0180  0.0333  ±0.99%   269958   slowest
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · rust          6,150,536.15  0.0001  0.0567  0.0002  0.0002  0.0002  0.0002  0.0003  ±0.13%  3075269   fastest    · rust-bindgen    893,865.28  0.0004  0.7503  0.0011  0.0008  0.0085  0.0194  0.0320  ±1.57%   446933
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · js              7,628.23  0.1194  0.7511  0.1311  0.1287  0.2927  0.3208  0.4150  ±0.68%     3815   slowest
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · rust          104,868.29  0.0089  0.0751  0.0095  0.0094  0.0166  0.0222  0.0268  ±0.15%    52435   fastest    · rust-bindgen   24,278.83  0.0245  0.4438  0.0412  0.0333  0.2567  0.2886  0.3606  ±1.55%    12140
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · js            17,681,821.08  0.0000  0.4823  0.0001  0.0001  0.0001  0.0002  0.0003  ±0.54%  8840911   fastest
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · rust          10,647,196.94  0.0001  0.0977  0.0001  0.0001  0.0001  0.0002  0.0003  ±0.17%  5323599
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

>    · rust          16,528,150.55  0.0000  0.1874  0.0001  0.0001  0.0001  0.0001  0.0001  ±0.15%   8264076   slowest    · rust-bindgen  20,230,511.47  0.0000  0.0484  0.0000  0.0001  0.0001  0.0001  0.0001  ±0.13%  10115256   fastest
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/docs/benchmarks.md)

> pub fn xor_array_i32(values: &[i32], scalar: i32) -> Vec<i32> {     let mut result = vec![0i32; values.len()];     shared::xor_array_i32(values, scalar, &mut result);     result }
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/examples/wasm-rust/api_bindgen/lib.rs)

> opt-level = 3 lto = true codegen-units = 1
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/examples/wasm-rust/Cargo.toml)

> channel = "1.99.1"
>
> — [github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9f…](https://github.com/stylearcade/zaw/blob/e0c8793011d03b83b499bd60e6ed56ffd9fb3f98/rust-toolchain.toml)

</details>
