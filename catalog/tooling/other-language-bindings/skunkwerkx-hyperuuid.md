# HyperUuid (one Rust UUID core for Swift, Java and other languages, against Foundation.UUID() and UUID.randomUUID())

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust core over a C ABI, with Swift, Java, C#, Python, Ruby, PHP, R, TypeScript and Go bindings` · `MIT` · 🟢 active

> One Rust UUID v4/v5/v7 core behind Swift, Java and seven other bindings; 11-16x faster than Foundation.UUID() and 2.8-5.1x than UUID.randomUUID(), measured on Linux only.

| | |
|---|---|
| **Beats** | Each platform's own UUID call: Foundation.UUID() in Swift, java.util.UUID.randomUUID() on the JVM |
| **Claimed result** | Linux x64, Intel Core i9-11900H. Swift 6.3.3, package-benchmark p50 of 10,000 samples: Foundation.UUID() 1,325 ns, newV4() 85 ns (16x), newV5 122 ns (11x), newV7() 107 ns (12x). Java JDK 25, JMH: UUID.randomUUID() 160.6 ns, newV4() 31.5 ns (5.1x), newV5() 57.3 ns (2.8x), newV7() 35.8 ns (4.5x). On an Apple M6 the TypeScript binding's newV4() was 4.1x slower than crypto.randomUUID() on Node |
| **Workload** | Generating one UUID per call (v4 random, v5 name-based, v7 time-ordered) through each language binding, warmed |
| **Metric** | time per call (p50 for Swift, JMH average time for Java; lower is better) |
| **Hardware** | Intel Core i9-11900H (Linux x64); Apple M6 (Mac18,5) for the Go, R and TypeScript rows |
| **OS** | Linux x64; macOS for the Apple M6 rows |
| **Toolchain** | Swift 6.3.3 with package-benchmark, release build; JDK 25 with JMH (FFM downcalls); Rust core, edition 2024, rust-version 1.89 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Swift Package (Linux, macOS, iOS and others), Java on Maven Central (FFM on JDK 22+), and bindings for .NET, CPython, CRuby, PHP, R, Node/Bun and Go |
| **Install** | Swift: .package(url: "https://github.com/SkunkWerkx/HyperUuid", from: ...); Java: io.github.skunkwerkx:hyperuuid from Maven Central |
| **Links** | [repository](https://github.com/SkunkWerkx/HyperUuid) · [documentation](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/docs/benchmarks.md) · [benchmark](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/README.md) |

## Verdict

On Linux x64 the Swift binding generated a v4 UUID in 85 ns against 1,325 ns for Foundation.UUID() (16x) and the Java binding in 31.5 ns against 160.6 ns for UUID.randomUUID() (5.1x). But both were measured only on Linux, where the core draws from a user-space ChaCha20 pool; on Apple platforms it calls CCRandomGenerateBytes for every id, which the project's own Apple M6 numbers show losing to buffered system generators, so the 11-16x has not been shown on iOS or macOS, where Swift's Foundation is used.

**Why tier A:** First-party, but every binding has its ecosystem's harness in the repository (package-benchmark for Swift, JMH for Java) with the CPU, toolchain versions and sample counts stated.

## Use it when

- You generate many UUIDs on Linux servers from Swift or the JVM
- You need v7 or v5 UUIDs that Foundation and java.util.UUID don't offer, identical across languages

## Skip it when

- You generate UUIDs on iOS or macOS and expect the Linux speedup: on Apple platforms the core asks the OS generator for every id
- You only need a v4 now and then: the stdlib call avoids shipping a native library

## How it is fast

Each call is a direct call into a linked Rust library that writes 16 bytes into caller-owned stack scratch, with no allocation; on Linux the random bytes come from a buffered user-space ChaCha20 pool keyed from getrandom instead of a system call per id. Java uses FFM critical downcalls with a per-thread scratch buffer.

## What it costs

- One more native library per platform to ship
- The Java binding's fast path needs FFM (JDK 22+)

## Problems with the evidence

- Swift and Java were measured on Linux x64 only; Swift on Linux uses the open-source Foundation, not Apple's
- The v7 figures predate a per-millisecond re-seed change to the core (2026-10-27)
- On the Apple M6, the TypeScript binding lost to crypto.randomUUID() because of the per-id OS random call, the same path Swift uses on Apple platforms
- Android (JNI) is not measured

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> | Swift | **11-16x faster** | `Foundation.UUID()` |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/README.md)

> | Java | **2.8-5.1x faster** | `UUID.randomUUID()` |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/README.md)

> The Go, R and TypeScript rows were measured on an Apple M6 (Mac18,5) under macOS, every other row on linux-x64 on an Intel Core i9-11900H, so the two groups are not comparable with each other.
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/README.md)

> The linux-x64 rows' v7 figures were measured before the per-millisecond re-seed (core change, 2026-10-27); the Apple M6 rows after it, and after the switch to `CCRandomGenerateBytes` on Apple platforms (2026-10-28).
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/README.md)

> Measured with [`package-benchmark`](https://github.com/ordo-one/package-benchmark) (`swift package benchmark run` in `Benchmarks/`, release build, linux-x64 on an Intel Core i9-11900H, Swift 6.3.3, p50 of 10,000 samples):
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/swift/README.md)

> | `Foundation.UUID()` | 1,325 ns | baseline | 0 |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/swift/README.md)

> | `UuidGenerator.newV4()` | 85 ns | **16x faster** | 0 |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/swift/README.md)

> | `UuidGenerator.newV5(namespace:name:)` | 122 ns | **11x faster** | 0 |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/swift/README.md)

> | `UuidGenerator.newV7()` † | 107 ns | **12x faster** | 0 |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/swift/README.md)

> Real numbers, [JMH](https://github.com/openjdk/jmh) (`./gradlew :benchmarks:jmh`), linux-x64 (an Intel Core i9-11900H), JDK 25, 3 warmup + 5 measurement iterations, average time mode, `-prof gc` for the allocation column:
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/java/README.md)

> | `UUID.randomUUID()` | 160.6 ns | 128 | baseline |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/java/README.md)

> | `UuidGenerator.newV4()` | 31.5 ns | 32 | **5.1x faster** |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/java/README.md)

> | `UuidGenerator.newV5()` | 57.3 ns | 64 | **2.8x faster** |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/java/README.md)

> | `UuidGenerator.newV7()` † | 35.8 ns | 32 | **4.5x faster** |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/java/README.md)

> | `newV4()` | 239 ns | 258 ns | `crypto.randomUUID()`: 58.0 ns / 40.5 ns: **4.1x / 6.4x slower** |
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/docs/benchmarks.md)

> The losses are the random source: on Apple platforms the core asks `CCRandomGenerateBytes` for every id (the user-space ChaCha20 pool in `rust/src/entropy.rs` is Linux only)
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/docs/benchmarks.md)

> Entropy for every generator: [`fill`] is `getrandom::fill`, except on Linux, where it is //! ChaCha20 run in user space in one of two shapes, on Android, which has the first, on //! Apple platforms, where it is `CCRandomGenerateBytes` called directly
>
> — [github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc1…](https://github.com/SkunkWerkx/HyperUuid/blob/443951da733c7dce8c025b111a0fc15eabe2719a/rust/src/entropy.rs)

</details>
