# Developer tools (coverage, spell checking, Cargo subcommands)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** The established tool for each job: cargo-tarpaulin for coverage, codespell for spell checking, cargo-udeps for unused dependencies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**pnpm 12 (pnpm rewritten in Rust, developed as pacquet)**](pnpm-pnpm.md) | pnpm reimplemented in Rust: in pnpm's public benchmark 1.3x-1.7x faster than pnpm 11 on cold installs, 3x-4x with a warm cache and ~30x on no-op reinstalls. | A | ✅ Holds up |
| [**fnm (Fast Node Manager)**](schniz-fnm.md) | Rust Node.js version manager; independent runs put its shell start-up and version switching 26x-51x faster than nvm's, though it installed Node.js slower. | B | ✅ Holds up |
| [**inferno (flame graph stack collapsers)**](jonhoo-inferno.md) | A Rust port of the FlameGraph toolkit whose stack collapsers run ~20x faster than Brendan Gregg's Perl stackcollapse scripts, by its own hyperfine comparison. | C | ✅ Holds up |
| [**rattler (rattler_solve, the resolvo-based conda solver)**](conda-rattler.md) | Rust crates for conda packages whose solver is now conda's default; on par with libsolv in prefix.dev's 2023 micro-benchmarks and 2.5x faster than libmamba on a large update in conda's CI. | C | ✅ Holds up |
| [**aube (Node.js package manager)**](aubepkg-aube.md) | Rust Node.js package manager; its 4x over pnpm uses a global store pnpm leaves off, like-for-like it is 1.5x, and it ties Bun cold. 32x faster than npm warm. | A | 🟡 Holds up in part |
| [**cargo-llvm-cov (code coverage)**](taiki-e-cargo-llvm-cov.md) | Cargo wrapper around rustc's LLVM source-based coverage; one small third-party test found it about 1.4x-1.5x faster than cargo-tarpaulin on a toy crate. | B | 🟡 Holds up in part |
| [**Pixi (conda package and environment manager)**](prefix-dev-pixi.md) | Rust conda package manager with lockfiles; prefix.dev says 10x faster than conda, independent runs found 1.4x-2.2x against conda with libmamba and 6.7x against mamba once. | B | 🟡 Holds up in part |
| [**Volta (JavaScript tool manager)**](volta-cli-volta.md) | Unmaintained Rust Node.js tool manager; the 500x over nvm is from a test that never runs node, and with node run through its shims it is 10x-21x, level with fnm. | B | 🟡 Holds up in part |
| [**mise (polyglot tool version manager, formerly rtx)**](jdx-mise.md) | Rust replacement for asdf whose docs long said asdf shims cost ~120 ms per call against mise's ~5 ms per prompt; unmeasured by others, pre-Go-asdf, and now withdrawn. | C | 🟡 Holds up in part |
| [**Orogene (node_modules package manager)**](orogene-orogene.md) | Rust npm replacement whose own 2023 tables had warm installs 70x faster than npm, but Bun beat it cold; no release since 2023 and the source is now closed. | C | 🟡 Holds up in part |
| [**rv (Ruby version and gem manager)**](spinel-coop-rv.md) | Rust Ruby manager that installs a prebuilt Ruby in 2.5 s against 90-160 s for ruby-build compiling from source; the gap is precompilation, not Rust, and nothing compares it with Bundler. | C | 🟡 Holds up in part |
| [**typos (source-code spell checker)**](crate-ci-typos.md) | Source-code spell checker in Rust; its own 2021 shootout ran about 5x-6x faster than codespell on the Linux and ripgrep trees, 2.8x-3.5x on one thread. | C | 🟡 Holds up in part |
| [**uv (Python package installer and project manager)**](astral-sh-uv.md) | Rust replacement for pip, pip-tools and virtualenv; 80-115x faster with a warm cache but 8-10x without one in Astral's own launch benchmark. | C | 🟡 Holds up in part |
