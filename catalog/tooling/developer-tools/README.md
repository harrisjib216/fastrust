# Developer tools (coverage, spell checking, Cargo subcommands)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** The established tool for each job: cargo-tarpaulin for coverage, codespell for spell checking, cargo-udeps for unused dependencies.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rattler (rattler_solve, the resolvo-based conda solver)**](conda-rattler.md) | Rust crates for conda packages whose solver is now conda's default; on par with libsolv in prefix.dev's 2023 micro-benchmarks and 2.5x faster than libmamba on a large update in conda's CI. | C | ✅ Holds up |
| [**cargo-llvm-cov (code coverage)**](taiki-e-cargo-llvm-cov.md) | Cargo wrapper around rustc's LLVM source-based coverage; one small third-party test found it about 1.4x-1.5x faster than cargo-tarpaulin on a toy crate. | B | 🟡 Holds up in part |
| [**Pixi (conda package and environment manager)**](prefix-dev-pixi.md) | Rust conda package manager with lockfiles; prefix.dev says 10x faster than conda, independent runs found 1.4x-2.2x against conda with libmamba and 6.7x against mamba once. | B | 🟡 Holds up in part |
| [**typos (source-code spell checker)**](crate-ci-typos.md) | Source-code spell checker in Rust; its own 2021 shootout ran about 5x-6x faster than codespell on the Linux and ripgrep trees, 2.8x-3.5x on one thread. | C | 🟡 Holds up in part |
| [**uv (Python package installer and project manager)**](astral-sh-uv.md) | Rust replacement for pip, pip-tools and virtualenv; 80-115x faster with a warm cache but 8-10x without one in Astral's own launch benchmark. | C | 🟡 Holds up in part |
