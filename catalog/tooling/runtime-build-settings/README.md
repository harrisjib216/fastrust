# Build settings for faster binaries

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** cargo build --release with default profile settings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-pgo (profile-guided optimization)**](kobzol-cargo-pgo.md) | Cargo subcommand that automates profile-guided optimization; PGO made rustc itself 10-20% faster in several measurements. | B | ✅ Holds up |
| [**-C target-cpu=native**](rustc-target-cpu-native.md) | Compiling for the build machine's exact CPU helps vectorizable loops; for general code measured gains were nil or negative. | B | 🟡 Holds up in part |
| [**16-byte alignment for u128/i128 on x86 (Rust 1.77/1.78)**](rustc-i128-alignment.md) | Rust 1.77/1.78 made u128/i128 16-byte aligned on x86 to match C; in a cache-line-straddling microbenchmark that made u128 reads 10-12% faster. | B | 🟡 Holds up in part |
| [**BOLT post-link optimization (via cargo-pgo)**](kobzol-cargo-pgo-bolt.md) | Profile-driven code layout applied after linking; adds roughly 2-6% on top of PGO in rustc measurements, at a size cost. | B | 🟡 Holds up in part |
| [**codegen-units = 1 in the release profile**](rustc-codegen-units-1.md) | Compiling each crate as one LLVM unit gains about 1.5-2% runtime and shrinks binaries, but roughly doubles release build time. | B | 🟡 Holds up in part |
| [**Fat LTO (lto = "fat") in the release profile**](rustc-lto-fat.md) | Whole-program LTO across all crates: single-digit runtime gains in the best measurement, at several times the release build time. | B | 🟡 Holds up in part |
| [**panic = "abort" in the release profile**](rustc-panic-abort.md) | Aborting instead of unwinding on panic shrinks binaries; the runtime gain is slight, 1% to 3% CPU in one measured web server. | B | 🟡 Holds up in part |
| [**adler2 built with x86-64-v2/v3 target features**](oyvindln-adler2.md) | The Adler-32 crate behind miniz_oxide says building for x86-64-v2 speeds it up ~50-150% and x86-64-v3 a further ~50%, from approximate first-party numbers. | D | 🟡 Holds up in part |
