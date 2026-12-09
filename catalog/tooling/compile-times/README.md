# Compile times

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** cargo build with the LLVM backend and default profile settings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Bitcode-only rlibs for LTO builds, no bitcode otherwise (Rust 1.45-1.46)**](rustc-lto-bitcode-only-rlibs.md) | Since Rust 1.45-1.46, Cargo skips codegen for libraries used only by LTO and skips bitcode otherwise: LTO builds 4-20% faster, smaller target dirs. | B | ✅ Holds up |
| [**Less debug info in dev builds (debug = false or "line-tables-only")**](rustc-dev-debuginfo-off.md) | Turning off or trimming debug info in Cargo's dev profile cuts incremental rebuild times by up to 30-40%. | B | ✅ Holds up |
| [**LLVM major-version updates in rustc (LLVM 15 to 23, Rust 1.65 to 1.99)**](rustc-llvm-upgrades.md) | Each LLVM major update in rustc has trimmed about 1-3% of compile-time instructions on average, so staying on a current stable toolchain is a free compile-time win. | B | ✅ Holds up |
| [**MIR inlining in optimized builds (Rust 1.65)**](rustc-mir-inlining.md) | Since Rust 1.65, rustc inlines small functions in MIR before handing code to LLVM, making optimized builds of real-world crates 3-10% faster to compile. | B | ✅ Holds up |
| [**PGO, LTO and BOLT in the official rustc builds**](rustc-pgo-dist-builds.md) | The rustc you install with rustup is already built with PGO and LTO (and BOLT on x86_64 Linux), making it 10-30% faster than a plain build. | B | ✅ Holds up |
| [**Pipelined compilation in Cargo (Rust 1.38)**](rustc-pipelined-compilation.md) | Since Rust 1.38, Cargo starts compiling a crate as soon as its dependencies' metadata is ready, not after they finish. | B | ✅ Holds up |
| [**split-debuginfo = "unpacked" on macOS (no dsymutil)**](rustc-split-debuginfo-unpacked-macos.md) | On macOS, leaving debug info in the object files instead of running dsymutil made incremental debug builds 1.6-6x faster; Cargo's default since 1.53. | B | ✅ Holds up |
| [**Blaze (incremental Rust compiler and build daemon)**](indexable-inc-blaze.md) | Independent Rust front end and code generator run as a daemon, which rebuilds after small edits 4-26x faster than cargo but builds cold no faster. | A | 🟡 Holds up in part |
| [**cargo-hakari (workspace-hack crate manager)**](guppy-rs-guppy-cargo-hakari.md) | Generates and maintains a workspace-hack crate so dependencies keep one feature set; 1.7x less cumulative build time on a large workspace. | A | 🟡 Holds up in part |
| [**Cargo's sparse registry protocol for crates.io (default since Rust 1.70)**](rustc-cargo-sparse-registry.md) | Since Rust 1.70, Cargo fetches only the crates.io index files a project needs over HTTPS instead of cloning the whole git index, cutting cold index updates from minutes to seconds. | B | 🟡 Holds up in part |
| [**Deferred codegen for mostly-unused dependencies (-Zhint-mostly-unused, nightly)**](rustc-hint-mostly-unused.md) | Nightly hint that makes rustc skip code generation for a dependency's unused functions; clean release builds 23-51% faster with windows, rustix, x11rb or aws-sdk-ec2. | B | 🟡 Holds up in part |
| [**Incremental compilation (default in dev builds since Rust 1.24)**](rustc-incremental-default.md) | rustc reuses cached work from the last build of a crate; a no-change rebuild took 10-22% of a full one in 2016 tests. Default in dev since 1.24, off in CI since 1.99. | B | 🟡 Holds up in part |
| [**Parallel rustc front end (-Z threads)**](rustc-parallel-front-end.md) | Nightly option that runs rustc's parsing, type checking and borrow checking on several threads; up to 50% faster builds. | B | 🟡 Holds up in part |
| [**rustc_codegen_cranelift (Cranelift codegen backend)**](rust-lang-rustc-codegen-cranelift.md) | Nightly-only codegen backend that compiles debug builds 5-20% faster than LLVM by generating less optimized code. | B | 🟡 Holds up in part |
| [**jemalloc as the allocator of the official rustc builds (Linux and macOS)**](rustc-jemalloc.md) | rustc and its LLVM run on jemalloc in the official Linux and macOS builds; tuning that jemalloc moves compile times by about 1%, but the gain over glibc malloc was last measured in 2016. | C | 🟡 Holds up in part |
| [**The next-generation trait solver (-Znext-solver, default on nightly since August 2026)**](rustc-next-trait-solver.md) | Rewrite of rustc's trait solver, default on nightly: most crates compile in about the same time as with the old solver, a few trait-heavy ones much faster, and some still slower. | C | 🟡 Holds up in part |
| [**Bevy dynamic_linking feature**](bevyengine-bevy-dynamic-linking.md) | Cargo feature that links Bevy as a shared library during development so a rebuild doesn't relink the engine; Bevy calls it its biggest compile-time win but has no current numbers. | D | 🟡 Holds up in part |
