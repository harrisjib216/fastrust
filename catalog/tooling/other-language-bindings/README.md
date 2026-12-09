# Rust cores for Go, JVM and .NET

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** the language's standard or de-facto library (the pure-Go port, pure-Java implementation, or .NET SDK tool).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**HyperCast (allocation-free Rust scalar parsers for Swift, Java and other languages, against Foundation and java.time)**](skunkwerkx-hypercast.md) | Allocation-free Rust parsers for timestamps, UUIDs and numbers behind Swift and Java bindings: 17x faster than Foundation's ISO8601FormatStyle and 11x than Instant.parse on Linux. | A | ✅ Holds up |
| [**Polars.NET (Rust Polars bindings for C# and F#, against Microsoft.Data.Analysis, LINQ and Deedle)**](errorlsc-polars-net.md) | Polars for .NET: 20-100x faster than Microsoft.Data.Analysis and LINQ on large dataframe jobs, though DuckDB.NET wins several of the same tests. | A | ✅ Holds up |
| [**RuAnnoy (Annoy index reader for the JVM over JNI)**](hanabi1224-ruannoy.md) | A Rust port of Annoy's index reader with a JNI binding; about 6x faster per query than spotify's pure-Java annoy-java in the author's sample. | C | ✅ Holds up |
| [**Blake3.NET (Blake3.Native: the Rust blake3 crate wrapped for .NET, against its own C# port)**](xoofx-blake3-net.md) | The Rust BLAKE3 wrapper for .NET is now only 12-22% faster than the same author's pure C# port, which replaced it as the default package in 3.0. | A | 🟡 Holds up in part |
| [**HyperUuid (one Rust UUID core for Swift, Java and other languages, against Foundation.UUID() and UUID.randomUUID())**](skunkwerkx-hyperuuid.md) | One Rust UUID v4/v5/v7 core behind Swift, Java and seven other bindings; 11-16x faster than Foundation.UUID() and 2.8-5.1x than UUID.randomUUID(), measured on Linux only. | A | 🟡 Holds up in part |
| [**IronRure (Rust regex crate for .NET via rure)**](iwillspeak-ironrure.md) | Rust's regex engine for .NET, 3.6-67x faster than compiled .NET 5 Regex in its 2021 benchmark, a gap not re-measured against the rewritten .NET 7+ engine. | A | 🟡 Holds up in part |
| [**Ivy.NativeJsonDiff (RFC 6902 JSON diff/patch for .NET via Rust FFI)**](ivy-interactive-ivy-nativejsondiff.md) | A Rust-backed RFC 6902 JSON diff for .NET that is 2.5-7.4x faster than managed libraries on very large state trees but loses on several payloads and at applying patches. | A | 🟡 Holds up in part |
| [**asmble rust-regex (Rust regex compiled to WebAssembly, then to JVM bytecode)**](cretz-asmble-rust-regex.md) | Rust's regex crate run on the JVM via WebAssembly; it beat java.util.regex on 6 of 16 patterns in 2017, by up to 11.7x, and lost the other 10, by up to 37x. | C | 🟡 Holds up in part |
| [**dotnet-fast (Rust formatter, linter and affected-project tool for .NET)**](rdalziel-dotnet-fast.md) | A closed-source Rust replacement for dotnet format's whitespace and style fixers and dotnet-affected; 6-10x faster on whole solutions, far more on small or already-clean projects. | C | 🟡 Holds up in part |
| [**go-aho-corasick (BurntSushi's aho-corasick for Go via wazero)**](wasilibs-go-aho-corasick.md) | BurntSushi's aho-corasick wrapped for Go through WebAssembly; faster than the pure-Go port with 4+ patterns, slower with 1-3, and a wash in a real WAF. | C | 🟡 Holds up in part |
| [**Argon2Sharp (Argon2 password hashing for .NET with a Rust core)**](paol0b-argon2sharp.md) | An Argon2 library for .NET with a Rust core whose '1.9x faster than pure C#' table mislabels its parameters and publishes no raw results. | D | ❌ Doesn't hold up |
