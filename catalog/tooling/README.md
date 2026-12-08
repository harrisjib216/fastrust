# Build and tooling

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Linkers](linkers/README.md)

**The default:** The platform's default linker (GNU ld or BFD through cc on Linux, ld64 on macOS, link.exe on Windows).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mold (ELF linker)**](linkers/rui314-mold.md) | Parallel ELF linker by lld's original author; links large programs several times faster than lld and far faster than GNU ld. | A | ✅ Holds up |
| [**rust-lld as the default linker on x86_64 Linux (Rust 1.90)**](linkers/rustc-lld-default-linux.md) | Since Rust 1.90, rustc links x86_64 Linux programs with its bundled lld instead of GNU ld, which cuts link time several-fold. | B | ✅ Holds up |
| [**wild (ELF linker)**](linkers/wild-linker-wild.md) | Young Rust-written ELF linker aimed at fast iterative builds; beats lld where it works but trails mold and cannot link some large programs. | A | 🟡 Holds up in part |
| [**LLVM lld for macOS (ld64.lld)**](linkers/llvm-llvm-project-lld-macho.md) | LLVM's Mach-O linker: once 4x faster than Apple's ld64, now slower than Apple's ld-prime default on Apple silicon. | B | ❌ Doesn't hold up |
| [**sold (mold fork for macOS)**](linkers/bluewhalesystems-sold.md) | Archived macOS fork of mold; its author now points users to Apple's Xcode 15+ linker, which is already the default. | D | ❌ Doesn't hold up |
| [**zld (faster fork of Apple ld64)**](linkers/michaeleisel-zld.md) | Archived fork of Apple's old ld64 that claimed links at least 40% faster; Xcode 15's ld-prime replaced the linker it improved on. | D | ❌ Doesn't hold up |

## [Compile times](compile-times/README.md)

**The default:** cargo build with the LLVM backend and default profile settings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Bitcode-only rlibs for LTO builds, no bitcode otherwise (Rust 1.45-1.46)**](compile-times/rustc-lto-bitcode-only-rlibs.md) | Since Rust 1.45-1.46, Cargo skips codegen for libraries used only by LTO and skips bitcode otherwise: LTO builds 4-20% faster, smaller target dirs. | B | ✅ Holds up |
| [**Less debug info in dev builds (debug = false or "line-tables-only")**](compile-times/rustc-dev-debuginfo-off.md) | Turning off or trimming debug info in Cargo's dev profile cuts incremental rebuild times by up to 30-40%. | B | ✅ Holds up |
| [**MIR inlining in optimized builds (Rust 1.65)**](compile-times/rustc-mir-inlining.md) | Since Rust 1.65, rustc inlines small functions in MIR before handing code to LLVM, making optimized builds of real-world crates 3-10% faster to compile. | B | ✅ Holds up |
| [**PGO, LTO and BOLT in the official rustc builds**](compile-times/rustc-pgo-dist-builds.md) | The rustc you install with rustup is already built with PGO and LTO (and BOLT on x86_64 Linux), making it 10-30% faster than a plain build. | B | ✅ Holds up |
| [**Pipelined compilation in Cargo (Rust 1.38)**](compile-times/rustc-pipelined-compilation.md) | Since Rust 1.38, Cargo starts compiling a crate as soon as its dependencies' metadata is ready, not after they finish. | B | ✅ Holds up |
| [**split-debuginfo = "unpacked" on macOS (no dsymutil)**](compile-times/rustc-split-debuginfo-unpacked-macos.md) | On macOS, leaving debug info in the object files instead of running dsymutil made incremental debug builds 1.6-6x faster; Cargo's default since 1.53. | B | ✅ Holds up |
| [**cargo-hakari (workspace-hack crate manager)**](compile-times/guppy-rs-guppy-cargo-hakari.md) | Generates and maintains a workspace-hack crate so dependencies keep one feature set; 1.7x less cumulative build time on a large workspace. | A | 🟡 Holds up in part |
| [**Cargo's sparse registry protocol for crates.io (default since Rust 1.70)**](compile-times/rustc-cargo-sparse-registry.md) | Since Rust 1.70, Cargo fetches only the crates.io index files a project needs over HTTPS instead of cloning the whole git index, cutting cold index updates from minutes to seconds. | B | 🟡 Holds up in part |
| [**Deferred codegen for mostly-unused dependencies (-Zhint-mostly-unused, nightly)**](compile-times/rustc-hint-mostly-unused.md) | Nightly hint that makes rustc skip code generation for a dependency's unused functions; clean release builds 23-51% faster with windows, rustix, x11rb or aws-sdk-ec2. | B | 🟡 Holds up in part |
| [**Incremental compilation (default in dev builds since Rust 1.24)**](compile-times/rustc-incremental-default.md) | rustc reuses cached work from the last build of a crate; a no-change rebuild took 10-22% of a full one in 2016 tests. Default in dev since 1.24, off in CI since 1.99. | B | 🟡 Holds up in part |
| [**Parallel rustc front end (-Z threads)**](compile-times/rustc-parallel-front-end.md) | Nightly option that runs rustc's parsing, type checking and borrow checking on several threads; up to 50% faster builds. | B | 🟡 Holds up in part |
| [**rustc_codegen_cranelift (Cranelift codegen backend)**](compile-times/rust-lang-rustc-codegen-cranelift.md) | Nightly-only codegen backend that compiles debug builds 5-20% faster than LLVM by generating less optimized code. | B | 🟡 Holds up in part |

## [Build settings for faster binaries](runtime-build-settings/README.md)

**The default:** cargo build --release with default profile settings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-pgo (profile-guided optimization)**](runtime-build-settings/kobzol-cargo-pgo.md) | Cargo subcommand that automates profile-guided optimization; PGO made rustc itself 10-20% faster in several measurements. | B | ✅ Holds up |
| [**-C target-cpu=native**](runtime-build-settings/rustc-target-cpu-native.md) | Compiling for the build machine's exact CPU helps vectorizable loops; for general code measured gains were nil or negative. | B | 🟡 Holds up in part |
| [**BOLT post-link optimization (via cargo-pgo)**](runtime-build-settings/kobzol-cargo-pgo-bolt.md) | Profile-driven code layout applied after linking; adds roughly 2-6% on top of PGO in rustc measurements, at a size cost. | B | 🟡 Holds up in part |
| [**codegen-units = 1 in the release profile**](runtime-build-settings/rustc-codegen-units-1.md) | Compiling each crate as one LLVM unit gains about 1.5-2% runtime and shrinks binaries, but roughly doubles release build time. | B | 🟡 Holds up in part |
| [**Fat LTO (lto = "fat") in the release profile**](runtime-build-settings/rustc-lto-fat.md) | Whole-program LTO across all crates: single-digit runtime gains in the best measurement, at several times the release build time. | B | 🟡 Holds up in part |
| [**panic = "abort" in the release profile**](runtime-build-settings/rustc-panic-abort.md) | Aborting instead of unwinding on panic shrinks binaries; any runtime gain is described as slight and is unmeasured. | D | 🟡 Holds up in part |

## [Test runners and build caching](test-runners-and-caching/README.md)

**The default:** cargo test, and no shared build cache.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-nextest (test runner)**](test-runners-and-caching/nextest-rs-nextest.md) | Test runner that runs every test in its own process from one global pool; 1.4x-3.4x faster than cargo test on nine real projects. | A | ✅ Holds up |
| [**Merged doctests in the Rust 2024 edition (Rust 1.85)**](test-runners-and-caching/rustc-rustdoc-merged-doctests.md) | Since Rust 1.85, rustdoc builds a 2024-edition crate's doctests into one executable instead of one per example, cutting doctest time 3x to 39x in its author's runs. | B | ✅ Holds up |
| [**sccache (shared compilation cache)**](test-runners-and-caching/mozilla-sccache.md) | Compiler-output cache that wraps rustc; helps clean CI builds of dependencies but cannot cache binaries, proc macros or incremental crates. | D | 🟡 Holds up in part |

## [Developer tools (coverage, spell checking, Cargo subcommands)](developer-tools/README.md)

**The default:** The established tool for each job: cargo-tarpaulin for coverage, codespell for spell checking, cargo-udeps for unused dependencies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-llvm-cov (code coverage)**](developer-tools/taiki-e-cargo-llvm-cov.md) | Cargo wrapper around rustc's LLVM source-based coverage; one small third-party test found it about 1.4x-1.5x faster than cargo-tarpaulin on a toy crate. | B | 🟡 Holds up in part |
| [**typos (source-code spell checker)**](developer-tools/crate-ci-typos.md) | Source-code spell checker in Rust; its own 2021 shootout ran about 5x-6x faster than codespell on the Linux and ripgrep trees, 2.8x-3.5x on one thread. | C | 🟡 Holds up in part |

## [Command-line tools](cli-tools/README.md)

**The default:** GNU coreutils, findutils, grep, sed and awk.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ripgrep (rg, recursive grep)**](cli-tools/burntsushi-ripgrep.md) | Recursive regex search in Rust; in its own benchsuite about 1.5x to 18x faster than GNU grep 3.8 on single large files and about 10x faster on a source tree when both search the same files. | A | ✅ Holds up |
| [**choose (cut and awk field selection)**](cli-tools/theryangeary-choose.md) | Field selector with Python-style slices; about 1.6x GNU cut and 4.5x gawk on 10 million lines, level with cut on small inputs, and behind uutils' cut on large ones. | C | ✅ Holds up |
| [**fd (find replacement)**](cli-tools/sharkdp-fd.md) | Parallel, gitignore-aware find replacement; one README run found the same 546 files 13x faster than find -iname and 23x faster than find -iregex. | C | ✅ Holds up |
| [**sd (sed-style find and replace)**](cli-tools/chmln-sd.md) | Find and replace with Rust regex syntax; much faster than sed on regex replacements, but in its new line-by-line default no faster than sed on a plain literal. | C | 🟡 Holds up in part |
| [**uutils coreutils (Rust Coreutils)**](cli-tools/uutils-coreutils.md) | Rust reimplementation of GNU coreutils; a handful of utilities (sort, join, base32/base64, cut on large inputs) measure 1.2x to 3.7x faster than GNU, others are level or slower. | C | 🟡 Holds up in part |

## [Language tooling (parsers, compilers, formatters, bundlers)](language-tooling/README.md)

**The default:** swc for JavaScript/TypeScript and the RustPython-derived parser for Python; where a Rust crate replaces a JavaScript tool, that tool (Prettier, cssnano, Rollup, enhanced-resolve).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Biome formatter (Prettier-compatible code formatter)**](language-tooling/biomejs-biome-formatter.md) | Prettier-compatible formatter in Rust; an independent December 2026 run had it 30x-33x faster than Prettier on whole repositories and about 9x on single files. | A | ✅ Holds up |
| [**oxc_minifier (JavaScript minifier)**](language-tooling/oxc-project-oxc-minifier.md) | Oxc's JavaScript minifier; an independent benchmark ran it 3.4x-4.7x faster than swc's minifier on 12 real bundles with output within about 1.7% of swc's size. | B | ✅ Holds up |
| [**ruff_python_parser (hand-written Python parser)**](language-tooling/astral-sh-ruff-parser.md) | Ruff's hand-written recursive descent Python parser; 2.2x-2.4x faster than the LALRPOP parser derived from RustPython's that it replaced, and now used by RustPython too. | C | ✅ Holds up |
| [**oxc_parser (JavaScript and TypeScript parser)**](language-tooling/oxc-project-oxc-parser.md) | Arena-allocated JavaScript/TypeScript parser from the oxc project; about 2.7x-2.8x faster than swc_ecma_parser in its own November 2026 run, but slower than SWC's rewrite, SWC Next. | A | 🟡 Holds up in part |
| [**Lightning CSS (CSS parser, transformer and minifier)**](language-tooling/parcel-bundler-lightningcss.md) | CSS parser, transformer and minifier in Rust (formerly @parcel/css); an independent 2022 run minified 12 stylesheets 44x faster than cssnano and 4.4x faster than esbuild. | B | 🟡 Holds up in part |
| [**oxc_resolver (Node.js module resolution)**](language-tooling/oxc-project-oxc-resolver.md) | Rust port of webpack's enhanced-resolve; its synchronous call ran 7.6x faster than enhanced-resolve in oxc's current CI run, down from the 30x still quoted, and its async API was slower. | C | 🟡 Holds up in part |
| [**oxc_transformer (TypeScript/JSX transform and lowering)**](language-tooling/oxc-project-oxc-transformer.md) | Oxc's TypeScript/JSX transformer and syntax lowering; its May 2025 Rust benchmark ran parse-transform-print 3.4x-4.2x faster than swc on one thread. | C | 🟡 Holds up in part |
| [**Rolldown (JavaScript bundler)**](language-tooling/rolldown-rolldown.md) | Rust bundler with Rollup's API, built on Oxc; its homepage claims about 25x over Rollup, but its own CI no longer measures Rollup and shows it only 1.1x-1.3x faster than esbuild. | C | 🟡 Holds up in part |
