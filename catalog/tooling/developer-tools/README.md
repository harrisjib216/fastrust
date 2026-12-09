# Developer tools (coverage, spell checking, Cargo subcommands)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** The established tool for each job: cargo-tarpaulin for coverage, codespell for spell checking, cargo-udeps for unused dependencies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**pnpm 12 (pnpm rewritten in Rust, developed as pacquet)**](pnpm-pnpm.md) | pnpm reimplemented in Rust: in pnpm's public benchmark 1.3x-1.7x faster than pnpm 11 on cold installs, 3x-4x with a warm cache and ~30x on no-op reinstalls. | A | ✅ Holds up |
| [**tpchgen-rs / tpchgen-cli (TPC-H data generator)**](datafusion-contrib-tpcgen-rs.md) | Byte-compatible Rust port of TPC-H dbgen that runs on all cores; SF=100 took 1:34 vs 17:00 for dbgen and 1:14 vs 17:48 for DuckDB's Parquet export. | A | ✅ Holds up |
| [**fnm (Fast Node Manager)**](schniz-fnm.md) | Rust Node.js version manager; independent runs put its shell start-up and version switching 26x-51x faster than nvm's, though it installed Node.js slower. | B | ✅ Holds up |
| [**inferno (flame graph stack collapsers)**](jonhoo-inferno.md) | A Rust port of the FlameGraph toolkit whose stack collapsers run ~20x faster than Brendan Gregg's Perl stackcollapse scripts, by its own hyperfine comparison. | C | ✅ Holds up |
| [**Provenant (license, copyright and SBOM scanner)**](getprovenant-provenant.md) | A Rust port of the ScanCode Toolkit engine that scanned 255 of 255 recorded targets faster, with a 19.6x median speedup. | C | ✅ Holds up |
| [**rattler (rattler_solve, the resolvo-based conda solver)**](conda-rattler.md) | Rust crates for conda packages whose solver is now conda's default; on par with libsolv in prefix.dev's 2023 micro-benchmarks and 2.5x faster than libmamba on a large update in conda's CI. | C | ✅ Holds up |
| [**addr2line (gimli-rs symbolication library and CLI)**](gimli-rs-addr2line.md) | Rust DWARF symbolizer (library and addr2line-compatible CLI); its own chart shows it 2.6x to 16x faster than binutils addr2line and ahead of llvm-addr2line on four big binaries. | D | ✅ Holds up |
| [**aube (Node.js package manager)**](aubepkg-aube.md) | Rust Node.js package manager; its 4x over pnpm uses a global store pnpm leaves off, like-for-like it is 1.5x, and it ties Bun cold. 32x faster than npm warm. | A | 🟡 Holds up in part |
| [**lcov-util (lcov-merge for LCOV tracefiles)**](gifnksm-lcov.md) | Rust lcov-merge and lcov-filter for LCOV tracefiles; merged large tracefiles 7.9x faster than the lcov 1.16 Perl tool, short of the README's 10-20x. | A | 🟡 Holds up in part |
| [**prek (Git hook manager compatible with pre-commit)**](j178-prek.md) | Rust reimplementation of pre-commit that reads the same config; 1.3-1.8x faster on generic hooks, up to 24x when its built-in Rust hooks and concurrency apply. | A | 🟡 Holds up in part |
| [**cargo-llvm-cov (code coverage)**](taiki-e-cargo-llvm-cov.md) | Cargo wrapper around rustc's LLVM source-based coverage; one small third-party test found it about 1.4x-1.5x faster than cargo-tarpaulin on a toy crate. | B | 🟡 Holds up in part |
| [**Pixi (conda package and environment manager)**](prefix-dev-pixi.md) | Rust conda package manager with lockfiles; prefix.dev says 10x faster than conda, independent runs found 1.4x-2.2x against conda with libmamba and 6.7x against mamba once. | B | 🟡 Holds up in part |
| [**Volta (JavaScript tool manager)**](volta-cli-volta.md) | Unmaintained Rust Node.js tool manager; the 500x over nvm is from a test that never runs node, and with node run through its shims it is 10x-21x, level with fnm. | B | 🟡 Holds up in part |
| [**dotenv-linter (.env file linter)**](dotenv-linter-dotenv-linter.md) | Linter and fixer for .env files; 60x faster than the Python dotenv-linter per run, which on a short file is mostly interpreter start-up. | C | 🟡 Holds up in part |
| [**mise (polyglot tool version manager, formerly rtx)**](jdx-mise.md) | Rust replacement for asdf whose docs long said asdf shims cost ~120 ms per call against mise's ~5 ms per prompt; unmeasured by others, pre-Go-asdf, and now withdrawn. | C | 🟡 Holds up in part |
| [**Orogene (node_modules package manager)**](orogene-orogene.md) | Rust npm replacement whose own 2023 tables had warm installs 70x faster than npm, but Bun beat it cold; no release since 2023 and the source is now closed. | C | 🟡 Holds up in part |
| [**rv (Ruby version and gem manager)**](spinel-coop-rv.md) | Rust Ruby manager that installs a prebuilt Ruby in 2.5 s against 90-160 s for ruby-build compiling from source; the gap is precompilation, not Rust, and nothing compares it with Bundler. | C | 🟡 Holds up in part |
| [**typos (source-code spell checker)**](crate-ci-typos.md) | Source-code spell checker in Rust; its own 2021 shootout ran about 5x-6x faster than codespell on the Linux and ripgrep trees, 2.8x-3.5x on one thread. | C | 🟡 Holds up in part |
| [**uv (Python package installer and project manager)**](astral-sh-uv.md) | Rust replacement for pip, pip-tools and virtualenv; 80-115x faster with a warm cache but 8-10x without one in Astral's own launch benchmark. | C | 🟡 Holds up in part |
| [**yek (repository-to-LLM-context serializer)**](bodo-run-yek.md) | Serializes a repository into LLM-ready text in parallel; one run on Next.js took 5.19 s vs 22.24 min for Repomix, under different default work. | C | 🟡 Holds up in part |
| [**loc (lines-of-code counter)**](cgag-loc.md) | Early Rust cloc replacement that was ~100x faster than cloc in 2016; its author now points users to tokei and scc. | D | 🟡 Holds up in part |
