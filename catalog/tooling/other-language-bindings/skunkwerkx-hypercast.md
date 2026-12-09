# HyperCast (allocation-free Rust scalar parsers for Swift, Java and other languages, against Foundation and java.time)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust cores for Go, JVM and .NET](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core over a C ABI, with Swift, Java, C#, Python, Ruby, PHP, R, Go and TypeScript bindings` · `MIT AND Unicode-3.0` · 🟢 active

> Allocation-free Rust parsers for timestamps, UUIDs and numbers behind Swift and Java bindings: 17x faster than Foundation's ISO8601FormatStyle and 11x than Instant.parse on Linux.

| | |
|---|---|
| **Beats** | The platform parsers: Foundation's Date.ISO8601FormatStyle, UUID(uuidString:), Decimal(string:) and Double(String) in Swift; java.time Instant.parse in Java |
| **Claimed result** | Linux x64, Intel Core i9-11900H. Swift 6.3.3, package-benchmark p50: Cast.timestamp 37 ns vs Date.ISO8601FormatStyle 627 ns (17x); Cast.uuid 31 ns vs UUID(uuidString:) 479 ns (15x); Cast.decimal 39 ns vs Decimal(string:) 419 ns (11x); Cast.f64 30 ns vs Double(String) 68 ns (2.3x); Cast.i32 20 ns vs Int(String) 7 ns (slower). Java, JMH on JDK 25 (FFM): Cast.timestamp 50.4 ns vs Instant.parse 553.8 ns (11.0x); Cast.time 29.6 vs 371.6 ns (12.6x); Cast.duration 33.8 vs 334.7 ns (9.9x) |
| **Workload** | Parsing single scalar strings (RFC 3339 timestamps, UUIDs, decimals, floats, integers, durations) through each binding, crossing and transcoding included, warmed |
| **Metric** | time per parse (p50 for Swift, JMH mean for Java; lower is better) |
| **Hardware** | Intel Core i9-11900H |
| **OS** | Linux x64 |
| **Toolchain** | Swift 6.3.3 with ordo-one package-benchmark; Temurin JDK 25 with JMH (FFM path); Rust core, edition 2024, rust-version 1.89 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Swift Package (Linux, macOS, iOS, Mac Catalyst, Windows, Android via the Swift SDK), Java (FFM on JDK 25, JNI on 21-24), and other language bindings |
| **Install** | Swift: .package(url: "https://github.com/SkunkWerkx/HyperCast", from: ...); Java: io.github.skunkwerkx:hypercast from Maven Central |
| **Links** | [repository](https://github.com/SkunkWerkx/HyperCast) · [documentation](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/docs/benchmarks.md) · [benchmark](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/README.md) |

## Verdict

Through its Swift binding the Rust core parsed an RFC 3339 timestamp in 37 ns against 627 ns for Date.ISO8601FormatStyle (17x), a UUID string 15x and a decimal 11x faster than Foundation, and through Java's FFM binding a timestamp in 50.4 ns against 553.8 ns for Instant.parse (11.0x). The project reports its losses too (Int(String) is faster, as are Python's and Go's built-in timestamp parsers). All Swift and Java numbers are from Linux x64.

**Why tier A:** First-party, with package-benchmark and JMH harnesses in the repository, the CPU and Swift and JDK versions stated, and losses printed beside wins.

## Use it when

- You parse large volumes of untrusted timestamps, UUIDs or decimals in Swift or JVM services and Foundation or java.time shows up in profiles
- You want identical parse results and error spans across several languages

## Skip it when

- You parse plain integers: Swift's Int(String) is faster
- You are on Android or JDK 21-24, where the JNI path has no published numbers

## How it is fast

The input crosses as a view of the string's own UTF-8 (withUTF8 in Swift, a pinned byte[] through FFM critical downcalls in Java), the scratch is fixed-width integers on the stack, and a hand-written parser returns a value or a reason code without allocating. Foundation's format styles and java.time build formatter and calendar machinery around each parse.

## What it costs

- A native library per platform to ship
- Narrower than the platform formatters: fixed grammars rather than arbitrary patterns

## Problems with the evidence

- Swift numbers are from Linux, where Foundation is the open-source implementation; Apple platforms are not measured
- Java numbers are for the FFM path on JDK 25 only
- The Java String figure predates a lone-surrogate fix in the String doors

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> | Swift | **37 ns** | 627 ns `Date.ISO8601FormatStyle` | **17x faster** — uuid too: 31 vs 479 ns, zero mallocs on every door |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/README.md)

> | Java § | **50.4 ns** (`String`), 41.8 ns (`byte[]`) | 554 ns `Instant.parse` | **11.0x faster** (the FFM path, JDK 25) |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/README.md)

> | Python (PyO3) | 252 ns | 146 ns `fromisoformat` (C-accelerated) | 1.7x slower |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/README.md)

> Every row but Go's and R's was measured on linux-x64 on an Intel Core i9-11900H;
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/README.md)

> § The `String` figure predates the `String` doors' lone-surrogate fix
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/README.md)

> ordo-one's package-benchmark (linux-x64 on an Intel Core i9-11900H, p50, `swift package    benchmark run` in `Benchmarks/`, Swift 6.3.3), Foundation's closest parser measured in    the same run:
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> | `Cast.uuid` | **31 ns** | 0 | 479 ns `UUID(uuidString:)` — 15x |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> | `Cast.timestamp` | **37 ns** | 0 | 627 ns `Date.ISO8601FormatStyle` — 17x |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> | `Cast.decimal` | **39 ns** | 0 | 419 ns `Decimal(string:)` — 11x |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> | `Cast.f64` | **30 ns** | 0 | 68 ns `Double(String)` — 2.3x |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> | `Cast.i32` | 20 ns | 0 | 7 ns `Int(String)` — honest loss, see below |
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> The input crosses as a view of the string's own UTF-8 (`withUTF8`), the    scratch is a tuple of fixed-width integers on the stack, and the call is a direct call to    a linked-in symbol.
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/swift/README.md)

> JMH with `-prof gc`, the profile `./gradlew :benchmarks:jmh` runs (Temurin 25). Every figure is the FFM path on JDK 25; the JNI path on JDK 21–24 has no published figures
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/docs/benchmarks.md)

> `Cast.timestamp` **50.4 ± 6.3 ns vs 553.8 ± 53.3 ns `Instant.parse`** (11.0x), `Cast.time` **29.6 vs 371.6 ns** (12.6x), `Cast.duration` **33.8 vs 334.7 ns** (9.9x)
>
> — [github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59…](https://github.com/SkunkWerkx/HyperCast/blob/552bb794dd939a9c36de534bacba59543ca8fc6e/docs/benchmarks.md)

</details>
