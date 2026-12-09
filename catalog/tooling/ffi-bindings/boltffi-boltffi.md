# BoltFFI (bindings generator for Swift, Kotlin, Java, C#, Python and WASM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [FFI binding generators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust bindings generator; hundreds of times faster than UniFFI on Swift calls and wasm-bindgen on struct arrays, but 1.1x to 6.4x on JVM record calls and level on WASM scalars.

| | |
|---|---|
| **Beats** | UniFFI (Swift, Kotlin/JNA) and wasm-bindgen (WASM in Node.js), with uniffi-bindgen-java (Java FFM) alongside on the JVM |
| **Claimed result** | Swift on Apple M3, BoltFFI vs UniFFI: noop <1 ns vs 1,416 ns (>1000x), counter_increment 1k calls 1,083 ns vs 1,388,895 ns (1,282x), generate_locations_1k 4,167 ns vs 1,276,333 ns (306x), echo_string_1k 10,209 ns vs 14,292 ns (1.4x), generate_user_profiles_1k 701,604 ns vs 5,174,792 ns (7.4x). JVM on M4 Max, BoltFFI JNI / uniffi-bindgen-java FFM / UniFFI Kotlin-JNA: noop 3 ns / 5 ns / 2,418 ns; inc_u64 98 ns / 5 ns / 2,356 ns; find_even (100x) 11,142 ns / 5,431 ns / 650,098 ns; generate_locations_1k 7,039 ns / 16,640 ns / 25,642 ns; generate_trades_10k 65,979 ns / 183,427 ns / 144,455 ns; generate_user_profiles_1k 287,604 ns / 352,007 ns / 316,651 ns. WASM on M3 vs wasm-bindgen: noop 2 ns vs 2 ns (1x), generate_particles_1k 29,886 ns vs 13,532,530 ns (453x), generate_locations_1k 21,931 ns vs 4,037,879 ns (184x), generate_i32_vec_1k 623 ns vs 559 ns (-1.1x), roundtrip_i32_vec_1k 1,305 ns vs 1,228 ns (-1.1x). On the JVM, BoltFFI over UniFFI Kotlin/JNA on generate_locations_1k is 3.6x (derived from page data). |
| **Workload** | The same Rust demo crate exported through each generator, called from Swift (swift-benchmark), Kotlin and Java (JMH on JDK 25) and Node.js (benchmark.js): no-op and scalar calls, strings, generating and summing 100 to 100k records or primitives, object method calls and callbacks |
| **Metric** | time per call or per batch |
| **Hardware** | Apple M3 (Swift and WASM tables), Apple M4 Max (JVM table) |
| **OS** | macOS |
| **Toolchain** | JDK 25 for the JVM table; Swift, Node.js and rustc versions not stated; snapshot labelled BoltFFI v0.24.0 |
| **Measured** | 2026-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Generates bindings for Swift (iOS, macOS), Kotlin and Java (Android, JVM), C#, Python and WebAssembly |
| **Install** | cargo add boltffi (plus the boltffi CLI to generate bindings) |
| **Links** | [repository](https://github.com/boltffi/boltffi) · [documentation](https://docs.rs/boltffi) · [benchmark](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md) |

## Verdict

The README headline, 'up to 1,000x faster than UniFFI' and 'up to 450x faster than wasm-bindgen', takes the best rows from a much larger table. On the JVM, BoltFFI's lead over UniFFI Kotlin/JNA on calls that move collections of records is 1.1x to 6.4x (for example 7,039 ns vs 25,642 ns for 1k locations), the FFM-based uniffi-bindgen-java beats BoltFFI on three calls (inc_u64 5 ns vs 98 ns, find_even 5,431 ns vs 11,142 ns), and against wasm-bindgen BoltFFI ties on scalars and primitive vectors and is 1.1x slower on two cases (ratios derived from page data). The very large ratios are real but specific: per-call overhead of UniFFI's Swift and Kotlin/JNA paths, and wasm-bindgen materialising arrays of structs as JS objects.

**Why tier C:** First-party. Harnesses for every platform are in the repository and CI publishes runs to a dashboard repository, but the README tables are a static snapshot on Apple M3 and M4 Max with no OS, Xcode, Node.js or rustc versions; the Swift table dates from February 2026, before the first crates.io release.

## Use it when

- A Swift or Kotlin app makes many fine-grained calls into Rust, where UniFFI's per-call overhead (about 1.4 µs on Swift, 2.4 µs on Kotlin/JNA in these tables) dominates
- WASM code passes arrays of structs between Rust and JavaScript

## Skip it when

- Your WASM boundary carries only scalars or primitive vectors: wasm-bindgen measured the same or slightly faster
- You target the JVM with Java 22+: uniffi-bindgen-java over FFM was faster than BoltFFI on three of the 42 JVM rows and mostly 1.2x to 3.3x behind on the rest (derived from page data)

## How it is fast

Primitives pass as raw values and structs of primitive fields pass as pointers to memory both sides read directly, instead of UniFFI's serialisation of every value into a RustBuffer. For WASM it uses a wire buffer without per-field allocation rather than building a JavaScript object per struct; only strings and collections are encoded.

## What it costs

- A newer, less widely used generator than UniFFI or wasm-bindgen, with a different annotation model (#[data], #[export])

## Problems with the evidence

- The README headline quotes only the largest ratios; the full tables in benchmarks/README.md show ties and losses
- First-party snapshot on Apple Silicon only; Android, iOS-device and x86 numbers are not in the README
- The dashboard repository is named as the source of truth, but the README tables are a static snapshot

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> A high-performance multi-language bindings generator for Rust. Up to 1,000x faster than UniFFI. Up to 450x faster than wasm-bindgen.
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/README.md)

> The tables below are a static snapshot from v0.24.0 on Apple M3 / M4 Max and are kept here for quick reference only
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | noop | <1 ns | 1,416 ns | >1000x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | echo_string_1k | 10,209 ns | 14,292 ns | 1.4x | | generate_locations_1k | 4,167 ns | 1,276,333 ns | 306x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | generate_user_profiles_1k | 701,604 ns | 5,174,792 ns | 7.4x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | counter_increment (1k calls) | 1,083 ns | 1,388,895 ns | 1,282x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> Three-way comparison: BoltFFI (JNI), uniffi-bindgen-java (Java FFM), and UniFFI (Kotlin/JNA). All benchmarks run on JDK 25
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | noop                              | 3 ns          | 5 ns                      | 2,418 ns            |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | inc_u64                           | 98 ns         | 5 ns                      | 2,356 ns            |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | find_even (100x)                  | 11,142 ns     | 5,431 ns                  | 650,098 ns          | | generate_locations_1k             | 7,039 ns      | 16,640 ns                 | 25,642 ns           |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | generate_trades_10k               | 65,979 ns     | 183,427 ns                | 144,455 ns          |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | generate_user_profiles_1k         | 287,604 ns    | 352,007 ns                | 316,651 ns          |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | noop | 2 ns | 2 ns | 1x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | generate_locations_1k | 21,931 ns | 4,037,879 ns | 184x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | generate_particles_1k | 29,886 ns | 13,532,530 ns | 453x | | generate_i32_vec_1k | 623 ns | 559 ns | -1.1x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> | roundtrip_i32_vec_1k | 1,305 ns | 1,228 ns | -1.1x |
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> BoltFFI wins for real-world mixed data, and ties or is slightly slower than wasm-bindgen on scalar types.
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/benchmarks/README.md)

> BoltFFI uses zero-copy where possible. Primitives pass as raw values. Structs with primitive fields pass as pointers to memory both sides can read directly. WASM uses a wire buffer format that avoids per-field allocation. Only strings and collections go through encoding.
>
> — [github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc6…](https://github.com/boltffi/boltffi/blob/29becc06b71a238f527e333857c797b5fc605452/README.md)

</details>
