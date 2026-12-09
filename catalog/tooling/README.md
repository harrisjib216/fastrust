# Build and tooling

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Linkers](linkers/README.md)

**The default:** The platform's default linker (GNU ld or BFD through cc on Linux, ld64 on macOS, link.exe on Windows).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mold (ELF linker)**](linkers/rui314-mold.md) | Parallel ELF linker by lld's original author; links large programs several times faster than lld and far faster than GNU ld. | A | ✅ Holds up |
| [**rust-lld as the default linker on x86_64 Linux (Rust 1.90)**](linkers/rustc-lld-default-linux.md) | Since Rust 1.90, rustc links x86_64 Linux programs with its bundled lld instead of GNU ld, which cuts link time several-fold. | B | ✅ Holds up |
| [**hyprlnk (linker for Windows, macOS and Linux)**](linkers/runepm-hyprlnk.md) | Cross-platform linker that drops in for ld-prime, lld-link and GNU ld: 2.3x faster than Apple's linker, 1.8-1.9x faster than lld-link, behind wild but ahead of mold on Linux. | C | ✅ Holds up |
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
| [**LLVM major-version updates in rustc (LLVM 15 to 23, Rust 1.65 to 1.99)**](compile-times/rustc-llvm-upgrades.md) | Each LLVM major update in rustc has trimmed about 1-3% of compile-time instructions on average, so staying on a current stable toolchain is a free compile-time win. | B | ✅ Holds up |
| [**MIR inlining in optimized builds (Rust 1.65)**](compile-times/rustc-mir-inlining.md) | Since Rust 1.65, rustc inlines small functions in MIR before handing code to LLVM, making optimized builds of real-world crates 3-10% faster to compile. | B | ✅ Holds up |
| [**PGO, LTO and BOLT in the official rustc builds**](compile-times/rustc-pgo-dist-builds.md) | The rustc you install with rustup is already built with PGO and LTO (and BOLT on x86_64 Linux), making it 10-30% faster than a plain build. | B | ✅ Holds up |
| [**Pipelined compilation in Cargo (Rust 1.38)**](compile-times/rustc-pipelined-compilation.md) | Since Rust 1.38, Cargo starts compiling a crate as soon as its dependencies' metadata is ready, not after they finish. | B | ✅ Holds up |
| [**split-debuginfo = "unpacked" on macOS (no dsymutil)**](compile-times/rustc-split-debuginfo-unpacked-macos.md) | On macOS, leaving debug info in the object files instead of running dsymutil made incremental debug builds 1.6-6x faster; Cargo's default since 1.53. | B | ✅ Holds up |
| [**Blaze (incremental Rust compiler and build daemon)**](compile-times/indexable-inc-blaze.md) | Independent Rust front end and code generator run as a daemon, which rebuilds after small edits 4-26x faster than cargo but builds cold no faster. | A | 🟡 Holds up in part |
| [**cargo-hakari (workspace-hack crate manager)**](compile-times/guppy-rs-guppy-cargo-hakari.md) | Generates and maintains a workspace-hack crate so dependencies keep one feature set; 1.7x less cumulative build time on a large workspace. | A | 🟡 Holds up in part |
| [**Cargo's sparse registry protocol for crates.io (default since Rust 1.70)**](compile-times/rustc-cargo-sparse-registry.md) | Since Rust 1.70, Cargo fetches only the crates.io index files a project needs over HTTPS instead of cloning the whole git index, cutting cold index updates from minutes to seconds. | B | 🟡 Holds up in part |
| [**Deferred codegen for mostly-unused dependencies (-Zhint-mostly-unused, nightly)**](compile-times/rustc-hint-mostly-unused.md) | Nightly hint that makes rustc skip code generation for a dependency's unused functions; clean release builds 23-51% faster with windows, rustix, x11rb or aws-sdk-ec2. | B | 🟡 Holds up in part |
| [**Incremental compilation (default in dev builds since Rust 1.24)**](compile-times/rustc-incremental-default.md) | rustc reuses cached work from the last build of a crate; a no-change rebuild took 10-22% of a full one in 2016 tests. Default in dev since 1.24, off in CI since 1.99. | B | 🟡 Holds up in part |
| [**Parallel rustc front end (-Z threads)**](compile-times/rustc-parallel-front-end.md) | Nightly option that runs rustc's parsing, type checking and borrow checking on several threads; up to 50% faster builds. | B | 🟡 Holds up in part |
| [**rustc_codegen_cranelift (Cranelift codegen backend)**](compile-times/rust-lang-rustc-codegen-cranelift.md) | Nightly-only codegen backend that compiles debug builds 5-20% faster than LLVM by generating less optimized code. | B | 🟡 Holds up in part |
| [**cargo-add-dynamic (wrap a dependency as a dylib for faster incremental builds)**](compile-times/rksm-cargo-add-dynamic.md) | A cargo subcommand that wraps a heavy dependency in a dylib crate; its author measured a polars rebuild going from 2.9 s to 0.49 s on an M1, almost all of it link time. | C | 🟡 Holds up in part |
| [**Feldera (splitting generated Rust into ~1,100 crates for parallel compilation)**](compile-times/feldera-feldera-crate-splitting.md) | Feldera split its generated Rust into 1,106 crates so cargo can build them in parallel; release build of one program fell from 1617.77 s to 150.24 s on 64 cores. | C | 🟡 Holds up in part |
| [**jemalloc as the allocator of the official rustc builds (Linux and macOS)**](compile-times/rustc-jemalloc.md) | rustc and its LLVM run on jemalloc in the official Linux and macOS builds; tuning that jemalloc moves compile times by about 1%, but the gain over glibc malloc was last measured in 2016. | C | 🟡 Holds up in part |
| [**The next-generation trait solver (-Znext-solver, default on nightly since August 2026)**](compile-times/rustc-next-trait-solver.md) | Rewrite of rustc's trait solver, default on nightly: most crates compile in about the same time as with the old solver, a few trait-heavy ones much faster, and some still slower. | C | 🟡 Holds up in part |
| [**Bevy dynamic_linking feature**](compile-times/bevyengine-bevy-dynamic-linking.md) | Cargo feature that links Bevy as a shared library during development so a rebuild doesn't relink the engine; Bevy calls it its biggest compile-time win but has no current numbers. | D | 🟡 Holds up in part |
| [**Fleet (cargo build wrapper)**](compile-times/dimensionhq-fleet.md) | A cargo wrapper that claims builds 'up-to 5x faster' by configuring sccache, lld/zld and share-generics for you; no benchmark backs the number and the project has been inactive since 2023. | D | ❌ Doesn't hold up |

## [Build settings for faster binaries](runtime-build-settings/README.md)

**The default:** cargo build --release with default profile settings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-pgo (profile-guided optimization)**](runtime-build-settings/kobzol-cargo-pgo.md) | Cargo subcommand that automates profile-guided optimization; PGO made rustc itself 10-20% faster in several measurements. | B | ✅ Holds up |
| [**-C target-cpu=native**](runtime-build-settings/rustc-target-cpu-native.md) | Compiling for the build machine's exact CPU helps vectorizable loops; for general code measured gains were nil or negative. | B | 🟡 Holds up in part |
| [**16-byte alignment for u128/i128 on x86 (Rust 1.77/1.78)**](runtime-build-settings/rustc-i128-alignment.md) | Rust 1.77/1.78 made u128/i128 16-byte aligned on x86 to match C; in a cache-line-straddling microbenchmark that made u128 reads 10-12% faster. | B | 🟡 Holds up in part |
| [**BOLT post-link optimization (via cargo-pgo)**](runtime-build-settings/kobzol-cargo-pgo-bolt.md) | Profile-driven code layout applied after linking; adds roughly 2-6% on top of PGO in rustc measurements, at a size cost. | B | 🟡 Holds up in part |
| [**codegen-units = 1 in the release profile**](runtime-build-settings/rustc-codegen-units-1.md) | Compiling each crate as one LLVM unit gains about 1.5-2% runtime and shrinks binaries, but roughly doubles release build time. | B | 🟡 Holds up in part |
| [**Fat LTO (lto = "fat") in the release profile**](runtime-build-settings/rustc-lto-fat.md) | Whole-program LTO across all crates: single-digit runtime gains in the best measurement, at several times the release build time. | B | 🟡 Holds up in part |
| [**adler2 built with x86-64-v2/v3 target features**](runtime-build-settings/oyvindln-adler2.md) | The Adler-32 crate behind miniz_oxide says building for x86-64-v2 speeds it up ~50-150% and x86-64-v3 a further ~50%, from approximate first-party numbers. | D | 🟡 Holds up in part |
| [**panic = "abort" in the release profile**](runtime-build-settings/rustc-panic-abort.md) | Aborting instead of unwinding on panic shrinks binaries; any runtime gain is described as slight and is unmeasured. | D | 🟡 Holds up in part |

## [Test runners and build caching](test-runners-and-caching/README.md)

**The default:** cargo test, and no shared build cache.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**cargo-nextest (test runner)**](test-runners-and-caching/nextest-rs-nextest.md) | Test runner that runs every test in its own process from one global pool; 1.4x-3.4x faster than cargo test on nine real projects. | A | ✅ Holds up |
| [**cargo-chef (Docker layer caching for dependencies)**](test-runners-and-caching/lukemathwalker-cargo-chef.md) | Cargo subcommand that builds only your dependencies from a recipe file so Docker caches them in their own layer; measured 5x faster Docker builds when only your code changes. | B | ✅ Holds up |
| [**Merged doctests in the Rust 2024 edition (Rust 1.85)**](test-runners-and-caching/rustc-rustdoc-merged-doctests.md) | Since Rust 1.85, rustdoc builds a 2024-edition crate's doctests into one executable instead of one per example, cutting doctest time 3x to 39x in its author's runs. | B | ✅ Holds up |
| [**Mitts (Rust build system with a shared build cache)**](test-runners-and-caching/alex09x-mitts.md) | Cargo-compatible Rust build system with a machine-wide content-addressed cache; 12 worktrees of the median project build in 3.8 s vs 32 s with cargo, though cold builds are slower. | C | ✅ Holds up |
| [**sccache (shared compilation cache)**](test-runners-and-caching/mozilla-sccache.md) | Compiler-output cache that wraps rustc; helps clean CI builds of dependencies but cannot cache binaries, proc macros or incremental crates. | D | 🟡 Holds up in part |

## [Build systems and monorepo task runners](build-systems/README.md)

**The default:** Bazel, Make, or npm scripts / Lerna.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**nrr (npm script runner)**](build-systems/ryanccn-nrr.md) | Runs package.json scripts without starting Node: 1.6 ms per call vs 154.6 ms for npm run and 6.1 ms for node --run on an EC2 t4g.micro. | A | ✅ Holds up |
| [**Nx (monorepo task runner with a Rust core)**](build-systems/nrwl-nx.md) | JavaScript monorepo task runner whose hashing and file watching are in Rust; replays fully cached builds 5x-7x faster than Turborepo and Lage in two runs of the same benchmark. | B | ✅ Holds up |
| [**Buck2 (Meta's build system, rewritten in Rust)**](build-systems/facebook-buck2.md) | Meta's Rust rewrite of Buck, 2x faster than Buck1 by Meta's internal measure; in the only public comparison with a tuned Bazel, about the same speed. | B | 🟡 Holds up in part |
| [**Turborepo (JavaScript monorepo task runner, ported from Go to Rust)**](build-systems/vercel-turborepo.md) | Vercel's monorepo task runner, ported from Go to Rust; its caching skips work, but the port has no published speed-up and on cache replay it trailed Nx 5x-7x in 2025. | B | 🟡 Holds up in part |

## [Developer tools (coverage, spell checking, Cargo subcommands)](developer-tools/README.md)

**The default:** The established tool for each job: cargo-tarpaulin for coverage, codespell for spell checking, cargo-udeps for unused dependencies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**codespell-rs (spell checker for code, against Python codespell)**](developer-tools/navidghoreyshi-codespell-rs.md) | Rust port of codespell with byte-identical findings; 7x-9x faster on real source trees and 9x-20x faster to start than the Python tool. | A | ✅ Holds up |
| [**Dynoxide (DynamoDB emulator on SQLite)**](developer-tools/nubo-db-dynoxide.md) | A DynamoDB emulator in Rust on SQLite that starts in milliseconds instead of seconds and runs test suites several times faster than the JVM-based DynamoDB Local. | A | ✅ Holds up |
| [**pnpm 12 (pnpm rewritten in Rust, developed as pacquet)**](developer-tools/pnpm-pnpm.md) | pnpm reimplemented in Rust: in pnpm's public benchmark 1.3x-1.7x faster than pnpm 11 on cold installs, 3x-4x with a warm cache and ~30x on no-op reinstalls. | A | ✅ Holds up |
| [**quickertype (quicktype port, against the TypeScript quicktype)**](developer-tools/elob-quickertype.md) | Byte-for-byte port of quicktype to Rust whose CLI was 11x-89x faster than quicktype's (mostly Node.js startup on small inputs) and whose engine alone was 4.0x faster warm. | A | ✅ Holds up |
| [**ripcloc (line-of-code counter)**](developer-tools/alfredjeanlab-ripcloc.md) | Line-of-code counter 2-4x faster than scc and tokei and over 100x faster than cloc on whole repositories, with less memory. | A | ✅ Holds up |
| [**Ripscope (cscope replacement for C)**](developer-tools/pederbe-ripscope.md) | cscope-compatible C code browser: hundreds of times faster than plain cscope on lookups, 6-73x faster than cscope -q on text and assignment searches. | A | ✅ Holds up |
| [**sofka (Kubernetes terminal UI)**](developer-tools/nklmilojevic-sofka.md) | Rust Kubernetes terminal UI modelled on k9s; 5-11x faster on filtering and resource switches with under half the memory, but startup only about 1.4x faster. | A | ✅ Holds up |
| [**tpchgen-rs / tpchgen-cli (TPC-H data generator)**](developer-tools/datafusion-contrib-tpcgen-rs.md) | Byte-compatible Rust port of TPC-H dbgen that runs on all cores; SF=100 took 1:34 vs 17:00 for dbgen and 1:14 vs 17:48 for DuckDB's Parquet export. | A | ✅ Holds up |
| [**zerobrew (Homebrew client)**](developer-tools/zerobrewhq-zerobrew.md) | A Rust client for Homebrew's bottles; installed 100 formulae 7.8x faster than brew from a cold cache and 25x faster warm on an M3 Pro. | A | ✅ Holds up |
| [**fnm (Fast Node Manager)**](developer-tools/schniz-fnm.md) | Rust Node.js version manager; independent runs put its shell start-up and version switching 26x-51x faster than nvm's, though it installed Node.js slower. | B | ✅ Holds up |
| [**aws3 (aws s3 compatible command in Rust)**](developer-tools/itchyny-aws3.md) | Single-binary replacement for aws s3: about 5x faster on many small files and 1.5x to 2x on large transfers and listings. | C | ✅ Holds up |
| [**Firenook (Firebase Local Emulator Suite replacement)**](developer-tools/firenook-dev-firenook.md) | Rust reimplementation of the Firebase emulators on their usual ports: 40x faster Firestore writes, 10x less memory and sub-second restarts with data on one real application, against the Java emulator. | C | ✅ Holds up |
| [**Graf (code knowledge graph for agents, Graphify rewrite)**](developer-tools/ctxrs-graf.md) | Rust rewrite of Graphify that keeps the code graph in indexed SQLite: about 1000x faster searches and 89x faster no-op updates on VS Code, but no faster to build. | C | ✅ Holds up |
| [**inferno (flame graph stack collapsers)**](developer-tools/jonhoo-inferno.md) | A Rust port of the FlameGraph toolkit whose stack collapsers run ~20x faster than Brendan Gregg's Perl stackcollapse scripts, by its own hyperfine comparison. | C | ✅ Holds up |
| [**jscpd-rs (copy-paste detector, against jscpd)**](developer-tools/vv-bogdanov-jscpd-rs.md) | Native port of the jscpd copy-paste detector with its CLI flags, config and report formats; 53-58x faster than upstream on React, Next.js and Prometheus. | C | ✅ Holds up |
| [**lintspec (Solidity NatSpec linter, against natspec-smells)**](developer-tools/beeb-lintspec.md) | NatSpec linter for Solidity that checks Uniswap v4-core in 7 ms where natspec-smells takes 12 s. | C | ✅ Holds up |
| [**live-serve (live-reload static dev server)**](developer-tools/nguyentruong354-live-serve.md) | Single-binary Rust replacement for VS Code's Live Server; folder listings 24x faster, 44 ms first response vs 1.4 s and 11 MB vs 229 MB, static files about equal. | C | ✅ Holds up |
| [**pks / packs (packwerk reimplementation)**](developer-tools/alexevanczuk-packs.md) | Rust reimplementation of the packwerk Rails boundary checker, about 10-13x faster on a whole codebase and 12-29x on a single file. | C | ✅ Holds up |
| [**Provenant (license, copyright and SBOM scanner)**](developer-tools/getprovenant-provenant.md) | A Rust port of the ScanCode Toolkit engine that scanned 255 of 255 recorded targets faster, with a 19.6x median speedup. | C | ✅ Holds up |
| [**ptags (parallel ctags wrapper)**](developer-tools/dalance-ptags.md) | A wrapper that runs universal-ctags in parallel over git-tracked files; 3.15x to 5.90x faster than ctags -R on four large repositories with 16 threads. | C | ✅ Holds up |
| [**rattler (rattler_solve, the resolvo-based conda solver)**](developer-tools/conda-rattler.md) | Rust crates for conda packages whose solver is now conda's default; on par with libsolv in prefix.dev's 2023 micro-benchmarks and 2.5x faster than libmamba on a large update in conda's CI. | C | ✅ Holds up |
| [**SIFS (local code search for coding agents, against ripgrep, Semble and embedding search)**](developer-tools/tristanmanchester-sifs.md) | Rust BM25-plus-embedding code search for agents: 2.7 ms warm queries after a 167 ms index, with far better ranking than ripgrep and slightly behind Semble. | C | ✅ Holds up |
| [**utoo (package manager)**](developer-tools/utooland-utoo.md) | Ant Group's Rust npm-compatible package manager; fastest of utoo, Bun, pnpm 10/12 and aube in its own harness, by a wide margin only on warm installs. | C | ✅ Holds up |
| [**yaml-lint-rs (yaml-lint, yamllint-compatible YAML linter)**](developer-tools/hiromaily-yaml-lint-rs.md) | Single-binary YAML linter that reads yamllint configs and matches its v1.38.0 fixture suite, 22-60x faster than Python yamllint per file. | C | ✅ Holds up |
| [**addr2line (gimli-rs symbolication library and CLI)**](developer-tools/gimli-rs-addr2line.md) | Rust DWARF symbolizer (library and addr2line-compatible CLI); its own chart shows it 2.6x to 16x faster than binutils addr2line and ahead of llvm-addr2line on four big binaries. | D | ✅ Holds up |
| [**aube (Node.js package manager)**](developer-tools/aubepkg-aube.md) | Rust Node.js package manager; its 4x over pnpm uses a global store pnpm leaves off, like-for-like it is 1.5x, and it ties Bun cold. 32x faster than npm warm. | A | 🟡 Holds up in part |
| [**lcov-util (lcov-merge for LCOV tracefiles)**](developer-tools/gifnksm-lcov.md) | Rust lcov-merge and lcov-filter for LCOV tracefiles; merged large tracefiles 7.9x faster than the lcov 1.16 Perl tool, short of the README's 10-20x. | A | 🟡 Holds up in part |
| [**prek (Git hook manager compatible with pre-commit)**](developer-tools/j178-prek.md) | Rust reimplementation of pre-commit that reads the same config; 1.3-1.8x faster on generic hooks, up to 24x when its built-in Rust hooks and concurrency apply. | A | 🟡 Holds up in part |
| [**cargo-llvm-cov (code coverage)**](developer-tools/taiki-e-cargo-llvm-cov.md) | Cargo wrapper around rustc's LLVM source-based coverage; one small third-party test found it about 1.4x-1.5x faster than cargo-tarpaulin on a toy crate. | B | 🟡 Holds up in part |
| [**Pixi (conda package and environment manager)**](developer-tools/prefix-dev-pixi.md) | Rust conda package manager with lockfiles; prefix.dev says 10x faster than conda, independent runs found 1.4x-2.2x against conda with libmamba and 6.7x against mamba once. | B | 🟡 Holds up in part |
| [**Volta (JavaScript tool manager)**](developer-tools/volta-cli-volta.md) | Unmaintained Rust Node.js tool manager; the 500x over nvm is from a test that never runs node, and with node run through its shims it is 10x-21x, level with fnm. | B | 🟡 Holds up in part |
| [**ast-grep (structural code search, lint and rewrite)**](developer-tools/ast-grep-ast-grep.md) | tree-sitter based structural search and rewrite CLI; a sponsor's benchmark puts it at ~40 ms on 500 files vs 1.4-13 s for semgrep, but only ~1.9x ahead of GritQL on search. | C | 🟡 Holds up in part |
| [**bump2version (Rust version bumper)**](developer-tools/wiseaidev-bump2version.md) | Rust rewrite of the bump2version CLI; about 90-200x faster than bump-my-version as a command, not the 10,000x or 1,000,000x of its launch posts. | C | 🟡 Holds up in part |
| [**codeburn-rs (cburn, AI coding token-usage dashboard, against codeburn)**](developer-tools/rossnoah-codeburn-rs.md) | Archived Rust rewrite of the codeburn token-usage dashboard: about 100x faster cold and 335x with caches; the 600x headline compares a cached report against nothing. | C | 🟡 Holds up in part |
| [**datadog-static-analyzer (Datadog's Rust rewrite of the Codiga static analyzer)**](developer-tools/datadog-datadog-static-analyzer.md) | Datadog's static analyzer rewritten from Java to Rust; Datadog reports 3x faster analysis and 10x less memory, alongside a parser and JS-runtime swap. | C | 🟡 Holds up in part |
| [**dotenv-linter (.env file linter)**](developer-tools/dotenv-linter-dotenv-linter.md) | Linter and fixer for .env files; 60x faster than the Python dotenv-linter per run, which on a short file is mostly interpreter start-up. | C | 🟡 Holds up in part |
| [**frum (Ruby version manager)**](developer-tools/tako8ki-frum.md) | A Rust Ruby version manager whose shell init is about 6x faster than rbenv's, while installing Ruby takes about as long (232.9 s vs 239.6 s). | C | 🟡 Holds up in part |
| [**mise (polyglot tool version manager, formerly rtx)**](developer-tools/jdx-mise.md) | Rust replacement for asdf whose docs long said asdf shims cost ~120 ms per call against mise's ~5 ms per prompt; unmeasured by others, pre-Go-asdf, and now withdrawn. | C | 🟡 Holds up in part |
| [**nr (package.json and multi-manifest task runner)**](developer-tools/dawsbot-nr.md) | Native task runner that execs package.json (and Makefile, justfile, Python launcher) scripts directly, cutting about 100 ms of npm start-up per run; its 66x headline is measured against pnpm. | C | 🟡 Holds up in part |
| [**Orogene (node_modules package manager)**](developer-tools/orogene-orogene.md) | Rust npm replacement whose own 2023 tables had warm installs 70x faster than npm, but Bun beat it cold; no release since 2023 and the source is now closed. | C | 🟡 Holds up in part |
| [**rs-semver (node-semver drop-in backed by Rust through NAPI-RS)**](developer-tools/dilukangelosl-rs-semver.md) | node-semver API on a Rust engine through NAPI-RS: 2-12x faster for satisfies, sort and maxSatisfying, but 2x slower than the JavaScript package at parsing. | C | 🟡 Holds up in part |
| [**rust-nrm (npm registry switcher, against nrm)**](developer-tools/bqxbqx-rnrm.md) | Native nrm replacement whose 98-99.9% faster table times nrm as a Node process but rust-nrm as an in-process call on a mock store. | C | 🟡 Holds up in part |
| [**rv (Ruby version and gem manager)**](developer-tools/spinel-coop-rv.md) | Rust Ruby manager that installs a prebuilt Ruby in 2.5 s against 90-160 s for ruby-build compiling from source; the gap is precompilation, not Rust, and nothing compares it with Bundler. | C | 🟡 Holds up in part |
| [**tokenusage (tu)**](developer-tools/crates-io-crates-tokenusage.md) | Rust CLI that totals Claude Code and Codex token usage from local logs; about 23x faster than ccusage cold, with a 214x headline that depends on its own cache. | C | 🟡 Holds up in part |
| [**typos (source-code spell checker)**](developer-tools/crate-ci-typos.md) | Source-code spell checker in Rust; its own 2021 shootout ran about 5x-6x faster than codespell on the Linux and ripgrep trees, 2.8x-3.5x on one thread. | C | 🟡 Holds up in part |
| [**uv (Python package installer and project manager)**](developer-tools/astral-sh-uv.md) | Rust replacement for pip, pip-tools and virtualenv; 80-115x faster with a warm cache but 8-10x without one in Astral's own launch benchmark. | C | 🟡 Holds up in part |
| [**watchwoman (file watcher daemon, against Watchman)**](developer-tools/radiosilence-watchwoman.md) | Wire-compatible Watchman replacement with bounded memory; its 27x query speedup comes from not doing Watchman's cookie sync, and scans are 2.5-4.2x faster. | C | 🟡 Holds up in part |
| [**Xvc (data versioning and pipelines on top of Git)**](developer-tools/iesahin-xvc.md) | Rust DVC alternative: 1.7-8.8x faster than DVC 3.30.3 on file tracking and init, 51x on a 100-step pipeline run in parallel; the 1000-step comparison is invalid. | C | 🟡 Holds up in part |
| [**yek (repository-to-LLM-context serializer)**](developer-tools/bodo-run-yek.md) | Serializes a repository into LLM-ready text in parallel; one run on Next.js took 5.19 s vs 22.24 min for Repomix, under different default work. | C | 🟡 Holds up in part |
| [**compdb-rs (compilation database tool, against Python compdb)**](developer-tools/patwie-compdb-rs.md) | Parallel Rust rewrite of Python compdb for header-aware compile_commands.json; its 135x claim is a single informal measurement. | D | 🟡 Holds up in part |
| [**dbt Fusion engine (project parsing)**](developer-tools/dbt-labs-dbt-fusion.md) | Rust rewrite of dbt's execution engine; an early build parsed a 100,000-model synthetic project in under 10 seconds where dbt Core took almost 20 minutes. | D | 🟡 Holds up in part |
| [**loc (lines-of-code counter)**](developer-tools/cgag-loc.md) | Early Rust cloc replacement that was ~100x faster than cloc in 2016; its author now points users to tokei and scc. | D | 🟡 Holds up in part |
| [**perf script --new_script (C and Rust event-processing plugins, RFC)**](developer-tools/lore-kernel-org-all-20240919215107-2263552-2-stefan-ene-intel-com.md) | An unmerged perf RFC adding compiled C and Rust event-processing plugins, claimed 2x to 5x faster than perf's Python and Perl scripts with no data shown. | D | 🟡 Holds up in part |
| [**fasthooks (Git hooks manager, against Husky)**](developer-tools/alfredo-baratta-fasthooks.md) | Rust Git hooks manager with parallel tasks; its 27x-faster-than-Husky claim times `npx husky --version`, not Husky's hook runner. | D | ❌ Doesn't hold up |

## [Plain-text accounting](plain-text-accounting/README.md)

**The default:** Beancount 3 (Python), hledger or Ledger.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rustledger (Beancount-compatible plain-text accounting, against Beancount 3)**](plain-text-accounting/rustledger-rustledger.md) | Beancount-compatible ledger engine in Rust: about 45-130x faster than Beancount 3 and 16-33x faster than hledger on hledger's own benchmark journals, with identical balances. | A | ✅ Holds up |

## [Command-line tools](cli-tools/README.md)

**The default:** GNU coreutils, findutils, grep, sed and awk.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**codestats (lines-of-code counter)**](cli-tools/trypsynth-codestats.md) | A lines-of-code counter that counted linux in 169 ms against tokei's 995 ms and scc's 574 ms on equal work, using less memory than either. | A | ✅ Holds up |
| [**crabz (parallel gzip compressor)**](cli-tools/sstadick-crabz.md) | pigz-style parallel gzip, zlib, deflate, BGZF and Snappy compressor built on gzp; 1.6x to 2.6x faster than pigz 2.4 in its README, almost all of it from using zlib-ng instead of zlib. | A | ✅ Holds up |
| [**fmgrep (indexed grep over an FM-index)**](cli-tools/pepeiborra-fmgrep.md) | Indexed grep with rg-compatible output: 12 ms median queries on Chromium against 498 ms for ripgrep, after a 38 s index build. | A | ✅ Holds up |
| [**frawk (JIT-compiled AWK with CSV/TSV support)**](cli-tools/ezrosent-frawk.md) | AWK dialect JIT-compiled with LLVM or Cranelift, with real CSV/TSV parsing; in its author's benchmarks up to 5.9x faster than gawk and mawk on one core, but tied gawk on group-by. | A | ✅ Holds up |
| [**Kill Tree (recursive process-tree killer, crate kill_tree)**](cli-tools/oneofthezombies-kill-tree.md) | Cross-platform library/CLI that kills a process and all descendants: 3.8-5x faster than taskkill /T on Windows. | A | ✅ Holds up |
| [**minifind (find reimplementation, against GNU find)**](cli-tools/dkorunic-minifind.md) | Minimal parallel find: lists a warm Linux kernel tree 3.5x faster than GNU find on 8 threads, mostly from parallelism. | A | ✅ Holds up |
| [**paketkoll (installed-package file integrity checker)**](cli-tools/vorpalblade-paketkoll.md) | Parallel replacement for paccheck and debsums that checks installed files against the package database; 3.3x to 17x faster wall time on 4 to 24 threads. | A | ✅ Holds up |
| [**pfetch-rs (pfetch rewrite in Rust)**](cli-tools/gobidev-pfetch-rs.md) | A Rust rewrite of the pfetch system-info script; 2.4 ms per run against 39.0 ms under bash and 30.1 ms under dash in the README's hyperfine table. | A | ✅ Holds up |
| [**pfind (parallel file finder for macOS APFS, against fd)**](cli-tools/elicpeter-pfind.md) | Four-thread work-stealing file walker tuned for APFS's per-volume directory lock: about 4.7x faster than fd and 2x faster than bfs on a 1M-file tree. | A | ✅ Holds up |
| [**ripgrep (rg, recursive grep)**](cli-tools/burntsushi-ripgrep.md) | Recursive regex search in Rust; in its own benchsuite about 1.5x to 18x faster than GNU grep 3.8 on single large files and about 10x faster on a source tree when both search the same files. | A | ✅ Holds up |
| [**syq (file transfer tool)**](cli-tools/greaber-syq.md) | A Rust file-transfer tool for local disks, SSH hosts and S3; its published runs beat rsync 8.74x across the Atlantic and cp 4x to 5.9x on local and NFS copies. | A | ✅ Holds up |
| [**xort (parallel sort, against GNU sort)**](cli-tools/otl-xort.md) | Parallel, GNU-flag-compatible sort with byte-identical C-locale output: 1.7-2.4x faster than GNU sort on 4 cores, plus CSV, JSONL and top-N modes. | A | ✅ Holds up |
| [**Czkawka (duplicate and junk file finder, duplicate search)**](cli-tools/qarmin-czkawka.md) | Multi-tool cleaner (duplicates, empty files, similar images and more) with CLI and GUIs; one independent 2021 run found duplicates about 2.7x faster than fdupes, though 3.7x slower than fclones. | B | ✅ Holds up |
| [**huniq (hash-based uniq)**](cli-tools/koraa-huniq.md) | Removes or counts duplicate lines with a hash set instead of sorting; about 20x to 32x faster than sort -u in two separate measurements, because it skips the sort. | B | ✅ Holds up |
| [**3cpio (initramfs cpio tool, crate threecpio)**](cli-tools/bdrung-3cpio.md) | initramfs cpio lister/extractor/creator: 87-274x faster than lsinitramfs, 15.7x faster than GNU cpio, close to bsdcpio at listing. | C | ✅ Holds up |
| [**choose (cut and awk field selection)**](cli-tools/theryangeary-choose.md) | Field selector with Python-style slices; about 1.6x GNU cut and 4.5x gawk on 10 million lines, level with cut on small inputs, and behind uutils' cut on large ones. | C | ✅ Holds up |
| [**count-lines (lc, line counter, against wc -l)**](cli-tools/stringertheory-count-lines.md) | wc -l replacement that counts a 51 GB file 2.9x faster than GNU wc exactly, or estimates the count in a third of a second. | C | ✅ Holds up |
| [**cpx (parallel cp)**](cli-tools/11happy-cpx.md) | cp replacement with parallel workers, progress bars and resume; 2-4x faster than cp -r on trees of many small files. | C | ✅ Holds up |
| [**drupes (duplicate file finder)**](cli-tools/cbiffle-drupes.md) | Parallel BLAKE3 duplicate-file finder: 3-8x faster than fdupes and rmlint with a cold cache and up to 22x warm, partly by skipping byte-for-byte checks. | C | ✅ Holds up |
| [**fclones (duplicate file finder)**](cli-tools/pkolaczk-fclones.md) | Parallel duplicate file finder that rules out files by size and by hashes of their first and last blocks before hashing them whole; 9x to 10x faster than fdupes and jdupes on an SSD in its README. | C | ✅ Holds up |
| [**fd (find replacement)**](cli-tools/sharkdp-fd.md) | Parallel, gitignore-aware find replacement; one README run found the same 546 files 13x faster than find -iname and 23x faster than find -iregex. | C | ✅ Holds up |
| [**fdf (file finder, against fd)**](cli-tools/alexcu2718-fdf.md) | POSIX file finder that lists directory trees about 2x faster than fd from a warm cache; on cold disks it ties. | C | ✅ Holds up |
| [**fuc (cpz and rmz, parallel cp and rm)**](cli-tools/supercilex-fuc.md) | Parallel replacements for cp and rm that copy and delete large file trees 2x to 4.8x faster than coreutils on Linux. | C | ✅ Holds up |
| [**hck (cut(1) clone with regex delimiters)**](cli-tools/sstadick-hck.md) | cut replacement with regex delimiters and column reordering; 4.6x to 6.3x faster than GNU cut 8.30 on a 7-million-line CSV, level with tsv-select. | C | ✅ Holds up |
| [**pacfiles (pacman -F file search via plocate indexes)**](cli-tools/lilydjwg-pacfiles.md) | pacman -F replacement that answers file-ownership queries 12-32x faster using prebuilt plocate indexes. | C | ✅ Holds up |
| [**pff (Pretty Fast Find)**](cli-tools/pericles-tpt-pretty-fast-find.md) | Multithreaded breadth-first file finder: 7-10x faster than GNU find and 1.3-1.5x faster than fd on a warm llvm-project tree. | C | ✅ Holds up |
| [**runiq (duplicate line filter)**](cli-tools/whitfin-runiq.md) | Filters duplicate lines with a choice of hash-set, pre-hashed, Bloom-filter or sorted-input strategies; about 31x faster than sort -u and 2.4x faster than uniq in its README's run. | C | ✅ Holds up |
| [**s4, super_speedy_syslog_searcher (merging logs by datetime)**](cli-tools/jtmoon79-super-speedy-syslog-searcher.md) | CLI that merges log files from many formats in datetime order; 6x faster than grep \| sort on the project's text-log test, though the musl build is only 1.4x faster. | C | ✅ Holds up |
| [**switcheroo-control-rs (hybrid-graphics daemon and switcherooctl CLI)**](cli-tools/lumarans30-switcheroo-control-rs.md) | Rust port of switcheroo-control: the switcherooctl CLI lists GPUs about 25x faster than the Python original; the daemon matches the C one. | C | ✅ Holds up |
| [**thash (hashing CLI, against coreutils sha256sum and friends)**](cli-tools/thequantumphysicist-thash.md) | One CLI for many hash algorithms; 4.4x faster than coreutils sha256sum on 1 GB, likely via SHA extensions, but slower than md5sum. | C | ✅ Holds up |
| [**ttfx (TerminalTextEffects ported to Rust)**](cli-tools/omacom-io-ttfx.md) | Single-binary Rust port of TerminalTextEffects whose README measures it rendering animations 174x-1,387x faster than the Python original with pacing off, and starting in 0.8 ms instead of 66 ms. | C | ✅ Holds up |
| [**hist (hist-rs, counting unique lines)**](cli-tools/noamteyssier-hist-rs.md) | A CLI that replaces sort \| uniq -c \| sort -n with one hash-counting pass; about 24x faster than the pipeline in the default locale and about 5x faster than it with LC_ALL=C on a 1M-line file. | A | 🟡 Holds up in part |
| [**rustic (restic-compatible backup tool in Rust)**](cli-tools/rustic-rs-rustic.md) | Rust reimplementation of restic with extra features (lock-free operation, cold-storage support); a third-party run found faster restores but backups over 2x slower than restic. | B | 🟡 Holds up in part |
| [**xsv (CSV command-line toolkit)**](cli-tools/burntsushi-xsv.md) | BurntSushi's CSV slicing, statistics and join toolkit, now unmaintained; about 2x faster than awk on column statistics in an independent run, roughly even on plain selects. | B | 🟡 Holds up in part |
| [**acme-disk-use (cached disk-usage scanner, against du)**](cli-tools/blackwhitehere-acme-disk-use.md) | du replacement that caches per-directory totals: repeat scans of unchanged trees return in milliseconds, first scans run at du speed. | C | 🟡 Holds up in part |
| [**cj (jc rewritten in Rust)**](cli-tools/zhongweili-cj.md) | Rust port of jc's 230+ command-output parsers; 3-8.5x faster than jc on large inputs and up to 22x on start-up. | C | 🟡 Holds up in part |
| [**diskus (parallel du -sh)**](cli-tools/sharkdp-diskus.md) | Parallel directory-size tool; 10x faster than du -sh on a cold cache and 2.2x on a warm one in its README's 2019 hyperfine runs. | C | 🟡 Holds up in part |
| [**erwc / ethan-rs-wc (word count, against wc)**](cli-tools/ethanchain-ethan-rs-wc.md) | wc clone that ties wc on a 1.2 GB file and is slower on small ones; it only wins clearly by counting several files in parallel. | C | 🟡 Holds up in part |
| [**fasthex (parallel SIMD hex dumper, against xxd and hexdump)**](cli-tools/callmealphabet-fasthex.md) | Multi-threaded AVX2 hex dumper that dumped 16 MiB 24x faster than xxd and 260x faster than hexdump -C to /dev/null; its 196x headline on 5 GiB is hard to square with its own small-file rate. | C | 🟡 Holds up in part |
| [**fastwc**](cli-tools/callmealphabet-fastwc.md) | GNU-compatible wc in Rust that counts a 5 GiB random-byte file 72x faster than GNU wc in a UTF-8 locale. | C | 🟡 Holds up in part |
| [**gcs-rsync (Google Cloud Storage sync)**](cli-tools/cboudereau-gcs-rsync.md) | An async Rust rsync for Google Cloud Storage that beat gsutil rsync 4.5x on one tiny 2021 sync; its no-change result is overstated and gsutil itself is now legacy. | C | 🟡 Holds up in part |
| [**geoipsed / justips (IP address extraction and geolocation decoration)**](cli-tools/erichutchins-geoipsed.md) | IP extractor/geolocation decorator for logs: justips 7.2x faster than single-file ripgrep, but its factors conflict and lack a machine. | C | 🟡 Holds up in part |
| [**grip-grab (gg, recursive regex search, against ripgrep)**](cli-tools/alexpasmantier-grip-grab.md) | ripgrep-like search that beats rg 1.2-2.2x on small repos on an 8-core Mac, mostly by using 4 threads instead of all cores. | C | 🟡 Holds up in part |
| [**nx-fetch / nxfetch (system info fetcher, against neofetch and fastfetch)**](cli-tools/git-sr-ht-sntx-nx-fetch.md) | Minimal Rust fetcher: 3.8 ms vs fastfetch 47 ms and neofetch 545 ms, but it prints far less and ties other minimal fetchers. | C | 🟡 Holds up in part |
| [**petname (random human-readable name generator, CLI and library)**](cli-tools/allenap-rust-petname.md) | Rust rewrite of the petname shell script; about 10x faster per name and far faster in batch mode, though the Go version is said to match it. | C | 🟡 Holds up in part |
| [**qft (LAN file transfer, against netcat and scp)**](cli-tools/crambl-quick-file-transfer.md) | netcat-style file sender with optional compression: 1.17x nc raw on a Pi Zero W, more only when the file compresses well. | C | 🟡 Holds up in part |
| [**qsv (CSV data-wrangling toolkit, xsv fork)**](cli-tools/dathere-qsv.md) | Large xsv fork for querying, validating and transforming CSV; its only published comparison, with xsv in 2021, was mixed: 1.1x to 1.5x faster on most commands, slower on stats. | C | 🟡 Holds up in part |
| [**rmbrr (parallel directory deletion)**](cli-tools/mtopolski-rmbrr.md) | Parallel bottom-up directory deleter: 1.8x rimraf on Windows and 3.7x rm -rf under WSL, but only 1.09x rimraf on macOS; single runs. | C | 🟡 Holds up in part |
| [**scooter (find and replace, with its predecessor frep)**](cli-tools/thomasschafer-scooter.md) | Interactive find-and-replace TUI with a headless mode; matches fastmod's speed headless and is about 8% faster than ripgrep + sd, not faster than fastmod. | C | 🟡 Holds up in part |
| [**sd (sed-style find and replace)**](cli-tools/chmln-sd.md) | Find and replace with Rust regex syntax; much faster than sed on regex replacements, but in its new line-by-line default no faster than sed on a plain literal. | C | 🟡 Holds up in part |
| [**sy (one-way file sync, against rsync)**](cli-tools/nijaru-sy.md) | Experimental rsync-style one-way sync tool: 1.1-11x faster than rsync on local warm-cache copies in its own table, but slower on fresh copies of directory-heavy trees and over pipes. | C | 🟡 Holds up in part |
| [**tealdeer (tldr client)**](cli-tools/tealdeer-rs-tealdeer.md) | A tldr client in Rust; its 2021 benchmark printed a page in 13.2 ms against 407.1 ms for the official Node.js client, but it wasn't the fastest client and the table has since been withdrawn as stale. | C | 🟡 Holds up in part |
| [**Timberjack (log analysis CLI, against jq and grep)**](cli-tools/donaldc24-timber.md) | Log-analysis CLI whose '70-90x faster than jq' compares jq printing every match against timber printing at most 10,000; slower than grep on large files. | C | 🟡 Holds up in part |
| [**tin-summer (sn, a du replacement)**](cli-tools/vmchale-tin-summer.md) | A du replacement whose parallel mode beat du -hacd2 by up to about 1.7x on large directories in its own table, while its default mode was slower on all four. | C | 🟡 Holds up in part |
| [**trashy (command-line trash manager)**](cli-tools/oberblastmeister-trashy.md) | rm-style CLI that moves files to the system trash on Linux and Windows; 13x faster than trash-cli when called once per file, 2.2x faster at listing. | C | 🟡 Holds up in part |
| [**turboblake (b3sum drop-in with a Bend2 parallel BLAKE3 engine)**](cli-tools/gunta-turboblake.md) | BLAKE3 b3sum replacement that is 3.5-10.7x faster on batches of files because b3sum hashes them serially, but level with rayon-parallel hashing. | C | 🟡 Holds up in part |
| [**uutils coreutils (Rust Coreutils)**](cli-tools/uutils-coreutils.md) | Rust reimplementation of GNU coreutils; a handful of utilities (sort, join, base32/base64, cut on large inputs) measure 1.2x to 3.7x faster than GNU, others are level or slower. | C | 🟡 Holds up in part |
| [**xcp (extended cp)**](cli-tools/tarka-xcp.md) | A partial cp clone in Rust with a progress bar; its 2018 numbers beat GNU cp on one large file and lose on a directory tree, and its 10x NFS win is now matched by cp's own copy_file_range. | C | 🟡 Holds up in part |
| [**xerg (parallel grep, against system grep)**](cli-tools/yinkam-xtreme-grep.md) | Multi-threaded grep with structured output: 18-34x faster than single-threaded macOS grep on a big directory, mostly by using 5-7 cores; ripgrep not compared. | C | 🟡 Holds up in part |
| [**xgrep (xgrep-cli, indexed search of gzipped logs, against zgrep)**](cli-tools/highpassstudio-xgrep.md) | Bloom-filter index plus a decompressed cache for gzipped logs: hundreds of times faster than zgrep on repeat queries, but only 1.4-2x faster than ripgrep -z on rare needles. | C | 🟡 Holds up in part |
| [**zet (set operations on lines of files)**](cli-tools/yarrow-zet.md) | Set operations and de-duplication over lines of unsorted files; about 5x faster than macOS uniq and 11x faster than comm on sorted input, but holds the input in memory. | C | 🟡 Holds up in part |
| [**byteseek (literal and fuzzy text search with a ripgrep-compatible CLI)**](cli-tools/minimaxir-byteseek.md) | AI-built literal and fuzzy grep: 1.1x to 7.5x faster than ripgrep on one corpus, literal patterns only. | D | 🟡 Holds up in part |
| [**fastripgrep (frg, sparse n-gram indexed regex search, against ripgrep)**](cli-tools/qhkm-fastripgrep.md) | Cursor-style sparse n-gram index for regex search: 1.5-5x faster than ripgrep per query once a ~23 s index exists, which takes hundreds of queries to pay back. | D | 🟡 Holds up in part |
| [**ffsync (chunk-level sync of big files over fast links)**](cli-tools/bennischober-ffsync.md) | Content-defined-chunking file sync with a parallel BLAKE3 scan, claiming ~3.8x rsync's cold start from one approximate run. | D | 🟡 Holds up in part |
| [**ripuniq (order-preserving line de-duplicator)**](cli-tools/codeberg-org-binarycat-ripuniq.md) | Single-pass uniq that needs no sorted input and keeps first-seen order; claims 5x to 15x over sort -u, but publishes no measurements. | D | 🟡 Holds up in part |
| [**rnc / newline-converter (line-ending converter)**](cli-tools/spitfire05-rnc.md) | dos2unix-like line-ending converter in Rust that its author reports as level with dos2unix on Linux and twice as fast on Windows, without published timings. | D | 🟡 Holds up in part |
| [**tac (SIMD rewrite of GNU tac)**](cli-tools/neosmart-tac.md) | A Rust rewrite of GNU tac with SIMD newline search over memory-mapped files, claimed 2.55x to 3x faster than GNU tac with no published timings. | D | 🟡 Holds up in part |
| [**thefuck-rs**](cli-tools/dianyo-thefuck-rs.md) | Rust port of thefuck with 19 rules; starts 56x faster but corrects only about 2x faster. | D | 🟡 Holds up in part |
| [**awk (POSIX awk with GNU extensions in Rust)**](cli-tools/hakuxyz-awk.md) | A Rust awk billed as fast that its own benchmarks show 3x to 8x slower than gawk on record processing. | C | ❌ Doesn't hold up |
| [**frm / fast_delete (parallel file deletion, against rm -rf)**](cli-tools/himasnhu-at-frm.md) | 'Faster' rm -rf alternative whose only published evidence is 0.276 s vs 0.285 s from single runs on 1,687 files. | C | ❌ Doesn't hold up |
| [**rust-sort / gnu-sort crate (sort(1) rewrite, against 'GNU sort')**](cli-tools/acefsm-rust-sort.md) | Parallel sort(1) rewrite whose '33x faster than GNU sort' was measured against macOS's BSD system sort; against uutils it is 0.6-3x. | C | ❌ Doesn't hold up |

## [Static site generators and docs builders](static-sites/README.md)

**The default:** Hugo, Jekyll or Docusaurus.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**seite (static site generator)**](static-sites/seite-sh-seite.md) | Rust static site generator that built 100-10,000 pages 1.8x-2.1x faster than Hugo and tied or edged Zola in its own November 2026 macOS run. | A | ✅ Holds up |
| [**Brrrty (Eleventy-compatible static site generator, against 11ty)**](static-sites/brrrty-brrrty.md) | Rust reimplementation of Eleventy that builds existing 11ty sites byte-for-byte identically about 2.6x-3.5x faster, including on CI runners. | C | ✅ Holds up |
| [**Docusaurus Faster (Rspack, SWC and Lightning CSS build for Docusaurus)**](static-sites/facebook-docusaurus-faster.md) | Opt-in Docusaurus build on Rspack, SWC and Lightning CSS; 3x-4x faster cold builds on the Docusaurus team's own sites, about 2x in one independent CI report. | C | ✅ Holds up |
| [**merman (Mermaid diagram renderer)**](static-sites/latias94-merman.md) | Headless Rust implementation of Mermaid parsing, layout and rendering; 33-46x faster than mermaid-cli per SVG export, 1.35-6.58x faster than mermaid.js in-process. | C | ✅ Holds up |
| [**mermaid-rs-renderer (mmdr, Mermaid to SVG without a browser)**](static-sites/1jehuang-mermaid-rs-renderer.md) | Mermaid-to-SVG renderer in Rust; 48x to 973x faster than mermaid-cli per diagram, almost all of it by not launching Chromium. | A | 🟡 Holds up in part |
| [**Zola (static site generator)**](static-sites/getzola-zola.md) | Single-binary Rust static site generator; 1.6x-1.9x faster than Hugo 0.169 from 100 to 10,000 pages in a 2026 third-party run, not the 4x often quoted. | A | 🟡 Holds up in part |
| [**Rspress (Rspack-based docs site generator)**](static-sites/web-infra-dev-rspress.md) | React/MDX docs site generator built on Rspack; ties Docusaurus 3.10 on production builds in an independent 500-page test, with a dev server about 2.5x quicker to first page. | B | 🟡 Holds up in part |
| [**Blades (static site generator)**](static-sites/grego-blades.md) | Minimal Rust static site generator with Mustache templates; about 20x faster than Hugo and Zola in its author's 2022 harness, but only on a site of a few pages. | C | 🟡 Holds up in part |
| [**Stuart**](static-sites/w-henderson-stuart.md) | Small Rust static site generator; author's 2022 benchmark shows 0.95ms vs Hugo's 47ms on 2 pages, narrowing to 162ms vs 814ms at 1024 pages. | C | 🟡 Holds up in part |
| [**Zensical (successor to Material for MkDocs)**](static-sites/zensical-zensical.md) | Rust-and-Python successor to Material for MkDocs claiming 4-5x faster rebuilds; its makers say first builds can be slower than MkDocs, and publish no timings. | D | 🟡 Holds up in part |
| [**Rustyll (Jekyll-compatible static site generator)**](static-sites/betterwebinit-rustyll.md) | Jekyll-compatible static site generator in Rust whose '10-100x faster than Jekyll' table has no method, hardware or benchmark code behind it. | D | ❌ Doesn't hold up |

## [Version control](version-control/README.md)

**The default:** git (C) and libgit2 (through git2).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@napi-rs/simple-git (libgit2 for Node.js, against spawning git)**](version-control/brooooooklyn-simple-git.md) | Node.js binding of git2-rs/libgit2 that answered 1,000 last-modified-date queries in 65 ms where spawning git took 1.9 s. | C | ✅ Holds up |
| [**git-graft (copy-on-write checkouts, against git worktree)**](version-control/mprync-git-graft.md) | Gives each coding agent its own repository via copy-on-write clones: 17% faster than git worktree to a usable checkout on Homebrew, 3.1x with node_modules, 99% less disk. | C | ✅ Holds up |
| [**gitoxide (gix, pure-Rust Git: pack resolution, checkout, status)**](version-control/gitoxidelabs-gitoxide.md) | Pure-Rust Git implementation whose parallel pack resolution and checkout beat Git by 1.6x to 3.3x on many cores in its own 2026 runs, at near parity on one thread. | C | ✅ Holds up |
| [**Mercurial's Rust extensions (hg-core, Rust status, rhg)**](version-control/foss-heptapod-net-mercurial-mercurial-devel.md) | The Rust core of Mercurial made hg status about 3x faster on large working copies in its developers' 2020 measurements, and update from an empty working copy up to 4x faster in 2024. | C | ✅ Holds up |
| [**git-bolt-b3 (BLAKE3 + zstd Git storage prototype)**](version-control/jasonhadler25-git-bolt-b3.md) | Experimental Git storage engine on BLAKE3 and zstd; 24x faster ingest and 23x faster fsck than Git on Linux, but slower status and 10x larger history. | C | 🟡 Holds up in part |
| [**git-lazy-mount (FUSE-mounted lazy git checkout)**](version-control/mohsen1-git-lazy-mount.md) | FUSE-mounted lazy git checkout for agent microVMs: ready 3x sooner than a shallow clone across 20 repos, but not compared with git partial clone. | C | 🟡 Holds up in part |
| [**gitui (terminal UI for Git)**](version-control/gitui-org-gitui.md) | Rust terminal Git client whose README claims it loaded the Linux history 2.4x faster than lazygit and in 15x less memory, from a single May 2020 run. | C | 🟡 Holds up in part |
| [**gix (gitoxide's library) as a replacement for git2/libgit2**](version-control/gitoxidelabs-gitoxide-gix-vs-git2.md) | Pure-Rust Git library that sped up every tool ported to it from git2, typically by about 25%; the 40x-plus headline gains came from changing what the tools did, not from the swap alone. | C | 🟡 Holds up in part |
| [**Oxen (data version control)**](version-control/oxen-ai-oxen.md) | Git-like version control for large datasets; pushes ImageNet 4.4x faster than DVC + S3 in its own test, though its 18x lead over Git LFS is measured against GitHub's LFS server. | C | 🟡 Holds up in part |
| [**xet-core / hf-xet (Hugging Face Xet storage client)**](version-control/huggingface-xet-core.md) | Rust chunk-deduplicating client for Hugging Face's Xet storage; on an iteratively updated dataset it moved data about 2x faster than Git LFS, by not re-sending unchanged chunks. | C | 🟡 Holds up in part |
| [**lazygitrs (Rust fork of the lazygit terminal UI)**](version-control/blankeos-lazygitrs.md) | Personal Rust 'slopfork' of lazygit; its one benchmark times --version startup, so the speed claim is untested on real git work. | D | ❌ Doesn't hold up |

## [Terminals, editors and shells](terminals-and-editors/README.md)

**The default:** The platform's default terminal (xterm or GNOME Terminal, Terminal.app, conhost or Windows Terminal), tmux, VS Code or Vim, bash or zsh with a native prompt, and fzf.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**mosh-rs (mosh rewritten in Rust)**](terminals-and-editors/arunjay4213-mosh-rs.md) | A protocol-compatible Rust port of mosh that measures the same keystroke, output and recovery times as mosh 1.4.0 with a third of the memory, less server CPU and a native Windows client. | A | ✅ Holds up |
| [**Alacritty (GPU-rendered terminal emulator)**](terminals-and-editors/alacritty-alacritty.md) | OpenGL terminal emulator that sinks output several times faster than most default terminals, but in independent tests its keypress latency was no better than xterm, Terminal.app or conhost. | B | 🟡 Holds up in part |
| [**beamterm (terminal-emulator example)**](terminals-and-editors/junkdog-beamterm.md) | GPU terminal renderer for WebGL2 and OpenGL 3.3 whose example terminal beats alacritty and Konsole on cell-update and throughput tests but loses on scrolling and unicode. | C | 🟡 Holds up in part |
| [**skim (sk, fuzzy finder)**](terminals-and-editors/skim-rs-skim.md) | Rust fzf alternative; in its own runs it was 1.9x to 4x faster than fzf 0.70 at 10M to 100M lines, but tied at 100K and slower at 1M. | C | 🟡 Holds up in part |
| [**zshrs (zsh-compatible shell with a bytecode VM and JIT)**](terminals-and-editors/menketechnologies-zshrs.md) | zsh port in Rust with a bytecode VM, Cranelift JIT and in-process coreutils; faster than zsh at command substitution and string appends, slower at start-up and loops. | C | 🟡 Holds up in part |
| [**Fresh (terminal text editor with lazy loading of huge files)**](terminals-and-editors/sinelaw-fresh.md) | Non-modal terminal editor that opens huge files lazily: ~600 ms for a 2 GB log vs 6.5 s in Neovim, in one informal run. | D | 🟡 Holds up in part |
| [**Zed (code editor)**](terminals-and-editors/zed-industries-zed.md) | Native Rust editor claiming sub-second startup and sub-10 ms typing latency vs VS Code, with no published method; an independent Typometer run found it no faster than Sublime Text. | D | 🟡 Holds up in part |
| [**starship (cross-shell prompt)**](terminals-and-editors/starship-starship.md) | Cross-shell prompt billed as blazing-fast; in zsh-bench it added 35 ms per command in a git repo, 7x a plain vcs_info prompt and 19x powerlevel10k. | B | ❌ Doesn't hold up |
| [**WezTerm (GPU-accelerated terminal emulator and multiplexer)**](terminals-and-editors/wezterm-wezterm.md) | GPU-rendered terminal and multiplexer whose keypress latency and output throughput in third-party tests were no better than the platform's own terminals, except legacy conhost and xterm on throughput. | B | ❌ Doesn't hold up |

## [Fuzzing](fuzzing/README.md)

**The default:** cargo-fuzz (libFuzzer through libfuzzer-sys).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**LibAFL (fuzzing library, and libafl_libfuzzer as a drop-in for cargo-fuzz)**](fuzzing/aflplusplus-libafl.md) | Rust fuzzing library whose FuzzBench fuzzer tops libFuzzer's coverage score (98.92 vs 93.02), with a drop-in libFuzzer replacement for cargo-fuzz harnesses. | A | 🟡 Holds up in part |
| [**afl.rs / cargo-afl (AFL++ for Rust)**](fuzzing/rust-fuzz-afl-rs.md) | Runs AFL++ on Rust fuzz targets; an independent 20-crate study found it beat cargo-fuzz on six targets to two with seeds, but tied without them. | B | 🟡 Holds up in part |
| [**honggfuzz-rs (Honggfuzz for Rust)**](fuzzing/rust-fuzz-honggfuzz-rs.md) | Runs Google's Honggfuzz on Rust fuzz targets; an independent 20-crate study found it beat cargo-fuzz on eight targets to three and reached the most unsafe code. | B | 🟡 Holds up in part |

## [Benchmark harnesses](benchmark-harnesses/README.md)

**The default:** Criterion.rs.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Tango.rs (tango-bench, paired benchmarking harness)**](benchmark-harnesses/bazhenov-tango.md) | Benchmark harness that runs old and new code side by side in one process; in its author's A/A test its noise was 0.88% against Criterion's 7.78%. | C | 🟡 Holds up in part |

## [HTTP load testing](load-testing/README.md)

**The default:** wrk, k6 or Locust.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**oha (HTTP load generator)**](load-testing/hatoo-oha.md) | Rust replacement for hey with a live TUI; independently measured at 1.6x hey's request rate on a tiny page but about 80% of wrk's. | B | 🟡 Holds up in part |
| [**Goose (load testing framework)**](load-testing/tag1consulting-goose.md) | Locust-style load testing framework in Rust; in Tag1's own two-core test it sent 21,400 req/s against Locust's 8,400 and k6's 15,800. | C | 🟡 Holds up in part |
| [**loadgen-rs (h2load-compatible HTTP load generator)**](load-testing/git001-loadgen-rs.md) | h2load-compatible HTTP/1.1, HTTP/2 and HTTP/3 load generator; it matches h2load's H1/H2 throughput but has higher H2 latency, 25% lower H3 throughput and several times the memory. | C | 🟡 Holds up in part |
| [**Drill (YAML-driven HTTP load tester)**](load-testing/fcsonline-drill.md) | Rust HTTP load tester with Ansible-style YAML plans; the one independent benchmark (2020) measured 176 req/s against wrk's 50,000+. | B | ❌ Doesn't hold up |

## [Security scanning and forensics](security-tools/README.md)

**The default:** nmap, gobuster, gitleaks, YARA or python-evtx, per task.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**boreal (YARA-compatible scanning engine)**](security-tools/vthib-boreal.md) | YARA-compatible scanning engine in Rust; in its own benchmark scans 2x to 9x faster than libyara on 27 of 28 rule-set and file pairs, with compile times close to YARA's. | A | ✅ Holds up |
| [**evtx (Windows event log parser and evtx_dump)**](security-tools/omerbenamram-evtx.md) | Windows .evtx parser in Rust; dumps a 30 MB log about 34x faster than libevtx and over 2,000x faster than python-evtx on one thread, and uses all cores. | A | ✅ Holds up |
| [**Kingfisher (secret scanner)**](security-tools/mongodb-kingfisher.md) | Secret scanner derived from Nosey Parker; in MongoDB's own run about 2.6x to 9x faster than Gitleaks and 4x to 94x faster than TruffleHog across nine repositories. | A | ✅ Holds up |
| [**Nosey Parker (secret scanner)**](security-tools/praetorian-inc-noseyparker.md) | Retired Hyperscan-based secret scanner; in a competitor's 2026 run about 3x to 8x faster than Gitleaks and 3x to 70x faster than TruffleHog on nine repositories. | B | ✅ Holds up |
| [**YARA-X (Rust rewrite of YARA)**](security-tools/virustotal-yara-x.md) | VirusTotal's Rust rewrite of YARA; scans faster than libyara in nearly every independent case, but compiles and loads rules several times slower. | A | 🟡 Holds up in part |
| [**Pyscan (Python dependency vulnerability scanner)**](security-tools/ohaswin-pyscan.md) | A Rust scanner for vulnerable Python dependencies that queries OSV in one batch request and peaks near 50 MB, several times less than pip-audit or Safety, while matching or beating their run time. | C | 🟡 Holds up in part |
| [**Qryon (formerly rust-monorepo-analyzer; static security scanner, against Semgrep)**](security-tools/bumahkib7-qryon.md) | Rust security scanner compiling Semgrep-style rules to native matchers; its 10x over Semgrep is one unnamed repository with a quarter of the rules. | C | 🟡 Holds up in part |
| [**ripsecrets (pre-commit secret scanner)**](security-tools/sirwart-ripsecrets.md) | Rust secret scanner for pre-commit hooks built on ripgrep's search libraries; claims 95x over trufflehog from a single 2022 run with unstated versions. | C | 🟡 Holds up in part |
| [**rwalk (web directory scanner)**](security-tools/cestef-rwalk.md) | Async Rust web path brute-forcer; 3.5x faster than dirsearch, but level with ffuf (2.41 s vs 2.55 s, within error) in its own benchmark. | C | 🟡 Holds up in part |
| [**zff (forensic container format and zffacquire tooling)**](security-tools/zff-team-zff-rs.md) | Forensic container format with zstd/lz4 chunks; its tool imaged a ~20 GB disk 6.6x faster than ewfacquire in one first-party run, but the published chart is internally inconsistent. | C | 🟡 Holds up in part |
| [**rust_ASC (on-demand APK/DEX decompiler and cross-reference search, against JADX)**](security-tools/mg1937-rust-asc.md) | Stateless APK decompiler answering one cross-reference or single-class query in about 0.05-0.14 s where JADX takes seconds to minutes, though its largest-app speedups compare different APKs. | D | 🟡 Holds up in part |
| [**RustScan (port scanner that hands open ports to Nmap)**](security-tools/rustscan-rustscan.md) | Fast TCP connect port discovery that pipes open ports into Nmap; its '65k ports in 3 seconds' and '17 minutes to 19 seconds' claims are unmeasured or GIF-only. | D | 🟡 Holds up in part |
| [**zip-password-finder (ZIP and 7z password recovery)**](security-tools/agourlay-zip-password-finder.md) | A multi-threaded Rust ZIP/7z password cracker; in its author's own test hashcat on a laptop iGPU found the password twice as fast, at about 10x the hash rate. | C | ❌ Doesn't hold up |

## [Disassemblers and instruction decoders](disassemblers/README.md)

**The default:** Capstone (C) through the capstone crate bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**iced-x86 (x86/x64 decoder, disassembler and assembler)**](disassemblers/icedland-iced.md) | Pure-Rust x86/x64 decoder, formatter and assembler that decoded at 257 MB/s and disassembled to text at 149 MB/s, 10.6x Capstone, in its authors' 2021 benchmark. | A | ✅ Holds up |

## [Lightweight dependencies for faster builds](lightweight-dependencies/README.md)

**The default:** syn (with quote and proc-macro2) for proc macros, clap for command-line parsing.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**myn (minimal proc-macro parser)**](lightweight-dependencies/parasyte-myn.md) | Tiny parser for #[derive] macros on structs and enums; a derive built on it compiles cold about 3.3x faster than the same derive on syn. | A | ✅ Holds up |
| [**argh (derive-based argument parser)**](lightweight-dependencies/google-argh.md) | Derive-based argument parser from Google that adds 38 KiB to a release binary against clap's 574-596 KiB, about 15x less; full debug builds are no faster than clap's. | B | ✅ Holds up |
| [**lexopt (minimal argument parser)**](lightweight-dependencies/blyxxyz-lexopt.md) | One-file, dependency-free argument lexer; a small app builds cold in 329ms against 3s with clap, at the cost of writing your own help and validation. | B | ✅ Holds up |
| [**pico-args (minimal argument parser)**](lightweight-dependencies/razrfalcon-pico-args.md) | A tiny, dependency-free argument parser; a small app builds cold in 300ms against 3s with clap and adds 24 KiB instead of 574 KiB. | B | ✅ Holds up |
| [**unsynn (combinator parser for proc macros)**](lightweight-dependencies/crates-io-crates-unsynn.md) | Parser-combinator library for proc macros that parses only what you declare; a test macro built cold 2.2x faster than on syn and rebuilt 1.46x faster. | B | ✅ Holds up |
| [**bpaf (combinatoric and derive argument parser)**](lightweight-dependencies/pacak-bpaf.md) | A clap alternative with generated help and completions; its combinatoric API builds a small app in 831ms against clap's 3s, but its derive API is no faster to build than clap_derive. | B | 🟡 Holds up in part |
| [**bon (builder derive macro, compile times)**](lightweight-dependencies/elastio-bon.md) | Typestate builder derive macro; its own compile benchmark shows it faster to build than typed-builder but 1.5-4x slower than derive_builder. | C | 🟡 Holds up in part |
| [**venial (lightweight declaration parser for proc macros)**](lightweight-dependencies/poignardazur-venial.md) | Declaration-only parser for derive macros; cut a clean miniserde check by about 30% against syn, but its own author now recommends it only for niche cases. | C | 🟡 Holds up in part |
| [**watt (proc macros precompiled to WebAssembly)**](lightweight-dependencies/dtolnay-watt.md) | Runtime for proc macros shipped as precompiled WebAssembly, so users skip compiling the macro and syn; the speed claim is an unmeasured estimate. | D | 🟡 Holds up in part |

## [Dynamic dispatch](dynamic-dispatch/README.md)

**The default:** Box<dyn Trait> / &dyn Trait trait objects.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**enum_dispatch (trait objects to enums)**](dynamic-dispatch/gitlab-com-antonok-enum-dispatch.md) | Proc macro that turns a trait object into an enum of its implementors; 12x faster than Box<dyn> in its README, but only on methods that return a constant. | C | 🟡 Holds up in part |

## [Rust-powered Python packages](python-extensions/README.md)

**The default:** The Python standard library module, or the common pure-Python or C package for the job (json, msgpack, tomllib, uvicorn/gunicorn, bleach, jsonschema).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**BM3DORNL (BM3D streak/ring-artifact removal for neutron tomography)**](python-extensions/ornlneutronimaging-bm3dornl.md) | Rust BM3D ring-artifact remover for neutron tomography: 340x faster than the closed bm3d-streak-removal reference per sinogram, but 2.4x over TomoPy's stripe filters on the same Linux host. | A | ✅ Holds up |
| [**Cleora / pycleora (graph and hypergraph embeddings)**](python-extensions/synerise-cleora.md) | Graph embeddings by iterated neighbour averaging in Rust: 1.4 s on ogbn-arxiv against 10.0 s for the fastest baseline and 17.4 min for DeepWalk. | A | ✅ Holds up |
| [**css-inline (CSS inliner for HTML email, Python package)**](python-extensions/stranger6667-css-inline.md) | Rust-backed CSS inliner for HTML email; 16x-38x faster than premailer on emails and 993x on a large page, in its own reproducible benchmark. | A | ✅ Holds up |
| [**django-rust-templates (Django template engine in Rust)**](python-extensions/masonlyons-rust-django-template-engine.md) | Rust reimplementation of Django's template language, byte-identical to stock Django; 15x faster rendering in the author's benchmark, about 3.5x on a full page. | A | ✅ Holds up |
| [**ePyXID (XID generator, Python package)**](python-extensions/shpaker-epyxid.md) | Python bindings to the Rust xid crate; generates sortable 12-byte IDs 11x faster than uuid.uuid4 and 9x faster than python-ulid in an ID-library benchmark. | A | ✅ Holds up |
| [**EuclidRust (FITS image statistics and cutouts for Python)**](python-extensions/maxikweeger-euclidrust.md) | Rust FITS reader for Python that computes image statistics 3.6-10x faster and cuts out stamps 12-15x faster than astropy on Euclid survey tiles, with identical results. | A | ✅ Holds up |
| [**Granian (Python HTTP server for ASGI, WSGI and RSGI apps)**](python-extensions/emmett-framework-granian.md) | Rust HTTP server for Python web apps; 2.5x Uvicorn and 13.7x Gunicorn on small responses in its own benchmark, 1.2x-1.4x Uvicorn in TechEmpower. | A | ✅ Holds up |
| [**laprust (Jonker-Volgenant linear assignment solver for NumPy)**](python-extensions/ratharog-laprust.md) | Rust Jonker-Volgenant assignment solver for Python; median 3.7-5.2x faster complete calls than SciPy's linear_sum_assignment, though tracking pipelines gain far less. | A | ✅ Holds up |
| [**Oxyde (async Python ORM with a Rust core, against SQLAlchemy, Django and Tortoise)**](python-extensions/mr-fatalyst-oxyde.md) | Pydantic-native async ORM that builds and runs SQL in Rust: about 3.3x SQLAlchemy's and 2x Django's average throughput on PostgreSQL, mostly on reads. | A | ✅ Holds up |
| [**pygrpc-native (gRPC server for Python with a Rust HTTP/2 core)**](python-extensions/lmcache-pygrpc-native.md) | Drop-in gRPC server for Python doing HTTP/2 in Rust outside the GIL; 1.45x grpcio's calls/s from one client and 5.1x from 32, but slower at 1 MiB payloads. | A | ✅ Holds up |
| [**rsloop (asyncio event loop)**](python-extensions/rustedbytes-rsloop.md) | asyncio event loop in Rust on io_uring; by its own benchmarks 1.3x-3x stock asyncio and level with uvloop overall, behind it on TLS. | A | ✅ Holds up |
| [**rustworkx (graph library for Python, formerly retworkx)**](python-extensions/qiskit-rustworkx.md) | Rust graph library for Python (Qiskit's graph engine); 11-110x faster than NetworkX on shortest paths and 2.6x on graph construction in its 2021 benchmarks. | A | ✅ Holds up |
| [**RustyGraph (visibility graphs from time series, against ts2vg)**](python-extensions/paulmagos-rustygraph.md) | Visibility-graph library for time series with Python bindings: about 5-13x faster than ts2vg on one thread, 10-50x with all cores. | A | ✅ Holds up |
| [**SCALib (side-channel analysis library)**](python-extensions/simple-crypto-scalib.md) | Rust-backed side-channel analysis library for Python; SNR, t-test and CPA 6x to over 100x faster than lascar and scared in SCABench, though thread counts are not equalised. | A | ✅ Holds up |
| [**serpyco-rs (dataclass serialization and validation, Python package)**](python-extensions/ermakov-oleg-serpyco-rs.md) | Rust-backed dataclass (de)serializer with validation; loads about 53x faster than marshmallow and 3x faster than pydantic or mashumaro in its own benchmark, with dump gains much smaller. | A | ✅ Holds up |
| [**text_chipper (token-budgeted Markdown-aware chunker for RAG, against LangChain's text splitters)**](python-extensions/devel0mer-text-chipper.md) | Rust chunker for RAG that splits Markdown on structure under a strict token budget and ran about 10x faster than LangChain's splitter and 2.4x faster than a bare tiktoken window, single-core. | A | ✅ Holds up |
| [**toml-rs (TOML 1.0/1.1 parser and writer, Python package)**](python-extensions/lava-sh-toml-rs.md) | TOML 1.0/1.1 for Python in Rust; parses 19.7x faster than stdlib tomllib on Linux (10.8x on macOS) and ahead of rtoml, though rtoml writes about 2x faster. | A | ✅ Holds up |
| [**uuid-utils (UUID generation and parsing, Python package)**](python-extensions/aminalaee-uuid-utils.md) | A Rust-backed replacement for Python's uuid module; 15-19x faster UUID4/UUID7 generation and 3.8-5.5x faster parsing than CPython 3.14's stdlib in its own benchmark. | A | ✅ Holds up |
| [**uuid7-rs (UUID v7 generator for Python)**](python-extensions/lava-sh-uuid7-rs.md) | UUID v7 generation for Python in Rust; 26-44x faster than stdlib uuid.uuid7() with its own UUID type, but 3.6-5.4x when returning uuid.UUID, level with fastuuid7. | A | ✅ Holds up |
| [**orjson (JSON for Python)**](python-extensions/ijl-orjson.md) | Rust-implemented JSON library for Python; about 11-14x faster than the standard json module at serializing and 2-6x at parsing in its own tables, 6.8x and 2.0x in an independent run. | B | ✅ Holds up |
| [**rtoml (TOML for Python)**](python-extensions/samuelcolvin-rtoml.md) | Rust-backed TOML library for Python; independently about 4x faster than the standard library's tomllib at loading, and the fastest dumper measured. | B | ✅ Holds up |
| [**etoon (Rust/PyO3 TOON encoder for Python, against toons and the official TS SDK)**](python-extensions/coseto6125-etoon.md) | Spec-exact TOON encoder for Python written in Rust: 2.4-7.4x faster than the toons package and 2.9-8.7x faster than the official TypeScript SDK on six payload shapes. | C | ✅ Holds up |
| [**fast-query-parsers (query string and form parsing, Python package)**](python-extensions/litestar-org-fast-query-parsers.md) | Rust query-string and form parsers used by Litestar; 3.1-5.5x faster than urllib.parse.parse_qsl and 2.4-5.3x faster form decoding in its own pyperf runs. | C | ✅ Holds up |
| [**FrankenNetworkX (Rust-backed NetworkX-compatible graph library for Python, against NetworkX)**](python-extensions/dicklesworthstone-franken-networkx.md) | Rust port of NetworkX that keeps its API and tie-breaks: whole analysis jobs 1.1-2.2x faster, single kernels up to 194x, with its losses listed. | C | ✅ Holds up |
| [**httpr (HTTP client for Python on reqwest)**](python-extensions/thomasht86-httpr.md) | requests/httpx-style HTTP client on Rust's reqwest; 1.6-2.4x faster than requests sync and 15x faster than httpx async in its weekly benchmark, about level with pycurl. | C | ✅ Holds up |
| [**jsonschema-rs (JSON Schema validator, Python package)**](python-extensions/stranger6667-jsonschema-python.md) | Python bindings to the Rust jsonschema crate; hundreds of times faster than the pure-Python jsonschema on real API documents in its own benchmark. | C | ✅ Holds up |
| [**langextract-core (Rust span alignment for google/langextract)**](python-extensions/csa7mdm-langextract-core.md) | Rust replacement for google/langextract's grounding step that finds extraction spans in source text 133-154x faster than its Python WordAligner, patchable in with one call. | C | ✅ Holds up |
| [**mappy-rs (multithreaded minimap2 for Python)**](python-extensions/adoni5-mappy-rs.md) | PyO3 binding to minimap2 through minimap2-rs with a multithreaded batch mapping API; 2.84x faster than mappy with 5 threads on a 4-core laptop, and no faster on one thread. | C | ✅ Holds up |
| [**MaskOps (PII masking plugin for Polars)**](python-extensions/fcarvajalbrown-maskops.md) | A Rust Polars plugin that masks structured PII (IBANs, cards, national IDs, emails) with check-digit validation, about 2x to over 100x faster than looping Python's re over the rows. | C | ✅ Holds up |
| [**mstlo (online Signal Temporal Logic monitoring)**](python-extensions/into-cps-association-mstlo.md) | Rust online STL monitor with Python bindings; per sample 10-13x faster than RTAMT's C++-backed discrete-time monitor (about 50x on an until formula) and 90-440x faster than its dense-time one. | C | ✅ Holds up |
| [**music21-rs (Rust port of music21, crate and Python wheel)**](python-extensions/float3-music21-rs.md) | Rust port of music21 whose analysis calls run 7-62x faster than the Python library, though whole music21 programs barely speed up. | C | ✅ Holds up |
| [**nh3 (HTML sanitizer for Python, ammonia bindings)**](python-extensions/messense-nh3.md) | Python bindings to the Rust ammonia HTML sanitizer; about 20x faster than bleach on one page in its README. | C | ✅ Holds up |
| [**peoxide (PE file parser for Python, pefile-compatible)**](python-extensions/ibnaleem-peoxide.md) | Read-only PE parser for Python in Rust with pefile's attribute names; parses Windows DLLs 40x faster than pefile doing the same work (121x against pefile's default full parse). | C | ✅ Holds up |
| [**python-dateutil-rs (PyO3 port of python-dateutil)**](python-extensions/wakita181009-dateutil-rs.md) | A PyO3 port of python-dateutil, installed under the same dateutil import name, that runs parsing, recurrence rules and relativedelta arithmetic one to two orders of magnitude faster per call. | C | ✅ Holds up |
| [**PyXIRR (XIRR, XNPV and other financial functions, Python package)**](python-extensions/anexen-pyxirr.md) | Rust implementations of XIRR, XNPV and numpy-financial-style functions; XIRR runs 45-66x faster than a SciPy Newton solver and 163-178x faster than pure Python. | C | ✅ Holds up |
| [**rapidvalidators**](python-extensions/vivekkalyanarangan30-rapidvalidators.md) | Drop-in Rust (PyO3) replacement for Python's validators package, 19-47x faster on the 10 validators benchmarked. | C | ✅ Holds up |
| [**RATS / ratspy (time series data augmentation)**](python-extensions/hypervectors-rats.md) | Rust time-series augmentation library with Python bindings; on 143 datasets it cuts tsaug's run time by 74.5% on average and up to 94.8% (2.2 s vs 21 s on the largest). | C | ✅ Holds up |
| [**rustxes / r4pm (Rust XES event-log importer and process-mining bindings for Python)**](python-extensions/aarkue-rustxes.md) | Rust XES event-log importer for Python process mining (now r4pm); 5-6x faster than PM4Py's default importer and 2.5-3x faster than its line-by-line one in its 2024 paper. | C | ✅ Holds up |
| [**schematodes (exact two-symbol schema symmetry computation for CANA, Python package in Rust)**](python-extensions/casci-lab-schematodes.md) | Rust/PyO3 schema-symmetry engine behind CANA 1.0: 10-100x+ faster than CANA 0.1.2 on most random functions, and exact instead of heuristic. | C | ✅ Holds up |
| [**SeqPacker**](python-extensions/alphakhaw-seqpacker.md) | A Rust bin-packing library for LLM sequence packing with Python bindings, ~400x-1,900x faster than pure-Python packers and 1.2x-1.5x faster than C++ LightBinPack. | C | ✅ Holds up |
| [**sourcemap (Sentry's Rust source map crate, via the libsourcemap Python wrapper)**](python-extensions/getsentry-rust-sourcemap.md) | Sentry's Rust source map parser: one map went from over 20 s to under 0.5 s and worst-case processing fell 10x versus its pure-Python code. | C | ✅ Holds up |
| [**whenever (typed, DST-safe datetimes for Python)**](python-extensions/ariebovenberg-whenever.md) | Typed, DST-safe datetimes for Python with a Rust core; 5.1x faster than stdlib datetime on a mixed workload and 90x faster than Arrow, with some single operations tied. | C | ✅ Holds up |
| [**zxcvbn-rs-py (password strength estimation, Python package)**](python-extensions/fief-dev-zxcvbn-rs-py.md) | Python bindings to zxcvbn-rs; scores passwords 6.4-16.5x faster than the pure-Python zxcvbn in its committed benchmark data, more than the ~5x the README claims. | C | ✅ Holds up |
| [**light-curve (astronomical light-curve feature extraction for Python)**](python-extensions/light-curve-light-curve-python.md) | Python wrapper of the Rust light-curve-feature crate for astronomical time series; 1.5-50x faster per feature than the pure-Python feets in its authors' 2023 benchmark (chart-only). | D | ✅ Holds up |
| [**fast-yaml (YAML parser for Python and Node.js, against PyYAML and js-yaml)**](python-extensions/bug-ops-fast-yaml.md) | YAML 1.2.2 parser for Python and Node.js: on par with PyYAML's C backend (slower on large files), 2-4x faster than pure-Python PyYAML and 1.2-1.4x faster than js-yaml. | A | 🟡 Holds up in part |
| [**go3 (GO term and gene semantic similarity for Python)**](python-extensions/mellandd-go3.md) | PyO3 GO semantic-similarity library: 13-24x faster than GOATOOLS and 2-4x faster than FastSemSim in its maintained benchmark, below the preprint's 10^3x. | A | 🟡 Holds up in part |
| [**PyFgsea (Rust-backed preranked GSEA for Python, aligned with R fgseaMultilevel)**](python-extensions/shayuanxukuang-pyfgsea.md) | Rust-backed Python GSEA matching fgseaMultilevel: 1.35 s vs 189 s for GSEApy on a large run, but those tools use different estimators, and fgsea's own time looks dominated by R start-up. | A | 🟡 Holds up in part |
| [**yaml-rs (YAML parser and writer, Python package)**](python-extensions/lava-sh-yaml-rs.md) | Rust YAML for Python; loads 88x faster than pure-Python PyYAML and 7x faster than its libyaml CLoader, but not the fastest: yamlrocks and ryaml beat it in its own benchmark. | A | 🟡 Holds up in part |
| [**ormsgpack (MessagePack for Python)**](python-extensions/ormsgpack-ormsgpack.md) | orjson-derived MessagePack library for Python; independently 2.5x faster than msgpack at packing but about even at unpacking. | B | 🟡 Holds up in part |
| [**pydantic-core (Pydantic V2's validation and serialization core)**](python-extensions/pydantic-pydantic-core.md) | The Rust core behind Pydantic V2; an independent benchmark has it about 6x faster than Pydantic V1, not the 17x its README states. | B | 🟡 Holds up in part |
| [**RLoop (asyncio event loop)**](python-extensions/gi0baro-rloop.md) | asyncio event loop in Rust on mio; independently 1.5x-2.9x stock asyncio on loop and echo microbenchmarks but 1.1x-1.2x in real HTTP servers, where uvloop was faster. | B | 🟡 Holds up in part |
| [**Robyn (Python web framework with a Rust runtime)**](python-extensions/sparckles-robyn.md) | Python web framework on a Rust HTTP runtime; 3.5x FastAPI in the TechEmpower round it cites, 1.3x on plaintext and slightly slower on JSON in the next one. | B | 🟡 Holds up in part |
| [**sqloxide (SQL parsing for Python via sqlparser-rs)**](python-extensions/wseaton-sqloxide.md) | sqlparser-rs for Python; 2.5-5.5x faster than pure-Python sqlglot and 22-95x faster than sqlparse today, but level with sqlglot[c], not the 12x its 2022 README table shows. | B | 🟡 Holds up in part |
| [**arrayops (Rust kernels for Python array.array)**](python-extensions/eddiethedean-arrayops.md) | Rust/PyO3 kernels for Python's array.array; 34-169x faster than list built-ins on sum and scale, slower than lists on map/filter and 16-62x slower than NumPy. | C | 🟡 Holds up in part |
| [**BustAPI (Flask-style Python web framework on Actix-Web)**](python-extensions/rustxpy-bustapi.md) | Flask-like Python API over Actix-Web; 21x Flask on hello-world routes, but it used two cores to the others' one and is about 2.5x Sanic or BlackSheep. | C | 🟡 Holds up in part |
| [**canns-lib (Rust Ripser and RatInABox-style spatial navigation for the CANNs toolkit)**](python-extensions/routhleck-canns-lib.md) | Rust backend for the CANNs neuroscience toolkit: ~700x faster than pure-Python RatInABox navigation, but its Ripser port is only 0.8-1.3x ripser.py depending on platform. | C | 🟡 Holds up in part |
| [**fast-axolotl (Rust data-loading extensions for Axolotl fine-tuning, against Hugging Face datasets)**](python-extensions/neul-labs-fast-axolotl.md) | Rust helpers for Axolotl data loading: the 77x streaming win compares batched reads to load_dataset plus per-row iteration, and packing and padding are about 2x slower. | C | 🟡 Holds up in part |
| [**fast-ebook (EPUB library for Python)**](python-extensions/arc53-fast-ebook.md) | An EPUB reader, writer and Markdown converter for Python with an ebooklib-compatible API; its own numbers put reads about 2x and writes 3.6x to 6.2x ahead of ebooklib, without published scripts. | C | 🟡 Holds up in part |
| [**fast-paseto (PASETO tokens, Python package)**](python-extensions/codingcogs-oss-fast-paseto.md) | Rust PASETO for Python; v4.local tokens 4.4-5.3x faster than pyseto but 2.1-3.1x vs libsodium-based libraries, and signing is no faster. | C | 🟡 Holds up in part |
| [**fastuuid (UUID generation and parsing, Python package)**](python-extensions/fastuuid-fastuuid.md) | Rust bindings mirroring Python's uuid.UUID; about 15x faster uuid4 than CPython 3.7's stdlib, but parsing is barely faster and int construction slower. | C | 🟡 Holds up in part |
| [**feedparser-rs (RSS/Atom parser with Python bindings, against Python feedparser)**](python-extensions/bug-ops-feedparser-rs.md) | Rust RSS/Atom/JSON Feed parser with a feedparser-compatible Python API; its 90x figure is native Rust vs Python and omits binding overhead. | C | 🟡 Holds up in part |
| [**imgdd (perceptual image hashing for Python, against imagehash)**](python-extensions/aastopher-imgdd.md) | Rust perceptual hashing for Python whose '60-95% faster than imagehash' compares a multi-threaded Nearest-filter run with single-threaded LANCZOS imagehash. | C | 🟡 Holds up in part |
| [**InterpN (N-dimensional interpolation, Rust with Python bindings)**](python-extensions/jlogan03-interpn.md) | Allocation-free N-dimensional grid interpolation; vs SciPy it is 20x to 234x faster per single point and 6x to 15x in batches for linear, but cubic falls level in 5 and 6 dimensions. | C | 🟡 Holds up in part |
| [**mutagen-rs (Rust audio-tag reader with a mutagen-compatible Python API)**](python-extensions/aibrush-mutagen-rs.md) | Rust reimplementation of Python's mutagen tag reader; real parsing looks 10-20x faster than pure-Python mutagen, but the advertised 100-300x measures its own result caches. | C | 🟡 Holds up in part |
| [**obstore (Python object storage client)**](python-extensions/developmentseed-obstore.md) | Python S3/GCS/Azure client built on Rust's object_store; 1.5x-2.9x the throughput of aioboto3 for many small concurrent async reads, about even for large ones. | C | 🟡 Holds up in part |
| [**Rustwright (Playwright-compatible browser automation on a Rust CDP engine)**](python-extensions/skyvern-ai-rustwright.md) | Alpha Rust rewrite of Playwright's client that talks CDP in-process; its 2.55x speed and 70% memory claims are self-described diagnostics, and the memory saving excludes Chromium. | C | 🟡 Holds up in part |
| [**sofars (pure-Rust port of the IAU SOFA astronomy library, with Python bindings)**](python-extensions/astro-xao-sofars.md) | Pure-Rust IAU SOFA port: its 529x over pyerfa is a hoisted fixed-epoch case; sequential calls run at roughly ERFA speed. | C | 🟡 Holds up in part |
| [**sourmash_plugin_branchwater (multithreaded sourmash commands)**](python-extensions/sourmash-bio-sourmash-plugin-branchwater.md) | Multithreaded Rust versions of sourmash sketch, search and gather; the one published example is 20x faster gather on 64 cores, short of the 'hundreds to thousands of times' in its docs. | C | 🟡 Holds up in part |
| [**Tach (Rust-backed import and AST analysis for Python dependency checks)**](python-extensions/gauge-sh-tach.md) | Python dependency/interface checker whose AST work runs in a Rust extension; its authors measured 8.7 s to 530 ms (16x) against their ast.parse-based Python version. | C | 🟡 Holds up in part |
| [**warp_cache (Python caching decorator)**](python-extensions/toloco-warp-cache.md) | Thread-safe SIEVE cache decorator for Python in Rust; 25x faster than cachetools but slower than functools.lru_cache on one thread. | C | 🟡 Holds up in part |
| [**watermill (online statistics in Rust, as River's stats bindings)**](python-extensions/online-ml-watermill-rs.md) | River's online statistics rewritten in Rust; its author's table shows 10-27x over pure Python for quantiles, IQR and moments but 1.5x for a running mean, with three inconsistent rows. | C | 🟡 Holds up in part |
| [**Yara ORM (async Python ORM with a Rust engine)**](python-extensions/vsdudakov-yara-orm.md) | A Tortoise-style async Python ORM whose pooling, parameter binding and row decoding run in Rust, cutting fetch and filter times 4-9x against Tortoise and SQLAlchemy while writes stay about level. | C | 🟡 Holds up in part |
| [**Ensmallen / GRAPE (Rust graph processing and random-walk embedding for Python)**](python-extensions/anacletolab-ensmallen.md) | Rust graph loading, random walks and node2vec behind the GRAPE Python library; one to four orders of magnitude faster than Python graph libraries in its paper's charts. | D | 🟡 Holds up in part |
| [**faster-data-generation (fake-data generator examples: Rust fake crate vs Python Faker)**](python-extensions/aprxi-faster-data-generation.md) | Example Rust fake-data generator that claims 100-150x over Python Faker, without publishing a single timing. | D | 🟡 Holds up in part |
| [**Koala Diff (dataset comparison for Python, against Polars and pandas)**](python-extensions/godalida-koala-diff.md) | Polars-based data-diff tool for Python claiming 3x Polars and 30x pandas, backed only by a chart image; under the hood it is a Polars streaming join. | D | 🟡 Holds up in part |
| [**sequence_align (Python global sequence alignment with a Rust core)**](python-extensions/kensho-technologies-sequence-align.md) | A Python alignment package with a Rust core; its own charts show it slower than Biopython's C aligner but using far less memory in Hirschberg mode. | D | 🟡 Holds up in part |
| [**snapconfig (cached config loader for Python, against json, PyYAML, tomllib and python-dotenv)**](python-extensions/scottydelta-snapconfig.md) | Caches parsed config files as memory-mapped rkyv archives; its thousands-fold cached speedups time opening the map, not reading values. | D | 🟡 Holds up in part |
| [**stream-unzip (streaming ZIP reader for Python; ZipCrypto decryption in Rust)**](python-extensions/uktrade-stream-unzip.md) | Streaming Python ZIP reader whose Rust ZipCrypto decrypter is said to be ~10x faster than zipfile's, with no numbers published. | D | 🟡 Holds up in part |
| [**xmltodict-rs (XML to dict, Python package)**](python-extensions/tochka-public-xmltodict-rs.md) | An API-compatible Rust port of xmltodict; claims ~5-8x faster parse and ~7-10x faster unparse, with no published timings. | D | 🟡 Holds up in part |
| [**Fast-LangGraph (Rust accelerators for LangGraph)**](python-extensions/neul-labs-fast-langgraph.md) | Rust add-ons for LangGraph whose '700x faster checkpoints' benchmark stores an empty checkpoint against a deepcopy of the full state; its own report has Rust slower in places. | C | ❌ Doesn't hold up |
| [**Kronicler (Python function-timing capture with a Rust columnar store, against SQLite)**](python-extensions/jakeroggenbuck-kronicler.md) | Python decorator that logs call timings to a Rust columnar file; its 7.71x and 837x wins are over SQLite opened and committed once per call, and a full AVG() scan. | C | ❌ Doesn't hold up |
| [**RustyNum (NumPy-like arrays for Python on Rust portable_simd)**](python-extensions/igorsusmelj-rustynum.md) | Small NumPy look-alike on Rust portable_simd; its 'up to 2.86x faster than NumPy' times list-to-array conversion, and NumPy wins on large matrix products. | C | ❌ Doesn't hold up |
| [**emval (email address validator, Rust with Python bindings)**](python-extensions/bnkc-emval.md) | Rust email-syntax validator for Python whose '100-1000x faster than python-email-validator' chart timed the Python library doing DNS lookups against emval doing none. | D | ❌ Doesn't hold up |

## [Rust-powered Ruby gems](ruby-extensions/README.md)

**The default:** Ruby's own core and standard-library methods (Pathname, File) or the common C-extension gem for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Inkmark (pulldown-cmark Markdown renderer for Ruby)**](ruby-extensions/yaroslav-inkmark.md) | A CommonMark/GFM Markdown gem for Ruby on pulldown-cmark; matches or beats redcarpet (up to 1.29x) and is 3-9x faster than commonmarker and markly in its own feature-parity benchmark. | A | ✅ Holds up |
| [**nosj (json-gem-compatible JSON parser and generator for Ruby)**](ruby-extensions/yaroslav-nosj-ruby.md) | A SIMD JSON parser/generator for Ruby that mirrors the json gem's API; 1.0-1.8x faster than the bundled json gem, more against Oj/Yajl, and up to 14x on Rails encoding. | A | ✅ Holds up |
| [**ziperu (rubyzip-compatible zip library for Ruby on the zip crate)**](ruby-extensions/caplanmaor-ziperu.md) | A drop-in rubyzip replacement with a Rust core; 2.5-7.8x faster than rubyzip 3.7 on Linux for reading, inflating, deflating and appending, and up to 16.8x on Windows. | A | ✅ Holds up |
| [**OSV (CSV reader for Ruby on the csv crate)**](ruby-extensions/njaremko-osv.md) | A read-only CSV parser for Ruby on BurntSushi's csv crate; about 8-9x faster than Ruby's CSV for array rows and about 4.7x for hash rows on a 1M-record file. | C | ✅ Holds up |
| [**oxcel (Excel reader and writer for Ruby on calamine and rust_xlsxwriter)**](ruby-extensions/ken3ypa-oxcel.md) | A Rust-backed Excel gem for Ruby replacing caxlsx and roo; 15.8x faster writes and 35.9x faster streaming reads on 100,000 rows with about a sixth of the memory. | C | ✅ Holds up |
| [**scrubber_rb (PII and secret redaction for Ruby logs)**](ruby-extensions/thesolohacker47-scrubber-rb.md) | Rust-cored PII and secret redaction for Ruby logs: 13-16.9x logstop's throughput on logstop's own detectors, and 38x a pure-Ruby port of its full detector set. | C | ✅ Holds up |
| [**Selma (lol_html HTML sanitizer and rewriter for Ruby)**](ruby-extensions/gjtorikian-selma.md) | An HTML sanitizer and CSS-selector rewriter for Ruby on Cloudflare's streaming lol_html; 8-28x faster than the sanitize gem and 3.8-6.9x faster than Nokogiri rewrites. | C | ✅ Holds up |
| [**tsip_parser (SIP URI and address parser for Ruby)**](ruby-extensions/teammilestone-tsip-parser-gem.md) | Ruby binding to the tsip-parser crate for SIP URIs, addresses and messages; 14-17x the throughput of tsip-core's pure-Ruby parser on an M1. | C | ✅ Holds up |
| [**Ferroq (Rust-core background job engine for Rails and Node.js)**](ruby-extensions/momiji-rs-ferroq.md) | GVL-free Rust job engine for Rails: 1.35-2x Sidekiq and up to 13.7x Solid Queue on no-op jobs in its own harness, with PostgreSQL single enqueue a tie. | A | 🟡 Holds up in part |
| [**Kino (Ractor web server for Ruby with a Rust front-end)**](ruby-extensions/yaroslav-kino.md) | Rack 3 server with a tokio/hyper front-end and parallel Ractors: 1.5-1.6x Puma's throughput on a tiny Ractor-safe app, but Puma serves 4.5x more on Rails. | A | 🟡 Holds up in part |
| [**Commonmarker (comrak Markdown renderer for Ruby)**](ruby-extensions/gjtorikian-commonmarker.md) | Ruby's most-downloaded Markdown gem, wrapping Rust's comrak; 5-38x faster than pure-Ruby kramdown, but slower than the C gems redcarpet and markly in an independent run. | B | 🟡 Holds up in part |
| [**ahocorasick-rust (Aho-Corasick multi-pattern matching for Ruby)**](ruby-extensions/jetpks-ahocorasick-rust-ruby.md) | Ruby wrapper for BurntSushi's aho-corasick; about 41x faster than an include? loop over 500 patterns, though its 27-67x headline is against a slow pure-Ruby gem. | C | 🟡 Holds up in part |
| [**blake3-rb (Digest::Blake3 for Ruby on the blake3 crate)**](ruby-extensions/shopify-blake3-ruby.md) | Shopify's Digest-compatible BLAKE3 for Ruby; hashes about 9x faster than Digest::SHA1/MD5 and 26x faster than Digest::SHA256, but that compares different algorithms. | C | 🟡 Holds up in part |
| [**FasterPath (Rust Pathname methods for Ruby)**](ruby-extensions/danielpclark-faster-path.md) | A Ruby gem reimplementing hot Pathname and File path methods in Rust; single methods run about 1.4x to 22x faster than CRuby's, but app-level gains depend on how much you still use Pathname. | C | 🟡 Holds up in part |
| [**Itsi (Rust-based Rack server for Ruby, against Puma)**](ruby-extensions/wouterken-itsi.md) | Rust HTTP server, proxy and gRPC server for Rack apps; several times Puma's throughput on trivial endpoints with one worker, slower with many workers on large responses. | C | 🟡 Holds up in part |
| [**RbCsv (CSV parse/read/write for Ruby on the csv crate)**](ruby-extensions/fs0414-rbcsv.md) | Rust-backed CSV parse/read/write for Ruby; about 3x faster parsing than CSV.parse on a small file, but its '140x faster' typed-conversion figure times an empty loop. | C | 🟡 Holds up in part |
| [**SpellKit (SymSpell spell checker for Ruby)**](ruby-extensions/scientist-labs-spellkit.md) | SymSpell spell checking for Ruby in Rust; its own fair re-run shows 7.3x Aspell on suggestion batches and 1.7x per word, not the 40x its headline still claims. | C | 🟡 Holds up in part |
| [**TailMerge (Ruby gem wrapping the tw_merge crate, against tailwind_merge)**](ruby-extensions/abuisman-tail-merge.md) | Ruby Tailwind class merger backed by the tw_merge crate; the 132x gap is against building a new Ruby merger per call, and cached against cached it is about 1.5x. | C | 🟡 Holds up in part |
| [**VFCSV (SIMD CSV parser with Ruby CSV's API)**](ruby-extensions/khasinski-vfcsv.md) | A Rust CSV parser behind Ruby CSV's API (Row, Table, converters); 2.2-5.6x faster on an M1, but its SIMD path is ARM-only and x86-64 falls back to scalar code. | C | 🟡 Holds up in part |
| [**rscsv (CSV reading and writing for Ruby on the csv crate)**](ruby-extensions/lautis-rscsv.md) | Arrays-of-arrays CSV read/write for Ruby on the Rust csv crate; its '~3x faster than CSV' line dates from 2017 and comes with no published numbers. | D | 🟡 Holds up in part |
| [**Troml (TOML parsing for Ruby on the toml crate)**](ruby-extensions/pawandubey-troml.md) | An alpha Ruby TOML parser on the toml crate whose '30 thousand times faster' claim comes from a benchmark-ips block that ignores its iteration count. | C | ❌ Doesn't hold up |

## [Rust-powered R packages](r-extensions/README.md)

**The default:** base R or the usual CRAN package for the job (data.table, stringi, sf, jsonlite, readr).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ahocorasick (multi-pattern string matching for R)**](r-extensions/yousa-mirage-r-ahocorasick.md) | BurntSushi's aho-corasick for R: 10-188x faster than stringr loops at counting matches of 32-2,000 patterns, though a stringr loop wins at detect-only. | A | ✅ Holds up |
| [**jiebaRS (Chinese word segmentation for R)**](r-extensions/yousa-mirage-jiebars.md) | jiebaR replacement on the jieba-rs crate: 8x to 11x faster segmentation of whole texts and up to 25x on batched sentences, but slower than jiebaR when tagging many short strings one call at a time. | A | ✅ Holds up |
| [**annsearchR (approximate nearest-neighbour search for R)**](r-extensions/bixverse-annsearchr.md) | Rust ANN indexes (HNSW, Annoy, NN-Descent, IVF) for R: about 2x RcppHNSW's queries/s at equal recall and a 1M-cell kNN graph in 4.6-8.5 s vs RcppAnnoy's 62 s. | C | ✅ Holds up |
| [**b64 (base64 for R)**](r-extensions/extendr-b64.md) | Vectorized base64 encoder/decoder for R on the Rust base64 crate; its README times file encoding at 2.8x and file decoding at 13x base64enc. | C | ✅ Holds up |
| [**datasusr (DATASUS .dbc reader for R)**](r-extensions/strategicprojects-datasusr.md) | Rust reader for Brazil's DATASUS .dbc health files; about 1.4x to 2.4x faster than healthbR and microdatasus on five real files, at similar peak memory. | C | ✅ Holds up |
| [**fastgeojson (JSON and GeoJSON writer for R)**](r-extensions/firstzeroenergy-fastgeojson.md) | Parallel Rust JSON/GeoJSON writer for R that its own benchmarks put 6x to 27x ahead of jsonlite and geojsonsf and 1.25x to 3.2x ahead of yyjsonr. | C | ✅ Holds up |
| [**fozziejoin (fuzzy joins for R data frames)**](r-extensions/fozzieverse-fozziejoin.md) | Rust fuzzy joins for R modelled on fuzzyjoin: 4-400x faster string-distance joins and about 100x faster difference joins on CI, but no gain on interval joins. | C | ✅ Holds up |
| [**h3o (H3 geospatial indexing for R)**](r-extensions/extendr-h3o.md) | R bindings to the pure-Rust h3o implementation of Uber's H3; README benchmarks run 4.8x to 34x faster than h3jsr's V8-hosted h3-js. | C | ✅ Holds up |
| [**mixeff (mixed-effects models for R on the mixeff-rs crate)**](r-extensions/bbuchsbaum-mixeff.md) | Mixed-effects models for R with lme4-style formulas and a Rust engine; 1.3-3.5x faster than lme4::lmer on small LMMs that fit in milliseconds either way. | C | ✅ Holds up |
| [**rfastlowess (R binding of the lowess-project LOWESS crate)**](r-extensions/thisisamirv-lowess-project-rfastlowess.md) | LOWESS for R in Rust: up to 7.8x faster than stats::lowess on large exact fits with parallelism on, but level with it single-threaded on typical inputs. | C | ✅ Holds up |
| [**rgbio (GenBank file I/O for R on the gb-io crate)**](r-extensions/richardstoeckl-rgbio.md) | GenBank reading and writing for R on the gb-io crate; 25-30x faster than geneviewer and 38-45x faster than Bioconductor's retired genbankr on 17 archaeal genomes. | C | ✅ Holds up |
| [**rsgeo (Rust geo for R)**](r-extensions/josiahparry-rsgeo.md) | R interface to the Rust geo crate; README benchmarks beat sf by 6x to 25x on area, centroids and distances, but polygon union is slower and the package left CRAN in 2024. | C | 🟡 Holds up in part |
| [**timeless (general-purpose date parser for R)**](r-extensions/schochastics-timeless.md) | Rust-backed 'parse any date format' for R; 28x faster than anytime on a ~93-string sample, but anytime failed on a fifth of it and the package is off CRAN. | C | 🟡 Holds up in part |
| [**cellchatr (Rust ligand-receptor screening helpers for CellChat)**](r-extensions/mayankgandhi13-cellchatr.md) | Rust Wilcoxon and lookup helpers for CellChat workflows; its '183x faster than identifyOverExpressedGenes' compares a parallel Rust test with a naive R loop, not CellChat. | D | ❌ Doesn't hold up |

## [Rust-powered Lua modules](lua-extensions/README.md)

**The default:** lua-cjson and other C modules, or the pure-Lua library for the job (e.g. dkjson).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qjson (lazy JSON decoder for LuaJIT/OpenResty)**](lua-extensions/api7-lua-qjson.md) | Lazy, SIMD-indexed JSON decoder for OpenResty from the APISIX team; 13x to 36x lua-cjson's throughput when a gateway reads a few fields of large request bodies. | A | ✅ Holds up |
| [**rsjson (serde_json for Lua)**](lua-extensions/skitsanos-rsjson.md) | serde_json-backed JSON module for Lua via mlua; 5x faster than pure-Lua dkjson but, by its own numbers, about 2.6x to 2.9x slower than lua-cjson. | C | ❌ Doesn't hold up |

## [Rust-powered Elixir/Erlang packages (Rustler NIFs)](elixir-extensions/README.md)

**The default:** the pure-Elixir/Erlang Hex package, OTP module, or C NIF for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**MDEx (Markdown for Elixir on comrak)**](elixir-extensions/leandrocp-mdex.md) | CommonMark/GFM for Elixir on the comrak crate via a Rustler NIF; about 100x to 140x faster than Earmark on Markdown → HTML, though the archived cmark NIF is a little faster. | A | ✅ Holds up |
| [**Qrusty (QR code generation NIF for Elixir)**](elixir-extensions/nbw-qrusty.md) | A QR code NIF for Elixir; 7-27x faster than EQRCode for PNG, about 42x for SVG and about 12x faster than QRCode in its 2022 benchmark. | A | ✅ Holds up |
| [**Spreadsheet (calamine spreadsheet reader NIF for Elixir)**](elixir-extensions/fltoss-spreadsheet.md) | A calamine-backed spreadsheet reader NIF for Elixir (.xlsx, .xls, .xlsb, .ods); 10-19x faster than the pure-Elixir xlsx_reader and xlsx_parser in its own benchmark. | A | ✅ Holds up |
| [**SortedSet (Discord's Rust NIF sorted set for Elixir)**](elixir-extensions/discord-sorted-set-nif.md) | Discord's Rust NIF sorted set for Elixir; inserts stayed under 4 µs up to a million items where Erlang's ordsets took 27 ms at 250,000. | C | ✅ Holds up |
| [**FastRSS (RSS and Atom parsing NIF for Elixir)**](elixir-extensions/avencera-fast-rss.md) | RSS/Atom parsing NIF for Elixir on the rss crate; 6-51x faster than feeder_ex in a 2020 run, but its millions-x memory claim is a measurement artifact. | A | 🟡 Holds up in part |
| [**RustyCSV (NimbleCSV-compatible CSV NIF for Elixir)**](elixir-extensions/jeffhuen-rustycsv.md) | A NimbleCSV-compatible CSV NIF for Elixir; 3.5-18.6x faster on synthetic files, but only 13-28% faster on the real-world TSV in its own report. | A | 🟡 Holds up in part |
| [**encoding_rs for Elixir (WHATWG text encoding NIF)**](elixir-extensions/jeffhuen-encoding-rs.md) | Mozilla's encoding_rs as an Elixir NIF; 7-15x codepagex and iconv on 10 KB inputs, but only 1.2-2.7x codepagex at 100 B and 1 MB, below its '3x to 15x' claim. | C | 🟡 Holds up in part |
| [**ExPBKDF2 (RustCrypto PBKDF2 NIF for Elixir)**](elixir-extensions/ayrat555-ex-pbkdf2.md) | A RustCrypto PBKDF2 NIF for Elixir; about 5-6x faster per hash than pbkdf2_elixir in 2021 Benchee output, but with unpublished parameters and no comparison with OTP's own :crypto.pbkdf2_hmac. | C | 🟡 Holds up in part |
| [**Jsonrs (serde_json JSON NIF for Elixir)**](elixir-extensions/benhaney-jsonrs.md) | A serde_json NIF for Elixir with a Jason-like API; a 2019 chart shows about 10x faster encoding of one 8 MB file than Jason, and nothing newer or for decoding. | D | 🟡 Holds up in part |
| [**YamlRustler (yaml-rust2 YAML parsing NIF for Elixir)**](elixir-extensions/joerichsen-yaml-rustler.md) | A yaml-rust2 YAML parser NIF for Elixir; its only benchmark is a statistical tie with fast_yaml (1.06x, ±126% deviation) and the default yaml_elixir is never measured. | C | ❌ Doesn't hold up |

## [Rust-powered editor plugins (Neovim, Vim, Emacs)](editor-plugins/README.md)

**The default:** the Lua/Vimscript/Elisp implementation or the editor's built-in (nvim-cmp, fzf/ripgrep pickers, Emacs's JSON parser).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**blink.cmp (Neovim completion with a Rust fuzzy matcher)**](editor-plugins/saghen-blink-cmp.md) | Neovim completion engine with a SIMD Rust fuzzy matcher; claims 0.5-4ms per keystroke against nvim-cmp's 60ms debounce, but publishes no measurements. | D | 🟡 Holds up in part |
| [**emacs-lsp-booster (LSP wrapper for lsp-mode and eglot)**](editor-plugins/blahgeek-emacs-lsp-booster.md) | Rust wrapper that turns LSP JSON into Elisp bytecode so Emacs reads it faster; its ~4x parsing figure lives in a CI log and predates Emacs 30's new JSON parser. | D | 🟡 Holds up in part |
| [**fff / fff.nvim (resident file and content search)**](editor-plugins/dmtrkovalenko-fff.md) | Rust file-search core behind fff.nvim and an MCP server; claims 10x over fzf and 20-50x over ripgrep by keeping the index warm, but publishes no search benchmark and its agent test is mixed. | D | 🟡 Holds up in part |

## [Rust-powered PHP extensions](php-extensions/README.md)

**The default:** PHP's built-in functions or extensions (ext-grpc, ext-mongodb, openssl_*/hash) or the usual Composer package for the job.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**graphql_accelerator (native GraphQL parser for webonyx/graphql-php)**](php-extensions/er1z-graphql-php-accelerator.md) | A PHP extension that swaps webonyx/graphql-php's parser for apollo-parser; about 8x faster on tiny queries and about 20x on 1-2 kB documents. | A | ✅ Holds up |
| [**grpc-php-rs (drop-in ext-grpc replacement on tonic)**](php-extensions/extphprs-grpc-php-rs.md) | A tonic-based drop-in for PHP's ext-grpc that roughly halves small-RPC latency on loopback and works under threaded SAPIs. | C | ✅ Holds up |
| [**mongo-php-async-driver (drop-in ext-mongodb replacement in Rust)**](php-extensions/danog-mongo-php-async-driver.md) | A Rust reimplementation of PHP's mongodb extension that halves client CPU per call against ext-mongodb and lets fibers run queries concurrently. | C | ✅ Holds up |
| [**tomlrs-php (TOML parser for PHP on the toml crate)**](php-extensions/jphenow-tomlrs-php.md) | An experimental PHP extension exposing the Rust toml crate as parse_toml(); about 18x faster than yosymfony/toml and 3x faster than the fastest pure-PHP parser on the author's file. | C | ✅ Holds up |
| [**rabbit-rs (RabbitMQ extension and Laravel queue driver)**](php-extensions/goopil-php-rabbit-rs.md) | A Rust RabbitMQ client for PHP whose ~8-11x win over php-amqplib comes from push versus basic_get polling in Laravel workers; on like-for-like consume it is 1.36x amqplib and slower than ext-amqp. | A | 🟡 Holds up in part |
| [**MadelineCrypto (native AES, hash and HMAC primitives for PHP)**](php-extensions/danog-madelinecrypto.md) | Native AES-GCM/CTR/CBC/IGE, hash and HMAC objects for MadelineProto and php-rtc; about 10x faster than openssl_encrypt on small packets, but on par with hash('sha256'). | C | 🟡 Holds up in part |
| [**SConcur (PHP concurrency library on a Rust extension, against Swoole and RoadRunner)**](php-extensions/sprust-sconcur.md) | Experimental PHP Fiber concurrency on a Rust async extension: 1.9-4.8x RoadRunner's throughput but about half of Swoole's or less on cheap endpoints. | C | 🟡 Holds up in part |
| [**tbela99/css (CSS parser and minifier extension for PHP)**](php-extensions/tbela99-css.md) | A Rust CSS parser, validator and minifier for PHP; 20-49x faster than PHP's CSS parsers but no faster than its regex minifiers, against which it wins on output size. | C | 🟡 Holds up in part |
| [**highperapp/uuid (PHP UUID library with optional Rust FFI acceleration)**](php-extensions/highperapp-uuid.md) | PHP UUID library whose 'up to 10x' Rust FFI claim rests on unmeasured expected ranges that themselves imply under 2x. | D | ❌ Doesn't hold up |
| [**JsonQ (Rust PHP extension for JSON document storage and queries, against plain PHP)**](php-extensions/mameyugo-jsonq.md) | Rust PHP extension for querying JSON files; its 2-125x-faster-than-PHP table has no source, and its benchmark script times cache hits against re-parsing the file. | D | ❌ Doesn't hold up |

## [Rust-powered Dart and Flutter packages](dart-packages/README.md)

**The default:** the Dart team's or de-facto pure-Dart package (package:image, package:crypto, package:http, build_runner).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**build_runner_accelerator (Rust frontend for Dart's build_runner)**](dart-packages/ikesyo-build-runner-accelerator.md) | Rust plans and tracks Dart code generation while a Dart worker runs the builders; no-op and one-file rebuilds 3-5x faster than stock build_runner, clean builds about 1.2x. | A | ✅ Holds up |
| [**gleon (Rust golden-file comparator for Flutter tests)**](dart-packages/gleon-rs-flutter.md) | A drop-in matchesGoldenFile with a Rust comparison engine; 12-22x faster per widget golden than Flutter's comparator, mostly by not encoding PNGs for passing tests. | A | ✅ Holds up |
| [**rapid_crypto (drop-in native hashing for Dart's package:crypto)**](dart-packages/vishaaalls-rapid-crypto.md) | A drop-in for Dart's package:crypto that hashes in Rust with the CPU's SHA instructions; 12-15x faster SHA-1/SHA-256/HMAC on an iPhone 16 Pro. | C | ✅ Holds up |
| [**rapid_image (drop-in native speedups for Dart's package:image)**](dart-packages/vishaaalls-rapid-image.md) | Swap one import and package:image's codecs, resizing, rotation, blur and colour adjustment run in Rust; 2.5-68x faster on a 12 MP photo. | C | ✅ Holds up |
| [**rhttp (Dart/Flutter HTTP client on reqwest)**](dart-packages/tienisto-rhttp.md) | A Flutter HTTP client on Rust's reqwest; about 2x faster than package:http for many small downloads and 5x for large ones in the author's 2024 run. | C | ✅ Holds up |

## [Rust cores for Go, JVM and .NET](other-language-bindings/README.md)

**The default:** the language's standard or de-facto library (the pure-Go port, pure-Java implementation, or .NET SDK tool).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**HyperCast (allocation-free Rust scalar parsers for Swift, Java and other languages, against Foundation and java.time)**](other-language-bindings/skunkwerkx-hypercast.md) | Allocation-free Rust parsers for timestamps, UUIDs and numbers behind Swift and Java bindings: 17x faster than Foundation's ISO8601FormatStyle and 11x than Instant.parse on Linux. | A | ✅ Holds up |
| [**Polars.NET (Rust Polars bindings for C# and F#, against Microsoft.Data.Analysis, LINQ and Deedle)**](other-language-bindings/errorlsc-polars-net.md) | Polars for .NET: 20-100x faster than Microsoft.Data.Analysis and LINQ on large dataframe jobs, though DuckDB.NET wins several of the same tests. | A | ✅ Holds up |
| [**RuAnnoy (Annoy index reader for the JVM over JNI)**](other-language-bindings/hanabi1224-ruannoy.md) | A Rust port of Annoy's index reader with a JNI binding; about 6x faster per query than spotify's pure-Java annoy-java in the author's sample. | C | ✅ Holds up |
| [**HyperUuid (one Rust UUID core for Swift, Java and other languages, against Foundation.UUID() and UUID.randomUUID())**](other-language-bindings/skunkwerkx-hyperuuid.md) | One Rust UUID v4/v5/v7 core behind Swift, Java and seven other bindings; 11-16x faster than Foundation.UUID() and 2.8-5.1x than UUID.randomUUID(), measured on Linux only. | A | 🟡 Holds up in part |
| [**dotnet-fast (Rust formatter, linter and affected-project tool for .NET)**](other-language-bindings/rdalziel-dotnet-fast.md) | A closed-source Rust replacement for dotnet format's whitespace and style fixers and dotnet-affected; 6-10x faster on whole solutions, far more on small or already-clean projects. | C | 🟡 Holds up in part |
| [**go-aho-corasick (BurntSushi's aho-corasick for Go via wazero)**](other-language-bindings/wasilibs-go-aho-corasick.md) | BurntSushi's aho-corasick wrapped for Go through WebAssembly; faster than the pure-Go port with 4+ patterns, slower with 1-3, and a wash in a real WAF. | C | 🟡 Holds up in part |

## [FFI binding generators](ffi-bindings/README.md)

**The default:** UniFFI for Swift/Kotlin/Python, wasm-bindgen for JavaScript.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**zaw (zero-allocation WebAssembly interop, against wasm-bindgen)**](ffi-bindings/stylearcade-zaw.md) | Shared-buffer WebAssembly calling convention: 4-7x more calls per second than wasm-bindgen when returning arrays, with the same Rust kernel. | A | ✅ Holds up |
| [**BoltFFI (bindings generator for Swift, Kotlin, Java, C#, Python and WASM)**](ffi-bindings/boltffi-boltffi.md) | Rust bindings generator; hundreds of times faster than UniFFI on Swift calls and wasm-bindgen on struct arrays, but 1.1x to 6.4x on JVM record calls and level on WASM scalars. | C | 🟡 Holds up in part |
| [**serde_v8 (Rust to V8 value serialization in Deno)**](ffi-bindings/denoland-deno-serde-v8.md) | Serde bridge that converts Rust values straight to and from V8 values; Deno 1.9 credited it with up to ~65x lower op-call overhead than its old JSON/ArrayBuffer payloads. | D | 🟡 Holds up in part |

## [Dynamic loading](dynamic-loading/README.md)

**The default:** glibc dlopen/dlsym, usually through libloading.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Relink (elf_loader, ELF loader and runtime linker)**](dynamic-loading/weizhiao-relink.md) | ELF loader and runtime linker in Rust for plugins and JITs; loads common shared libraries 6-33% faster than dlopen through libloading and finds symbols in about a third of the time. | A | ✅ Holds up |

## [Error handling and error context](error-handling/README.md)

**The default:** anyhow or eyre with std::backtrace::Backtrace captured under RUST_BACKTRACE=1, or the backtrace crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Lithium (lightweight exceptions)**](error-handling/iex-rs-lithium.md) | Typed exceptions thrown through Rust's unwinder without panic machinery; the author's prototype was 4.3x faster than panic plus catch_unwind, and the README claims over 2x on nightly. | C | 🟡 Holds up in part |
| [**whereat (error location tracking)**](error-handling/lilith-whereat.md) | Error wrapper that records #[track_caller] locations as errors propagate; about 100x cheaper than capturing a backtrace per error, but it records call sites, not a stack trace. | C | 🟡 Holds up in part |

## [Language tooling (parsers, compilers, formatters, bundlers)](language-tooling/README.md)

**The default:** swc for JavaScript/TypeScript and the RustPython-derived parser for Python; where a Rust crate replaces a JavaScript tool, that tool (Prettier, cssnano, Rollup, enhanced-resolve).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@r1ck404/fast-es-module-lexer (SIMD Rust/WebAssembly port of es-module-lexer)**](language-tooling/r1ck404-fast-packages-fast-es-module-lexer.md) | SIMD Rust/WebAssembly port of es-module-lexer with identical output; 6-18x faster in Node and 4-7x in Chromium on modules from 1.6 KB to 9 MB. | A | ✅ Holds up |
| [**Biome formatter (Prettier-compatible code formatter)**](language-tooling/biomejs-biome-formatter.md) | Prettier-compatible formatter in Rust; an independent December 2026 run had it 30x-33x faster than Prettier on whole repositories and about 9x on single files. | A | ✅ Holds up |
| [**javafmt (Java formatter, against google-java-format)**](language-tooling/balx-javafmt.md) | Rust port of google-java-format 2.0.0 with byte-identical output that skips JVM start-up: 49.8x faster on one file, 4.4x on all of guava in one run. | A | ✅ Holds up |
| [**javaid (Checkstyle-compatible Java linter, against Checkstyle)**](language-tooling/rsmb7z-javaid.md) | Rust reimplementation of the Checkstyle modules in Google's and Sun's bundled configs, with identical findings, 3.6x-5.7x faster per thread and 22x-38x faster on 16 threads, in a tenth of the memory. | A | ✅ Holds up |
| [**JJPWRGEM (jjp JSON formatter and LSP)**](language-tooling/20jasper-jjpwrgem.md) | A Rust JSON formatter, checker and LSP whose CLI pretty-prints standard JSON files 70-121x faster than Prettier and about 6x faster than jq. | A | ✅ Holds up |
| [**ktrs (Kotlin formatter and linter, against ktfmt and ktlint)**](language-tooling/hexay-ktrs.md) | Native drop-in ktfmt and ktlint binaries with matching output; 16x-24x faster formatting and 31x-37x faster linting than the JVM tools on real projects, 4x-25x against a warmed JVM. | A | ✅ Holds up |
| [**mizar-rs (Rust reimplementation of the Mizar proof checker)**](language-tooling/digama0-mizar-rs.md) | Rust drop-in for Mizar's proof checker; checks the whole Mizar library in 11.84 min vs 57.37 min for the Pascal original (4.84x wall, 5.49x CPU time). | A | ✅ Holds up |
| [**oxradon (Python code metrics, against radon)**](language-tooling/jsquared-labs-oxradon.md) | Rust reimplementation of radon with the same output and configuration; on one core 10x-16x faster for complexity and Halstead metrics and 40x-180x for raw and MI, more with all cores. | A | ✅ Holds up |
| [**oxyaml (YAML language server, against yaml-language-server)**](language-tooling/marwanvx-oxyaml.md) | Native YAML language server and checker that takes yaml-language-server's settings and schemas; edits on a 50,000-line file get diagnostics in 2.6 ms vs 1,040 ms. | A | ✅ Holds up |
| [**Pyrefly (Python type checker and language server)**](language-tooling/pyrefly-org-pyrefly.md) | Meta's Rust Python type checker; 13x faster than mypy and 25x faster than Pyright by its own geometric mean, and 15x-87x on PyTorch in Astral's and Microsoft's runs. | A | ✅ Holds up |
| [**rbcop (RuboCop 1.92.2 reimplemented in Rust, against rubocop --parallel)**](language-tooling/costajohnt-rbcop.md) | RuboCop 1.92.2 rebuilt in Rust on Prism, with byte-identical output, that linted rails and brew 20x-25x faster than rubocop --parallel, but only 2.4x-6.4x where a config needs cops it has not ported. | A | ✅ Holds up |
| [**skif (dependency and dead-code linter for JavaScript/TypeScript monorepos)**](language-tooling/polylint-skif.md) | Rust linter that covers knip, sherif and syncpack in one binary; a full run is 4-8x faster than knip on large public monorepos, with mixed results against the already-native sherif. | A | ✅ Holds up |
| [**svgtrim (SVG optimizer, against svgo)**](language-tooling/balx-svgtrim.md) | Rust port of svgo's default preset with byte-identical output; 5.5x-12x faster than svgo on large SVGs and about 4.7x faster per icon once Node start-up is taken out. | A | ✅ Holds up |
| [**tidy (Prettier-compatible formatter)**](language-tooling/lukeed-tidy.md) | Single-binary Rust formatter that prints Prettier's output, checking a 12,071-file corpus in 280 ms against Prettier's 18.5 s. | A | ✅ Holds up |
| [**ts-rust / tsc-rs (TypeScript checker ported to Rust by LLMs)**](language-tooling/pingdotgg-ts-rust.md) | LLM-written Rust port of the TypeScript checker: 2.1x faster than the Go-native tsc 7 and about 15x faster than tsc 6 on six real apps. | A | ✅ Holds up |
| [**tsrs (TypeScript compiler ported to Rust)**](language-tooling/oxc-project-tsrs.md) | Rust port of the TypeScript 7 compiler; it type-checks 1.8x to 4.2x faster than TypeScript 7.1 beta by default (up to 6.6x with --fast) with about half the memory. | A | ✅ Holds up |
| [**tsv (TypeScript, Svelte and CSS formatter and parser, against Prettier)**](language-tooling/fuzdev-tsv.md) | Rust formatter that follows Prettier's Svelte style: 45x faster than Prettier on TypeScript and about 130x on Svelte and CSS, single-threaded, on 8,000 real files. | A | ✅ Holds up |
| [**ty (Python type checker and language server)**](language-tooling/astral-sh-ty.md) | Rust Python type checker and language server from Astral; 8.6x-569x faster than cold mypy and 19x-148x faster than Pyright in Astral's run, about 15x-58x in Microsoft's independent one. | A | ✅ Holds up |
| [**oxc_minifier (JavaScript minifier)**](language-tooling/oxc-project-oxc-minifier.md) | Oxc's JavaScript minifier; an independent benchmark ran it 3.4x-4.7x faster than swc's minifier on 12 real bundles with output within about 1.7% of swc's size. | B | ✅ Holds up |
| [**Ruff formatter (ruff format)**](language-tooling/astral-sh-ruff-formatter.md) | Black-compatible Python formatter in Rust; 31x faster than Black on Zulip in Astral's 2023 launch run, and 35x-65x on pip in an independent 2026 run. | B | ✅ Holds up |
| [**Ruff linter (ruff check)**](language-tooling/astral-sh-ruff-linter.md) | Rust replacement for Flake8 and its plugins; 10x faster than Flake8 on 4 vCPUs and 25x-50x on a Mac in an independent 2026 run, 42x in Astral's 2023 CPython benchmark. | B | ✅ Holds up |
| [**sqruff (SQL linter and formatter)**](language-tooling/quarylabs-sqruff.md) | SQL linter and formatter in Rust modelled on SQLFluff; a competitor's 2026 run has it 8.8x faster than SQLFluff on 22 dbt files and 121x on 500 Spellbook files. | B | ✅ Holds up |
| [**Air (R formatter)**](language-tooling/posit-dev-air.md) | R code formatter in Rust from Posit, built on Biome's formatter infrastructure; its launch post timed it ~100x faster than styler on one large file and over 300x on dplyr. | C | ✅ Holds up |
| [**glsl-lang (LALR GLSL parser)**](language-tooling/alixinne-glsl-lang.md) | LALRPOP-generated GLSL parser with a full preprocessor; 4x to 26x faster than the glsl crate on real shaders and 483x on a pathological nesting case (2021, glsl 6). | C | ✅ Holds up |
| [**odoo-lint (odl, linter for Odoo modules)**](language-tooling/getfluvo-odoo-lint.md) | Rust port of pylint-odoo and OCA's module checks: 0.10 s against pylint's 25.8 s on a 173-module repository. | C | ✅ Holds up |
| [**Relay compiler (Meta's Rust rewrite of the GraphQL compiler)**](language-tooling/facebook-relay-compiler.md) | Relay's GraphQL compiler rewritten from JavaScript to Rust: nearly 5x faster on average and 7x at p95 on Meta's codebase. | C | ✅ Holds up |
| [**ruff_python_parser (hand-written Python parser)**](language-tooling/astral-sh-ruff-parser.md) | Ruff's hand-written recursive descent Python parser; 2.2x-2.4x faster than the LALRPOP parser derived from RustPython's that it replaced, and now used by RustPython too. | C | ✅ Holds up |
| [**ryl (YAML linter and formatter)**](language-tooling/owenlamont-ryl.md) | yamllint-compatible YAML linter and formatter in Rust; its pinned benchmark lints 29x-290x faster than yamllint and formats faster than yamlfmt, dprint and Prettier. | C | ✅ Holds up |
| [**sasso (SCSS compiler)**](language-tooling/momiji-rs-sasso.md) | Pure-Rust SCSS compiler byte-exact with dart-sass 1.104.1: 19-30x faster than the dart-sass CLI, about 6x faster than its native daemon. | C | ✅ Holds up |
| [**svelte-rs (Svelte 5 compiler in Rust)**](language-tooling/mrwaip-svelte-rs.md) | Rust port of the Svelte 5 compiler with byte-exact output: about 9x faster than svelte/compiler on two production codebases. | C | ✅ Holds up |
| [**syntaqlite (SQLite SQL parser, formatter and LSP)**](language-tooling/lalitmaganti-syntaqlite.md) | A SQLite-dialect parser, formatter and LSP built from SQLite's own grammar; parses 4.9x faster than sqlparser-rs and formats far faster than sqlfluff or sqruff. | C | ✅ Holds up |
| [**unref (Python dead-code finder)**](language-tooling/apakottur-unref.md) | Python dead-code finder in Rust on Ruff's parser: 0.45 s on all of CPython against 15.29 s for vulture. | C | ✅ Holds up |
| [**zmod (jscodeshift-compatible codemod toolkit on oxc, against jscodeshift)**](language-tooling/naamukim-zmod.md) | jscodeshift-compatible codemod API on a Rust oxc core: about 8x faster per operation than jscodeshift in its own microbenchmarks. | C | ✅ Holds up |
| [**Fortitude (Fortran linter)**](language-tooling/plasmafair-fortitude.md) | Ruff-style Fortran linter in Rust; on 72 GS2 files it was 28x-55x faster than Flint, Stylist and CamFort while running far more rules, though not the hundreds of times its README says. | A | 🟡 Holds up in part |
| [**OJ (React dev server and bundler)**](language-tooling/lovablelabs-oj.md) | An experimental Vite replacement for React in Rust with embedded V8: up to about 2x faster starts and 2.5x to 6.6x less memory than default Vite, but Vite's bundled dev mode reloads faster. | A | 🟡 Holds up in part |
| [**Oxc Angular Compiler (Angular template compiler in Rust, Vite plugin)**](language-tooling/voidzero-dev-oxc-angular-compiler.md) | Experimental Rust Angular compiler for Vite: 20.7x faster than a Webpack build of Bitwarden and 6.4x faster than the Angular CLI on another app, but it skips template type-checking. | A | 🟡 Holds up in part |
| [**oxc_parser (JavaScript and TypeScript parser)**](language-tooling/oxc-project-oxc-parser.md) | Arena-allocated JavaScript/TypeScript parser from the oxc project; about 2.7x-2.8x faster than swc_ecma_parser in its own November 2026 run, but slower than SWC's rewrite, SWC Next. | A | 🟡 Holds up in part |
| [**Oxlint (oxc's JavaScript/TypeScript linter)**](language-tooling/oxc-project-oxc-linter.md) | Rust JavaScript/TypeScript linter from the oxc project; 60x-118x faster than single-threaded ESLint on VS Code in its own 2025 run, 17x per core, and 8x-12x with type-aware rules. | A | 🟡 Holds up in part |
| [**Parcel v3 (bundler with a Rust core, alpha)**](language-tooling/parcel-bundler-parcel.md) | Zero-config bundler whose v3 alpha moves the core to Rust; 9x-20x faster cold builds than webpack with SWC in an independent December 2026 run, with larger output. | A | 🟡 Holds up in part |
| [**Rspack (webpack-compatible bundler)**](language-tooling/web-infra-dev-rspack.md) | Rust bundler with webpack's configuration and plugin API; 3.9x-8.9x faster cold builds than webpack 5 (with SWC) and up to 29x faster HMR in its team's December 2026 run. | A | 🟡 Holds up in part |
| [**Rumoca (Rust-native Modelica compiler and simulator)**](language-tooling/cognipilot-rumoca.md) | Rust Modelica compiler; 4.18x faster compilation than OpenModelica, but its interpreted simulator is slower on large models (0.22x throughput), on an easy subset that favours it. | A | 🟡 Holds up in part |
| [**shuck (shell script linter and formatter)**](language-tooling/ewhauser-shuck.md) | Shell linter, formatter and language server in Rust aligned with ShellCheck's rules; 12x-76x faster than ShellCheck across nine repositories in its own run, 39x overall. | A | 🟡 Holds up in part |
| [**Solar (Solidity compiler)**](language-tooling/paradigmxyz-solar.md) | Paradigm's Rust Solidity compiler: whole-project builds 34-44x faster than solc with projects' own settings and about 100x faster than via-IR solc; its codegen is still experimental. | A | 🟡 Holds up in part |
| [**svelte-check-rs (Svelte type checker in Rust, sunset)**](language-tooling/pheuter-svelte-check-rs.md) | Rust reimplementation of svelte-check that was over 10x faster until upstream added native TypeScript 7 and incremental caching; the final gap of about 2x led its author to archive it. | A | 🟡 Holds up in part |
| [**Lightning CSS (CSS parser, transformer and minifier)**](language-tooling/parcel-bundler-lightningcss.md) | CSS parser, transformer and minifier in Rust (formerly @parcel/css); an independent 2022 run minified 12 stylesheets 44x faster than cssnano and 4.4x faster than esbuild. | B | 🟡 Holds up in part |
| [**Mago (PHP linter, formatter and static analyzer)**](language-tooling/carthage-software-mago.md) | PHP linter, formatter and analyzer in Rust; its own suite has it 25x-80x faster than cold PHPStan and Psalm and 100x-160x faster than PHP-CS-Fixer, but 2x-6x against a warm PHPStan. | B | 🟡 Holds up in part |
| [**source-map (Mozilla's source map library, Rust/WebAssembly mappings parser)**](language-tooling/mozilla-source-map.md) | Mozilla's source-map library parses mappings in Rust compiled to WebAssembly: up to 10.8x faster than its old JavaScript, but 0-15% faster than JavaScript using the same algorithms. | B | 🟡 Holds up in part |
| [**SWC (JavaScript/TypeScript compiler, against Babel)**](language-tooling/swc-project-swc.md) | Rust JavaScript/TypeScript compiler used by Next.js, Rspack, Parcel and Deno; an independent run had it 6x-12x faster than Babel on one thread, not the 20x swc.rs claims. | B | 🟡 Holds up in part |
| [**antlr-rust-runtime (ANTLR v4 runtime and parser generator for Rust)**](language-tooling/ophi-dev-antlr-rust-runtime.md) | Pure-Rust ANTLR v4 runtime and code generator; generated parsers ran 2.2x to 3.3x faster than the Go runtime on Java, C# and Trino SQL files, 30x on Kotlin. | C | 🟡 Holds up in part |
| [**deno_lint (JavaScript/TypeScript linter crate behind deno lint)**](language-tooling/denoland-deno-lint.md) | The Rust crate behind deno lint; its 2020 README run linted the oak server about 112x faster than ESLint 7, a gap that on a 50-file project is mostly ESLint's Node.js start-up. | C | 🟡 Holds up in part |
| [**efmt (Erlang code formatter)**](language-tooling/sile-efmt.md) | Erlang code formatter written in Rust; formatted the OTP 24 source tree 3x faster than erlfmt in a 2021 run. | C | 🟡 Holds up in part |
| [**grass (Sass compiler)**](language-tooling/connorskees-grass.md) | Sass compiler in Rust; 1.5x to 2.3x faster than sassc and mostly 1.5x to 3x faster than dart-sass 1.57, but 3.8x slower than dart-sass on a module-heavy library. | C | 🟡 Holds up in part |
| [**Grimoire CSS (utility CSS generator, against Tailwind CSS v4)**](language-tooling/persevie-grimoire-css.md) | Rust CSS engine whose '5x faster than Tailwind v4' runs itself once with 10 jobs against ten serial npx Tailwind launches; 3.76x in its latest result. | C | 🟡 Holds up in part |
| [**Jarl (R linter)**](language-tooling/etiennebacher-jarl.md) | R linter in Rust built on Air's parser; one first-party run on dplyr has it at 0.131 s against lintr's 18.5 s (9 s cached) and flir's 4.5 s. | C | 🟡 Holds up in part |
| [**Lady Deirdre (incremental parsing and analysis framework for compilers and language servers)**](language-tooling/eliah-lakhin-lady-deirdre.md) | Rust framework for error-tolerant incremental parsing: about 3x faster than Tree-sitter on whole-file parses, but 7.5x slower on edits to large files. | C | 🟡 Holds up in part |
| [**oxc_resolver (Node.js module resolution)**](language-tooling/oxc-project-oxc-resolver.md) | Rust port of webpack's enhanced-resolve; its synchronous call ran 7.6x faster than enhanced-resolve in oxc's current CI run, down from the 30x still quoted, and its async API was slower. | C | 🟡 Holds up in part |
| [**oxc_transformer (TypeScript/JSX transform and lowering)**](language-tooling/oxc-project-oxc-transformer.md) | Oxc's TypeScript/JSX transformer and syntax lowering; its May 2025 Rust benchmark ran parse-transform-print 3.4x-4.2x faster than swc on one thread. | C | 🟡 Holds up in part |
| [**Oxidase (TypeScript to JavaScript transpiler)**](language-tooling/branchseer-oxidase.md) | TypeScript transpiler that edits the source in place while streaming parse events; reported at a quarter of swc_fast_ts_strip's time and a thirtieth of its memory. | C | 🟡 Holds up in part |
| [**OXVG (SVG optimiser)**](language-tooling/noahbald-oxvg.md) | Rust SVG optimiser modelled on SVGO's defaults; 30-53x faster per file than SVGO in the author's single run, partly from processing files in parallel. | C | 🟡 Holds up in part |
| [**Rolldown (JavaScript bundler)**](language-tooling/rolldown-rolldown.md) | Rust bundler with Rollup's API, built on Oxc; its homepage claims about 25x over Rollup, but its own CI no longer measures Rollup and shows it only 1.1x-1.3x faster than esbuild. | C | 🟡 Holds up in part |
| [**rrubocop (Ruby linter, against RuboCop)**](language-tooling/adrianov-rrubocop.md) | Rust reimplementation of RuboCop with the same CLI, configuration and offenses; 6x-22x faster in wall time than single-process RuboCop on Rails codebases, about 2x-3x in CPU time. | C | 🟡 Holds up in part |
| [**rumdl (Markdown linter and formatter)**](language-tooling/rvben-rumdl.md) | Markdown linter in Rust implementing markdownlint's 53 rules; its own directional run on the Rust Book was 10x-12.5x faster than markdownlint-cli2 and markdownlint-cli. | C | 🟡 Holds up in part |
| [**Tailwind CSS v4 engine (Oxide scanner in Rust, with Lightning CSS)**](language-tooling/tailwindlabs-tailwindcss-oxide.md) | Tailwind CSS v4's rewritten engine, with its source scanner (Oxide) in Rust and Lightning CSS for transforms; 3.78x faster full builds than v3.4 in Tailwind's own table, not the 5x of the headline. | C | 🟡 Holds up in part |
| [**tex-fmt (LaTeX formatter)**](language-tooling/wgunderwood-tex-fmt.md) | LaTeX formatter in Rust; its README times it at 0.055 s against latexindent's 106 s on its own 94k-line test suite, from a one-run latexindent measurement in 2024. | C | 🟡 Holds up in part |
| [**tree-sitter-sg (ast-grep's Rust rewrite of the Tree-sitter runtime)**](language-tooling/herringtondarkholme-tree-sitter.md) | A Rust rewrite of Tree-sitter's C runtime for whole-file parsing; about 30% faster raw parsing and 22% less CPU in ast-grep, at the cost of incremental reparsing and some memory. | C | 🟡 Holds up in part |
| [**Turbopack (Next.js's Rust bundler)**](language-tooling/vercel-next-js-turbopack.md) | Incremental Rust bundler built into Next.js; launched as '700x faster than webpack', now claimed by Vercel at 2x-5x for builds and up to 10x for Fast Refresh, on private apps only. | C | 🟡 Holds up in part |
| [**gulp-grass-sass (Gulp plugin compiling Sass with the grass crate through N-API)**](language-tooling/xakpc-gulp-grass-sass.md) | Gulp plugin that swaps Dart Sass for the Rust grass compiler; its 8x claim rests on one 98 KB file shown in a screenshot. | D | 🟡 Holds up in part |
| [**Microsoft Quantum Development Kit (Q# compiler and language service, Rust rewrite)**](language-tooling/microsoft-qsharp.md) | Microsoft's Rust rewrite of the Q# toolchain; launch post claims 100x smaller (180MB to ~700KB) and 100x faster, backed only by anecdotes. | D | 🟡 Holds up in part |
| [**minify-html (HTML, JS and CSS minifier)**](language-tooling/wilsonzlin-minify-html.md) | Rust HTML minifier with oxc and lightningcss for inline JS/CSS; a relative-speed chart puts it about 14x html-minifier, with no times or hardware. | D | 🟡 Holds up in part |
| [**utoopack (@utoo/pack)**](language-tooling/utooland-utoo-utoopack.md) | Ant Group's Turbopack-based bundler with a Webpack compatibility layer; 3-10x faster than Webpack by internal accounts, no reproducible numbers. | D | 🟡 Holds up in part |
| [**Farm (Rust web build tool)**](language-tooling/farm-fe-farm.md) | Rust web build tool with Vite-compatible plugins; its '20x faster than webpack, 10x faster than Vite' failed an independent 2026 run: builds 1x-2.9x faster than webpack, slower than Vite 8. | A | ❌ Doesn't hold up |
| [**Zuban (Python type checker and language server)**](language-tooling/zubanls-zuban.md) | Mypy-compatible type checker in Rust by Jedi's author; it claims 20-200x over mypy, but two independent cross-checker runs measured 4x-17x. | A | ❌ Doesn't hold up |
| [**RSLint (JavaScript/TypeScript linter)**](language-tooling/rslint-rslint.md) | An unfinished Rust JavaScript/TypeScript linter whose README claims 414 ms vs ESLint's 46.9 s, from single runs in which ESLint ran with its config disabled. | C | ❌ Doesn't hold up |
| [**lean-agentic (hash-consed term equality)**](language-tooling/agenticsorg-lean-agentic.md) | Lean-style dependent type kernel with hash-consed terms; its '150x faster equality' figure is not backed by any benchmark. | D | ❌ Doesn't hold up |
